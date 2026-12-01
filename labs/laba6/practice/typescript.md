# Лаба 6 — практика на TypeScript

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

Использовать мы для этого будем Express, а описание API и маршруты соберет tsoa по декораторам контроллеров. Документировать и удобно тестировать наш API будем с помощью OpenAPI и Swagger UI.

Но сначала, по традиции, учтем неучтенное в предыдущих лабораторных работах, после чего спроектируем контракт нашего API, после этого напишем уже
полноценный HTTP-слой.

Код игры остается в `labs/lab3`, двигать ничего не нужно. Новую точку входа и классы API разместим в `labs/lab6`.

Новые и измененные классы ниже приведены целиком. Все пути указаны от папки проекта, в которой лежит `package.json`. Например, точка входа будет в файле `labs/lab6/server.ts`.

## Подготовка

Давайте в первую очередь чуть поправим то, как наш код выбрасывает исключения.

В консоли было достаточно показать игроку сообщение об ошибке. Теперь тот же ответ получит браузер. Если имя героя уже занято, он может предложить другое имя, а если не хватает золота — вернуть игрока в лавку.

Чтобы отличить один случай от другого, добавим в игру отдельные типы исключений. Тогда текст сообщения можно будет поменять, не затронув обработку ошибки.

### Улучшение исключений

В `labs/lab3/core/game-errors.ts` добавим три класса для ошибок игры. Начнем со случая, когда игрок пытается выбрать героя, которого нет в сохранениях.

```typescript
export class HeroNotFoundError extends Error {}
```

При создании героя возможна обратная ситуация — имя уже занято. Для нее заведем второе исключение:

```typescript
export class HeroNameTakenError extends Error {}
```

Третье исключение пригодится, когда герою не хватает золота на покупку:

```typescript
export class InsufficientGoldError extends Error {}
```

Все три исключения наследуются от `Error`. Поэтому существующие обработчики консоли продолжат их перехватывать. Эти ошибки могут возникнуть и при игре через консоль, так что HTTP-статус назначим позже, в обработчике ошибок API.

Супер, исключения добавили, теперь давайте их прокидывать.

Заменим ошибки в `GameFacade.getHero` и `GameFacade.createHero`. Заодно при неизвестном коде тактики вернем тот же тип ошибки, что и при неизвестном коде класса. В `labs/lab3/game/game-facade.ts` получится что-то такое:

```typescript
import {HeroNotFoundError, HeroNameTakenError} from "../core/game-errors";
import {UnknownCodeError} from "../core/unknown-code-error";
import {Merchant} from "../camp/merchant";
import {Hero} from "../hero/hero";
import {HeroClass} from "../hero/hero-class";
import {Item} from "../item/item";
import {Forest} from "../world/forest";
import {Crypt} from "../world/crypt";
import {DragonLair} from "../world/dragon-lair";
import {HauntedManor} from "../world/haunted-manor";
import {LocationRegistry} from "../world/location-registry";
import {Tactic} from "../tactic/tactic";
import {BalancedTactic} from "../tactic/balanced-tactic";
import {AggressiveTactic} from "../tactic/aggressive-tactic";
import {CautiousTactic} from "../tactic/cautious-tactic";
import {GameEventPublisher} from "../event/game-event-publisher";
import {AchievementTracker} from "../progress/achievement-tracker";
import {ExpeditionJournal} from "../progress/expedition-journal";
import {FileHeroRepository} from "../storage/file-hero-repository";
import {CachingHeroRepository} from "../storage/caching-hero-repository";
import {
    createDefaultCatalog,
    IRON_SWORD,
    ELVEN_BOW,
    EMBER_STAFF,
    CHAINMAIL,
    PLATE_ARMOR
} from "../item/default-catalog";
export class GameFacade {
    private readonly catalog = createDefaultCatalog();
    private readonly registry = new LocationRegistry([
        new Forest(this.catalog), new HauntedManor(this.catalog), new Crypt(this.catalog),
        new DragonLair(this.catalog)
    ]);
    readonly tactics: readonly Tactic[] =
        [ new BalancedTactic(), new AggressiveTactic(), new CautiousTactic() ];
    private readonly merchant =
        new Merchant(this.catalog, [ IRON_SWORD, ELVEN_BOW, EMBER_STAFF, CHAINMAIL, PLATE_ARMOR ]);
    private readonly repository: CachingHeroRepository;
    private readonly events = new GameEventPublisher();
    private readonly journal = new ExpeditionJournal();
    constructor(saveFile: string) {
        this.repository = new CachingHeroRepository(new FileHeroRepository(saveFile, this.catalog));
        const achievements = new AchievementTracker();
        this.events.subscribe("victory", achievements);
        this.events.subscribe("level-up", achievements);
        this.events.subscribe("victory", this.journal);
        this.events.subscribe("defeat", this.journal);
    }
    get heroClasses() {
        return HeroClass.values;
    }
    getStarterKit(code: string): readonly Item[] {
        const kit = HeroClass.byCode(code).getStarterKit(this.catalog);
        return [ kit.createWeapon(), kit.createArmor() ];
    }
    get locations() {
        return this.registry.all;
    }
    getLocation(code: string) {
        return this.registry.get(code);
    }
    getTactic(code: string): Tactic {
        const tactic = this.tactics.find(t => t.code === code);
        if (!tactic)
            throw new UnknownCodeError("Тактика", code);
        return tactic;
    }
    get showcase() {
        return this.merchant.showcase;
    }
    getSellPrice(item: Item) {
        return this.merchant.getSellPrice(item);
    }
    get heroes() {
        return this.repository.findAll();
    }
    getHero(name: string): Hero {
        const hero = this.repository.findByName(name);
        if (!hero)
            throw new HeroNotFoundError("Героя с именем " + name + " нет");
        return hero;
    }
    createHero(name: string, code: string): Hero {
        if (this.repository.findByName(name))
            throw new HeroNameTakenError("Герой с именем " + name + " уже есть");
        const heroClass = HeroClass.byCode(code);
        const hero = new Hero.Builder()
                         .setName(name)
                         .setHeroClass(heroClass)
                         .setStarterKit(heroClass.getStarterKit(this.catalog))
                         .build();
        this.repository.save(hero);
        return hero;
    }
    explore(name: string, locationCode: string, tacticCode: string) {
        const hero = this.getHero(name);
        const expedition =
            this.getLocation(locationCode).explore(hero, undefined, this.getTactic(tacticCode));
        this.events.publish({type : expedition.battle.outcome, hero, expedition});
        if (expedition.rewards.levelsGained > 0)
            this.events.publish({type : "level-up", hero, expedition});
        this.repository.save(hero);
        return expedition;
    }
    equip(name: string, index: number): Item {
        const hero = this.getHero(name), item = hero.inventory[index];
        hero.equip(item);
        this.repository.save(hero);
        return item;
    }
    buy(name: string, code: string): Item {
        const hero = this.getHero(name), item = this.merchant.buy(hero, code);
        this.repository.save(hero);
        return item;
    }
    sell(name: string, index: number): number {
        const hero = this.getHero(name), price = this.merchant.sell(hero, hero.inventory[index]);
        this.repository.save(hero);
        return price;
    }
    getJournal(name: string) {
        return this.journal.getEntries(name);
    }
}
```

Так, хорошо, теперь исключение о нехватке золота.

В `Hero.spendGold` используем ошибку нехватки золота. Проверка при этом не меняется. Еще вынесем прибавку к урону за уровень: она понадобится и при ударе, и когда игрок захочет посмотреть характеристики героя.

Полностью это изменение выглядит так в `labs/lab3/hero/hero.ts`:

```typescript
import {InsufficientGoldError} from "../core/game-errors";
import {Damage} from "../defense/damage";
import {DamageHandler} from "../defense/damage-handler";
import {Achievement} from "../progress/achievement";
import {Combatant} from "../combat/combatant";
import {Hit} from "../combat/hit";
import {Armor} from "../item/armor";
import {Item} from "../item/item";
import {Weapon} from "../item/weapon";
import {StarterKitFactory} from "../kit/starter-kit-factory";
import {HeroClass} from "./hero-class";

const MAX_NAME_LENGTH = 20;
const STARTING_GOLD = 50;
const HEALTH_PER_LEVEL = 15;
const DAMAGE_PER_LEVEL = 3;
const EXPERIENCE_PER_LEVEL = 100;

// значения, которые строитель передает в конструктор героя
interface HeroParameters {
    readonly name: string;
    readonly heroClass: HeroClass;
    readonly weapon: Weapon;
    readonly armor: Armor;
    readonly level: number;
    readonly gold: number;
    readonly experience: number;
    readonly inventory: readonly Item[];
    readonly achievements: readonly Achievement[];
}

export class Hero implements Combatant {

    // внутренний класс билдер - чтобы удобно и безопасно создавать героев
    static readonly Builder = class {

        private name: string|undefined;
        private heroClass: HeroClass|undefined;
        private weapon: Weapon|undefined;
        private armor: Armor|undefined;
        // необязательные поля сразу получают значения по умолчанию
        private level = 1;
        private gold = STARTING_GOLD;
        private experience = 0;
        private inventory: readonly Item[] = [];
        private achievements: readonly Achievement[] = [];
        setExperience(experience: number): this {
            this.experience = experience;
            return this;
        }
        setInventory(inventory: readonly Item[]): this {
            this.inventory = [...inventory ];
            return this;
        }
        setAchievements(achievements: readonly Achievement[]): this {
            this.achievements = [...achievements ];
            return this;
        }

        setName(name: string): this {
            this.name = name;
            return this;
        }

        setHeroClass(heroClass: HeroClass): this {
            this.heroClass = heroClass;
            return this;
        }

        setWeapon(weapon: Weapon): this {
            this.weapon = weapon;
            return this;
        }

        setArmor(armor: Armor): this {
            this.armor = armor;
            return this;
        }

        // берет оружие и броню из стартового набора
        setStarterKit(starterKit: StarterKitFactory): this {
            this.weapon = starterKit.createWeapon();
            this.armor = starterKit.createArmor();
            return this;
        }

        setLevel(level: number): this {
            this.level = level;
            return this;
        }

        setGold(gold: number): this {
            this.gold = gold;
            return this;
        }

        // перед созданием героя проверяем, что все обязательные поля заполнены корректно
        build(): Hero {
            if (this.name === undefined || this.name.trim() === "") {
                throw new Error("У героя должно быть имя");
            }
            if (this.name.length > MAX_NAME_LENGTH) {
                throw new Error(`Имя героя не может быть длиннее ${MAX_NAME_LENGTH} символов`);
            }
            if (this.heroClass === undefined) {
                throw new Error("Не выбран класс героя");
            }
            if (this.weapon === undefined || this.armor === undefined) {
                throw new Error("Герою нужны оружие и броня");
            }
            if (this.level < 1) {
                throw new Error("Уровень героя не может быть меньше 1");
            }
            if (this.gold < 0) {
                throw new Error("Золота не может быть меньше нуля");
            }

            if (this.experience < 0)
                throw new Error("Опыт не может быть отрицательным");
            return new Hero({
                name : this.name,
                heroClass : this.heroClass,
                weapon : this.weapon,
                armor : this.armor,
                level : this.level,
                gold : this.gold,
                experience : this.experience,
                inventory : this.inventory,
                achievements : this.achievements,
            });
        }
    };

    readonly name: string;
    readonly heroClass: HeroClass;
    private currentLevel: number;
    private currentExperience = 0;
    private currentGold: number;
    private currentHealth = 0;
    private defense!: DamageHandler;
    private readonly achievementList: Achievement[];
    private currentWeapon: Weapon;
    private currentArmor: Armor;
    private readonly inventoryList: Item[] = [];

    // конструктор приватный: создать героя можно только через строителя
    private constructor(parameters: HeroParameters) {
        this.name = parameters.name;
        this.heroClass = parameters.heroClass;
        this.currentLevel = parameters.level;
        this.currentGold = parameters.gold;
        this.currentWeapon = parameters.weapon;
        this.currentArmor = parameters.armor;
        this.currentExperience = parameters.experience;
        this.inventoryList.push(...parameters.inventory);
        this.achievementList = [...new Set(parameters.achievements) ];
        this.rest();
    }

    // свойства только для чтения: снаружи их можно прочитать, а поменять может только сам герой

    get code(): string {
        return this.heroClass.code;
    }

    get levelDamageBonus(): number { return (this.level - 1) * DAMAGE_PER_LEVEL; }

    get health(): number {
        return this.currentHealth;
    }

    get maxHealth(): number {
        return this.heroClass.baseHealth + (this.currentLevel - 1) * HEALTH_PER_LEVEL;
    }

    get level(): number {
        return this.currentLevel;
    }

    get experience(): number {
        return this.currentExperience;
    }

    get experienceToNextLevel(): number {
        return this.currentLevel * EXPERIENCE_PER_LEVEL;
    }

    get gold(): number {
        return this.currentGold;
    }

    get weapon(): Weapon {
        return this.currentWeapon;
    }

    get armor(): Armor {
        return this.currentArmor;
    }

    get inventory(): readonly Item[] {
        return [...this.inventoryList ];
    }

    rollDamage(): Hit {
        const hit = this.currentWeapon.rollDamage();
        return {damage : hit.damage + this.levelDamageBonus, critical : hit.critical};
    }

    receiveHit(amount: number): Damage {
        const damage = new Damage(amount);
        this.defense.handle(damage);
        this.currentHealth = Math.max(0, this.currentHealth - damage.amount);
        return damage;
    }

    isAlive(): boolean {
        return this.currentHealth > 0;
    }

    // поведение героя между экспедициями

    // перед каждой экспедицией герой успевает отдохнуть
    rest(): void {
        this.currentHealth = this.maxHealth;
        this.defense = this.heroClass.createDefense(this.armor, this.level);
    }

    // начисляет опыт, возвращает количество полученных уровней
    gainExperience(amount: number): number {
        this.currentExperience += amount;
        let levelsGained = 0;
        while (this.currentExperience >= this.experienceToNextLevel) {
            this.currentExperience -= this.experienceToNextLevel;
            this.currentLevel++;
            levelsGained++;
        }

        return levelsGained;
    }

    addGold(amount: number): void {
        this.currentGold += amount;
    }

    spendGold(amount: number): void {
        if (amount > this.currentGold) {
            throw new InsufficientGoldError(`Не хватает золота: нужно ${amount}, есть ${this.currentGold}`);
        }

        this.currentGold -= amount;
    }

    addItem(item: Item): void {
        this.inventoryList.push(item);
    }

    removeItem(item: Item): void {
        const index = this.inventoryList.indexOf(item);
        if (index < 0) {
            throw new Error(`В инвентаре нет предмета ${item.name}`);
        }

        this.inventoryList.splice(index, 1);
    }

    // экипирует предмет из инвентаря, снятый предмет возвращается в инвентарь
    equip(item: Item): void {
        if (item instanceof Weapon) {
            this.removeItem(item);
            this.inventoryList.push(this.currentWeapon);
            this.currentWeapon = item;
        } else if (item instanceof Armor) {
            this.removeItem(item);
            this.inventoryList.push(this.currentArmor);
            this.currentArmor = item;
            this.defense = this.heroClass.createDefense(this.armor, this.level);
        } else {
            throw new Error(`Предмет нельзя экипировать: ${item.name}`);
        }
    }
    get achievements(): readonly Achievement[] {
        return [...this.achievementList ];
    }
    unlock(achievement: Achievement): boolean {
        if (this.achievementList.includes(achievement))
            return false;
        this.achievementList.push(achievement);
        return true;
    }
}
```

### Защита героя на текущем уровне

Сколько у мага шансов уклониться от удара? На первом уровне — никаких, а с третьего — 10%. Игра уже учитывает это в бою. Теперь эти же числа понадобятся в интерфейсе, когда игрок откроет характеристики героя.

Откроем `labs/lab3/hero/hero-class.ts`. Вынесем расчет из `createDefense` в методы `evasion` и `barrier`. Целиком класс будет выглядеть так:

```typescript
import {Armor} from "../item/armor";
import {DamageHandler} from "../defense/damage-handler";
import {ArmorHandler} from "../defense/armor-handler";
import {BarrierHandler} from "../defense/barrier-handler";
import {EvasionHandler} from "../defense/evasion-handler";
import {UnknownCodeError} from "../core/unknown-code-error";
import {ItemCatalog} from "../item/item-catalog";
import {MageKitFactory} from "../kit/mage-kit-factory";
import {RangerKitFactory} from "../kit/ranger-kit-factory";
import {StarterKitFactory} from "../kit/starter-kit-factory";
import {WarriorKitFactory} from "../kit/warrior-kit-factory";

// перечисление (enum) в TypeScript не может хранить данные и методы, поэтому классы героя - это
// набор заранее созданных объектов, а создать новые снаружи нельзя: конструктор приватный
export class HeroClass {

    // стрелочная функция, которая создает фабрику стартового снаряжения
    static readonly WARRIOR =
        new HeroClass("warrior", "Воин", 120, catalog => new WarriorKitFactory(catalog));
    static readonly RANGER =
        new HeroClass("ranger", "Следопыт", 100, catalog => new RangerKitFactory(catalog));
    static readonly MAGE = new HeroClass("mage", "Маг", 85, catalog => new MageKitFactory(catalog));

    // все классы героя по порядку
    static readonly values: readonly HeroClass[] = [ HeroClass.WARRIOR, HeroClass.RANGER, HeroClass.MAGE ];

    private constructor(
        readonly code: string,
        readonly displayName: string,
        readonly baseHealth: number,
        private readonly starterKit: (catalog: ItemCatalog) => StarterKitFactory,
    ) {}

    static byCode(code: string): HeroClass {
        const heroClass = HeroClass.values.find(candidate => candidate.code === code);
        if (heroClass === undefined) {
            throw new UnknownCodeError("Класс героя", code);
        }

        return heroClass;
    }

    // каждый класс сам знает свою фабрику стартового снаряжения
    getStarterKit(catalog: ItemCatalog): StarterKitFactory {
        return this.starterKit(catalog);
    }
    evasion(level = 1): number {
        if (this === HeroClass.RANGER) return 0.15;
        return this === HeroClass.MAGE && level >= 3 ? 0.10 : 0;
    }
    barrier(level = 1): number {
        if (this === HeroClass.MAGE) return 30;
        if (this === HeroClass.WARRIOR && level >= 3) return 20;
        return this === HeroClass.RANGER && level >= 5 ? 15 : 0;
    }
    createDefense(armor: Armor, level: number): DamageHandler {
        const evasion = this.evasion(level), barrier = this.barrier(level);
        const armorHandler = new ArmorHandler(armor.defense);
        let first: DamageHandler = armorHandler;
        if (evasion > 0) {
            first = new EvasionHandler(evasion);
            first.setNext(armorHandler);
        }
        if (barrier > 0)
            armorHandler.setNext(new BarrierHandler(barrier));
        return first;
    }
}
```

Когда игрок выбирает класс для нового героя, нам нужны стартовые характеристики. Вызовем методы без аргументов, и они вернут значения для первого уровня. Для уже созданного героя передадим в эти методы его уровень. Так и UI, и цепочка защиты получат одни и те же значения.

Хорошо, с исключениями разобрались, давайте также чуть дополним нашу экипировку.

### Характеристики оружия для сравнения предметов

Будущему фронтенд-клиенту понадобятся числа для сравнения характеристик предметов.

Сейчас часть этой информации доступна только внутри текстового описания. Разбирать строку вроде
"урон 14, шанс крита 40%" на клиенте будет не очень удобно, сделаем чуть по-другому.

Добавим свойство `criticalChance` в `labs/lab3/item/bow.ts`. Оно только читает характеристику и отдает ее вовне, что-то такое:

```typescript
import { Hit } from "../combat/hit";
import { Dice } from "../core/dice";
import { Weapon } from "./weapon";

const CRITICAL_MULTIPLIER = 2;

export class Bow extends Weapon {

    constructor(code: string, name: string, basePrice: number, damage: number, readonly criticalChance: number) {
        super(code, name, basePrice, damage);
    }

    override get description(): string {
        return `урон ${this.damage}, шанс крита ${Math.round(this.criticalChance * 100)}%`;
    }

    override rollDamage(): Hit {
        if (Dice.getInstance().chance(this.criticalChance)) {
            return { damage: this.damage * CRITICAL_MULTIPLIER, critical: true };
        }

        return { damage: this.damage, critical: false };
    }
}
```

У посоха в `labs/lab3/item/staff.ts` минимальный и максимальный урон уже вычисляются. Сделаем их доступными снаружи. Сами формулы не меняем. Получается так:

```typescript
import { Hit } from "../combat/hit";
import { Dice } from "../core/dice";
import { Weapon } from "./weapon";

// урон посоха непредсказуем: он может быть как больше, так и меньше базового
export class Staff extends Weapon {

    constructor(code: string, name: string, basePrice: number, damage: number, private readonly scatter: number) {
        super(code, name, basePrice, damage);
    }

    override get description(): string {
        return `урон ${this.minDamage}-${this.maxDamage}`;
    }

    override rollDamage(): Hit {
        return { damage: Dice.getInstance().roll(this.minDamage, this.maxDamage), critical: false };
    }

    get minDamage(): number {
        return Math.round(this.damage * (1 - this.scatter));
    }

    get maxDamage(): number {
        return Math.round(this.damage * (1 + this.scatter));
    }
}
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

Опишем API с помощью **OpenAPI**. В описании будут адреса, методы, параметры запросов и возможные ответы. Когда напишем контроллеры и DTO, tsoa соберет по ним это описание и опубликует по адресу `/openapi`. По нему Swagger UI поймет, какие операции показать и какие поля предложить для каждого запроса.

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

## Подключаем Express и tsoa

Давайте переходить к реализации! Сначала разберемся, чем будем принимать HTTP-запросы и читать JSON.

В пятой лабе проект уже запускался на Node.js. Здесь остаемся на той же линейке: tsoa 7 хочет Node.js 22.12 или новее. Проверьте версию командой `node -v`. Если она старше, поставьте актуальную LTS с [сайта Node.js](https://nodejs.org/en/download) и откройте терминал заново.

Express примет запрос и разберет JSON. tsoa прочитает декораторы контроллеров и соберет по ним маршруты и описание OpenAPI. Swagger UI возьмем из пакета `swagger-ui-express`.

Теперь установка. В `package.json` добавим зависимости и поправим скрипты. `npm run build` и `npm test` сначала вызывают `tsoa spec-and-routes`, и только потом компиляцию или Vitest. Пока генератор не отработал, файла с маршрутами еще нет, и TypeScript его не соберет.

```json
{
  "scripts": {
    "build": "tsoa spec-and-routes && tsc",
    "test": "tsoa spec-and-routes && vitest run"
  },
  "dependencies": {
    "express": "^5.1.0",
    "swagger-ui-express": "^5.0.1",
    "tsoa": "7.0.0-rc.0"
  },
  "devDependencies": {
    "@types/express": "^5.0.0",
    "@types/node": "^24.0.0",
    "@types/swagger-ui-express": "^4.1.8",
    "typescript": "^7.0.2",
    "vitest": "^5.1.0"
  }
}
```

Для этой практики берем tsoa версии `7.0.0-rc.0`, Express `5.3.0` и swagger-ui-express `5.0.1`. Проект по-прежнему компилируется TypeScript `7.0.2`. tsoa читает исходники через программный интерфейс компилятора, а в TypeScript 7 этого интерфейса уже нет. Поэтому вместе с tsoa ставится TypeScript `6.0.3`: генератор смотрит контроллеры им, а `tsc` проекта остается седьмым.

В `tsconfig.json`, в `compilerOptions`, включим старый синтаксис декораторов. Именно его понимает tsoa:

```json
"experimentalDecorators": true
```

Рядом с `package.json` положим `tsoa.json`. Здесь сказано, где искать контроллеры, куда писать контракт и что делать с незнакомыми полями JSON. Значение `silently-remove-extras` убирает лишние поля и не считает такой запрос ошибкой. `bodyCoercion: false` не дает строке `"0"` превратиться в число.

```json
{
  "entryFile": "labs/lab6/controllers.ts",
  "noImplicitAdditionalProperties": "silently-remove-extras",
  "controllerPathGlobs": ["labs/lab6/controllers.ts"],
  "spec": {
    "outputDirectory": "labs/lab6",
    "specVersion": 3,
    "specFileBaseName": "openapi",
    "name": "API нашей замечательной игры",
    "version": "1.0.0",
    "tags": [
      {"name": "Игровой каталог", "description": "Классы героев, локации, тактики и товары в магазине"},
      {"name": "Герои", "description": "Создание и чтение героев"},
      {"name": "Игра", "description": "Покупки, экипировка и экспедиции"}
    ]
  },
  "routes": {
    "routesDir": "labs/lab6",
    "iocModule": "labs/lab6/context",
    "middleware": "express",
    "bodyCoercion": false
  }
}
```

После изменения `package.json` выполним `npm install` в той же папке. Команда установит новые зависимости и обновит `package-lock.json`. Сохраним оба файла в репозитории. На следующей машине зависимости уже можно установить командой `npm ci`.

tsoa читает уже написанные контроллеры и DTO и собирает по ним OpenAPI. Рядом `swagger-ui-express` отдает Swagger UI. Сгенерированные `labs/lab6/routes.ts` и `labs/lab6/openapi.json` можно не коммитить. Их заново создают `npm test` и `npm run build`.

А как же наши файловые сохранения? За них по-прежнему отвечает репозиторий из третьей лабы. Переписывать хранилище на другой сериализатор не будем, пусть остается как есть. Express и tsoa это не мешают: в следующей лабе сюда можно будет подключить TypeORM или Prisma. Сейчас ORM не подключаем.

Отлично, зависимости подключили, теперь давайте приступим к написанию кода.

## Описываем запросы и ответы

### DTO запросов

В `labs/lab6/dto.ts` сгруппируем DTO запросов, чтобы не заводить отдельный файл на каждый небольшой запрос. В этот же файл чуть дальше добавим DTO ответов.

При этом у каждого запроса будет свой тип, например `CreateHeroRequest` для создания героя и `PurchaseRequest` для покупки предмета.

```typescript
export interface CreateHeroRequest {
    /** Уникальное имя героя. @example "Артур" */
    name: string;
    /** Код класса. @example "warrior" */
    heroClassCode: string;
}

export interface PurchaseRequest {
    /** Код предмета. @example "iron-sword" */
    itemCode: string;
}

export interface InventoryRequest {
    /**
     * Индекс предмета в полученном инвентаре, начиная с нуля.
     * Поле обязательное: пропущенный индекс не превращается в ноль.
     * @isInt
     * @minimum 0
     * @example 0
     */
    inventoryIndex: number;
}

export interface ExpeditionRequest {
    /** Код локации. @example "forest" */
    locationCode: string;
    /** Код тактики. @example "cautious" */
    tacticCode: string;
}
```

При продаже и экипировке клиент передает `inventoryIndex` — позицию предмета в текущем инвентаре. Отсчет начинается с нуля.

Имена полей в TypeScript уже совпадают с именами в JSON, в `camelCase`. tsoa по этим интерфейсам проверит тело запроса и положит те же описания в OpenAPI. Комментарий `@example` станет примером в Swagger UI, `@isInt` и `@minimum 0` потребуют целый индекс не меньше нуля. Обязательное поле без `?` попадет в `required`. Например, в документации будет видно, что при покупке нужно передать `itemCode`.

Почему `inventoryIndex` нельзя сделать необязательным числом? Если клиент пропустит поле, запрос не должен превратиться в продажу предмета под индексом ноль. Ноль — это первый предмет в инвентаре. У обязательного `number` пропущенное значение так и останется отсутствующим: tsoa вернет ошибку и до контроллера запрос не дойдет. `bodyCoercion: false` заодно не даст строке `"0"` стать числом.

Незнакомые поля, например `gold` при создании героя, tsoa уберет из-за `silently-remove-extras`. Герой все равно получит обычное стартовое золото.

А вот имя из одних пробелов для tsoa — обычная строка. Такую проверку сделаем сами, до вызова игрового метода. В `labs/lab6/fields.ts` получится что-то такое:

```typescript
const HERO_NAME = /^[\p{L}\p{N} _-]+$/u;


export class InvalidField extends Error {
    constructor(readonly field: string) { super("Проверьте значение поля " + field); }
}

export function text(value: string, key: string): string {
    if (!value.trim() || (key === "name" && (!HERO_NAME.test(value) || [...value].length > 20)))
        throw new InvalidField(key);
    return value;
}

export function index(value: number): number {
    if (!Number.isSafeInteger(value) || value < 0) throw new InvalidField("inventoryIndex");
    return value;
}
```

У кодов потребуем хотя бы один непробельный символ, у имени — длину до 20 символов и буквы, цифры, пробел, дефис или подчеркивание. Если поле не прошло проверку, `InvalidField` запомнит его имя. Для пустого имени это будет `name`. Чуть дальше разберем, как вернуть эту ошибку клиенту.

Супер, DTO запросов определили, теперь давайте определим DTO ответов нашего сервера.

### DTO ответов

Аналогично добавим DTO ответов в `labs/lab6/dto.ts`. Тут будут определены те данные, которые сервер возвращает клиентам на их запросы. Продолжим тот же файл, получится что-то вот такое:

```typescript
export interface EnchantmentResponse {
    code: string;
    name: string;
    bonusDamage: number;
    bonusDefense: number;
    bonusPrice: number;
}

export interface ItemResponse {
    code: string;
    name: string;
    type: "weapon" | "armor";
    description: string;
    price: number;
    sellPrice: number;
    damage: number | null;
    minDamage: number | null;
    maxDamage: number | null;
    criticalChance: number | null;
    defense: number | null;
    enchantments: EnchantmentResponse[];
}

export interface InventoryEntryResponse {
    inventoryIndex: number;
    item: ItemResponse;
}

export interface AchievementResponse {
    code: string;
    name: string;
    description: string;
}

export interface HeroResponse {
    name: string;
    heroClassCode: string;
    heroClassName: string;
    level: number;
    levelDamageBonus: number;
    evasion: number;
    barrier: number;
    health: number;
    maxHealth: number;
    experience: number;
    experienceToNextLevel: number;
    gold: number;
    weapon: ItemResponse;
    armor: ItemResponse;
    inventory: InventoryEntryResponse[];
    achievements: AchievementResponse[];
}

export interface HeroClassResponse {
    code: string;
    name: string;
    baseHealth: number;
    evasion: number;
    barrier: number;
    starterKit: ItemResponse[];
}

export interface LocationResponse {
    code: string;
    name: string;
    recommendedLevel: number;
}

export interface TacticResponse {
    code: string;
    name: string;
    description: string;
}

export interface TradeResponse {
    item: ItemResponse;
    goldChange: number;
    hero: HeroResponse;
}

export interface EquipmentChangeResponse {
    item: ItemResponse;
    hero: HeroResponse;
}

export interface ParticipantResponse {
    code: string;
    name: string;
    maxHealth: number;
}

export interface BattleEventResponse {
    round: number;
    type: string;
    source: string;
    target: string;
    amount: number;
    targetHealthAfter: number;
}

export interface BattleResponse {
    hero: ParticipantResponse;
    enemy: ParticipantResponse;
    outcome: string;
    events: BattleEventResponse[];
}

export interface RewardsResponse {
    experience: number;
    gold: number;
    loot: ItemResponse[];
    levelsGained: number;
}

export interface ExpeditionResponse {
    seed: string;
    locationCode: string;
    tacticCode: string;
    battle: BattleResponse;
    rewards: RewardsResponse;
}

export interface ExpeditionResultResponse {
    expedition: ExpeditionResponse;
    hero: HeroResponse;
}
```

Тут значения полей уже задает наша игра. Например, в поле `type` предмета клиент получит `weapon` или `armor`. Оба варианта перечислены прямо в типе поля, `"weapon" | "armor"`. tsoa перенесет их в `enum` схемы, и оттуда их возьмет Swagger UI.

Сами ответы мы формируем исходя из того, что нам важно видеть именно на клиенте. И мы всегда можем их подправить, если поймем, что чего-то 
не хватает. При этом трогать сам код игры нам не придется, потому что маппинг из доменных объектов игры в наши DTO будет выполняться в отдельном слое (его напишем чуть дальше).

А пока давайте определим DTO для ошибок, которые могут возникать в нашей игре. Добавим в конец `labs/lab6/dto.ts` еще два типа:

```typescript
export interface FieldError {
    field: string;
    message: string;
}

export interface ApiError {
    code: string;
    message: string;
    fields: FieldError[];
}
```

`code` нужен браузеру для обработки ошибки, а `message` можно показать игроку.

### Преобразование игровых объектов в DTO

Допустим, клиент запросил данные героя. Фасад вернет нам объект `Hero`, а клиенту мы обещали `HeroResponse`. Давайте напишем в `labs/lab6/mapper.ts` маппер, который соберет такой ответ:

```typescript
import {GameFacade} from "../lab3/game/game-facade";
import {Bow} from "../lab3/item/bow";
import {Staff} from "../lab3/item/staff";
import {Armor} from "../lab3/item/armor";
import {Weapon} from "../lab3/item/weapon";
import {Enchantment} from "../lab3/item/enchantment";
import {Item} from "../lab3/item/item";
import {Achievement} from "../lab3/progress/achievement";
import {Hero} from "../lab3/hero/hero";
import {HeroClass} from "../lab3/hero/hero-class";
import {Location} from "../lab3/world/location";
import {Tactic} from "../lab3/tactic/tactic";
import {Participant} from "../lab3/combat/participant";
import {BattleEvent} from "../lab3/combat/battle-event";
import {BattleReport} from "../lab3/combat/battle-report";
import {Rewards} from "../lab3/world/rewards";
import {ExpeditionReport} from "../lab3/world/expedition-report";
import type {EnchantmentResponse, ItemResponse, AchievementResponse, HeroResponse, HeroClassResponse, LocationResponse, TacticResponse, ParticipantResponse, BattleEventResponse, BattleResponse, RewardsResponse, ExpeditionResponse,
    TradeResponse, EquipmentChangeResponse, ExpeditionResultResponse} from "./dto";
export class ApiMapper {
    constructor(readonly game: GameFacade) {}
    enchantment(x: Enchantment): EnchantmentResponse {
        return { code: x.code, name: x.name, bonusDamage: x.bonusDamage, bonusDefense: x.bonusDefense, bonusPrice: x.bonusPrice };
    }

    item(x: Item): ItemResponse {
        const damage = x instanceof Weapon ? x.damage : null;
        return {
            code: x.code,
            name: x.name,
            type: damage === null ? "armor" : "weapon",
            description: x.description,
            price: x.price,
            sellPrice: this.game.getSellPrice(x),
            damage: damage,
            minDamage: x instanceof Staff ? x.minDamage : damage,
            maxDamage: x instanceof Staff ? x.maxDamage : damage,
            criticalChance: x instanceof Bow ? x.criticalChance : null,
            defense: x instanceof Armor ? x.defense : null,
            enchantments: x.enchantments.map(value => this.enchantment(value))
        };
    }

    achievement(x: Achievement): AchievementResponse {
        return { code: x.code, name: x.displayName, description: x.description };
    }

    hero(x: Hero): HeroResponse {
        return {
            name: x.name,
            heroClassCode: x.heroClass.code,
            heroClassName: x.heroClass.displayName,
            level: x.level,
            levelDamageBonus: x.levelDamageBonus,
            evasion: x.heroClass.evasion(x.level),
            barrier: x.heroClass.barrier(x.level),
            health: x.health,
            maxHealth: x.maxHealth,
            experience: x.experience,
            experienceToNextLevel: x.experienceToNextLevel,
            gold: x.gold,
            weapon: this.item(x.weapon),
            armor: this.item(x.armor),
            inventory: x.inventory.map((value, inventoryIndex) => ({inventoryIndex, item: this.item(value)})),
            achievements: x.achievements.map(value => this.achievement(value))
        };
    }

    heroClass(x: HeroClass): HeroClassResponse {
        return {
            code: x.code,
            name: x.displayName,
            baseHealth: x.baseHealth,
            evasion: x.evasion(),
            barrier: x.barrier(),
            starterKit: this.game.getStarterKit(x.code).map(value => this.item(value))
        };
    }

    location(x: Location): LocationResponse {
        return { code: x.code, name: x.displayName, recommendedLevel: x.recommendedLevel };
    }

    tactic(x: Tactic): TacticResponse {
        return { code: x.code, name: x.displayName, description: x.description };
    }

    participant(x: Participant): ParticipantResponse {
        return { code: x.code, name: x.name, maxHealth: x.maxHealth };
    }

    event(x: BattleEvent): BattleEventResponse {
        return {
            round: x.round,
            type: x.type.replace("-", "_"),
            source: x.source,
            target: x.target,
            amount: x.amount,
            targetHealthAfter: x.targetHealthAfter
        };
    }

    battle(x: BattleReport): BattleResponse {
        return {
            hero: this.participant(x.hero),
            enemy: this.participant(x.enemy),
            outcome: x.outcome,
            events: x.events.map(value => this.event(value))
        };
    }

    rewards(x: Rewards): RewardsResponse {
        return { experience: x.experience, gold: x.gold, loot: x.loot ? [this.item(x.loot)] : [], levelsGained: x.levelsGained };
    }

    toTradeResponse(item: Item, goldChange: number, hero: HeroResponse): TradeResponse {
        return {item: this.item(item), goldChange, hero};
    }

    toEquipmentChangeResponse(item: Item, hero: HeroResponse): EquipmentChangeResponse {
        return {item: this.item(item), hero};
    }

    toExpeditionResultResponse(report: ExpeditionReport, hero: HeroResponse): ExpeditionResultResponse {
        return {expedition: this.expedition(report), hero};
    }

    expedition(x: ExpeditionReport): ExpeditionResponse {
        return {
            seed: String(x.seed),
            locationCode: x.locationCode,
            tacticCode: x.tacticCode,
            battle: this.battle(x.battle),
            rewards: this.rewards(x.rewards)
        };
    }
}
```

Из зависимостей у нашего маппера только фасад, он нужен, чтобы получить цену продажи предмета, а не высчитывать ее самому. Через него же получим стартовый комплект класса героя.

В остальном класс самодостаточный, в нем довольно много логики подгонки объектов разных классов под один DTO (чего стоит только `ItemResponse`),
однако это необходимое зло, ради простоты нашего API.

Между прочим, часть этой прямо скажем довольно унылой работы по маппингу одних объектов в другие можно поручить библиотеке, особенно если у доменных классов и DTO совпадают почти все поля.

Например, у двух интерфейсов с одинаковыми полями TypeScript проверит совместимость сам. Так, участника боя можно собрать через `{ ...participant }`: в нашем отчете у него ровно три поля. А вот у героя поля расходятся, поэтому для него оставим явное преобразование.

Ладно, с этим закончили, теперь мы умеем преобразовывать объекты из нашей игры в ответы клиентам, осталось написать сервис, который будет
вызывать игровые методы через фасад, а наружу отдавать наши DTO.

## Добавляем API-сервис

Перед созданием сервиса давайте заведем исключение под случай, когда под переданным индексом нет предмета.

Разместим эту ошибку в `labs/lab6/service.ts`:

```typescript
import {GameFacade} from "../lab3/game/game-facade";
import {ApiMapper} from "./mapper";
import {index, text} from "./fields";
import * as dto from "./dto";
export class InventoryIndex extends Error {}
```

Отлично, теперь давайте напишем сам `GameApiService`. Через него контроллеры будут обращаться к игровому фасаду. 

Например, при продаже предмета этот сервис проверит запрос, вызовет метод фасада для продажи предмета и вернет результат вместе с обновленными данными героя.

Получим что-то вот такое:

```typescript
export class GameApiService {
    private readonly mapper: ApiMapper;
    constructor(private readonly game: GameFacade) { this.mapper = new ApiMapper(game); }
    classes(): dto.HeroClassResponse[] {
        return this.game.heroClasses.map(x => this.mapper.heroClass(x));
    }

    locations(): dto.LocationResponse[] {
        return this.game.locations.map(x => this.mapper.location(x));
    }

    tactics(): dto.TacticResponse[] {
        return this.game.tactics.map(x => this.mapper.tactic(x));
    }

    shop(): dto.ItemResponse[] {
        return this.game.showcase.map(x => this.mapper.item(x));
    }

    heroes(): dto.HeroResponse[] {
        return this.game.heroes.map(x => this.mapper.hero(x));
    }

    create(q: dto.CreateHeroRequest): dto.HeroResponse {
        text(q.name, "name");
        text(q.heroClassCode, "heroClassCode");
        const created = this.game.createHero(q.name, q.heroClassCode);
        return this.mapper.hero(created);
    }

    hero(name: string): dto.HeroResponse {
        return this.mapper.hero(this.game.getHero(name));
    }

    buy(name: string, q: dto.PurchaseRequest): dto.TradeResponse {
        text(q.itemCode, "itemCode");
        const item = this.game.buy(name, q.itemCode);
        return this.mapper.toTradeResponse(item, -item.price, this.hero(name));
    }

    private checkInventory(name: string, q: dto.InventoryRequest) {
        const position = index(q.inventoryIndex);
        const h = this.game.getHero(name);
        if (position < 0 || position >= h.inventory.length) throw new InventoryIndex("Нет предмета с таким индексом");
        return h.inventory[position];
    }

    sell(name: string, q: dto.InventoryRequest): dto.TradeResponse {
        const item = this.checkInventory(name, q);
        const price = this.game.sell(name, q.inventoryIndex);
        return this.mapper.toTradeResponse(item, price, this.hero(name));
    }

    equip(name: string, q: dto.InventoryRequest): dto.EquipmentChangeResponse {
        this.checkInventory(name, q);
        const item = this.game.equip(name, q.inventoryIndex);
        return this.mapper.toEquipmentChangeResponse(item, this.hero(name));
    }

    explore(name: string, q: dto.ExpeditionRequest): dto.ExpeditionResultResponse {
        text(q.locationCode, "locationCode");
        text(q.tacticCode, "tacticCode");
        const report = this.game.explore(name, q.locationCode, q.tacticCode);
        return this.mapper.toExpeditionResultResponse(report, this.hero(name));
    }

    journal(name: string): dto.ExpeditionResponse[] {
        this.game.getHero(name);
        return this.game.getJournal(name).map(x => this.mapper.expedition(x));
    }
}
```

В целом наш сервис это просто прослойка над фасадом. С небольшой дополнительной логикой при продаже предмета из инвентаря.

В `labs/lab6/context.ts` добавим фабрику контроллеров для tsoa. Она получает текущий запрос и передает в конструктор контроллера сервис из `request.app.locals.game`. Путь к этой фабрике задан в `tsoa.json` через `iocModule`.

```typescript
import type {Request as ExpressRequest} from "express";
import {GameApiService} from "./service";

export function iocContainer(request: ExpressRequest) {
    return {
        get<T>(ControllerType: new (game: GameApiService) => T): T {
            return new ControllerType(request.app.locals.game);
        },
    };
}
```

Хорошо, сервис написан, переходим к контроллерам, которые будут принимать запросы клиентов.

## Пишем HTTP-контроллеры

Разобьем обработчики на три класса. Начнем с игрового каталога, затем добавим создание и чтение героев, а под конец займемся игровыми действиями.

Декораторы tsoa описывают маршрут и ответ. `@Route` задает общий префикс, `@Get` и `@Post` — метод и хвост адреса, `@Tags` — группу в Swagger UI. `@SuccessResponse` и `@Response` говорят, какие статусы показать в документации. Комментарий `@summary` становится названием операции. Тело запроса приходит в аргумент с `@Body`, переменная пути — в аргумент с `@Path`. Возвращаемое значение уйдет клиенту как JSON.

### Игровой каталог

Из каталога клиент узнает, какие классы героев, локации и тактики доступны игроку и что можно купить в магазине.

Создадим `labs/lab6/controllers.ts`. Здесь же дальше разместим классы героев и игровых действий. Начнем с каталога:

```typescript
import {Body, Controller, Get, Path, Post, Response, Route, SuccessResponse, Tags} from "tsoa";
import {GameApiService} from "./service";
import type {ApiError, CreateHeroRequest, EquipmentChangeResponse, ExpeditionRequest, ExpeditionResponse, ExpeditionResultResponse, HeroClassResponse, HeroResponse, InventoryRequest, ItemResponse, LocationResponse, PurchaseRequest, TacticResponse, TradeResponse} from "./dto";

@Route("api/v1")
@Tags("Игровой каталог")
@Response<ApiError>(500, "Ошибка сервера")
export class CatalogController {
    constructor(private readonly game: GameApiService) {}

    /** @summary Классы героев и стартовое снаряжение */
    @Get("hero-classes")
    @SuccessResponse(200, "Список классов")
    classes(): HeroClassResponse[] {
        return this.game.classes();
    }

    /** @summary Локации и рекомендуемые уровни */
    @Get("locations")
    @SuccessResponse(200, "Список локаций")
    locations(): LocationResponse[] {
        return this.game.locations();
    }

    /** @summary Тактики боя */
    @Get("tactics")
    @SuccessResponse(200, "Список тактик")
    tactics(): TacticResponse[] {
        return this.game.tactics();
    }

    /** @summary Ассортимент магазина */
    @Get("shop/items")
    @SuccessResponse(200, "Товары в магазине")
    shop(): ItemResponse[] {
        return this.game.shop();
    }
}
```

`@Route("api/v1")` вместе с `@Get("hero-classes")` дает адрес `/api/v1/hero-classes`. `game()` достает тот самый единственный `GameApiService`. Возвращаемое значение отправим в теле HTTP-ответа в виде JSON. Как раз то, что нам и надо!

Хорошо, с каталогом разобрались, переходим к героям.

### Герои

В том же файле добавим класс для создания и чтения героев. Ему понадобится базовый `Controller`: через него ставим статус и заголовок.

```typescript
@Route("api/v1")
@Tags("Герои")
@Response<ApiError>(500, "Ошибка сервера")
export class HeroController extends Controller {
    constructor(private readonly game: GameApiService) { super(); }

    /** @summary Список героев */
    @Get("heroes")
    @SuccessResponse(200, "Список героев")
    heroes(): HeroResponse[] {
        return this.game.heroes();
    }

    /** @summary Создать героя */
    @Post("heroes")
    @SuccessResponse(201, "Герой создан")
    @Response<ApiError>(400, "Некорректный запрос")
    @Response<ApiError>(409, "Имя уже занято")
    create(@Body() body: CreateHeroRequest): HeroResponse {
        const created = this.game.create(body);
        this.setStatus(201);
        this.setHeader("Location", "/api/v1/heroes/" + encodeURIComponent(body.name));
        return created;
    }

    /** @summary Герой, инвентарь, экипировка и достижения */
    @Get("heroes/{heroName}")
    @SuccessResponse(200, "Данные героя")
    @Response<ApiError>(404, "Герой не найден")
    hero(@Path() heroName: string): HeroResponse {
        return this.game.hero(heroName);
    }
}
```

В пути `/api/v1/heroes/{heroName}` часть `{heroName}` — это переменная пути.

Например, при запросе `GET /api/v1/heroes/Arthur` в аргумент `heroName` попадет имя `Arthur`. Express декодирует сегмент пути, а `@Path` подставляет его в параметр. Подробнее о параметрах пути можно почитать [в документации OpenAPI](https://spec.openapis.org/oas/v3.1.1.html#path-templating).

Откуда возьмется DTO при создании героя? tsoa прочитает JSON из тела POST-запроса и передаст в метод готовый `CreateHeroRequest`. Сервис сам вызовет `text` до игрового метода. Если клиент передаст имя из одних пробелов, до фасада запрос не дойдет.

При создании героя вернем статус `201` и заполним заголовок `Location`. Адрес строим через `encodeURIComponent`, чтобы кириллица и пробелы корректно кодировались. `@SuccessResponse(201)` и `@Response` описывают для Swagger UI успешный ответ и возможные `400` и `409` с телом `ApiError`. Для остальных успешных запросов нам хватит ответа с JSON и статусом `200`.

### Игровые действия

Остались игровые действия. Добавим сюда покупку и продажу предметов, смену экипировки и походы в экспедицию.

В целом, опять же, общая структура похожая. Допишем `labs/lab6/controllers.ts`:

```typescript
@Route("api/v1")
@Tags("Игра")
@Response<ApiError>(500, "Ошибка сервера")
@Response<ApiError>(404, "Герой не найден")
export class GameController {
    constructor(private readonly game: GameApiService) {}

    /** @summary Купить предмет */
    @Post("heroes/{heroName}/purchases")
    @SuccessResponse(200, "Купленный предмет и герой")
    @Response<ApiError>(409, "Не хватает золота")
    buy(@Path() heroName: string, @Body() body: PurchaseRequest): TradeResponse {
        return this.game.buy(heroName, body);
    }

    /** @summary Продать предмет из инвентаря */
    @Post("heroes/{heroName}/sales")
    @SuccessResponse(200, "Проданный предмет и герой")
    @Response<ApiError>(400, "Некорректный индекс")
    sell(@Path() heroName: string, @Body() body: InventoryRequest): TradeResponse {
        return this.game.sell(heroName, body);
    }

    /** @summary Экипировать предмет */
    @Post("heroes/{heroName}/equipment-changes")
    @SuccessResponse(200, "Предмет и герой")
    equip(@Path() heroName: string, @Body() body: InventoryRequest): EquipmentChangeResponse {
        return this.game.equip(heroName, body);
    }

    /** @summary Провести экспедицию */
    @Post("heroes/{heroName}/expeditions")
    @SuccessResponse(200, "Отчет и герой")
    explore(@Path() heroName: string, @Body() body: ExpeditionRequest): ExpeditionResultResponse {
        return this.game.explore(heroName, body);
    }

    /** @summary Журнал экспедиций */
    @Get("heroes/{heroName}/expeditions")
    @SuccessResponse(200, "Журнал с момента запуска сервера")
    journal(@Path() heroName: string): ExpeditionResponse[] {
        return this.game.journal(heroName);
    }
}
```

`@Tags("Игра")` дает в Swagger UI группу "Игра", рядом с "Игровым каталогом" и "Героями". У всех методов имя героя приходит из пути `/api/v1/heroes/{heroName}`. Контроллер передает его в `GameApiService` вместе с данными запроса. Перед продажей `index` еще раз убеждается, что индекс — целое число не меньше нуля, а не пропущенное поле, которое кто-то подменил нулем.

Хорошо, контроллеры написаны, но вот логики обработки ошибок для нашего HTTP API у нас пока нет. Давайте исправлять.

## Обрабатываем ошибки в одном месте

Теперь напишем `labs/lab6/http.ts`. Как ответить клиенту, если он прислал неверный индекс или пытается выбрать героя, которого нет в сохранениях? Общий обработчик по типу исключения соберет `ApiError`. Ошибки tsoa приходят как `ValidateError`: у них словарь полей, а ключ выглядит как `body.name`. Нам нужен последний кусок, само имя поля.

```typescript
import {ValidateError} from "tsoa";
import {UnknownCodeError} from "../lab3/core/unknown-code-error";
import {HeroNameTakenError, HeroNotFoundError, InsufficientGoldError} from "../lab3/core/game-errors";
import {InventoryIndex} from "./service";
import {ApiError} from "./dto";
import {InvalidField} from "./fields";


function fromValidate(error: ValidateError): {status: number, body: ApiError} {
    const entries = Object.entries(error.fields);
    const fields = entries.map(([path, item]) => ({
        field: path.split(".").filter(Boolean).pop() ?? path,
        message: item.message,
    }));
    const message = fields.length === 1 ? "Проверьте значение поля " + fields[0].field : "Проверьте поля запроса";
    return {status: 400, body: {code: "VALIDATION_ERROR", message, fields}};
}

function apiError(error: unknown): {status: number, body: ApiError} {
    if (error instanceof ValidateError) return fromValidate(error);
    let status = 500, code = "INTERNAL_ERROR", message = "Не удалось выполнить запрос";
    const fields: ApiError["fields"] = [];
    if (error instanceof InvalidField) {
        status = 400; code = "VALIDATION_ERROR"; fields.push({field: error.field, message: error.message});
    } else if (error instanceof UnknownCodeError) { status = 400; code = "UNKNOWN_CODE"; }
    else if (error instanceof InventoryIndex) { status = 400; code = "INVALID_INVENTORY_INDEX"; }
    else if (error instanceof HeroNotFoundError) { status = 404; code = "HERO_NOT_FOUND"; }
    else if (error instanceof HeroNameTakenError) { status = 409; code = "HERO_NAME_TAKEN"; }
    else if (error instanceof InsufficientGoldError) { status = 409; code = "INSUFFICIENT_GOLD"; }
    if (status === 500) console.error(error);
    else if (error instanceof Error && error.message) message = error.message;
    return {status, body: {code, message, fields}};
}
```

В `apiError` определяем причину по типу исключения и возвращаем соответствующий `ApiError`: `code`, `message` и `fields` из пар `{field, message}`. Для ошибок валидации кладем имя поля и причину в `fields`. Например, для имени из пробелов там окажется `name`. Если tsoa отверг пропущенный `inventoryIndex`, в `fields[0].field` будет `inventoryIndex`, а не ноль. При ошибках игры, скажем при нехватке золота, список останется пустым.

Если в игровом коде возникнет непредвиденная ошибка, подробности попадут в лог сервера. Клиент получит короткий код `INTERNAL_ERROR` и поймет, что что-то на сервере не так.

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

К этому моменту уже есть и контроллеры, и обработчик ошибок. Давайте соберем их вместе. Импорты обоих фрагментов ставим в начало `labs/lab6/http.ts`, а в конец файла добавим `createApp`. Сначала положим сервис в модуль, подключим JSON и сгенерированные маршруты, затем отдадим контракт и Swagger UI. Наружу вернем сервер из `node:http`: тесты вызывают у него `listen`, `close` и `address`.

```typescript
import {readFileSync} from "node:fs";
import {createServer, Server} from "node:http";
import express from "express";
import swaggerUi from "swagger-ui-express";
import {GameFacade} from "../lab3/game/game-facade";
import {GameApiService} from "./service";
import {RegisterRoutes} from "./routes";

export function createApp(file = "saves/api-heroes.json"): Server {
    const app = express();
    app.locals.game = new GameApiService(new GameFacade(file));
    app.use(express.json());
    RegisterRoutes(app);
    const spec = JSON.parse(readFileSync("labs/lab6/openapi.json", "utf8"));
    app.get("/openapi", (_req, res) => { res.json(spec); });
    app.use("/docs", swaggerUi.serve, swaggerUi.setup(spec, {swaggerOptions: {tryItOutEnabled: true}}));
    app.use((error: unknown, _req: express.Request, res: express.Response, next: express.NextFunction) => {
        if (res.headersSent) { next(error); return; }
        if (error instanceof Error && "status" in error && typeof error.status === "number" && error.status >= 400 && error.status < 500) {
            res.sendStatus(error.status);
            return;
        }
        const result = apiError(error);
        res.status(result.status).json(result.body);
    });
    return createServer(app);
}
```

`RegisterRoutes` — функция из `labs/lab6/routes.ts`. Этот файл пишет `tsoa spec-and-routes`, руками его не правим. Express разбирает JSON, tsoa находит контроллер, а `createServer(app)` прячет Express внутрь обычного `http.Server`.

До этого мы запускали игру через терминал. Теперь добавим отдельную точку входа, которая запустит наш HTTP-сервер. Функция `createApp` уже собирает приложение, осталось вызвать ее и начать принимать запросы. Получится что-то такое в `labs/lab6/server.ts`:

```typescript
import {createApp} from "./http";
createApp(process.env.GAME_SAVE_FILE).listen(Number(process.env.PORT || 8080), "127.0.0.1", () => {
    console.log("Сервер игры запущен");
});
```

### Общие компоненты

В `createApp` создаем фасад с указанным файлом сохранения и кладем сервис в `app.locals.game`. Каждый экземпляр Express получает свою игру. В тестах можно открыть два приложения с разными файлами.

Название нашего API и версию контракта задает `name` и `version` в `tsoa.json`. tsoa ставит адрес сервера `/`, поэтому Swagger UI отправляет запросы на тот же сервер, с которого мы открыли документацию. Дальше давайте разберемся с настройками нашего сервера.

### Настройки сервера

Куда будут сохраняться герои и по какому адресу открыть Swagger UI? По умолчанию игра пишет героев в `saves/api-heroes.json`. Через переменную окружения `GAME_SAVE_FILE` можно указать другой путь. Относительный путь отсчитывается от рабочей директории процесса. У API отдельное сохранение, поэтому игра через HTTP API не перезаписывает героев, созданных через терминал.

По адресу `/openapi` сервер отдаст собранный контракт, а по `/docs` — Swagger UI. `tryItOutEnabled` включает форму запроса сразу после открытия операции. Сам интерфейс Swagger UI лежит в пакете `swagger-ui-express`.

Супер, мы на финишной прямой, давайте запустим наш сервер и проверим, все ли с ним хорошо!

## Запускаем сервер и проверяем руками

Теперь запустим наш сервер и пройдем небольшой сценарий от лица игрока. Создадим героя, купим ему снаряжение и отправимся в экспедицию.

Все команды ниже выполняются из каталога проекта, где лежит `package.json`. Для запуска сервера выполним:

```bash
npm run build
node dist/labs/lab6/server.js
```

`npm run build` сначала просит tsoa собрать маршруты и контракт, затем компилирует TypeScript. По умолчанию сервер будет доступен по адресу `http://localhost:8080`. Слушает он `127.0.0.1`. Имя `localhost` обозначает ваш же компьютер. Для другого порта можно перед запуском задать переменную окружения `PORT`, а другой файл героев — через `GAME_SAVE_FILE`.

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

Создадим файл `tests/game-api.test.ts`:

```typescript
import {afterEach, beforeEach, expect, test} from "vitest";
import {mkdtempSync, rmSync} from "node:fs";
import {tmpdir} from "node:os";
import {join} from "node:path";
import {AddressInfo} from "node:net";
import type {TradeResponse} from "../labs/lab6/dto";
import {createApp} from "../labs/lab6/http";

let directory: string, base: string, server: ReturnType<typeof createApp>;
beforeEach(async () => {
    directory = mkdtempSync(join(tmpdir(),"game-api-"));
    server = createApp(join(directory,"heroes.json"));
    await new Promise<void>(resolve => server.listen(0,"127.0.0.1",resolve));
    base = "http://127.0.0.1:" + (server.address() as AddressInfo).port;
});
afterEach(async () => {
    await new Promise<void>(resolve => server.close(() => resolve()));
    rmSync(directory,{recursive:true,force:true});
});
function post(path: string, data: unknown) {
    return fetch(base+path,{method:"POST",headers:{"content-type":"application/json"},body:JSON.stringify(data)});
}
test("читаем созданного героя по Location", async () => {
    // Arrange
    const request = {name:"Маг Артур",heroClassCode:"mage"};
    // Act
    const created = await post("/api/v1/heroes",request);
    const location = created.headers.get("Location")!;
    const loaded = await fetch(base+location);
    // Assert
    expect(created.status).toBe(201);
    expect(location).toContain("%20");
    expect(loaded.status).toBe(200);
    expect(await loaded.json()).toEqual(await created.json());
});
test("отклоняем имя из пробелов", async () => {
    // Arrange
    const request = {name:" ",heroClassCode:"mage"};
    // Act
    const response = await post("/api/v1/heroes",request);
    // Assert
    expect(response.status).toBe(400);
    expect(await response.json()).toMatchObject({code:"VALIDATION_ERROR",fields:[{field:"name"}]});
});
test("продажа по неверному индексу сохраняет предмет", async () => {
    // Arrange
    const created = await post("/api/v1/heroes",{name:"Merlin",heroClassCode:"mage"});
    const path = created.headers.get("Location")!;
    const bought = await post(path+"/purchases",{itemCode:"chainmail"});
    // Act
    const response = await post(path+"/sales",{inventoryIndex:1});
    const current = await fetch(base+path);
    // Assert
    expect(response.status).toBe(400);
    expect(await response.json()).toMatchObject({code:"INVALID_INVENTORY_INDEX"});
    expect(await current.json()).toEqual((await bought.json() as TradeResponse).hero);
});
```

В первом тесте обратите внимание на второй запрос. Сервер сам указал путь к созданному герою в заголовке `Location`. Передадим его тестовому клиенту. Если сервер ошибется при кодировании пробела или кириллицы в имени "Маг Артур", тест обнаружит это при попытке прочитать героя.

Во втором тесте имя из одного пробела проходит разбор JSON, но нарушает правило валидации имени. Тестовый клиент получит ответ сервера и при статусе `400`. Поэтому в одном тесте мы можем проверить и статус, и причину ошибки в JSON через поле `code`.

В третьем тесте единственный предмет лежит под индексом 0. После отказа в продаже по индексу 1 снова запрашиваем героя и сравниваем его с ответом на покупку. Так тест проверяет и ошибку, и сохранность игрового состояния.

Как эти запросы попадают на наш сервер? В `beforeEach` создаем приложение и передаем в `listen` порт 0. Node.js выберет свободный порт, мы узнаем его через `server.address()` и отправим запрос через `fetch`. После каждого теста остановим сервер и удалим временную папку.

Запустим все тесты, включая предыдущие лабораторные. `npm test` сначала выполняет `tsoa spec-and-routes`, и только потом Vitest:

```bash
npm test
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
