# Ночные лесные засады (Night Forest Ambush)

> Мод-фича travnik AI edition. Рейдовые отряды врага атакуют лагерь игрока ночью
> в лесных секторах, встреча происходит в формате засады: наёмники в центре,
> враги кольцом вокруг.

---

## Игровое описание

Каждый игровой час ночью (22:00–05:59) скрипт проверяет сектора, где стоят
наёмники игрока. Если наёмник находится в лесном секторе, свободном от врагов,
а рядом есть вражеский сектор с войсками — из него выдвигается рейдовый отряд.
Отряд прибывает в течение ~20 минут игрового времени, и встреча происходит
как засада: наёмники оказываются в центре сектора, окружённые врагами.

**Условия рейда:**

- Ночное время: 22:00–05:59
- Наёмники игрока в секторе (поверхностный уровень)
- Сектор — лес (TROPICS или DENSE местность)
- В секторе нет врагов (`hostiles == 0`)
- Сектор не под контролем врага
- Рядом есть вражеский сектор с максимальным числом войск (приоритет) или
  хотя бы вражде́нный сосед (fallback)
- Прошёл кулдаун с предыдущего рейда (`RaidCooldownHours`, по умолчанию 6 часов)

**Особенности боя:**

- Засада срабатывает только для рейдовых отрядов, созданных Lua-скриптом.
  Обычные патрули и вторжения врага засаду не устраивают.
- Скаут в отряде предотвращает засаду (как и в оригинальной механике движка).
- Отряд движется мгновенно (`SendGroupToSectorNow`), минуя почасовой расчёт
  времени пути и ночной сон вражеских групп.

**Управление (через Lua-консоль, Alt+\):**

- `NightAmbushControl(1)` / `NightAmbushControl(0)` — включить/выключить
  ночные засады (факт 431)
- `NightAmbushStats()` — число проведённых рейдов (факт 432)

---

## Конфигурация

Все параметры — в `Data-User\Scripts\HourlyUpdate.lua`, таблица `NightAmbush`:

```lua
NightAmbush = {
    ChancePerHour     = 100,  -- % шанс проверки за каждый ночной час
    RaidCooldownHours = 6,    -- часов до следующей засады после выдвижения отряда (0 - без ограничения)
    TravelMinutes     = 20,   -- минут на переход отряда до сектора игрока
    MinTroops         = 3,    -- мин. regular в рейдовом отряде
    MaxTroops         = 4,    -- макс. regular
    MinElites         = 1,    -- мин. elite
    MaxElites         = 2,    -- макс. elite
    LogMessages       = true, -- выводить [LUA] сообщения о выдвижении отряда
}
```

Пользовательские сообщения — в `Data-User\Scripts\Messages.lua` (английский) и
`Russian.Messages.lua` (русский). Файл загружается C++ с языковым префиксом,
ключи таблицы `Messages`:

| Ключ | Назначение |
|------|-----------|
| `NightAmbushSpawned` | Сообщение о выдвижении рейда. Плейсхолдеры `string.format`: `%d` — состав отряда, `%d/%d` — сектор выхода, `%d/%d` — сектор цели |
| `NightAmbushInProgress` | Сообщение при срабатывании кулдауна |
| `HourlyQuestUpdateStart` / `HourlyQuestUpdateEnd` | Отладочные сообщения часового тика |

---

## Состояние (факты)

| Факт | Константа | Назначение | Сохраняется в сейве |
|------|-----------|-----------|:---:|
| 431 | `FACT_NIGHT_AMBUSH_ENABLED` | Мастер-ключ: 1 = ночные засады включены (управление `NightAmbushControl`) | да |
| 432 | `FACT_NIGHT_AMBUSH_COUNT` | Счётчик проведённых рейдов | да |
| 433/434 | `FACT_NIGHT_AMBUSH_TIME_LO/HI` | Время последнего выдвижения: абсолютные часы (`день*24+час` = `HOURS_PER_DAY`), младший/старший байт; кулдаун = `LO + HI*FACT_VALUE_MAX` | да |

---

## Константы

Все магические числа вынесены в именованные константы. Источник истины для
фактов и флагов — C++ (`LuaInitNPCs.h`), в Lua объявлены синхронизированные копии.

### C++ (`Strategic\LuaInitNPCs.h`)

```cpp
// флаги для SetGroupFlag/GetGroupFlag (ссылаются на GROUPFLAG_* из Strategic Movement.h)
#define LUAGROUPFLAG_HIGH_POTENTIAL_FOR_AMBUSH  (GROUPFLAG_HIGH_POTENTIAL_FOR_AMBUSH)  // 0x10
#define LUAGROUPFLAG_RAID_GROUP                 (GROUPFLAG_RAID_GROUP)                 // 0x40

// факты рейдов (движковые заканчиваются на FACT_CONVO_MANUEL = 430, NUM_FACTS = 500)
#define FACT_NIGHT_AMBUSH_ENABLED  431
#define FACT_NIGHT_AMBUSH_COUNT    432
#define FACT_NIGHT_AMBUSH_TIME_LO  433
#define FACT_NIGHT_AMBUSH_TIME_HI  434

// радиусы кольца засады (те же значения, что в оригинальном garrison-коде Soldier Init List.cpp)
#define AMBUSH_RING_INNER_RADIUS   ( VISION_RANGE * 3 / 4 )
#define AMBUSH_RING_OUTER_RADIUS   ( VISION_RANGE + DAY_VISION_RANGE / 2 )
#define AMBUSH_MERC_CENTER_RADIUS  4   // радиус расстановки наёмников вокруг центра

const STR SCRIPTS_MESSAGES_FILENAME = "Messages.lua";
```

### Режимы часового обновления (`GameSettings.h`)

```cpp
enum HOURLY_QUEST_UPDATE_MODES
{
    HOURLY_QUEST_CPP_ONLY = 0,   // (default) только C++, Lua не вызывается
    HOURLY_QUEST_CPP_AND_LUA,    // C++ + дополнение из HourlyUpdate.lua
    HOURLY_QUEST_LUA_ONLY,       // полностью Lua, fallback на C++ при ошибке скрипта
};
```

### Lua (`HourlyUpdate.lua`)

```lua
-- флаги групп (см. GROUPFLAG_* в Strategic Movement.h)
LUAGROUPFLAG_HIGH_POTENTIAL_FOR_AMBUSH = 0x10
LUAGROUPFLAG_RAID_GROUP                = 0x40

-- факты (см. FACT_NIGHT_AMBUSH_* в LuaInitNPCs.h)
FACT_NIGHT_AMBUSH_ENABLED = 431
FACT_NIGHT_AMBUSH_COUNT   = 432
FACT_NIGHT_AMBUSH_TIME_LO = 433
FACT_NIGHT_AMBUSH_TIME_HI = 434

-- время
HOURS_PER_DAY          = 24
SECTORS_PER_MAP_ROW    = 16
FACT_VALUE_MAX         = 256   -- ёмкость одного факта (8 бит) для упаковки времени
MESSAGE_COLOR_LTYELLOW = 144   -- цвет сообщений [LUA] (FONT_MCOLOR_LTYELLOW)

-- ночное время рейдов
NIGHT_START_HOUR = 22
NIGHT_END_HOUR   = 5
```

**Примечание**: при изменении значений фактов/флагов не забудьте синхронизировать
C++ (`LuaInitNPCs.h`) и Lua (`HourlyUpdate.lua`).

---

## Lua-скрипт: `HourlyUpdate.lua`

Вызывается почасово из C++ (`LetLuaHourlyQuestUpdate`, режим
`HOURLY_QUEST_UPDATE_MODE`). Основные функции:

| Функция | Назначение |
|---------|-----------|
| `HourlyQuestUpdate()` | Точка входа. Дублирует/заменяет C++ логику квестов (режимы 1/2), вызывает `NightForestAmbush()` |
| `NightForestAmbush()` | Главная проверка: ночь → шанс → кулдаун → поиск сектора → создание отряда |
| `FindRaiderSpawnSector( x, y )` | Выбор сектора выхода: соседний вражеский сектор с максимумом войск (`NumNonPlayerTeamInSector`), fallback — любой вражде́нный сосед |
| `IsForestSector( x, y )` | Лесная местность: `TROPICS` или `DENSE` (таблица `Terrain` соответствует движковому enum) |
| `IsEnemyControlled( x, y )` | Контроль врага через `SectorEnemyControlled( StrategicIndex( x, y ) )` |
| `SectorID( x, y )` | Стратегический ID сектора 0..255: `(y-1)*SECTORS_PER_MAP_ROW + (x-1)` |
| `StrategicIndex( x, y )` | Индекс `StrategicMap[]`: `x + y*MAP_WORLD_X` |
| `LogHookMessage( msg )` | Вывод в message log через `SetScreenMsg(MESSAGE_COLOR_LTYELLOW, ...)` |

Последовательность `NightForestAmbush`:

```lua
1. CheckFact( FACT_NIGHT_AMBUSH_ENABLED )   -- мастер-ключ
2. ночь: NIGHT_START_HOUR..NIGHT_END_HOUR
3. шанс ChancePerHour
4. кулдаун: GetFact(FACT_NIGHT_AMBUSH_TIME_LO) + GetFact(FACT_NIGHT_AMBUSH_TIME_HI)*FACT_VALUE_MAX
5. перебор секторов 1..SECTORS_PER_MAP_ROW: HasPlayerMercs + IsForestSector
   + GetNumHostilesInSector == 0 + not IsEnemyControlled
6. FindRaiderSpawnSector -> сектор выхода
7. grpID = CreateEnemyGroup(sectorID, 0, troops, elites)
8. SetGroupFlag( grpID, LUAGROUPFLAG_RAID_GROUP, true )  -- рейдовая группа
9. SetGroupHighAmbushPotential( grpID )                  -- 90% засада
10. SendGroupToSectorNow( grpID, x, y, TravelMinutes )
11. статистика (FACT_NIGHT_AMBUSH_COUNT), время выдвижения
    (FACT_NIGHT_AMBUSH_TIME_LO/HI)
```

---

## Новые C++ → Lua биндинги

Все биндинги зарегистрированы в `LetLuaHourlyQuestUpdate` (`Strategic\LuaInitNPCs.cpp`).

### `CreateEnemyGroup( sectorID, numAdmins, numTroops, numElites )`

Создаёт вражеский отряд, выходящий из сектора `sectorID` (0..255).
Возвращает `groupID` или `nil`.
Обёртка над `CreateNewEnemyGroupDepartingFromSector` (Strategic Movement.cpp).

### `SetGroupFlag( groupID, flag, on )`

Установить/снять флаг на стратегическом отряде. `on` — `true`/`false`
(опционально, по умолчанию `true`). Возвращает `true` при успехе.
Документированные значения `flag`:

| Флаг | Константа | Эффект |
|------|-----------|--------|
| `LUAGROUPFLAG_HIGH_POTENTIAL_FOR_AMBUSH` (0x10) | `GROUPFLAG_HIGH_POTENTIAL_FOR_AMBUSH` | Встреча с отрядом — засада (90%) |
| `LUAGROUPFLAG_RAID_GROUP` (0x40) | `GROUPFLAG_RAID_GROUP` | Рейдовая группа: нападение на сектор игрока становится засадой |

### `GetGroupFlag( groupID, flag )`

Проверить флаг отряда. Возвращает `true`/`false`.

### `SendGroupToSectorNow( groupID, sectorX, sectorY, delayMinutes )`

Немедленно отправить отряд в сектор, переопределяя штатное время пути.
Отряд прибывает через `delayMinutes` минут игрового времени.
Обходит: почасовой расчёт traverse time, ночной сон вражеских групп
(6–8 часов на сектор!), `DelayEnemyGroupsIfPathsCross`.
Реализация: `RemoveGroupWaypoints` → `AddWaypointToGroup` →
`InitiateGroupMovementToNextSector` → переустановка события
`EVENT_GROUP_ARRIVAL` на `GetWorldTotalMin() + delayMinutes`.
Возвращает `true` при успехе.

### `AddWaypointToGroup( groupID, sectorX, sectorY )`

Добавить waypoint отряду (координаты сектора 1..16).
Обёртка над `AddWaypointToGroup` (Strategic Movement.cpp).

### Прочие используемые биндинги (существовавшие ранее)

`GetWorldHour`, `GetWorldDay`, `SetFact`/`GetFact`, `CheckFact`,
`SetFactTrue`/`SetFactFalse`, `SetScreenMsg(144, str)`,
`NumNonPlayerTeamInSector( x, y, team )` (ENEMY_TEAM = 1),
`GetNumHostilesInSector( x, y, z )`, `GetSectorTerrain( x, y )`,
`SectorEnemyControlled( strategicIndex )`, `PlayerMercsInSector( x, y, z )`,
`SetGroupHighAmbushPotential( groupID )`.

---

## Изменения в C++ коде

Все изменения помечены `// travnik:`.

### `Strategic\Strategic Movement.h`

```cpp
// travnik: marks enemy groups created by lua script (night raid) ...
#define GROUPFLAG_RAID_GROUP  0x00000040
```

Новый флаг группы. `uiFlags` группы сохраняется в сейв целиком
(`SaveStrategicMovementGroupsToSaveGameFile` пишет `sizeof(GROUP)`),
флаг переживает сохранение/загрузку. Старые сейвы совместимы —
структура GROUP не менялась.

### `Strategic\Strategic Movement.cpp` — `CheckConditionsForBattle()`

Ветка для неигроковой (вражеской) группы: если отряд, атакующий сектор
игрока, имеет `GROUPFLAG_RAID_GROUP`, глобальный флаг
`gfHighPotentialForAmbush` устанавливается. Без этого PBI не узнавал о засаде
(оригинальный код проверял флаг только для player-групп).

### `Strategic\PreBattle Interface.cpp` — `InitPreBattleInterface()`

В else-ветке (вражеская группа атакует сектор игрока): если
`ENEMY_ENCOUNTER_CODE` + `gfHighPotentialForAmbush` + нет скаута → код встречи
становится `ENEMY_AMBUSH_CODE`. Оригинальная проверка засады существовала
только в ветке `gpBattleGroup->fPlayer` (игрок входит в сектор / отступает).

### `Strategic\Queen Command.cpp` — `PrepareEnemyForSectorBattle()`

В начале функции, при `ENEMY_AMBUSH_CODE`: все наёмники игрока в секторе
(активные, живые, в секторе, не транспорт) телепортируются к центру карты
(`gMapInformation.sCenterGridNo`) через `FindRandomGridNoFromSweetSpotExcludingSweetSpot`
с радиусом `AMBUSH_MERC_CENTER_RADIUS` — естественная группа на валидных клетках.

### `Strategic\Queen Command.cpp` — `AddEnemiesToBattle()`

Ключевая правка. Враги мобильных отрядов создаются через `AddEnemiesToBattle`
(а не через map placements), поэтому оригинальная кольцевая ambush-логика из
`Soldier Init List.cpp` для них не работала — враги вставали на краю карты.

При `ENEMY_AMBUSH_CODE` + валидном центре + известном направлении вставки:
заранее генерируется до `LARGEST_NUMBER_IN_ANY_GROUP` точек кольца вокруг центра
(`FindRandomGridNoBetweenCircles`, внутренний радиус `AMBUSH_RING_INNER_RADIUS` —
не вплотную к игроку, внешний `AMBUSH_RING_OUTER_RADIUS`),
и все враги размещаются по этим точкам вместо edgepoints. Если валидных точек
нет (скалы/вода вокруг центра) — fallback на штатное размещение с края.

Гарнизонные враги (map placements) по-прежнему размещаются старым кодом из
`Soldier Init List.cpp` — оба пути дают одинаковое кольцо.

### `Strategic\Hourly Update.cpp` — `HourlyQuestUpdate()`

Режимы выполнения (runtime-настройка, enum `HOURLY_QUEST_UPDATE_MODES` в `GameSettings.h`):

| Значение | Константа | Поведение |
|:---:|-----------|-----------|
| 0 (default) | `HOURLY_QUEST_CPP_ONLY` | Только C++ логика, Lua не вызывается |
| 1 | `HOURLY_QUEST_CPP_AND_LUA` | C++ логика + дополнение из `HourlyUpdate.lua` |
| 2 | `HOURLY_QUEST_LUA_ONLY` | Полностью Lua, при отсутствии/ошибке скрипта — fallback на C++ |

### `Strategic\LuaInitNPCs.cpp` — `LetLuaHourlyQuestUpdate()`

- Проверка наличия `scripts\HourlyUpdate.lua` (fallback на C++ без исключений)
- Загрузка локализованных строк `scripts\<lang.>Messages.lua` перед основным
  скриптом (префикс языка по `#ifdef RUSSIAN/GERMAN/...`, схема
  `undergroundsectornames.lua`; файл строк в UTF-8 без BOM; ошибки загрузки
  строк не прерывают работу)
- Регистрация новых биндингов

### `GameSettings.h` / `GameSettings.cpp`

```cpp
// enum HOURLY_QUEST_UPDATE_MODES объявлен в GameSettings.h (см. раздел «Константы»)
UINT32 ubHourlyQuestUpdateMode;
// INI: [Script Settings] HOURLY_QUEST_UPDATE_MODE (0..2, default HOURLY_QUEST_CPP_ONLY)
```

---

## Поток выполнения рейда (полная цепочка)

```
Lua: NightForestAmbush()
  └─ CreateEnemyGroup              → отряд + GROUPFLAG_RAID_GROUP (SetGroupFlag)
  └─ SetGroupHighAmbushPotential   → GROUPFLAG_HIGH_POTENTIAL_FOR_AMBUSH
  └─ SendGroupToSectorNow          → прибытие через TravelMinutes
       └─ GroupArrivedAtSector → CheckConditionsForBattle
            └─ (не-player группа + RAID_GROUP) → gfHighPotentialForAmbush = TRUE
            └─ PrepareForPreBattleInterface → InitPreBattleInterface
                 └─ (ENEMY_ENCOUNTER + highPotential + нет скаута) → ENEMY_AMBUSH_CODE
                 └─ PBI: заголовок «Засада», отступление запрещено
       └─ игрок нажимает «В сектор» → SetCurrentWorldSector
            └─ PrepareEnemyForSectorBattle
                 └─ наёмники телепортируются к sCenterGridNo
            └─ HandleArrivalOfReinforcements(рейдовый отряд)
                 └─ AddPossiblePendingEnemiesToBattle → AddEnemiesToBattle
                      └─ ENEMY_AMBUSH_CODE → кольцо вокруг центра
            └─ бой: наёмники в центре, враги кольцом, смотрят к центру
```

---

## Файлы

| Файл | Роль |
|------|------|
| `Data-User\Scripts\HourlyUpdate.lua` | Логика рейдов + часовые квесты (UTF-8, без BOM) |
| `Data-User\Scripts\Messages.lua` | Строки сообщений, английский (UTF-8, без BOM) |
| `Data-User\Scripts\Russian.Messages.lua` | Строки сообщений, русский (UTF-8, без BOM) |
| `Strategic\LuaInitNPCs.cpp` | Биндинги, загрузка скриптов и строк |
| `Strategic\Hourly Update.cpp` | Режимы C++/Lua часового обновления |
| `Strategic\Strategic Movement.h/.cpp` | Флаг RAID_GROUP, перенос в PBI, SendGroupToSectorNow |
| `Strategic\PreBattle Interface.cpp` | Рейд → код встречи AMBUSH |
| `Strategic\Queen Command.cpp` | Телепорт наёмников, кольцо врагов |
| `GameSettings.h/.cpp` | Настройка `HOURLY_QUEST_UPDATE_MODE` |

## Известные ограничения

- Сектор должен иметь центральную точку (`sCenterGridNo`) на карте — без неё
  телепорт наёмников и кольцо врагов не сработают (fallback: обычный бой).
- Скаут (SCOUTING_NT / бинокль в руках, 15+ дней) предотвращает рейдовую
  засаду — осознанное использование оригинальной механики.
- Факты 433/434 хранят часы с точностью до 1 часа; ёмкость 65535 часов
  (~2730 игровых дней).
- Транспорт (машины) с наёмниками не телепортируется — наёмники в транспорте
  остаются на месте.
