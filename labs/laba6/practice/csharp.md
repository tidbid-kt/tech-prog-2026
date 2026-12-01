# Лаба 6 — практика на C#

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

Использовать мы для этого будем ASP.NET Core, который входит в .NET SDK, а также Swashbuckle. Он позволит нам автоматически документировать и удобно тестировать наш API.

Но сначала, по традиции, учтем неучтенное в предыдущих лабораторных работах, после чего спроектируем контракт нашего API, после этого напишем уже
полноценный HTTP-слой.

Код игры остается в `labs/lab3`, двигать ничего не нужно. Новую точку входа и классы API разместим в `labs/lab6`.

Новые и измененные классы ниже приведены целиком. Все пути указаны от папки проекта, в которой лежит `TechProgLabsSolutions.sln`. Например, точка входа будет в файле `labs/lab6/Program.cs`.

## Подготовка

Давайте в первую очередь чуть поправим то, как наш код выбрасывает исключения.

В консоли было достаточно показать игроку сообщение об ошибке. Теперь тот же ответ получит браузер. Если имя героя уже занято, он может предложить другое имя, а если не хватает золота — вернуть игрока в лавку.

Чтобы отличить один случай от другого, добавим в игру отдельные типы исключений. Тогда текст сообщения можно будет поменять, не затронув обработку ошибки.

### Улучшение исключений

В `labs/lab3/Core/GameErrors.cs` добавим три класса для ошибок игры. Начнем со случая, когда игрок пытается выбрать героя, которого нет в сохранениях.

```csharp
namespace Lab3.Core;

public sealed class HeroNotFoundException(string message) : ArgumentException(message);
```

При создании героя возможна обратная ситуация — имя уже занято. Для нее заведем второе исключение:

```csharp
public sealed class HeroNameTakenException(string message) : ArgumentException(message);
```

Третье исключение пригодится, когда герою не хватает золота на покупку:

```csharp
public sealed class InsufficientGoldException(string message) : InvalidOperationException(message);
```

Первые два исключения наследуются от `ArgumentException`, а ошибка нехватки золота — от `InvalidOperationException`. Поэтому существующие обработчики консоли продолжат их перехватывать. Эти ошибки могут возникнуть и при игре через консоль, так что HTTP-статус назначим позже, в обработчике ошибок API.

Супер, исключения добавили, теперь давайте их прокидывать.

Заменим ошибки в `GameFacade.GetHero` и `GameFacade.CreateHero`. Заодно при неизвестном коде тактики вернем тот же тип ошибки, что и при неизвестном коде класса. В `labs/lab3/GameServices/GameFacade.cs` получится что-то такое:

```csharp
using Lab3.Camp;
using Lab3.Core;
using Lab3.Combat;
using Lab3.Heroes;
using Lab3.Items;
using Lab3.World;
using Lab3.Tactics;
using Lab3.Events;
using Lab3.Progress;
using Lab3.Storage;
namespace Lab3.GameServices;
public sealed class GameFacade {
    private readonly ItemCatalog catalog = DefaultCatalog.Create();
    private readonly LocationRegistry registry;
    private readonly Merchant merchant;
    private readonly IHeroRepository heroes;
    private readonly GameEventPublisher events = new();
    private readonly ExpeditionJournal journal = new();
    public IReadOnlyList<ITactic> Tactics { get; } =
        [new BalancedTactic(), new AggressiveTactic(), new CautiousTactic()];
    public GameFacade(string saveFile) {
        registry = new LocationRegistry(
            [new Forest(catalog), new HauntedManor(catalog), new Crypt(catalog), new DragonLair(catalog)]);
        merchant = new Merchant(catalog, [
            DefaultCatalog.IronSword, DefaultCatalog.ElvenBow, DefaultCatalog.EmberStaff,
            DefaultCatalog.Chainmail, DefaultCatalog.PlateArmor
        ]);
        heroes = new CachingHeroRepository(new FileHeroRepository(saveFile, catalog));
        var achievements = new AchievementTracker();
        events.Subscribe(GameEventType.Victory, achievements);
        events.Subscribe(GameEventType.LevelUp, achievements);
        events.Subscribe(GameEventType.Victory, journal);
        events.Subscribe(GameEventType.Defeat, journal);
    }
    public IReadOnlyList<HeroClass> HeroClasses => HeroClass.Values;
    public IReadOnlyList<Item> GetStarterKit(string code) {
        var kit = HeroClass.ByCode(code).GetStarterKit(catalog);
        return [kit.CreateWeapon(), kit.CreateArmor()];
    }
    public IReadOnlyList<Location> Locations => registry.All;
    public Location GetLocation(string code) => registry.Get(code);
    public ITactic GetTactic(string code) => Tactics.FirstOrDefault(t => t.Code == code) ??
                                             throw new UnknownCodeException("Тактика", code);
    public IReadOnlyList<Item> Showcase => merchant.Showcase;
    public int GetSellPrice(Item item) => merchant.GetSellPrice(item);
    public IReadOnlyList<Hero> Heroes => heroes.FindAll();
    public Hero GetHero(string name) => heroes.FindByName(name) ??
                                        throw new HeroNotFoundException("Героя с именем " + name + " нет");
    public Hero CreateHero(string name, string code) {
        if (heroes.FindByName(name) is not null)
            throw new HeroNameTakenException("Герой с именем " + name + " уже есть");
        var heroClass = HeroClass.ByCode(code);
        var hero = new Hero.Builder()
                       .SetName(name)
                       .SetHeroClass(heroClass)
                       .SetStarterKit(heroClass.GetStarterKit(catalog))
                       .Build();
        heroes.Save(hero);
        return hero;
    }
    public ExpeditionReport Explore(string name, string locationCode, string tacticCode) {
        var hero = GetHero(name);
        var report = GetLocation(locationCode).Explore(hero, GetTactic(tacticCode));
        var result = report.Battle.Outcome == Outcome.Victory ? GameEventType.Victory : GameEventType.Defeat;
        events.Publish(new GameEvent(result, hero, report));
        if (report.Rewards.LevelsGained > 0)
            events.Publish(new GameEvent(GameEventType.LevelUp, hero, report));
        heroes.Save(hero);
        return report;
    }
    public Item Equip(string name, int index) {
        var hero = GetHero(name);
        var item = hero.Inventory[index];
        hero.Equip(item);
        heroes.Save(hero);
        return item;
    }
    public Item Buy(string name, string code) {
        var hero = GetHero(name);
        var item = merchant.Buy(hero, code);
        heroes.Save(hero);
        return item;
    }
    public int Sell(string name, int index) {
        var hero = GetHero(name);
        int price = merchant.Sell(hero, hero.Inventory[index]);
        heroes.Save(hero);
        return price;
    }
    public IReadOnlyList<ExpeditionReport> GetJournal(string name) => journal.GetEntries(name);
}
```

Так, хорошо, теперь исключение о нехватке золота.

В `Hero.SpendGold` используем ошибку нехватки золота. Проверка при этом не меняется. Еще вынесем прибавку к урону за уровень: она понадобится и при ударе, и когда игрок захочет посмотреть характеристики героя.

Полностью это изменение выглядит так в `labs/lab3/Heroes/Hero.cs`:

```csharp
using Lab3.Defense;
using Lab3.Progress;
using Lab3.Combat;
using Lab3.Items;
using Lab3.Kits;

namespace Lab3.Heroes;

public sealed class Hero : ICombatant {
    private const int MaxNameLength = 20;
    private const int StartingGold = 50;
    private const int HealthPerLevel = 15;
    private const int DamagePerLevel = 3;
    private const int ExperiencePerLevel = 100;

    private readonly List<Item> inventory = new();
    private readonly List<Achievement> achievements;
    private DamageHandler defense = null!;
    public IReadOnlyList<Achievement> Achievements => achievements.AsReadOnly();

    // конструктор приватный и принимает в себя билдера, из которого и берет значения полей
    private Hero(Builder builder) {
        Name = builder.Name!;
        HeroClass = builder.HeroClass!;
        Level = builder.Level;
        Gold = builder.Gold;
        Weapon = builder.Weapon!;
        Armor = builder.Armor!;
        Experience = builder.Experience;
        inventory.AddRange(builder.Inventory);
        achievements = builder.Achievements.Distinct().ToList();
        Rest();
    }

    // внутренний класс билдер - чтобы удобно и безопасно создавать героев
    public sealed class Builder {
        internal string? Name { get; private set; }

        internal HeroClass? HeroClass { get; private set; }

        internal Weapon? Weapon { get; private set; }

        internal Armor? Armor { get; private set; }

        // необязательные поля сразу получают значения по умолчанию
        internal int Level { get; private set; } = 1;

        internal int Gold { get; private set; } = StartingGold;

        internal int Experience { get; private set; }
        internal List<Item> Inventory { get; private set; } = new();
        internal List<Achievement> Achievements { get; private set; } = new();
        public Builder SetExperience(int value) {
            Experience = value;
            return this;
        }
        public Builder SetInventory(IEnumerable<Item> items) {
            Inventory = items.ToList();
            return this;
        }
        public Builder SetAchievements(IEnumerable<Achievement> items) {
            Achievements = items.ToList();
            return this;
        }

        public Builder SetName(string name) {
            Name = name;
            return this;
        }

        public Builder SetHeroClass(HeroClass heroClass) {
            HeroClass = heroClass;
            return this;
        }

        public Builder SetWeapon(Weapon weapon) {
            Weapon = weapon;
            return this;
        }

        public Builder SetArmor(Armor armor) {
            Armor = armor;
            return this;
        }

        // берет оружие и броню из стартового набора
        public Builder SetStarterKit(IStarterKitFactory starterKit) {
            Weapon = starterKit.CreateWeapon();
            Armor = starterKit.CreateArmor();
            return this;
        }

        public Builder SetLevel(int level) {
            Level = level;
            return this;
        }

        public Builder SetGold(int gold) {
            Gold = gold;
            return this;
        }

        // перед созданием героя проверяем, что все обязательные поля заполнены корректно
        public Hero Build() {
            if (string.IsNullOrWhiteSpace(Name)) {
                throw new ArgumentException("У героя должно быть имя");
            }
            if (Name.Length > MaxNameLength) {
                throw new ArgumentException($"Имя героя не может быть длиннее {MaxNameLength} символов");
            }
            if (HeroClass is null) {
                throw new ArgumentException("Не выбран класс героя");
            }
            if (Weapon is null || Armor is null) {
                throw new ArgumentException("Герою нужны оружие и броня");
            }
            if (Level < 1) {
                throw new ArgumentException("Уровень героя не может быть меньше 1");
            }
            if (Gold < 0) {
                throw new ArgumentException("Золота не может быть меньше нуля");
            }

            if (Experience < 0)
                throw new ArgumentException("Опыт не может быть отрицательным");
            return new Hero(this);
        }
    }

    // свойства героя: читать их можно снаружи, а менять - только самому герою

    public string Code => HeroClass.Code;

    public string Name { get; }

    public HeroClass HeroClass { get; }

    public int LevelDamageBonus => (Level - 1) * DamagePerLevel;
    public int Level { get; private set; }

    public int Experience { get; private set; }

    public int ExperienceToNextLevel => Level * ExperiencePerLevel;

    public int Gold { get; private set; }

    public int Health { get; private set; }

    public int MaxHealth => HeroClass.BaseHealth + (Level - 1) * HealthPerLevel;

    public bool IsAlive => Health > 0;

    public Weapon Weapon { get; private set; }

    public Armor Armor { get; private set; }

    public IReadOnlyList<Item> Inventory => inventory.AsReadOnly();

    public Hit RollDamage() {
        Hit hit = Weapon.RollDamage();
        return hit with { Damage = hit.Damage + LevelDamageBonus };
    }

    public Damage ReceiveHit(int amount) {
        Damage damage = new(amount);
        defense.Handle(damage);
        Health = Math.Max(0, Health - damage.Amount);
        return damage;
    }

    // поведение героя между экспедициями

    // перед каждой экспедицией герой успевает отдохнуть
    public void Rest() {
        Health = MaxHealth;
        defense = HeroClass.CreateDefense(Armor, Level);
    }

    // начисляет опыт, возвращает количество полученных уровней
    public int GainExperience(int amount) {
        Experience += amount;
        int levelsGained = 0;
        while (Experience >= ExperienceToNextLevel) {
            Experience -= ExperienceToNextLevel;
            Level++;
            levelsGained++;
        }

        return levelsGained;
    }

    public void AddGold(int amount) {
        Gold += amount;
    }

    public void SpendGold(int amount) {
        if (amount > Gold) {
            throw new Lab3.Core.InsufficientGoldException($"Не хватает золота: нужно {amount}, есть {Gold}");
        }

        Gold -= amount;
    }

    public void AddItem(Item item) {
        inventory.Add(item);
    }

    public void RemoveItem(Item item) {
        if (!inventory.Remove(item)) {
            throw new ArgumentException($"В инвентаре нет предмета {item.Name}");
        }
    }

    // экипирует предмет из инвентаря, снятый предмет возвращается в инвентарь
    public void Equip(Item item) {
        switch (item) {
        case Weapon newWeapon:
            RemoveItem(newWeapon);
            inventory.Add(Weapon);
            Weapon = newWeapon;
            break;
        case Armor newArmor:
            RemoveItem(newArmor);
            inventory.Add(Armor);
            Armor = newArmor;
            defense = HeroClass.CreateDefense(Armor, Level);
            break;
        default:
            throw new ArgumentException($"Предмет нельзя экипировать: {item.Name}");
        }
    }
    public bool Unlock(Achievement achievement) {
        if (achievements.Contains(achievement))
            return false;
        achievements.Add(achievement);
        return true;
    }
}
```

### Защита героя на текущем уровне

Сколько у мага шансов уклониться от удара? На первом уровне — никаких, а с третьего — 10%. Игра уже учитывает это в бою. Теперь эти же числа понадобятся в интерфейсе, когда игрок откроет характеристики героя.

Откроем `labs/lab3/Heroes/HeroClass.cs`. Вынесем расчет из `CreateDefense` в методы `Evasion` и `Barrier`. Целиком класс будет выглядеть так:

```csharp
using Lab3.Defense;
using Lab3.Core;
using Lab3.Items;
using Lab3.Kits;

namespace Lab3.Heroes;

// перечисление (enum) в C# не может хранить данные, поэтому классы героя - это
// набор заранее созданных объектов, а создать новые снаружи нельзя: конструктор приватный
public sealed class HeroClass {
    // лямбда - функция, которая создает фабрику стартового снаряжения
    public static readonly HeroClass Warrior =
        new("warrior", "Воин", 120, catalog => new WarriorKitFactory(catalog));
    public static readonly HeroClass Ranger =
        new("ranger", "Следопыт", 100, catalog => new RangerKitFactory(catalog));
    public static readonly HeroClass Mage = new("mage", "Маг", 85, catalog => new MageKitFactory(catalog));

    // все классы героя по порядку
    public static readonly IReadOnlyList<HeroClass> Values = [Warrior, Ranger, Mage];

    private readonly Func<ItemCatalog, IStarterKitFactory> starterKit;

    private HeroClass(string code, string displayName, int baseHealth,
                      Func<ItemCatalog, IStarterKitFactory> starterKit) {
        Code = code;
        DisplayName = displayName;
        BaseHealth = baseHealth;
        this.starterKit = starterKit;
    }

    public string Code { get; }

    public string DisplayName { get; }

    public int BaseHealth { get; }

    public static HeroClass ByCode(string code) {
        return Values.FirstOrDefault(heroClass => heroClass.Code == code) ??
               throw new UnknownCodeException("Класс героя", code);
    }

    // каждый класс сам знает свою фабрику стартового снаряжения
    public IStarterKitFactory GetStarterKit(ItemCatalog catalog) {
        return starterKit(catalog);
    }
    public double Evasion(int level = 1) {
        if (this == Ranger) return 0.15;
        return this == Mage && level >= 3 ? 0.10 : 0;
    }
    public int Barrier(int level = 1) {
        if (this == Mage) return 30;
        if (this == Warrior && level >= 3) return 20;
        return this == Ranger && level >= 5 ? 15 : 0;
    }
    public DamageHandler CreateDefense(Armor armor, int level) {
        double evasion = Evasion(level);
        int barrier = Barrier(level);
        DamageHandler armorHandler = new ArmorHandler(armor.Defense), first = armorHandler;
        if (evasion > 0) {
            first = new EvasionHandler(evasion);
            first.SetNext(armorHandler);
        }
        if (barrier > 0)
            armorHandler.SetNext(new BarrierHandler(barrier));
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

Добавим свойство `CriticalChance` в `labs/lab3/Items/Bow.cs`. Оно только читает характеристику и отдает ее вовне, что-то такое:

```csharp
using Lab3.Combat;
using Lab3.Core;

namespace Lab3.Items;

public sealed class Bow : Weapon
{
    private const int CriticalMultiplier = 2;

    public double CriticalChance => criticalChance;
    private readonly double criticalChance;

    public Bow(string code, string name, int basePrice, int damage, double criticalChance)
        : base(code, name, basePrice, damage)
    {
        this.criticalChance = criticalChance;
    }

    private Bow(Bow source)
        : base(source)
    {
        criticalChance = source.criticalChance;
    }

    public override string Description => $"урон {Damage}, шанс крита {Math.Round(criticalChance * 100)}%";

    public override Hit RollDamage()
    {
        if (Dice.Instance.Chance(criticalChance))
        {
            return new Hit(Damage * CriticalMultiplier, true);
        }

        return new Hit(Damage, false);
    }

    public override Bow Copy()
    {
        return new Bow(this);
    }
}
```

У посоха в `labs/lab3/Items/Staff.cs` минимальный и максимальный урон уже вычисляются. Сделаем их доступными снаружи. Сами формулы не меняем. Получается так:

```csharp
using Lab3.Combat;
using Lab3.Core;

namespace Lab3.Items;

// урон посоха непредсказуем: он может быть как больше, так и меньше базового
public sealed class Staff : Weapon
{
    private readonly double scatter;

    public Staff(string code, string name, int basePrice, int damage, double scatter)
        : base(code, name, basePrice, damage)
    {
        this.scatter = scatter;
    }

    private Staff(Staff source)
        : base(source)
    {
        scatter = source.scatter;
    }

    public override string Description => $"урон {MinDamage}-{MaxDamage}";

    public int MinDamage => (int)Math.Round(Damage * (1 - scatter), MidpointRounding.AwayFromZero);

    public int MaxDamage => (int)Math.Round(Damage * (1 + scatter), MidpointRounding.AwayFromZero);

    public override Hit RollDamage()
    {
        return new Hit(Dice.Instance.Roll(MinDamage, MaxDamage), false);
    }

    public override Staff Copy()
    {
        return new Staff(this);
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

Опишем API с помощью **OpenAPI**. В описании будут адреса, методы, параметры запросов и возможные ответы. Когда напишем контроллеры и DTO, Swashbuckle соберет по ним это описание и опубликует по адресу `/openapi`.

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

## Подключаем ASP.NET Core

Давайте переходить к реализации! Для начала подключим нужные зависимости (они помогут нам запустить наш сервер, не будем же мы с нуля его писать).

Рядом с консольной игрой создадим веб-проект `labs/lab6/Lab6.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup><ProjectReference Include="../lab3/Lab3.csproj" /></ItemGroup>
  <ItemGroup>
    <PackageReference Include="Swashbuckle.AspNetCore" Version="11.0.1" />
  </ItemGroup>
</Project>
```

SDK `Microsoft.NET.Sdk.Web` подключит ASP.NET Core. Ссылка `ProjectReference` даст нам доступ к игровым классам третьей лабы. После сохранения проекта выполним `dotnet restore labs/lab6` из папки с решением.

Swashbuckle читает уже зарегистрированные маршруты и DTO и собирает по ним OpenAPI. Рядом он же отдает Swagger UI.

Для этой практики используем Swashbuckle версии 11.0.1. Она рассчитана на .NET 10.

А как же наши файловые сохранения? За них по-прежнему отвечает репозиторий из третьей лабы. Переписывать хранилище на другой сериализатор не будем, пусть остается как есть.

Отлично, зависимости подключили, теперь давайте приступим к написанию кода.

## Описываем запросы и ответы

### DTO запросов

В `labs/lab6/Dto.cs` сгруппируем DTO запросов, чтобы не заводить отдельный файл на каждый небольшой запрос. В этот же файл чуть дальше добавим DTO ответов.

При этом у каждого запроса будет свой тип, например `CreateHeroRequest` для создания героя и `PurchaseRequest` для покупки предмета.

```csharp
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;

namespace Lab6;

public record CreateHeroRequest(
    [property: Required]
    [property: MaxLength(20)]
    [property: RegularExpression(@"[\p{L}\p{N} _-]+")]
    [property: Description("Уникальное имя героя")]
    string? Name,
    [property: Required]
    [property: Description("Код класса")]
    string? HeroClassCode
);

public record PurchaseRequest(
    [property: Required]
    [property: Description("Код предмета")]
    string? ItemCode
);

public record InventoryRequest(
    [property: Required]
    [property: Range(0, int.MaxValue)]
    [property: Description("Индекс предмета в полученном инвентаре, начиная с нуля")]
    int? InventoryIndex
);

public record ExpeditionRequest(
    [property: Required]
    [property: Description("Код локации")]
    string? LocationCode,
    [property: Required]
    [property: Description("Код тактики")]
    string? TacticCode
);
```

При продаже и экипировке клиент передает `inventoryIndex` — позицию предмета в текущем инвентаре. Отсчет начинается с нуля.

Правила для полей запроса задаем атрибутами. `[Required]` помечает поле обязательным, `[MaxLength]` и `[RegularExpression]` ограничивают имя, а `[Range]` задает нижнюю границу индекса. Для индекса берем `int?`, а не `int`: если клиент пропустит поле, значение будет `null`, а не нулем. Ноль — это первый предмет в инвентаре, и продавать его из-за пропущенного поля нельзя.

В `[Description]` указываем описание поля для Swagger UI. Например, в документации будет видно, что при покупке нужно передать `itemCode`. Саму проверку непустой строки сделаем перед вызовом игрового метода: атрибуты описывают контракт, а пустая строка из пробелов все равно не должна пройти.

В C# пишем `ItemCode`, а клиент передает `itemCode`. При записи DTO в ответ ASP.NET Core по умолчанию использует camelCase. Swashbuckle берет те же имена.

Супер, DTO запросов определили, теперь давайте определим DTO ответов нашего сервера.

### DTO ответов

Аналогично добавим DTO ответов в `labs/lab6/Dto.cs`. Тут будут определены те данные, которые сервер возвращает клиентам на их запросы. Продолжим тот же файл, получится что-то вот такое:

```csharp
public record EnchantmentResponse(
    string Code,
    string Name,
    int BonusDamage,
    double BonusDefense,
    int BonusPrice
);

public record ItemResponse(
    string Code,
    string Name,
    [property: Description("weapon или armor")]
    string Type,
    string Description,
    int Price,
    int SellPrice,
    int? Damage,
    int? MinDamage,
    int? MaxDamage,
    double? CriticalChance,
    double? Defense,
    EnchantmentResponse[] Enchantments
);

public record InventoryEntryResponse(
    int InventoryIndex,
    ItemResponse Item
);

public record AchievementResponse(
    string Code,
    string Name,
    string Description
);

public record HeroResponse(
    string Name,
    string HeroClassCode,
    string HeroClassName,
    int Level,
    int LevelDamageBonus,
    double Evasion,
    int Barrier,
    int Health,
    int MaxHealth,
    int Experience,
    int ExperienceToNextLevel,
    int Gold,
    ItemResponse Weapon,
    ItemResponse Armor,
    InventoryEntryResponse[] Inventory,
    AchievementResponse[] Achievements
);

public record HeroClassResponse(
    string Code,
    string Name,
    int BaseHealth,
    double Evasion,
    int Barrier,
    ItemResponse[] StarterKit
);

public record LocationResponse(
    string Code,
    string Name,
    int RecommendedLevel
);

public record TacticResponse(
    string Code,
    string Name,
    string Description
);

public record TradeResponse(
    ItemResponse Item,
    int GoldChange,
    HeroResponse Hero
);

public record EquipmentChangeResponse(
    ItemResponse Item,
    HeroResponse Hero
);

public record ParticipantResponse(
    string Code,
    string Name,
    int MaxHealth
);

public record BattleEventResponse(
    int Round,
    string Type,
    string Source,
    string Target,
    int Amount,
    int TargetHealthAfter
);

public record BattleResponse(
    ParticipantResponse Hero,
    ParticipantResponse Enemy,
    string Outcome,
    BattleEventResponse[] Events
);

public record RewardsResponse(
    int Experience,
    int Gold,
    ItemResponse[] Loot,
    int LevelsGained
);

public record ExpeditionResponse(
    string Seed,
    string LocationCode,
    string TacticCode,
    BattleResponse Battle,
    RewardsResponse Rewards
);

public record ExpeditionResultResponse(
    ExpeditionResponse Expedition,
    HeroResponse Hero
);
```

Тут значения полей уже задает наша игра. Например, в поле `type` предмета клиент получит `weapon` или `armor`. В `[Description]` на поле `Type` так и напишем, Swagger UI покажет эту подпись.

Сами ответы мы формируем исходя из того, что нам важно видеть именно на клиенте. И мы всегда можем их подправить, если поймем, что чего-то 
не хватает. При этом трогать сам код игры нам не придется, потому что маппинг из доменных объектов игры в наши DTO будет выполняться в отдельном слое (его напишем чуть дальше).

А пока давайте определим DTO для ошибок, которые могут возникать в нашей игре. Добавим в конец `labs/lab6/Dto.cs` еще два типа:

```csharp
public record FieldError(
    string Field,
    string Message
);

public record ApiError(
    string Code,
    string Message,
    FieldError[] Fields
);
```

`code` нужен браузеру для обработки ошибки, а `message` можно показать игроку.

### Преобразование игровых объектов в DTO

Допустим, клиент запросил данные героя. Фасад вернет нам объект `Hero`, а клиенту мы обещали `HeroResponse`. Давайте напишем в `labs/lab6/ApiMapper.cs` маппер, который соберет такой ответ:

```csharp
using Lab3.GameServices;
using Lab3.Heroes;
using Lab3.Items;
using Lab3.World;
using Lab3.Combat;
using Lab3.Tactics;
using Lab3.Progress;
using System.Text.Json;
namespace Lab6;
public class ApiMapper(GameFacade game) {
    public EnchantmentResponse ToEnchantment(Enchantment x) {
        return new EnchantmentResponse(x.Code, x.Name, x.BonusDamage, x.BonusDefense, x.BonusPrice);
    }

    public ItemResponse ToItem(Item x) {
        int? damage = (x as Weapon)?.Damage;
        return new ItemResponse(
            x.Code,
            x.Name,
            damage is null ? "armor" : "weapon",
            x.Description,
            x.Price,
            game.GetSellPrice(x),
            damage,
            (x as Staff)?.MinDamage ?? damage,
            (x as Staff)?.MaxDamage ?? damage,
            (x as Bow)?.CriticalChance,
            (x as Armor)?.Defense,
            x.Enchantments.Select(ToEnchantment).ToArray()
        );
    }

    public AchievementResponse ToAchievement(Achievement x) {
        return new AchievementResponse(x.Code, x.DisplayName, x.Description);
    }

    public HeroResponse ToHero(Hero x) {
        return new HeroResponse(
            x.Name,
            x.HeroClass.Code,
            x.HeroClass.DisplayName,
            x.Level,
            x.LevelDamageBonus,
            x.HeroClass.Evasion(x.Level),
            x.HeroClass.Barrier(x.Level),
            x.Health,
            x.MaxHealth,
            x.Experience,
            x.ExperienceToNextLevel,
            x.Gold,
            ToItem(x.Weapon),
            ToItem(x.Armor),
            x.Inventory.Select((value, index) => new InventoryEntryResponse(index, ToItem(value))).ToArray(),
            x.Achievements.Select(ToAchievement).ToArray()
        );
    }

    public HeroClassResponse ToHeroClass(HeroClass x) {
        return new HeroClassResponse(
            x.Code,
            x.DisplayName,
            x.BaseHealth,
            x.Evasion(),
            x.Barrier(),
            game.GetStarterKit(x.Code).Select(ToItem).ToArray()
        );
    }

    public LocationResponse ToLocation(Location x) {
        return new LocationResponse(x.Code, x.DisplayName, x.RecommendedLevel);
    }

    public TacticResponse ToTactic(ITactic x) {
        return new TacticResponse(x.Code, x.DisplayName, x.Description);
    }

    public ParticipantResponse ToParticipant(Participant x) {
        return new ParticipantResponse(x.Code, x.Name, x.MaxHealth);
    }

    public BattleEventResponse ToEvent(BattleEvent x) {
        return new BattleEventResponse(x.Round,
                    JsonNamingPolicy.SnakeCaseLower.ConvertName(x.Type.ToString()),
                    JsonNamingPolicy.SnakeCaseLower.ConvertName(x.Source.ToString()),
                    JsonNamingPolicy.SnakeCaseLower.ConvertName(x.Target.ToString()),
                    x.Amount,
                    x.TargetHealthAfter);
    }

    public BattleResponse ToBattle(BattleReport x) {
        return new BattleResponse(
            ToParticipant(x.Hero),
            ToParticipant(x.Enemy),
            x.Outcome.ToString().ToLowerInvariant(),
            x.Events.Select(ToEvent).ToArray()
        );
    }

    public RewardsResponse ToRewards(Rewards x) {
        return new RewardsResponse(x.Experience, x.Gold, x.Loot is null ? [] : [ToItem(x.Loot)], x.LevelsGained);
    }

    public TradeResponse ToTradeResponse(Item item, int goldChange, HeroResponse hero) =>
        new(ToItem(item), goldChange, hero);

    public EquipmentChangeResponse ToEquipmentChangeResponse(Item item, HeroResponse hero) =>
        new(ToItem(item), hero);

    public ExpeditionResultResponse ToExpeditionResultResponse(ExpeditionReport report, HeroResponse hero) =>
        new(ToExpedition(report), hero);

    public ExpeditionResponse ToExpedition(ExpeditionReport x) {
        return new ExpeditionResponse(
            x.Seed.ToString(System.Globalization.CultureInfo.InvariantCulture),
            x.LocationCode,
            x.TacticCode,
            ToBattle(x.Battle),
            ToRewards(x.Rewards)
        );
    }
}
```

Из зависимостей у нашего маппера только фасад, он нужен, чтобы получить цену продажи предмета, а не высчитывать ее самому. Через него же получим стартовый комплект класса героя.

В остальном класс самодостаточный, в нем довольно много логики подгонки объектов разных классов под один DTO (чего стоит только `ItemResponse`),
однако это необходимое зло, ради простоты нашего API.

Между прочим, часть этой прямо скажем довольно унылой работы по маппингу одних объектов в другие можно поручить библиотеке, особенно если у доменных классов и DTO совпадают почти все поля.

Например, библиотека AutoMapper умеет сопоставлять свойства по именам. Если имена расходятся, правило можно задать отдельно. Подробнее про настройку таких преобразований — [в руководстве AutoMapper](https://docs.automapper.io/en/stable/Getting-started.html).

Ладно, с этим закончили, теперь мы умеем преобразовывать объекты из нашей игры в ответы клиентам, осталось написать сервис, который будет
вызывать игровые методы через фасад, а наружу отдавать наши DTO.

## Добавляем API-сервис

Перед созданием сервиса давайте заведем исключение под случай, когда под переданным индексом нет предмета.

Разместим эту ошибку в `labs/lab6/GameApiService.cs`:

```csharp
using Lab3.GameServices;
namespace Lab6;
public sealed class InventoryIndex() : Exception("Нет предмета с таким индексом");
```

Отлично, теперь давайте напишем сам `GameApiService`. Через него контроллеры будут обращаться к игровому фасаду. 

Например, при продаже предмета этот сервис проверит запрос, вызовет метод фасада для продажи предмета и вернет результат вместе с обновленными данными героя.

Получим что-то вот такое:

```csharp
public class GameApiService(GameFacade game) {
    private readonly ApiMapper mapper = new(game);
    private readonly object gate = new();

    public HeroClassResponse[] Classes() {
        lock (gate) {
            return game.HeroClasses.Select(mapper.ToHeroClass).ToArray();
        }
    }

    public LocationResponse[] Locations() {
        lock (gate) {
            return game.Locations.Select(mapper.ToLocation).ToArray();
        }
    }

    public TacticResponse[] Tactics() {
        lock (gate) {
            return game.Tactics.Select(mapper.ToTactic).ToArray();
        }
    }

    public ItemResponse[] Shop() {
        lock (gate) {
            return game.Showcase.Select(mapper.ToItem).ToArray();
        }
    }

    public HeroResponse[] Heroes() {
        lock (gate) {
            return game.Heroes.Select(mapper.ToHero).ToArray();
        }
    }

    public HeroResponse Create(CreateHeroRequest q) {
        lock (gate) {
            var created = game.CreateHero(q.Name!, q.HeroClassCode!);
            return mapper.ToHero(created);
        }
    }

    public HeroResponse Hero(string name) {
        lock (gate) {
            return mapper.ToHero(game.GetHero(name));
        }
    }

    public TradeResponse Buy(string name, PurchaseRequest q) {
        lock (gate) {
            var item = game.Buy(name, q.ItemCode!);
            return mapper.ToTradeResponse(item, -item.Price, Hero(name));
        }
    }

    private Lab3.Items.Item CheckInventory(string name, InventoryRequest q) {
        var h = game.GetHero(name);
        var index = q.InventoryIndex!.Value;
        if (index < 0 || index >= h.Inventory.Count) throw new InventoryIndex();
        return h.Inventory[index];
    }

    public TradeResponse Sell(string name, InventoryRequest q) {
        lock (gate) {
            var item = CheckInventory(name, q);
            var price = game.Sell(name, q.InventoryIndex!.Value);
            return mapper.ToTradeResponse(item, price, Hero(name));
        }
    }

    public EquipmentChangeResponse Equip(string name, InventoryRequest q) {
        lock (gate) {
            CheckInventory(name, q);
            var item = game.Equip(name, q.InventoryIndex!.Value);
            return mapper.ToEquipmentChangeResponse(item, Hero(name));
        }
    }

    public ExpeditionResultResponse Explore(string name, ExpeditionRequest q) {
        lock (gate) {
            var report = game.Explore(name, q.LocationCode!, q.TacticCode!);
            return mapper.ToExpeditionResultResponse(report, Hero(name));
        }
    }

    public ExpeditionResponse[] Journal(string name) {
        lock (gate) {
            game.GetHero(name);
            return game.GetJournal(name).Select(mapper.ToExpedition).ToArray();
        }
    }
}
```

В целом наш сервис это просто прослойка над фасадом. С небольшой дополнительной логикой при продаже предмета из инвентаря. Блокировка `gate` внутри его методов защищает игровое состояние до конца операции, включая сборку ответа.

При запуске зарегистрируем один экземпляр через `AddSingleton`. ASP.NET Core найдет его по типу аргумента обработчика и передаст в маршрут. Так сервис привязан к экземпляру приложения.

Хорошо, сервис написан, переходим к контроллерам, которые будут принимать запросы клиентов.

## Пишем HTTP-контроллеры

Разобьем обработчики на три группы. Начнем с игрового каталога, затем добавим создание и чтение героев, а под конец займемся игровыми действиями.

### Игровой каталог

Из каталога клиент узнает, какие классы героев, локации и тактики доступны игроку и что можно купить в магазине.

Создадим `labs/lab6/Controllers.cs`. Маршруты остаются теми же. К каждому добавим имя группы и краткое описание: Swashbuckle перенесет их в OpenAPI. `Produces` описывает успешный ответ и ошибки, которые Swagger UI должен показать.

```csharp
namespace Lab6;

public static class Controllers {
    public static void Register(WebApplication app) {
        Catalog(app);
        Heroes(app);
        Gameplay(app);
    }

    private static void Catalog(WebApplication app) {
        const string tag = "Игровой каталог";
        app.MapGet("/api/v1/hero-classes", (GameApiService game) => {
            return game.Classes();
        }).Described(tag, "Классы героев и стартовое снаряжение").Produces<HeroClassResponse[]>();
        app.MapGet("/api/v1/locations", (GameApiService game) => {
            return game.Locations();
        }).Described(tag, "Локации и рекомендуемые уровни").Produces<LocationResponse[]>();
        app.MapGet("/api/v1/tactics", (GameApiService game) => {
            return game.Tactics();
        }).Described(tag, "Тактики боя").Produces<TacticResponse[]>();
        app.MapGet("/api/v1/shop/items", (GameApiService game) => {
            return game.Shop();
        }).Described(tag, "Ассортимент магазина").Produces<ItemResponse[]>();
    }
```

Через `MapGet` указываем адрес и функцию, которую нужно вызвать при GET-запросе. Например, список локаций будет доступен по адресу `/api/v1/locations`. Возвращаемое значение отправим в теле HTTP-ответа в виде JSON. Как раз то, что нам и надо!

`Described` — короткий общий хвост: группа операций, краткое описание и ответ `500` с `ApiError`. Его допишем в конец того же файла чуть ниже.

Хорошо, с каталогом разобрались, переходим к героям.

### Герои

В том же файле добавим обработчики для создания и чтения героев:

```csharp
    private static void Heroes(WebApplication app) {
        const string tag = "Герои";
        app.MapGet("/api/v1/heroes", (GameApiService game) => {
            return game.Heroes();
        }).Described(tag, "Список героев").Produces<HeroResponse[]>();
        app.MapPost("/api/v1/heroes", (GameApiService game, CreateHeroRequest body) => {
            RequestFields.Check(body);
            var hero = game.Create(body);
            return Results.Created("/api/v1/heroes/" + Uri.EscapeDataString(hero.Name), hero);
        }).Described(tag, "Создать героя")
            .Produces<HeroResponse>(StatusCodes.Status201Created)
            .Produces<ApiError>(StatusCodes.Status400BadRequest)
            .Produces<ApiError>(StatusCodes.Status409Conflict);
        app.MapGet("/api/v1/heroes/{heroName}", (GameApiService game, string heroName) => {
            return game.Hero(heroName);
        }).Described(tag, "Герой, инвентарь, экипировка и достижения")
            .Produces<HeroResponse>()
            .Produces<ApiError>(StatusCodes.Status404NotFound);
    }
```

В пути `/api/v1/heroes/{heroName}` часть `{heroName}` — это переменная пути.

Например, при запросе `GET /api/v1/heroes/Arthur` в аргумент игрового сервиса попадет имя `Arthur`. ASP.NET Core подставляет значение переменной пути в параметр `heroName` по его имени. Подробнее о параметрах пути можно почитать [в документации OpenAPI](https://spec.openapis.org/oas/v3.1.1.html#path-templating).

Откуда возьмется DTO при создании героя? ASP.NET Core прочитает JSON из тела запроса и передаст в метод готовый `CreateHeroRequest`. `RequestFields.Check` проверит поля до вызова игрового метода. Если клиент передаст имя из одних пробелов, до фасада запрос не дойдет.

При создании героя вернем статус `201` и заполним заголовок `Location`. Адрес строим через `Uri.EscapeDataString`, чтобы кириллица и пробелы корректно кодировались. В `Produces` для Swagger UI указан ответ `201`, а также возможные ответы `400` и `409` с телом `ApiError`. Для остальных успешных запросов нам хватит ответа с JSON и статусом `200`.

### Игровые действия

Остались игровые действия. Добавим сюда покупку и продажу предметов, смену экипировки и походы в экспедицию.

В целом, опять же, общая структура похожая. Допишем `labs/lab6/Controllers.cs`:

```csharp
    private static void Gameplay(WebApplication app) {
        const string tag = "Игра";
        app.MapPost("/api/v1/heroes/{heroName}/purchases", (GameApiService game, string heroName, PurchaseRequest body) => {
            RequestFields.Check(body);
            return game.Buy(heroName, body);
        }).Played(tag, "Купить предмет").Produces<TradeResponse>()
            .Produces<ApiError>(StatusCodes.Status409Conflict);
        app.MapPost("/api/v1/heroes/{heroName}/sales", (GameApiService game, string heroName, InventoryRequest body) => {
            RequestFields.Check(body);
            return game.Sell(heroName, body);
        }).Played(tag, "Продать предмет из инвентаря").Produces<TradeResponse>()
            .Produces<ApiError>(StatusCodes.Status400BadRequest);
        app.MapPost("/api/v1/heroes/{heroName}/equipment-changes", (GameApiService game, string heroName, InventoryRequest body) => {
            RequestFields.Check(body);
            return game.Equip(heroName, body);
        }).Played(tag, "Экипировать предмет").Produces<EquipmentChangeResponse>()
            .Produces<ApiError>(StatusCodes.Status400BadRequest);
        app.MapPost("/api/v1/heroes/{heroName}/expeditions", (GameApiService game, string heroName, ExpeditionRequest body) => {
            RequestFields.Check(body);
            return game.Explore(heroName, body);
        }).Played(tag, "Провести экспедицию").Produces<ExpeditionResultResponse>();
        app.MapGet("/api/v1/heroes/{heroName}/expeditions", (GameApiService game, string heroName) => {
            return game.Journal(heroName);
        }).Played(tag, "Журнал экспедиций").Produces<ExpeditionResponse[]>();
    }

    private static RouteHandlerBuilder Described(this RouteHandlerBuilder route, string tag, string summary) =>
        route.WithTags(tag).WithSummary(summary).Produces<ApiError>(StatusCodes.Status500InternalServerError);

    private static RouteHandlerBuilder Played(this RouteHandlerBuilder route, string tag, string summary) =>
        route.Described(tag, summary).Produces<ApiError>(StatusCodes.Status404NotFound);
}
```

`Played` добавляет к описанию каталога еще и ответ `404`: все эти операции относятся к конкретному герою. `WithTags` дает в Swagger UI группы "Игровой каталог", "Герои" и "Игра".

У всех методов имя героя приходит из общего пути `/api/v1/heroes/{heroName}`. Контроллер передает его в `GameApiService` вместе с данными запроса.

Хорошо, контроллеры написаны, но вот логики обработки ошибок для нашего HTTP API у нас пока нет. Давайте исправлять.

## Обрабатываем ошибки в одном месте

Чтобы не писать одинаковую обработку ошибок в каждом контроллере, добавим общий обработчик для HTTP-слоя. В этом же файле проверим поля уже разобранного DTO. В `labs/lab6/Http.cs` получится что-то такое:

```csharp
using System.Text.RegularExpressions;
using Lab3.Core;

namespace Lab6;

public sealed class InvalidField(string key) : Exception("Проверьте значение поля " + key) {
    public string Field => key;
}

public static class RequestFields {
    private static readonly Regex HeroName = new(@"\A[\p{L}\p{N} _-]{1,20}\z", RegexOptions.CultureInvariant);

    public static string Text(string? value, string key, bool heroName = false) {
        if (string.IsNullOrWhiteSpace(value) || (heroName && !HeroName.IsMatch(value))) throw new InvalidField(key);
        return value;
    }

    public static int Index(int? value) {
        if (value is null or < 0) throw new InvalidField("inventoryIndex");
        return value.Value;
    }

    public static void Check(CreateHeroRequest body) {
        Text(body.Name, "name", heroName: true);
        Text(body.HeroClassCode, "heroClassCode");
    }

    public static void Check(PurchaseRequest body) => Text(body.ItemCode, "itemCode");

    public static void Check(InventoryRequest body) {
        Index(body.InventoryIndex);
    }

    public static void Check(ExpeditionRequest body) {
        Text(body.LocationCode, "locationCode");
        Text(body.TacticCode, "tacticCode");
    }
}

public static class ApiErrors {
    public static async Task Handle(HttpContext context, Func<Task> next) {
        try { await next(); }
        catch (Exception e) {
            var (status,code) = e switch {
                InvalidField => (400,"VALIDATION_ERROR"),
                UnknownCodeException => (400,"UNKNOWN_CODE"),
                InventoryIndex => (400,"INVALID_INVENTORY_INDEX"),
                HeroNotFoundException => (404,"HERO_NOT_FOUND"),
                HeroNameTakenException => (409,"HERO_NAME_TAKEN"),
                InsufficientGoldException => (409,"INSUFFICIENT_GOLD"),
                _ => (500,"INTERNAL_ERROR")
            };
            if (status == 500) Console.Error.WriteLine(e);
            var message = status == 500 ? "Не удалось выполнить запрос"
                : e.Message;
            FieldError[] fields = e is InvalidField invalid ? [new(invalid.Field,message)] : [];
            context.Response.StatusCode = status;
            await context.Response.WriteAsJsonAsync(new ApiError(code,message,fields));
        }
    }
}
```

В `ApiErrors.Handle` определяем причину по типу исключения и возвращаем соответствующий `ApiError`. Для ошибок валидации отдельная логика: кладем имя поля и причину в `fields`. Например, для пустого имени там окажется `name`. При ошибках игры, скажем при нехватке золота, список останется пустым.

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

До этого мы запускали игру через терминал. Теперь добавим отдельную точку входа, которая запустит наш HTTP-сервер. Для сборки приложения чуть ниже определим `GameApplication.Build`. Получится что-то такое в `labs/lab6/Program.cs`:

```csharp
var file = Environment.GetEnvironmentVariable("GAME_SAVE_FILE") ?? "saves/api-heroes.json";
var port = Environment.GetEnvironmentVariable("PORT") ?? "8080";
GameApplication.Build(file,"http://127.0.0.1:" + port).Run();
```

### Общие компоненты

Сборку приложения поместим в `labs/lab6/GameApplication.cs`:

```csharp
using Lab3.GameServices;
using Lab6;
using Microsoft.OpenApi;
using Swashbuckle.AspNetCore.Swagger;
using Swashbuckle.AspNetCore.SwaggerGen;

public static class GameApplication {
    public static WebApplication Build(string file, string url) {
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls(url);
        builder.Services.AddSingleton(new GameApiService(new GameFacade(file)));
        builder.Services.ConfigureHttpJsonOptions(o => o.SerializerOptions.PropertyNamingPolicy = System.Text.Json.JsonNamingPolicy.CamelCase);
        builder.Services.AddEndpointsApiExplorer();
        builder.Services.AddSwaggerGen(options => {
            options.SwaggerDoc("v1", new OpenApiInfo {
                Title = "API нашей замечательной игры",
                Version = "1.0.0"
            });
            options.AddServer(new OpenApiServer { Url = "/" });
            options.SupportNonNullableReferenceTypes();
        });
        var app = builder.Build();
        app.Use(ApiErrors.Handle);
        app.UseSwaggerUI(options => {
            options.RoutePrefix = "docs";
            options.SwaggerEndpoint("/openapi", "API нашей замечательной игры");
            options.EnableTryItOutByDefault();
        });
        app.MapGet("/openapi", async (ISwaggerProvider swagger) => {
            var json = await swagger.GetSwagger("v1").SerializeAsJsonAsync(OpenApiSpecVersion.OpenApi3_1);
            return Results.Content(json, "application/json");
        }).ExcludeFromDescription();
        Controllers.Register(app);
        return app;
    }
}
```

Для всего приложения создаем один игровой фасад и один `GameApiService`. Передаем фасаду путь к файлу героев. Когда дойдем до тестов, сможем подставить временный файл. Теперь каждому контроллеру будет доступна одна и та же игра.

`SwaggerDoc` задает название нашего API и версию контракта. Относительный адрес сервера `/` значит, что Swagger UI будет отправлять запросы на тот же сервер, с которого мы открыли документацию. Дальше давайте разберемся с настройками нашего сервера.

### Настройки сервера

Куда будут сохраняться герои и по какому адресу открыть Swagger UI? По умолчанию игра пишет героев в `saves/api-heroes.json`. Через переменную окружения `GAME_SAVE_FILE` можно указать другой путь. Относительный путь отсчитывается от рабочей директории процесса. У API отдельное сохранение, поэтому игра через HTTP API не перезаписывает героев, созданных через терминал.

По адресу `/openapi` сервер отдаст собранный контракт, а по `/docs` — Swagger UI. `EnableTryItOutByDefault` включает форму запроса сразу после открытия операции. Сам интерфейс Swagger UI скачивается браузером, для этого понадобится интернет.

Супер, мы на финишной прямой, давайте запустим наш сервер и проверим, все ли с ним хорошо!

## Запускаем сервер и проверяем руками

Теперь запустим наш сервер и пройдем небольшой сценарий от лица игрока. Создадим героя, купим ему снаряжение и отправимся в экспедицию.

Все команды ниже выполняются из каталога проекта, где лежит `TechProgLabsSolutions.sln`. Для запуска сервера выполним:

```bash
dotnet run --project labs/lab6
```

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

Откроем `tests/Lab3.Tests/Lab3.Tests.csproj` из пятой лабы. Рядом с существующей ссылкой на проект игры добавим ссылку на сервер:

```xml
<ProjectReference Include="../../labs/lab6/Lab6.csproj" />
```

Создадим файл `tests/Lab3.Tests/GameApiTests.cs`:

```csharp
using System.Net;
using System.Net.Http.Json;
using System.Text.Json.Nodes;
using Microsoft.AspNetCore.Hosting.Server;
using Microsoft.AspNetCore.Hosting.Server.Features;
using Microsoft.Extensions.DependencyInjection;

public class GameApiTests {
    private static async Task WithClient(Func<HttpClient,Task> test) {
        var directory = Directory.CreateTempSubdirectory();
        try {
            await using var app = GameApplication.Build(Path.Combine(directory.FullName,"heroes.json"),"http://127.0.0.1:0");
            await app.StartAsync();
            var addresses = app.Services.GetRequiredService<IServer>().Features.Get<IServerAddressesFeature>()!;
            using var client = new HttpClient { BaseAddress = new Uri(addresses.Addresses.Single()) };
            await test(client);
        } finally { directory.Delete(true); }
    }
    [Fact]
    public Task ReadCreatedHero() => WithClient(async client => {
        // Arrange
        var request = new { name = "Маг Артур", heroClassCode = "mage" };
        // Act
        var created = await client.PostAsJsonAsync("/api/v1/heroes",request);
        var location = created.Headers.Location!;
        var loaded = await client.GetAsync(location);
        // Assert
        Assert.Equal(HttpStatusCode.Created,created.StatusCode);
        Assert.Contains("%20",location.OriginalString);
        Assert.Equal(HttpStatusCode.OK,loaded.StatusCode);
        Assert.Equal("Маг Артур",(string?)(await loaded.Content.ReadFromJsonAsync<JsonObject>())!["name"]);
    });
    [Fact]
    public Task RejectBlankName() => WithClient(async client => {
        // Arrange
        var request = new { name = " ", heroClassCode = "mage" };
        // Act
        var response = await client.PostAsJsonAsync("/api/v1/heroes",request);
        // Assert
        Assert.Equal(HttpStatusCode.BadRequest,response.StatusCode);
        Assert.Equal("VALIDATION_ERROR",(string?)(await response.Content.ReadFromJsonAsync<JsonObject>())!["code"]);
    });
    [Fact]
    public Task InvalidIndexKeepsItem() => WithClient(async client => {
        // Arrange
        var created = await client.PostAsJsonAsync("/api/v1/heroes",new { name = "Merlin", heroClassCode = "mage" });
        var path = created.Headers.Location!.OriginalString;
        var bought = await client.PostAsJsonAsync(path+"/purchases",new { itemCode = "chainmail" });
        // Act
        var sale = await client.PostAsJsonAsync(path+"/sales",new { inventoryIndex = 1 });
        var hero = await client.GetFromJsonAsync<JsonObject>(path);
        // Assert
        Assert.Equal(HttpStatusCode.BadRequest,sale.StatusCode);
        Assert.Equal("INVALID_INVENTORY_INDEX",(string?)(await sale.Content.ReadFromJsonAsync<JsonObject>())!["code"]);
        Assert.True(JsonNode.DeepEquals((await bought.Content.ReadFromJsonAsync<JsonObject>())!["hero"],hero));
    });
}
```

В первом тесте обратите внимание на второй запрос. Сервер сам указал путь к созданному герою в заголовке `Location`. Передадим его тестовому клиенту. Если сервер ошибется при кодировании пробела или кириллицы в имени "Маг Артур", тест обнаружит это при попытке прочитать героя.

Во втором тесте имя из одного пробела проходит разбор JSON, но нарушает правило валидации имени. Тестовый клиент получит ответ сервера и при статусе `400`. Поэтому в одном тесте мы можем проверить и статус, и причину ошибки в JSON через поле `code`.

В третьем тесте единственный предмет лежит под индексом 0. После отказа в продаже по индексу 1 снова запрашиваем героя и сравниваем его с ответом на покупку. Так тест проверяет и ошибку, и сохранность игрового состояния.

Как эти запросы попадают на наш сервер? В `WithClient` запускаем приложение на порту 0. Kestrel выбирает свободный порт, а мы читаем его адрес из `IServerAddressesFeature` и подставляем в `HttpClient.BaseAddress`. Для каждого теста создаем временную папку и передаем путь к сохранению в `GameApplication.Build`.

Запустим все тесты, включая предыдущие лабораторные:

```bash
dotnet run --project tests/Lab3.Tests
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
