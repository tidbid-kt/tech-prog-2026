# Лаба 6 — практика на Python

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

Использовать мы для этого будем фреймворк FastAPI. Вместе с Pydantic и Swagger UI он позволит нам автоматически документировать и удобно тестировать наш API.

Но сначала, по традиции, учтем неучтенное в предыдущих лабораторных работах, после чего спроектируем контракт нашего API, после этого напишем уже
полноценный HTTP-слой.

Код игры остается в пакете `labs.lab3`, двигать ничего не нужно. Новую точку входа и классы API разместим в `labs.lab6`.

Новые и измененные классы ниже приведены целиком. Для HTTP-слоя создадим папку `labs/lab6`, а внутри нее — `controllers`. В каждую положим пустой файл `__init__.py`. Все пути ниже указаны от папки проекта, в которой лежат `labs` и `tests`. Например, точка входа будет в файле `labs/lab6/app.py`.

## Подготовка

Давайте в первую очередь чуть поправим то, как наш код выбрасывает исключения.

В консоли было достаточно показать игроку сообщение об ошибке. Теперь тот же ответ получит браузер. Если имя героя уже занято, он может предложить другое имя, а если не хватает золота — вернуть игрока в лавку.

Чтобы отличить один случай от другого, добавим в игру отдельные типы исключений. Тогда текст сообщения можно будет поменять, не затронув обработку ошибки.

### Улучшение исключений

В пакете `labs.lab3.core` добавим три класса для ошибок игры. Поместим их в один файл `game_errors.py`. Начнем со случая, когда игрок пытается выбрать героя, которого нет в сохранениях:

```python
class HeroNotFoundError(ValueError):
    def __init__(self, name: str):
        super().__init__(f"Герой с именем {name} не существует")
```

При создании героя возможна обратная ситуация — имя уже занято. Для нее заведем второе исключение:

```python
class HeroAlreadyExistsError(ValueError):
    def __init__(self, name: str):
        super().__init__(f"Герой с именем {name} уже существует")
```

Третье исключение пригодится, когда герою не хватает золота на покупку:

```python
class InsufficientGoldError(ValueError):
    def __init__(self, price: int, gold: int):
        super().__init__(f"Не хватает золота: нужно {price}, есть {gold}")
```

Все три исключения наследуются от `ValueError`, поэтому существующие обработчики консоли продолжат их перехватывать. Эти исключения могут возникнуть и при игре через консоль, так что HTTP-статус назначим позже, в обработчике ошибок API.

Супер, исключения добавили, теперь давайте их прокидывать.

Заменим исключения в `GameFacade.get_hero` и `GameFacade.create_hero`. Остальные методы фасада не меняются. В `labs/lab3/game/game_facade.py` получится что-то такое:

```python
from pathlib import Path
from ..core.game_errors import HeroAlreadyExistsError, HeroNotFoundError
from ..camp.merchant import Merchant
from ..combat.outcome import Outcome
from ..core.unknown_code_error import UnknownCodeError
from ..hero.hero import Hero
from ..hero.hero_class import HeroClass
from ..item.default_catalog import (
    create_default_catalog,
    IRON_SWORD,
    ELVEN_BOW,
    EMBER_STAFF,
    CHAINMAIL,
    PLATE_ARMOR,
)
from ..item.item import Item
from ..world.forest import Forest
from ..world.haunted_manor import HauntedManor
from ..world.crypt import Crypt
from ..world.dragon_lair import DragonLair
from ..world.location_registry import LocationRegistry
from ..world.expedition_report import ExpeditionReport
from ..tactic.balanced_tactic import BalancedTactic
from ..tactic.aggressive_tactic import AggressiveTactic
from ..tactic.cautious_tactic import CautiousTactic
from ..tactic.tactic import Tactic
from ..event.game_event import GameEvent
from ..event.game_event_type import GameEventType
from ..event.game_event_publisher import GameEventPublisher
from ..progress.achievement_tracker import AchievementTracker
from ..progress.expedition_journal import ExpeditionJournal
from ..storage.file_hero_repository import FileHeroRepository
from ..storage.caching_hero_repository import CachingHeroRepository


class GameFacade:
    def __init__(self, save_file: Path) -> None:
        self._catalog = create_default_catalog()
        self._locations = LocationRegistry(
            [
                Forest(self._catalog),
                HauntedManor(self._catalog),
                Crypt(self._catalog),
                DragonLair(self._catalog),
            ]
        )
        self.tactics = (BalancedTactic(), AggressiveTactic(), CautiousTactic())
        self._merchant = Merchant(self._catalog, [IRON_SWORD, ELVEN_BOW, EMBER_STAFF, CHAINMAIL, PLATE_ARMOR])
        self._heroes = CachingHeroRepository(FileHeroRepository(save_file, self._catalog))
        self._events = GameEventPublisher()
        self._journal = ExpeditionJournal()
        achievements = AchievementTracker()
        self._events.subscribe(GameEventType.VICTORY, achievements)
        self._events.subscribe(GameEventType.LEVEL_UP, achievements)
        self._events.subscribe(GameEventType.VICTORY, self._journal)
        self._events.subscribe(GameEventType.DEFEAT, self._journal)

    @property
    def hero_classes(self):
        return tuple(HeroClass)

    def get_starter_kit(self, code: str) -> tuple[Item, Item]:
        kit = HeroClass.by_code(code).starter_kit(self._catalog)
        return kit.create_weapon(), kit.create_armor()

    @property
    def locations(self):
        return self._locations.all

    def get_location(self, code: str):
        return self._locations.get(code)

    def get_tactic(self, code: str) -> Tactic:
        for tactic in self.tactics:
            if tactic.code == code:
                return tactic
        raise UnknownCodeError("Тактика", code)

    @property
    def showcase(self):
        return self._merchant.showcase

    def sell_price(self, item: Item) -> int:
        return self._merchant.sell_price(item)

    @property
    def heroes(self) -> list[Hero]:
        return self._heroes.find_all()

    def get_hero(self, name: str) -> Hero:
        hero = self._heroes.find_by_name(name)
        if hero is None:
            raise HeroNotFoundError(name)
        return hero

    def create_hero(self, name: str, code: str) -> Hero:
        if self._heroes.find_by_name(name) is not None:
            raise HeroAlreadyExistsError(name)
        hero_class = HeroClass.by_code(code)
        hero = (
            Hero.Builder()
            .set_name(name)
            .set_hero_class(hero_class)
            .set_starter_kit(hero_class.starter_kit(self._catalog))
            .build()
        )
        self._heroes.save(hero)
        return hero

    def explore(self, hero_name: str, location_code: str, tactic_code: str) -> ExpeditionReport:
        hero = self.get_hero(hero_name)
        report = self.get_location(location_code).explore(hero, tactic=self.get_tactic(tactic_code))
        result = GameEventType.VICTORY if report.battle.outcome == Outcome.VICTORY else GameEventType.DEFEAT
        self._events.publish(GameEvent(result, hero, report))
        if report.rewards.levels_gained > 0:
            self._events.publish(GameEvent(GameEventType.LEVEL_UP, hero, report))
        self._heroes.save(hero)
        return report

    def equip(self, hero_name: str, index: int) -> Item:
        hero = self.get_hero(hero_name)
        item = hero.inventory[index]
        hero.equip(item)
        self._heroes.save(hero)
        return item

    def buy(self, hero_name: str, code: str) -> Item:
        hero = self.get_hero(hero_name)
        item = self._merchant.buy(hero, code)
        self._heroes.save(hero)
        return item

    def sell(self, hero_name: str, index: int) -> int:
        hero = self.get_hero(hero_name)
        price = self._merchant.sell(hero, hero.inventory[index])
        self._heroes.save(hero)
        return price

    def get_journal(self, name: str):
        return self._journal.get_entries(name)
```

Так, хорошо, теперь исключение о нехватке золота.

В `Hero.spend_gold` используем `InsufficientGoldError`. Проверка при этом не меняется. Еще вынесем прибавку к урону за уровень в свойство `level_damage_bonus`: оно понадобится и при ударе, и когда игрок захочет посмотреть характеристики героя. Полный класс в `labs/lab3/hero/hero.py`:

```python
from __future__ import annotations

from ..combat.combatant import Combatant
from ..combat.hit import Hit
from ..core.game_errors import InsufficientGoldError
from ..item.armor import Armor
from ..item.item import Item
from ..item.weapon import Weapon
from ..kit.starter_kit_factory import StarterKitFactory
from .hero_class import HeroClass
from ..defense.damage import Damage
from ..progress.achievement import Achievement

MAX_NAME_LENGTH = 20
STARTING_GOLD = 50
HEALTH_PER_LEVEL = 15
DAMAGE_PER_LEVEL = 3
EXPERIENCE_PER_LEVEL = 100


class Hero(Combatant):

    # героя создают только через строителя: Hero.Builder()...build(),
    # поэтому конструктор принимает в себя билдера, из которого и берет значения полей
    def __init__(self, builder: Hero.Builder) -> None:
        self._name: str = builder.name
        self._hero_class: HeroClass = builder.hero_class
        self._level = builder.level
        self._experience = builder.experience
        self._gold = builder.gold
        self._weapon: Weapon = builder.weapon
        self._armor: Armor = builder.armor
        self._inventory = list(builder.inventory)
        self._achievements = list(dict.fromkeys(builder.achievements))
        self.rest()

    # внутренний класс билдер - чтобы удобно и безопасно создавать героев
    class Builder:

        def __init__(self) -> None:
            self.name: str | None = None
            self.hero_class: HeroClass | None = None
            self.weapon: Weapon | None = None
            self.armor: Armor | None = None
            # необязательные поля сразу получают значения по умолчанию
            self.level = 1
            self.gold = STARTING_GOLD
            self.experience = 0
            self.inventory: list[Item] = []
            self.achievements: list[Achievement] = []

        def set_name(self, name: str) -> Hero.Builder:
            self.name = name
            return self

        def set_hero_class(self, hero_class: HeroClass) -> Hero.Builder:
            self.hero_class = hero_class
            return self

        def set_weapon(self, weapon: Weapon) -> Hero.Builder:
            self.weapon = weapon
            return self

        def set_armor(self, armor: Armor) -> Hero.Builder:
            self.armor = armor
            return self

        # берет оружие и броню из стартового набора
        def set_starter_kit(self, starter_kit: StarterKitFactory) -> Hero.Builder:
            self.weapon = starter_kit.create_weapon()
            self.armor = starter_kit.create_armor()
            return self

        def set_level(self, level: int) -> Hero.Builder:
            self.level = level
            return self

        def set_gold(self, gold: int) -> Hero.Builder:
            self.gold = gold
            return self

        def set_experience(self, experience: int) -> Hero.Builder:
            self.experience = experience
            return self

        def set_inventory(self, inventory: list[Item]) -> Hero.Builder:
            self.inventory = inventory
            return self

        def set_achievements(self, achievements: list[Achievement]) -> Hero.Builder:
            self.achievements = achievements
            return self

        # перед созданием героя проверяем, что все обязательные поля заполнены корректно
        def build(self) -> Hero:
            if self.name is None or not self.name.strip():
                raise ValueError("У героя должно быть имя")
            if len(self.name) > MAX_NAME_LENGTH:
                raise ValueError(f"Имя героя не может быть длиннее {MAX_NAME_LENGTH} символов")
            if self.hero_class is None:
                raise ValueError("Не выбран класс героя")
            if self.weapon is None or self.armor is None:
                raise ValueError("Герою нужны оружие и броня")
            if self.level < 1:
                raise ValueError("Уровень героя не может быть меньше 1")
            if self.gold < 0:
                raise ValueError("Золота не может быть меньше нуля")

            if self.experience < 0:
                raise ValueError("Опыт не может быть отрицательным")
            return Hero(self)

    def roll_damage(self) -> Hit:
        hit = self._weapon.roll_damage()
        return Hit(hit.damage + self.level_damage_bonus, hit.critical)

    @property
    def level_damage_bonus(self) -> int:
        return (self._level - 1) * DAMAGE_PER_LEVEL

    def receive_hit(self, amount: int) -> Damage:
        damage = Damage(amount)
        self._defense.handle(damage)
        self._health = max(0, self._health - damage.amount)
        return damage

    def is_alive(self) -> bool:
        return self._health > 0

    # поведение героя между экспедициями

    # перед каждой экспедицией герой успевает отдохнуть
    def rest(self) -> None:
        self._health = self.max_health
        self._defense = self._hero_class.create_defense(self._armor, self._level)

    # начисляет опыт, возвращает количество полученных уровней
    def gain_experience(self, amount: int) -> int:
        self._experience += amount
        levels_gained = 0
        while self._experience >= self.experience_to_next_level:
            self._experience -= self.experience_to_next_level
            self._level += 1
            levels_gained += 1

        return levels_gained

    def add_gold(self, amount: int) -> None:
        self._gold += amount

    def spend_gold(self, amount: int) -> None:
        if amount > self._gold:
            raise InsufficientGoldError(amount, self._gold)

        self._gold -= amount

    def add_item(self, item: Item) -> None:
        self._inventory.append(item)

    def remove_item(self, item: Item) -> None:
        if item not in self._inventory:
            raise ValueError(f"В инвентаре нет предмета {item.name}")

        self._inventory.remove(item)

    # экипирует предмет из инвентаря, снятый предмет возвращается в инвентарь
    def equip(self, item: Item) -> None:
        if isinstance(item, Weapon):
            self.remove_item(item)
            self._inventory.append(self._weapon)
            self._weapon = item
        elif isinstance(item, Armor):
            self.remove_item(item)
            self._inventory.append(self._armor)
            self._armor = item
            self._defense = self._hero_class.create_defense(self._armor, self._level)
        else:
            raise ValueError(f"Предмет нельзя экипировать: {item.name}")

    # свойства только для чтения

    @property
    def code(self) -> str:
        return self._hero_class.code

    @property
    def name(self) -> str:
        return self._name

    @property
    def health(self) -> int:
        return self._health

    @property
    def max_health(self) -> int:
        return self._hero_class.base_health + (self._level - 1) * HEALTH_PER_LEVEL

    @property
    def hero_class(self) -> HeroClass:
        return self._hero_class

    @property
    def level(self) -> int:
        return self._level

    @property
    def experience(self) -> int:
        return self._experience

    @property
    def experience_to_next_level(self) -> int:
        return self._level * EXPERIENCE_PER_LEVEL

    @property
    def gold(self) -> int:
        return self._gold

    @property
    def weapon(self) -> Weapon:
        return self._weapon

    @property
    def armor(self) -> Armor:
        return self._armor

    @property
    def inventory(self) -> tuple[Item, ...]:
        return tuple(self._inventory)

    def unlock(self, achievement: Achievement) -> bool:
        if achievement in self._achievements:
            return False
        self._achievements.append(achievement)
        return True

    @property
    def achievements(self) -> tuple[Achievement, ...]:
        return tuple(self._achievements)
```

### Защита героя на текущем уровне

Сколько у мага шансов уклониться от удара? На первом уровне — никаких, а с третьего — 10%. Игра уже учитывает это в бою. Теперь эти же числа понадобятся в интерфейсе, когда игрок откроет характеристики героя.

Откроем `labs/lab3/hero/hero_class.py`. Вынесем расчет из `create_defense` в два метода — `evasion` и `barrier`. Целиком класс будет выглядеть так:

```python
from __future__ import annotations

from enum import Enum
from ..defense.armor_handler import ArmorHandler
from ..defense.barrier_handler import BarrierHandler
from ..defense.evasion_handler import EvasionHandler
from ..defense.damage_handler import DamageHandler
from ..item.armor import Armor

from ..core.unknown_code_error import UnknownCodeError
from ..item.item_catalog import ItemCatalog
from ..kit.mage_kit_factory import MageKitFactory
from ..kit.ranger_kit_factory import RangerKitFactory
from ..kit.starter_kit_factory import StarterKitFactory
from ..kit.warrior_kit_factory import WarriorKitFactory


class HeroClass(Enum):

    # значение каждого класса: код, название, стартовое здоровье и класс фабрики стартового набора
    WARRIOR = ("warrior", "Воин", 120, WarriorKitFactory)
    RANGER = ("ranger", "Следопыт", 100, RangerKitFactory)
    MAGE = ("mage", "Маг", 85, MageKitFactory)

    def __init__(
        self, code: str, display_name: str, base_health: int, kit_factory: type[StarterKitFactory]
    ) -> None:
        self.code = code
        self.display_name = display_name
        self.base_health = base_health
        self._kit_factory = kit_factory

    # каждый класс сам знает свою фабрику стартового снаряжения
    def starter_kit(self, catalog: ItemCatalog) -> StarterKitFactory:
        return self._kit_factory(catalog)

    @classmethod
    def by_code(cls, code: str) -> HeroClass:
        for hero_class in cls:
            if hero_class.code == code:
                return hero_class

        raise UnknownCodeError("Класс героя", code)

    def evasion(self, level: int = 1) -> float:
        if self == HeroClass.RANGER:
            return 0.15
        if self == HeroClass.MAGE and level >= 3:
            return 0.10
        return 0.0

    def barrier(self, level: int = 1) -> int:
        if self == HeroClass.MAGE:
            return 30
        if self == HeroClass.WARRIOR and level >= 3:
            return 20
        if self == HeroClass.RANGER and level >= 5:
            return 15
        return 0

    def create_defense(self, armor: Armor, level: int) -> DamageHandler:
        evasion = self.evasion(level)
        barrier = self.barrier(level)
        armor_handler = ArmorHandler(armor.defense)
        first = armor_handler
        if evasion > 0:
            first = EvasionHandler(evasion)
            first.set_next(armor_handler)
        if barrier > 0:
            armor_handler.set_next(BarrierHandler(barrier))
        return first
```

Когда игрок выбирает класс для нового героя, нам нужны стартовые характеристики. Вызовем `evasion()` и `barrier()` без аргументов, и они вернут значения для первого уровня. Для уже созданного героя передадим в эти методы его уровень. Так и UI, и `create_defense` получат одни и те же значения.

Хорошо, с исключениями разобрались, давайте также чуть дополним нашу экипировку.

### Характеристики оружия для сравнения предметов

Будущему фронтенд-клиенту понадобятся числа для сравнения характеристик предметов.

Сейчас часть этой информации доступна только внутри текстового описания. Разбирать строку вроде
"урон 14, шанс крита 40%" на клиенте будет не очень удобно, сделаем чуть по-другому.

Добавим свойство `critical_chance` в `labs/lab3/item/bow.py`. Оно только читает характеристику и отдает ее вовне, что-то такое:

```python
from ..combat.hit import Hit
from ..core.dice import Dice
from .weapon import Weapon

CRITICAL_MULTIPLIER = 2


class Bow(Weapon):

    def __init__(self, code: str, name: str, base_price: int, damage: int, critical_chance: float) -> None:
        super().__init__(code, name, base_price, damage)
        self._critical_chance = critical_chance

    def roll_damage(self) -> Hit:
        if Dice().chance(self._critical_chance):
            return Hit(self.damage * CRITICAL_MULTIPLIER, True)

        return Hit(self.damage, False)

    @property
    def critical_chance(self) -> float:
        return self._critical_chance

    @property
    def description(self) -> str:
        return f"урон {self.damage}, шанс крита {round(self._critical_chance * 100)}%"
```

У посоха в `labs/lab3/item/staff.py` минимальный и максимальный урон уже вычисляются. Сделаем эти свойства публичными. Сами формулы не меняем. Получается так:

```python
from ..combat.hit import Hit
from ..core.dice import Dice
from .weapon import Weapon


# урон посоха непредсказуем: он может быть как больше, так и меньше базового
class Staff(Weapon):

    def __init__(self, code: str, name: str, base_price: int, damage: int, scatter: float) -> None:
        super().__init__(code, name, base_price, damage)
        self._scatter = scatter

    def roll_damage(self) -> Hit:
        return Hit(Dice().roll(self.min_damage, self.max_damage), False)

    @property
    def description(self) -> str:
        return f"урон {self.min_damage}-{self.max_damage}"

    @property
    def min_damage(self) -> int:
        return round(self.damage * (1 - self._scatter))

    @property
    def max_damage(self) -> int:
        return round(self.damage * (1 + self._scatter))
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

Опишем API с помощью **OpenAPI**. В описании будут адреса, методы, параметры запросов и возможные ответы. Когда напишем контроллеры и DTO, FastAPI соберет по ним это описание и опубликует по адресу `/openapi`.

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
В контроллер FastAPI попадет уже декодированное имя `Маг Артур`. 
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

## Подключаем FastAPI

Давайте переходить к реализации! Для начала подключим нужные зависимости (они помогут нам запустить наш сервер, не будем же мы с нуля его писать).

Рядом с `requirements-test.txt` из пятой лабы создадим `requirements.txt` с зависимостями приложения:

```text
fastapi==0.129.2
pydantic==2.14.4
uvicorn==0.55.0
```

Для тестов добавим HTTPX, через него тестовый клиент будет отправлять запросы приложению. Вот как теперь выглядит `requirements-test.txt`:

```text
pytest==9.2.0
-r requirements.txt
httpx==0.28.1
```

Как и в пятой лабе, используем Python 3.12 или новее. В активированном виртуальном окружении проекта установим зависимости одной командой. Строка `-r requirements.txt` подключит и те пакеты, которые нужны самому серверу:

```bash
python -m pip install -r requirements-test.txt
```

Если IDE все равно будет подсвечивать дальнейшие импорты красным, проверим, что для проекта выбран интерпретатор из того же виртуального окружения, в которое мы установили зависимости.

Что нам дают эти библиотеки? Uvicorn запускает HTTP-сервер, а FastAPI находит обработчик для каждого запроса. Pydantic проверяет ограничения на полях входных DTO и помогает преобразовать наши объекты в JSON для ответа. По этим же DTO FastAPI создает описание API в формате OpenAPI и подключает Swagger UI.

Для этой практики используем FastAPI версии 0.129.2. А как же наши файловые сохранения? За них по-прежнему отвечает модуль `json` из стандартной библиотеки. Переписывать хранилище на другой сериализатор не будем, пусть остается как есть.

Отлично, зависимости подключили, теперь давайте приступим к написанию кода.

## Описываем запросы и ответы

### DTO запросов

В файле `labs/lab6/requests.py` сгруппируем DTO запросов, чтобы не заводить отдельный файл на каждый небольшой запрос.

При этом у каждого запроса будет свой тип, например `CreateHeroRequest` для создания героя и `PurchaseRequest` для покупки предмета.

```python
from typing import Annotated

from pydantic import BaseModel, ConfigDict, Field, field_validator
from pydantic.alias_generators import to_camel


class RequestDto(BaseModel):
    model_config = ConfigDict(alias_generator=to_camel)


Code = Annotated[str, Field(pattern=r"\S")]


class CreateHeroRequest(RequestDto):
    name: str = Field(min_length=1, max_length=20, pattern=r"^[\p{L}\p{N} _-]+$", examples=["Артур"])
    hero_class_code: Code = Field(description="Код класса", examples=["warrior"])

    @field_validator("name")
    @classmethod
    def name_has_content(cls, value: str) -> str:
        if not value.strip():
            raise ValueError("Имя не может состоять из пробелов")
        return value


class PurchaseRequest(RequestDto):
    item_code: Code = Field(description="Код предмета", examples=["iron-sword"])


class InventoryRequest(RequestDto):
    inventory_index: int = Field(ge=0, description="Позиция предмета в инвентаре, начиная с нуля")


class ExpeditionRequest(RequestDto):
    location_code: Code = Field(description="Код локации", examples=["forest"])
    tactic_code: Code = Field(description="Код тактики", examples=["cautious"])
```

При продаже и экипировке клиент передает `inventoryIndex` — позицию предмета в текущем инвентаре. Отсчет начинается с нуля.

Правила для полей запроса задаем в `Field`. У кодов требуем хотя бы один непробельный символ, а у имени ограничиваем длину через `max_length=20`. За именем из одних пробелов следит отдельная проверка `name_has_content`. Для индекса задаем нижнюю границу через `ge=0`.

Также заметим, что у `inventory_index` нет значения по умолчанию. Если клиент пропустит это поле, запрос не пройдет проверку. Почему не поставить по умолчанию ноль? Тогда вместо ошибки мы могли бы продать первый предмет в инвентаре.

В Python пишем `item_code`, а клиент передает `itemCode`. За это отвечает `alias_generator=to_camel` в общем классе запросов.

В `Field` указываем описание поля и пример для Swagger UI. Обязательные поля Pydantic сам помечает в схеме OpenAPI. Например, в документации будет видно, что при покупке предмета нужно обязательно передать `itemCode`. Когда запрос придет на сервер, Pydantic проверит, что поле есть и в нем передан непустой код.

Супер, DTO запросов определили, теперь давайте определим DTO ответов нашего сервера.

### DTO ответов

Аналогично добавим `responses.py` в тот же пакет. Тут будут определены те данные, которые сервер возвращает клиентам на их запросы.

Тоже много небольших классов, получится что-то вот такое:

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field
from pydantic.alias_generators import to_camel


class ResponseDto(BaseModel):
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True, from_attributes=True)


class EnchantmentResponse(ResponseDto):
    """Бонусы, которые зачарование добавляет предмету."""

    code: str
    name: str
    bonus_damage: int
    bonus_defense: float = Field(description="Прибавка к доле поглощаемого урона")
    bonus_price: int = Field(description="Надбавка к цене предмета в золоте")


class ItemResponse(ResponseDto):
    """Характеристики предмета с учетом его зачарований."""

    code: str
    name: str
    type: Literal["weapon", "armor"]
    description: str
    price: int = Field(description="Цена покупки в золоте")
    sell_price: int = Field(description="Сколько золота герой получит при продаже")
    damage: int | None = Field(description="Базовый урон оружия")
    min_damage: int | None = Field(description="Минимальный урон оружия при обычном ударе")
    max_damage: int | None = Field(description="Максимальный урон оружия при обычном ударе")
    critical_chance: float | None = Field(description="Вероятность критического удара для лука, от 0 до 1")
    defense: float | None = Field(description="Доля урона, которую поглощает броня, от 0 до 1")
    enchantments: list[EnchantmentResponse]


class InventoryEntryResponse(ResponseDto):
    """Предмет в текущем инвентаре героя."""

    inventory_index: int = Field(description="Позиция предмета в инвентаре, начиная с нуля")
    item: ItemResponse


class AchievementResponse(ResponseDto):
    """Достижение, которое открыл герой."""

    code: str
    name: str
    description: str


class HeroResponse(ResponseDto):
    """Текущее состояние героя."""

    name: str = Field(description="Уникальное имя героя, по которому к нему обращаются в API")
    hero_class_code: str = Field(description="Код класса героя из ответа GET /api/v1/hero-classes")
    hero_class_name: str
    level: int
    level_damage_bonus: int = Field(description="Прибавка за уровень героя к урону оружия")
    evasion: float = Field(description="Вероятность уклонения на текущем уровне, от 0 до 1")
    barrier: int = Field(description="Сколько урона барьер может поглотить за бой")
    health: int
    max_health: int
    experience: int = Field(description="Опыт, накопленный на текущем уровне")
    experience_to_next_level: int = Field(description="Порог опыта для перехода на следующий уровень")
    gold: int
    weapon: ItemResponse
    armor: ItemResponse
    inventory: list[InventoryEntryResponse]
    achievements: list[AchievementResponse]


class HeroClassResponse(ResponseDto):
    """Характеристики и снаряжение героя при создании."""

    code: str = Field(description="Код класса для запроса создания героя")
    name: str
    base_health: int
    evasion: float = Field(description="Вероятность уклонения от удара, от 0 до 1")
    barrier: int = Field(description="Начальная прочность магического барьера")
    starter_kit: list[ItemResponse]


class LocationResponse(ResponseDto):
    """Локация, доступная для экспедиции."""

    code: str = Field(description="Код локации для запроса экспедиции")
    name: str
    recommended_level: int


class TacticResponse(ResponseDto):
    """Тактика, которую можно выбрать для экспедиции."""

    code: str = Field(description="Код тактики для запроса экспедиции")
    name: str
    description: str


class TradeResponse(ResponseDto):
    """Результат покупки или продажи предмета."""

    item: ItemResponse
    gold_change: int = Field(description="Изменение золота героя. При покупке отрицательное, при продаже положительное.")
    hero: HeroResponse = Field(description="Состояние героя после сделки")


class EquipmentChangeResponse(ResponseDto):
    """Экипированный предмет и состояние героя после смены снаряжения."""

    item: ItemResponse
    hero: HeroResponse


class ParticipantResponse(ResponseDto):
    """Участник боя в отчете об экспедиции."""

    code: str = Field(description="Код класса героя или вида противника")
    name: str
    max_health: int


class BattleEventResponse(ResponseDto):
    """Одно событие боя."""

    round: int
    type: Literal["hit", "critical_hit", "evade", "absorb", "power_strike", "defend", "death"]
    source: Literal["hero", "enemy"]
    target: Literal["hero", "enemy"]
    amount: int = Field(description="Нанесенный урон для hit и critical_hit, поглощенный урон для absorb. Для остальных событий — 0.")
    target_health_after: int = Field(description="Здоровье цели после события. Для power_strike и defend поле не используется.")


class BattleResponse(ResponseDto):
    """Исход боя и последовательность событий."""

    hero: ParticipantResponse
    enemy: ParticipantResponse
    outcome: Literal["victory", "defeat"] = Field(description="Результат боя для героя")
    events: list[BattleEventResponse] = Field(description="События в порядке их возникновения")


class RewardsResponse(ResponseDto):
    """Изменения по итогам экспедиции."""

    experience: int
    gold: int = Field(description="Изменение золота за поход. При поражении герой может потерять золото.")
    loot: list[ItemResponse] = Field(description="Добыча за поход. Если предмет не выпал, список пуст.")
    levels_gained: int


class ExpeditionResponse(ResponseDto):
    """Отчет о завершенной экспедиции."""

    seed: str = Field(description="Начальное значение генератора случайных чисел для этой экспедиции")
    location_code: str
    tactic_code: str
    battle: BattleResponse
    rewards: RewardsResponse


class ExpeditionResultResponse(ResponseDto):
    """Отчет об экспедиции и состояние героя после похода."""

    expedition: ExpeditionResponse
    hero: HeroResponse
```

Тут значения полей уже задает наша игра. В `Field` оставим описания, чтобы документация была более подробной.

Для типа предмета и других полей с фиксированным набором строк используем `Literal`. Например, для предмета Swagger UI покажет два возможных значения: `weapon` и `armor`.

Сами ответы мы формируем исходя из того, что нам важно видеть именно на клиенте. И мы всегда можем их подправить, если поймем, что чего-то 
не хватает. При этом трогать сам код игры нам не придется, потому что маппинг из доменных объектов игры в наши DTO будет выполняться в отдельном слое (его напишем чуть дальше).

А пока давайте определим DTO для ошибок, которые могут возникать в нашей игре. Опишем это дело отдельно в `labs/lab6/api_error.py`:

```python
from typing import Literal

from pydantic import BaseModel, Field


ErrorCode = Literal[
    "VALIDATION_ERROR", "UNKNOWN_CODE", "INVALID_INVENTORY_INDEX",
    "HERO_NOT_FOUND", "HERO_NAME_TAKEN", "INSUFFICIENT_GOLD", "INTERNAL_ERROR",
]


class FieldError(BaseModel):
    field: str
    message: str


class ApiError(BaseModel):
    code: ErrorCode = Field(description="Код причины ошибки для клиента")
    message: str = Field(description="Сообщение об ошибке для игрока")
    fields: list[FieldError] = Field(description="Нарушения ограничений полей при VALIDATION_ERROR. При любом другом коде список пуст.")
```

`code` нужен браузеру для обработки ошибки, а `message` можно показать игроку.

### Преобразование игровых объектов в DTO

Допустим, клиент запросил данные героя. Фасад вернет нам объект `Hero`, а клиенту мы обещали `HeroResponse`. Давайте напишем в `labs/lab6/mapper.py` класс `ApiMapper`, который соберет такой ответ.

```python
from labs.lab3.game.game_facade import GameFacade
from labs.lab3.hero.hero import Hero
from labs.lab3.hero.hero_class import HeroClass
from labs.lab3.item.armor import Armor
from labs.lab3.item.bow import Bow
from labs.lab3.item.item import Item
from labs.lab3.item.staff import Staff
from labs.lab3.item.weapon import Weapon
from labs.lab3.tactic.tactic import Tactic
from labs.lab3.world.expedition_report import ExpeditionReport
from labs.lab3.world.location import Location

from . import responses as dto


class ApiMapper:
    def __init__(self, game: GameFacade):
        self.game = game

    def to_item_response(self, item: Item) -> dto.ItemResponse:
        damage = item.damage if isinstance(item, Weapon) else None
        return dto.ItemResponse(
            code=item.code, name=item.name, description=item.description,
            type="weapon" if isinstance(item, Weapon) else "armor",
            price=item.price, sell_price=self.game.sell_price(item),
            damage=damage,
            min_damage=item.min_damage if isinstance(item, Staff) else damage,
            max_damage=item.max_damage if isinstance(item, Staff) else damage,
            critical_chance=item.critical_chance if isinstance(item, Bow) else None,
            defense=item.defense if isinstance(item, Armor) else None,
            enchantments=[dto.EnchantmentResponse.model_validate(e) for e in item.enchantments],
        )

    def to_hero_class_response(self, hero_class: HeroClass) -> dto.HeroClassResponse:
        kit = self.game.get_starter_kit(hero_class.code)
        return dto.HeroClassResponse(
            code=hero_class.code, name=hero_class.display_name, base_health=hero_class.base_health,
            evasion=hero_class.evasion(), barrier=hero_class.barrier(),
            starter_kit=[self.to_item_response(item) for item in kit],
        )

    def to_location_response(self, location: Location) -> dto.LocationResponse:
        return dto.LocationResponse(
            code=location.code, name=location.display_name, recommended_level=location.recommended_level,
        )

    def to_tactic_response(self, tactic: Tactic) -> dto.TacticResponse:
        return dto.TacticResponse(code=tactic.code, name=tactic.display_name, description=tactic.description)

    def to_hero_response(self, hero: Hero) -> dto.HeroResponse:
        hero_class = hero.hero_class
        return dto.HeroResponse(
            name=hero.name, hero_class_code=hero_class.code, hero_class_name=hero_class.display_name,
            level=hero.level, level_damage_bonus=hero.level_damage_bonus,
            evasion=hero_class.evasion(hero.level), barrier=hero_class.barrier(hero.level),
            health=hero.health, max_health=hero.max_health, experience=hero.experience,
            experience_to_next_level=hero.experience_to_next_level, gold=hero.gold,
            weapon=self.to_item_response(hero.weapon), armor=self.to_item_response(hero.armor),
            inventory=[
                dto.InventoryEntryResponse(inventory_index=index, item=self.to_item_response(item))
                for index, item in enumerate(hero.inventory)
            ],
            achievements=[
                dto.AchievementResponse(code=a.code, name=a.display_name, description=a.description)
                for a in hero.achievements
            ],
        )

    def to_trade_response(self, item: Item, gold: int, hero: dto.HeroResponse) -> dto.TradeResponse:
        return dto.TradeResponse(item=self.to_item_response(item), gold_change=gold, hero=hero)

    def to_equipment_response(self, item: Item, hero: dto.HeroResponse) -> dto.EquipmentChangeResponse:
        return dto.EquipmentChangeResponse(item=self.to_item_response(item), hero=hero)

    def to_expedition_response(self, report: ExpeditionReport) -> dto.ExpeditionResponse:
        battle = report.battle
        events = [
            dto.BattleEventResponse(
                round=e.round, type=e.type.name.lower(), source=e.source.value, target=e.target.value,
                amount=e.amount, target_health_after=e.target_health_after,
            )
            for e in battle.events
        ]
        rewards = report.rewards
        return dto.ExpeditionResponse(
            seed=str(report.seed), location_code=report.location_code, tactic_code=report.tactic_code,
            battle=dto.BattleResponse(
                hero=dto.ParticipantResponse.model_validate(battle.hero),
                enemy=dto.ParticipantResponse.model_validate(battle.enemy),
                outcome=battle.outcome.value, events=events,
            ),
            rewards=dto.RewardsResponse(
                experience=rewards.experience, gold=rewards.gold, levels_gained=rewards.levels_gained,
                loot=[self.to_item_response(rewards.loot)] if rewards.loot else [],
            ),
        )

    def to_expedition_result_response(self, report: ExpeditionReport, hero: dto.HeroResponse) -> dto.ExpeditionResultResponse:
        return dto.ExpeditionResultResponse(expedition=self.to_expedition_response(report), hero=hero)
```

Из зависимостей у нашего маппера только фасад. Через него получим стартовый комплект класса и узнаем цену продажи предмета.

В остальном класс самодостаточный, в нем довольно много логики подгонки объектов разных классов под один DTO (чего стоит только `ItemResponse`),
однако это необходимое зло, ради простоты нашего API.

Между прочим, часть этой прямо скажем довольно унылой работы по маппингу одних объектов в другие можно поручить библиотеке, особенно если у доменных классов и DTO совпадают почти все поля.

У нас это уже умеет Pydantic. Посмотрите, например, на зачарования в `to_item_response`: у зачарования и его DTO совпадают имена полей. Благодаря настройке `from_attributes=True` достаточно вызвать `EnchantmentResponse.model_validate`, и Pydantic сам прочитает их из объекта. Подробнее об этом можно почитать [в документации Pydantic](https://docs.pydantic.dev/latest/concepts/models/#arbitrary-class-instances).

Ладно, с этим закончили, теперь мы умеем преобразовывать объекты из нашей игры в ответы клиентам, осталось написать сервис, который будет
вызывать игровые методы через фасад, а наружу отдавать наши DTO.

## Добавляем API-сервис

Перед созданием сервиса давайте заведем исключение под случай, когда под переданным индексом нет предмета.

Добавим исключение для этого случая в `labs/lab6/inventory_errors.py`:

```python
class InventoryIndexError(ValueError):
    def __init__(self):
        super().__init__("Нет предмета с таким индексом")
```

Отлично, теперь давайте напишем сам `GameApiService`. Через него контроллеры будут обращаться к игровому фасаду. 

Например, при продаже предмета этот сервис проверит запрос, вызовет метод фасада для продажи предмета и вернет результат вместе с обновленными данными героя.

В `labs/lab6/service.py` получим что-то вот такое:

```python

from labs.lab3.game.game_facade import GameFacade
from labs.lab3.hero.hero import Hero
from labs.lab3.item.item import Item

from .inventory_errors import InventoryIndexError
from .mapper import ApiMapper
from .requests import CreateHeroRequest, ExpeditionRequest, InventoryRequest, PurchaseRequest


class GameApiService:
    def __init__(self, game: GameFacade):
        self.game = game
        self.mapper = ApiMapper(game)

    def heroes(self):
        return [self.mapper.to_hero_response(hero) for hero in self.game.heroes]

    def hero(self, name: str):
        return self.mapper.to_hero_response(self.game.get_hero(name))

    def create_hero(self, request: CreateHeroRequest):
        hero = self.game.create_hero(request.name, request.hero_class_code)
        return self.mapper.to_hero_response(hero)

    def hero_classes(self):
        return [self.mapper.to_hero_class_response(c) for c in self.game.hero_classes]

    def locations(self):
        return [self.mapper.to_location_response(loc) for loc in self.game.locations]

    def tactics(self):
        return [self.mapper.to_tactic_response(tactic) for tactic in self.game.tactics]

    def shop(self):
        return [self.mapper.to_item_response(item) for item in self.game.showcase]

    def buy(self, name: str, request: PurchaseRequest):
        item = self.game.buy(name, request.item_code)
        return self.mapper.to_trade_response(item, -item.price, self.hero(name))

    def sell(self, name: str, request: InventoryRequest):
        hero = self.game.get_hero(name)
        item = self._check_inventory(hero, request)
        price = self.game.sell(name, request.inventory_index)
        return self.mapper.to_trade_response(item, price, self.mapper.to_hero_response(hero))

    def equip(self, name: str, request: InventoryRequest):
        hero = self.game.get_hero(name)
        self._check_inventory(hero, request)
        item = self.game.equip(name, request.inventory_index)
        return self.mapper.to_equipment_response(item, self.mapper.to_hero_response(hero))

    def explore(self, name: str, request: ExpeditionRequest):
        report = self.game.explore(name, request.location_code, request.tactic_code)
        return self.mapper.to_expedition_result_response(report, self.hero(name))

    def journal(self, name: str):
        self.game.get_hero(name)
        return [self.mapper.to_expedition_response(report) for report in self.game.get_journal(name)]

    def _check_inventory(self, hero: Hero, request: InventoryRequest) -> Item:
        if not 0 <= request.inventory_index < len(hero.inventory):
            raise InventoryIndexError()
        return hero.inventory[request.inventory_index]
```

В целом наш сервис это просто прослойка над фасадом. С небольшой дополнительной логикой при продаже предмета из инвентаря.

Один экземпляр сервиса положим в `request.app.state`: он принадлежит этому приложению FastAPI, а не отдельной глобальной переменной.

```python
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends, Request

from .service import GameApiService


async def get_game(request: Request) -> AsyncIterator[GameApiService]:
    async with request.app.state.game_lock:
        yield request.app.state.game


Game = Annotated[GameApiService, Depends(get_game)]
```

В `request.app.state` мы чуть позже положим общий экземпляр сервиса. Когда в параметрах обработчика укажем тип `Game`, FastAPI вызовет `get_game` и передаст туда текущий запрос. Обработчик получит сервис из `yield` и сможет вызвать нужный игровой метод.

Хорошо, сервис написан, переходим к контроллерам, которые будут принимать запросы клиентов.

## Пишем HTTP-контроллеры

Разделим запросы между тремя контроллерами. Первый возвращает игровой каталог, второй отвечает за героев, третий — за игровые действия.

### Игровой каталог

Из каталога клиент узнает, какие классы героев, локации и тактики доступны игроку и что можно купить в магазине.

Создадим `labs/lab6/controllers/catalog.py`. В этой же папке позже разместим два остальных контроллера.

```python
from fastapi import APIRouter

from ..dependencies import Game
from ..responses import HeroClassResponse, ItemResponse, LocationResponse, TacticResponse


router = APIRouter(prefix="/api/v1", tags=["Игровой каталог"])


@router.get("/hero-classes", summary="Классы героев и стартовое снаряжение")
def hero_classes(game: Game) -> list[HeroClassResponse]:
    return game.hero_classes()


@router.get("/locations", summary="Локации и рекомендуемые уровни")
def locations(game: Game) -> list[LocationResponse]:
    return game.locations()


@router.get("/tactics", summary="Тактики боя")
def tactics(game: Game) -> list[TacticResponse]:
    return game.tactics()


@router.get("/shop/items", summary="Ассортимент магазина")
def shop(game: Game) -> list[ItemResponse]:
    return game.shop()
```

По возвращаемому типу FastAPI соберет схему ответа, а само возвращаемое значение отправит в теле HTTP-ответа в виде JSON. Как раз то, что нам и надо!

В `APIRouter` задаем общий префикс адресов, а декораторами `@router.get` и `@router.post` над функциями — конкретные эндпоинты. Например, из `prefix="/api/v1"` и `@router.get("/locations")` получится ручка `GET /api/v1/locations`.

Заметим, что контроллер получает написанный нами `GameApiService` в аргументе `game`. Его передаст сам FastAPI, через все тот же механизм dependency injection.

Хорошо, давайте перейдем к следующему контроллеру.

### Герои

Теперь добавим контроллер для создания и чтения героев в `labs/lab6/controllers/heroes.py`, в целом все то же самое, только операции другие:

```python
from urllib.parse import quote

from fastapi import APIRouter, Response

from ..api_error import ApiError
from ..dependencies import Game
from ..requests import CreateHeroRequest
from ..responses import HeroResponse


router = APIRouter(prefix="/api/v1/heroes", tags=["Герои"])


@router.get("", summary="Список героев")
def heroes(game: Game) -> list[HeroResponse]:
    return game.heroes()


@router.get("/{heroName}", summary="Герой, инвентарь, экипировка и достижения",
            responses={404: {"model": ApiError, "description": "Герой не найден"}})
def hero(heroName: str, game: Game) -> HeroResponse:
    return game.hero(heroName)


@router.post("", status_code=201, summary="Создать героя", responses={
    201: {"description": "Герой создан", "headers": {"Location": {
        "description": "Адрес созданного героя", "schema": {"type": "string"},
    }}},
    409: {"model": ApiError, "description": "HERO_NAME_TAKEN — имя уже занято"},
})
def create_hero(request: CreateHeroRequest, response: Response, game: Game) -> HeroResponse:
    hero = game.create_hero(request)
    response.headers["Location"] = f"/api/v1/heroes/{quote(hero.name, safe='')}"
    return hero
```

В пути `/api/v1/heroes/{heroName}` часть `{heroName}` — это переменная пути.

Например, при запросе `GET /api/v1/heroes/Arthur` FastAPI передаст строку `Arthur` в аргумент функции `heroName`. Подробнее о переменных пути можно почитать [в документации FastAPI](https://fastapi.tiangolo.com/tutorial/path-params/).

Откуда возьмется аргумент `request` при создании героя? По его типу `CreateHeroRequest` FastAPI прочитает JSON из тела запроса и проверит его поля до вызова функции.

В декораторе создания героя указываем статус `201`, а в `responses` описываем заголовок `Location`. Для ответа `409` указываем причину конфликта и тип тела `ApiError`. Эти описания нужны Swagger UI.

При создании героя заполняем заголовок `Location` через `response.headers`. Адрес созданного героя строим через `quote`, чтобы кириллица и пробелы корректно кодировались.

Для остальных ручек параметр `response` не нужен, FastAPI сам преобразует возвращаемый объект в ответ с телом JSON и кодом 200.

Хорошо, теперь остался контроллер с непосредственно действиями в рамках нашей игры.

### Игровые действия

В последнем контроллере соберем ручки, связанные с покупкой и продажей предметов, сменой экипировки и походами в экспедицию.

В целом, опять же, общая структура похожая. Поместим эти обработчики в `labs/lab6/controllers/gameplay.py`:

```python
from fastapi import APIRouter

from ..api_error import ApiError
from ..dependencies import Game
from ..requests import ExpeditionRequest, InventoryRequest, PurchaseRequest
from ..responses import EquipmentChangeResponse, ExpeditionResponse, ExpeditionResultResponse, TradeResponse


router = APIRouter(prefix="/api/v1/heroes/{heroName}", tags=["Игра"],
                   responses={404: {"model": ApiError, "description": "Герой не найден"}})


@router.post("/purchases", summary="Купить предмет",
             responses={409: {"model": ApiError, "description": "INSUFFICIENT_GOLD — недостаточно золота"}})
def buy(heroName: str, request: PurchaseRequest, game: Game) -> TradeResponse:
    return game.buy(heroName, request)


@router.post("/sales", summary="Продать предмет из инвентаря")
def sell(heroName: str, request: InventoryRequest, game: Game) -> TradeResponse:
    return game.sell(heroName, request)


@router.post("/equipment-changes", summary="Экипировать предмет")
def equip(heroName: str, request: InventoryRequest, game: Game) -> EquipmentChangeResponse:
    return game.equip(heroName, request)


@router.post("/expeditions", summary="Провести экспедицию")
def explore(heroName: str, request: ExpeditionRequest, game: Game) -> ExpeditionResultResponse:
    return game.explore(heroName, request)


@router.get("/expeditions", summary="Журнал экспедиций")
def journal(heroName: str, game: Game) -> list[ExpeditionResponse]:
    return game.journal(heroName)
```

У всех методов имя героя приходит из общего пути `/api/v1/heroes/{heroName}`. Контроллер передает его в `GameApiService` вместе с данными запроса.

Хорошо, контроллеры написаны, но вот логики обработки ошибок для нашего HTTP API у нас пока нет. Давайте исправлять.

## Обрабатываем ошибки в одном месте

Чтобы не писать одинаковые `try/except` в каждом контроллере, добавим общий обработчик исключений для HTTP-слоя. Создадим файл `labs/lab6/handlers.py`:

```python
import logging

from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

from labs.lab3.core.game_errors import HeroAlreadyExistsError, HeroNotFoundError, InsufficientGoldError
from labs.lab3.core.unknown_code_error import UnknownCodeError
from .api_error import ApiError, ErrorCode, FieldError
from .inventory_errors import InventoryIndexError


def error_response(status: int, code: ErrorCode, message: str, fields: list[FieldError] | None = None):
    body = ApiError(code=code, message=message, fields=fields or [])
    return JSONResponse(status_code=status, content=body.model_dump())


def game_error_handler(status: int, code: ErrorCode):
    async def handle(request: Request, exc: Exception):
        return error_response(status, code, str(exc))
    return handle


def register_handlers(app: FastAPI):
    app.add_exception_handler(HeroNotFoundError, game_error_handler(404, "HERO_NOT_FOUND"))
    app.add_exception_handler(HeroAlreadyExistsError, game_error_handler(409, "HERO_NAME_TAKEN"))
    app.add_exception_handler(InsufficientGoldError, game_error_handler(409, "INSUFFICIENT_GOLD"))
    app.add_exception_handler(UnknownCodeError, game_error_handler(400, "UNKNOWN_CODE"))
    app.add_exception_handler(InventoryIndexError, game_error_handler(400, "INVALID_INVENTORY_INDEX"))

    @app.exception_handler(RequestValidationError)
    async def validation(request: Request, exc: RequestValidationError):
        fields = []
        for problem in exc.errors():
            location = problem["loc"]
            fields.append(FieldError(field=str(location[-1]), message=problem["msg"]))
        return error_response(400, "VALIDATION_ERROR", "Проверьте поля запроса", fields)

    @app.exception_handler(Exception)
    async def unexpected(request: Request, exc: Exception):
        logging.getLogger(__name__).exception("Ошибка обработки %s %s", request.method, request.url.path)
        return error_response(500, "INTERNAL_ERROR", "Не удалось выполнить запрос")
```

Через `add_exception_handler` связываем игровое исключение со статусом и кодом ошибки. Для ошибок валидации отдельная логика: если в JSON нарушено ограничение поля, соберем имя поля и причину в список `fields`. Так браузер поймет, что именно нужно поправить.

Если в игровом коде возникнет непредвиденное исключение, его обработает функция `unexpected`. Она запишет стектрейс ошибки в лог сервера, а клиент получит короткий код `INTERNAL_ERROR` и поймет, что что-то на сервере не так.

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

Создадим `labs/lab6/app.py`, точку входа для запуска сервера. До этого мы запускали игру через терминал. Теперь будем запускать Uvicorn и передавать ему объект `app` из этого файла.

В `create_app` подключим игровой фасад, наши три контроллера и обработчики ошибок, а также настроим OpenAPI. Получится что-то такое:

```python
from asyncio import Lock
from pathlib import Path

from fastapi import FastAPI

from labs.lab3.game.game_facade import GameFacade
from .api_error import ApiError
from .controllers import catalog, gameplay, heroes
from .handlers import register_handlers
from .service import GameApiService


def create_app(save_file: Path = Path("saves/api-heroes.json")) -> FastAPI:
    app = FastAPI(
        title="API игры", version="1.0", openapi_url="/openapi", docs_url="/docs",
        swagger_ui_parameters={"tryItOutEnabled": True},
        responses={
            "4XX": {"model": ApiError, "description": "Ошибка запроса"},
            500: {"model": ApiError, "description": "Внутренняя ошибка сервера"},
        },
    )
    app.state.game = GameApiService(GameFacade(save_file))
    app.state.game_lock = Lock()
    app.include_router(catalog.router)
    app.include_router(heroes.router)
    app.include_router(gameplay.router)
    register_handlers(app)
    return app


app = create_app()
```

### Общие компоненты

В `create_app` создаем один фасад и передаем его в конструктор `GameApiService`. Путь к сохранению берем из параметра `save_file`. Когда дойдем до тестов, сможем передать туда путь к временному файлу.

Сервис хранится в `app.state.game`: именно отсюда его получает наша зависимость `get_game`. Теперь FastAPI сам передаст сервис в нужный контроллер. Рядом лежит `game_lock`, с которым запросы обращаются к общему игровому состоянию по очереди.

В конструкторе `FastAPI` через `title` задаем название нашего API, а через `version` — версию контракта. Swagger UI будет отправлять игровые запросы на тот же сервер, с которого мы открыли документацию.

Дальше давайте разберемся с настройками нашего сервера.

### Настройки сервера

Куда будут сохраняться герои и по какому адресу открыть Swagger UI? Значение `save_file` задает путь относительно рабочей директории процесса. У API отдельное сохранение, поэтому игра через браузер не перезаписывает героев, созданных через терминал.

В конструкторе `FastAPI` указываем адреса описания API (`/openapi`) и Swagger UI (`/docs`). Благодаря `tryItOutEnabled` форму запроса в Swagger UI можно заполнять сразу после открытия операции.

Супер, мы на финишной прямой, давайте запустим наш сервер и проверим, все ли с ним хорошо!

## Запускаем сервер и проверяем руками

Теперь запустим наш сервер и пройдем небольшой сценарий от лица игрока. Создадим героя, купим ему снаряжение и отправимся в экспедицию.

В терминале с активированным окружением, из папки с `requirements.txt`, выполним:

```bash
python -m uvicorn labs.lab6.app:app --host localhost --port 8080
```

Здесь `labs.lab6.app:app` указывает Uvicorn, из какого модуля взять приложение. Благодаря `--host localhost` и `--port 8080` к игре можно обратиться с вашего компьютера по адресу `http://localhost:8080`. Имя `localhost` обозначает ваш же компьютер.

Когда сервер запустится, в логе появится сообщение `Application startup complete.`

Отлично, сервер запущен!

Откройте [Swagger UI](http://localhost:8080/docs). Должны появиться группы операций "Игровой каталог", "Герои" и "Игра".

Раскройте группу и выберите операцию. Если она принимает параметры, Swagger UI покажет их в разделе **Parameters**, а для JSON откроет редактор **Request body**. Нажмите **Execute** и посмотрите в **Server response**, какой статус и какие данные вернул наш сервер.

### Создание и чтение героя

Начнем с выбора класса. В группе "Игровой каталог" раскройте `GET /api/v1/hero-classes` и нажмите **Execute**. 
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

Напишем три интеграционных теста, которые отправляют запросы нашему приложению через тестовый клиент.

1. **Чтение созданного ресурса.** Отправим `POST /api/v1/heroes` с именем на кириллице и получим `201 Created`.
   Возьмем адрес героя из заголовка `Location` и выполним по нему `GET`. Проверим статус `200` и JSON героя.
2. **Ошибка одного запроса.** Отправим имя героя, состоящее только из пробелов. Ожидаем статус `400`.
3. **Продажа по неверному индексу.** Купим один предмет и попробуем продать предмет с индексом 1. Проверим `400 INVALID_INVENTORY_INDEX`, затем прочитаем героя и убедимся, что покупка осталась в инвентаре.

Создадим файл `tests/test_game_api.py`:

```python
import pytest
from fastapi.testclient import TestClient

from labs.lab6.app import create_app


@pytest.fixture
def client(tmp_path):
    with TestClient(create_app(tmp_path / "heroes.json")) as client:
        yield client


def test_read_created_hero(client):
    # Arrange
    request = {"name": "Маг Артур", "heroClassCode": "mage"}

    # Act
    created = client.post("/api/v1/heroes", json=request)
    location = created.headers["Location"]
    loaded = client.get(location)

    # Assert
    assert created.status_code == 201
    assert location.startswith("/api/v1/heroes/%D0%9C")
    assert "%20" in location
    assert loaded.status_code == 200
    assert loaded.json() == created.json()
    assert loaded.json()["name"] == "Маг Артур"


def test_blank_name(client):
    # Arrange
    request = {"name": " ", "heroClassCode": "mage"}

    # Act
    response = client.post("/api/v1/heroes", json=request)

    # Assert
    assert response.status_code == 400
    assert response.json()["code"] == "VALIDATION_ERROR"
    assert response.json()["fields"][0]["field"] == "name"


def test_invalid_index_keeps_item(client):
    # Arrange
    created = client.post("/api/v1/heroes", json={"name": "Merlin", "heroClassCode": "mage"})
    location = created.headers["Location"]
    bought = client.post(f"{location}/purchases", json={"itemCode": "chainmail"})
    assert bought.status_code == 200

    # Act
    sale = client.post(f"{location}/sales", json={"inventoryIndex": 1})
    hero = client.get(location)

    # Assert
    assert sale.status_code == 400
    assert sale.json()["code"] == "INVALID_INVENTORY_INDEX"
    assert hero.status_code == 200
    assert hero.json() == bought.json()["hero"]
    assert hero.json()["inventory"][0]["item"]["code"] == "chainmail"
```

В первом тесте обратите внимание на второй запрос. Сервер сам указал путь к созданному герою в заголовке `Location`. Передадим его в `client.get`, и тестовый клиент сам объединит этот путь с базовым адресом приложения. Если сервер ошибется при кодировании пробела или кириллицы в имени "Маг Артур", увидим это при проверке заголовка или ответа.

Во втором тесте имя из одного пробела проходит разбор JSON, но нарушает правило валидации имени. `client.post` возвращает ответ сервера и при статусе `400`. Поэтому в одном тесте мы можем проверить и статус через `response.status_code`, и причину ошибки в JSON через `response.json()`.

В третьем тесте единственный предмет лежит под индексом 0. После отказа в продаже по индексу 1 снова запрашиваем героя и сравниваем его с ответом на покупку. Так тест проверяет и ошибку, и сохранность игрового состояния.

Как эти запросы попадают на наш сервер? Фикстура `client` передает наше приложение в `TestClient`. Запрос проходит через настоящий контроллер, а результат возвращается клиенту в виде JSON. Все это происходит в одном процессе, так что отдельно запускать Uvicorn для тестов не придется. Как и в пятой лабораторной, для файлов используем `tmp_path`: у каждого теста будет свое сохранение.

Запустим все тесты, включая предыдущие лабораторные:

```bash
python -m pytest
```

Все должно быть зеленое.

## Что получилось

Поздравляю! Вы написали полноценный бэкенд для нашей игры. Если очень захочется, этот бэкенд можно развернуть не только на локальном ноутбуке,
но и на удаленном сервере, и посылать запросы к нему из любой точки мира.

Однако играть через Swagger UI не очень удобно. Давайте подключим к нашей игре фронтенд!

## Подключение готового фронтенда

Оставьте Uvicorn запущенным на `localhost:8080`. Скачайте [архив с игрой](../camp-client.zip) и распакуйте его в любую папку.
Внутри лежат папка `dist` с готовым клиентом и файл `start.mjs`. Откройте терминал рядом с этим файлом и выполните `node -v`. Для запуска подойдет Node.js версии 18 или новее.

Если терминал не нашел команду или версия старее 18, выберите LTS-версию для своей операционной системы и установите ее по инструкции на [сайте Node.js](https://nodejs.org/en/download). 
После установки откройте терминал заново и еще раз проверьте версию командой `node -v`.

Теперь запустите клиент:

```bash
node start.mjs
```

Откройте [игру в браузере](http://localhost:3000). Выберите мага, которого создали до этого, и загляните в его инвентарь. Там будут те же предметы, которые мы видели в Swagger UI.

Супер! Через понятный UI играть гораздо приятнее. Попробуйте победить дракона :)
