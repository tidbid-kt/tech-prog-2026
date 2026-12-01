# Лаба 6 — практика на C++

Это практическая часть [лабораторной работы 6](../laba6.md): требования к сдаче и вопросы к защите находятся в основном тексте лабы.

Мы в рамках прошлых лабораторных работ сделали довольно сложную игру. Использовали всю мощь ООП чтобы она была максимально гибкой и
расширяемой в нужных местах.
Функционал у нее богатый, но выглядит он невзрачно. Плюс играть в нее можно только локально.

Давайте исправлять обе проблемы! Напишем для нашей игры специальный API, к которому можно будет обращаться через интернет по протоколу HTTP.
Игра наша будет тогда крутиться на сервере, играть мы сможем откуда угодно, где есть интернет (ну если корректно все развернем).

Плюс мы сможем сделать красивый интерфейс, больше никакого текста в терминале, сможем играть в браузере во что-то более приятное глазу.

Собственно написанию REST API к нашей игре и будет посвящена эта лабораторная работа.

# Практика

Как можно было понять из вступления, здесь мы продолжаем работу, проделанную в лабораторных работах 3-5.

Дадим возможность играть в нашу замечательную игру не только локально через терминал, но и в браузере по сети интернет!
Другими словами, построим над нашей игрой API, доступный по сети, а именно REST API на HTTP протоколе.

Использовать мы для этого будем фреймворк oat++ и модуль oatpp-swagger: он соберет описание OpenAPI из контроллеров и DTO и подключит Swagger UI. Файловые сохранения по-прежнему пишет nlohmann/json.

Но сначала, по традиции, учтем неучтенное в предыдущих лабораторных работах, после чего спроектируем контракт нашего API, после этого напишем уже
полноценный HTTP-слой.

Код игры остается в `labs/lab3`, двигать ничего не нужно. Новую точку входа и классы API разместим в `labs/lab6`.

Новые и измененные классы ниже приведены целиком. Все пути указаны от папки проекта, в которой лежит `CMakeLists.txt`. Например, точка входа будет в файле `labs/lab6/server.cpp`.

## Подготовка

Давайте в первую очередь чуть поправим то, как наш код выбрасывает исключения.

В консоли было достаточно показать игроку сообщение об ошибке. Теперь тот же ответ получит браузер. Если имя героя уже занято, он может предложить другое имя, а если не хватает золота — вернуть игрока в лавку.

Чтобы отличить один случай от другого, добавим в игру отдельные типы исключений. Тогда текст сообщения можно будет поменять, не затронув обработку ошибки.

### Улучшение исключений

В `labs/lab3/core/game_errors.hpp` добавим три класса для ошибок игры. Начнем со случая, когда игрок пытается выбрать героя, которого нет в сохранениях.

```cpp
#pragma once
#include <stdexcept>

namespace lab3 {
struct HeroNotFoundError : std::invalid_argument { using std::invalid_argument::invalid_argument; };
```

При создании героя возможна обратная ситуация — имя уже занято. Для нее заведем второе исключение:

```cpp
struct HeroNameTakenError : std::invalid_argument { using std::invalid_argument::invalid_argument; };
```

Третье исключение пригодится, когда герою не хватает золота на покупку:

```cpp
struct InsufficientGoldError : std::runtime_error { using std::runtime_error::runtime_error; };
}
```

Первые два исключения наследуются от `std::invalid_argument`, а ошибка нехватки золота — от `std::runtime_error`. Поэтому существующие обработчики консоли продолжат их перехватывать. Эти ошибки могут возникнуть и при игре через консоль, так что HTTP-статус назначим позже, в обработчике ошибок API.

Супер, исключения добавили, теперь давайте их прокидывать.

Заменим ошибки в `GameFacade::getHero` и `GameFacade::createHero`. В `labs/lab3/game/game_facade.hpp` получится что-то такое:

```cpp
#pragma once
#include "core/game_errors.hpp"
#include "camp/merchant.hpp"
#include "world/location_registry.hpp"
#include "world/forest.hpp"
#include "world/haunted_manor.hpp"
#include "world/crypt.hpp"
#include "world/dragon_lair.hpp"
#include "tactic/balanced_tactic.hpp"
#include "tactic/aggressive_tactic.hpp"
#include "tactic/cautious_tactic.hpp"
#include "storage/file_hero_repository.hpp"
#include "storage/caching_hero_repository.hpp"
#include "event/game_event_publisher.hpp"
#include "progress/achievement_tracker.hpp"
#include "progress/expedition_journal.hpp"
#include "item/default_catalog.hpp"

namespace lab3 {
class GameFacade {
    ItemCatalog catalog_ = createDefaultCatalog();
    LocationRegistry locations_;
    std::vector<std::unique_ptr<Tactic>> tactics_;
    Merchant merchant_;
    CachingHeroRepository heroes_;
    GameEventPublisher events_;
    std::shared_ptr<ExpeditionJournal> journal_ = std::make_shared<ExpeditionJournal>();
    static std::vector<std::unique_ptr<Location>> locations(const ItemCatalog &catalog) {
        std::vector<std::unique_ptr<Location>> result;
        result.push_back(std::make_unique<Forest>(catalog));
        result.push_back(std::make_unique<HauntedManor>(catalog));
        result.push_back(std::make_unique<Crypt>(catalog));
        result.push_back(std::make_unique<DragonLair>(catalog));
        return result;
    }

  public:
    explicit GameFacade(const std::filesystem::path &file)
        : locations_(locations(catalog_)),
          merchant_(catalog_, {item_codes::IRON_SWORD, item_codes::ELVEN_BOW, item_codes::EMBER_STAFF,
                               item_codes::CHAINMAIL, item_codes::PLATE_ARMOR}),
          heroes_(std::make_unique<FileHeroRepository>(file, catalog_)) {
        tactics_.push_back(std::make_unique<BalancedTactic>());
        tactics_.push_back(std::make_unique<AggressiveTactic>());
        tactics_.push_back(std::make_unique<CautiousTactic>());
        auto achievements = std::make_shared<AchievementTracker>();
        events_.subscribe(GameEventType::VICTORY, achievements);
        events_.subscribe(GameEventType::LEVEL_UP, achievements);
        events_.subscribe(GameEventType::VICTORY, journal_);
        events_.subscribe(GameEventType::DEFEAT, journal_);
    }
    GameFacade(const GameFacade &) = delete;
    GameFacade &operator=(const GameFacade &) = delete;
    GameFacade(GameFacade &&) = delete;
    GameFacade &operator=(GameFacade &&) = delete;
    const std::vector<const HeroClass *> &getHeroClasses() const {
        return HeroClass::values();
    }
    std::vector<std::unique_ptr<Item>> getStarterKit(const std::string &code) const {
        auto kit = HeroClass::byCode(code).getStarterKit(catalog_);
        std::vector<std::unique_ptr<Item>> result;
        result.push_back(kit->createWeapon());
        result.push_back(kit->createArmor());
        return result;
    }
    auto getLocations() const {
        return locations_.getAll();
    }
    const Location &getLocation(const std::string &code) const {
        return locations_.get(code);
    }
    std::vector<const Tactic *> getTactics() const {
        std::vector<const Tactic *> result;
        for (auto &t : tactics_)
            result.push_back(t.get());
        return result;
    }
    const Tactic &getTactic(const std::string &code) const {
        for (auto &t : tactics_)
            if (t->getCode() == code)
                return *t;
        throw UnknownCodeError("Тактика", code);
    }
    auto getShowcase() const {
        return merchant_.getShowcase();
    }
    int getSellPrice(const Item &item) const {
        return merchant_.getSellPrice(item);
    }
    auto getHeroes() {
        return heroes_.findAll();
    }
    std::shared_ptr<Hero> getHero(const std::string &name) {
        auto h = heroes_.findByName(name);
        if (!h)
            throw HeroNotFoundError("Героя с именем " + name + " нет");
        return h;
    }
    std::shared_ptr<Hero> createHero(const std::string &name, const std::string &code) {
        if (heroes_.findByName(name))
            throw HeroNameTakenError("Герой с именем " + name + " уже есть");
        auto &hc = HeroClass::byCode(code);
        auto h = std::make_shared<Hero>(Hero::Builder()
                                            .setName(name)
                                            .setHeroClass(hc)
                                            .setStarterKit(*hc.getStarterKit(catalog_))
                                            .build());
        heroes_.save(h);
        return h;
    }
    ExpeditionReport explore(const std::string &name, const std::string &locationCode,
                             const std::string &tacticCode) {
        auto h = getHero(name);
        auto report = getLocation(locationCode).explore(*h, getTactic(tacticCode));
        auto result =
            report.battle.outcome == Outcome::VICTORY ? GameEventType::VICTORY : GameEventType::DEFEAT;
        events_.publish({result, *h, report});
        if (report.rewards.levelsGained > 0)
            events_.publish({GameEventType::LEVEL_UP, *h, report});
        heroes_.save(h);
        return report;
    }
    std::shared_ptr<Item> equip(const std::string &name, std::size_t index) {
        auto h = getHero(name);
        auto item = h->getInventory().at(index);
        h->equip(item);
        heroes_.save(h);
        return item;
    }
    std::shared_ptr<Item> buy(const std::string &name, const std::string &code) {
        auto h = getHero(name);
        auto item = merchant_.buy(*h, code);
        heroes_.save(h);
        return item;
    }
    int sell(const std::string &name, std::size_t index) {
        auto h = getHero(name);
        int price = merchant_.sell(*h, h->getInventory().at(index));
        heroes_.save(h);
        return price;
    }
    auto getJournal(const std::string &name) const {
        return journal_->getEntries(name);
    }
};
} // namespace lab3
```

Так, хорошо, теперь исключение о нехватке золота.

В `Hero::spendGold` используем ошибку нехватки золота. Проверка при этом не меняется. Еще вынесем прибавку к урону за уровень: она понадобится и при ударе, и когда игрок захочет посмотреть характеристики героя.

Полностью это изменение выглядит так в `labs/lab3/hero/hero.hpp`:

```cpp
#pragma once
#include "defense/damage_handler.hpp"
#include "progress/achievement.hpp"

#include <memory>
#include <string>
#include <vector>

#include "combat/combatant.hpp"
#include "combat/hit.hpp"
#include "hero/hero_class.hpp"
#include "item/armor.hpp"
#include "item/item.hpp"
#include "item/weapon.hpp"
#include "kit/starter_kit_factory.hpp"

namespace lab3 {

class Hero : public Combatant {
  public:
    // внутренний класс билдер - чтобы удобно и безопасно создавать героев
    class Builder {
      public:
        Builder &setName(std::string name);

        Builder &setHeroClass(const HeroClass &heroClass);

        Builder &setWeapon(std::shared_ptr<Weapon> weapon);

        Builder &setArmor(std::shared_ptr<Armor> armor);

        // берет оружие и броню из стартового набора
        Builder &setStarterKit(const StarterKitFactory &starterKit);

        Builder &setLevel(int level);

        Builder &setGold(int gold);
        Builder &setExperience(int value) {
            experience_ = value;
            return *this;
        }
        Builder &setInventory(std::vector<std::shared_ptr<Item>> items) {
            inventory_ = std::move(items);
            return *this;
        }
        Builder &setAchievements(std::vector<const Achievement *> items) {
            achievements_ = std::move(items);
            return *this;
        }

        // перед созданием героя проверяем, что все обязательные поля заполнены корректно
        Hero build() const;

      private:
        // герою нужен доступ к полям строителя
        friend class Hero;

        std::string name_;
        const HeroClass *heroClass_ = nullptr;
        std::shared_ptr<Weapon> weapon_;
        std::shared_ptr<Armor> armor_;
        // необязательные поля сразу получают значения по умолчанию
        int level_ = 1;
        int gold_ = STARTING_GOLD;
        int experience_ = 0;
        std::vector<std::shared_ptr<Item>> inventory_;
        std::vector<const Achievement *> achievements_;
    };

    // героя можно перемещать, но не копировать: копия делила бы с оригиналом все его предметы
    Hero(const Hero &) = delete;
    Hero &operator=(const Hero &) = delete;
    Hero(Hero &&) = default;
    Hero &operator=(Hero &&) = default;

    Hit rollDamage() override;

    Damage receiveHit(int damage) override;

    bool isAlive() const override;

    // поведение героя между экспедициями

    // перед каждой экспедицией герой успевает отдохнуть
    void rest();

    // начисляет опыт, возвращает количество полученных уровней
    int gainExperience(int amount);

    void addGold(int amount);

    void spendGold(int amount);

    void addItem(std::shared_ptr<Item> item);

    void removeItem(const std::shared_ptr<Item> &item);

    // экипирует предмет из инвентаря, снятый предмет возвращается в инвентарь
    void equip(const std::shared_ptr<Item> &item);

    // геттеры

    const std::string &getCode() const override;

    const std::string &getName() const override;

    int getHealth() const override;

    int getMaxHealth() const override;

    const HeroClass &getHeroClass() const;

    int getLevelDamageBonus() const { return (level_ - 1) * DAMAGE_PER_LEVEL; }
    int getLevel() const;

    int getExperience() const;

    int getExperienceToNextLevel() const;

    int getGold() const;

    const Weapon &getWeapon() const;

    const Armor &getArmor() const;

    const std::vector<std::shared_ptr<Item>> &getInventory() const;
    const std::vector<const Achievement *> &getAchievements() const {
        return achievements_;
    }
    bool unlock(const Achievement &achievement);

  private:
    static constexpr int MAX_NAME_LENGTH = 20;
    static constexpr int STARTING_GOLD = 50;
    static constexpr int HEALTH_PER_LEVEL = 15;
    static constexpr int DAMAGE_PER_LEVEL = 3;
    static constexpr int EXPERIENCE_PER_LEVEL = 100;

    // конструктор приватный и принимает в себя билдера, из которого и берет значения полей
    explicit Hero(const Builder &builder);

    std::string name_;
    const HeroClass *heroClass_;
    int level_;
    int experience_ = 0;
    int gold_;
    int health_;
    // предметы хранятся в shared_ptr: на один и тот же предмет могут ссылаться,
    // например, инвентарь героя и отчет об экспедиции, в котором он выпал
    std::shared_ptr<Weapon> weapon_;
    std::shared_ptr<Armor> armor_;
    std::vector<std::shared_ptr<Item>> inventory_;
    std::vector<const Achievement *> achievements_;
    std::unique_ptr<DamageHandler> defense_;
};

} // namespace lab3
```

А вот реализация методов в `labs/lab3/hero/hero.cpp`:

```cpp
#include "core/game_errors.hpp"
#include "hero/hero.hpp"

#include <algorithm>
#include <cmath>
#include <stdexcept>
#include <utility>

namespace lab3 {

namespace {

int utf8Length(const std::string &text) {
    int length = 0;
    for (unsigned char byte : text) {
        if ((byte & 0xC0) != 0x80) {
            length++;
        }
    }

    return length;
}

bool isBlank(const std::string &text) {
    return text.find_first_not_of(" \t\r\n") == std::string::npos;
}

} // namespace

// строитель

Hero::Builder &Hero::Builder::setName(std::string name) {
    name_ = std::move(name);
    return *this;
}

Hero::Builder &Hero::Builder::setHeroClass(const HeroClass &heroClass) {
    heroClass_ = &heroClass;
    return *this;
}

Hero::Builder &Hero::Builder::setWeapon(std::shared_ptr<Weapon> weapon) {
    weapon_ = std::move(weapon);
    return *this;
}

Hero::Builder &Hero::Builder::setArmor(std::shared_ptr<Armor> armor) {
    armor_ = std::move(armor);
    return *this;
}

Hero::Builder &Hero::Builder::setStarterKit(const StarterKitFactory &starterKit) {
    weapon_ = starterKit.createWeapon();
    armor_ = starterKit.createArmor();
    return *this;
}

Hero::Builder &Hero::Builder::setLevel(int level) {
    level_ = level;
    return *this;
}

Hero::Builder &Hero::Builder::setGold(int gold) {
    gold_ = gold;
    return *this;
}

Hero Hero::Builder::build() const {
    if (isBlank(name_)) {
        throw std::invalid_argument("У героя должно быть имя");
    }
    if (utf8Length(name_) > MAX_NAME_LENGTH) {
        throw std::invalid_argument("Имя героя не может быть длиннее " + std::to_string(MAX_NAME_LENGTH) +
                                    " символов");
    }
    if (heroClass_ == nullptr) {
        throw std::invalid_argument("Не выбран класс героя");
    }
    if (weapon_ == nullptr || armor_ == nullptr) {
        throw std::invalid_argument("Герою нужны оружие и броня");
    }
    if (level_ < 1) {
        throw std::invalid_argument("Уровень героя не может быть меньше 1");
    }
    if (gold_ < 0) {
        throw std::invalid_argument("Золота не может быть меньше нуля");
    }

    if (experience_ < 0)
        throw std::invalid_argument("Опыт не может быть отрицательным");
    return Hero(*this);
}

// герой

Hero::Hero(const Builder &builder)
    : name_(builder.name_), heroClass_(builder.heroClass_), level_(builder.level_),
      experience_(builder.experience_), gold_(builder.gold_), health_(0), weapon_(builder.weapon_),
      armor_(builder.armor_), inventory_(builder.inventory_) {
    for (auto a : builder.achievements_)
        unlock(*a);
    rest();
}

Hit Hero::rollDamage() {
    Hit hit = weapon_->rollDamage();
    return {hit.damage + getLevelDamageBonus(), hit.critical};
}

Damage Hero::receiveHit(int amount) {
    Damage damage(amount);
    defense_->handle(damage);
    health_ = std::max(0, health_ - damage.getAmount());
    return damage;
}

bool Hero::isAlive() const {
    return health_ > 0;
}

void Hero::rest() {
    health_ = getMaxHealth();
    defense_ = heroClass_->createDefense(*armor_, level_);
}

int Hero::gainExperience(int amount) {
    experience_ += amount;
    int levelsGained = 0;
    while (experience_ >= getExperienceToNextLevel()) {
        experience_ -= getExperienceToNextLevel();
        level_++;
        levelsGained++;
    }

    return levelsGained;
}

void Hero::addGold(int amount) {
    gold_ += amount;
}

void Hero::spendGold(int amount) {
    if (amount > gold_) {
        throw InsufficientGoldError("Не хватает золота: нужно " + std::to_string(amount) + ", есть " +
                                 std::to_string(gold_));
    }

    gold_ -= amount;
}

void Hero::addItem(std::shared_ptr<Item> item) {
    inventory_.push_back(std::move(item));
}

void Hero::removeItem(const std::shared_ptr<Item> &item) {
    auto position = std::find(inventory_.begin(), inventory_.end(), item);
    if (position == inventory_.end()) {
        throw std::invalid_argument("В инвентаре нет предмета " + item->getName());
    }

    inventory_.erase(position);
}

void Hero::equip(const std::shared_ptr<Item> &item) {
    // dynamic_pointer_cast вернет пустой указатель, если предмет другого типа
    if (auto newWeapon = std::dynamic_pointer_cast<Weapon>(item)) {
        removeItem(item);
        inventory_.push_back(weapon_);
        weapon_ = newWeapon;
    } else if (auto newArmor = std::dynamic_pointer_cast<Armor>(item)) {
        removeItem(item);
        inventory_.push_back(armor_);
        armor_ = newArmor;
        defense_ = heroClass_->createDefense(*armor_, level_);
    } else {
        throw std::invalid_argument("Предмет нельзя экипировать: " + item->getName());
    }
}

const std::string &Hero::getCode() const {
    return heroClass_->getCode();
}

const std::string &Hero::getName() const {
    return name_;
}

int Hero::getHealth() const {
    return health_;
}

int Hero::getMaxHealth() const {
    return heroClass_->getBaseHealth() + (level_ - 1) * HEALTH_PER_LEVEL;
}

const HeroClass &Hero::getHeroClass() const {
    return *heroClass_;
}

int Hero::getLevel() const {
    return level_;
}

int Hero::getExperience() const {
    return experience_;
}

int Hero::getExperienceToNextLevel() const {
    return level_ * EXPERIENCE_PER_LEVEL;
}

int Hero::getGold() const {
    return gold_;
}

const Weapon &Hero::getWeapon() const {
    return *weapon_;
}

const Armor &Hero::getArmor() const {
    return *armor_;
}

const std::vector<std::shared_ptr<Item>> &Hero::getInventory() const {
    return inventory_;
}

bool Hero::unlock(const Achievement &a) {
    if (std::find(achievements_.begin(), achievements_.end(), &a) != achievements_.end())
        return false;
    achievements_.push_back(&a);
    return true;
}
} // namespace lab3
```

### Защита героя на текущем уровне

Сколько у мага шансов уклониться от удара? На первом уровне — никаких, а с третьего — 10%. Игра уже учитывает это в бою. Теперь эти же числа понадобятся в интерфейсе, когда игрок откроет характеристики героя.

Откроем `labs/lab3/hero/hero_class.hpp`. Вынесем расчет из `createDefense` в методы `getEvasion` и `getBarrier`. Целиком заголовок будет выглядеть так:

```cpp
#pragma once
#include "defense/damage_handler.hpp"
#include "item/armor.hpp"

#include <memory>
#include <string>
#include <vector>

#include "item/item_catalog.hpp"
#include "kit/starter_kit_factory.hpp"

namespace lab3 {

// в C++ перечисление (enum) не может хранить данные, поэтому классы героя - это
// набор заранее созданных константных объектов, создать новые снаружи нельзя
class HeroClass {
  public:
    static const HeroClass WARRIOR;
    static const HeroClass RANGER;
    static const HeroClass MAGE;

    // все классы героя по порядку
    static const std::vector<const HeroClass *> &values();

    static const HeroClass &byCode(const std::string &code);

    // каждый класс сам знает свою фабрику стартового снаряжения
    std::unique_ptr<StarterKitFactory> getStarterKit(const ItemCatalog &catalog) const;

    const std::string &getCode() const;

    const std::string &getDisplayName() const;

    double getEvasion(int level = 1) const;
    int getBarrier(int level = 1) const;
    int getBaseHealth() const;
    std::unique_ptr<DamageHandler> createDefense(const Armor &armor, int level) const;

  private:
    // указатель на функцию, которая создает фабрику стартового снаряжения
    using StarterKitCreator = std::unique_ptr<StarterKitFactory> (*)(const ItemCatalog &);

    HeroClass(std::string code, std::string displayName, int baseHealth, StarterKitCreator starterKit);

    std::string code_;
    std::string displayName_;
    int baseHealth_;
    StarterKitCreator starterKit_;
};

} // namespace lab3
```

Сам расчет поместим в `labs/lab3/hero/hero_class.cpp`:

```cpp
#include "defense/armor_handler.hpp"
#include "defense/barrier_handler.hpp"
#include "defense/evasion_handler.hpp"
#include "hero/hero_class.hpp"

#include <utility>

#include "core/unknown_code_error.hpp"
#include "kit/mage_kit_factory.hpp"
#include "kit/ranger_kit_factory.hpp"
#include "kit/warrior_kit_factory.hpp"

namespace lab3 {

// лямбда без захвата превращается в обычный указатель на функцию
const HeroClass HeroClass::WARRIOR("warrior", "Воин", 120, [](const ItemCatalog &catalog) {
    return std::unique_ptr<StarterKitFactory>(std::make_unique<WarriorKitFactory>(catalog));
});

const HeroClass HeroClass::RANGER("ranger", "Следопыт", 100, [](const ItemCatalog &catalog) {
    return std::unique_ptr<StarterKitFactory>(std::make_unique<RangerKitFactory>(catalog));
});

const HeroClass HeroClass::MAGE("mage", "Маг", 85, [](const ItemCatalog &catalog) {
    return std::unique_ptr<StarterKitFactory>(std::make_unique<MageKitFactory>(catalog));
});

HeroClass::HeroClass(std::string code, std::string displayName, int baseHealth, StarterKitCreator starterKit)
    : code_(std::move(code)), displayName_(std::move(displayName)), baseHealth_(baseHealth),
      starterKit_(starterKit) {}

const std::vector<const HeroClass *> &HeroClass::values() {
    static const std::vector<const HeroClass *> all{&WARRIOR, &RANGER, &MAGE};
    return all;
}

const HeroClass &HeroClass::byCode(const std::string &code) {
    for (const HeroClass *heroClass : values()) {
        if (heroClass->code_ == code) {
            return *heroClass;
        }
    }

    throw UnknownCodeError("Класс героя", code);
}

std::unique_ptr<StarterKitFactory> HeroClass::getStarterKit(const ItemCatalog &catalog) const {
    return starterKit_(catalog);
}

const std::string &HeroClass::getCode() const {
    return code_;
}

const std::string &HeroClass::getDisplayName() const {
    return displayName_;
}

int HeroClass::getBaseHealth() const {
    return baseHealth_;
}

double HeroClass::getEvasion(int level) const {
    if (this == &RANGER) return 0.15;
    return this == &MAGE && level >= 3 ? 0.10 : 0;
}
int HeroClass::getBarrier(int level) const {
    if (this == &MAGE) return 30;
    if (this == &WARRIOR && level >= 3) return 20;
    return this == &RANGER && level >= 5 ? 15 : 0;
}
std::unique_ptr<DamageHandler> HeroClass::createDefense(const Armor &armor, int level) const {
    double evasion = getEvasion(level);
    int barrier = getBarrier(level);
    auto armorHandler = std::make_unique<ArmorHandler>(armor.getDefense());
    if (barrier > 0)
        armorHandler->setNext(std::make_unique<BarrierHandler>(barrier));
    if (evasion > 0) {
        auto first = std::make_unique<EvasionHandler>(evasion);
        first->setNext(std::move(armorHandler));
        return first;
    }
    return armorHandler;
}
} // namespace lab3
```

Когда игрок выбирает класс для нового героя, нам нужны стартовые характеристики. Вызовем методы без аргументов, и они вернут значения для первого уровня. Для уже созданного героя передадим в эти методы его уровень. Так и UI, и цепочка защиты получат одни и те же значения.

Хорошо, с исключениями разобрались, давайте также чуть дополним нашу экипировку.

### Характеристики оружия для сравнения предметов

Будущему фронтенд-клиенту понадобятся числа для сравнения характеристик предметов.

Сейчас часть этой информации доступна только внутри текстового описания. Разбирать строку вроде
"урон 14, шанс крита 40%" на клиенте будет не очень удобно, сделаем чуть по-другому.

Добавим метод `getCriticalChance` в `labs/lab3/item/bow.hpp`. Он только читает характеристику и отдает ее вовне, что-то такое:

```cpp
#pragma once

#include <memory>
#include <string>

#include "item/weapon.hpp"

namespace lab3 {

class Bow : public Weapon {
public:
    Bow(std::string code, std::string name, int basePrice, int damage, double criticalChance);

    double getCriticalChance() const { return criticalChance_; }
    Hit rollDamage() const override;

    std::unique_ptr<Item> clone() const override;

    std::string getDescription() const override;

private:
    static constexpr int CRITICAL_MULTIPLIER = 2;

    double criticalChance_;
};

}  // namespace lab3
```

У посоха в `labs/lab3/item/staff.hpp` минимальный и максимальный урон уже вычисляются. Сделаем их доступными снаружи. Сами формулы не меняем. Получается так:

```cpp
#pragma once

#include <memory>
#include <string>

#include "item/weapon.hpp"

namespace lab3 {

// урон посоха непредсказуем: он может быть как больше, так и меньше базового
class Staff : public Weapon {
public:
    Staff(std::string code, std::string name, int basePrice, int damage, double scatter);

    Hit rollDamage() const override;

    std::unique_ptr<Item> clone() const override;

    std::string getDescription() const override;

    int getMinDamage() const;

    int getMaxDamage() const;

private:
    double scatter_;
};

}  // namespace lab3
```

На этом подготовка существующих классов завершена! Все остальное проходит проверку временем и не требует адаптации и расширения, мы сможем
использовать это все как есть, просто добавив новый контракт входа. Это не может не радовать.

Приступим же к этому добавлению, весь остальной код нашего API будем добавлять в `labs/lab6`.

## Проектируем API

В нашей игре клиентом будет браузер. Когда игрок выберет героя, браузер попросит у сервера его данные и покажет, что лежит в инвентаре. Сервер отвечает за правила игры и сохранения. Например, при продаже именно он проверит, есть ли предмет в инвентаре, и начислит золото.

Общаться они будут по протоколу HTTP. Когда игрок откроет список героев, браузер отправит на сервер запрос `GET /api/v1/heroes`,
то есть попросит сервер вернуть список героев. Сервер достанет героев из хранилища сохранений и отправит HTTP-ответ с кодом `200 OK`
и списком героев в JSON. Этот формат мы уже использовали для сохранений. Для браузера сможем выбрать свой набор полей.

Супер, тут +- разобрались, далее, прежде чем писать контроллеры,
давайте пропишем контракт (состав) нашего API, то есть какие действия будут доступны клиенту и какие данные мы будем ему отдавать.

### От сценариев к ресурсам

Начнем с пользовательского пути, обычно проще всего отталкиваться именно от этого. При игре пользователь будет выполнять примерно такие действия:

1. Получить классы героев и стартовое снаряжение.
2. Создать героя или выбрать существующего.
3. Посмотреть характеристики, инвентарь и экипировку.
4. Выбрать локацию и тактику, провести экспедицию.
5. Увидеть результат боя и награды, открыть журнал.
6. Купить предмет, экипировать его, продать ненужное.

Ресурсы получим вот такие: герои, классы героев, локации, тактики, предметы, экспедиции.

Для покупки, продажи и смены экипировки заведем отдельные ручки. Например, при покупке клиент сообщает, какой предмет выбрал игрок. Цену сервер возьмет из магазина, сам спишет золото и положит покупку в инвентарь.

### REST и OpenAPI

Как из наших героев, предметов и экспедиций получается API? Как его строить?
Тут нам и пригодится **REST** — архитектурный стиль, в котором клиент работает с ресурсами по общим правилам.

Возьмем героев. Список всех героев — это ресурс, у него есть адрес `/api/v1/heroes`.
У каждого героя тоже есть свой адрес, выглядеть он будет как `/api/v1/heroes/{идентификатор героя}`, где идентификатор героя — уникальный
признак, позволяющий различать ресурсы друг от друга. Например: `/api/v1/heroes/Arthur` будет указывать на героя с именем
`Arthur`, и второго такого завести не получится.

Если браузер запросит героя по этому адресу, сервер вернет его представление. В нашей игре это JSON с уровнем, золотом и снаряжением героя.

А как сервер поймет, хочет игрок посмотреть список героев или добавить в него нового? Адрес-то будет одинаковый.

Для этого у HTTP-запроса есть метод. Когда игрок открывает список, браузер отправляет уже упомянутый `GET /api/v1/heroes`.
Когда создает героя, браузер отправляет `POST` на тот же адрес и передает имя и выбранный класс героя в теле запроса, тоже в виде JSON.

Сервер создает героя и возвращает его вместе с кодом `201 Created`.

А если что-то пошло не так? По первой цифре HTTP-статуса браузер поймет, чем закончился запрос. Коды `2xx` означают успех, а `4xx` — проблему с запросом клиента.
Скажем, если передать пустое имя героя, сервер вернет `400 Bad Request`, а если имя уже занято — `409 Conflict`. Если попробовать открыть героя, которого нет, получим `404 Not Found`.
Коды `5xx` означают ошибку на стороне сервера. Например, если при сохранении героя не удалось записать файл (криво настроен сервер), клиент получит `500 Internal Server Error`.

Какие еще методы бывают? Допустим, мы захотели дать игроку возможность редактировать сохранение. 
Через `PUT` можно было бы целиком заменить данные героя по его адресу, через `PATCH` — изменить отдельные поля, а через `DELETE` — удалить героя.

Есть и методы для других задач. Например, в ответ на `HEAD` сервер пришлет статус и заголовки, которые мы ожидаем от `GET` по тому же адресу, а тело ответа пропустит.
Через `OPTIONS` можно узнать, какие методы сервер поддерживает по этому адресу. В этой лабе для всех игровых ручек нам хватит `GET` и `POST`.

Скажем также, что часть запросов могут быть идемпотентными. Это значит, что повтор того же запроса не изменит данные на сервере.

Например, `GET` запросы идемпотентны по определению, что в целом логично, список героев можно запросить дважды, герои от этого не появятся и не исчезнут. 
`POST` же идемпотентным не является. Повторное создание героя заведет еще одного, а повторная покупка снова спишет золото. Ну либо выкинет ошибку.

Повтор `POST` можно сделать идемпотентным, применив ключ идемпотентности. Клиент может передать случайную строку, сервер запоминает по ней ответ и во второй раз отдает его, не выполняя действие. Тот же эффект дает `PUT` по постоянному адресу: два одинаковых запроса оставляют ресурс в одном состоянии. 
В этой лабе так не делаем, но имеем в виду, что так делать можно.

Подробнее о том, как устроен REST, можно прочитать [у автора этого стиля, Роя Филдинга](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm).
Это его диссертация, очевидно не самое легкое чтение, зато наиболее точное. Описание попроще можно найти, например, [в статье Яндекс Практикума](https://practicum.yandex.ru/blog/chto-takoe-rest-api-i-kak-rabotaet/) (не реклама).

А откуда клиент узнает, какие поля передать при создании героя и что придет в ответ? Для этого задокументируем контракт нашего API.

Опишем API с помощью **OpenAPI**. В описании будут адреса, методы, параметры запросов и возможные ответы. Когда напишем контроллеры и DTO, oat++ соберет по ним это описание и опубликует его по адресу `/openapi`. По нему Swagger UI поймет, какие операции показать и какие поля предложить для каждого запроса.

Для удобной работы с этим описанием используем **Swagger UI**.
На странице `/docs` благодаря ему можно будет выбрать операцию, заполнить запрос и увидеть ответ сервера, прямо в браузере.

### Адреса и HTTP-методы

У всех игровых ручек общий префикс `/api/v1`. Здесь `v1` — версия нашего контракта. Вот какие методы и адреса понадобятся клиенту:

| Метод и адрес                                      | Что делает                             | Успешный ответ                                     |
|----------------------------------------------------|----------------------------------------|----------------------------------------------------|
| `GET /api/v1/hero-classes`                         | Классы героев со стартовым снаряжением | `200`, массив классов                              |
| `GET /api/v1/locations`                            | Локации с рекомендуемым уровнем        | `200`, массив локаций                              |
| `GET /api/v1/tactics`                              | Тактики с описанием                    | `200`, массив тактик                               |
| `GET /api/v1/shop/items`                           | Ассортимент магазина                   | `200`, массив предметов                            |
| `GET /api/v1/heroes`                               | Сохраненные герои                      | `200`, массив героев                               |
| `POST /api/v1/heroes`                              | Создание героя                         | `201`, герой и заголовок `Location`                |
| `GET /api/v1/heroes/{heroName}`                    | Состояние выбранного героя             | `200`, герой                                       |
| `POST /api/v1/heroes/{heroName}/purchases`         | Покупка предмета                       | `200`, купленный предмет, изменение золота и герой |
| `POST /api/v1/heroes/{heroName}/sales`             | Продажа предмета                       | `200`, проданный предмет, изменение золота и герой |
| `POST /api/v1/heroes/{heroName}/equipment-changes` | Смена экипировки                       | `200`, предмет и герой                             |
| `POST /api/v1/heroes/{heroName}/expeditions`       | Поход в экспедицию                     | `200`, отчет и герой                               |
| `GET /api/v1/heroes/{heroName}/expeditions`        | Журнал с момента запуска сервера       | `200`, массив отчетов                              |

При создании героя сервер вернет `201 Created`. Адрес нового героя придет в заголовке `Location` — по нему можно сразу отправить `GET`.

При покупке клиенту нужен результат операции. Поэтому в ответ на `POST` сервер вернет `200 OK`, купленный предмет, изменение золота и обновленные данные героя.

### Идентификация ресурсов и общие соглашения

В текущей игре имя героя уникально и неизменяемо, поэтому используем именно его как идентификатор.

Обычно, конечно, ресурсы идентифицируются какими-то синтетическими данными, например, числовым ID или текстовым UUID. Но для наших 
задач подойдет и имя.

Для новых героев API принимает имена длиной до 20 символов: буквы, цифры, пробелы, дефис и подчеркивание.
Пустое имя запрещено. Регистр и пробелы значимы.

А что, если героя зовут `Маг Артур`? Чтобы подставить пробел и кириллицу в путь запроса, клиент использует процентное кодирование.

Пробел в нашем случае превращается в `%20`, а буква `М` — в `%D0%9C`. 

В Swagger UI достаточно ввести имя как есть, он сам его закодирует. 
На сервере параметр пути декодируется, так что в контроллер придет привычное `Маг Артур`. 
Подробнее об этом формате можно почитать [в справке MDN про процентное кодирование](https://developer.mozilla.org/ru/docs/Glossary/Percent-encoding).

Еще несколько важных правил нашего контракта:

* Поля JSON называем в `camelCase`, например `heroClassCode` и `inventoryIndex`.
* Коллекция — обычный JSON-массив. Если записей нет, возвращаем `[]`, а не `null` и не ошибку с кодом 404.
* Код класса или предмета — стабильная строка для программы, название — текст для человека.
* В ответах все объявленные поля присутствуют. Неприменимая числовая характеристика предмета имеет значение `null`.
* Сервер игнорирует незнакомые поля в JSON. Например, если при создании героя передать `gold`, герой все равно получит обычное стартовое золото.
* Если действие относится к конкретному герою, указываем его имя в пути запроса.

К последнему пункту возникает закономерный вопрос. Зачем каждый раз указывать героя, если игрок уже выбрал его в меню? 
Так работает один из принципов REST — **stateless**. 

Каждый запрос содержит все, что нужно серверу, чтобы понять, какое действие хочет выполнить клиент. Например, при покупке браузер отправляет `POST /api/v1/heroes/Arthur/purchases` и передает код предмета в теле запроса. 
Сервер сразу видит, кто покупает и что, даже если это первый запрос от этого браузера.

А как же сохранения? Золото и инвентарь — это состояние самого героя. Сервер хранит эти данные и при покупке проверяет, хватает ли у героя золота. 
А вот какой герой сейчас открыт у игрока в меню, помнит браузер. Поэтому можно открыть двух героев в разных вкладках, и покупка в каждой попадет к тому герою, чье имя указано в запросе.

### Как будут выглядеть данные

Запрос создания героя содержит только выбор пользователя:

```json
{
  "name": "Артур",
  "heroClassCode": "warrior"
}
```

В ответ сервер вернет информацию по созданному герою. 
Когда игрок купит предмет, он получит результат покупки и обновленного героя, а после экспедиции — отчет о походе и состояние героя с учетом наград. 
Так браузер сразу сможет показать, что изменилось.

### Ошибки — тоже часть контракта

При ошибке клиент получит HTTP-статус и JSON с причиной. 

Например, если герою не хватает золота на покупку, сервер вернет `409` с кодом `INSUFFICIENT_GOLD` и сообщением для игрока.

Пустой журнал экспедиций существующего героя дает `200 []`. Журнал несуществующего героя дает `404`.
Так клиент может отличить "экспедиций еще не было" от "выбранного героя не существует".

## Устройство приложения

Теперь понятно, что должен видеть клиент. Давайте наконец разберемся, где это реализовать.

Схема работы нашего приложения с учетом нового API будет примерно такая:

```mermaid
flowchart LR
    client["Браузер"] -->|HTTP-запрос| controller["Контроллер"]
    controller --> service["GameApiService"]
    service --> facade["GameFacade"]
    console["Терминал"] --> facade
    facade --> game["Игра и хранилище"]
    service -.->|DTO ответа| controller
    controller -.->|HTTP-ответ| client
```

Контроллер получает параметры, валидирует DTO и формирует HTTP-ответ.

Перед продажей предмета, например, `GameApiService` проверяет входные данные и передает вызов фасаду. Когда фасад закончит, `ApiMapper` перенесет нужные клиенту поля из игровых объектов в DTO (Data Transfer Object).

Почему не возвращать `Hero` напрямую? У героя есть ссылки на оружие, цепочку защиты и другие внутренние объекты.
Их устройство не должно определять публичный JSON. DTO задает ровно те данные, которые нужны клиенту.

Разграничения доступа у нас нет. Ни входа, ни проверки, что запрос пришел от владельца героя. Поэтому любой клиент, который может подключиться к серверу, может выбрать любого сохраненного героя.

## Подключаем oat++

Давайте переходить к реализации. HTTP-запросы примет фреймворк oat++, а описание API и страницу Swagger UI подключит модуль oatpp-swagger. Контракт соберется из контроллеров и макросов DTO.

Откроем `CMakeLists.txt` в корне проекта. После `add_subdirectory(labs/lab3)` добавим еще одну строку:

```cmake
add_subdirectory(labs/lab6)
```

В шестой лабе у сервера своя цель сборки. Настроим ее в `labs/lab6/CMakeLists.txt`:

```cmake
include(FetchContent)
# oat++ 1.3.0 объявляет cmake_minimum_required(3.1), CMake 4 это уже не принимает
if(CMAKE_VERSION VERSION_GREATER_EQUAL 4.0)
    set(CMAKE_POLICY_VERSION_MINIMUM 3.5)
endif()
set(OATPP_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(OATPP_INSTALL OFF CACHE BOOL "" FORCE)
FetchContent_Declare(oatpp
    GIT_REPOSITORY https://github.com/oatpp/oatpp.git
    GIT_TAG 1.3.0
    GIT_SHALLOW TRUE)
FetchContent_MakeAvailable(oatpp)
set(OATPP_MODULES_LOCATION CUSTOM CACHE STRING "" FORCE)
set(OATPP_DIR_SRC "${oatpp_SOURCE_DIR}/src" CACHE PATH "" FORCE)
set(OATPP_DIR_LIB "${oatpp_BINARY_DIR}/src" CACHE PATH "" FORCE)
FetchContent_Declare(oatpp-swagger
    GIT_REPOSITORY https://github.com/oatpp/oatpp-swagger.git
    GIT_TAG 1.3.0
    GIT_SHALLOW TRUE)
FetchContent_MakeAvailable(oatpp-swagger)
FetchContent_Declare(swagger_ui
    URL https://registry.npmjs.org/swagger-ui-dist/-/swagger-ui-dist-5.36.0.tgz
    URL_HASH SHA512=2edebf29bd205e62dd89a6cb86fb28e157493fd57ba89581d33874833797515dfe08c393ccc9afa494525cdec40237f08b1c26a22f5ecc36cb1e27b10bb940f4)
FetchContent_MakeAvailable(swagger_ui)
set(swagger_assets "${CMAKE_CURRENT_BINARY_DIR}/swagger-ui")
file(COPY "${swagger_ui_SOURCE_DIR}/" DESTINATION "${swagger_assets}")
configure_file(docs.html "${swagger_assets}/index.html" COPYONLY)
FetchContent_Declare(utf8proc
    GIT_REPOSITORY https://github.com/JuliaStrings/utf8proc.git
    GIT_TAG v2.10.0
    GIT_SHALLOW TRUE)
FetchContent_MakeAvailable(utf8proc)
get_target_property(game_sources lab3 SOURCES)
list(FILTER game_sources EXCLUDE REGEX "(^|/)main[.]cpp$")
add_executable(lab6 server.cpp ${game_sources})
target_include_directories(lab6 PRIVATE ../lab3)
target_compile_definitions(lab6 PRIVATE "OATPP_SWAGGER_RES_PATH=\"${swagger_assets}\"")
target_link_libraries(lab6 PRIVATE oatpp oatpp-swagger utf8proc nlohmann_json::nlohmann_json)
if(MSVC)
    # шаблоны oat++ не влезают в обычный объектный файл, иначе MSVC пишет C1128
    target_compile_options(lab6 PRIVATE /bigobj)
endif()
```

CMake скачает oat++ и oatpp-swagger с тега `1.3.0`. `GIT_SHALLOW` забирает только этот тег, без всей истории репозитория. Модуль swagger по умолчанию ищет уже установленный oat++ через `find_package`. У нас библиотека только что собралась рядом, поэтому `OATPP_MODULES_LOCATION` равен `CUSTOM`, а `OATPP_DIR_SRC` и `OATPP_DIR_LIB` указывают на ее исходники и результат сборки.

На CMake 4 и новее перед загрузкой задаем `CMAKE_POLICY_VERSION_MINIMUM`. В oat++ 1.3.0 стоит `cmake_minimum_required(3.1)`, и новый CMake такие проекты сам уже не конфигурирует.

На Visual Studio шаблоны oat++ не влезают в обычный объектный файл, компилятор останавливается с ошибкой C1128. Флаг `/bigobj` поднимает этот лимит. Для тестовой цели ниже он тоже нужен.

utf8proc пригодится для проверки букв и цифр в имени героя. nlohmann/json и GoogleTest у нас уже есть из прошлых лаб. В новую цель сборки включаем игровые классы из третьей лабы. Старую точку входа оставляем консоли.

CMake скачает готовые стили и скрипты Swagger UI. Рядом с ними положим свою страницу, на которой укажем адрес описания API и включим редактирование запросов. Создадим `labs/lab6/docs.html`:

```html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Документация API игры</title>
  <link rel="stylesheet" href="/swagger-ui.css">
</head>
<body>
  <div id="swagger-ui"></div>
  <script src="/swagger-ui-bundle.js"></script>
  <script>
    SwaggerUIBundle({url: "/openapi", dom_id: "#swagger-ui", tryItOutEnabled: true});
  </script>
</body>
</html>
```

Путь к получившейся папке передадим серверу через `OATPP_SWAGGER_RES_PATH`.

SQLite сейчас не подключаем. В следующей лабе тот же oat++ состыкуется с oatpp-sqlite. А как же наши файловые сохранения? nlohmann/json остается и для них. Переписывать хранилище на другой сериализатор не будем, пусть остается как есть.

Отлично, зависимости подключили, теперь давайте приступим к написанию кода.

## Описываем запросы и ответы

### DTO запросов

В `labs/lab6/dto.hpp` соберем DTO запросов. Отдельный файл на каждый маленький запрос не заводим. Ответы допишем в этот же файл чуть ниже.

Макросы `DTO_INIT` и `DTO_FIELD` говорят oat++, как читать JSON и как описать поле в OpenAPI. Имя поля в структуре совпадает с именем в JSON, поэтому снаружи остается `camelCase`, например `heroClassCode` и `inventoryIndex`.

`DTO_FIELD_INFO` задает подпись для Swagger UI и помечает поле обязательным. Например, в документации будет видно, что при покупке нужно передать `itemCode`.

При продаже и экипировке клиент передает `inventoryIndex` — позицию предмета в текущем инвентаре. Отсчет начинается с нуля.

Почему обязательно проверять, передан ли `inventoryIndex`? Если клиент пропустит это поле, запрос не должен превратиться в продажу предмета под индексом ноль. Это ведь первый предмет в инвентаре. У oat++ пропущенное число остается пустым, а не нулем. Пустую строку и строку из одних пробелов тоже отвергнем сами, до вызова игрового метода.

Незнакомые поля сервер игнорирует. Если при создании героя передать `gold`, герой все равно получит обычное стартовое золото. За это отвечает настройка `allowUnknownFields` у разборщика JSON.

```cpp
#pragma once
#include "oatpp/core/Types.hpp"
#include "oatpp/core/macro/codegen.hpp"

#include OATPP_CODEGEN_BEGIN(DTO)

namespace lab6 {

class CreateHeroRequest : public oatpp::DTO {
    DTO_INIT(CreateHeroRequest, DTO)
    DTO_FIELD_INFO(name) {
        info->description = "Имя героя: до 20 символов, буквы, цифры, пробел, дефис и подчеркивание";
        info->required = true;
    }
    DTO_FIELD(oatpp::String, name);
    DTO_FIELD_INFO(heroClassCode) {
        info->description = "Код класса";
        info->required = true;
    }
    DTO_FIELD(oatpp::String, heroClassCode);
};

class PurchaseRequest : public oatpp::DTO {
    DTO_INIT(PurchaseRequest, DTO)
    DTO_FIELD_INFO(itemCode) {
        info->description = "Код предмета";
        info->required = true;
    }
    DTO_FIELD(oatpp::String, itemCode);
};

class InventoryRequest : public oatpp::DTO {
    DTO_INIT(InventoryRequest, DTO)
    DTO_FIELD_INFO(inventoryIndex) {
        info->description = "Индекс предмета в полученном инвентаре, начиная с нуля";
        info->required = true;
    }
    DTO_FIELD(oatpp::Int32, inventoryIndex);
};

class ExpeditionRequest : public oatpp::DTO {
    DTO_INIT(ExpeditionRequest, DTO)
    DTO_FIELD_INFO(locationCode) {
        info->description = "Код локации";
        info->required = true;
    }
    DTO_FIELD(oatpp::String, locationCode);
    DTO_FIELD_INFO(tacticCode) {
        info->description = "Код тактики";
        info->required = true;
    }
    DTO_FIELD(oatpp::String, tacticCode);
};
```

Супер, DTO запросов определили, теперь давайте определим DTO ответов нашего сервера.

### DTO ответов

Аналогично продолжим тот же `labs/lab6/dto.hpp`. Тут данные, которые сервер возвращает клиенту.

Неприменимое число предмета оставляем незаполненным. При `includeNullFields` сериализатор запишет его как `null`. Списки создаем всегда: пустой инвентарь уедет клиенту как `[]`, а не как `null`.

В поле `type` предмета клиент получит `weapon` или `armor`. Оба варианта видны в схеме, потому что поле описано в DTO, и Swagger UI возьмет его оттуда.

`code` в ошибке нужен браузеру, `message` можно показать игроку. Список `fields` для ошибок игры пустой.

```cpp
class EnchantmentResponse : public oatpp::DTO {
    DTO_INIT(EnchantmentResponse, DTO)
    DTO_FIELD(oatpp::String, code);
    DTO_FIELD(oatpp::String, name);
    DTO_FIELD(oatpp::Int32, bonusDamage);
    DTO_FIELD(oatpp::Float64, bonusDefense);
    DTO_FIELD(oatpp::Int32, bonusPrice);
};

class ItemResponse : public oatpp::DTO {
    DTO_INIT(ItemResponse, DTO)
    DTO_FIELD(oatpp::String, code);
    DTO_FIELD(oatpp::String, name);
    DTO_FIELD_INFO(type) { info->description = "weapon или armor"; }
    DTO_FIELD(oatpp::String, type);
    DTO_FIELD(oatpp::String, description);
    DTO_FIELD(oatpp::Int32, price);
    DTO_FIELD(oatpp::Int32, sellPrice);
    DTO_FIELD(oatpp::Int32, damage);
    DTO_FIELD(oatpp::Int32, minDamage);
    DTO_FIELD(oatpp::Int32, maxDamage);
    DTO_FIELD(oatpp::Float64, criticalChance);
    DTO_FIELD(oatpp::Float64, defense);
    DTO_FIELD(oatpp::List<oatpp::Object<EnchantmentResponse>>, enchantments);
};

class InventoryEntryResponse : public oatpp::DTO {
    DTO_INIT(InventoryEntryResponse, DTO)
    DTO_FIELD(oatpp::Int32, inventoryIndex);
    DTO_FIELD(oatpp::Object<ItemResponse>, item);
};

class AchievementResponse : public oatpp::DTO {
    DTO_INIT(AchievementResponse, DTO)
    DTO_FIELD(oatpp::String, code);
    DTO_FIELD(oatpp::String, name);
    DTO_FIELD(oatpp::String, description);
};

class HeroResponse : public oatpp::DTO {
    DTO_INIT(HeroResponse, DTO)
    DTO_FIELD(oatpp::String, name);
    DTO_FIELD(oatpp::String, heroClassCode);
    DTO_FIELD(oatpp::String, heroClassName);
    DTO_FIELD(oatpp::Int32, level);
    DTO_FIELD(oatpp::Int32, levelDamageBonus);
    DTO_FIELD(oatpp::Float64, evasion);
    DTO_FIELD(oatpp::Int32, barrier);
    DTO_FIELD(oatpp::Int32, health);
    DTO_FIELD(oatpp::Int32, maxHealth);
    DTO_FIELD(oatpp::Int32, experience);
    DTO_FIELD(oatpp::Int32, experienceToNextLevel);
    DTO_FIELD(oatpp::Int32, gold);
    DTO_FIELD(oatpp::Object<ItemResponse>, weapon);
    DTO_FIELD(oatpp::Object<ItemResponse>, armor);
    DTO_FIELD(oatpp::List<oatpp::Object<InventoryEntryResponse>>, inventory);
    DTO_FIELD(oatpp::List<oatpp::Object<AchievementResponse>>, achievements);
};

class HeroClassResponse : public oatpp::DTO {
    DTO_INIT(HeroClassResponse, DTO)
    DTO_FIELD(oatpp::String, code);
    DTO_FIELD(oatpp::String, name);
    DTO_FIELD(oatpp::Int32, baseHealth);
    DTO_FIELD(oatpp::Float64, evasion);
    DTO_FIELD(oatpp::Int32, barrier);
    DTO_FIELD(oatpp::List<oatpp::Object<ItemResponse>>, starterKit);
};

class LocationResponse : public oatpp::DTO {
    DTO_INIT(LocationResponse, DTO)
    DTO_FIELD(oatpp::String, code);
    DTO_FIELD(oatpp::String, name);
    DTO_FIELD(oatpp::Int32, recommendedLevel);
};

class TacticResponse : public oatpp::DTO {
    DTO_INIT(TacticResponse, DTO)
    DTO_FIELD(oatpp::String, code);
    DTO_FIELD(oatpp::String, name);
    DTO_FIELD(oatpp::String, description);
};

class TradeResponse : public oatpp::DTO {
    DTO_INIT(TradeResponse, DTO)
    DTO_FIELD(oatpp::Object<ItemResponse>, item);
    DTO_FIELD(oatpp::Int32, goldChange);
    DTO_FIELD(oatpp::Object<HeroResponse>, hero);
};

class EquipmentChangeResponse : public oatpp::DTO {
    DTO_INIT(EquipmentChangeResponse, DTO)
    DTO_FIELD(oatpp::Object<ItemResponse>, item);
    DTO_FIELD(oatpp::Object<HeroResponse>, hero);
};

class ParticipantResponse : public oatpp::DTO {
    DTO_INIT(ParticipantResponse, DTO)
    DTO_FIELD(oatpp::String, code);
    DTO_FIELD(oatpp::String, name);
    DTO_FIELD(oatpp::Int32, maxHealth);
};

class BattleEventResponse : public oatpp::DTO {
    DTO_INIT(BattleEventResponse, DTO)
    DTO_FIELD(oatpp::Int32, round);
    DTO_FIELD(oatpp::String, type);
    DTO_FIELD(oatpp::String, source);
    DTO_FIELD(oatpp::String, target);
    DTO_FIELD(oatpp::Int32, amount);
    DTO_FIELD(oatpp::Int32, targetHealthAfter);
};

class BattleResponse : public oatpp::DTO {
    DTO_INIT(BattleResponse, DTO)
    DTO_FIELD(oatpp::Object<ParticipantResponse>, hero);
    DTO_FIELD(oatpp::Object<ParticipantResponse>, enemy);
    DTO_FIELD(oatpp::String, outcome);
    DTO_FIELD(oatpp::List<oatpp::Object<BattleEventResponse>>, events);
};

class RewardsResponse : public oatpp::DTO {
    DTO_INIT(RewardsResponse, DTO)
    DTO_FIELD(oatpp::Int32, experience);
    DTO_FIELD(oatpp::Int32, gold);
    DTO_FIELD(oatpp::List<oatpp::Object<ItemResponse>>, loot);
    DTO_FIELD(oatpp::Int32, levelsGained);
};

class ExpeditionResponse : public oatpp::DTO {
    DTO_INIT(ExpeditionResponse, DTO)
    DTO_FIELD(oatpp::String, seed);
    DTO_FIELD(oatpp::String, locationCode);
    DTO_FIELD(oatpp::String, tacticCode);
    DTO_FIELD(oatpp::Object<BattleResponse>, battle);
    DTO_FIELD(oatpp::Object<RewardsResponse>, rewards);
};

class ExpeditionResultResponse : public oatpp::DTO {
    DTO_INIT(ExpeditionResultResponse, DTO)
    DTO_FIELD(oatpp::Object<ExpeditionResponse>, expedition);
    DTO_FIELD(oatpp::Object<HeroResponse>, hero);
};

class FieldError : public oatpp::DTO {
    DTO_INIT(FieldError, DTO)
    DTO_FIELD(oatpp::String, field);
    DTO_FIELD(oatpp::String, message);
};

class ApiError : public oatpp::DTO {
    DTO_INIT(ApiError, DTO)
    DTO_FIELD(oatpp::String, code);
    DTO_FIELD(oatpp::String, message);
    DTO_FIELD(oatpp::List<oatpp::Object<FieldError>>, fields);
};

}

#include OATPP_CODEGEN_END(DTO)
```

Подробнее про макросы DTO — [в документации oat++](https://oatpp.io/docs/components/dto/).

### Преобразование игровых объектов в DTO

Допустим, клиент запросил данные героя. Фасад вернет `std::shared_ptr<Hero>`, а клиенту мы обещали `HeroResponse`. Давайте напишем в `labs/lab6/mapper.hpp` маппер, который соберет такой ответ:

```cpp
#pragma once
#include "dto.hpp"
#include "game/game_facade.hpp"
#include "item/bow.hpp"
#include "item/staff.hpp"
#include <utility>
namespace lab6 {
using namespace lab3;
template<class Range, class Fn> auto mapList(const Range& values, Fn convert) {
    using Item = decltype(convert(*values.begin()));
    auto result = oatpp::List<Item>::createShared();
    for (const auto& value : values) result->push_back(convert(value));
    return result;
}
class ApiMapper {
    GameFacade &game;
public:
    explicit ApiMapper(GameFacade &game) : game(game) {}

    oatpp::Object<EnchantmentResponse> enchantment(const Enchantment& x) const {
        auto dto = EnchantmentResponse::createShared();
        dto->code = x.code;
        dto->name = x.name;
        dto->bonusDamage = x.bonusDamage;
        dto->bonusDefense = x.bonusDefense;
        dto->bonusPrice = x.bonusPrice;
        return dto;
    }

    oatpp::Object<ItemResponse> item(const Item& x) const {
        const auto* w = dynamic_cast<const Weapon*>(&x);
        const auto* s = dynamic_cast<const Staff*>(&x);
        const auto* b = dynamic_cast<const Bow*>(&x);
        const auto* a = dynamic_cast<const Armor*>(&x);
        auto dto = ItemResponse::createShared();
        dto->code = x.getCode();
        dto->name = x.getName();
        dto->type = w ? "weapon" : "armor";
        dto->description = x.getDescription();
        dto->price = x.getPrice();
        dto->sellPrice = game.getSellPrice(x);
        if (w) dto->damage = w->getDamage();
        if (s) {
            dto->minDamage = s->getMinDamage();
            dto->maxDamage = s->getMaxDamage();
        } else if (w) {
            dto->minDamage = w->getDamage();
            dto->maxDamage = w->getDamage();
        }
        if (b) dto->criticalChance = b->getCriticalChance();
        if (a) dto->defense = a->getDefense();
        dto->enchantments = mapList(x.getEnchantments(), [&](const auto& value) { return enchantment(*value); });
        return dto;
    }

    oatpp::Object<AchievementResponse> achievement(const Achievement& x) const {
        auto dto = AchievementResponse::createShared();
        dto->code = x.code;
        dto->name = x.displayName;
        dto->description = x.description;
        return dto;
    }

    oatpp::Object<HeroResponse> hero(const Hero& x) const {
        auto entries = oatpp::List<oatpp::Object<InventoryEntryResponse>>::createShared();
        for (const auto& value : x.getInventory()) {
            auto entry = InventoryEntryResponse::createShared();
            entry->inventoryIndex = static_cast<int>(entries->size());
            entry->item = item(*value);
            entries->push_back(entry);
        }
        auto dto = HeroResponse::createShared();
        dto->name = x.getName();
        dto->heroClassCode = x.getHeroClass().getCode();
        dto->heroClassName = x.getHeroClass().getDisplayName();
        dto->level = x.getLevel();
        dto->levelDamageBonus = x.getLevelDamageBonus();
        dto->evasion = x.getHeroClass().getEvasion(x.getLevel());
        dto->barrier = x.getHeroClass().getBarrier(x.getLevel());
        dto->health = x.getHealth();
        dto->maxHealth = x.getMaxHealth();
        dto->experience = x.getExperience();
        dto->experienceToNextLevel = x.getExperienceToNextLevel();
        dto->gold = x.getGold();
        dto->weapon = item(x.getWeapon());
        dto->armor = item(x.getArmor());
        dto->inventory = entries;
        dto->achievements = mapList(x.getAchievements(), [&](const auto& value) { return achievement(*value); });
        return dto;
    }

    oatpp::Object<HeroClassResponse> heroClass(const HeroClass& x) const {
        auto dto = HeroClassResponse::createShared();
        dto->code = x.getCode();
        dto->name = x.getDisplayName();
        dto->baseHealth = x.getBaseHealth();
        dto->evasion = x.getEvasion();
        dto->barrier = x.getBarrier();
        dto->starterKit = mapList(game.getStarterKit(x.getCode()), [&](const auto& value) { return item(*value); });
        return dto;
    }

    oatpp::Object<LocationResponse> location(const Location& x) const {
        auto dto = LocationResponse::createShared();
        dto->code = x.getCode();
        dto->name = x.getDisplayName();
        dto->recommendedLevel = x.getRecommendedLevel();
        return dto;
    }

    oatpp::Object<TacticResponse> tactic(const Tactic& x) const {
        auto dto = TacticResponse::createShared();
        dto->code = x.getCode();
        dto->name = x.getDisplayName();
        dto->description = x.getDescription();
        return dto;
    }

    oatpp::Object<ParticipantResponse> participant(const Participant& x) const {
        auto dto = ParticipantResponse::createShared();
        dto->code = x.code;
        dto->name = x.name;
        dto->maxHealth = x.maxHealth;
        return dto;
    }

    oatpp::Object<BattleEventResponse> event(const BattleEvent& x) const {
        const char* eventCodes[] = {"hit","critical_hit","power_strike","defend","evade","absorb","death"};
        const char* sideCodes[] = {"hero","enemy"};
        auto dto = BattleEventResponse::createShared();
        dto->round = x.round;
        dto->type = eventCodes[static_cast<int>(x.type)];
        dto->source = sideCodes[static_cast<int>(x.source)];
        dto->target = sideCodes[static_cast<int>(x.target)];
        dto->amount = x.amount;
        dto->targetHealthAfter = x.targetHealthAfter;
        return dto;
    }

    oatpp::Object<BattleResponse> battle(const BattleReport& x) const {
        auto dto = BattleResponse::createShared();
        dto->hero = participant(x.hero);
        dto->enemy = participant(x.enemy);
        dto->outcome = x.outcome == Outcome::VICTORY ? "victory" : "defeat";
        dto->events = mapList(x.events, [&](const auto& value) { return event(value); });
        return dto;
    }

    oatpp::Object<RewardsResponse> rewards(const Rewards& x) const {
        auto dto = RewardsResponse::createShared();
        dto->experience = x.experience;
        dto->gold = x.gold;
        dto->loot = oatpp::List<oatpp::Object<ItemResponse>>::createShared();
        if (x.loot) dto->loot->push_back(item(*x.loot));
        dto->levelsGained = x.levelsGained;
        return dto;
    }

    oatpp::Object<TradeResponse> toTradeResponse(const Item& tradedItem, int goldChange, oatpp::Object<HeroResponse> hero) const {
        auto dto = TradeResponse::createShared();
        dto->item = item(tradedItem);
        dto->goldChange = goldChange;
        dto->hero = std::move(hero);
        return dto;
    }

    oatpp::Object<EquipmentChangeResponse> toEquipmentChangeResponse(const Item& equippedItem, oatpp::Object<HeroResponse> hero) const {
        auto dto = EquipmentChangeResponse::createShared();
        dto->item = item(equippedItem);
        dto->hero = std::move(hero);
        return dto;
    }

    oatpp::Object<ExpeditionResponse> expedition(const ExpeditionReport& x) const {
        auto dto = ExpeditionResponse::createShared();
        dto->seed = std::to_string(x.seed);
        dto->locationCode = x.locationCode;
        dto->tacticCode = x.tacticCode;
        dto->battle = battle(x.battle);
        dto->rewards = rewards(x.rewards);
        return dto;
    }

    oatpp::Object<ExpeditionResultResponse> toExpeditionResultResponse(const ExpeditionReport& report, oatpp::Object<HeroResponse> hero) const {
        auto dto = ExpeditionResultResponse::createShared();
        dto->expedition = expedition(report);
        dto->hero = std::move(hero);
        return dto;
    }
};
}
```

Из зависимостей у маппера только фасад: через него берем цену продажи и стартовый комплект класса. Где нужно посчитать цену или превратить один предмет в список добычи, правило задаем сами. Остальные поля oat++ сам переложит в JSON по макросам рядом со структурой.

## Добавляем API-сервис

Перед созданием сервиса давайте заведем исключение под случай, когда под переданным индексом нет предмета.

Отлично, теперь давайте напишем сам `GameApiService`. Через него контроллеры будут обращаться к игровому фасаду. При продаже он проверит запрос, вызовет метод фасада и вернет результат вместе с обновленными данными героя. Разместим сервис в `labs/lab6/service.hpp`:

```cpp
#pragma once
#include "mapper.hpp"
#include <filesystem>
namespace lab6 {
struct InventoryIndex : std::runtime_error { InventoryIndex() : runtime_error("Нет предмета с таким индексом") {} };
class GameApiService {
    GameFacade game;
    ApiMapper mapper;
public:
    explicit GameApiService(const std::filesystem::path& file) : game(file), mapper(game) {}
    oatpp::List<oatpp::Object<HeroClassResponse>> classes() {
        return mapList(game.getHeroClasses(), [&](const auto& x){ return mapper.heroClass(*x); });
    }

    oatpp::List<oatpp::Object<LocationResponse>> locations() {
        return mapList(game.getLocations(), [&](const auto& x){ return mapper.location(*x); });
    }

    oatpp::List<oatpp::Object<TacticResponse>> tactics() {
        return mapList(game.getTactics(), [&](const auto& x){ return mapper.tactic(*x); });
    }

    oatpp::List<oatpp::Object<ItemResponse>> shop() {
        return mapList(game.getShowcase(), [&](const auto& x){ return mapper.item(*x); });
    }

    oatpp::List<oatpp::Object<HeroResponse>> heroes() {
        return mapList(game.getHeroes(), [&](const auto& x){ return mapper.hero(*x); });
    }

    oatpp::Object<HeroResponse> create(const oatpp::Object<CreateHeroRequest>& q) {
        auto created = game.createHero(*q->name, *q->heroClassCode);
        return mapper.hero(*created);
    }

    oatpp::Object<HeroResponse> hero(const std::string& name) {
        return mapper.hero(*game.getHero(name));
    }

    oatpp::Object<TradeResponse> buy(const std::string& name, const oatpp::Object<PurchaseRequest>& q) {
        auto item = game.buy(name, *q->itemCode);
        return mapper.toTradeResponse(*item, -item->getPrice(), hero(name));
    }

    std::shared_ptr<Item> checkInventory(const std::string& name, const oatpp::Object<InventoryRequest>& q) {
        auto h = game.getHero(name);
        auto index = static_cast<int>(*q->inventoryIndex);
        if (index < 0 || static_cast<size_t>(index) >= h->getInventory().size()) throw InventoryIndex();
        return h->getInventory()[index];
    }

    oatpp::Object<TradeResponse> sell(const std::string& name, const oatpp::Object<InventoryRequest>& q) {
        auto item = checkInventory(name, q);
        auto price = game.sell(name, static_cast<size_t>(*q->inventoryIndex));
        return mapper.toTradeResponse(*item, price, hero(name));
    }

    oatpp::Object<EquipmentChangeResponse> equip(const std::string& name, const oatpp::Object<InventoryRequest>& q) {
        checkInventory(name, q);
        auto item = game.equip(name, static_cast<size_t>(*q->inventoryIndex));
        return mapper.toEquipmentChangeResponse(*item, hero(name));
    }

    oatpp::Object<ExpeditionResultResponse> explore(const std::string& name, const oatpp::Object<ExpeditionRequest>& q) {
        auto report = game.explore(name, *q->locationCode, *q->tacticCode);
        return mapper.toExpeditionResultResponse(report, hero(name));
    }

    oatpp::List<oatpp::Object<ExpeditionResponse>> journal(const std::string& name) {
        game.getHero(name);
        return mapList(game.getJournal(name), [&](const auto& x){ return mapper.expedition(x); });
    }
};
}
```

В целом наш сервис это просто прослойка над фасадом. С небольшой дополнительной логикой при продаже предмета из инвентаря.

Сервис и мьютекс создает `startServer` и хранит их внутри запущенного приложения. Контроллер получает ссылки на этот экземпляр.

Хорошо, сервис написан, переходим к контроллерам, которые будут принимать запросы клиентов.

## Пишем HTTP-контроллеры

Разделим запросы между тремя группами ручек. Первая возвращает игровой каталог, вторая отвечает за героев, третья — за игровые действия. Все они живут в одном `labs/lab6/controllers.hpp`.

Контроллер oat++ — класс-наследник `ApiController`. Макрос `ENDPOINT` связывает метод и путь с функцией. Макрос `ENDPOINT_INFO` добавляет подпись, группу и схему ответа: по ним Swagger UI соберет страницу документации. Подробнее о макросах — [в документации oat++](https://oatpp.io/docs/components/api-controller/).

### Игровой каталог

Из каталога клиент узнает, какие классы героев, локации и тактики доступны игроку и что можно купить в магазине.

Начнем `labs/lab6/controllers.hpp` с каталога. Общий метод `call` и проверки полей допишем в следующем разделе, когда соберем обработку ошибок. Пока ручки просто его вызывают.

```cpp
#pragma once
#include "http.hpp"
#include "oatpp-swagger/Controller.hpp"
#include "oatpp-swagger/Resources.hpp"
#include "oatpp/core/macro/codegen.hpp"
#include "oatpp/web/server/api/ApiController.hpp"
#include <mutex>

namespace lab6 {

class GameController : public oatpp::web::server::api::ApiController {
    GameApiService& game;
    std::mutex& lock;
public:
    GameController(const std::shared_ptr<oatpp::data::mapping::ObjectMapper>& objectMapper, GameApiService& game, std::mutex& lock)
        : oatpp::web::server::api::ApiController(objectMapper), game(game), lock(lock) {
    }
    static std::shared_ptr<GameController> createShared(const std::shared_ptr<oatpp::data::mapping::ObjectMapper>& objectMapper,
                                                        GameApiService& game, std::mutex& lock) {
        return std::make_shared<GameController>(objectMapper, game, lock);
    }

#include OATPP_CODEGEN_BEGIN(ApiController)
    ENDPOINT_INFO(heroClasses) {
        info->summary = "Классы героев и стартовое снаряжение";
        info->addTag("Игровой каталог");
        info->addResponse<oatpp::List<oatpp::Object<HeroClassResponse>>>(Status::CODE_200, "application/json");
    }
    ENDPOINT("GET", "/api/v1/hero-classes", heroClasses) {
        return call([&] { return createDtoResponse(Status::CODE_200, game.classes()); });
    }
    ENDPOINT_INFO(locations) {
        info->summary = "Локации и рекомендуемые уровни";
        info->addTag("Игровой каталог");
        info->addResponse<oatpp::List<oatpp::Object<LocationResponse>>>(Status::CODE_200, "application/json");
    }
    ENDPOINT("GET", "/api/v1/locations", locations) {
        return call([&] { return createDtoResponse(Status::CODE_200, game.locations()); });
    }
    ENDPOINT_INFO(tactics) {
        info->summary = "Тактики боя";
        info->addTag("Игровой каталог");
        info->addResponse<oatpp::List<oatpp::Object<TacticResponse>>>(Status::CODE_200, "application/json");
    }
    ENDPOINT("GET", "/api/v1/tactics", tactics) {
        return call([&] { return createDtoResponse(Status::CODE_200, game.tactics()); });
    }
    ENDPOINT_INFO(shop) {
        info->summary = "Ассортимент магазина";
        info->addTag("Игровой каталог");
        info->addResponse<oatpp::List<oatpp::Object<ItemResponse>>>(Status::CODE_200, "application/json");
    }
    ENDPOINT("GET", "/api/v1/shop/items", shop) {
        return call([&] { return createDtoResponse(Status::CODE_200, game.shop()); });
    }
```

Через `ENDPOINT` указываем метод, адрес и функцию. Возвращаемое значение отправим в теле HTTP-ответа в виде JSON. Как раз то, что нам и надо!

Хорошо, с каталогом разобрались, переходим к героям.

### Герои

Теперь в том же классе добавим создание и чтение героев:

```cpp
    ENDPOINT_INFO(heroes) {
        info->summary = "Список героев";
        info->addTag("Герои");
        info->addResponse<oatpp::List<oatpp::Object<HeroResponse>>>(Status::CODE_200, "application/json");
    }
    ENDPOINT("GET", "/api/v1/heroes", heroes) {
        return call([&] { return createDtoResponse(Status::CODE_200, game.heroes()); });
    }
    ENDPOINT_INFO(createHero) {
        info->summary = "Создать героя";
        info->addTag("Герои");
        info->addResponse<oatpp::Object<HeroResponse>>(Status::CODE_201, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_400, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_409, "application/json");
    }
    ENDPOINT("POST", "/api/v1/heroes", createHero, BODY_DTO(oatpp::Object<CreateHeroRequest>, body)) {
        return call([&] {
            requireText(body->name, "name");
            requireText(body->heroClassCode, "heroClassCode");
            auto hero = game.create(body);
            auto response = createDtoResponse(Status::CODE_201, hero);
            response->putHeader("Location", "/api/v1/heroes/" + pathSegment(*hero->name));
            return response;
        });
    }
    ENDPOINT_INFO(hero) {
        info->summary = "Герой, инвентарь, экипировка и достижения";
        info->addTag("Герои");
        info->addResponse<oatpp::Object<HeroResponse>>(Status::CODE_200, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_404, "application/json");
    }
    ENDPOINT("GET", "/api/v1/heroes/{heroName}", hero, PATH(oatpp::String, heroName)) {
        return call([&] { return createDtoResponse(Status::CODE_200, game.hero(percentDecode(heroName))); });
    }
```

В пути `/api/v1/heroes/{heroName}` часть `{heroName}` — переменная пути. Например, при запросе `GET /api/v1/heroes/Arthur` в сервис попадет имя `Arthur`. Значение берем макросом `PATH`. Подробнее о параметрах пути можно почитать [в документации OpenAPI](https://spec.openapis.org/oas/v3.1.1.html#path-templating).

Откуда возьмется DTO при создании героя? Макрос `BODY_DTO` прочитает JSON и соберет объект. Имя из одних пробелов `requireText` отклонит до фасада.

При создании героя вернем статус `201` и заголовок `Location`. Адрес строим через `pathSegment`, чтобы кириллица и пробелы кодировались. Пробел становится `%20`.

### Игровые действия

В последнем куске того же класса соберем ручки, связанные с покупкой и продажей предметов, сменой экипировки и походами в экспедицию.

```cpp
    ENDPOINT_INFO(buy) {
        info->summary = "Купить предмет";
        info->addTag("Игра");
        info->addResponse<oatpp::Object<TradeResponse>>(Status::CODE_200, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_404, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_409, "application/json");
    }
    ENDPOINT("POST", "/api/v1/heroes/{heroName}/purchases", buy, PATH(oatpp::String, heroName), BODY_DTO(oatpp::Object<PurchaseRequest>, body)) {
        return call([&] {
            requireText(body->itemCode, "itemCode");
            return createDtoResponse(Status::CODE_200, game.buy(percentDecode(heroName), body));
        });
    }
    ENDPOINT_INFO(sell) {
        info->summary = "Продать предмет из инвентаря";
        info->addTag("Игра");
        info->addResponse<oatpp::Object<TradeResponse>>(Status::CODE_200, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_400, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_404, "application/json");
    }
    ENDPOINT("POST", "/api/v1/heroes/{heroName}/sales", sell, PATH(oatpp::String, heroName), BODY_DTO(oatpp::Object<InventoryRequest>, body)) {
        return call([&] {
            requireIndex(body->inventoryIndex);
            return createDtoResponse(Status::CODE_200, game.sell(percentDecode(heroName), body));
        });
    }
    ENDPOINT_INFO(equip) {
        info->summary = "Экипировать предмет";
        info->addTag("Игра");
        info->addResponse<oatpp::Object<EquipmentChangeResponse>>(Status::CODE_200, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_400, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_404, "application/json");
    }
    ENDPOINT("POST", "/api/v1/heroes/{heroName}/equipment-changes", equip, PATH(oatpp::String, heroName), BODY_DTO(oatpp::Object<InventoryRequest>, body)) {
        return call([&] {
            requireIndex(body->inventoryIndex);
            return createDtoResponse(Status::CODE_200, game.equip(percentDecode(heroName), body));
        });
    }
    ENDPOINT_INFO(explore) {
        info->summary = "Провести экспедицию";
        info->addTag("Игра");
        info->addResponse<oatpp::Object<ExpeditionResultResponse>>(Status::CODE_200, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_400, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_404, "application/json");
    }
    ENDPOINT("POST", "/api/v1/heroes/{heroName}/expeditions", explore, PATH(oatpp::String, heroName), BODY_DTO(oatpp::Object<ExpeditionRequest>, body)) {
        return call([&] {
            requireText(body->locationCode, "locationCode");
            requireText(body->tacticCode, "tacticCode");
            return createDtoResponse(Status::CODE_200, game.explore(percentDecode(heroName), body));
        });
    }
    ENDPOINT_INFO(journal) {
        info->summary = "Журнал экспедиций";
        info->addTag("Игра");
        info->addResponse<oatpp::List<oatpp::Object<ExpeditionResponse>>>(Status::CODE_200, "application/json");
        info->addResponse<oatpp::Object<ApiError>>(Status::CODE_404, "application/json");
    }
    ENDPOINT("GET", "/api/v1/heroes/{heroName}/expeditions", journal, PATH(oatpp::String, heroName)) {
        return call([&] { return createDtoResponse(Status::CODE_200, game.journal(percentDecode(heroName))); });
    }
```

У всех этих ручек имя героя приходит из пути `/api/v1/heroes/{heroName}`. Контроллер передает его в `GameApiService` вместе с данными запроса.

Документацию отдадим отдельным контроллером в том же файле. На `/openapi` вернем описание, которое oat++ собрал по контроллерам и DTO. На `/docs` откроем Swagger UI и передадим ему адрес описания. Параметр `tryItOutEnabled` сразу открывает форму запроса, так что останется заполнить поля и нажать **Execute**.

Для страницы нужны два файла: стили и скрипт Swagger UI. Их тоже отдадим из этого контроллера.

```cpp
#include OATPP_CODEGEN_END(ApiController)
};

class DocsController : public oatpp::web::server::api::ApiController {
    oatpp::Object<oatpp::swagger::oas3::Document> document;
    std::shared_ptr<oatpp::swagger::Resources> resources;
    std::shared_ptr<OutgoingResponse> asset(const char* name, const char* type) {
        auto response = createResponse(Status::CODE_200, resources->getResource(name));
        response->putHeader("Content-Type", type);
        return response;
    }
public:
    DocsController(const std::shared_ptr<oatpp::data::mapping::ObjectMapper>& objectMapper,
                   const oatpp::Object<oatpp::swagger::oas3::Document>& document,
                   const std::shared_ptr<oatpp::swagger::Resources>& resources)
        : oatpp::web::server::api::ApiController(objectMapper), document(document), resources(resources) {}
    static std::shared_ptr<DocsController> createShared(const std::shared_ptr<oatpp::data::mapping::ObjectMapper>& objectMapper,
                                                        const oatpp::Object<oatpp::swagger::oas3::Document>& document,
                                                        const std::shared_ptr<oatpp::swagger::Resources>& resources) {
        return std::make_shared<DocsController>(objectMapper, document, resources);
    }
#include OATPP_CODEGEN_BEGIN(ApiController)
    ENDPOINT("GET", "/openapi", openapi) {
        return createDtoResponse(Status::CODE_200, document);
    }
    ENDPOINT("GET", "/docs", docs) {
        auto response = createResponse(Status::CODE_200, resources->getResource("index.html"));
        response->putHeader("Content-Type", "text/html; charset=utf-8");
        return response;
    }
    ENDPOINT("GET", "/swagger-ui.css", swaggerCss) { return asset("swagger-ui.css", "text/css"); }
    ENDPOINT("GET", "/swagger-ui-bundle.js", swaggerBundle) { return asset("swagger-ui-bundle.js", "text/javascript"); }
#include OATPP_CODEGEN_END(ApiController)
};

}
```

Группы в Swagger UI будут называться "Игровой каталог", "Герои" и "Игра" — это теги из `ENDPOINT_INFO`.

Хорошо, контроллеры написаны, но вот логики обработки ошибок для нашего HTTP API у нас пока нет. Давайте исправлять.

## Обрабатываем ошибки в одном месте

В `labs/lab6/http.hpp` соберем проверку имени, кодирование пути и общий JSON ошибки с полями `code`, `message` и `fields`.

Имя героя — до 20 символов: буквы, цифры, пробел, дефис и подчеркивание. Пустая строка и строка из одних пробелов не проходят. Пробел в адресе кодируем как `%20`, кириллицу — по байтам. oat++ сам процентное кодирование в параметре пути не разбирает, поэтому перед вызовом сервиса путь декодируем.


Ручки уже вызывают `call`. Допишем его в `GameController`, сразу перед `public`:

```cpp
    template<class Fn>
    std::shared_ptr<OutgoingResponse> call(Fn fn) {
        try {
            std::lock_guard guard(lock);
            return fn();
        } catch (const InvalidField& e) {
            return createDtoResponse(Status::CODE_400, apiError("VALIDATION_ERROR", e.what(), {{e.field, e.what()}}));
        } catch (const UnknownCodeError& e) {
            return createDtoResponse(Status::CODE_400, apiError("UNKNOWN_CODE", e.what()));
        } catch (const InventoryIndex& e) {
            return createDtoResponse(Status::CODE_400, apiError("INVALID_INVENTORY_INDEX", e.what()));
        } catch (const HeroNotFoundError& e) {
            return createDtoResponse(Status::CODE_404, apiError("HERO_NOT_FOUND", e.what()));
        } catch (const HeroNameTakenError& e) {
            return createDtoResponse(Status::CODE_409, apiError("HERO_NAME_TAKEN", e.what()));
        } catch (const InsufficientGoldError& e) {
            return createDtoResponse(Status::CODE_409, apiError("INSUFFICIENT_GOLD", e.what()));
        } catch (const std::exception& e) {
            std::cerr << e.what() << '\n';
            return createDtoResponse(Status::CODE_500, apiError("INTERNAL_ERROR", "Не удалось выполнить запрос"));
        }
    }
```

Он ловит наши исключения и раскладывает их по кодам из таблицы.

```cpp
#pragma once
#include "service.hpp"
#include "core/game_errors.hpp"
#include "core/unknown_code_error.hpp"
#include "oatpp/web/protocol/http/outgoing/ResponseFactory.hpp"
#include <iostream>
#include <string>
#include <utility>
#include <vector>
#include <utf8proc.h>

namespace lab6 {
struct InvalidField : std::runtime_error {
    std::string field;
    explicit InvalidField(std::string key) : runtime_error("Проверьте значение поля " + key), field(std::move(key)) {}
};
inline bool validName(const std::string& value) {
    auto bytes = reinterpret_cast<const utf8proc_uint8_t*>(value.data());
    size_t pos = 0, count = 0;
    while (pos < value.size()) {
        utf8proc_int32_t ch;
        auto size = utf8proc_iterate(bytes + pos, value.size() - pos, &ch);
        if (size <= 0 || ++count > 20) return false;
        auto cat = utf8proc_category(ch);
        bool letter = cat >= UTF8PROC_CATEGORY_LU && cat <= UTF8PROC_CATEGORY_LO;
        bool digit = cat >= UTF8PROC_CATEGORY_ND && cat <= UTF8PROC_CATEGORY_NO;
        if (!letter && !digit && ch != ' ' && ch != '-' && ch != '_') return false;
        pos += size;
    }
    return count > 0;
}
inline std::string pathSegment(const std::string& name) {
    const char hex[] = "0123456789ABCDEF";
    std::string result;
    for (unsigned char c : name) {
        if ((c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || (c >= '0' && c <= '9') || c == '_' || c == '-') result += c;
        else { result += '%'; result += hex[c >> 4]; result += hex[c & 15]; }
    }
    return result;
}
inline int hexValue(char c) {
    if (c >= '0' && c <= '9') return c - '0';
    if (c >= 'A' && c <= 'F') return c - 'A' + 10;
    if (c >= 'a' && c <= 'f') return c - 'a' + 10;
    return -1;
}
inline std::string percentDecode(const std::string& value) {
    std::string result;
    for (size_t i = 0; i < value.size(); ++i) {
        if (value[i] == '%' && i + 2 < value.size()) {
            int hi = hexValue(value[i + 1]), lo = hexValue(value[i + 2]);
            if (hi >= 0 && lo >= 0) {
                result += static_cast<char>((hi << 4) | lo);
                i += 2;
                continue;
            }
        }
        result += value[i];
    }
    return result;
}
inline std::string percentDecode(const oatpp::String& value) {
    return value ? percentDecode(std::string(value->data(), static_cast<size_t>(value->size()))) : std::string();
}
inline void requireText(const oatpp::String& value, const std::string& key) {
    if (!value || value->find_first_not_of(" \t\r\n") == std::string::npos || (key == "name" && !validName(*value)))
        throw InvalidField(key);
}
inline void requireIndex(const oatpp::Int32& value) {
    if (!value || *value < 0) throw InvalidField("inventoryIndex");
}
inline oatpp::Object<ApiError> apiError(const std::string& code, const std::string& message,
                                         const std::vector<std::pair<std::string, std::string>>& fields = {}) {
    auto dto = ApiError::createShared();
    dto->code = code;
    dto->message = message;
    dto->fields = oatpp::List<oatpp::Object<FieldError>>::createShared();
    for (const auto& field : fields) {
        auto item = FieldError::createShared();
        item->field = field.first;
        item->message = field.second;
        dto->fields->push_back(item);
    }
    return dto;
}
}
```

Вот какие статусы и коды получит клиент при разных ошибках:

| Статус | Код                       | Пример                                             |
|--------|---------------------------|----------------------------------------------------|
| `400`  | `VALIDATION_ERROR`        | Невалидные данные в запросе                        |
| `400`  | `UNKNOWN_CODE`            | Неизвестная тактика или товар                      |
| `400`  | `INVALID_INVENTORY_INDEX` | Индекс за пределами актуального инвентаря          |
| `404`  | `HERO_NOT_FOUND`          | Нет героя с указанным именем                       |
| `409`  | `HERO_NAME_TAKEN`         | Имя героя занято                                   |
| `409`  | `INSUFFICIENT_GOLD`       | Не хватает денег для покупки предмета              |
| `500`  | `INTERNAL_ERROR`          | Не удалось выполнить операцию из-за ошибки сервера |

Если в игровом коде возникнет непредвиденная ошибка, подробности попадут в лог сервера. Клиент получит короткий код `INTERNAL_ERROR` и поймет, что что-то на сервере не так.

Отлично, теперь давайте внесем завершающие штрихи и будем проверять работоспособность нашего приложения!

## Настройка приложения и Swagger UI

### Точка входа

До этого мы запускали игру через терминал. Теперь добавим отдельную точку входа `labs/lab6/server.cpp`. Она поднимет сервер и будет ждать, пока тот работает. Сборку самого сервера вынесем в `labs/lab6/app.hpp` следующим шагом.

```cpp
#include "app.hpp"
#include <cstdlib>
#include <iostream>
int main() {
    oatpp::base::Environment::init();
    try {
        const char* file = std::getenv("GAME_SAVE_FILE");
        const char* port = std::getenv("PORT");
        auto running = lab6::startServer(file ? file : "saves/api-heroes.json", port ? std::stoi(port) : 8080);
        running.thread.join();
    } catch (const std::exception& error) {
        std::cerr << error.what() << '\n';
        oatpp::base::Environment::destroy();
        return 1;
    }
    oatpp::base::Environment::destroy();
    return 0;
}
```


### Общие компоненты

`startServer` создает один `GameApiService` и хранит его в запущенном приложении. Фасаду передаем путь к файлу героев. Когда дойдем до тестов, сможем подставить временный файл.

Название API и версию контракта задает `DocumentInfo`: заголовок "API игры" и версия "1.0". Адрес сервера в описании — относительный `/`, поэтому Swagger UI отправляет запросы на тот же сервер, с которого мы открыли документацию.

Разборщик ответов включает пустые поля (`includeNullFields`) и пропускает незнакомые (`allowUnknownFields`). Для JSON контракта берем настройки самой библиотеки: пустые поля в описании она не печатает. Этот разборщик общий у штатного контроллера swagger и у нашего `/openapi`, поэтому тела совпадают.

Код компонентов и запуска сервера положим в `labs/lab6/app.hpp`:

```cpp
#pragma once
#include "controllers.hpp"
#include "oatpp-swagger/Generator.hpp"
#include "oatpp/core/macro/component.hpp"
#include "oatpp/network/Server.hpp"
#include "oatpp/network/tcp/server/ConnectionProvider.hpp"
#include "oatpp/parser/json/mapping/ObjectMapper.hpp"
#include "oatpp/web/server/HttpConnectionHandler.hpp"
#include "oatpp/web/server/HttpRouter.hpp"
#include <chrono>
#include <filesystem>
#include <memory>
#include <mutex>
#include <stdexcept>
#include <thread>

namespace lab6 {
struct AppComponent {
    OATPP_CREATE_COMPONENT(std::shared_ptr<oatpp::data::mapping::ObjectMapper>, apiObjectMapper)([] {
        auto serializer = oatpp::parser::json::mapping::Serializer::Config::createShared();
        serializer->includeNullFields = true;
        auto deserializer = oatpp::parser::json::mapping::Deserializer::Config::createShared();
        deserializer->allowUnknownFields = true;
        return oatpp::parser::json::mapping::ObjectMapper::createShared(serializer, deserializer);
    }());
    OATPP_CREATE_COMPONENT(std::shared_ptr<oatpp::swagger::DocumentInfo>, swaggerDocumentInfo)([] {
        oatpp::swagger::DocumentInfo::Builder builder;
        builder.setTitle("API игры").setVersion("1.0").addServer("/", "этот сервер");
        return builder.build();
    }());
    OATPP_CREATE_COMPONENT(std::shared_ptr<oatpp::swagger::Resources>, swaggerResources)([] {
        return oatpp::swagger::Resources::loadResources(OATPP_SWAGGER_RES_PATH);
    }());
};

inline std::shared_ptr<oatpp::data::mapping::ObjectMapper> swaggerMapper() {
    auto serializer = oatpp::parser::json::mapping::Serializer::Config::createShared();
    serializer->includeNullFields = false;
    auto deserializer = oatpp::parser::json::mapping::Deserializer::Config::createShared();
    deserializer->allowUnknownFields = false;
    return oatpp::parser::json::mapping::ObjectMapper::createShared(serializer, deserializer);
}

struct RunningServer {
    std::unique_ptr<GameApiService> game;
    std::unique_ptr<std::mutex> lock;
    std::unique_ptr<AppComponent> components;
    std::shared_ptr<oatpp::network::tcp::server::ConnectionProvider> provider;
    std::shared_ptr<oatpp::web::server::HttpConnectionHandler> handler;
    std::shared_ptr<oatpp::network::Server> server;
    std::thread thread;
    int port = 0;
    RunningServer() = default;
    RunningServer(const RunningServer&) = delete;
    RunningServer& operator=(const RunningServer&) = delete;
    RunningServer(RunningServer&& other) noexcept
        : game(std::move(other.game)), lock(std::move(other.lock)),
          components(std::move(other.components)), provider(std::move(other.provider)),
          handler(std::move(other.handler)), server(std::move(other.server)),
          thread(std::move(other.thread)), port(other.port) {
        other.port = 0;
    }
    RunningServer& operator=(RunningServer&& other) noexcept {
        if (this == &other) return *this;
        stop();
        game = std::move(other.game);
        lock = std::move(other.lock);
        components = std::move(other.components);
        provider = std::move(other.provider);
        handler = std::move(other.handler);
        server = std::move(other.server);
        thread = std::move(other.thread);
        port = other.port;
        other.port = 0;
        return *this;
    }
    ~RunningServer() { stop(); }
    void stop() {
        if (server) server->stop();
        if (provider) provider->stop();
        if (thread.joinable()) thread.join();
        if (handler) {
            for (int i = 0; i < 100 && handler->getConnectionsCount() > 0; ++i)
                std::this_thread::sleep_for(std::chrono::milliseconds(10));
        }
        server.reset();
        provider.reset();
        handler.reset();
        components.reset();
        game.reset();
        lock.reset();
    }
};

inline RunningServer startServer(const std::filesystem::path& file, int port) {
    if (port < 0 || port > 65535) throw std::invalid_argument("Недопустимый порт");
    RunningServer running;
    running.game = std::make_unique<GameApiService>(file);
    running.lock = std::make_unique<std::mutex>();
    running.components = std::make_unique<AppComponent>();
    OATPP_COMPONENT(std::shared_ptr<oatpp::data::mapping::ObjectMapper>, mapper);
    auto gameController = GameController::createShared(mapper, *running.game, *running.lock);
    OATPP_COMPONENT(std::shared_ptr<oatpp::swagger::DocumentInfo>, documentInfo);
    OATPP_COMPONENT(std::shared_ptr<oatpp::swagger::Resources>, resources);
    oatpp::web::server::api::Endpoints documented;
    documented.append(gameController->getEndpoints());
    auto contractMapper = swaggerMapper();
    auto document = oatpp::swagger::Generator(std::make_shared<oatpp::swagger::Generator::Config>()).generateDocument(documentInfo, documented);
    auto swaggerController = std::make_shared<oatpp::swagger::Controller>(contractMapper, document, resources);
    auto docsController = DocsController::createShared(contractMapper, document, resources);
    auto router = oatpp::web::server::HttpRouter::createShared();
    router->addController(gameController);
    router->addController(swaggerController);
    router->addController(docsController);
    running.handler = oatpp::web::server::HttpConnectionHandler::createShared(router);
    running.provider = oatpp::network::tcp::server::ConnectionProvider::createShared(
        {"127.0.0.1", static_cast<v_uint16>(port), oatpp::network::Address::IP_4});
    auto bound = running.provider->getProperty(oatpp::network::ConnectionProvider::PROPERTY_PORT);
    running.port = std::stoi(std::string(static_cast<const char*>(bound.getData()), static_cast<size_t>(bound.getSize())));
    running.server = oatpp::network::Server::createShared(running.provider, running.handler);
    running.thread = std::thread([server = running.server] { server->run(); });
    while (running.server->getStatus() != oatpp::network::Server::STATUS_RUNNING) {
        if (running.server->getStatus() == oatpp::network::Server::STATUS_DONE)
            throw std::runtime_error("Сервер остановился при запуске");
        std::this_thread::sleep_for(std::chrono::milliseconds(1));
    }
    return running;
}
}
```

### Настройки сервера

Слушаем `127.0.0.1`. Порт берем из переменной окружения `PORT`, иначе `8080`. Файл героев — из `GAME_SAVE_FILE`, иначе `saves/api-heroes.json`. Относительный путь отсчитывается от рабочей директории процесса. У API отдельное сохранение, поэтому игра через HTTP не перезаписывает героев, созданных через терминал.

Супер, мы на финишной прямой, давайте запустим наш сервер и проверим, все ли с ним хорошо.

## Запускаем сервер и проверяем руками

Теперь запустим наш сервер и пройдем небольшой сценарий от лица игрока. Создадим героя, купим ему снаряжение и отправимся в экспедицию.

Все команды ниже выполняются из каталога проекта, где лежит `CMakeLists.txt`. Для запуска сервера выполним:

```bash
cmake -S . -B build
cmake --build build --target lab6 --config Debug
./build/labs/lab6/lab6
```

Если CMake использует Visual Studio, последняя команда в PowerShell будет `.\build\labs\lab6\Debug\lab6.exe`.

По умолчанию сервер будет доступен по адресу `http://localhost:8080`. Имя `localhost` обозначает ваш же компьютер. Для другого порта можно перед запуском задать переменную окружения `PORT`.

Отлично, сервер запущен!

Откройте [Swagger UI](http://localhost:8080/docs). Должны появиться группы операций "Игровой каталог", "Герои" и "Игра".

Раскройте группу и выберите операцию. Если она принимает параметры, Swagger UI покажет их в разделе **Parameters**, а для JSON откроет редактор **Request body**. Нажмите **Execute** и посмотрите в **Server response**, какой статус и какие данные вернул наш сервер.

### Создание и чтение героя

Начнем с выбора класса. В группе "Игровой каталог" раскройте `GET /api/v1/hero-classes`, нажмите **Execute**.
Найдите мага в списке и посмотрите на поле `code`. Значение `mage` нам понадобится при создании героя.

![Ответ каталога с кодом класса mage](../images/hero-classes.png)

В группе "Герои" раскройте `POST /api/v1/heroes`, вставьте в **Request body** следующий JSON и нажмите **Execute**:

```json
{"name": "Merlin", "heroClassCode": "mage"}
```

![Заполненное тело запроса на создание мага Merlin](../images/create-hero.png)

В **Server response** увидим статус `201`. В **Response body** будут данные нашего персонажа: 50 золота, 85 максимального здоровья и пустой инвентарь. 

В **Response headers** найдите заголовок `Location` с путем `/api/v1/heroes/Merlin`.

![Ответ со статусом 201, данными Merlin и заголовком Location](../images/hero-created.png)

Нажмите **Execute** еще раз с тем же именем. Теперь статус будет `409`, а в теле ответа появится код `HERO_NAME_TAKEN`.

Проверим, что героя можно прочитать. Раскройте `GET /api/v1/heroes/{heroName}`, введите `Merlin` в поле `heroName` и нажмите **Execute**. 

Затем выполните `GET /api/v1/heroes` и найдите Merlin в общем списке.

### Магазин, экипировка и продажа

В "Игровом каталоге" выполните `GET /api/v1/shop/items`. Посмотрите на поля `code` и `price` у железного меча и кольчуги. Меч стоит 80 золота, а у Merlin пока только 50. Что вернет сервер при попытке покупки?

В группе "Игра" раскройте "Купить предмет". В поле `heroName` введите `Merlin`, а в **Request body** укажите:

```json
{"itemCode": "iron-sword"}
```

Нажмите **Execute**. Получим `409` с кодом `INSUFFICIENT_GOLD`. Теперь замените `iron-sword` на `chainmail` и отправьте запрос еще раз. 

Кольчуга стоит 40, поэтому покупка пройдет. В ответе увидим `goldChange` со значением `-40`, а в поле `hero` — героя с 10 золота и кольчугой в инвентаре.

Теперь раскройте "Экипировать предмет", укажите героя `Merlin` и отправьте `{"inventoryIndex": 0}`. Теперь на герое кольчуга, а в инвентаре под индексом `0` лежит льняная роба.

Раскройте "Продать предмет из инвентаря". Укажите того же героя и отправьте `{"inventoryIndex": 0}`. После продажи у него будет 17 золота и пустой инвентарь. Повторите запрос. Теперь предмета с индексом 0 нет, поэтому сервер вернет `400 INVALID_INVENTORY_INDEX`.

### Экспедиция и журнал

В "Игровом каталоге" выполните `GET /api/v1/locations` и `GET /api/v1/tactics`. 
Из первого списка возьмем код леса, из второго — код осторожной тактики. 

В группе "Игра" откройте "Провести экспедицию", введите `Merlin` в поле `heroName` и отправьте такой запрос:

```json
{"locationCode": "forest", "tacticCode": "cautious"}
```

В поле `expedition` посмотрите, чем закончилась экспедиция, какие события произошли в бою и какую награду получил герой. В поле `hero` увидим его состояние после похода.

Теперь откройте "Журнал экспедиций", укажите `Merlin` и нажмите **Execute**. В журнале должна появиться та же экспедиция.

### Что происходит после перезапуска

Мы уже видели героя и его журнал в ответах API. Какие из этих данных можно будет прочитать после перезапуска сервера? Остановите сервер и запустите его с тем же файлом сохранения.

Запросите список героев и журнал Merlin еще раз. Герой останется в списке, потому что игра записала его в файл. Журнал хранится в памяти сервера, поэтому теперь он пуст.

## Проверяем API автоматически

Супер, мы провели ручную приемку нашего API, все вроде работает. Но так как мы в прошлой лабе познакомились с автоматизированным тестированием,
давайте по свежей памяти научимся писать интеграционные тесты для нашего API.

Напишем три интеграционных теста, которые отправляют запросы запущенному серверу.

1. **Чтение созданного ресурса.** Отправим `POST /api/v1/heroes` с именем на кириллице и получим `201 Created`.
   Возьмем адрес героя из заголовка `Location` и выполним по нему `GET`. Проверим статус `200` и JSON героя.
2. **Ошибка одного запроса.** Отправим имя героя, состоящее только из пробелов. Ожидаем статус `400`.
3. **Продажа по неверному индексу.** Купим один предмет и попробуем продать предмет с индексом 1. Проверим `400 INVALID_INVENTORY_INDEX`, затем прочитаем героя и убедимся, что покупка осталась в инвентаре.

Как и в пятой лабе, тесты соберем отдельно от самой игры. Клиентом останется cpp-httplib: им только ходим в уже запущенный сервер oat++. Допишем в конец `labs/lab6/CMakeLists.txt`:

```cmake
if(BUILD_TESTING)
    FetchContent_Declare(httplib
        GIT_REPOSITORY https://github.com/yhirose/cpp-httplib.git
        GIT_TAG v0.20.1
        GIT_SHALLOW TRUE)
    set(HTTPLIB_USE_ZSTD_IF_AVAILABLE OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(httplib)
    add_executable(lab6_tests ../../tests/game_api_test.cpp ${game_sources})
    target_include_directories(lab6_tests PRIVATE . ../lab3)
    target_compile_definitions(lab6_tests PRIVATE "OATPP_SWAGGER_RES_PATH=\"${swagger_assets}\"")
    target_link_libraries(lab6_tests PRIVATE oatpp oatpp-swagger httplib::httplib utf8proc nlohmann_json::nlohmann_json GTest::gtest_main)
    if(MSVC)
        target_compile_options(lab6_tests PRIVATE /bigobj)
    endif()
    include(GoogleTest)
    gtest_discover_tests(lab6_tests)
endif()
```

Создадим файл `tests/game_api_test.cpp`:

```cpp
#include "app.hpp"
#include <gtest/gtest.h>
#include <httplib.h>
#include <nlohmann/json.hpp>
#include <filesystem>
#include <random>

namespace {
class OatppEnvironment : public testing::Environment {
public:
    void SetUp() override { oatpp::base::Environment::init(); }
    void TearDown() override { oatpp::base::Environment::destroy(); }
};
testing::Environment* const oatppEnvironment = testing::AddGlobalTestEnvironment(new OatppEnvironment);
}

class GameApiTest : public testing::Test {
protected:
    using Json = nlohmann::json;
    std::filesystem::path dir = std::filesystem::temp_directory_path() /
        ("game-api-" + std::to_string(std::random_device{}()));
    lab6::RunningServer server;
    std::unique_ptr<httplib::Client> client;
    void SetUp() override {
        server = lab6::startServer(dir / "heroes.json", 0);
        client = std::make_unique<httplib::Client>("127.0.0.1", server.port);
        client->set_connection_timeout(2, 0);
        client->set_read_timeout(2, 0);
    }
    void TearDown() override {
        client.reset();
        server.stop();
        std::filesystem::remove_all(dir);
    }
    httplib::Result post(const std::string& path, const Json& body) {
        return client->Post(path, body.dump(), "application/json");
    }
};
TEST_F(GameApiTest, ReadCreatedHero) {
    // Arrange
    Json body = {{"name","Маг Артур"},{"heroClassCode","mage"}};
    // Act
    auto created = post("/api/v1/heroes", body);
    ASSERT_TRUE(created);
    auto path = created->get_header_value("Location");
    auto loaded = client->Get(path);
    // Assert
    EXPECT_EQ(created->status, 201);
    EXPECT_NE(path.find("%20"), std::string::npos);
    ASSERT_TRUE(loaded);
    EXPECT_EQ(loaded->status, 200);
    EXPECT_EQ(Json::parse(created->body), Json::parse(loaded->body));
}
TEST_F(GameApiTest, BlankName) {
    // Arrange
    Json body = {{"name"," "},{"heroClassCode","mage"}};
    // Act
    auto response = post("/api/v1/heroes", body);
    // Assert
    ASSERT_TRUE(response);
    EXPECT_EQ(response->status, 400);
    EXPECT_EQ(Json::parse(response->body)["code"], "VALIDATION_ERROR");
}
TEST_F(GameApiTest, InvalidIndexKeepsItem) {
    // Arrange
    auto created = post("/api/v1/heroes", {{"name","Merlin"},{"heroClassCode","mage"}});
    ASSERT_TRUE(created);
    auto path = created->get_header_value("Location");
    auto purchase = post(path + "/purchases", {{"itemCode","chainmail"}});
    // Act
    auto sale = post(path + "/sales", {{"inventoryIndex",1}});
    auto hero = client->Get(path);
    // Assert
    ASSERT_TRUE(sale && hero && purchase);
    EXPECT_EQ(sale->status, 400);
    EXPECT_EQ(Json::parse(sale->body)["code"], "INVALID_INVENTORY_INDEX");
    EXPECT_EQ(Json::parse(hero->body), Json::parse(purchase->body)["hero"]);
}
```

В первом тесте обратите внимание на второй запрос. Сервер сам указал путь к созданному герою в заголовке `Location`. Передадим его тестовому клиенту. Если сервер ошибется при кодировании пробела или кириллицы в имени "Маг Артур", тест обнаружит это при попытке прочитать героя.

Во втором тесте имя из одного пробела проходит разбор JSON, но нарушает правило валидации имени. Тестовый клиент получит ответ сервера и при статусе `400`. Поэтому в одном тесте мы можем проверить и статус, и причину ошибки в JSON через поле `code`.

В третьем тесте единственный предмет лежит под индексом 0. После отказа в продаже по индексу 1 снова запрашиваем героя и сравниваем его с ответом на покупку. Так тест проверяет и ошибку, и сохранность игрового состояния.

Как эти запросы попадают на наш сервер? В `SetUp` вызываем `startServer` с портом `0`: операционная система сама выберет свободный порт, и его получит `httplib::Client`. Сервер oat++ принимает запросы в отдельном потоке, а в `TearDown` мы остановим его и дождемся завершения потока. Для каждого теста создаем отдельное сохранение во временной директории. `oatpp::base::Environment::init` вызываем один раз на весь запуск тестов.

Запустим все тесты, включая предыдущие лабораторные:

```bash
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build --target lab3_tests lab6_tests --config Debug
ctest --test-dir build -C Debug --output-on-failure
```

Все должно быть зеленое.

## Что получилось

Поздравляю! Вы написали полноценный бэкенд для нашей игры. Если очень захочется, этот бэкенд можно развернуть не только на локальном ноутбуке,
но и на удаленном сервере, и посылать запросы к нему из любой точки мира.

Однако играть через Swagger UI не очень удобно. Давайте подключим к нашей игре фронтенд!

## Подключение готового фронтенда

Оставьте сервер игры запущенным на `localhost:8080`. Скачайте [архив с игрой](../camp-client.zip) и распакуйте его в любую папку.
Внутри лежат папка `dist` с готовым клиентом и файл `start.mjs`. Откройте терминал рядом с этим файлом и выполните `node -v`. Для запуска подойдет Node.js версии 18 или новее.

Если терминал не нашел команду или версия старее 18, выберите LTS-версию для своей операционной системы и установите ее по инструкции на [сайте Node.js](https://nodejs.org/en/download). 
После установки откройте терминал заново и еще раз проверьте версию командой `node -v`.

Теперь запустите клиент:

```bash
node start.mjs
```

Откройте [игру в браузере](http://localhost:3000). Выберите мага, которого создали до этого, и загляните в его инвентарь. Там будут те же предметы, которые мы видели в Swagger UI.

Супер! Через понятный UI играть гораздо приятнее. Попробуйте победить дракона :)
