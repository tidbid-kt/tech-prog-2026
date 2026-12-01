# Лаба 6 — практика на Kotlin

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

Использовать мы для этого будем фреймворк Spring, его расширение Spring Boot, а также springdoc-openapi, который позволит нам
автоматически документировать и удобно тестировать наш API.

Но сначала, по традиции, учтем неучтенное в предыдущих лабораторных работах, после чего спроектируем контракт нашего API, после этого напишем уже
полноценный HTTP-слой.

Код игры остается в `src/main/kotlin/labs/lab3`, двигать ничего не нужно. Новую точку входа и классы API разместим в `src/main/kotlin/labs/lab6`.

Новые и измененные классы ниже приведены целиком. Все пути указаны от папки проекта, в которой лежит `pom.xml`. Например, точка входа будет в файле `src/main/kotlin/labs/lab6/ApiApplication.kt`.

## Подготовка

Давайте в первую очередь чуть поправим то, как наш код выбрасывает исключения.

В консоли было достаточно показать игроку сообщение об ошибке. Теперь тот же ответ получит браузер. Если имя героя уже занято, он может предложить другое имя, а если не хватает золота — вернуть игрока в лавку.

Чтобы отличить один случай от другого, добавим в игру отдельные типы исключений. Тогда текст сообщения можно будет поменять, не затронув обработку ошибки.

### Улучшение исключений

В `src/main/kotlin/labs/lab3/core/GameErrors.kt` добавим три класса для ошибок игры. Начнем со случая, когда игрок пытается выбрать героя, которого нет в сохранениях.

```kotlin
package labs.lab3.core

class HeroNotFoundException(message: String) : IllegalArgumentException(message)
```

При создании героя возможна обратная ситуация — имя уже занято. Для нее заведем второе исключение:

```kotlin
class HeroNameTakenException(message: String) : IllegalArgumentException(message)
```

Третье исключение пригодится, когда герою не хватает золота на покупку:

```kotlin
class InsufficientGoldException(message: String) : IllegalStateException(message)
```

Первые два исключения наследуются от `IllegalArgumentException`, а ошибка нехватки золота — от `IllegalStateException`. Поэтому существующие обработчики консоли продолжат их перехватывать. Эти ошибки могут возникнуть и при игре через консоль, так что HTTP-статус назначим позже, в обработчике ошибок API.

Супер, исключения добавили, теперь давайте их прокидывать.

Заменим ошибки в `GameFacade.getHero` и `GameFacade.createHero`. В `src/main/kotlin/labs/lab3/game/GameFacade.kt` получится что-то такое:

```kotlin
package labs.lab3.game

import java.nio.file.Path
import labs.lab3.camp.Merchant
import labs.lab3.combat.Outcome
import labs.lab3.core.*
import labs.lab3.hero.Hero
import labs.lab3.hero.HeroClass
import labs.lab3.item.DefaultCatalog
import labs.lab3.item.Item
import labs.lab3.world.*
import labs.lab3.tactic.*
import labs.lab3.event.*
import labs.lab3.progress.*
import labs.lab3.storage.*

class GameFacade(saveFile: Path) {
    private val catalog = DefaultCatalog.create()
    private val registry = LocationRegistry(listOf(Forest(catalog), HauntedManor(catalog), Crypt(catalog), DragonLair(catalog)))
    val tactics: List<Tactic> = listOf(BalancedTactic(), AggressiveTactic(), CautiousTactic())
    private val merchant = Merchant(catalog, listOf(DefaultCatalog.IRON_SWORD, DefaultCatalog.ELVEN_BOW,
        DefaultCatalog.EMBER_STAFF, DefaultCatalog.CHAINMAIL, DefaultCatalog.PLATE_ARMOR))
    private val heroesRepository: HeroRepository = CachingHeroRepository(FileHeroRepository(saveFile, catalog))
    private val events = GameEventPublisher()
    private val journal = ExpeditionJournal()
    init {
        val achievements = AchievementTracker()
        events.subscribe(GameEventType.VICTORY, achievements)
        events.subscribe(GameEventType.LEVEL_UP, achievements)
        events.subscribe(GameEventType.VICTORY, journal)
        events.subscribe(GameEventType.DEFEAT, journal)
    }
    val heroClasses get() = HeroClass.entries
    fun getStarterKit(code: String): List<Item> = HeroClass.byCode(code).getStarterKit(catalog).let {
        listOf(it.createWeapon(), it.createArmor())
    }
    val locations get() = registry.all
    fun getLocation(code: String) = registry.get(code)
    fun getTactic(code: String): Tactic = tactics.firstOrNull { it.code == code } ?: throw UnknownCodeException("Тактика", code)
    val showcase get() = merchant.showcase
    fun getSellPrice(item: Item) = merchant.getSellPrice(item)
    val heroes get() = heroesRepository.findAll()
    fun getHero(name: String): Hero = heroesRepository.findByName(name) ?: throw HeroNotFoundException("Героя с именем $name нет")
    fun createHero(name: String, code: String): Hero {
        if (heroesRepository.findByName(name) != null) throw HeroNameTakenException("Герой с именем $name уже есть")
        val heroClass = HeroClass.byCode(code)
        val hero = Hero.Builder().setName(name).setHeroClass(heroClass).setStarterKit(heroClass.getStarterKit(catalog)).build()
        heroesRepository.save(hero)
        return hero
    }
    fun explore(name: String, locationCode: String, tacticCode: String): ExpeditionReport {
        val hero = getHero(name)
        val report = getLocation(locationCode).explore(hero, tactic = getTactic(tacticCode))
        val result = if (report.battle.outcome == Outcome.VICTORY) GameEventType.VICTORY else GameEventType.DEFEAT
        events.publish(GameEvent(result, hero, report))
        if (report.rewards.levelsGained > 0) events.publish(GameEvent(GameEventType.LEVEL_UP, hero, report))
        heroesRepository.save(hero)
        return report
    }
    fun equip(name: String, index: Int): Item {
        val hero = getHero(name)
        val item = hero.inventory[index]
        hero.equip(item)
        heroesRepository.save(hero)
        return item
    }
    fun buy(name: String, code: String): Item {
        val hero = getHero(name)
        val item = merchant.buy(hero, code)
        heroesRepository.save(hero)
        return item
    }
    fun sell(name: String, index: Int): Int {
        val hero = getHero(name)
        val price = merchant.sell(hero, hero.inventory[index])
        heroesRepository.save(hero)
        return price
    }
    fun getJournal(name: String) = journal.getEntries(name)
}
```

Так, хорошо, теперь исключение о нехватке золота.

В `Hero.spendGold` используем ошибку нехватки золота. Проверка при этом не меняется. Еще вынесем прибавку к урону за уровень: она понадобится и при ударе, и когда игрок захочет посмотреть характеристики героя.

Полностью это изменение выглядит так в `src/main/kotlin/labs/lab3/hero/Hero.kt`:

```kotlin
package labs.lab3.hero

import labs.lab3.defense.Damage
import labs.lab3.defense.DamageHandler
import labs.lab3.progress.Achievement
import labs.lab3.combat.Combatant
import labs.lab3.combat.Hit
import labs.lab3.item.Armor
import labs.lab3.item.Item
import labs.lab3.item.Weapon
import labs.lab3.kit.StarterKitFactory
import kotlin.math.max
import kotlin.math.roundToInt

// конструктор приватный и принимает в себя билдера, из которого и берет значения полей
class Hero private constructor(builder: Builder) : Combatant {

    override val name: String = builder.name!!
    val heroClass: HeroClass = builder.heroClass!!

    // private set - читать свойство можно снаружи, а менять - только самому герою
    var level: Int = builder.level
        private set
    var experience: Int = builder.experience
        private set
    var gold: Int = builder.gold
        private set
    var weapon: Weapon = builder.weapon!!
        private set
    var armor: Armor = builder.armor!!
        private set
    override var health: Int = 0
        private set

    private val inventoryList = builder.inventory.toMutableList()
    private val achievementList = builder.achievements.distinct().toMutableList()
    private lateinit var defense: DamageHandler
    val achievements: List<Achievement> get() = achievementList.toList()

    init { rest() }

    // внутренний класс билдер - чтобы удобно и безопасно создавать героев
    class Builder {

        internal var name: String? = null
        internal var heroClass: HeroClass? = null
        internal var weapon: Weapon? = null
        internal var armor: Armor? = null
        // необязательные поля сразу получают значения по умолчанию
        internal var level: Int = 1
        internal var gold: Int = STARTING_GOLD
        internal var experience = 0
        internal var inventory: List<Item> = emptyList()
        internal var achievements: List<Achievement> = emptyList()

        fun setExperience(experience: Int) = apply { this.experience = experience }
        fun setInventory(inventory: List<Item>) = apply { this.inventory = inventory.toList() }
        fun setAchievements(achievements: List<Achievement>) = apply { this.achievements = achievements.toList() }

        // apply выполняет блок и возвращает сам объект, поэтому вызовы можно выстраивать цепочкой
        fun setName(name: String) = apply { this.name = name }

        fun setHeroClass(heroClass: HeroClass) = apply { this.heroClass = heroClass }

        fun setWeapon(weapon: Weapon) = apply { this.weapon = weapon }

        fun setArmor(armor: Armor) = apply { this.armor = armor }

        // берет оружие и броню из стартового набора
        fun setStarterKit(starterKit: StarterKitFactory) = apply {
            weapon = starterKit.createWeapon()
            armor = starterKit.createArmor()
        }

        fun setLevel(level: Int) = apply { this.level = level }

        fun setGold(gold: Int) = apply { this.gold = gold }

        // перед созданием героя проверяем, что все обязательные поля заполнены корректно;
        // require бросает IllegalArgumentException с указанным сообщением, если условие не выполнено
        fun build(): Hero {
            val name = name
            require(!name.isNullOrBlank()) { "У героя должно быть имя" }
            require(name.length <= MAX_NAME_LENGTH) { "Имя героя не может быть длиннее $MAX_NAME_LENGTH символов" }
            require(heroClass != null) { "Не выбран класс героя" }
            require(weapon != null && armor != null) { "Герою нужны оружие и броня" }
            require(level >= 1) { "Уровень героя не может быть меньше 1" }
            require(gold >= 0) { "Золота не может быть меньше нуля" }

            require(experience >= 0) { "Опыт не может быть отрицательным" }
            return Hero(this)
        }
    }

    override val code: String
        get() = heroClass.code

    override val maxHealth: Int
        get() = heroClass.baseHealth + (level - 1) * HEALTH_PER_LEVEL

    override val isAlive: Boolean
        get() = health > 0

    val levelDamageBonus: Int get() = (level - 1) * DAMAGE_PER_LEVEL

    val experienceToNextLevel: Int
        get() = level * EXPERIENCE_PER_LEVEL

    val inventory: List<Item>
        get() = inventoryList.toList()

    override fun rollDamage(): Hit {
        val hit = weapon.rollDamage()
        return hit.copy(damage = hit.damage + levelDamageBonus)
    }

    override fun receiveHit(amount: Int): Damage {
        val damage = Damage(amount)
        defense.handle(damage)
        health = maxOf(0, health - damage.amount)
        return damage
    }

    // поведение героя между экспедициями

    // перед каждой экспедицией герой успевает отдохнуть
    fun rest() {
        health = maxHealth
        defense = heroClass.createDefense(armor, level)
    }

    // начисляет опыт, возвращает количество полученных уровней
    fun gainExperience(amount: Int): Int {
        experience += amount
        var levelsGained = 0
        while (experience >= experienceToNextLevel) {
            experience -= experienceToNextLevel
            level++
            levelsGained++
        }

        return levelsGained
    }

    fun addGold(amount: Int) {
        gold += amount
    }

    fun spendGold(amount: Int) {
        // check бросает IllegalStateException, если условие не выполнено
        if (amount > gold) throw labs.lab3.core.InsufficientGoldException("Не хватает золота: нужно $amount, есть $gold")
        gold -= amount
    }

    fun addItem(item: Item) {
        inventoryList.add(item)
    }

    fun removeItem(item: Item) {
        require(inventoryList.remove(item)) { "В инвентаре нет предмета ${item.name}" }
    }

    // экипирует предмет из инвентаря, снятый предмет возвращается в инвентарь
    fun equip(item: Item) {
        when (item) {
            is Weapon -> {
                removeItem(item)
                inventoryList.add(weapon)
                weapon = item
            }
            is Armor -> {
                removeItem(item)
                inventoryList.add(armor)
                armor = item
                defense = heroClass.createDefense(armor, level)
            }
            else -> throw IllegalArgumentException("Предмет нельзя экипировать: ${item.name}")
        }
    }

    fun unlock(achievement: Achievement): Boolean {
        if (achievement in achievementList) return false
        achievementList.add(achievement)
        return true
    }

    private companion object {
        const val MAX_NAME_LENGTH = 20
        const val STARTING_GOLD = 50
        const val HEALTH_PER_LEVEL = 15
        const val DAMAGE_PER_LEVEL = 3
        const val EXPERIENCE_PER_LEVEL = 100
    }
}
```

### Защита героя на текущем уровне

Сколько у мага шансов уклониться от удара? На первом уровне — никаких, а с третьего — 10%. Игра уже учитывает это в бою. Теперь эти же числа понадобятся в интерфейсе, когда игрок откроет характеристики героя.

Откроем `src/main/kotlin/labs/lab3/hero/HeroClass.kt`. Вынесем расчет из `createDefense` в методы `evasion` и `barrier`. Целиком класс будет выглядеть так:

```kotlin
package labs.lab3.hero

import labs.lab3.defense.*
import labs.lab3.item.Armor
import labs.lab3.core.UnknownCodeException
import labs.lab3.item.ItemCatalog
import labs.lab3.kit.MageKitFactory
import labs.lab3.kit.RangerKitFactory
import labs.lab3.kit.StarterKitFactory
import labs.lab3.kit.WarriorKitFactory

enum class HeroClass(
    val code: String,
    val displayName: String,
    val baseHealth: Int,
    // функция, которая создает фабрику стартового снаряжения
    private val starterKit: (ItemCatalog) -> StarterKitFactory,
) {
    // ::WarriorKitFactory - ссылка на конструктор фабрики набора воина
    WARRIOR("warrior", "Воин", 120, ::WarriorKitFactory),
    RANGER("ranger", "Следопыт", 100, ::RangerKitFactory),
    MAGE("mage", "Маг", 85, ::MageKitFactory);

    // каждый класс сам знает свою фабрику стартового снаряжения
    fun getStarterKit(catalog: ItemCatalog): StarterKitFactory = starterKit(catalog)

    fun evasion(level: Int = 1): Double = when {
        this == RANGER -> 0.15
        this == MAGE && level >= 3 -> 0.10
        else -> 0.0
    }
    fun barrier(level: Int = 1): Int = when {
        this == MAGE -> 30
        this == WARRIOR && level >= 3 -> 20
        this == RANGER && level >= 5 -> 15
        else -> 0
    }
    fun createDefense(armor: Armor, level: Int): DamageHandler {
        val evasion = evasion(level)
        val barrier = barrier(level)
        val armorHandler = ArmorHandler(armor.defense)
        var first: DamageHandler = armorHandler
        if (evasion > 0) {
            first = EvasionHandler(evasion)
            first.setNext(armorHandler)
        }
        if (barrier > 0) armorHandler.setNext(BarrierHandler(barrier))
        return first
    }

    companion object {
        fun byCode(code: String): HeroClass =
            entries.firstOrNull { it.code == code } ?: throw UnknownCodeException("Класс героя", code)
    }
}
```

Когда игрок выбирает класс для нового героя, нам нужны стартовые характеристики. Вызовем методы без аргументов, и они вернут значения для первого уровня. Для уже созданного героя передадим в эти методы его уровень. Так и UI, и цепочка защиты получат одни и те же значения.

Хорошо, с исключениями разобрались, давайте также чуть дополним нашу экипировку.

### Характеристики оружия для сравнения предметов

Будущему фронтенд-клиенту понадобятся числа для сравнения характеристик предметов.

Сейчас часть этой информации доступна только внутри текстового описания. Разбирать строку вроде
"урон 14, шанс крита 40%" на клиенте будет не очень удобно, сделаем чуть по-другому.

Добавим свойство `criticalChance` в `src/main/kotlin/labs/lab3/item/Bow.kt`. Оно только читает характеристику и отдает ее вовне, что-то такое:

```kotlin
package labs.lab3.item

import labs.lab3.combat.Hit
import labs.lab3.core.Dice
import kotlin.math.roundToInt

class Bow : Weapon {

    val criticalChance: Double

    constructor(code: String, name: String, basePrice: Int, damage: Int, criticalChance: Double) :
        super(code, name, basePrice, damage) {
        this.criticalChance = criticalChance
    }

    private constructor(source: Bow) : super(source) {
        criticalChance = source.criticalChance
    }

    override val description: String
        get() = "урон $damage, шанс крита ${(criticalChance * 100).roundToInt()}%"

    override fun rollDamage(): Hit {
        if (Dice.chance(criticalChance)) {
            return Hit(damage * CRITICAL_MULTIPLIER, true)
        }

        return Hit(damage, false)
    }

    override fun copy(): Bow = Bow(this)

    private companion object {
        const val CRITICAL_MULTIPLIER = 2
    }
}
```

У посоха в `src/main/kotlin/labs/lab3/item/Staff.kt` минимальный и максимальный урон уже вычисляются. Сделаем их доступными снаружи. Сами формулы не меняем. Получается так:

```kotlin
package labs.lab3.item

import labs.lab3.combat.Hit
import labs.lab3.core.Dice
import kotlin.math.roundToInt

// урон посоха непредсказуем: он может быть как больше, так и меньше базового
class Staff : Weapon {

    private val scatter: Double

    constructor(code: String, name: String, basePrice: Int, damage: Int, scatter: Double) :
        super(code, name, basePrice, damage) {
        this.scatter = scatter
    }

    private constructor(source: Staff) : super(source) {
        scatter = source.scatter
    }

    val minDamage: Int
        get() = (damage * (1 - scatter)).roundToInt()

    val maxDamage: Int
        get() = (damage * (1 + scatter)).roundToInt()

    override val description: String
        get() = "урон $minDamage-$maxDamage"

    override fun rollDamage(): Hit = Hit(Dice.roll(minDamage, maxDamage), false)

    override fun copy(): Staff = Staff(this)
}
```

На этом подготовка существующих классов завершена! Все остальное проходит проверку временем и не требует адаптации и расширения, мы сможем
использовать это все как есть, просто добавив новый контракт входа. Это не может не радовать.

Приступим же к этому добавлению, весь остальной код нашего API будем добавлять в `src/main/kotlin/labs/lab6`.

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

Для подключения зависимостей обновим `pom.xml`. Он лежит в корне нашего проекта. Kotlin, Gson, JUnit и MockK из прошлых лаб остаются. Добавим Spring Boot, проверку полей и springdoc-openapi. Вставим туда:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.misis.tp</groupId>
    <artifactId>tp-lab-solutions-kotlin</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <kotlin.version>2.4.21</kotlin.version>
        <kotlin.compiler.jvmTarget>17</kotlin.compiler.jvmTarget>
        <spring-boot.version>3.5.6</spring-boot.version>
        <springdoc.version>2.8.13</springdoc.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <!-- какую программу запускать через mvn exec:java, можно переопределить: -Dexec.mainClass=... -->
        <exec.mainClass>labs.lab3.MainKt</exec.mainClass>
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
            <groupId>org.jetbrains.kotlin</groupId>
            <artifactId>kotlin-stdlib</artifactId>
            <version>${kotlin.version}</version>
        </dependency>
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
            <groupId>com.fasterxml.jackson.module</groupId>
            <artifactId>jackson-module-kotlin</artifactId>
        </dependency>
        <dependency>
            <groupId>com.google.code.gson</groupId>
            <artifactId>gson</artifactId>
            <version>2.11.0</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>6.1.3</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>io.mockk</groupId>
            <artifactId>mockk-jvm</artifactId>
            <version>1.14.11</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <testSourceDirectory>src/test/kotlin</testSourceDirectory>
        <sourceDirectory>src/main/kotlin</sourceDirectory>
        <plugins>
            <plugin>
                <groupId>org.jetbrains.kotlin</groupId>
                <artifactId>kotlin-maven-plugin</artifactId>
                <version>${kotlin.version}</version>
                <configuration>
                    <args>
                        <arg>-Xjsr305=strict</arg>
                    </args>
                    <compilerPlugins>
                        <plugin>spring</plugin>
                    </compilerPlugins>
                </configuration>
                <dependencies>
                    <dependency>
                        <groupId>org.jetbrains.kotlin</groupId>
                        <artifactId>kotlin-maven-allopen</artifactId>
                        <version>${kotlin.version}</version>
                    </dependency>
                </dependencies>
                <executions>
                    <execution>
                        <id>compile</id>
                        <goals>
                            <goal>compile</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>test-compile</id>
                        <goals>
                            <goal>test-compile</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <version>${spring-boot.version}</version>
                <configuration>
                    <mainClass>labs.lab6.ApiApplication</mainClass>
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
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>3.5.0</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.4</version>
                <configuration>
                    <failIfNoTests>true</failIfNoTests>
                </configuration>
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

Плагин `kotlin-maven-allopen` с компиляторным плагином `spring` снимает `final` с классов, помеченных аннотациями Spring. Так контроллеры и сервис останутся открытыми для наследования.

`jackson-module-kotlin` нужен, чтобы Jackson понимал `data class`. Без него пропущенное число легко превращается в ноль.

Gson остается для прежних файловых сохранений, Jackson используется на границе HTTP.
Переписывать хранилище на другой сериализатор не будем, пусть остается как есть. JPA пока не подключаем: файловые сохранения остаются, а Spring Data можно будет добавить на этот же Spring Boot в следующей лабе.

Отлично, зависимости подключили, теперь давайте приступим к написанию кода.

## Описываем запросы и ответы

### DTO запросов

В `src/main/kotlin/labs/lab6/Dto.kt` сгруппируем DTO запросов, чтобы не заводить отдельный файл на каждый небольшой запрос. В этот же файл чуть дальше добавим DTO ответов.

При этом у каждого запроса будет свой тип, например `CreateHeroRequest` для создания героя и `PurchaseRequest` для покупки предмета.

```kotlin
package labs.lab6

import io.swagger.v3.oas.annotations.media.Schema
import jakarta.validation.constraints.Min
import jakarta.validation.constraints.NotBlank
import jakarta.validation.constraints.NotNull
import jakarta.validation.constraints.Pattern
import jakarta.validation.constraints.Size

data class CreateHeroRequest(
    @field:NotBlank
    @field:Size(max = 20)
    @field:Pattern(
        regexp = "[\\p{L}\\p{N} _-]+",
        message = "допустимы буквы, цифры, пробел, дефис и подчеркивание",
    )
    @field:Schema(example = "Артур", requiredMode = Schema.RequiredMode.REQUIRED)
    val name: String,
    @field:NotBlank
    @field:Schema(description = "Код класса", example = "warrior", requiredMode = Schema.RequiredMode.REQUIRED)
    val heroClassCode: String,
)

data class PurchaseRequest(
    @field:NotBlank
    @field:Schema(description = "Код предмета", example = "iron-sword", requiredMode = Schema.RequiredMode.REQUIRED)
    val itemCode: String,
)

data class InventoryRequest(
    @field:NotNull
    @field:Min(0)
    @field:Schema(
        description = "Индекс предмета в полученном инвентаре, начиная с нуля",
        example = "0",
        requiredMode = Schema.RequiredMode.REQUIRED,
    )
    val inventoryIndex: Int?,
)

data class ExpeditionRequest(
    @field:NotBlank
    @field:Schema(description = "Код локации", example = "forest", requiredMode = Schema.RequiredMode.REQUIRED)
    val locationCode: String,
    @field:NotBlank
    @field:Schema(description = "Код тактики", example = "cautious", requiredMode = Schema.RequiredMode.REQUIRED)
    val tacticCode: String,
)
```

При продаже и экипировке клиент передает `inventoryIndex` — позицию предмета в текущем инвентаре. Отсчет начинается с нуля.

Правила для полей запроса задаем аннотациями Jakarta Validation. `@NotBlank` требует хотя бы один непробельный символ, `@Size` ограничивает длину имени, а `@Min(0)` задает нижнюю границу индекса.

В Kotlin аннотацию вешаем на поле через `@field:`. Без этой метки она попадет на параметр конструктора, и Jakarta Validation ее не увидит.

Также заметим, что для индекса используем `Int?`, а не `Int`. Если клиент пропустит это поле, его значение будет `null` и сработает `@NotNull`.
С типом `Int` пропущенный индекс мог бы превратиться в ноль и указать на первый предмет.

В `@Schema` указываем описание поля и пример для Swagger UI. Параметр `requiredMode = Schema.RequiredMode.REQUIRED` явно помечает поле как обязательное в схеме OpenAPI.
Например, в документации будет видно, что при покупке предмета нужно обязательно передать `itemCode`. Когда запрос придет на сервер, значение проверит `@NotBlank`.

Супер, DTO запросов определили, теперь давайте определим DTO ответов нашего сервера.

### DTO ответов

Аналогично добавим DTO ответов в `src/main/kotlin/labs/lab6/Dto.kt`. Тут будут определены те данные, которые сервер возвращает клиентам на их запросы. Продолжим тот же файл, получится что-то вот такое:

```kotlin
@Schema(
    description = "Бонусы, которые зачарование добавляет предмету",
    requiredProperties = ["code", "name", "bonusDamage", "bonusDefense", "bonusPrice"],
)
data class EnchantmentResponse(
    val code: String,
    val name: String,
    val bonusDamage: Int,
    @field:Schema(description = "Прибавка к доле поглощаемого урона")
    val bonusDefense: Double,
    @field:Schema(description = "Надбавка к цене предмета в золоте")
    val bonusPrice: Int,
)

@Schema(
    description = "Характеристики предмета с учетом его зачарований",
    requiredProperties = ["code", "name", "type", "description", "price", "sellPrice", "damage", "minDamage", "maxDamage", "criticalChance", "defense", "enchantments"],
)
data class ItemResponse(
    val code: String,
    val name: String,
    @field:Schema(allowableValues = ["weapon", "armor"])
    val type: String,
    val description: String,
    @field:Schema(description = "Цена покупки в золоте")
    val price: Int,
    @field:Schema(description = "Сколько золота герой получит при продаже")
    val sellPrice: Int,
    @field:Schema(description = "Базовый урон оружия", types = ["integer", "null"])
    val damage: Int?,
    @field:Schema(description = "Минимальный урон оружия при обычном ударе", types = ["integer", "null"])
    val minDamage: Int?,
    @field:Schema(description = "Максимальный урон оружия при обычном ударе", types = ["integer", "null"])
    val maxDamage: Int?,
    @field:Schema(description = "Вероятность критического удара для лука, от 0 до 1", types = ["number", "null"])
    val criticalChance: Double?,
    @field:Schema(description = "Доля урона, которую поглощает броня, от 0 до 1", types = ["number", "null"])
    val defense: Double?,
    val enchantments: List<EnchantmentResponse>,
)

@Schema(description = "Предмет в текущем инвентаре героя", requiredProperties = ["inventoryIndex", "item"])
data class InventoryEntryResponse(
    @field:Schema(description = "Позиция предмета в инвентаре, начиная с нуля")
    val inventoryIndex: Int,
    val item: ItemResponse,
)

@Schema(description = "Достижение, которое открыл герой", requiredProperties = ["code", "name", "description"])
data class AchievementResponse(
    val code: String,
    val name: String,
    val description: String,
)

@Schema(
    description = "Текущее состояние героя",
    requiredProperties = ["name", "heroClassCode", "heroClassName", "level", "levelDamageBonus", "evasion", "barrier", "health", "maxHealth", "experience", "experienceToNextLevel", "gold", "weapon", "armor", "inventory", "achievements"],
)
data class HeroResponse(
    @field:Schema(description = "Уникальное имя героя, по которому к нему обращаются в API")
    val name: String,
    @field:Schema(description = "Код класса героя из ответа GET /api/v1/hero-classes")
    val heroClassCode: String,
    val heroClassName: String,
    val level: Int,
    @field:Schema(description = "Прибавка за уровень героя к урону оружия")
    val levelDamageBonus: Int,
    @field:Schema(description = "Вероятность уклонения на текущем уровне, от 0 до 1")
    val evasion: Double,
    @field:Schema(description = "Сколько урона барьер может поглотить за бой")
    val barrier: Int,
    val health: Int,
    val maxHealth: Int,
    @field:Schema(description = "Опыт, накопленный на текущем уровне")
    val experience: Int,
    @field:Schema(description = "Порог опыта для перехода на следующий уровень")
    val experienceToNextLevel: Int,
    val gold: Int,
    val weapon: ItemResponse,
    val armor: ItemResponse,
    val inventory: List<InventoryEntryResponse>,
    val achievements: List<AchievementResponse>,
)

@Schema(
    description = "Характеристики и снаряжение героя при создании",
    requiredProperties = ["code", "name", "baseHealth", "evasion", "barrier", "starterKit"],
)
data class HeroClassResponse(
    @field:Schema(description = "Код класса для запроса создания героя")
    val code: String,
    val name: String,
    val baseHealth: Int,
    @field:Schema(description = "Вероятность уклонения от удара, от 0 до 1")
    val evasion: Double,
    @field:Schema(description = "Начальная прочность магического барьера")
    val barrier: Int,
    val starterKit: List<ItemResponse>,
)

@Schema(description = "Локация, доступная для экспедиции", requiredProperties = ["code", "name", "recommendedLevel"])
data class LocationResponse(
    @field:Schema(description = "Код локации для запроса экспедиции")
    val code: String,
    val name: String,
    val recommendedLevel: Int,
)

@Schema(
    description = "Тактика, которую можно выбрать для экспедиции",
    requiredProperties = ["code", "name", "description"],
)
data class TacticResponse(
    @field:Schema(description = "Код тактики для запроса экспедиции")
    val code: String,
    val name: String,
    val description: String,
)

@Schema(description = "Результат покупки или продажи предмета", requiredProperties = ["item", "goldChange", "hero"])
data class TradeResponse(
    val item: ItemResponse,
    @field:Schema(description = "Изменение золота героя. При покупке отрицательное, при продаже положительное.")
    val goldChange: Int,
    @field:Schema(description = "Состояние героя после сделки")
    val hero: HeroResponse,
)

@Schema(
    description = "Экипированный предмет и состояние героя после смены снаряжения",
    requiredProperties = ["item", "hero"],
)
data class EquipmentChangeResponse(
    val item: ItemResponse,
    val hero: HeroResponse,
)

@Schema(description = "Участник боя в отчете об экспедиции", requiredProperties = ["code", "name", "maxHealth"])
data class ParticipantResponse(
    @field:Schema(description = "Код класса героя или вида противника")
    val code: String,
    val name: String,
    val maxHealth: Int,
)

@Schema(
    description = "Одно событие боя",
    requiredProperties = ["round", "type", "source", "target", "amount", "targetHealthAfter"],
)
data class BattleEventResponse(
    val round: Int,
    @field:Schema(allowableValues = ["hit", "critical_hit", "evade", "absorb", "power_strike", "defend", "death"])
    val type: String,
    @field:Schema(allowableValues = ["hero", "enemy"])
    val source: String,
    @field:Schema(allowableValues = ["hero", "enemy"])
    val target: String,
    @field:Schema(description = "Нанесенный урон для hit и critical_hit, поглощенный урон для absorb. Для остальных событий — 0.")
    val amount: Int,
    @field:Schema(description = "Здоровье цели после события. Для power_strike и defend поле не используется.")
    val targetHealthAfter: Int,
)

@Schema(
    description = "Исход боя и последовательность событий",
    requiredProperties = ["hero", "enemy", "outcome", "events"],
)
data class BattleResponse(
    val hero: ParticipantResponse,
    val enemy: ParticipantResponse,
    @field:Schema(description = "Результат боя для героя", allowableValues = ["victory", "defeat"])
    val outcome: String,
    @field:Schema(description = "События в порядке их возникновения")
    val events: List<BattleEventResponse>,
)

@Schema(
    description = "Изменения по итогам экспедиции",
    requiredProperties = ["experience", "gold", "loot", "levelsGained"],
)
data class RewardsResponse(
    val experience: Int,
    @field:Schema(description = "Изменение золота за поход. При поражении герой может потерять золото.")
    val gold: Int,
    @field:Schema(description = "Добыча за поход. Если предмет не выпал, список пуст.")
    val loot: List<ItemResponse>,
    val levelsGained: Int,
)

@Schema(
    description = "Отчет о завершенной экспедиции",
    requiredProperties = ["seed", "locationCode", "tacticCode", "battle", "rewards"],
)
data class ExpeditionResponse(
    @field:Schema(description = "Начальное значение генератора случайных чисел для этой экспедиции", example = "42")
    val seed: String,
    val locationCode: String,
    val tacticCode: String,
    val battle: BattleResponse,
    val rewards: RewardsResponse,
)

@Schema(
    description = "Отчет об экспедиции и состояние героя после похода",
    requiredProperties = ["expedition", "hero"],
)
data class ExpeditionResultResponse(
    val expedition: ExpeditionResponse,
    val hero: HeroResponse,
)
```

Тут валидации нам уже не нужны, указываем только схемы, чтобы документация была более подробной.

Вместо enum будем использовать фиксированные строки, прописав их значения в `allowableValues` схем. Например, в поле `type` предмета клиент получит `weapon` или `armor`. springdoc-openapi возьмет эти варианты из `@Schema` и покажет их в Swagger UI.

Сами ответы мы формируем исходя из того, что нам важно видеть именно на клиенте. И мы всегда можем их подправить, если поймем, что чего-то 
не хватает. При этом трогать сам код игры нам не придется, потому что маппинг из доменных объектов игры в наши DTO будет выполняться в отдельном слое (его напишем чуть дальше).

А пока давайте определим DTO для ошибок, которые могут возникать в нашей игре. Добавим в конец `src/main/kotlin/labs/lab6/Dto.kt` еще два типа:

```kotlin
@Schema(requiredProperties = ["field", "message"])
data class FieldError(
    @field:Schema(description = "Имя поля в JSON-запросе", example = "name")
    val field: String,
    @field:Schema(description = "Какое требование нарушено для этого поля")
    val message: String,
)

@Schema(description = "Тело ответа при ошибке запроса", requiredProperties = ["code", "message", "fields"])
data class ApiError(
    @field:Schema(
        description = "Код причины ошибки для клиента",
        allowableValues = ["VALIDATION_ERROR", "UNKNOWN_CODE", "INVALID_INVENTORY_INDEX", "HERO_NOT_FOUND", "HERO_NAME_TAKEN", "INSUFFICIENT_GOLD", "INTERNAL_ERROR"],
        example = "INSUFFICIENT_GOLD",
    )
    val code: String,
    @field:Schema(description = "Сообщение об ошибке для игрока")
    val message: String,
    @field:Schema(description = "Нарушения ограничений полей при VALIDATION_ERROR. При любом другом коде сервер возвращает пустой массив [].")
    val fields: List<FieldError>,
)
```

`code` нужен браузеру для обработки ошибки, а `message` можно показать игроку.

### Преобразование игровых объектов в DTO

Допустим, клиент запросил данные героя. Фасад вернет нам объект `Hero`, а клиенту мы обещали `HeroResponse`. Давайте напишем в `src/main/kotlin/labs/lab6/ApiMapper.kt` маппер, который соберет такой ответ:

```kotlin
package labs.lab6
import labs.lab3.game.GameFacade
import labs.lab3.hero.*
import labs.lab3.item.*
import labs.lab3.progress.Achievement
import labs.lab3.world.*
import labs.lab3.combat.*
import labs.lab3.tactic.Tactic
class ApiMapper(val game: GameFacade) {
    fun enchantment(x: Enchantment): EnchantmentResponse {
        return EnchantmentResponse(x.code, x.name, x.bonusDamage, x.bonusDefense, x.bonusPrice)
    }

    fun item(x: Item): ItemResponse {
        val damage = (x as? Weapon)?.damage
        return ItemResponse(
            x.code,
            x.name,
            if (damage == null) "armor" else "weapon",
            x.description,
            x.price,
            game.getSellPrice(x),
            damage,
            (x as? Staff)?.minDamage ?: damage,
            (x as? Staff)?.maxDamage ?: damage,
            (x as? Bow)?.criticalChance,
            (x as? Armor)?.defense,
            x.enchantments.map(::enchantment)
        )
    }

    fun achievement(x: Achievement): AchievementResponse {
        return AchievementResponse(x.code, x.displayName, x.description)
    }

    fun hero(x: Hero): HeroResponse {
        return HeroResponse(
            x.name,
            x.heroClass.code,
            x.heroClass.displayName,
            x.level,
            x.levelDamageBonus,
            x.heroClass.evasion(x.level),
            x.heroClass.barrier(x.level),
            x.health,
            x.maxHealth,
            x.experience,
            x.experienceToNextLevel,
            x.gold,
            item(x.weapon),
            item(x.armor),
            x.inventory.mapIndexed { index, value -> InventoryEntryResponse(index, item(value)) },
            x.achievements.map(::achievement)
        )
    }

    fun heroClass(x: HeroClass): HeroClassResponse {
        return HeroClassResponse(
            x.code,
            x.displayName,
            x.baseHealth,
            x.evasion(),
            x.barrier(),
            game.getStarterKit(x.code).map(::item)
        )
    }

    fun location(x: Location): LocationResponse {
        return LocationResponse(x.code, x.displayName, x.recommendedLevel)
    }

    fun tactic(x: Tactic): TacticResponse {
        return TacticResponse(x.code, x.displayName, x.description)
    }

    fun participant(x: Participant): ParticipantResponse {
        return ParticipantResponse(x.code, x.name, x.maxHealth)
    }

    fun event(x: BattleEvent): BattleEventResponse {
        return BattleEventResponse(
            x.round,
            x.type.name.lowercase(),
            x.source.name.lowercase(),
            x.target.name.lowercase(),
            x.amount,
            x.targetHealthAfter
        )
    }

    fun battle(x: BattleReport): BattleResponse {
        return BattleResponse(participant(x.hero), participant(x.enemy), x.outcome.name.lowercase(), x.events.map(::event))
    }

    fun rewards(x: Rewards): RewardsResponse {
        return RewardsResponse(x.experience, x.gold, listOfNotNull(x.loot?.let(::item)), x.levelsGained)
    }

    fun toTradeResponse(tradedItem: Item, goldChange: Int, hero: HeroResponse) =
        TradeResponse(item(tradedItem), goldChange, hero)

    fun toEquipmentChangeResponse(equippedItem: Item, hero: HeroResponse) =
        EquipmentChangeResponse(item(equippedItem), hero)

    fun toExpeditionResultResponse(report: ExpeditionReport, hero: HeroResponse) =
        ExpeditionResultResponse(expedition(report), hero)

    fun expedition(x: ExpeditionReport): ExpeditionResponse {
        return ExpeditionResponse(x.seed.toString(), x.locationCode, x.tacticCode, battle(x.battle), rewards(x.rewards))
    }
}
```

Из зависимостей у нашего маппера только фасад, он нужен, чтобы получить цену продажи предмета, а не высчитывать ее самому. Через него же получим стартовый комплект класса героя.

В остальном класс самодостаточный, в нем довольно много логики подгонки объектов разных классов под один DTO (чего стоит только `ItemResponse`),
однако это необходимое зло, ради простоты нашего API.

Между прочим, часть этой прямо скажем довольно унылой работы по маппингу одних объектов в другие можно поручить библиотеке, особенно если у доменных классов и DTO совпадают почти все поля.

Например, на JVM для этого используют MapStruct. Он генерирует код маппера во время сборки, а несовпадающие поля можно сопоставить явно. Подробнее об этом — [в руководстве MapStruct](https://mapstruct.org/documentation/stable/reference/html/#basic-mappings).

Ладно, с этим закончили, теперь мы умеем преобразовывать объекты из нашей игры в ответы клиентам, осталось написать сервис, который будет
вызывать игровые методы через фасад, а наружу отдавать наши DTO.

## Добавляем API-сервис

Перед созданием сервиса давайте заведем исключение под случай, когда под переданным индексом нет предмета.

Разместим эту ошибку в `src/main/kotlin/labs/lab6/GameApiService.kt`:

```kotlin
package labs.lab6
import labs.lab3.game.GameFacade
import org.springframework.stereotype.Service
class InventoryIndex : RuntimeException("Нет предмета с таким индексом")
```

Отлично, теперь давайте напишем сам `GameApiService`. Через него контроллеры будут обращаться к игровому фасаду. 

Например, при продаже предмета этот сервис проверит запрос, вызовет метод фасада для продажи предмета и вернет результат вместе с обновленными данными героя.

Получим что-то вот такое:

```kotlin
// Пока один запрос меняет инвентарь и собирает ответ, другой не меняет предметы.
@Service
class GameApiService(private val game: GameFacade) {
    private val mapper = ApiMapper(game)
    @Synchronized
    fun classes(): List<HeroClassResponse> {
        return game.heroClasses.map(mapper::heroClass)
    }

    @Synchronized
    fun locations(): List<LocationResponse> {
        return game.locations.map(mapper::location)
    }

    @Synchronized
    fun tactics(): List<TacticResponse> {
        return game.tactics.map(mapper::tactic)
    }

    @Synchronized
    fun shop(): List<ItemResponse> {
        return game.showcase.map(mapper::item)
    }

    @Synchronized
    fun heroes(): List<HeroResponse> {
        return game.heroes.map { mapper.hero(it) }
    }

    @Synchronized
    fun create(q: CreateHeroRequest): HeroResponse {
        val created = game.createHero(q.name, q.heroClassCode)
        return mapper.hero(created)
    }

    @Synchronized
    fun hero(name: String): HeroResponse {
        return mapper.hero(game.getHero(name))
    }

    @Synchronized
    fun buy(name: String, q: PurchaseRequest): TradeResponse {
        val item = game.buy(name, q.itemCode)
        return mapper.toTradeResponse(item, -item.price, hero(name))
    }

    private fun checkInventory(name: String, q: InventoryRequest): labs.lab3.item.Item {
        val h = game.getHero(name)
        val index = q.inventoryIndex ?: throw InventoryIndex()
        if (index < 0 || index >= h.inventory.size) throw InventoryIndex()
        return h.inventory[index]
    }

    @Synchronized
    fun sell(name: String, q: InventoryRequest): TradeResponse {
        val item = checkInventory(name, q)
        val price = game.sell(name, q.inventoryIndex!!)
        return mapper.toTradeResponse(item, price, hero(name))
    }

    @Synchronized
    fun equip(name: String, q: InventoryRequest): EquipmentChangeResponse {
        checkInventory(name, q)
        val item = game.equip(name, q.inventoryIndex!!)
        return mapper.toEquipmentChangeResponse(item, hero(name))
    }

    @Synchronized
    fun explore(name: String, q: ExpeditionRequest): ExpeditionResultResponse {
        val report = game.explore(name, q.locationCode, q.tacticCode)
        return mapper.toExpeditionResultResponse(report, hero(name))
    }

    @Synchronized
    fun journal(name: String): List<ExpeditionResponse> {
        game.getHero(name)
        return game.getJournal(name).map(mapper::expedition)
    }
}
```

В целом наш сервис это просто прослойка над фасадом. С небольшой дополнительной логикой при продаже предмета из инвентаря.

Аннотация `@Service` позволяет Spring найти наш сервис. По умолчанию в контексте приложения будет один его экземпляр. При создании сервиса Spring сам передаст ему фасад через конструктор. Такой способ передавать объекту его зависимости называется [dependency injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html).

Методы сервиса помечены `@Synchronized`: пока один запрос меняет инвентарь и собирает ответ, другой не меняет предметы. Пропущенный `inventoryIndex` имеет тип `Int?`. Если он равен `null`, `checkInventory` не подставляет ноль, а выбрасывает `InventoryIndex`. До сервиса тот же случай отсечет `@NotNull`, и клиент получит `VALIDATION_ERROR` с полем `inventoryIndex`. После успешной проверки в продаже и экипировке индекс уже есть, поэтому читаем его через `!!`.

Хорошо, сервис написан, переходим к контроллерам, которые будут принимать запросы клиентов.

## Пишем HTTP-контроллеры

Разделим запросы между тремя контроллерами. Первый возвращает игровой каталог, второй отвечает за героев, третий — за игровые действия.

### Игровой каталог

Из каталога клиент узнает, какие классы героев, локации и тактики доступны игроку и что можно купить в магазине.

Создадим `CatalogController` в пакете `labs.lab6.controller`. В этом же пакете позже разместим два остальных контроллера. Файл — `src/main/kotlin/labs/lab6/controller/CatalogController.kt`.

```kotlin
package labs.lab6.controller

import io.swagger.v3.oas.annotations.Operation
import io.swagger.v3.oas.annotations.media.Content
import io.swagger.v3.oas.annotations.media.Schema
import io.swagger.v3.oas.annotations.responses.ApiResponse
import io.swagger.v3.oas.annotations.tags.Tag
import labs.lab6.ApiError
import labs.lab6.GameApiService
import labs.lab6.HeroClassResponse
import labs.lab6.ItemResponse
import labs.lab6.LocationResponse
import labs.lab6.TacticResponse
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController

@RestController
@RequestMapping("/api/v1")
@Tag(name = "Игровой каталог", description = "Классы героев, локации, тактики и товары в магазине")
@ApiResponse(
    responseCode = "500",
    description = "Внутренняя ошибка сервера",
    content = [Content(schema = Schema(implementation = ApiError::class))],
)
class CatalogController(private val game: GameApiService) {

    @GetMapping("/hero-classes")
    @Operation(summary = "Классы героев и стартовое снаряжение")
    @ApiResponse(responseCode = "200", description = "Список классов", useReturnTypeSchema = true)
    fun getHeroClasses(): List<HeroClassResponse> {
        return game.classes()
    }

    @GetMapping("/locations")
    @Operation(summary = "Локации и рекомендуемые уровни")
    @ApiResponse(responseCode = "200", description = "Список локаций", useReturnTypeSchema = true)
    fun getLocations(): List<LocationResponse> {
        return game.locations()
    }

    @GetMapping("/tactics")
    @Operation(summary = "Тактики боя")
    @ApiResponse(responseCode = "200", description = "Список тактик", useReturnTypeSchema = true)
    fun getTactics(): List<TacticResponse> {
        return game.tactics()
    }

    @GetMapping("/shop/items")
    @Operation(summary = "Ассортимент магазина")
    @ApiResponse(responseCode = "200", description = "Товары в магазине", useReturnTypeSchema = true)
    fun getShop(): List<ItemResponse> {
        return game.shop()
    }

}
```

Аннотация `@RestController` над этим классом означает, что возвращаемое значение сериализуется в тело HTTP-ответа в виде JSON. Как раз то, что нам и надо!

Аннотация `@RequestMapping` задает общий префикс адресов класса, а `@GetMapping` и `@PostMapping` над методами — конкретные эндпоинты.
Заметим, что контроллер получает написанный нами `GameApiService` через конструктор. Вызывать этот конструктор будет сам Spring, через все тот же механизм dependency injection.

`@Tag`, `@Operation` и `@ApiResponse` попадут в описание OpenAPI. По ним Swagger UI соберет группу "Игровой каталог".

Хорошо, давайте перейдем к следующему контроллеру.

### Герои

Теперь добавим контроллер для создания и чтения героев, в целом все то же самое, только операции другие. Файл — `src/main/kotlin/labs/lab6/controller/HeroController.kt`.

```kotlin
package labs.lab6.controller

import io.swagger.v3.oas.annotations.Operation
import io.swagger.v3.oas.annotations.headers.Header
import io.swagger.v3.oas.annotations.media.Content
import io.swagger.v3.oas.annotations.media.Schema
import io.swagger.v3.oas.annotations.responses.ApiResponse
import io.swagger.v3.oas.annotations.tags.Tag
import jakarta.validation.Valid
import labs.lab6.ApiError
import labs.lab6.CreateHeroRequest
import labs.lab6.GameApiService
import labs.lab6.HeroResponse
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.PathVariable
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.RequestBody
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController
import org.springframework.web.util.UriComponentsBuilder

@RestController
@RequestMapping("/api/v1/heroes")
@Tag(name = "Герои")
@ApiResponse(
    responseCode = "500",
    description = "Внутренняя ошибка сервера",
    content = [Content(schema = Schema(implementation = ApiError::class))],
)
class HeroController(private val game: GameApiService) {

    @GetMapping
    @Operation(summary = "Список героев")
    @ApiResponse(responseCode = "200", description = "Список героев", useReturnTypeSchema = true)
    fun getHeroes(): List<HeroResponse> {
        return game.heroes()
    }

    @GetMapping("/{heroName}")
    @Operation(summary = "Герой, инвентарь, экипировка и достижения")
    @ApiResponse(responseCode = "200", description = "Данные героя", useReturnTypeSchema = true)
    @ApiResponse(
        responseCode = "404",
        description = "Герой не найден",
        content = [Content(schema = Schema(implementation = ApiError::class))],
    )
    fun getHero(@PathVariable heroName: String): HeroResponse {
        return game.hero(heroName)
    }

    @PostMapping
    @Operation(
        summary = "Создать героя",
        description = "Имя уникально, регистр учитывается. Пробелы не обрезаются автоматически.",
    )
    @ApiResponse(
        responseCode = "201",
        description = "Герой создан",
        useReturnTypeSchema = true,
        headers = [Header(name = "Location", description = "Адрес созданного героя", schema = Schema(type = "string"))],
    )
    @ApiResponse(
        responseCode = "400",
        description = "Некорректный запрос или неизвестный класс героя",
        content = [Content(schema = Schema(implementation = ApiError::class))],
    )
    @ApiResponse(
        responseCode = "409",
        description = "HERO_NAME_TAKEN — имя уже занято",
        content = [Content(schema = Schema(implementation = ApiError::class))],
    )
    fun createHero(@Valid @RequestBody request: CreateHeroRequest): ResponseEntity<HeroResponse> {
        val hero = game.create(request)
        val location = UriComponentsBuilder.fromPath("/api/v1/heroes/{name}")
            .buildAndExpand(hero.name)
            .encode()
            .toUri()
        return ResponseEntity.created(location).body(hero)
    }

}
```

В пути `/api/v1/heroes/{heroName}` часть `{heroName}` — это переменная пути.
Например, при запросе `GET /api/v1/heroes/Arthur` Spring передаст строку `Arthur` в аргумент метода `heroName`, помеченный аннотацией `@PathVariable`.
Подробнее о переменных пути можно почитать [в документации Spring](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html#mvc-ann-requestmapping-uri-templates).

По аннотации `@RequestBody` Spring прочитает JSON из тела запроса и передаст в метод готовый DTO. Аннотация `@Valid` включит проверку его полей до вызова метода. Незнакомые поля JSON при этом игнорируются.

В `@ApiResponse` над методом создания героя описываем статус `201` и заголовок `Location`. Для ответа `409` указываем причину конфликта и тип тела `ApiError`. Эти аннотации нужны Swagger UI.

При создании героя возвращаем `ResponseEntity`, потому что нам нужно явно установить код ответа `201` и заголовок `Location`.
Адрес созданного героя строим через `UriComponentsBuilder`, чтобы кириллица и пробелы кодировались как `%20`, а не как `+`.

Для остальных ручек `ResponseEntity` не нужен, Spring сам преобразует возвращаемый объект в ответ с телом JSON и кодом 200.

Хорошо, теперь остался контроллер с непосредственно действиями в рамках нашей игры.

### Игровые действия

В последнем контроллере соберем ручки, связанные с покупкой и продажей предметов, сменой экипировки и походами в экспедицию.

В целом, опять же, общая структура похожая, но класс новый. Файл — `src/main/kotlin/labs/lab6/controller/GameplayController.kt`.

```kotlin
package labs.lab6.controller

import io.swagger.v3.oas.annotations.Operation
import io.swagger.v3.oas.annotations.media.Content
import io.swagger.v3.oas.annotations.media.Schema
import io.swagger.v3.oas.annotations.responses.ApiResponse
import io.swagger.v3.oas.annotations.tags.Tag
import jakarta.validation.Valid
import labs.lab6.ApiError
import labs.lab6.EquipmentChangeResponse
import labs.lab6.ExpeditionRequest
import labs.lab6.ExpeditionResponse
import labs.lab6.ExpeditionResultResponse
import labs.lab6.GameApiService
import labs.lab6.InventoryRequest
import labs.lab6.PurchaseRequest
import labs.lab6.TradeResponse
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.PathVariable
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.RequestBody
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController

@RestController
@RequestMapping("/api/v1/heroes/{heroName}")
@Tag(name = "Игра", description = "Действия выполняются сразу и возвращают результат вместе с обновленным героем")
@ApiResponse(
    responseCode = "500",
    description = "Внутренняя ошибка сервера",
    content = [Content(schema = Schema(implementation = ApiError::class))],
)
@ApiResponse(
    responseCode = "404",
    description = "Герой не найден",
    content = [Content(schema = Schema(implementation = ApiError::class))],
)
class GameplayController(private val game: GameApiService) {

    @PostMapping("/purchases")
    @Operation(summary = "Купить предмет", description = "Повторный запрос означает еще одну покупку.")
    @ApiResponse(responseCode = "200", description = "Предмет куплен", useReturnTypeSchema = true)
    @ApiResponse(
        responseCode = "409",
        description = "INSUFFICIENT_GOLD — недостаточно золота",
        content = [Content(schema = Schema(implementation = ApiError::class))],
    )
    fun buy(@PathVariable heroName: String, @Valid @RequestBody request: PurchaseRequest): TradeResponse {
        return game.buy(heroName, request)
    }

    @PostMapping("/sales")
    @Operation(summary = "Продать предмет из инвентаря")
    @ApiResponse(responseCode = "200", description = "Предмет продан", useReturnTypeSchema = true)
    @ApiResponse(
        responseCode = "400",
        description = "Некорректный запрос или индекс предмета",
        content = [Content(schema = Schema(implementation = ApiError::class))],
    )
    fun sell(@PathVariable heroName: String, @Valid @RequestBody request: InventoryRequest): TradeResponse {
        return game.sell(heroName, request)
    }

    @PostMapping("/equipment-changes")
    @Operation(summary = "Экипировать предмет", description = "Прежний предмет возвращается в инвентарь.")
    @ApiResponse(responseCode = "200", description = "Предмет экипирован", useReturnTypeSchema = true)
    fun equip(
        @PathVariable heroName: String,
        @Valid @RequestBody request: InventoryRequest,
    ): EquipmentChangeResponse {
        return game.equip(heroName, request)
    }

    @PostMapping("/expeditions")
    @Operation(
        summary = "Провести экспедицию",
        description = "Бой рассчитывается целиком. Поражение — успешный ответ с outcome=defeat.",
    )
    @ApiResponse(responseCode = "200", description = "Экспедиция завершена", useReturnTypeSchema = true)
    fun explore(
        @PathVariable heroName: String,
        @Valid @RequestBody request: ExpeditionRequest,
    ): ExpeditionResultResponse {
        return game.explore(heroName, request)
    }

    @GetMapping("/expeditions")
    @Operation(
        summary = "Журнал экспедиций",
        description = "От старых записей к новым; очищается при перезапуске сервера.",
    )
    @ApiResponse(responseCode = "200", description = "Журнал экспедиций", useReturnTypeSchema = true)
    fun getJournal(@PathVariable heroName: String): List<ExpeditionResponse> {
        return game.journal(heroName)
    }

}
```

У всех методов имя героя приходит из общего пути `/api/v1/heroes/{heroName}`. Контроллер передает его в `GameApiService` вместе с данными запроса.

Хорошо, контроллеры написаны, но вот логики обработки ошибок для нашего HTTP API у нас пока нет. Давайте исправлять.

## Обрабатываем ошибки в одном месте

Не будем писать одинаковые `try/catch` в каждом контроллере. Добавим `@RestControllerAdvice` — общий обработчик исключений для HTTP-слоя.

Создадим `src/main/kotlin/labs/lab6/error/ApiExceptionHandler.kt`:

```kotlin
package labs.lab6.error

import jakarta.servlet.http.HttpServletRequest
import labs.lab3.core.HeroNameTakenException
import labs.lab3.core.HeroNotFoundException
import labs.lab3.core.InsufficientGoldException
import labs.lab3.core.UnknownCodeException
import labs.lab6.ApiError
import labs.lab6.FieldError
import labs.lab6.InventoryIndex
import org.slf4j.LoggerFactory
import org.springframework.http.HttpStatus
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.MethodArgumentNotValidException
import org.springframework.web.bind.annotation.ExceptionHandler
import org.springframework.web.bind.annotation.RestControllerAdvice

@RestControllerAdvice
class ApiExceptionHandler {

    @ExceptionHandler(HeroNotFoundException::class)
    fun heroNotFound(error: HeroNotFoundException): ResponseEntity<ApiError> {
        return response(HttpStatus.NOT_FOUND, "HERO_NOT_FOUND", error.message)
    }

    @ExceptionHandler(HeroNameTakenException::class)
    fun heroExists(error: HeroNameTakenException): ResponseEntity<ApiError> {
        return response(HttpStatus.CONFLICT, "HERO_NAME_TAKEN", error.message)
    }

    @ExceptionHandler(InsufficientGoldException::class)
    fun insufficientGold(error: InsufficientGoldException): ResponseEntity<ApiError> {
        return response(HttpStatus.CONFLICT, "INSUFFICIENT_GOLD", error.message)
    }

    @ExceptionHandler(UnknownCodeException::class)
    fun unknownCode(error: UnknownCodeException): ResponseEntity<ApiError> {
        return response(HttpStatus.BAD_REQUEST, "UNKNOWN_CODE", error.message)
    }

    @ExceptionHandler(InventoryIndex::class)
    fun inventoryIndex(error: InventoryIndex): ResponseEntity<ApiError> {
        return response(HttpStatus.BAD_REQUEST, "INVALID_INVENTORY_INDEX", error.message)
    }

    @ExceptionHandler(MethodArgumentNotValidException::class)
    fun validation(error: MethodArgumentNotValidException): ResponseEntity<ApiError> {
        val fields = error.bindingResult.fieldErrors.map { field ->
            FieldError(field.field, field.defaultMessage ?: "")
        }
        return ResponseEntity.badRequest().body(ApiError("VALIDATION_ERROR", "Проверьте поля запроса", fields))
    }

    @ExceptionHandler(RuntimeException::class)
    fun unexpected(error: RuntimeException, request: HttpServletRequest): ResponseEntity<ApiError> {
        log.error("Ошибка обработки {} {}", request.method, request.requestURI, error)
        return response(HttpStatus.INTERNAL_SERVER_ERROR, "INTERNAL_ERROR", "Не удалось выполнить запрос")
    }

    private fun response(status: HttpStatus, code: String, message: String?): ResponseEntity<ApiError> {
        return ResponseEntity.status(status).body(ApiError(code, message ?: code, emptyList()))
    }

    companion object {
        private val log = LoggerFactory.getLogger(ApiExceptionHandler::class.java)
    }

}
```

В `@ExceptionHandler` мы указываем тип ошибки и возвращаем соответствующий `ResponseEntity<ApiError>`.
Для ошибок валидации отдельная логика, там мы собираем ошибки полей, делаем это тоже с помощью инструментов, которые нам дает Spring.
Пустое имя из пробелов попадет сюда как `VALIDATION_ERROR`, а в `fields` будет элемент с полем `name`.

Если в игровом коде возникнет непредвиденное исключение типа `RuntimeException`, его обработает метод `unexpected`.
Он записывает стактрейс ошибки в логи сервера, а клиент получает короткий код `INTERNAL_ERROR` и понимает, что что-то на сервере не так. Стактрейс в JSON не кладем.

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

Создадим `ApiApplication`, точку входа для запуска сервера. Консольная игра по-прежнему запускается из `labs.lab3`, этот класс ее не заменяет. Файл — `src/main/kotlin/labs/lab6/ApiApplication.kt`.

```kotlin
package labs.lab6

import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.runApplication

@SpringBootApplication
class ApiApplication {
    companion object {
        @JvmStatic
        fun main(args: Array<String>) {
            runApplication<ApiApplication>(*args)
        }
    }
}
```

Spring начинает поиск компонентов с пакета `labs.lab6`, где лежит `ApiApplication`. Игровые классы из `lab3` подключим через конфигурацию ниже.

### Общие компоненты

В `ApiConfiguration` подключим игровой фасад как Spring-компонент, а также настроим OpenAPI. Файл — `src/main/kotlin/labs/lab6/ApiConfiguration.kt`.

```kotlin
package labs.lab6

import io.swagger.v3.oas.models.OpenAPI
import io.swagger.v3.oas.models.info.Info
import io.swagger.v3.oas.models.servers.Server
import labs.lab3.game.GameFacade
import org.springframework.beans.factory.annotation.Value
import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration
import java.nio.file.Path

@Configuration
class ApiConfiguration {

    @Bean
    fun gameFacade(@Value("\${game.save-file}") saveFile: String): GameFacade {
        return GameFacade(Path.of(saveFile))
    }

    @Bean
    fun gameOpenApi(): OpenAPI {
        return OpenAPI()
            .info(
                Info().title("API игры").version("1.0.0")
                    .description("Герои, экспедиции, магазин и экипировка. Журнал хранится до перезапуска сервера.")
            )
            .servers(listOf(Server().url("/")))
    }

}
```

В `ApiConfiguration` создадим фасад через `@Bean`. Путь к сохранению будет читаться из настройки `game.save-file` нашего приложения.
Теперь фасад будет попадать в остальные наши компоненты с помощью механизмов Spring, нам не надо будет прокидывать его вручную.

Настройка `OpenAPI` задает название нашего API, версию контракта и относительный адрес сервера `/`.
springdoc-openapi соберет остальное описание по контроллерам и DTO и опубликует его на `/openapi`.

Дальше давайте пропишем настройки нашего сервера.

### Настройки сервера

При запуске Spring Boot читает настройки из ресурсов приложения. Укажем, где запустить сервер, куда сохранять героев и по какому адресу открыть Swagger UI. Для этого создадим файл `src/main/resources/application.properties`:

```properties
server.port=${PORT:8080}
server.address=localhost
game.save-file=${GAME_SAVE_FILE:saves/api-heroes.json}
spring.jackson.deserialization.fail-on-unknown-properties=false
springdoc.api-docs.path=/openapi
springdoc.swagger-ui.path=/docs
springdoc.swagger-ui.try-it-out-enabled=true
springdoc.swagger-ui.disable-swagger-default-url=true
springdoc.swagger-ui.validator-url=
springdoc.override-with-generic-response=false
springdoc.default-produces-media-type=application/json
```

Что эти настройки дают нам при запуске? Благодаря `server.address` сервер слушает `localhost`, то есть ваш же компьютер.
`server.port` по умолчанию равен `8080`. Если задать переменную окружения `PORT`, возьмется она.

`game.save-file` по умолчанию указывает на `saves/api-heroes.json`. Через переменную окружения `GAME_SAVE_FILE` можно указать другой путь. Относительный путь отсчитывается от рабочей директории процесса.
У API отдельное сохранение, поэтому игра через HTTP API не перезаписывает сохранения, которые создаются при игре через терминал.

`spring.jackson.deserialization.fail-on-unknown-properties` оставляет незнакомые поля JSON без ошибки. Если при создании героя передать `gold`, герой все равно получит обычное стартовое золото.

Настройки `springdoc.*` задают адреса описания API и Swagger UI: контракт JSON на `/openapi`, страница Swagger UI на `/docs`. Благодаря `try-it-out-enabled` форму запроса в Swagger UI можно заполнять сразу после открытия операции.

Супер, мы на финишной прямой, давайте запустим наш сервер и проверим, все ли с ним хорошо!

## Запускаем сервер и проверяем руками

Теперь запустим наш сервер и пройдем небольшой сценарий от лица игрока. Создадим героя, купим ему снаряжение и отправимся в экспедицию.

Все команды ниже выполняются из каталога проекта, где лежит `pom.xml`. Для запуска сервера выполним:

```bash
mvn spring-boot:run -Dspring-boot.run.mainClass=labs.lab6.ApiApplication
```

Когда сервер запустится, в логе появятся сообщения `Tomcat started on port 8080` и `Started ApiApplication`.

По умолчанию сервер будет доступен по адресу `http://localhost:8080`. Имя `localhost` обозначает ваш же компьютер. Для другого порта можно перед запуском задать переменную окружения `PORT`.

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

Напишем три интеграционных теста, которые отправляют запросы запущенному серверу.

1. **Чтение созданного ресурса.** Отправим `POST /api/v1/heroes` с именем на кириллице и получим `201 Created`.
   Возьмем адрес героя из заголовка `Location` и выполним по нему `GET`. Проверим статус `200` и JSON героя.
2. **Ошибка одного запроса.** Отправим имя героя, состоящее только из пробелов. Ожидаем статус `400`.
3. **Продажа по неверному индексу.** Купим один предмет и попробуем продать предмет с индексом 1. Проверим `400 INVALID_INVENTORY_INDEX`, затем прочитаем героя и убедимся, что покупка осталась в инвентаре.

Создадим файл `src/test/kotlin/labs/lab6/GameApiTest.kt`:

```kotlin
package labs.lab6

import com.fasterxml.jackson.databind.JsonNode
import java.net.URI
import java.nio.file.Path
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertNotNull
import org.junit.jupiter.api.Assertions.assertTrue
import org.junit.jupiter.api.DisplayName
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.io.TempDir
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.boot.test.context.SpringBootTest
import org.springframework.boot.test.web.client.TestRestTemplate
import org.springframework.http.HttpHeaders
import org.springframework.test.context.DynamicPropertyRegistry
import org.springframework.test.context.DynamicPropertySource

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@DisplayName("HTTP API игры: настоящий сервер и временное сохранение")
class GameApiTest {

    @Autowired
    lateinit var http: TestRestTemplate

    @Test
    @DisplayName("Созданного героя можно прочитать по адресу из Location")
    fun readsCreatedHeroByLocation() {
        // Arrange — создаем героя и получаем его адрес
        val name = "Маг Артур"
        val created = http.postForEntity(
            "/api/v1/heroes",
            mapOf("name" to name, "heroClassCode" to "mage"),
            JsonNode::class.java,
        )
        assertEquals(201, created.statusCode.value())
        val location = created.headers.getFirst(HttpHeaders.LOCATION)
        assertNotNull(location)
        assertTrue("%20" in location!!)

        // Act — запрашиваем героя по адресу из Location
        val found = http.getForEntity(URI.create(http.rootUri).resolve(location), JsonNode::class.java)

        // Assert
        assertEquals(200, found.statusCode.value())
        assertEquals(name, found.body!!.path("name").asText())
        assertEquals(created.body, found.body)
    }

    @Test
    @DisplayName("При пустом имени клиент получает статус 400 и причину ошибки")
    fun rejectsBlankName() {
        // Arrange
        val request = mapOf("name" to " ", "heroClassCode" to "mage")

        // Act
        val response = http.postForEntity("/api/v1/heroes", request, JsonNode::class.java)

        // Assert
        assertEquals(400, response.statusCode.value())
        assertEquals("VALIDATION_ERROR", response.body!!.path("code").asText())
        assertEquals("name", response.body!!.path("fields").path(0).path("field").asText())
    }

    @Test
    @DisplayName("Продажа по неверному индексу сохраняет предмет")
    fun rejectsMissingInventoryItem() {
        // Arrange — создаем героя и покупаем кольчугу
        val name = "Merlin"
        val path = "/api/v1/heroes/$name"
        val created = http.postForEntity(
            "/api/v1/heroes",
            mapOf("name" to name, "heroClassCode" to "mage"),
            JsonNode::class.java,
        )
        assertEquals(201, created.statusCode.value())

        val bought = http.postForEntity("$path/purchases", mapOf("itemCode" to "chainmail"), JsonNode::class.java)
        assertEquals(200, bought.statusCode.value())

        // Act — пытаемся продать предмет по индексу 1
        val sale = http.postForEntity(
            "$path/sales",
            mapOf("inventoryIndex" to 1),
            JsonNode::class.java,
        )

        // Assert
        assertEquals(400, sale.statusCode.value())
        assertEquals("INVALID_INVENTORY_INDEX", sale.body!!.path("code").asText())

        val current = http.getForEntity(path, JsonNode::class.java)
        assertEquals(200, current.statusCode.value())
        assertEquals(bought.body!!.path("hero"), current.body)
    }

    companion object {
        @TempDir
        @JvmField
        var directory: Path? = null

        @DynamicPropertySource
        @JvmStatic
        fun properties(registry: DynamicPropertyRegistry) {
            registry.add("game.save-file") { directory!!.resolve("heroes.json").toString() }
        }
    }

}
```

В первом тесте обратите внимание на второй запрос. Сервер сам указал путь к созданному герою в заголовке `Location`. Метод `resolve` объединяет этот путь с адресом тестового сервера. В заголовке должен быть `%20` на месте пробела в имени "Маг Артур". Если сервер ошибется при кодировании пробела или кириллицы, тест обнаружит это при попытке прочитать героя.

Во втором тесте имя из одного пробела проходит разбор JSON, но нарушает правило валидации имени. `postForEntity` возвращает ответ сервера и при статусе `400`. Поэтому в одном тесте мы можем проверить и статус, и код `VALIDATION_ERROR`, и поле `name`.

В третьем тесте единственный предмет лежит под индексом 0. После отказа в продаже по индексу 1 снова запрашиваем героя и сравниваем его с ответом на покупку. Так тест проверяет и ошибку, и сохранность игрового состояния.

Как эти запросы попадают на наш сервер? `@SpringBootTest` с параметром `RANDOM_PORT` запускает приложение на свободном порту. Spring подставляет адрес сервера в `TestRestTemplate`. Запрос проходит через настоящий контроллер, а результат возвращается клиенту в виде JSON. Как и в пятой лабораторной, для файлов используем `@TempDir`. Здесь временный каталог общий для тестового класса, а через `@DynamicPropertySource` мы указываем приложению, где сохранить тестовых героев.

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
