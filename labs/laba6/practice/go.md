# Лаба 6 — практика на Go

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

Использовать мы для этого будем библиотеку Huma поверх `net/http`. Она позволит нам автоматически документировать и удобно тестировать наш API.

Но сначала, по традиции, учтем неучтенное в предыдущих лабораторных работах, после чего спроектируем контракт нашего API, после этого напишем уже
полноценный HTTP-слой.

Код игры остается в `labs/lab3`, двигать ничего не нужно. Новую точку входа и код API разместим в `labs/lab6`.

Новые и измененные типы и функции ниже приведены целиком. Все пути указаны от папки проекта, в которой лежит `go.mod`. Например, точка входа будет в файле `labs/lab6/main.go`.

## Подготовка

Давайте в первую очередь чуть поправим то, как наш код возвращает ошибки.

В консоли было достаточно показать игроку сообщение об ошибке. Теперь тот же ответ получит браузер. Если имя героя уже занято, он может предложить другое имя, а если не хватает золота — вернуть игрока в лавку.

Чтобы отличить один случай от другого, добавим в игру отдельные значения ошибок. Тогда текст сообщения можно будет поменять, не затронув обработку ошибки.

### Игровые ошибки

В `labs/lab3/core/game_errors.go` добавим три ошибки игры. Начнем со случая, когда игрок пытается выбрать героя, которого нет в сохранениях.

```go
package core

import "errors"

var (
	ErrHeroNotFound     = errors.New("герой не найден")
```

При создании героя возможна обратная ситуация — имя уже занято. Для нее заведем вторую ошибку:

```go
	ErrHeroNameTaken    = errors.New("имя героя занято")
```

Третья ошибка пригодится, когда герою не хватает золота на покупку:

```go
	ErrInsufficientGold = errors.New("не хватает золота")
)
```

У каждой ошибки теперь свое значение. Через `fmt.Errorf` с `%w` добавим к ней детали, например имя героя. Позже `errors.Is` узнает исходную ошибку. Поэтому существующие обработчики консоли продолжат их обрабатывать. Эти ошибки могут возникнуть и при игре через консоль, так что HTTP-статус назначим позже, в обработчике ошибок API.

Супер, ошибки добавили, теперь давайте вернем их из методов фасада.

Заменим ошибки в `GameFacade.Hero` и `GameFacade.CreateHero`. В `labs/lab3/game/game_facade.go` получится что-то такое:

```go
package game

import (
	"fmt"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/camp"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/combat"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/core"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/event"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/hero"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/item"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/storage"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/tactic"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/world"
	"slices"
)

type GameFacade struct {
	catalog   *item.ItemCatalog
	locations *world.LocationRegistry
	merchant  *camp.Merchant
	tactics   []tactic.Tactic
	heroes    storage.HeroRepository
	events    event.GameEventPublisher
	journal   *event.ExpeditionJournal
}

func NewGameFacade(saveFile string) *GameFacade {
	catalog := item.NewDefaultCatalog()
	g := &GameFacade{catalog: catalog, locations: world.NewLocationRegistry(world.NewForest(catalog), world.NewHauntedManor(catalog), world.NewCrypt(catalog), world.NewDragonLair(catalog)),
		merchant: camp.NewMerchant(catalog, item.IronSword, item.ElvenBow, item.EmberStaff, item.Chainmail, item.PlateArmor),
		tactics:  []tactic.Tactic{tactic.BalancedTactic{}, tactic.AggressiveTactic{}, tactic.CautiousTactic{}},
		heroes:   storage.NewCachingHeroRepository(storage.NewFileHeroRepository(saveFile, catalog)), journal: &event.ExpeditionJournal{}}
	a := &event.AchievementTracker{}
	g.events.Subscribe(event.Victory, a)
	g.events.Subscribe(event.LevelUp, a)
	g.events.Subscribe(event.Victory, g.journal)
	g.events.Subscribe(event.Defeat, g.journal)
	return g
}
func (g *GameFacade) HeroClasses() []*hero.HeroClass { return hero.HeroClasses() }
func (g *GameFacade) StarterKit(code string) ([]item.Item, error) {
	hc, err := hero.HeroClassByCode(code)
	if err != nil {
		return nil, err
	}
	kit := hc.StarterKit(g.catalog)
	w, err := kit.CreateWeapon()
	if err != nil {
		return nil, err
	}
	a, err := kit.CreateArmor()
	if err != nil {
		return nil, err
	}
	return []item.Item{w, a}, nil
}
func (g *GameFacade) Locations() []world.Location                  { return g.locations.All() }
func (g *GameFacade) Location(code string) (world.Location, error) { return g.locations.Get(code) }
func (g *GameFacade) Tactics() []tactic.Tactic                     { return slices.Clone(g.tactics) }
func (g *GameFacade) Tactic(code string) (tactic.Tactic, error) {
	for _, t := range g.tactics {
		if t.Code() == code {
			return t, nil
		}
	}
	return nil, &core.UnknownCodeError{What: "Тактика", Code: code}
}
func (g *GameFacade) Showcase() ([]item.Item, error) { return g.merchant.Showcase() }
func (g *GameFacade) SellPrice(it item.Item) int     { return g.merchant.SellPrice(it) }
func (g *GameFacade) Heroes() ([]*hero.Hero, error)  { return g.heroes.FindAll() }
func (g *GameFacade) Hero(name string) (*hero.Hero, error) {
	h, err := g.heroes.FindByName(name)
	if err != nil {
		return nil, err
	}
	if h == nil {
		return nil, fmt.Errorf("%w: %s", core.ErrHeroNotFound, name)
	}
	return h, nil
}
func (g *GameFacade) CreateHero(name, code string) (*hero.Hero, error) {
	found, err := g.heroes.FindByName(name)
	if err != nil {
		return nil, err
	}
	if found != nil {
		return nil, fmt.Errorf("%w: %s", core.ErrHeroNameTaken, name)
	}
	hc, err := hero.HeroClassByCode(code)
	if err != nil {
		return nil, err
	}
	h, err := hero.NewBuilder().SetName(name).SetHeroClass(hc).SetStarterKit(hc.StarterKit(g.catalog)).Build()
	if err != nil {
		return nil, err
	}
	return h, g.heroes.Save(h)
}
func (g *GameFacade) Explore(name, locationCode, tacticCode string) (world.ExpeditionReport, error) {
	h, err := g.Hero(name)
	if err != nil {
		return world.ExpeditionReport{}, err
	}
	l, err := g.Location(locationCode)
	if err != nil {
		return world.ExpeditionReport{}, err
	}
	t, err := g.Tactic(tacticCode)
	if err != nil {
		return world.ExpeditionReport{}, err
	}
	report, err := world.ExploreWithTactic(l, h, t, core.GetInstance().NextSeed())
	if err != nil {
		return report, err
	}
	result := event.Defeat
	if report.Battle.Outcome == combat.Victory {
		result = event.Victory
	}
	g.events.Publish(event.GameEvent{Type: result, Hero: h, Expedition: report})
	if report.Rewards.LevelsGained > 0 {
		g.events.Publish(event.GameEvent{Type: event.LevelUp, Hero: h, Expedition: report})
	}
	return report, g.heroes.Save(h)
}
func (g *GameFacade) Equip(name string, index int) error {
	h, err := g.Hero(name)
	if err != nil {
		return err
	}
	inv := h.Inventory()
	if index < 0 || index >= len(inv) {
		return fmt.Errorf("нет предмета с таким номером")
	}
	if err = h.Equip(inv[index]); err != nil {
		return err
	}
	return g.heroes.Save(h)
}
func (g *GameFacade) Buy(name, code string) (item.Item, error) {
	h, err := g.Hero(name)
	if err != nil {
		return nil, err
	}
	it, err := g.merchant.Buy(h, code)
	if err != nil {
		return nil, err
	}
	return it, g.heroes.Save(h)
}
func (g *GameFacade) Sell(name string, index int) (int, error) {
	h, err := g.Hero(name)
	if err != nil {
		return 0, err
	}
	inv := h.Inventory()
	if index < 0 || index >= len(inv) {
		return 0, fmt.Errorf("нет предмета с таким номером")
	}
	price, err := g.merchant.Sell(h, inv[index])
	if err != nil {
		return 0, err
	}
	return price, g.heroes.Save(h)
}
func (g *GameFacade) Journal(name string) []world.ExpeditionReport { return g.journal.Entries(name) }
```

Так, хорошо, теперь ошибка о нехватке золота.

В `Hero.SpendGold` используем ошибку нехватки золота. Проверка при этом не меняется. Еще вынесем прибавку к урону за уровень: она понадобится и при ударе, и когда игрок захочет посмотреть характеристики героя.

Полностью это изменение выглядит так в `labs/lab3/hero/hero.go`:

```go
package hero

import (
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/defense"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/progress"

	"errors"
	"fmt"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/core"
	"slices"
	"strings"
	"unicode/utf8"

	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/combat"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/item"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/kit"
)

const (
	maxNameLength      = 20
	startingGold       = 50
	healthPerLevel     = 15
	damagePerLevel     = 3
	experiencePerLevel = 100
)

// Hero - герой. Все поля неэкспортируемые, поэтому вне пакета hero собрать героя можно только через строителя
type Hero struct {
	name         string
	heroClass    *HeroClass
	level        int
	experience   int
	gold         int
	health       int
	weapon       item.Weapon
	armor        *item.Armor
	inventory    []item.Item
	achievements []*progress.Achievement
	defense      defense.DamageHandler
}

// Builder - строитель, чтобы удобно и безопасно создавать героев
type Builder struct {
	name         string
	heroClass    *HeroClass
	weapon       item.Weapon
	armor        *item.Armor
	level        int
	gold         int
	experience   int
	inventory    []item.Item
	achievements []*progress.Achievement
	// первая ошибка, случившаяся при заполнении полей; ее вернет Build
	err error
}

// NewBuilder создает строителя: необязательные поля сразу получают значения по умолчанию
func NewBuilder() *Builder {
	return &Builder{level: 1, gold: startingGold}
}

func (b *Builder) SetExperience(value int) *Builder { b.experience = value; return b }
func (b *Builder) SetInventory(items []item.Item) *Builder {
	b.inventory = slices.Clone(items)
	return b
}
func (b *Builder) SetAchievements(items []*progress.Achievement) *Builder {
	b.achievements = slices.Clone(items)
	return b
}

func (b *Builder) SetName(name string) *Builder {
	b.name = name
	return b
}

func (b *Builder) SetHeroClass(heroClass *HeroClass) *Builder {
	b.heroClass = heroClass
	return b
}

func (b *Builder) SetWeapon(weapon item.Weapon) *Builder {
	b.weapon = weapon
	return b
}

func (b *Builder) SetArmor(armor *item.Armor) *Builder {
	b.armor = armor
	return b
}

// SetStarterKit берет оружие и броню из стартового набора
func (b *Builder) SetStarterKit(starterKit kit.StarterKitFactory) *Builder {
	weapon, err := starterKit.CreateWeapon()
	if err != nil {
		b.fail(err)
		return b
	}
	armor, err := starterKit.CreateArmor()
	if err != nil {
		b.fail(err)
		return b
	}

	b.weapon = weapon
	b.armor = armor
	return b
}

func (b *Builder) SetLevel(level int) *Builder {
	b.level = level
	return b
}

func (b *Builder) SetGold(gold int) *Builder {
	b.gold = gold
	return b
}

// Build проверяет, что все обязательные поля заполнены корректно, и только тогда создает героя
func (b *Builder) Build() (*Hero, error) {
	if b.err != nil {
		return nil, b.err
	}
	if strings.TrimSpace(b.name) == "" {
		return nil, errors.New("у героя должно быть имя")
	}
	if utf8.RuneCountInString(b.name) > maxNameLength {
		return nil, fmt.Errorf("имя героя не может быть длиннее %d символов", maxNameLength)
	}
	if b.heroClass == nil {
		return nil, errors.New("не выбран класс героя")
	}
	if b.weapon == nil || b.armor == nil {
		return nil, errors.New("герою нужны оружие и броня")
	}
	if b.level < 1 {
		return nil, errors.New("уровень героя не может быть меньше 1")
	}
	if b.gold < 0 {
		return nil, errors.New("золота не может быть меньше нуля")
	}

	if b.experience < 0 {
		return nil, errors.New("опыт не может быть отрицательным")
	}
	hero := &Hero{
		experience: b.experience, inventory: slices.Clone(b.inventory),
		name:      b.name,
		heroClass: b.heroClass,
		level:     b.level,
		gold:      b.gold,
		weapon:    b.weapon,
		armor:     b.armor,
	}
	for _, a := range b.achievements {
		hero.Unlock(a)
	}
	hero.Rest()
	return hero, nil
}

func (b *Builder) fail(err error) {
	if b.err == nil {
		b.err = err
	}
}

func (h *Hero) RollDamage() combat.Hit {
	hit := h.weapon.RollDamage()
	return combat.Hit{Damage: hit.Damage + h.LevelDamageBonus(), Critical: hit.Critical}
}

func (h *Hero) ReceiveHit(amount int) defense.Damage {
	d := defense.Damage{Amount: amount}
	h.defense.Handle(&d)
	h.health = max(0, h.health-d.Amount)
	return d
}

func (h *Hero) IsAlive() bool {
	return h.health > 0
}

// поведение героя между экспедициями

// Rest - перед каждой экспедицией герой успевает отдохнуть
func (h *Hero) Rest() {
	h.health = h.MaxHealth()
	h.defense = h.heroClass.CreateDefense(h.armor, h.level)
}

// GainExperience начисляет опыт и возвращает количество полученных уровней
func (h *Hero) GainExperience(amount int) int {
	h.experience += amount
	levelsGained := 0
	for h.experience >= h.ExperienceToNextLevel() {
		h.experience -= h.ExperienceToNextLevel()
		h.level++
		levelsGained++
	}

	return levelsGained
}

func (h *Hero) AddGold(amount int) {
	h.gold += amount
}

func (h *Hero) SpendGold(amount int) error {
	if amount > h.gold {
		return fmt.Errorf("%w: нужно %d, есть %d", core.ErrInsufficientGold, amount, h.gold)
	}

	h.gold -= amount
	return nil
}

func (h *Hero) AddItem(it item.Item) {
	h.inventory = append(h.inventory, it)
}

func (h *Hero) RemoveItem(it item.Item) error {
	index := slices.Index(h.inventory, it)
	if index < 0 {
		return fmt.Errorf("в инвентаре нет предмета %s", it.Name())
	}

	h.inventory = slices.Delete(h.inventory, index, index+1)
	return nil
}

// Equip экипирует предмет из инвентаря, снятый предмет возвращается в инвентарь
func (h *Hero) Equip(it item.Item) error {
	// switch по типу: в каждой ветке equipment имеет конкретный тип
	switch equipment := it.(type) {
	case item.Weapon:
		if err := h.RemoveItem(equipment); err != nil {
			return err
		}
		h.inventory = append(h.inventory, h.weapon)
		h.weapon = equipment
	case *item.Armor:
		if err := h.RemoveItem(equipment); err != nil {
			return err
		}
		h.inventory = append(h.inventory, h.armor)
		h.armor = equipment
		h.defense = h.heroClass.CreateDefense(h.armor, h.level)
	default:
		return fmt.Errorf("предмет нельзя экипировать: %s", it.Name())
	}

	return nil
}

// геттеры

func (h *Hero) Code() string { return h.heroClass.Code() }

func (h *Hero) Name() string { return h.name }

func (h *Hero) Health() int { return h.health }

func (h *Hero) MaxHealth() int {
	return h.heroClass.BaseHealth() + (h.level-1)*healthPerLevel
}

func (h *Hero) HeroClass() *HeroClass { return h.heroClass }

func (h *Hero) Level() int { return h.level }

func (h *Hero) Experience() int { return h.experience }

func (h *Hero) ExperienceToNextLevel() int { return h.level * experiencePerLevel }

func (h *Hero) LevelDamageBonus() int { return (h.level - 1) * damagePerLevel }
func (h *Hero) Gold() int             { return h.gold }

func (h *Hero) Weapon() item.Weapon { return h.weapon }

func (h *Hero) Armor() *item.Armor { return h.armor }

// Inventory возвращает копию списка предметов, чтобы инвентарь нельзя было поменять снаружи
func (h *Hero) Inventory() []item.Item {
	return slices.Clone(h.inventory)
}

func (h *Hero) Unlock(a *progress.Achievement) bool {
	if slices.Contains(h.achievements, a) {
		return false
	}
	h.achievements = append(h.achievements, a)
	return true
}
func (h *Hero) Achievements() []*progress.Achievement { return slices.Clone(h.achievements) }
```

### Защита героя на текущем уровне

Сколько у мага шансов уклониться от удара? На первом уровне — никаких, а с третьего — 10%. Игра уже учитывает это в бою. Теперь эти же числа понадобятся в интерфейсе, когда игрок откроет характеристики героя.

Откроем `labs/lab3/hero/hero_class.go`. Вынесем расчет из `CreateDefense` в методы `Evasion` и `Barrier`. Целиком файл будет выглядеть так:

```go
package hero

import (
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/defense"

	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/core"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/item"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/kit"
)

// HeroClass - класс героя. Поля неэкспортируемые, поэтому классы героя - это только значения,
// заранее созданные в этом пакете (Warrior, Ranger, Mage)
type HeroClass struct {
	code        string
	displayName string
	baseHealth  int
	// функция, которая создает фабрику стартового снаряжения
	starterKit func(catalog *item.ItemCatalog) kit.StarterKitFactory
}

var (
	Warrior = &HeroClass{"warrior", "Воин", 120, kit.NewWarriorKitFactory}
	Ranger  = &HeroClass{"ranger", "Следопыт", 100, kit.NewRangerKitFactory}
	Mage    = &HeroClass{"mage", "Маг", 85, kit.NewMageKitFactory}
)

// HeroClasses возвращает все классы героя по порядку
func HeroClasses() []*HeroClass {
	return []*HeroClass{Warrior, Ranger, Mage}
}

func HeroClassByCode(code string) (*HeroClass, error) {
	for _, heroClass := range HeroClasses() {
		if heroClass.code == code {
			return heroClass, nil
		}
	}

	return nil, &core.UnknownCodeError{What: "Класс героя", Code: code}
}

// StarterKit - каждый класс сам знает свою фабрику стартового снаряжения
func (c *HeroClass) StarterKit(catalog *item.ItemCatalog) kit.StarterKitFactory {
	return c.starterKit(catalog)
}

func (c *HeroClass) Code() string { return c.code }

func (c *HeroClass) DisplayName() string { return c.displayName }

func (c *HeroClass) BaseHealth() int { return c.baseHealth }

func (c *HeroClass) Evasion(level int) float64 {
	if c == Ranger {
		return 0.15
	}
	if c == Mage && level >= 3 {
		return 0.10
	}
	return 0
}
func (c *HeroClass) Barrier(level int) int {
	if c == Mage {
		return 30
	}
	if c == Warrior && level >= 3 {
		return 20
	}
	if c == Ranger && level >= 5 {
		return 15
	}
	return 0
}
func (c *HeroClass) CreateDefense(armor *item.Armor, level int) defense.DamageHandler {
	evasion, barrier := c.Evasion(level), c.Barrier(level)
	armorHandler := defense.NewArmorHandler(armor.Defense())
	var first defense.DamageHandler = armorHandler
	if evasion > 0 {
		first = defense.NewEvasionHandler(evasion)
		first.SetNext(armorHandler)
	}
	if barrier > 0 {
		armorHandler.SetNext(defense.NewBarrierHandler(barrier))
	}
	return first
}
```

Когда игрок выбирает класс для нового героя, нам нужны стартовые характеристики. Передадим в оба метода первый уровень. Для уже созданного героя передадим в эти методы его уровень. Так и UI, и цепочка защиты получат одни и те же значения.

Хорошо, с ошибками разобрались, давайте также чуть дополним нашу экипировку.

### Характеристики оружия для сравнения предметов

Будущему фронтенд-клиенту понадобятся числа для сравнения характеристик предметов.

Сейчас часть этой информации доступна только внутри текстового описания. Разбирать строку вроде
"урон 14, шанс крита 40%" на клиенте будет не очень удобно, сделаем чуть по-другому.

Добавим метод `CriticalChance` в `labs/lab3/item/bow.go`. Он только читает характеристику и отдает ее вовне, что-то такое:

```go
package item

import (
	"fmt"
	"math"

	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/combat"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/core"
)

const criticalMultiplier = 2

// Bow - лук с некоторым шансом наносит двойной урон
type Bow struct {
	baseWeapon
	criticalChance float64
}

func NewBow(code, name string, basePrice, damage int, criticalChance float64) *Bow {
	return &Bow{baseWeapon{baseItem{code: code, name: name, basePrice: basePrice}, damage}, criticalChance}
}

func (b *Bow) RollDamage() combat.Hit {
	if core.GetInstance().Chance(b.criticalChance) {
		return combat.Hit{Damage: b.Damage() * criticalMultiplier, Critical: true}
	}

	return combat.Hit{Damage: b.Damage(), Critical: false}
}

func (b *Bow) Clone() Item {
	// копируем всю структуру, а общую часть оружия - отдельно, вместе с ее слайсом зачарований
	clone := *b
	clone.baseWeapon = b.cloneWeapon()
	return &clone
}

func (b *Bow) CriticalChance() float64 { return b.criticalChance }

func (b *Bow) Description() string {
	return fmt.Sprintf("урон %d, шанс крита %d%%", b.Damage(), int(math.Round(b.criticalChance*100)))
}
```

У посоха в `labs/lab3/item/staff.go` минимальный и максимальный урон уже вычисляются. Сделаем их доступными снаружи. Сами формулы не меняем. Получается так:

```go
package item

import (
	"fmt"
	"math"

	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/combat"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/core"
)

// Staff - урон посоха непредсказуем: он может быть как больше, так и меньше базового
type Staff struct {
	baseWeapon
	scatter float64
}

func NewStaff(code, name string, basePrice, damage int, scatter float64) *Staff {
	return &Staff{baseWeapon{baseItem{code: code, name: name, basePrice: basePrice}, damage}, scatter}
}

func (s *Staff) RollDamage() combat.Hit {
	return combat.Hit{Damage: core.GetInstance().Roll(s.MinDamage(), s.MaxDamage()), Critical: false}
}

func (s *Staff) Clone() Item {
	clone := *s
	clone.baseWeapon = s.cloneWeapon()
	return &clone
}

func (s *Staff) Description() string {
	return fmt.Sprintf("урон %d-%d", s.MinDamage(), s.MaxDamage())
}

func (s *Staff) MinDamage() int {
	return int(math.Round(float64(s.Damage()) * (1 - s.scatter)))
}

func (s *Staff) MaxDamage() int {
	return int(math.Round(float64(s.Damage()) * (1 + s.scatter)))
}
```

На этом подготовка существующих типов завершена! Все остальное проходит проверку временем и не требует адаптации и расширения, мы сможем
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

Опишем API с помощью **OpenAPI**. В описании будут адреса, методы, параметры запросов и возможные ответы. Когда напишем контроллеры и DTO, Huma соберет по ним это описание и опубликует по адресу `/openapi`.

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

## Подключаем Huma

Давайте переходить к реализации! Для начала подключим библиотеку, которая примет HTTP-запросы и соберет по ним описание API.

Нужен Go 1.26 или новее: именно его требует Huma 2.41. Из папки с `go.mod` выполним:

```bash
go get github.com/danielgtaylor/huma/v2@v2.41.0
```

Huma регистрирует операции на обычном `net/http` и по структурам запросов и ответов собирает OpenAPI. Swagger UI она тоже отдает сама.

Для этой практики используем Huma версии 2.41.0.

В импортах игровых пакетов ниже используем имя модуля из `go.mod`. Если вы назвали свой модуль иначе, подставьте его имя перед `/labs/lab3`.

А как же наши файловые сохранения? Файловые сохранения по-прежнему читает репозиторий из третьей лабы. Переписывать хранилище на другой сериализатор не будем, пусть остается как есть.

Отлично, теперь давайте приступим к написанию кода.

## Описываем запросы и ответы

### DTO запросов

В `labs/lab6/dto.go` сгруппируем DTO запросов, чтобы не заводить отдельный файл на каждый небольшой запрос. В этот же файл чуть дальше добавим DTO ответов.

При этом у каждого запроса будет свой тип, например `CreateHeroRequest` для создания героя и `PurchaseRequest` для покупки предмета.

```go
type CreateHeroRequest struct {
	Name          string   `json:"name" doc:"Уникальное имя героя" example:"Артур" minLength:"1" maxLength:"20" pattern:"^[\\p{L}\\p{N} _-]+$"`
	HeroClassCode string   `json:"heroClassCode" doc:"Код класса" example:"warrior" minLength:"1"`
	_             struct{} `json:"-" additionalProperties:"true"`
}

type PurchaseRequest struct {
	ItemCode string   `json:"itemCode" doc:"Код предмета" example:"iron-sword" minLength:"1"`
	_        struct{} `json:"-" additionalProperties:"true"`
}

type InventoryRequest struct {
	InventoryIndex   int      `json:"inventoryIndex" doc:"Индекс предмета в полученном инвентаре, начиная с нуля" example:"0" minimum:"0"`
	_                struct{} `json:"-" additionalProperties:"true"`
}

type ExpeditionRequest struct {
	LocationCode string   `json:"locationCode" doc:"Код локации" example:"forest" minLength:"1"`
	TacticCode   string   `json:"tacticCode" doc:"Код тактики" example:"cautious" minLength:"1"`
	_            struct{} `json:"-" additionalProperties:"true"`
}
```

При продаже и экипировке клиент передает `inventoryIndex` — позицию предмета в текущем инвентаре. Отсчет начинается с нуля.

Правила для полей запроса задаем тегами структуры. `minLength` и `pattern` ограничивают имя, `minimum` задает нижнюю границу индекса. Huma по этим тегам и проверяет JSON, и собирает схему OpenAPI. В `doc` и `example` пишем описание и пример для Swagger UI. Например, в документации будет видно, что при покупке нужно передать `itemCode`.

Почему обязательно проверять, передан ли `inventoryIndex`? Если клиент пропустит это поле, запрос не должен превратиться в продажу предмета под индексом ноль. Это ведь первый предмет в инвентаре. Поле без `omitempty` Huma считает обязательным.

Пустая строка из пробелов в тег не укладывается: пробел формально подходит под шаблон имени. Такую проверку добавим методом `Resolve` чуть позже, рядом с обработкой ошибок.

В Go пишем `ItemCode`, а клиент передает `itemCode`. Тег `json` связывает их. Стандартный `encoding/json` сопоставляет имена без учета регистра, поэтому поле `NAME` могло бы затереть `name`. Добавим в тот же `dto.go` свое чтение: берем только ключ с точным именем и пропускаем незнакомые. В начале файла для этого понадобятся пакеты `encoding/json` и `errors`.

```go
func take[T any](raw map[string]json.RawMessage, key string, dest *T) error {
	value, ok := raw[key]
	if !ok || string(value) == "null" {
		return nil
	}
	return json.Unmarshal(value, dest)
}

func object(data []byte) (map[string]json.RawMessage, error) {
	var raw map[string]json.RawMessage
	if err := json.Unmarshal(data, &raw); err != nil || raw == nil {
		if err == nil {
			err = errors.New("expected object")
		}
		return nil, err
	}
	return raw, nil
}

func (r *CreateHeroRequest) UnmarshalJSON(data []byte) error {
	raw, err := object(data)
	if err != nil {
		return err
	}
	if err = take(raw, "name", &r.Name); err != nil {
		return err
	}
	return take(raw, "heroClassCode", &r.HeroClassCode)
}

func (r *PurchaseRequest) UnmarshalJSON(data []byte) error {
	raw, err := object(data)
	if err != nil {
		return err
	}
	return take(raw, "itemCode", &r.ItemCode)
}

func (r *InventoryRequest) UnmarshalJSON(data []byte) error {
	raw, err := object(data)
	if err != nil {
		return err
	}
	return take(raw, "inventoryIndex", &r.InventoryIndex)
}

func (r *ExpeditionRequest) UnmarshalJSON(data []byte) error {
	raw, err := object(data)
	if err != nil {
		return err
	}
	if err = take(raw, "locationCode", &r.LocationCode); err != nil {
		return err
	}
	return take(raw, "tacticCode", &r.TacticCode)
}
```

`object` проверяет, что тело — JSON-объект. `take` забирает одно поле по точному ключу. Если ключа нет, поле останется пустым, и проверка тегов Huma его отклонит.

Супер, DTO запросов определили, теперь давайте определим DTO ответов нашего сервера.

### DTO ответов

Аналогично добавим DTO ответов в `labs/lab6/dto.go`. Тут будут определены те данные, которые сервер возвращает клиентам на их запросы. Продолжим тот же файл, получится что-то вот такое:

```go
type EnchantmentResponse struct {
	Code         string  `json:"code"`
	Name         string  `json:"name"`
	BonusDamage  int     `json:"bonusDamage"`
	BonusDefense float64 `json:"bonusDefense"`
	BonusPrice   int     `json:"bonusPrice"`
}

type ItemResponse struct {
	Code           string                `json:"code"`
	Name           string                `json:"name"`
	Type           string                `json:"type" doc:"Тип предмета" enum:"weapon,armor"`
	Description    string                `json:"description"`
	Price          int                   `json:"price"`
	SellPrice      int                   `json:"sellPrice"`
	Damage         *int                  `json:"damage"`
	MinDamage      *int                  `json:"minDamage"`
	MaxDamage      *int                  `json:"maxDamage"`
	CriticalChance *float64              `json:"criticalChance"`
	Defense        *float64              `json:"defense"`
	Enchantments   []EnchantmentResponse `json:"enchantments"`
}

type InventoryEntryResponse struct {
	InventoryIndex int          `json:"inventoryIndex"`
	Item           ItemResponse `json:"item"`
}

type AchievementResponse struct {
	Code        string `json:"code"`
	Name        string `json:"name"`
	Description string `json:"description"`
}

type HeroResponse struct {
	Name                  string                   `json:"name"`
	HeroClassCode         string                   `json:"heroClassCode"`
	HeroClassName         string                   `json:"heroClassName"`
	Level                 int                      `json:"level"`
	LevelDamageBonus      int                      `json:"levelDamageBonus"`
	Evasion               float64                  `json:"evasion"`
	Barrier               int                      `json:"barrier"`
	Health                int                      `json:"health"`
	MaxHealth             int                      `json:"maxHealth"`
	Experience            int                      `json:"experience"`
	ExperienceToNextLevel int                      `json:"experienceToNextLevel"`
	Gold                  int                      `json:"gold"`
	Weapon                ItemResponse             `json:"weapon"`
	Armor                 ItemResponse             `json:"armor"`
	Inventory             []InventoryEntryResponse `json:"inventory"`
	Achievements          []AchievementResponse    `json:"achievements"`
}

type HeroClassResponse struct {
	Code       string         `json:"code"`
	Name       string         `json:"name"`
	BaseHealth int            `json:"baseHealth"`
	Evasion    float64        `json:"evasion"`
	Barrier    int            `json:"barrier"`
	StarterKit []ItemResponse `json:"starterKit"`
}

type LocationResponse struct {
	Code             string `json:"code"`
	Name             string `json:"name"`
	RecommendedLevel int    `json:"recommendedLevel"`
}

type TacticResponse struct {
	Code        string `json:"code"`
	Name        string `json:"name"`
	Description string `json:"description"`
}

type TradeResponse struct {
	Item       ItemResponse `json:"item"`
	GoldChange int          `json:"goldChange"`
	Hero       HeroResponse `json:"hero"`
}

type EquipmentChangeResponse struct {
	Item ItemResponse `json:"item"`
	Hero HeroResponse `json:"hero"`
}

type ParticipantResponse struct {
	Code      string `json:"code"`
	Name      string `json:"name"`
	MaxHealth int    `json:"maxHealth"`
}

type BattleEventResponse struct {
	Round             int    `json:"round"`
	Type              string `json:"type"`
	Source            string `json:"source"`
	Target            string `json:"target"`
	Amount            int    `json:"amount"`
	TargetHealthAfter int    `json:"targetHealthAfter"`
}

type BattleResponse struct {
	Hero    ParticipantResponse   `json:"hero"`
	Enemy   ParticipantResponse   `json:"enemy"`
	Outcome string                `json:"outcome"`
	Events  []BattleEventResponse `json:"events"`
}

type RewardsResponse struct {
	Experience   int            `json:"experience"`
	Gold         int            `json:"gold"`
	Loot         []ItemResponse `json:"loot"`
	LevelsGained int            `json:"levelsGained"`
}

type ExpeditionResponse struct {
	Seed         string          `json:"seed"`
	LocationCode string          `json:"locationCode"`
	TacticCode   string          `json:"tacticCode"`
	Battle       BattleResponse  `json:"battle"`
	Rewards      RewardsResponse `json:"rewards"`
}

type ExpeditionResultResponse struct {
	Expedition ExpeditionResponse `json:"expedition"`
	Hero       HeroResponse       `json:"hero"`
}
```

Тут значения полей уже задает наша игра. Например, в поле `type` предмета клиент получит `weapon` или `armor`. Оба варианта перечислены в теге `enum` на поле `Type`. Оттуда их и возьмет Swagger UI.

Сами ответы мы формируем исходя из того, что нам важно видеть именно на клиенте. И мы всегда можем их подправить, если поймем, что чего-то 
не хватает. При этом трогать сам код игры нам не придется, потому что маппинг из доменных объектов игры в наши DTO будет выполняться в отдельном слое (его напишем чуть дальше).

А пока давайте определим DTO для ошибок, которые могут возникать в нашей игре. Добавим в конец `labs/lab6/dto.go` еще два типа:

```go
type FieldError struct {
	Field   string `json:"field"`
	Message string `json:"message"`
}

type ApiError struct {
	Code    string       `json:"code"`
	Message string       `json:"message"`
	Fields  []FieldError `json:"fields"`
}
```

`code` нужен браузеру для обработки ошибки, а `message` можно показать игроку.

### Преобразование игровых объектов в DTO

Допустим, клиент запросил данные героя. Фасад вернет нам объект `*hero.Hero`, а клиенту мы обещали `HeroResponse`. Давайте напишем в `labs/lab6/mapper.go` маппер, который соберет такой ответ:

```go
package main

import (
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/combat"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/game"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/hero"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/item"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/progress"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/tactic"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/world"
	"strconv"
)

type ApiMapper struct{ game *game.GameFacade }

func mapped[A, B any](items []A, convert func(A) B) []B {
	result := make([]B, 0, len(items))
	for _, value := range items {
		result = append(result, convert(value))
	}
	return result
}
func pointer[T any](value T) *T { return &value }

func (m ApiMapper) enchantment(x *item.Enchantment) EnchantmentResponse {
	return EnchantmentResponse{
		Code:         x.Code(),
		Name:         x.Name(),
		BonusDamage:  x.BonusDamage(),
		BonusDefense: x.BonusDefense(),
		BonusPrice:   x.BonusPrice(),
	}
}

func (m ApiMapper) item(x item.Item) ItemResponse {
	var damage, minDamage, maxDamage *int
	var defense, criticalChance *float64
	kind := "armor"
	if w, ok := x.(item.Weapon); ok {
		damage = pointer(w.Damage())
		kind = "weapon"
	}
	minDamage, maxDamage = damage, damage
	if s, ok := x.(*item.Staff); ok {
		minDamage, maxDamage = pointer(s.MinDamage()), pointer(s.MaxDamage())
	}
	if b, ok := x.(*item.Bow); ok {
		criticalChance = pointer(b.CriticalChance())
	}
	if a, ok := x.(*item.Armor); ok {
		defense = pointer(a.Defense())
	}
	return ItemResponse{
		Code:           x.Code(),
		Name:           x.Name(),
		Type:           kind,
		Description:    x.Description(),
		Price:          x.Price(),
		SellPrice:      m.game.SellPrice(x),
		Damage:         damage,
		MinDamage:      minDamage,
		MaxDamage:      maxDamage,
		CriticalChance: criticalChance,
		Defense:        defense,
		Enchantments:   mapped(x.Enchantments(), m.enchantment),
	}
}

func (m ApiMapper) achievement(x *progress.Achievement) AchievementResponse {
	return AchievementResponse{Code: x.Code(), Name: x.DisplayName(), Description: x.Description()}
}

func (m ApiMapper) hero(x *hero.Hero) HeroResponse {
	entries := make([]InventoryEntryResponse, 0)
	for index, value := range x.Inventory() {
		entries = append(entries, InventoryEntryResponse{index, m.item(value)})
	}
	return HeroResponse{
		Name:                  x.Name(),
		HeroClassCode:         x.HeroClass().Code(),
		HeroClassName:         x.HeroClass().DisplayName(),
		Level:                 x.Level(),
		LevelDamageBonus:      x.LevelDamageBonus(),
		Evasion:               x.HeroClass().Evasion(x.Level()),
		Barrier:               x.HeroClass().Barrier(x.Level()),
		Health:                x.Health(),
		MaxHealth:             x.MaxHealth(),
		Experience:            x.Experience(),
		ExperienceToNextLevel: x.ExperienceToNextLevel(),
		Gold:                  x.Gold(),
		Weapon:                m.item(x.Weapon()),
		Armor:                 m.item(x.Armor()),
		Inventory:             entries,
		Achievements:          mapped(x.Achievements(), m.achievement),
	}
}

func (m ApiMapper) heroClass(x *hero.HeroClass, kit []item.Item) HeroClassResponse {
	return HeroClassResponse{
		Code:       x.Code(),
		Name:       x.DisplayName(),
		BaseHealth: x.BaseHealth(),
		Evasion:    x.Evasion(1),
		Barrier:    x.Barrier(1),
		StarterKit: mapped(kit, m.item),
	}
}

func (m ApiMapper) location(x world.Location) LocationResponse {
	return LocationResponse{Code: x.Code(), Name: x.DisplayName(), RecommendedLevel: x.RecommendedLevel()}
}

func (m ApiMapper) tactic(x tactic.Tactic) TacticResponse {
	return TacticResponse{Code: x.Code(), Name: x.DisplayName(), Description: x.Description()}
}

func (m ApiMapper) participant(x combat.Participant) ParticipantResponse {
	return ParticipantResponse{Code: x.Code, Name: x.Name, MaxHealth: x.MaxHealth}
}

func (m ApiMapper) event(x combat.BattleEvent) BattleEventResponse {
	eventCodes := [...]string{"hit", "critical_hit", "death", "power_strike", "defend", "evade", "absorb"}
	sideCodes := [...]string{"hero", "enemy"}
	return BattleEventResponse{
		Round:             x.Round,
		Type:              eventCodes[x.Type],
		Source:            sideCodes[x.Source],
		Target:            sideCodes[x.Target],
		Amount:            x.Amount,
		TargetHealthAfter: x.TargetHealthAfter,
	}
}

func (m ApiMapper) battle(x combat.BattleReport) BattleResponse {
	outcome := "defeat"
	if x.Outcome == combat.Victory {
		outcome = "victory"
	}
	return BattleResponse{
		Hero:    m.participant(x.Hero),
		Enemy:   m.participant(x.Enemy),
		Outcome: outcome,
		Events:  mapped(x.Events, m.event),
	}
}

func (m ApiMapper) rewards(x world.Rewards) RewardsResponse {
	loot := []ItemResponse{}
	if x.Loot != nil {
		loot = append(loot, m.item(x.Loot))
	}
	return RewardsResponse{Experience: x.Experience, Gold: x.Gold, Loot: loot, LevelsGained: x.LevelsGained}
}

func (m ApiMapper) toTradeResponse(tradedItem item.Item, goldChange int, hero HeroResponse) TradeResponse {
	return TradeResponse{Item: m.item(tradedItem), GoldChange: goldChange, Hero: hero}
}

func (m ApiMapper) toEquipmentChangeResponse(equippedItem item.Item, hero HeroResponse) EquipmentChangeResponse {
	return EquipmentChangeResponse{Item: m.item(equippedItem), Hero: hero}
}

func (m ApiMapper) toExpeditionResultResponse(report world.ExpeditionReport, hero HeroResponse) ExpeditionResultResponse {
	return ExpeditionResultResponse{Expedition: m.expedition(report), Hero: hero}
}

func (m ApiMapper) expedition(x world.ExpeditionReport) ExpeditionResponse {
	return ExpeditionResponse{
		Seed:         strconv.FormatUint(x.Seed, 10),
		LocationCode: x.LocationCode,
		TacticCode:   x.TacticCode,
		Battle:       m.battle(x.Battle),
		Rewards:      m.rewards(x.Rewards),
	}
}
```

Из зависимостей у нашего маппера только фасад, он нужен, чтобы получить цену продажи предмета, а не высчитывать ее самому.

В остальном маппер самодостаточный, в нем довольно много логики подгонки значений разных типов под один DTO (чего стоит только `ItemResponse`),
однако это необходимое зло, ради простоты нашего API.

Между прочим, часть этой прямо скажем довольно унылой работы по маппингу одних объектов в другие можно поручить библиотеке, особенно если у игровых структур и DTO совпадают почти все поля.

Например, если у двух структур совпадают поля и их типы, Go позволяет явно преобразовать одну структуру в другую. Так можно записать `ParticipantResponse(x)` для участника боя: теги JSON при таком преобразовании не мешают. Для более сложных соответствий можно генерировать код маппера, например с помощью [goverter](https://goverter.jmattheis.de/).

Ладно, с этим закончили, теперь мы умеем преобразовывать объекты из нашей игры в ответы клиентам, осталось написать сервис, который будет
вызывать игровые методы через фасад, а наружу отдавать наши DTO.

## Добавляем API-сервис

Перед созданием сервиса давайте заведем исключение под случай, когда под переданным индексом нет предмета.

Разместим эту ошибку в `labs/lab6/service.go`:

```go
package main

import (
	"errors"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/game"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/item"
)

var errInventoryIndex = errors.New("нет предмета с таким индексом")
```

Отлично, теперь давайте напишем сам `GameApiService`. Через него контроллеры будут обращаться к игровому фасаду. 

Например, при продаже предмета этот сервис проверит запрос, вызовет метод фасада для продажи предмета и вернет результат вместе с обновленными данными героя.

Получим что-то вот такое:

```go
type GameApiService struct {
	game     *game.GameFacade
	mapper   ApiMapper
}

func newService(file string) *GameApiService {
	game := game.NewGameFacade(file)
	return &GameApiService{game, ApiMapper{game}}
}
func (s *GameApiService) hero(name string) (HeroResponse, error) {
	h, err := s.game.Hero(name)
	if err != nil {
		return HeroResponse{}, err
	}
	return s.mapper.hero(h), nil
}
func (s *GameApiService) heroes() ([]HeroResponse, error) {
	list, err := s.game.Heroes()
	if err != nil {
		return nil, err
	}
	return mapped(list, s.mapper.hero), nil
}
func (s *GameApiService) classes() ([]HeroClassResponse, error) {
	classes := []HeroClassResponse{}
	for _, c := range s.game.HeroClasses() {
		kit, err := s.game.StarterKit(c.Code())
		if err != nil {
			return nil, err
		}
		classes = append(classes, s.mapper.heroClass(c, kit))
	}
	return classes, nil
}
func (s *GameApiService) locations() ([]LocationResponse, error) {
	return mapped(s.game.Locations(), s.mapper.location), nil
}
func (s *GameApiService) tactics() ([]TacticResponse, error) {
	return mapped(s.game.Tactics(), s.mapper.tactic), nil
}
func (s *GameApiService) shop() ([]ItemResponse, error) {
	list, err := s.game.Showcase()
	if err != nil {
		return nil, err
	}
	return mapped(list, s.mapper.item), nil
}
func (s *GameApiService) create(q CreateHeroRequest) (HeroResponse, error) {
	h, err := s.game.CreateHero(q.Name, q.HeroClassCode)
	if err != nil {
		return HeroResponse{}, err
	}
	return s.mapper.hero(h), nil
}
func (s *GameApiService) checkInventory(name string, q InventoryRequest) (item.Item, error) {
	h, err := s.game.Hero(name)
	if err != nil {
		return nil, err
	}
	inv := h.Inventory()
	if q.InventoryIndex < 0 || q.InventoryIndex >= len(inv) {
		return nil, errInventoryIndex
	}
	return inv[q.InventoryIndex], nil
}
func (s *GameApiService) buy(name string, q PurchaseRequest) (TradeResponse, error) {
	it, err := s.game.Buy(name, q.ItemCode)
	if err != nil {
		return TradeResponse{}, err
	}
	h, err := s.hero(name)
	return s.mapper.toTradeResponse(it, -it.Price(), h), err
}
func (s *GameApiService) sell(name string, q InventoryRequest) (TradeResponse, error) {
	it, err := s.checkInventory(name, q)
	if err != nil {
		return TradeResponse{}, err
	}
	price, err := s.game.Sell(name, q.InventoryIndex)
	if err != nil {
		return TradeResponse{}, err
	}
	h, err := s.hero(name)
	return s.mapper.toTradeResponse(it, price, h), err
}
func (s *GameApiService) equip(name string, q InventoryRequest) (EquipmentChangeResponse, error) {
	it, err := s.checkInventory(name, q)
	if err != nil {
		return EquipmentChangeResponse{}, err
	}
	if err = s.game.Equip(name, q.InventoryIndex); err != nil {
		return EquipmentChangeResponse{}, err
	}
	h, err := s.hero(name)
	return s.mapper.toEquipmentChangeResponse(it, h), err
}
func (s *GameApiService) explore(name string, q ExpeditionRequest) (ExpeditionResultResponse, error) {
	report, err := s.game.Explore(name, q.LocationCode, q.TacticCode)
	if err != nil {
		return ExpeditionResultResponse{}, err
	}
	h, err := s.hero(name)
	return s.mapper.toExpeditionResultResponse(report, h), err
}
func (s *GameApiService) journal(name string) ([]ExpeditionResponse, error) {
	if _, err := s.game.Hero(name); err != nil {
		return nil, err
	}
	return mapped(s.game.Journal(name), s.mapper.expedition), nil
}
```

В целом наш сервис это просто прослойка над фасадом. С небольшой дополнительной логикой при продаже предмета из инвентаря.

Сервис создаем в `handler` вместе с HTTP-приложением и кладем в `apiState`. Маршруты этого экземпляра ходят только в него.

Хорошо, сервис написан, переходим к контроллерам, которые будут принимать запросы клиентов.

## Пишем HTTP-контроллеры

Разобьем обработчики на три группы. Начнем с игрового каталога, затем добавим создание и чтение героев, а под конец займемся игровыми действиями.

### Игровой каталог

Из каталога клиент узнает, какие классы героев, локации и тактики доступны игроку и что можно купить в магазине.

Создадим `labs/lab6/controllers.go`. Каждую операцию регистрируем в Huma: путь, краткое описание и группа попадут в OpenAPI. Начнем с каталога:

```go
package main

import (
	"context"
	"net/http"
	"net/url"
	"sync"

	"github.com/danielgtaylor/huma/v2"
)

type apiState struct {
	game *GameApiService
	lock sync.Mutex
}

type named struct {
	HeroName string `path:"heroName"`
}

func register(api huma.API, state *apiState) {
	catalog := "Игровой каталог"
	get(api, state, catalog, "Классы героев и стартовое снаряжение", http.MethodGet, "/api/v1/hero-classes", func() ([]HeroClassResponse, error) {
		return state.game.classes()
	})
	get(api, state, catalog, "Локации и рекомендуемые уровни", http.MethodGet, "/api/v1/locations", func() ([]LocationResponse, error) {
		return state.game.locations()
	})
	get(api, state, catalog, "Тактики боя", http.MethodGet, "/api/v1/tactics", func() ([]TacticResponse, error) {
		return state.game.tactics()
	})
	get(api, state, catalog, "Ассортимент магазина", http.MethodGet, "/api/v1/shop/items", func() ([]ItemResponse, error) {
		return state.game.shop()
	})
```

`get` — короткая регистрация операции без тела запроса. Ее допишем в конец файла. Возвращаемое значение Huma отправит в теле HTTP-ответа в виде JSON. Как раз то, что нам и надо!

Хорошо, с каталогом разобрались, переходим к героям.

### Герои

В том же файле добавим обработчики для создания и чтения героев:

```go
	heroes := "Герои"
	get(api, state, heroes, "Список героев", http.MethodGet, "/api/v1/heroes", func() ([]HeroResponse, error) {
		return state.game.heroes()
	})
	huma.Register(api, operation(heroes, "Создать героя", http.MethodPost, "/api/v1/heroes", 201, "400", "409"), func(_ context.Context, input *struct {
		Body CreateHeroRequest
	}) (*struct {
		Location string `header:"Location"`
		Body     HeroResponse
	}, error) {
		state.lock.Lock()
		defer state.lock.Unlock()
		hero, err := state.game.create(input.Body)
		if err != nil {
			return nil, asAPI(err)
		}
		return &struct {
			Location string `header:"Location"`
			Body     HeroResponse
		}{Location: "/api/v1/heroes/" + url.PathEscape(hero.Name), Body: hero}, nil
	})
	huma.Register(api, operation(heroes, "Герой, инвентарь, экипировка и достижения", http.MethodGet, "/api/v1/heroes/{heroName}", 200, "404"), func(_ context.Context, input *named) (*struct{ Body HeroResponse }, error) {
		state.lock.Lock()
		defer state.lock.Unlock()
		hero, err := state.game.hero(input.HeroName)
		if err != nil {
			return nil, asAPI(err)
		}
		return &struct{ Body HeroResponse }{hero}, nil
	})
```

В пути `/api/v1/heroes/{heroName}` часть `{heroName}` — это переменная пути.

Например, при запросе `GET /api/v1/heroes/Arthur` в поле `HeroName` попадет имя `Arthur`. Тег `path` связывает его с адресом. Подробнее о параметрах пути можно почитать [в документации Huma](https://huma.rocks/features/request-inputs/).

Откуда возьмется DTO при создании героя? Huma прочитает JSON из тела запроса в поле `Body` и проверит теги до вызова функции. Если клиент передаст имя из одних пробелов, до фасада запрос не дойдет.

При создании героя вернем статус `201` и заполним заголовок `Location`. Адрес строим через `url.PathEscape`, чтобы кириллица и пробелы корректно кодировались. В `operation` для Swagger UI указаны ответы `400` и `409`. Для остальных успешных запросов нам хватит ответа с JSON и статусом `200`. Тип `named` — это структура с одним полем `HeroName`, ее объявим рядом с `apiState`.

### Игровые действия

Остались игровые действия. Добавим сюда покупку и продажу предметов, смену экипировки и походы в экспедицию.

В целом, опять же, общая структура похожая. Допишем `labs/lab6/controllers.go`:

```go
	play := "Игра"
	post(api, state, play, "Купить предмет", "/api/v1/heroes/{heroName}/purchases", []string{"400", "404", "409"}, func(name string, body PurchaseRequest) (TradeResponse, error) {
		return state.game.buy(name, body)
	})
	post(api, state, play, "Продать предмет из инвентаря", "/api/v1/heroes/{heroName}/sales", []string{"400", "404"}, func(name string, body InventoryRequest) (TradeResponse, error) {
		return state.game.sell(name, body)
	})
	post(api, state, play, "Экипировать предмет", "/api/v1/heroes/{heroName}/equipment-changes", []string{"400", "404"}, func(name string, body InventoryRequest) (EquipmentChangeResponse, error) {
		return state.game.equip(name, body)
	})
	post(api, state, play, "Провести экспедицию", "/api/v1/heroes/{heroName}/expeditions", []string{"400", "404"}, func(name string, body ExpeditionRequest) (ExpeditionResultResponse, error) {
		return state.game.explore(name, body)
	})
	huma.Register(api, operation(play, "Журнал экспедиций", http.MethodGet, "/api/v1/heroes/{heroName}/expeditions", 200, "404"), func(_ context.Context, input *named) (*struct{ Body []ExpeditionResponse }, error) {
		state.lock.Lock()
		defer state.lock.Unlock()
		journal, err := state.game.journal(input.HeroName)
		if err != nil {
			return nil, asAPI(err)
		}
		return &struct{ Body []ExpeditionResponse }{journal}, nil
	})
}

func get[T any](api huma.API, state *apiState, tag, summary, method, path string, load func() (T, error)) {
	huma.Register(api, operation(tag, summary, method, path, 200), func(context.Context, *struct{}) (*struct{ Body T }, error) {
		state.lock.Lock()
		defer state.lock.Unlock()
		body, err := load()
		if err != nil {
			return nil, asAPI(err)
		}
		return &struct{ Body T }{body}, nil
	})
}

func post[Req any, Resp any](api huma.API, state *apiState, tag, summary, path string, errors []string, run func(string, Req) (Resp, error)) {
	huma.Register(api, operation(tag, summary, http.MethodPost, path, 200, errors...), func(_ context.Context, input *struct {
		HeroName string `path:"heroName"`
		Body     Req
	}) (*struct{ Body Resp }, error) {
		state.lock.Lock()
		defer state.lock.Unlock()
		body, err := run(input.HeroName, input.Body)
		if err != nil {
			return nil, asAPI(err)
		}
		return &struct{ Body Resp }{body}, nil
	})
}

func operation(tag, summary, method, path string, status int, errors ...string) huma.Operation {
	responses := map[string]*huma.Response{
		"500": {Description: "Внутренняя ошибка сервера"},
	}
	descriptions := map[string]string{
		"400": "Некорректный запрос",
		"404": "Герой не найден",
		"409": "Конфликт состояния героя",
	}
	for _, code := range errors {
		responses[code] = &huma.Response{Description: descriptions[code]}
	}
	return huma.Operation{
		OperationID:   method + " " + path,
		Method:        method,
		Path:          path,
		Summary:       summary,
		Tags:          []string{tag},
		DefaultStatus: status,
		Responses:     responses,
	}
}
```

Покупка, продажа, экипировка и экспедиция устроены одинаково, поэтому их регистрацию собрали в `post`. В квадратных скобках два типа: `Req` — тело запроса, `Resp` — тело ответа. Путь пишем целиком, коды ошибок — обычным списком строк. Внутри `post` только берет блокировку, вызывает сервис и переводит ошибку. Саму игру делает `GameApiService`. Группу и статусы для Swagger UI задает `operation`.

У всех методов имя героя приходит из общего пути `/api/v1/heroes/{heroName}`. Контроллер передает его в `GameApiService` вместе с данными запроса.

Хорошо, контроллеры написаны, но вот логики обработки ошибок для нашего HTTP API у нас пока нет. Давайте исправлять.

## Обрабатываем ошибки в одном месте

Чтобы не писать одинаковую обработку ошибок в каждом контроллере, соберем ее в одном месте. Huma сама проверяет теги полей. Пустую строку из пробелов отсечем в `Resolve`: стандартный шаблон имени пробел пропускает. Игровые ошибки переведем в наш JSON в `asAPI`. В `labs/lab6/http.go` получится что-то такое:

```go
package main

import (
	"errors"
	"log"
	"net/http"
	"regexp"
	"strings"
	"unicode/utf8"

	"github.com/danielgtaylor/huma/v2"
	"github.com/tidbid-kt/tech-prog-labs-2026-go/labs/lab3/core"
)

var validName = regexp.MustCompile(`^[\pL\pN _-]+$`)

func rejectBlank(value, field string, heroName bool) []error {
	if strings.TrimSpace(value) == "" || (heroName && (!validName.MatchString(value) || utf8.RuneCountInString(value) > 20)) {
		return []error{&huma.ErrorDetail{Message: "Проверьте значение поля", Location: "body." + field}}
	}
	return nil
}

func (r *CreateHeroRequest) Resolve(huma.Context, *huma.PathBuffer) []error {
	return append(rejectBlank(r.Name, "name", true), rejectBlank(r.HeroClassCode, "heroClassCode", false)...)
}
func (r *PurchaseRequest) Resolve(huma.Context, *huma.PathBuffer) []error {
	return rejectBlank(r.ItemCode, "itemCode", false)
}
func (r *ExpeditionRequest) Resolve(huma.Context, *huma.PathBuffer) []error {
	return append(rejectBlank(r.LocationCode, "locationCode", false), rejectBlank(r.TacticCode, "tacticCode", false)...)
}

type statusError struct {
	status  int
	Code    string       `json:"code"`
	Message string       `json:"message"`
	Fields  []FieldError `json:"fields"`
}

func (e *statusError) Error() string             { return e.Message }
func (e *statusError) GetStatus() int            { return e.status }
func (e *statusError) ContentType(string) string { return "application/json" }

func init() {
	huma.NewError = func(status int, message string, errs ...error) huma.StatusError {
		if status == http.StatusUnprocessableEntity {
			status = http.StatusBadRequest
		}
		fields := make([]FieldError, 0)
		code := "VALIDATION_ERROR"
		for _, err := range errs {
			detail, ok := err.(huma.ErrorDetailer)
			if !ok || detail.ErrorDetail() == nil {
				continue
			}
			item := detail.ErrorDetail()
			name := item.Location
			if dot := strings.LastIndex(name, "."); dot >= 0 {
				name = name[dot+1:]
			}
			if name != "" {
				fields = append(fields, FieldError{name, "Проверьте значение поля"})
			}
		}
		if status >= 500 {
			log.Print(message)
			return &statusError{status, "INTERNAL_ERROR", "Не удалось выполнить запрос", []FieldError{}}
		}
		if len(fields) > 0 {
			message = fields[0].Message
		}
		return &statusError{status, code, message, fields}
	}
}

func asAPI(err error) error {
	if err == nil {
		return nil
	}
	var already *statusError
	if errors.As(err, &already) {
		return already
	}
	status, code, message := 500, "INTERNAL_ERROR", "Не удалось выполнить запрос"
	fields := []FieldError{}
	var unknown *core.UnknownCodeError
	switch {
	case errors.As(err, &unknown):
		status, code = 400, "UNKNOWN_CODE"
	case errors.Is(err, core.ErrHeroNotFound):
		status, code = 404, "HERO_NOT_FOUND"
	case errors.Is(err, core.ErrHeroNameTaken):
		status, code = 409, "HERO_NAME_TAKEN"
	case errors.Is(err, core.ErrInsufficientGold):
		status, code = 409, "INSUFFICIENT_GOLD"
	case errors.Is(err, errInventoryIndex):
		status, code = 400, "INVALID_INVENTORY_INDEX"
	}
	if status < 500 {
		message = err.Error()
	} else {
		log.Print(err)
	}
	return &statusError{status, code, message, fields}
}
```

Huma сама превращает ошибки проверки полей в ответ `400`. В `init` мы подменяем `huma.NewError`, чтобы клиент получил наш `ApiError`, а не чужой формат. Код `422`, которым Huma отмечает невалидные поля, меняем на `400`.

В `asAPI` узнаем исходную ошибку через `errors.Is` или `errors.As` и возвращаем соответствующий `statusError`. Для пустого имени Huma положит поле `name` в `fields`. При ошибках игры, скажем при нехватке золота, список останется пустым.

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

До этого мы запускали игру через терминал. Теперь добавим отдельную точку входа, которая запустит наш HTTP-сервер. В `handler` соберем контроллеры и подключим Swagger UI, а в `main` запустим сервер. Получится что-то такое в `labs/lab6/main.go`:

```go
package main

import (
	"encoding/json"
	"log"
	"net/http"
	"os"

	"github.com/danielgtaylor/huma/v2"
	"github.com/danielgtaylor/huma/v2/adapters/humago"
)

func handler(file string) http.Handler {
	mux := http.NewServeMux()
	config := huma.DefaultConfig("API нашей замечательной игры", "1.0.0")
	config.SchemasPath = ""
	config.DocsRenderer = huma.DocsRendererSwaggerUI
	config.DocsRendererConfig = map[string]any{"tryItOutEnabled": true}
	config.Servers = []*huma.Server{{URL: "/"}}
	api := humago.New(mux, config)
	register(api, &apiState{game: newService(file)})
	mux.HandleFunc("GET /openapi", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(api.OpenAPI())
	})
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if e := recover(); e != nil {
				log.Print(e)
				w.Header().Set("Content-Type", "application/json")
				w.WriteHeader(http.StatusInternalServerError)
				json.NewEncoder(w).Encode(statusError{Code: "INTERNAL_ERROR", Message: "Не удалось выполнить запрос", Fields: []FieldError{}})
			}
		}()
		mux.ServeHTTP(w, r)
	})
}
func main() {
	port := os.Getenv("PORT")
	if port == "" {
		port = "8080"
	}
	file := os.Getenv("GAME_SAVE_FILE")
	if file == "" {
		file = "saves/api-heroes.json"
	}
	log.Fatal(http.ListenAndServe("127.0.0.1:"+port, handler(file)))
}
```

### Общие компоненты

Для всего приложения создаем один игровой фасад и один `GameApiService`. Передаем фасаду путь к файлу героев. Когда дойдем до тестов, сможем подставить временный файл. Теперь каждому контроллеру будет доступна одна и та же игра.

`DefaultConfig` задает название нашего API и версию контракта. `DocsRendererSwaggerUI` открывает Swagger UI, а `tryItOutEnabled` сразу показывает форму запроса. Адрес сервера `/` значит, что запросы уйдут на тот же хост, с которого открыли документацию. Дальше давайте разберемся с настройками нашего сервера.

### Настройки сервера

Куда будут сохраняться герои и по какому адресу открыть Swagger UI? По умолчанию игра пишет героев в `saves/api-heroes.json`. Через переменную окружения `GAME_SAVE_FILE` можно указать другой путь. Относительный путь отсчитывается от рабочей директории процесса. У API отдельное сохранение, поэтому игра через HTTP API не перезаписывает героев, созданных через терминал.

По адресу `/openapi` сервер отдаст собранный контракт, а по `/docs` — Swagger UI. Сам интерфейс Swagger UI скачивается браузером, для этого понадобится интернет.

Супер, мы на финишной прямой, давайте запустим наш сервер и проверим, все ли с ним хорошо!

## Запускаем сервер и проверяем руками

Теперь запустим наш сервер и пройдем небольшой сценарий от лица игрока. Создадим героя, купим ему снаряжение и отправимся в экспедицию.

Все команды ниже выполняются из каталога проекта, где лежит `go.mod`. Для запуска сервера выполним:

```bash
go run ./labs/lab6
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

Напишем три интеграционных теста, которые отправляют запросы нашему HTTP-обработчику.

1. **Чтение созданного ресурса.** Отправим `POST /api/v1/heroes` с именем на кириллице и получим `201 Created`.
   Возьмем адрес героя из заголовка `Location` и выполним по нему `GET`. Проверим статус `200` и JSON героя.
2. **Ошибка одного запроса.** Отправим имя героя, состоящее только из пробелов. Ожидаем статус `400`.
3. **Продажа по неверному индексу.** Купим один предмет и попробуем продать предмет с индексом 1. Проверим `400 INVALID_INVENTORY_INDEX`, затем прочитаем героя и убедимся, что покупка осталась в инвентаре.

Создадим файл `labs/lab6/api_test.go`:

```go
package main

import (
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"path/filepath"
	"reflect"
	"strings"
	"testing"
)

type reply struct {
	status   int
	location string
	body     map[string]any
}

func client(t *testing.T) func(string, string, string) reply {
	app := handler(filepath.Join(t.TempDir(), "heroes.json"))
	return func(method, path, body string) reply {
		req := httptest.NewRequest(method, path, strings.NewReader(body))
		req.Header.Set("Content-Type", "application/json")
		res := httptest.NewRecorder()
		app.ServeHTTP(res, req)
		var data map[string]any
		if err := json.Unmarshal(res.Body.Bytes(), &data); err != nil {
			t.Fatal(err)
		}
		delete(data, "$schema")
		return reply{res.Code, res.Header().Get("Location"), data}
	}
}
func TestReadCreatedHero(t *testing.T) {
	// Arrange
	send := client(t)
	// Act
	created := send(http.MethodPost, "/api/v1/heroes", `{"name":"Маг Артур","heroClassCode":"mage"}`)
	loaded := send(http.MethodGet, created.location, "")
	// Assert
	if created.status != 201 || !strings.Contains(created.location, "%20") || loaded.status != 200 || !reflect.DeepEqual(loaded.body, created.body) {
		t.Fatal(created, loaded)
	}
}
func TestBlankName(t *testing.T) {
	// Arrange
	send := client(t)
	// Act
	result := send(http.MethodPost, "/api/v1/heroes", `{"name":" ","heroClassCode":"mage"}`)
	// Assert
	if result.status != 400 || result.body["code"] != "VALIDATION_ERROR" {
		t.Fatal(result)
	}
}
func TestInvalidInventoryIndex(t *testing.T) {
	// Arrange
	send := client(t)
	created := send(http.MethodPost, "/api/v1/heroes", `{"name":"Merlin","heroClassCode":"mage"}`)
	purchase := send(http.MethodPost, created.location+"/purchases", `{"itemCode":"chainmail"}`)
	body, _ := json.Marshal(map[string]any{"inventoryIndex": 1})
	// Act
	sale := send(http.MethodPost, created.location+"/sales", string(body))
	hero := send(http.MethodGet, created.location, "")
	// Assert
	if sale.status != 400 || sale.body["code"] != "INVALID_INVENTORY_INDEX" || !reflect.DeepEqual(hero.body, purchase.body["hero"]) {
		t.Fatal(sale, hero)
	}
}
```

В первом тесте обратите внимание на второй запрос. Сервер сам указал путь к созданному герою в заголовке `Location`. Передадим его тестовому клиенту. Если сервер ошибется при кодировании пробела или кириллицы в имени "Маг Артур", тест обнаружит это при попытке прочитать героя.

Во втором тесте имя из одного пробела проходит разбор JSON, но нарушает правило валидации имени. Тестовый клиент получит ответ сервера и при статусе `400`. Поэтому в одном тесте мы можем проверить и статус, и причину ошибки в JSON через поле `code`.

В третьем тесте единственный предмет лежит под индексом 0. После отказа в продаже по индексу 1 снова запрашиваем героя и сравниваем его с полем `hero` из ответа на покупку. Так тест проверяет и ошибку, и сохранность игрового состояния. Huma дописывает `$schema` только в корень ответа, у вложенного героя этого поля нет, поэтому тестовый клиент убирает его перед сравнением.

Как эти запросы попадают на наш сервер? Функция `httptest.NewRequest` создаст HTTP-запрос, а `httptest.NewRecorder` запомнит статус, заголовки и тело ответа. Передаем оба в `ServeHTTP` нашего маршрутизатора. Запрос проходит через настоящий контроллер прямо в процессе теста. Как и в пятой лабе, для файлов используем `t.TempDir()`.

Запустим все тесты, включая предыдущие лабораторные:

```bash
go test ./...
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
