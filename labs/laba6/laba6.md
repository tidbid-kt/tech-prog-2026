# Лаба 6 — Построение REST API

Мы в рамках прошлых лабораторных работ сделали довольно сложную игру. Использовали всю мощь ООП чтобы она была максимально гибкой и
расширяемой в нужных местах.
Функционал у нее богатый, но выглядит он невзрачно. Плюс играть в нее можно только локально.

Давайте исправлять обе проблемы! Напишем для нашей игры специальный API, к которому можно будет обращаться через интернет по протоколу HTTP.
Игра наша будет тогда крутиться на сервере, играть мы сможем откуда угодно, где есть интернет (ну если корректно все развернем).

Плюс мы сможем сделать красивый интерфейс, больше никакого текста в терминале, сможем играть в браузере во что-то более приятное глазу.

Собственно написанию REST API к нашей игре и будет посвящена эта лабораторная работа.

# Что нужно сдать к защите

Выполнять лабораторную можно на любом языке программирования.

На защите нужно запустить сервер с игрой, показать, что Swagger UI открывается, повыполнять часть запросов (создание героя, работа с
экипировкой и так далее).
Код должен быть загружен в ваш удаленный репозиторий.

Требования:

1. **Полнота.** Через API можно создавать и выбирать героев, смотреть их состояние, инвентарь и достижения,
   проходить экспедиции, покупать, продавать и экипировать предметы.
   Можно посмотреть доступные классы героев, локации, тактики и товары в магазине.
2. **Общая логика.** Консоль продолжает работать. Контроллеры вызывают существующую игру через фасад,
   а не реализуют игровые механики заново.
3. **Контракт.** Должны быть реализованы все операции из таблицы "Адреса и HTTP-методы". Подробности реализации в тексте лабораторной работы.
4. **Ошибки.** Ошибки в работе программы дают осмысленные HTTP-статусы и согласованный JSON ошибки. Неожиданные ошибки не отправляют стактрейс клиенту.
5. **Swagger UI.** После запуска сервера по адресу
   `/docs` должен открываться Swagger UI, через который можно выполнить все операции вашего API.
6. **Проверки.** Написано несколько интеграционных тестов успешных и ошибочных HTTP-запросов и изменения игрового состояния.
7. **Запуск.** В рамках защиты требуется продемонстрировать запуск приложения и открытие Swagger UI.

В лабе мы самостоятельно реализуем бекэнд (серверную) часть нашего приложения. Как раз тот самый REST API.

Фронтенд самостоятельно писать не требуется. После реализации серверной части можно будет взять готовый фронтенд клиент, инструкции будут
в конце.

# Вопросы к защите

1. Что такое API? Как клиент вызывает игровое действие через REST API? Как игрок выполнял то же действие в терминале?
2. Из каких частей состоят HTTP-запрос и HTTP-ответ? Что такое path, query и body? Что обычно содержит body?
3. Что такое ресурс и его представление? Почему мы не создаем ресурсы через GET?
4. Что означает идемпотентность и зачем она нужна?
5. Что означает stateless? Почему сервер при этом может хранить данные?
6. Зачем нужны DTO? Почему нельзя принимать от клиента просто объекты, с которыми мы работаем в программе?
7. Как распределена работа между контроллером, API-сервисом, фасадом и репозиторием? Какие у них роли?
8. Что означают HTTP-статусы 400, 404, 409 и 500? В каких случаях их вернет ваше приложение?
9. Что такое OpenAPI и как Swagger UI использует описание нашего API?
10. Как API возвращает данные для будущего фронтенда? В каком формате? Где рассчитывается результат боя?
11. Чем интеграционные тесты API отличаются от модульных тестов игровой логики?

# Практика

> Если вы пишете не на Java, эта же практика есть на других
> языках: [Python](practice/python.md), [C++](practice/cpp.md), [Go](practice/go.md), [C#](practice/csharp.md), [Kotlin](practice/kotlin.md), [TypeScript](practice/typescript.md).

Как можно было понять из вступления, здесь мы продолжаем работу, проделанную в лабораторных работах 3-5.

Дадим возможность играть в нашу замечательную игру не только локально через терминал, но и в браузере по сети интернет!
Другими словами, построим над нашей игрой API, доступный по сети, а именно REST API на HTTP протоколе.

Использовать мы для этого будем фреймворк Spring, его расширение Spring Boot, а также springdoc-openapi, который позволит нам
автоматически документировать и удобно тестировать наш API.

Но сначала, по традиции, учтем неучтенное в предыдущих лабораторных работах, после чего спроектируем контракт нашего API, после этого напишем уже
полноценный HTTP-слой.

Код игры остается в пакете `org.misis.tp.lab3`, двигать ничего не нужно. Новую точку входа и классы API разместим в `org.misis.tp.lab6`.

Новые и измененные классы ниже приведены целиком. Каждый публичный класс сохраняем в отдельном файле
в папке, соответствующей его пакету. Например, `org.misis.tp.lab6.ApiApplication` находится в
`src/main/java/org/misis/tp/lab6/ApiApplication.java` относительно расположения самого Java-проекта.

## Подготовка

Давайте в первую очередь чуть поправим то, как наш код выбрасывает исключения.

В консоли было достаточно показать игроку сообщение об ошибке. Теперь тот же ответ получит браузер. Если имя героя уже занято, он может предложить другое имя, а если не хватает золота — вернуть игрока в лавку.

Чтобы отличить один случай от другого, добавим в игру отдельные типы исключений. Тогда текст сообщения можно будет поменять, не затронув обработку ошибки.

### Улучшение исключений

В пакете `org.misis.tp.lab3.core` добавим три класса для ошибок игры. Начнем со случая, когда игрок пытается выбрать героя, которого нет в сохранениях:

```java
package org.misis.tp.lab3.core;

public class HeroNotFoundException extends IllegalArgumentException {

    public HeroNotFoundException(String name) {
        super("Герой с именем " + name + " не существует");
    }

}
```

При создании героя возможна обратная ситуация — имя уже занято. Для нее заведем второе исключение:

```java
package org.misis.tp.lab3.core;

public class HeroAlreadyExistsException extends IllegalArgumentException {

    public HeroAlreadyExistsException(String name) {
        super("Герой с именем " + name + " уже существует");
    }

}
```

Третье исключение пригодится, когда герою не хватает золота на покупку:

```java
package org.misis.tp.lab3.core;

public class InsufficientGoldException extends IllegalStateException {

    public InsufficientGoldException(int required, int available) {
        super(String.format("Не хватает золота: нужно %d, есть %d", required, available));
    }

}
```

Первые два исключения наследуются от `IllegalArgumentException`, а ошибка нехватки золота — от `IllegalStateException`. Поэтому существующие обработчики консоли продолжат их перехватывать. Эти исключения могут возникнуть и при игре через консоль, так что HTTP-статус назначим позже, в обработчике ошибок API.

Супер, исключения добавили, теперь давайте их прокидывать.

Заменим исключения в `GameFacade.getHero` и `GameFacade.createHero`.
Остальные методы фасада не меняются. Получится что-то такое:

```java
package org.misis.tp.lab3.game;

import org.misis.tp.lab3.camp.Merchant;
import org.misis.tp.lab3.combat.Outcome;
import org.misis.tp.lab3.core.HeroAlreadyExistsException;
import org.misis.tp.lab3.core.HeroNotFoundException;
import org.misis.tp.lab3.core.UnknownCodeException;
import org.misis.tp.lab3.event.GameEvent;
import org.misis.tp.lab3.event.GameEventPublisher;
import org.misis.tp.lab3.event.GameEventType;
import org.misis.tp.lab3.hero.Hero;
import org.misis.tp.lab3.hero.HeroClass;
import org.misis.tp.lab3.item.DefaultCatalog;
import org.misis.tp.lab3.item.Item;
import org.misis.tp.lab3.item.ItemCatalog;
import org.misis.tp.lab3.kit.StarterKitFactory;
import org.misis.tp.lab3.progress.AchievementTracker;
import org.misis.tp.lab3.progress.ExpeditionJournal;
import org.misis.tp.lab3.storage.CachingHeroRepository;
import org.misis.tp.lab3.storage.FileHeroRepository;
import org.misis.tp.lab3.storage.HeroRepository;
import org.misis.tp.lab3.tactic.AggressiveTactic;
import org.misis.tp.lab3.tactic.BalancedTactic;
import org.misis.tp.lab3.tactic.CautiousTactic;
import org.misis.tp.lab3.tactic.Tactic;
import org.misis.tp.lab3.world.Crypt;
import org.misis.tp.lab3.world.DragonLair;
import org.misis.tp.lab3.world.ExpeditionReport;
import org.misis.tp.lab3.world.Forest;
import org.misis.tp.lab3.world.HauntedManor;
import org.misis.tp.lab3.world.Location;
import org.misis.tp.lab3.world.LocationRegistry;

import java.nio.file.Path;
import java.util.List;

public class GameFacade {

    private final ItemCatalog catalog;
    private final LocationRegistry locations;
    private final List<Tactic> tactics;
    private final Merchant merchant;
    private final HeroRepository heroes;
    private final GameEventPublisher events;
    private final ExpeditionJournal journal;

    public GameFacade(Path saveFile) {
        catalog = DefaultCatalog.create();
        locations = new LocationRegistry(List.of(
            new Forest(catalog),
            new HauntedManor(catalog),
            new Crypt(catalog),
            new DragonLair(catalog)
        ));
        tactics = List.of(new BalancedTactic(), new AggressiveTactic(), new CautiousTactic());
        merchant = new Merchant(
            catalog, List.of(
            DefaultCatalog.IRON_SWORD, DefaultCatalog.ELVEN_BOW, DefaultCatalog.EMBER_STAFF,
            DefaultCatalog.CHAINMAIL, DefaultCatalog.PLATE_ARMOR
        )
        );
        heroes = new CachingHeroRepository(new FileHeroRepository(saveFile, catalog));

        events = new GameEventPublisher();
        journal = new ExpeditionJournal();
        AchievementTracker achievements = new AchievementTracker();
        events.subscribe(GameEventType.VICTORY, achievements);
        events.subscribe(GameEventType.LEVEL_UP, achievements);
        events.subscribe(GameEventType.VICTORY, journal);
        events.subscribe(GameEventType.DEFEAT, journal);
    }

    public List<HeroClass> getHeroClasses() {
        return List.of(HeroClass.values());
    }

    public List<Item> getStarterKit(String heroClassCode) {
        StarterKitFactory kit = HeroClass.byCode(heroClassCode).getStarterKit(catalog);
        return List.of(kit.createWeapon(), kit.createArmor());
    }

    public List<Location> getLocations() {
        return locations.getAll();
    }

    public Location getLocation(String code) {
        return locations.get(code);
    }

    public List<Tactic> getTactics() {
        return tactics;
    }

    public Tactic getTactic(String code) {
        for (Tactic tactic : tactics) {
            if (tactic.getCode().equals(code)) {
                return tactic;
            }
        }

        throw new UnknownCodeException("Тактика", code);
    }

    public List<Item> getShowcase() {
        return merchant.getShowcase();
    }

    public int getSellPrice(Item item) {
        return merchant.getSellPrice(item);
    }

    public List<Hero> getHeroes() {
        return heroes.findAll();
    }

    public Hero getHero(String name) {
        return heroes.findByName(name)
            .orElseThrow(() -> new HeroNotFoundException(name));
    }

    public Hero createHero(String name, String heroClassCode) {
        if (heroes.findByName(name).isPresent()) {
            throw new HeroAlreadyExistsException(name);
        }

        HeroClass heroClass = HeroClass.byCode(heroClassCode);
        Hero hero = new Hero.Builder()
            .setName(name)
            .setHeroClass(heroClass)
            .setStarterKit(heroClass.getStarterKit(catalog))
            .build();
        heroes.save(hero);
        return hero;
    }

    public ExpeditionReport explore(String heroName, String locationCode, String tacticCode) {
        Hero hero = getHero(heroName);
        ExpeditionReport report = locations.get(locationCode).explore(hero, getTactic(tacticCode));

        GameEventType result = report.battle().outcome() == Outcome.VICTORY ? GameEventType.VICTORY : GameEventType.DEFEAT;
        events.publish(new GameEvent(result, hero, report));
        if (report.rewards().levelsGained() > 0) {
            events.publish(new GameEvent(GameEventType.LEVEL_UP, hero, report));
        }

        heroes.save(hero);
        return report;
    }

    public Item equip(String heroName, int inventoryIndex) {
        Hero hero = getHero(heroName);
        Item item = hero.getInventory().get(inventoryIndex);
        hero.equip(item);
        heroes.save(hero);
        return item;
    }

    public Item buy(String heroName, String itemCode) {
        Hero hero = getHero(heroName);
        Item item = merchant.buy(hero, itemCode);
        heroes.save(hero);
        return item;
    }

    public int sell(String heroName, int inventoryIndex) {
        Hero hero = getHero(heroName);
        int price = merchant.sell(hero, hero.getInventory().get(inventoryIndex));
        heroes.save(hero);
        return price;
    }

    public List<ExpeditionReport> getJournal(String heroName) {
        return journal.getEntries(heroName);
    }

}
```

Так, хорошо, теперь исключение о нехватке золота.

В `Hero.spendGold` используем `InsufficientGoldException`. Проверка при этом не меняется.

Полный класс `Hero` после этой замены:

```java
package org.misis.tp.lab3.hero;

import org.misis.tp.lab3.combat.Combatant;
import org.misis.tp.lab3.combat.Hit;
import org.misis.tp.lab3.core.InsufficientGoldException;
import org.misis.tp.lab3.defense.Damage;
import org.misis.tp.lab3.defense.DamageHandler;
import org.misis.tp.lab3.item.Armor;
import org.misis.tp.lab3.item.Item;
import org.misis.tp.lab3.item.Weapon;
import org.misis.tp.lab3.kit.StarterKitFactory;
import org.misis.tp.lab3.progress.Achievement;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Objects;

public class Hero implements Combatant {

    private static final int MAX_NAME_LENGTH = 20;
    private static final int STARTING_GOLD = 50;
    private static final int HEALTH_PER_LEVEL = 15;
    private static final int DAMAGE_PER_LEVEL = 3;
    private static final int EXPERIENCE_PER_LEVEL = 100;

    private final String name;
    private final HeroClass heroClass;
    private int level;
    private int experience;
    private int gold;
    private int health;
    private Weapon weapon;
    private Armor armor;
    private final List<Item> inventory;
    // достижения сохраняются вместе с героем
    private final List<Achievement> achievements;
    private DamageHandler defense;

    private Hero(Builder builder) {
        this.name = builder.name;
        this.heroClass = builder.heroClass;
        this.level = builder.level;
        this.experience = builder.experience;
        this.gold = builder.gold;
        this.weapon = builder.weapon;
        this.armor = builder.armor;
        this.inventory = new ArrayList<>(builder.inventory);
        this.achievements = new ArrayList<>(builder.achievements);
        rest();
    }

    public static class Builder {

        private String name;
        private HeroClass heroClass;
        private Weapon weapon;
        private Armor armor;
        private int level = 1;
        private int experience = 0;
        private int gold = STARTING_GOLD;
        private List<Item> inventory = List.of();
        private List<Achievement> achievements = List.of();

        public Builder setName(String name) {
            this.name = name;
            return this;
        }

        public Builder setHeroClass(HeroClass heroClass) {
            this.heroClass = heroClass;
            return this;
        }

        public Builder setWeapon(Weapon weapon) {
            this.weapon = weapon;
            return this;
        }

        public Builder setArmor(Armor armor) {
            this.armor = armor;
            return this;
        }

        public Builder setStarterKit(StarterKitFactory starterKit) {
            this.weapon = starterKit.createWeapon();
            this.armor = starterKit.createArmor();
            return this;
        }

        public Builder setLevel(int level) {
            this.level = level;
            return this;
        }

        public Builder setExperience(int experience) {
            this.experience = experience;
            return this;
        }

        public Builder setGold(int gold) {
            this.gold = gold;
            return this;
        }

        public Builder setInventory(List<Item> inventory) {
            this.inventory = List.copyOf(inventory);
            return this;
        }

        public Builder setAchievements(List<Achievement> achievements) {
            this.achievements = List.copyOf(achievements);
            return this;
        }

        public Hero build() {
            if (Objects.isNull(name) || name.isBlank()) {
                throw new IllegalArgumentException("У героя должно быть имя");
            }
            if (name.length() > MAX_NAME_LENGTH) {
                throw new IllegalArgumentException(
                    String.format("Имя героя не может быть длиннее %d символов", MAX_NAME_LENGTH)
                );
            }
            if (Objects.isNull(heroClass)) {
                throw new IllegalArgumentException("Не выбран класс героя");
            }
            if (Objects.isNull(weapon) || Objects.isNull(armor)) {
                throw new IllegalArgumentException("Герою нужны оружие и броня");
            }
            if (level < 1) {
                throw new IllegalArgumentException("Уровень героя не может быть меньше 1");
            }
            if (experience < 0) {
                throw new IllegalArgumentException("Опыта не может быть меньше нуля");
            }
            if (gold < 0) {
                throw new IllegalArgumentException("Золота не может быть меньше нуля");
            }

            return new Hero(this);
        }

    }

    @Override
    public Hit rollDamage() {
        Hit hit = weapon.rollDamage();
        return new Hit(hit.damage() + getLevelDamageBonus(), hit.critical());
    }

    public int getLevelDamageBonus() {
        return (level - 1) * DAMAGE_PER_LEVEL;
    }

    @Override
    public Damage receiveHit(int amount) {
        Damage damage = new Damage(amount);
        // применение цепочки защиты
        defense.handle(damage);
        health = Math.max(0, health - damage.getAmount());
        return damage;
    }

    @Override
    public boolean isAlive() {
        return health > 0;
    }

    public void rest() {
        health = getMaxHealth();
        defense = heroClass.createDefense(armor, level);
    }

    public int gainExperience(int amount) {
        experience += amount;
        int levelsGained = 0;
        while (experience >= getExperienceToNextLevel()) {
            experience -= getExperienceToNextLevel();
            level++;
            levelsGained++;
        }

        return levelsGained;
    }

    public void addGold(int amount) {
        gold += amount;
    }

    public void spendGold(int amount) {
        if (amount > gold) {
            throw new InsufficientGoldException(amount, gold);
        }

        gold -= amount;
    }

    public void addItem(Item item) {
        inventory.add(item);
    }

    public void removeItem(Item item) {
        if (!inventory.remove(item)) {
            throw new IllegalArgumentException("В инвентаре нет предмета " + item.getName());
        }
    }

    public void equip(Item item) {
        if (item instanceof Weapon newWeapon) {
            removeItem(newWeapon);
            inventory.add(weapon);
            weapon = newWeapon;
        } else if (item instanceof Armor newArmor) {
            removeItem(newArmor);
            inventory.add(armor);
            armor = newArmor;
            defense = heroClass.createDefense(armor, level);
        } else {
            throw new IllegalArgumentException("Предмет нельзя экипировать: " + item.getName());
        }
    }

    public boolean unlock(Achievement achievement) {
        if (achievements.contains(achievement)) {
            return false;
        }

        achievements.add(achievement);
        return true;
    }

    @Override
    public String getCode() {
        return heroClass.getCode();
    }

    @Override
    public String getName() {
        return name;
    }

    @Override
    public int getHealth() {
        return health;
    }

    @Override
    public int getMaxHealth() {
        return heroClass.getBaseHealth() + (level - 1) * HEALTH_PER_LEVEL;
    }

    public HeroClass getHeroClass() {
        return heroClass;
    }

    public int getLevel() {
        return level;
    }

    public int getExperience() {
        return experience;
    }

    public int getExperienceToNextLevel() {
        return level * EXPERIENCE_PER_LEVEL;
    }

    public int getGold() {
        return gold;
    }

    public Weapon getWeapon() {
        return weapon;
    }

    public Armor getArmor() {
        return armor;
    }

    public List<Item> getInventory() {
        return Collections.unmodifiableList(inventory);
    }

    public List<Achievement> getAchievements() {
        return Collections.unmodifiableList(achievements);
    }

}
```

### Защита героя на текущем уровне

Сколько у мага шансов уклониться от удара? На первом уровне — никаких, а с третьего — 10%. Игра уже учитывает это в бою. Теперь эти же числа понадобятся в интерфейсе, когда игрок откроет характеристики героя.

Откроем `HeroClass` в пакете `org.misis.tp.lab3.hero`. Вынесем расчет из `createDefense` в две перегрузки — `getEvasion(int level)` и `getBarrier(int level)`. Целиком класс будет выглядеть так:

```java
package org.misis.tp.lab3.hero;

import org.misis.tp.lab3.core.UnknownCodeException;
import org.misis.tp.lab3.defense.ArmorHandler;
import org.misis.tp.lab3.defense.BarrierHandler;
import org.misis.tp.lab3.defense.DamageHandler;
import org.misis.tp.lab3.defense.EvasionHandler;
import org.misis.tp.lab3.item.Armor;
import org.misis.tp.lab3.item.ItemCatalog;
import org.misis.tp.lab3.kit.MageKitFactory;
import org.misis.tp.lab3.kit.RangerKitFactory;
import org.misis.tp.lab3.kit.StarterKitFactory;
import org.misis.tp.lab3.kit.WarriorKitFactory;

import java.util.function.Function;

public enum HeroClass {

    WARRIOR("warrior", "Воин", 120, WarriorKitFactory::new, 0, 0),
    RANGER("ranger", "Следопыт", 100, RangerKitFactory::new, 0.15, 0),
    MAGE("mage", "Маг", 85, MageKitFactory::new, 0, 30);

    private final String code;
    private final String displayName;
    private final int baseHealth;
    private final Function<ItemCatalog, StarterKitFactory> starterKit;
    private final double evasion;
    private final int barrier;

    HeroClass(
        String code, String displayName, int baseHealth,
        Function<ItemCatalog, StarterKitFactory> starterKit,
        double evasion, int barrier
    ) {
        this.code = code;
        this.displayName = displayName;
        this.baseHealth = baseHealth;
        this.starterKit = starterKit;
        this.evasion = evasion;
        this.barrier = barrier;
    }

    public StarterKitFactory getStarterKit(ItemCatalog catalog) {
        return starterKit.apply(catalog);
    }

    public double getEvasion(int level) {
        return this == MAGE && level >= 3 ? 0.10 : evasion;
    }

    public int getBarrier(int level) {
        if (this == WARRIOR && level >= 3) return 20;
        if (this == RANGER && level >= 5) return 15;
        return barrier;
    }

    public DamageHandler createDefense(Armor armor, int level) {
        double evasion = getEvasion(level);
        int barrier = getBarrier(level);

        DamageHandler armorHandler = new ArmorHandler(armor.getDefense());
        DamageHandler first = armorHandler;

        if (evasion > 0) {
            first = new EvasionHandler(evasion);
            first.setNext(armorHandler);
        }
        if (barrier > 0) {
            armorHandler.setNext(new BarrierHandler(barrier));
        }

        return first;
    }

    public static HeroClass byCode(String code) {
        for (HeroClass heroClass : values()) {
            if (heroClass.code.equals(code)) {
                return heroClass;
            }
        }

        throw new UnknownCodeException("Класс героя", code);
    }

    public String getCode() {
        return code;
    }

    public String getDisplayName() {
        return displayName;
    }

    public int getBaseHealth() {
        return baseHealth;
    }

    public double getEvasion() {
        return evasion;
    }

    public int getBarrier() {
        return barrier;
    }

}
```

Когда игрок выбирает класс для нового героя, нам нужны стартовые характеристики. Их по-прежнему возвращают `getEvasion()` и `getBarrier()`. 
Для уже созданного героя передадим в эти методы его уровень. Так и UI, и `createDefense` получат одни и те же значения.

Хорошо, с исключениями разобрались, давайте также чуть дополним нашу экипировку.

### Характеристики оружия для сравнения предметов

Будущему фронтенд-клиенту понадобятся числа для сравнения характеристик предметов.

Сейчас часть этой информации доступна только внутри текстового описания. Разбирать строку вроде
"урон 14, шанс крита 40%" на клиенте будет не очень удобно, сделаем чуть по-другому.

Добавим геттер `getCriticalChance` в `Bow`. Он только читает характеристику и отдает ее вовне, что-то такое:

```java
package org.misis.tp.lab3.item;

import org.misis.tp.lab3.combat.Hit;
import org.misis.tp.lab3.core.Dice;

public class Bow extends Weapon {

    private static final int CRITICAL_MULTIPLIER = 2;

    private final double criticalChance;

    public Bow(String code, String name, int basePrice, int damage, double criticalChance) {
        super(code, name, basePrice, damage);
        this.criticalChance = criticalChance;
    }

    private Bow(Bow source) {
        super(source);
        this.criticalChance = source.criticalChance;
    }

    public double getCriticalChance() {
        return criticalChance;
    }

    @Override
    public Hit rollDamage() {
        if (Dice.getInstance().chance(criticalChance)) {
            return new Hit(getDamage() * CRITICAL_MULTIPLIER, true);
        }

        return new Hit(getDamage(), false);
    }

    @Override
    public Bow copy() {
        return new Bow(this);
    }

    @Override
    public String getDescription() {
        return String.format("урон %d, шанс крита %d%%", getDamage(), Math.round(criticalChance * 100));
    }

}
```

У `Staff` методы вычисления минимального и максимального урона уже существуют. Сделаем их публичными.
Сами формулы не меняем. Получается так:

```java
package org.misis.tp.lab3.item;

import org.misis.tp.lab3.combat.Hit;
import org.misis.tp.lab3.core.Dice;

public class Staff extends Weapon {

    private final double scatter;

    public Staff(String code, String name, int basePrice, int damage, double scatter) {
        super(code, name, basePrice, damage);
        this.scatter = scatter;
    }

    private Staff(Staff source) {
        super(source);
        this.scatter = source.scatter;
    }

    @Override
    public Hit rollDamage() {
        return new Hit(Dice.getInstance().roll(getMinDamage(), getMaxDamage()), false);
    }

    @Override
    public Staff copy() {
        return new Staff(this);
    }

    @Override
    public String getDescription() {
        return String.format("урон %d-%d", getMinDamage(), getMaxDamage());
    }

    public int getMinDamage() {
        return (int) Math.round(getDamage() * (1 - scatter));
    }

    public int getMaxDamage() {
        return (int) Math.round(getDamage() * (1 + scatter));
    }

}
```

На этом подготовка существующих классов завершена! Все остальное проходит проверку временем и не требует адаптации и расширения, мы сможем
использовать это все как есть, просто добавив новый контракт входа. Это не может не радовать.

Приступим же к этому добавлению, весь остальной код этой лабы будем добавлять в пакет `lab6`.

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

Опишем API с помощью **OpenAPI**. В описании будут адреса, методы, параметры запросов и возможные ответы. Когда напишем контроллеры и DTO, springdoc-openapi соберет по ним это описание и опубликует по адресу `/openapi`.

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
На сервере Spring декодирует параметр пути, так что в контроллер придет привычное `Маг Артур`. 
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

## Подключаем Spring Boot

Давайте переходить к реализации! Для начала подключим нужные зависимости (они помогут нам запустить наш сервер, не будем же мы с нуля его писать).

Для подключения зависимостей обновим `pom.xml`. Он лежит в корне нашего проекта, вставим туда:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.misis.tp</groupId>
    <artifactId>tp-lab-solutions</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <maven.compiler.parameters>true</maven.compiler.parameters>
        <spring-boot.version>3.5.6</spring-boot.version>
        <springdoc.version>2.8.13</springdoc.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <mockito.version>5.20.0</mockito.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>${springdoc.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-core</artifactId>
            <version>${mockito.version}</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.google.code.gson</groupId>
            <artifactId>gson</artifactId>
            <version>2.11.0</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <version>${spring-boot.version}</version>
                <configuration>
                    <mainClass>org.misis.tp.lab6.ApiApplication</mainClass>
                </configuration>
                <executions>
                    <execution>
                        <goals>
                            <goal>repackage</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.2</version>
                <configuration>
                    <failIfNoTests>true</failIfNoTests>
                    <argLine>
                        "-javaagent:${settings.localRepository}/org/mockito/mockito-core/${mockito.version}/mockito-core-${mockito.version}.jar"
                    </argLine>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>3.5.0</version>
            </plugin>
        </plugins>
    </build>

</project>
```

Теперь сохраним `pom.xml` и выполним `mvn compile` в терминале из папки с этим файлом. Maven подтянет зависимости для компиляции и соберет код. 

Если IDEA все равно будет подсвечивать дальнейшие импорты красным, нажмем значок Maven со стрелочками в редакторе `pom.xml`, чтобы обновить проект в самой IDE.

Spring Boot запускает встроенный сервер Tomcat, а Spring MVC находит контроллер для каждого запроса. Jackson читает JSON и записывает в него ответы. Jakarta Validation проверяет ограничения на полях входных DTO.
springdoc-openapi создает описание API в формате OpenAPI и подключает Swagger UI.

Для этой практики используем Spring Boot версии 3.5.6 и springdoc-openapi версии 2.8.13.

Gson остается для прежних файловых сохранений, Jackson используется на границе HTTP.
Переписывать хранилище на другой сериализатор не будем, пусть остается как есть.

Отлично, зависимости подключили, теперь давайте приступим к написанию кода.

## Описываем запросы и ответы

### DTO запросов

Создадим пакет `org.misis.tp.lab6.dto` и класс `GameRequests`. В нем сгруппируем DTO запросов как вложенные `record`, чтобы не заводить отдельный файл на каждый небольшой запрос.
При этом у каждого запроса будет свой тип, например `CreateHeroRequest` для создания героя и `PurchaseRequest` для покупки предмета.

```java
package org.misis.tp.lab6.dto;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Size;

public class GameRequests {

    public record CreateHeroRequest(
        @NotBlank @Size(max = 20) 
        @Pattern(regexp = "[\\p{L}\\p{N} _-]+", message = "допустимы буквы, цифры, пробел, дефис и подчеркивание") 
        @Schema(example = "Артур", requiredMode = Schema.RequiredMode.REQUIRED)
        String name,
        @NotBlank 
        @Schema(description = "Код класса", example = "warrior", requiredMode = Schema.RequiredMode.REQUIRED)
        String heroClassCode
    ) {
    }

    public record PurchaseRequest(
        @NotBlank 
        @Schema(description = "Код предмета", example = "iron-sword", requiredMode = Schema.RequiredMode.REQUIRED)
        String itemCode
    ) {
    }

    public record InventoryRequest(
        @NotNull @Min(0) 
        @Schema(description = "Индекс предмета в полученном инвентаре, начиная с нуля", example = "0", requiredMode = Schema.RequiredMode.REQUIRED)
        Integer inventoryIndex
    ) {
    }

    public record ExpeditionRequest(
        @NotBlank 
        @Schema(description = "Код локации", example = "forest", requiredMode = Schema.RequiredMode.REQUIRED)
        String locationCode,
        @NotBlank 
        @Schema(description = "Код тактики", example = "cautious", requiredMode = Schema.RequiredMode.REQUIRED)
        String tacticCode
    ) {
    }

}
```

При продаже и экипировке клиент передает `inventoryIndex` — позицию предмета в текущем инвентаре. Отсчет начинается с нуля.

Правила для полей запроса задаем аннотациями Jakarta Validation. `@NotBlank` требует хотя бы один непробельный символ, `@Size` ограничивает длину имени, а `@Min(0)` задает нижнюю границу индекса.

Также заметим, что для индекса используем оберточный `Integer`, а не примитив `int`. Если клиент пропустит это поле, его значение будет `null` и сработает `@NotNull`. 
С типом `int` пропущенный индекс мог бы превратиться в ноль и указать на первый предмет.

В `@Schema` указываем описание поля и пример для Swagger UI. Параметр `requiredMode = Schema.RequiredMode.REQUIRED` явно помечает поле как обязательное в схеме OpenAPI. 
Например, в документации будет видно, что при покупке предмета нужно обязательно передать `itemCode`. Когда запрос придет на сервер, значение проверит `@NotBlank`.

Супер, DTO запросов определили, теперь давайте определим DTO ответов нашего сервера.

### DTO ответов

Аналогично добавим `GameResponses` в тот же пакет. Тут будут определены те данные, которые сервер возвращает клиентам на их запросы.

Тоже много вложенных record классов, получится что-то вот такое:

```java
package org.misis.tp.lab6.dto;

import io.swagger.v3.oas.annotations.media.Schema;

import java.util.List;

public class GameResponses {
    
    @Schema(requiredProperties = {"code", "name", "bonusDamage", "bonusDefense", "bonusPrice"})
    public record EnchantmentResponse(
        String code,
        String name,
        int bonusDamage,
        double bonusDefense,
        int bonusPrice
    ) {
    }
    
    @Schema(requiredProperties = {"code", "name", "type", "description", "price", "sellPrice", "damage", "minDamage", "maxDamage", "criticalChance", "defense", "enchantments"})
    public record ItemResponse(
        String code,
        String name,
        @Schema(allowableValues = {"weapon", "armor"})
        String type,
        String description,
        @Schema(description = "Цена покупки в золоте")
        int price,
        @Schema(description = "Сколько золота герой получит при продаже")
        int sellPrice,
        @Schema(description = "Базовый урон оружия", types = {"integer", "null"})
        Integer damage,
        @Schema(description = "Минимальный урон оружия при обычном ударе", types = {"integer", "null"})
        Integer minDamage,
        @Schema(description = "Максимальный урон оружия при обычном ударе", types = {"integer", "null"})
        Integer maxDamage,
        @Schema(description = "Вероятность критического удара для лука, от 0 до 1", types = {"number", "null"})
        Double criticalChance,
        @Schema(description = "Доля урона, которую поглощает броня, от 0 до 1", types = {"number", "null"})
        Double defense,
        List<EnchantmentResponse> enchantments
    ) {
    }
    
    @Schema(requiredProperties = {"inventoryIndex", "item"})
    public record InventoryEntryResponse(
        @Schema(description = "Позиция предмета в инвентаре, начиная с нуля")
        int inventoryIndex,
        ItemResponse item
    ) {
    }
    
    @Schema(requiredProperties = {"code", "name", "description"})
    public record AchievementResponse(
        String code,
        String name,
        String description
    ) {
    }
    
    @Schema(requiredProperties = {"name", "heroClassCode", "heroClassName", "level", "levelDamageBonus", "evasion", "barrier", "health", "maxHealth", "experience", "experienceToNextLevel", "gold", "weapon", "armor", "inventory", "achievements"})
    public record HeroResponse(
        @Schema(description = "Уникальное имя героя, по которому к нему обращаются в API")
        String name,
        @Schema(description = "Код класса героя из ответа GET /api/v1/hero-classes")
        String heroClassCode,
        String heroClassName,
        int level,
        @Schema(description = "Прибавка за уровень героя к урону оружия")
        int levelDamageBonus,
        @Schema(description = "Вероятность уклонения на текущем уровне, от 0 до 1")
        double evasion,
        @Schema(description = "Сколько урона барьер может поглотить за бой")
        int barrier,
        int health,
        int maxHealth,
        @Schema(description = "Опыт, накопленный на текущем уровне")
        int experience,
        @Schema(description = "Порог опыта для перехода на следующий уровень")
        int experienceToNextLevel,
        int gold,
        ItemResponse weapon,
        ItemResponse armor,

        List<InventoryEntryResponse> inventory,
        List<AchievementResponse> achievements
    ) {
    }
    
    @Schema(requiredProperties = {"code", "name", "baseHealth", "evasion", "barrier", "starterKit"})
    public record HeroClassResponse(
        @Schema(description = "Код класса для запроса создания героя")
        String code,
        String name,
        int baseHealth,
        @Schema(description = "Вероятность уклонения от удара, от 0 до 1")
        double evasion,
        @Schema(description = "Начальная прочность магического барьера")
        int barrier,
        List<ItemResponse> starterKit
    ) {
    }
    
    @Schema(requiredProperties = {"code", "name", "recommendedLevel"})
    public record LocationResponse(
        @Schema(description = "Код локации для запроса экспедиции")
        String code,
        String name,
        int recommendedLevel
    ) {
    }
    
    @Schema(requiredProperties = {"code", "name", "description"})
    public record TacticResponse(
        @Schema(description = "Код тактики для запроса экспедиции")
        String code,
        String name,
        String description
    ) {
    }

    @Schema(description = "Результат покупки или продажи предмета", requiredProperties = {"item", "goldChange", "hero"})
    public record TradeResponse(
        ItemResponse item,
        @Schema(description = "Изменение золота героя. При покупке отрицательное, при продаже положительное.")
        int goldChange,
        @Schema(description = "Состояние героя после сделки")
        HeroResponse hero
    ) {
    }

    @Schema(description = "Экипированный предмет и состояние героя после смены снаряжения", requiredProperties = {"item", "hero"})
    public record EquipmentChangeResponse(
        ItemResponse item,
        HeroResponse hero
    ) {
    }

    @Schema(description = "Участник сражения в отчете об экспедиции", requiredProperties = {"code", "name", "maxHealth"})
    public record ParticipantResponse(
        @Schema(description = "Код класса героя или вида противника")
        String code,
        String name,
        int maxHealth
    ) {
    }

    @Schema(description = "Одно событие сражения", requiredProperties = {"round", "type", "source", "target", "amount", "targetHealthAfter"})
    public record BattleEventResponse(
        int round,
        @Schema(allowableValues = {"hit", "critical_hit", "evade", "absorb", "power_strike", "defend", "death"})
        String type,
        @Schema(allowableValues = {"hero", "enemy"})
        String source,
        @Schema(allowableValues = {"hero", "enemy"})
        String target,
        @Schema(description = "Нанесенный урон для hit и critical_hit, поглощенный урон для absorb. Для остальных событий 0.")
        int amount,
        @Schema(description = "Здоровье цели после события. Для power_strike и defend поле не используется.")
        int targetHealthAfter
    ) {
    }

    @Schema(description = "Исход сражения и последовательность событий в ней", requiredProperties = {"hero", "enemy", "outcome", "events"})
    public record BattleResponse(
        ParticipantResponse hero,
        ParticipantResponse enemy,
        @Schema(description = "Результат сражения для героя", allowableValues = {"victory", "defeat"})
        String outcome,
        @Schema(description = "События в порядке их возникновения")
        List<BattleEventResponse> events
    ) {
    }

    @Schema(description = "Изменения по итогам экспедиции", requiredProperties = {"experience", "gold", "loot", "levelsGained"})
    public record RewardsResponse(
        int experience,
        @Schema(description = "Изменение золота за поход. При поражении герой может потерять золото.")
        int gold,
        @Schema(description = "Добыча за поход. Если предмет не выпал, список пуст.")
        List<ItemResponse> loot,
        int levelsGained
    ) {
    }

    @Schema(description = "Отчет о завершенной экспедиции", requiredProperties = {"seed", "locationCode", "tacticCode", "battle", "rewards"})
    public record ExpeditionResponse(
        @Schema(description = "Начальное значение генератора случайных чисел для этой экспедиции", example = "42")
        String seed,
        String locationCode,
        String tacticCode,
        BattleResponse battle,
        RewardsResponse rewards
    ) {
    }

    @Schema(description = "Отчет об экспедиции и состояние героя после нее", requiredProperties = {"expedition", "hero"})
    public record ExpeditionResultResponse(
        ExpeditionResponse expedition,
        HeroResponse hero
    ) {
    }

}
```

Тут валидации нам уже не нужны, указываем только схемы, чтобы документация была более подробной.

Вместо enum будем использовать фиксированные строки, прописав их значения в allowableValues схем.

Сами ответы мы формируем исходя из того, что нам важно видеть именно на клиенте. И мы всегда можем их подправить, если поймем, что чего-то 
не хватает. При этом трогать сам код игры нам не придется, потому что маппинг из доменных объектов игры в наши DTO будет выполняться в отдельном слое (его напишем чуть дальше).

А пока давайте определим DTO для ошибок, которые могут возникать в нашей игре, опишем это дело в отдельном `record ApiError`, в том же пакете:

```java
package org.misis.tp.lab6.dto;

import io.swagger.v3.oas.annotations.media.Schema;

import java.util.List;

@Schema(description = "Тело ответа при ошибке запроса", requiredProperties = {"code", "message", "fields"})
public record ApiError(
    @Schema(description = "Код причины ошибки для фронтенд-клиента", example = "INSUFFICIENT_GOLD")
    String code,
    @Schema(description = "Сообщение об ошибке для игрока")
    String message,
    @Schema(description = "Нарушения ограничений полей при ошибке с кодом VALIDATION_ERROR. При любом другом коде сервер возвращает пустой массив.")
    List<FieldError> fields
) {

    @Schema(requiredProperties = {"field", "message"})
    public record FieldError(
        @Schema(description = "Имя поля в JSON-запросе", example = "name")
        String field,
        @Schema(description = "Какое требование валидации нарушено для этого поля")
        String message
    ) {
    }

}
```

`code` нужен браузеру для обработки ошибки, а `message` можно показать игроку.

### Преобразование игровых объектов в DTO

Допустим, клиент запросил данные героя. Фасад вернет нам объект `Hero`, а клиенту мы обещали `HeroResponse`. Давайте напишем в пакете `org.misis.tp.lab6` класс `ApiMapper`, который соберет такой ответ.

```java
package org.misis.tp.lab6;

import org.misis.tp.lab3.combat.BattleEvent;
import org.misis.tp.lab3.combat.BattleReport;
import org.misis.tp.lab3.combat.Participant;
import org.misis.tp.lab3.game.GameFacade;
import org.misis.tp.lab3.hero.Hero;
import org.misis.tp.lab3.hero.HeroClass;
import org.misis.tp.lab3.item.Armor;
import org.misis.tp.lab3.item.Bow;
import org.misis.tp.lab3.item.Enchantment;
import org.misis.tp.lab3.item.Item;
import org.misis.tp.lab3.item.Staff;
import org.misis.tp.lab3.item.Weapon;
import org.misis.tp.lab3.progress.Achievement;
import org.misis.tp.lab3.tactic.Tactic;
import org.misis.tp.lab3.world.ExpeditionReport;
import org.misis.tp.lab3.world.Location;
import org.misis.tp.lab3.world.Rewards;
import org.misis.tp.lab6.dto.GameResponses.AchievementResponse;
import org.misis.tp.lab6.dto.GameResponses.BattleEventResponse;
import org.misis.tp.lab6.dto.GameResponses.BattleResponse;
import org.misis.tp.lab6.dto.GameResponses.EnchantmentResponse;
import org.misis.tp.lab6.dto.GameResponses.EquipmentChangeResponse;
import org.misis.tp.lab6.dto.GameResponses.ExpeditionResponse;
import org.misis.tp.lab6.dto.GameResponses.ExpeditionResultResponse;
import org.misis.tp.lab6.dto.GameResponses.HeroClassResponse;
import org.misis.tp.lab6.dto.GameResponses.HeroResponse;
import org.misis.tp.lab6.dto.GameResponses.InventoryEntryResponse;
import org.misis.tp.lab6.dto.GameResponses.ItemResponse;
import org.misis.tp.lab6.dto.GameResponses.LocationResponse;
import org.misis.tp.lab6.dto.GameResponses.ParticipantResponse;
import org.misis.tp.lab6.dto.GameResponses.RewardsResponse;
import org.misis.tp.lab6.dto.GameResponses.TacticResponse;
import org.misis.tp.lab6.dto.GameResponses.TradeResponse;

import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

public class ApiMapper {

    private final GameFacade game;

    public ApiMapper(GameFacade game) {
        this.game = game;
    }

    public HeroClassResponse toHeroClassResponse(HeroClass heroClass) {
        var starterKit = game.getStarterKit(heroClass.getCode()).stream().map(this::toItemResponse).toList();
        return new HeroClassResponse(
            heroClass.getCode(), heroClass.getDisplayName(), heroClass.getBaseHealth(),
            heroClass.getEvasion(), heroClass.getBarrier(), starterKit
        );
    }

    public LocationResponse toLocationResponse(Location location) {
        return new LocationResponse(location.getCode(), location.getDisplayName(), location.getRecommendedLevel());
    }

    public TacticResponse toTacticResponse(Tactic tactic) {
        return new TacticResponse(tactic.getCode(), tactic.getDisplayName(), tactic.getDescription());
    }

    public HeroResponse toHeroResponse(Hero hero) {
        var heroClass = hero.getHeroClass();
        var achievements = hero.getAchievements().stream().map(this::toAchievementResponse).toList();

        return new HeroResponse(
            hero.getName(), heroClass.getCode(), heroClass.getDisplayName(),
            hero.getLevel(), hero.getLevelDamageBonus(), heroClass.getEvasion(hero.getLevel()),
            heroClass.getBarrier(hero.getLevel()), hero.getHealth(), hero.getMaxHealth(),
            hero.getExperience(), hero.getExperienceToNextLevel(), hero.getGold(),
            toItemResponse(hero.getWeapon()), toItemResponse(hero.getArmor()),
            toInventoryEntries(hero.getInventory()), achievements
        );
    }

    private List<InventoryEntryResponse> toInventoryEntries(List<Item> items) {
        List<InventoryEntryResponse> entries = new ArrayList<>();
        for (int index = 0; index < items.size(); index++) {
            entries.add(new InventoryEntryResponse(index, toItemResponse(items.get(index))));
        }
        return List.copyOf(entries);
    }

    private AchievementResponse toAchievementResponse(Achievement achievement) {
        return new AchievementResponse(
            achievement.getCode(), achievement.getDisplayName(), achievement.getDescription()
        );
    }

    public ItemResponse toItemResponse(Item item) {
        if (item == null) {
            return null;
        }

        Integer damage = null;
        if (item instanceof Weapon weapon) {
            damage = weapon.getDamage();
        }
        Integer minDamage = damage;
        Integer maxDamage = damage;
        if (item instanceof Staff staff) {
            minDamage = staff.getMinDamage();
            maxDamage = staff.getMaxDamage();
        }

        String type = item instanceof Weapon ? "weapon" : "armor";
        Double criticalChance = item instanceof Bow bow ? bow.getCriticalChance() : null;
        Double defense = item instanceof Armor armor ? armor.getDefense() : null;
        var enchantments = item.getEnchantments().stream().map(this::toEnchantmentResponse).toList();

        return new ItemResponse(
            item.getCode(), item.getName(), type, item.getDescription(),
            item.getPrice(), game.getSellPrice(item),
            damage, minDamage, maxDamage, criticalChance, defense, enchantments
        );
    }

    private EnchantmentResponse toEnchantmentResponse(Enchantment enchantment) {
        return new EnchantmentResponse(
            enchantment.code(), enchantment.name(), enchantment.bonusDamage(),
            enchantment.bonusDefense(), enchantment.bonusPrice()
        );
    }

    public TradeResponse toTradeResponse(Item tradedItem, int goldChange, HeroResponse hero) {
        return new TradeResponse(toItemResponse(tradedItem), goldChange, hero);
    }

    public EquipmentChangeResponse toEquipmentChangeResponse(Item equippedItem, HeroResponse hero) {
        return new EquipmentChangeResponse(toItemResponse(equippedItem), hero);
    }

    public ExpeditionResultResponse toExpeditionResultResponse(ExpeditionReport report, HeroResponse hero) {
        return new ExpeditionResultResponse(toExpeditionResponse(report), hero);
    }

    public ExpeditionResponse toExpeditionResponse(ExpeditionReport report) {
        return new ExpeditionResponse(
            Long.toString(report.seed()), report.locationCode(), report.tacticCode(),
            toBattleResponse(report.battle()), toRewardsResponse(report.rewards())
        );
    }

    private BattleResponse toBattleResponse(BattleReport battle) {
        var events = battle.events().stream().map(this::toBattleEventResponse).toList();
        return new BattleResponse(
            toParticipantResponse(battle.hero()), toParticipantResponse(battle.enemy()), toApiCode(battle.outcome()), events
        );
    }

    private ParticipantResponse toParticipantResponse(Participant participant) {
        return new ParticipantResponse(participant.code(), participant.name(), participant.maxHealth());
    }

    private BattleEventResponse toBattleEventResponse(BattleEvent event) {
        return new BattleEventResponse(
            event.round(), toApiCode(event.type()), toApiCode(event.source()), toApiCode(event.target()),
            event.amount(), event.targetHealthAfter()
        );
    }

    private String toApiCode(Enum<?> value) {
        return value.name().toLowerCase(Locale.ROOT);
    }

    private RewardsResponse toRewardsResponse(Rewards rewards) {
        List<ItemResponse> loot = rewards.loot() == null ? List.of() : List.of(toItemResponse(rewards.loot()));
        return new RewardsResponse(rewards.experience(), rewards.gold(), loot, rewards.levelsGained());
    }

}
```

Из зависимостей у нашего маппера только фасад, он нужен, чтобы получить цену продажи предмета, а не высчитывать ее самому.

В остальном класс самодостаточный, в нем довольно много логики подгонки объектов разных классов под один DTO (чего стоит только `ItemResponse`),
однако это необходимое зло, ради простоты нашего API.

Между прочим, часть этой прямо скажем довольно унылой работы по маппингу одних объектов в другие можно поручить библиотеке, особенно если у доменных классов и DTO совпадают почти все поля.

Например, можно использовать библиотеку `MapStruct`. Подробнее об этой замечательной библиотеке можно прочитать в [соответствующем руководстве](https://mapstruct.org/documentation/stable/reference/html/#basic-mappings).

Ладно, с этим закончили, теперь мы умеем преобразовывать объекты из нашей игры в ответы клиентам, осталось написать сервис, который будет
вызывать игровые методы через фасад, а наружу отдавать наши DTO.

## Добавляем API-сервис

Перед созданием сервиса давайте заведем исключение под случай, когда под переданным индексом нет предмета.

Класс положим в `org.misis.tp.lab6.error`:

```java
package org.misis.tp.lab6.error;

public class InventoryIndexException extends RuntimeException {

    public InventoryIndexException() {
        super("В инвентаре нет предмета с таким индексом");
    }

}
```

Отлично, теперь давайте напишем сам `GameApiService`. Через него контроллеры будут обращаться к игровому фасаду. 

Например, при продаже предмета этот сервис проверит запрос, вызовет метод фасада для продажи предмета и вернет результат вместе с обновленными данными героя.

Получим что-то вот такое:

```java
package org.misis.tp.lab6;

import org.misis.tp.lab3.game.GameFacade;
import org.misis.tp.lab3.hero.Hero;
import org.misis.tp.lab3.item.Item;
import org.misis.tp.lab3.world.ExpeditionReport;
import org.misis.tp.lab6.dto.GameRequests.CreateHeroRequest;
import org.misis.tp.lab6.dto.GameRequests.ExpeditionRequest;
import org.misis.tp.lab6.dto.GameRequests.InventoryRequest;
import org.misis.tp.lab6.dto.GameRequests.PurchaseRequest;
import org.misis.tp.lab6.dto.GameResponses.EquipmentChangeResponse;
import org.misis.tp.lab6.dto.GameResponses.ExpeditionResponse;
import org.misis.tp.lab6.dto.GameResponses.ExpeditionResultResponse;
import org.misis.tp.lab6.dto.GameResponses.HeroClassResponse;
import org.misis.tp.lab6.dto.GameResponses.HeroResponse;
import org.misis.tp.lab6.dto.GameResponses.ItemResponse;
import org.misis.tp.lab6.dto.GameResponses.LocationResponse;
import org.misis.tp.lab6.dto.GameResponses.TacticResponse;
import org.misis.tp.lab6.dto.GameResponses.TradeResponse;
import org.misis.tp.lab6.error.InventoryIndexException;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class GameApiService {

    private final GameFacade game;
    private final ApiMapper mapper;

    public GameApiService(GameFacade game) {
        this.game = game;
        mapper = new ApiMapper(game);
    }

    public synchronized List<HeroResponse> getHeroes() {
        return game.getHeroes().stream().map(mapper::toHeroResponse).toList();
    }

    public synchronized HeroResponse getHero(String name) {
        return mapper.toHeroResponse(game.getHero(name));
    }

    public synchronized HeroResponse createHero(CreateHeroRequest request) {
        return mapper.toHeroResponse(game.createHero(request.name(), request.heroClassCode()));
    }

    public synchronized List<HeroClassResponse> getHeroClasses() {
        return game.getHeroClasses().stream().map(mapper::toHeroClassResponse).toList();
    }

    public synchronized List<LocationResponse> getLocations() {
        return game.getLocations().stream().map(mapper::toLocationResponse).toList();
    }

    public synchronized List<TacticResponse> getTactics() {
        return game.getTactics().stream().map(mapper::toTacticResponse).toList();
    }

    public synchronized List<ItemResponse> getShop() {
        return game.getShowcase().stream().map(mapper::toItemResponse).toList();
    }

    public synchronized TradeResponse buy(String name, PurchaseRequest request) {
        Item item = game.buy(name, request.itemCode());
        return mapper.toTradeResponse(item, -item.getPrice(), mapper.toHeroResponse(game.getHero(name)));
    }

    public synchronized TradeResponse sell(String name, InventoryRequest request) {
        Hero hero = game.getHero(name);
        Item item = checkInventory(hero, request);
        int price = game.sell(name, request.inventoryIndex());
        return mapper.toTradeResponse(item, price, mapper.toHeroResponse(hero));
    }

    public synchronized EquipmentChangeResponse equip(String name, InventoryRequest request) {
        Hero hero = game.getHero(name);
        checkInventory(hero, request);
        Item item = game.equip(name, request.inventoryIndex());
        return mapper.toEquipmentChangeResponse(item, mapper.toHeroResponse(hero));
    }

    public synchronized ExpeditionResultResponse explore(String name, ExpeditionRequest request) {
        ExpeditionReport report = game.explore(name, request.locationCode(), request.tacticCode());
        return mapper.toExpeditionResultResponse(report, mapper.toHeroResponse(game.getHero(name)));
    }

    public synchronized List<ExpeditionResponse> getJournal(String name) {
        // Если героя нет, запрос должен вернуть 404. У существующего героя журнал может быть пустым.
        game.getHero(name);
        return game.getJournal(name).stream().map(mapper::toExpeditionResponse).toList();
    }
    
    private Item checkInventory(Hero hero, InventoryRequest request) {
        int index = request.inventoryIndex();
        if (index < 0 || index >= hero.getInventory().size()) {
            throw new InventoryIndexException();
        }
        return hero.getInventory().get(index);
    }

}
```

В целом наш сервис это просто прослойка над фасадом. С небольшой дополнительной логикой при продаже предмета из инвентаря.

Аннотация `@Service` позволяет Spring найти наш сервис. По умолчанию в контексте приложения будет один его экземпляр. При создании сервиса Spring сам передаст ему фасад через конструктор. Такой способ передавать объекту его зависимости называется [dependency injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html).

Хорошо, сервис написан, переходим к контроллерам, которые будут принимать запросы клиентов.

## Пишем HTTP-контроллеры

Разделим запросы между тремя контроллерами. Первый возвращает игровой каталог, второй отвечает за героев, третий — за игровые действия.

### Игровой каталог

Из каталога клиент узнает, какие классы героев, локации и тактики доступны игроку и что можно купить в магазине.

Создадим `CatalogController` в пакете `org.misis.tp.lab6.controller`. В этом же пакете позже разместим два остальных контроллера.

```java
package org.misis.tp.lab6.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import org.misis.tp.lab6.GameApiService;
import org.misis.tp.lab6.dto.ApiError;
import org.misis.tp.lab6.dto.GameResponses.HeroClassResponse;
import org.misis.tp.lab6.dto.GameResponses.ItemResponse;
import org.misis.tp.lab6.dto.GameResponses.LocationResponse;
import org.misis.tp.lab6.dto.GameResponses.TacticResponse;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/api/v1")
@Tag(name = "Игровой каталог", description = "Классы героев, локации, тактики и товары в магазине")
@ApiResponse(responseCode = "500", description = "Внутренняя ошибка сервера",
    content = @Content(schema = @Schema(implementation = ApiError.class)))
public class CatalogController {

    private final GameApiService game;

    public CatalogController(GameApiService game) {
        this.game = game;
    }

    @GetMapping("/hero-classes")
    @Operation(summary = "Классы героев и стартовое снаряжение")
    @ApiResponse(responseCode = "200", description = "Список классов", useReturnTypeSchema = true)
    public List<HeroClassResponse> getHeroClasses() {
        return game.getHeroClasses();
    }

    @GetMapping("/locations")
    @Operation(summary = "Локации и рекомендуемые уровни")
    @ApiResponse(responseCode = "200", description = "Список локаций", useReturnTypeSchema = true)
    public List<LocationResponse> getLocations() {
        return game.getLocations();
    }

    @GetMapping("/tactics")
    @Operation(summary = "Тактики боя")
    @ApiResponse(responseCode = "200", description = "Список тактик", useReturnTypeSchema = true)
    public List<TacticResponse> getTactics() {
        return game.getTactics();
    }

    @GetMapping("/shop/items")
    @Operation(summary = "Ассортимент магазина")
    @ApiResponse(responseCode = "200", description = "Товары в магазине", useReturnTypeSchema = true)
    public List<ItemResponse> getShop() {
        return game.getShop();
    }

}
```

Аннотация `@RestController` над этим классом означает, что возвращаемое значение сериализуется в тело HTTP-ответа в виде JSON. Как раз то, 
что нам и надо!

Аннотация `@RequestMapping` задает общий префикс адресов класса, а `@GetMapping` и `@PostMapping` над методами — конкретные эндпоинты.
Заметим, что контроллер получает написанный нами `GameApiService` через конструктор. Вызывать этот конструктор будет сам Spring, через все тот же механизм
dependency injection.

Хорошо, давайте перейдем к следующему контроллеру.

### Герои

Теперь добавим контроллер для создания и чтения героев, в целом все то же самое, только операции другие:

```java
package org.misis.tp.lab6.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.headers.Header;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.misis.tp.lab6.GameApiService;
import org.misis.tp.lab6.dto.ApiError;
import org.misis.tp.lab6.dto.GameRequests.CreateHeroRequest;
import org.misis.tp.lab6.dto.GameResponses.HeroResponse;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.util.UriComponentsBuilder;

import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/api/v1/heroes")
@Tag(name = "Герои")
@ApiResponse(responseCode = "500", description = "Внутренняя ошибка сервера",
    content = @Content(schema = @Schema(implementation = ApiError.class)))
public class HeroController {

    private final GameApiService game;

    public HeroController(GameApiService game) {
        this.game = game;
    }

    @GetMapping
    @Operation(summary = "Список героев")
    @ApiResponse(responseCode = "200", description = "Список героев", useReturnTypeSchema = true)
    public List<HeroResponse> getHeroes() {
        return game.getHeroes();
    }

    @GetMapping("/{heroName}")
    @Operation(summary = "Герой, инвентарь, экипировка и достижения")
    @ApiResponse(responseCode = "200", description = "Данные героя", useReturnTypeSchema = true)
    @ApiResponse(responseCode = "404", description = "Герой не найден",
        content = @Content(schema = @Schema(implementation = ApiError.class)))
    public HeroResponse getHero(@PathVariable String heroName) {
        return game.getHero(heroName);
    }

    @PostMapping
    @Operation(summary = "Создать героя")
    @ApiResponse(responseCode = "201", description = "Герой создан", useReturnTypeSchema = true,
        headers = @Header(name = "Location", description = "Адрес созданного героя", schema = @Schema(type = "string")))
    @ApiResponse(responseCode = "400", description = "Некорректный запрос или неизвестный класс героя",
        content = @Content(schema = @Schema(implementation = ApiError.class)))
    @ApiResponse(responseCode = "409", description = "HERO_NAME_TAKEN — имя уже занято",
        content = @Content(schema = @Schema(implementation = ApiError.class)))
    public ResponseEntity<HeroResponse> createHero(@Valid @RequestBody CreateHeroRequest request) {
        HeroResponse hero = game.createHero(request);
        URI location = UriComponentsBuilder.fromPath("/api/v1/heroes/{name}")
            .buildAndExpand(hero.name()).encode().toUri();
        return ResponseEntity.created(location).body(hero);
    }

}
```

В пути `/api/v1/heroes/{heroName}` часть `{heroName}` — это переменная пути.
Например, при запросе `GET /api/v1/heroes/Arthur` Spring передаст строку `Arthur` в аргумент метода `heroName`, помеченный аннотацией `@PathVariable`. 
Подробнее о переменных пути можно почитать [в документации Spring](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html#mvc-ann-requestmapping-uri-templates).

По аннотации `@RequestBody` Spring прочитает JSON из тела запроса и передаст в метод готовый DTO. Аннотация `@Valid` включит проверку его полей до вызова метода.

В `@ApiResponse` над методом создания героя описываем статус `201` и заголовок `Location`. Для ответа `409` указываем причину конфликта и тип тела `ApiError`. Эти аннотации нужны Swagger UI.

При создании героя возвращаем `ResponseEntity`, потому что нам нужно явно установить код ответа `201` и заголовок `Location`.
Адрес созданного героя строим через `UriComponentsBuilder`, чтобы кириллица и пробелы корректно кодировались.

Для остальных ручек `ResponseEntity` не нужен, Spring сам преобразует возвращаемый объект в ответ с телом JSON и кодом 200.

Хорошо, теперь остался контроллер с непосредственно действиями в рамках нашей игры.

### Игровые действия

В последнем контроллере соберем ручки, связанные с покупкой и продажей предметов, сменой экипировки и походами в экспедицию.

В целом, опять же, общая структура похожая, но класс новый:

```java
package org.misis.tp.lab6.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.misis.tp.lab6.GameApiService;
import org.misis.tp.lab6.dto.ApiError;
import org.misis.tp.lab6.dto.GameRequests.ExpeditionRequest;
import org.misis.tp.lab6.dto.GameRequests.InventoryRequest;
import org.misis.tp.lab6.dto.GameRequests.PurchaseRequest;
import org.misis.tp.lab6.dto.GameResponses.EquipmentChangeResponse;
import org.misis.tp.lab6.dto.GameResponses.ExpeditionResponse;
import org.misis.tp.lab6.dto.GameResponses.ExpeditionResultResponse;
import org.misis.tp.lab6.dto.GameResponses.TradeResponse;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/api/v1/heroes/{heroName}")
@Tag(name = "Игра")
@ApiResponse(responseCode = "500", description = "Внутренняя ошибка сервера",
    content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "404", description = "Герой не найден",
    content = @Content(schema = @Schema(implementation = ApiError.class)))
public class GameplayController {

    private final GameApiService game;

    public GameplayController(GameApiService game) {
        this.game = game;
    }

    @PostMapping("/purchases")
    @Operation(summary = "Купить предмет")
    @ApiResponse(responseCode = "200", description = "Предмет куплен", useReturnTypeSchema = true)
    @ApiResponse(responseCode = "409", description = "INSUFFICIENT_GOLD — недостаточно золота",
        content = @Content(schema = @Schema(implementation = ApiError.class)))
    public TradeResponse buy(
        @PathVariable String heroName, 
        @Valid @RequestBody PurchaseRequest request
    ) {
        return game.buy(heroName, request);
    }

    @PostMapping("/sales")
    @Operation(summary = "Продать предмет из инвентаря")
    @ApiResponse(responseCode = "200", description = "Предмет продан", useReturnTypeSchema = true)
    @ApiResponse(responseCode = "400", description = "Некорректный запрос или индекс предмета",
        content = @Content(schema = @Schema(implementation = ApiError.class)))
    public TradeResponse sell(
        @PathVariable String heroName, 
        @Valid @RequestBody InventoryRequest request
    ) {
        return game.sell(heroName, request);
    }

    @PostMapping("/equipment-changes")
    @Operation(summary = "Экипировать предмет", description = "Предыдущий экипированный предмет возвращается в инвентарь.")
    @ApiResponse(responseCode = "200", description = "Предмет экипирован", useReturnTypeSchema = true)
    public EquipmentChangeResponse equip(
        @PathVariable String heroName, 
        @Valid @RequestBody InventoryRequest request
    ) {
        return game.equip(heroName, request);
    }

    @PostMapping("/expeditions")
    @Operation(summary = "Провести экспедицию")
    @ApiResponse(responseCode = "200", description = "Экспедиция завершена", useReturnTypeSchema = true)
    public ExpeditionResultResponse explore(
        @PathVariable String heroName, 
        @Valid @RequestBody ExpeditionRequest request
    ) {
        return game.explore(heroName, request);
    }

    @GetMapping("/expeditions")
    @Operation(summary = "Журнал экспедиций")
    @ApiResponse(responseCode = "200", description = "Журнал экспедиций", useReturnTypeSchema = true)
    public List<ExpeditionResponse> getJournal(@PathVariable String heroName) {
        return game.getJournal(heroName);
    }

}
```

У всех методов имя героя приходит из общего пути `/api/v1/heroes/{heroName}`. Контроллер передает его в `GameApiService` вместе с данными запроса.

Хорошо, контроллеры написаны, но вот логики обработки ошибок для нашего HTTP API у нас пока нет. Давайте исправлять.

## Обрабатываем ошибки в одном месте

Не будем писать одинаковые `try/catch` в каждом контроллере. Добавим `@RestControllerAdvice` —
общий обработчик исключений для HTTP-слоя.

Создадим класс в пакете `org.misis.tp.lab6.error`:

```java
package org.misis.tp.lab6.error;

import jakarta.servlet.http.HttpServletRequest;
import org.misis.tp.lab3.core.HeroAlreadyExistsException;
import org.misis.tp.lab3.core.HeroNotFoundException;
import org.misis.tp.lab3.core.InsufficientGoldException;
import org.misis.tp.lab3.core.UnknownCodeException;
import org.misis.tp.lab6.dto.ApiError;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.List;

@RestControllerAdvice
public class ApiExceptionHandler {

    private static final Logger LOG = LoggerFactory.getLogger(ApiExceptionHandler.class);

    @ExceptionHandler(HeroNotFoundException.class)
    public ResponseEntity<ApiError> heroNotFound(HeroNotFoundException error) {
        return response(HttpStatus.NOT_FOUND, "HERO_NOT_FOUND", error.getMessage());
    }

    @ExceptionHandler(HeroAlreadyExistsException.class)
    public ResponseEntity<ApiError> heroExists(HeroAlreadyExistsException error) {
        return response(HttpStatus.CONFLICT, "HERO_NAME_TAKEN", error.getMessage());
    }

    @ExceptionHandler(InsufficientGoldException.class)
    public ResponseEntity<ApiError> insufficientGold(InsufficientGoldException error) {
        return response(HttpStatus.CONFLICT, "INSUFFICIENT_GOLD", error.getMessage());
    }

    @ExceptionHandler(UnknownCodeException.class)
    public ResponseEntity<ApiError> unknownCode(UnknownCodeException error) {
        return response(HttpStatus.BAD_REQUEST, "UNKNOWN_CODE", error.getMessage());
    }

    @ExceptionHandler(InventoryIndexException.class)
    public ResponseEntity<ApiError> inventoryIndex(InventoryIndexException error) {
        return response(HttpStatus.BAD_REQUEST, "INVALID_INVENTORY_INDEX", error.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> validation(MethodArgumentNotValidException error) {
        List<ApiError.FieldError> fields = error.getBindingResult().getFieldErrors().stream()
            .map(field -> new ApiError.FieldError(field.getField(), field.getDefaultMessage())).toList();
        return ResponseEntity.badRequest().body(new ApiError("VALIDATION_ERROR", "Проверьте поля запроса", fields));
    }

    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<ApiError> unexpected(RuntimeException error, HttpServletRequest request) {
        LOG.error("Возникла ошибка при обработке {} {}", request.getMethod(), request.getRequestURI(), error);
        return response(HttpStatus.INTERNAL_SERVER_ERROR, "INTERNAL_ERROR", "Не удалось выполнить запрос");
    }

    private ResponseEntity<ApiError> response(HttpStatus status, String code, String message) {
        return ResponseEntity.status(status).body(new ApiError(code, message, List.of()));
    }

}
```

В `@ExceptionHandler` мы указываем тип ошибки и возвращаем соответствующий `ResponseEntity<ApiError>`.
Для ошибок валидации отдельная логика, там мы собираем ошибки полей, делаем это тоже с помощью инструментов, которые нам дает Spring.

Если в игровом коде возникнет непредвиденное исключение типа `RuntimeException`, его обработает метод `unexpected`. 
Он записывает стактрейс ошибки в логи сервера, а клиент получает короткий код `INTERNAL_ERROR` и понимает, что что-то на сервере не так.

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


Отлично, теперь давайте внесем завершающие штрихи и будем проверять работоспособность нашего приложения!

## Настройка приложения и Swagger UI

### Точка входа

Создадим `ApiApplication`, точку входа для запуска сервера, без нее при запуске будет открываться терминал:

```java
package org.misis.tp.lab6;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ApiApplication {

    public static void main(String[] args) {
        SpringApplication.run(ApiApplication.class, args);
    }

}
```

Spring начинает поиск компонентов с пакета `lab6`, где лежит `ApiApplication`. Игровые классы из `lab3` подключим через конфигурацию ниже.

### Общие компоненты

В `ApiConfiguration` подключим игровой фасад как Spring компонент, а также настроим OpenAPI.

Получится что-то такое:

```java
package org.misis.tp.lab6;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.servers.Server;
import org.misis.tp.lab3.game.GameFacade;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.nio.file.Path;
import java.util.List;

@Configuration
public class ApiConfiguration {

    @Bean
    public GameFacade gameFacade(@Value("${game.save-file}") String saveFile) {
        return new GameFacade(Path.of(saveFile));
    }

    @Bean
    public OpenAPI gameOpenApi() {
        return new OpenAPI()
            .info(new Info().title("API нашей замечательной игры").version("1.0.0"))
            .servers(List.of(new Server().url("/")));
    }

}
```

В `ApiConfiguration` создадим фасад через `@Bean`. Путь к сохранению будет читаться из настройки `game.save-file` нашего приложения.
Теперь фасад будет попадать в остальные наши компоненты с помощью механизмов Spring, нам не надо будет прокидывать его вручную.

Настройка `OpenAPI` задает название нашего API, версию контракта и относительный адрес сервера `/`.

Дальше давайте пропишем настройки нашего сервера.

### Настройки сервера

При запуске Spring Boot читает настройки из ресурсов приложения. Укажем, где запустить сервер, куда сохранять героев и по какому адресу открыть Swagger UI. Для этого создадим файл `src/main/resources/application.properties`:

```properties
server.port = 8080
server.address = localhost
game.save-file = saves/api-heroes.json
spring.jackson.deserialization.fail-on-unknown-properties = false
springdoc.api-docs.path = /openapi
springdoc.swagger-ui.path = /docs
springdoc.swagger-ui.try-it-out-enabled = true
springdoc.override-with-generic-response = false
springdoc.default-produces-media-type = application/json
```

Что эти настройки дают нам при запуске? Благодаря `server.address` и `server.port` к игре можно обратиться с вашего компьютера по адресу `http://localhost:8080`. 
Имя `localhost` обозначает ваш же компьютер.

`game.save-file` задает путь относительно рабочей директории процесса.
У API отдельное сохранение, поэтому игра через HTTP API не перезаписывает сохранения, которые создаются при игре через терминал.

Настройки `springdoc.*` задают адреса описания API и Swagger UI. Благодаря `try-it-out-enabled` форму запроса в Swagger UI можно заполнять сразу после открытия операции.

Супер, мы на финишной прямой, давайте запустим наш сервер и проверим, все ли с ним хорошо!

## Запускаем сервер и проверяем руками

Теперь запустим наш сервер и пройдем небольшой сценарий от лица игрока. Создадим героя, купим ему снаряжение и отправимся в экспедицию.

Все команды ниже выполняются из каталога Java-проекта, где лежит `pom.xml`. Для запуска сервера выполним:

```bash
mvn spring-boot:run
```

Когда сервер запустится, в логе появятся сообщения `Tomcat started on port 8080` и `Started ApiApplication`.

Отлично, сервер запущен!

Откройте [Swagger UI](http://localhost:8080/docs). Должны появиться группы операций "Игровой каталог", "Герои" и "Игра".

Раскройте группу и выберите операцию. Если она принимает параметры, Swagger UI покажет их в разделе **Parameters**, а для JSON откроет редактор **Request body**. Нажмите **Execute** и посмотрите в **Server response**, какой статус и какие данные вернул наш сервер.

### Создание и чтение героя

Начнем с выбора класса. В группе "Игровой каталог" раскройте `GET /api/v1/hero-classes` и нажмите **Execute**. 
Найдите мага в списке и посмотрите на поле `code`. Значение `mage` нам понадобится при создании героя.

![Ответ каталога с кодом класса mage](images/hero-classes.png)

В группе "Герои" раскройте `POST /api/v1/heroes`, вставьте в **Request body** следующий JSON и нажмите **Execute**:

```json
{"name": "Merlin", "heroClassCode": "mage"}
```

![Заполненное тело запроса на создание мага Merlin](images/create-hero.png)

В **Server response** увидим статус `201`. В **Response body** будут данные нашего персонажа: 50 золота, 85 максимального здоровья и пустой инвентарь. 

В **Response headers** найдите заголовок `Location` с путем `/api/v1/heroes/Merlin`.

![Ответ со статусом 201, данными Merlin и заголовком Location](images/hero-created.png)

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

Создадим тестовый класс `src/test/java/org/misis/tp/lab6/GameApiTest.java`:

```java
package org.misis.tp.lab6;

import com.fasterxml.jackson.databind.JsonNode;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;

import java.net.URI;
import java.nio.file.Path;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class GameApiTest {

    @TempDir
    static Path directory;

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("game.save-file", () -> directory.resolve("heroes.json").toString());
    }

    @Autowired
    TestRestTemplate http;

    @Test
    @DisplayName("Созданного героя можно прочитать по адресу из Location")
    void readsCreatedHeroByLocation() {
        // Arrange — создаем героя и получаем его адрес
        String name = "Маг Артур";
        var created = http.postForEntity(
            "/api/v1/heroes",
            Map.of("name", name, "heroClassCode", "mage"), JsonNode.class
        );

        assertEquals(201, created.getStatusCode().value());
        URI location = created.getHeaders().getLocation();
        assertNotNull(location);

        // Act — запрашиваем героя по адресу из Location
        var found = http.getForEntity(URI.create(http.getRootUri()).resolve(location), JsonNode.class);
        
        // Assert
        assertEquals(200, found.getStatusCode().value());
        assertEquals(name, found.getBody().path("name").asText());
        assertEquals(created.getBody(), found.getBody());
    }

    @Test
    @DisplayName("При пустом имени клиент получает статус 400 и причину ошибки")
    void rejectsBlankName() {
        var request = Map.of("name", " ", "heroClassCode", "mage");
        
        var response = http.postForEntity("/api/v1/heroes", request, JsonNode.class);
        
        assertEquals(400, response.getStatusCode().value());
        assertEquals("VALIDATION_ERROR", response.getBody().path("code").asText());
    }

    @Test
    @DisplayName("Продажа по неверному индексу сохраняет предмет")
    void rejectsMissingInventoryItem() {
        // Arrange — создаем героя и покупаем кольчугу
        String name = "Merlin";
        String path = "/api/v1/heroes/" + name;
        var created = http.postForEntity(
            "/api/v1/heroes",
            Map.of("name", name, "heroClassCode", "mage"), JsonNode.class
        );
        assertEquals(201, created.getStatusCode().value());

        var bought = http.postForEntity(path + "/purchases", Map.of("itemCode", "chainmail"), JsonNode.class);
        assertEquals(200, bought.getStatusCode().value());

        // Act — пытаемся продать предмет по индексу 1
        var sale = http.postForEntity(
            path + "/sales",
            Map.of("inventoryIndex", 1), JsonNode.class
        );

        // Assert
        assertEquals(400, sale.getStatusCode().value());
        assertEquals("INVALID_INVENTORY_INDEX", sale.getBody().path("code").asText());

        var current = http.getForEntity(path, JsonNode.class);
        assertEquals(200, current.getStatusCode().value());
        assertEquals(bought.getBody().path("hero"), current.getBody());
    }

}
```

В первом тесте обратите внимание на второй запрос. Сервер сам указал путь к созданному герою в заголовке
`Location`. Метод `resolve` объединяет этот путь с адресом тестового сервера. Если сервер ошибется при
кодировании пробела или кириллицы в имени "Маг Артур", тест обнаружит это при попытке прочитать героя.

Во втором тесте имя из одного пробела проходит разбор JSON, но нарушает правило валидации имени.
`postForEntity` возвращает ответ сервера и при статусе `400`. Поэтому в одном тесте мы можем проверить и статус
через `getStatusCode()`, и причину ошибки в JSON через `getBody().path("code")`.

В третьем тесте единственный предмет лежит под индексом 0. После отказа в продаже по индексу 1 снова запрашиваем героя и сравниваем его с ответом на покупку. 
Так тест проверяет и ошибку, и сохранность игрового состояния.

Как эти запросы попадают на наш сервер? `@SpringBootTest` с параметром `RANDOM_PORT` запускает приложение
на свободном порту. Spring подставляет адрес сервера в `TestRestTemplate`. Запрос проходит через настоящий
контроллер, а результат возвращается клиенту в виде JSON. Как и в пятой лабораторной, для файлов используем
`@TempDir`. Здесь временный каталог общий для тестового класса, а через `@DynamicPropertySource` мы указываем
приложению, где сохранить тестовых героев.

Запустим все тесты, включая предыдущие лабораторные:

```bash
mvn test
```

Все должно быть зеленое.

## Что получилось

Поздравляю! Вы написали полноценный бэкенд для нашей игры. Если очень захочется, этот бэкенд можно развернуть не только на локальном ноутбуке,
но и на удаленном сервере, и посылать запросы к нему из любой точки мира.

Однако играть через Swagger UI не очень удобно. Давайте подключим к нашей игре фронтенд!

## Подключение готового фронтенда

Оставьте Spring запущенным на `localhost:8080`. Скачайте [архив с игрой](./camp-client.zip) и распакуйте его в любую папку.
Внутри лежат папка `dist` с готовым клиентом и файл `start.mjs`. Откройте терминал рядом с этим файлом и выполните `node -v`. Для запуска подойдет Node.js версии 18 или новее.

Если терминал не нашел команду или версия старее 18, выберите LTS-версию для своей операционной системы и установите ее по инструкции на [сайте Node.js](https://nodejs.org/en/download). 
После установки откройте терминал заново и еще раз проверьте версию командой `node -v`.

Теперь запустите клиент:

```bash
node start.mjs
```

Откройте [игру в браузере](http://localhost:3000). Выберите мага, которого создали до этого, и загляните в его инвентарь. Там будут те же предметы, которые мы видели в Swagger UI.

Супер! Через понятный UI играть гораздо приятнее. Попробуйте победить дракона :)
