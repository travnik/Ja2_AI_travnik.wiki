# Добавленные настройки GameSettings после ревизии 3277

Файлы настроек:

| Файл | Назначение |
|---|---|
| `Ja2_Options.ini` | Основные игровые настройки (`gGameExternalOptions`) |
| `Skills_Settings.ini` | STOMP / навыки (`gSkillTraitValues`) |
| `Taunts_Settings.ini` | Настройки реплик (`gTauntsSettings`) |

> travnik: подавляющее большинство параметров ниже добавлено в рамках фич travnik. Несколько настроек
> в том же диапазоне добавлены upstream-автором Seven (`SHOW_ITEM_CRAFT_INFO`, `SPOTTING_RADIUS_INCREASED`,
> `TAUNT_RADIO` / `TAUNT_RADIO_LISTEN`, а также мастер-флаг `ENABLE_CONTAINER_LOOT`); они включены для
> полноты картины и помечены в соответствующих разделах.

Полный перечень добавленных параметров (только строки с `iniReader`, добавленные после r3277):

```
[Tactical container loot]  ENABLE_CONTAINER_LOOT, AUDIT_LOG, ALLOW_VISITED_SECTORS,
                           MAX_SPAWNS_PER_SECTOR, LOOT_PROGRESS_WEIGHT, LOOT_SECTOR_COOLNESS_WEIGHT,
                           LOOT_MILITARY_TYPE_BONUS, LOOT_DIFFICULTY_BONUS, LOOT_PROGRESS_TIER_CAP_BONUS,
                           LOOT_MAX_ITEM_COOLNESS_BONUS, LOOT_MONEY_PROGRESS_SCALE, LOOT_EMPTY_CHANCE_SCALE
[Recruitment Settings]     IMP_SHOP_GEAR_BUDGET, IMP_SHOP_COOLNESS
[Script Settings]          HOURLY_QUEST_UPDATE_MODE
[Tactical Interface]       TACTICAL_CONSOLE_LOG, ALLOW_EXTRA_CIVILIANS
[Tactical Gameplay]        BINOCULAR_BASE_RADIUS, BINOCULAR_RADIUS_LEVEL_COEFF, BINOCULAR_RADIUS_COEFF
[Tactical Fortification]   FORTIFICATION_ANYWHERE
[Strategic Gameplay]       PRISONER_RANSOM_MONEY_ADMIN/REGULAR/ELITE/OFFICER,
                           PRISONER_RANSOM_PROGRESS_COEFFICIENT, PRISONER_INTERROGATION_SAVELOAD_PROTECTION
[Extended Options]         SHOW_ITEM_CRAFT_INFO, BIVOUAC_MIN_MERCS_REQUIRED, BIVOUAC_WEIGHT_CAPACITY,
                           BIVOUAC_MOVEMENT_PENALTY_MULTIPLIER, BIVOUAC_BREATH_PENALTY_MULTIPLIER,
                           BIVOUAC_MOVE_MIN_MERCS, BIVOUAC_SLOT_DEFAULT_POCKET
[Scouting] (Skills)        SPOTTING_RADIUS_INCREASED
[Radio Operator] (Skills)  RADIO_OPERATOR_MILITIA_ARTILLERY_*, RADIO_OPERATOR_SAM_ARTILLERY_*
[Taunts Settings]          TAUNT_RADIO, TAUNT_RADIO_LISTEN
```

---

## 1. Радиус пятна от бинокля (Binocular spotting)

**Фича:** радиус обзора через бинокль рассчитывается от базового значения и навыка/уровня бойца.
**Секция:** `[Tactical Gameplay Settings]` — `Ja2_Options.ini`.
**Код:** `Tactical/Soldier Control.cpp` (`ubRadius = BINOCULAR_BASE_RADIUS + bExpLevel * BINOCULAR_RADIUS_LEVEL_COEFF`,
при наличии Spotter-навыка добавляется `BINOCULAR_RADIUS_COEFF`).

| Параметр | Тип | По умолчанию | Диапазон | Описание |
|---|---|---:|---:|---|
| `BINOCULAR_BASE_RADIUS` | INT | 1 | 0..10 | Базовый радиус пятна бинокля |
| `BINOCULAR_RADIUS_LEVEL_COEFF` | FLOAT | 0.2 | 0.0..5.0 | Прибавка радиуса за каждый уровень опыта бойца |
| `BINOCULAR_RADIUS_COEFF` | FLOAT | 1.0 | 0.0..10.0 | Дополнительный радиус бойцу с навыком Spotter |

```ini
; Базовый радиус пятна обзора бинокля
BINOCULAR_BASE_RADIUS = 1
; Прибавка радиуса пятна за каждый уровень опыта бойца
BINOCULAR_RADIUS_LEVEL_COEFF = 0.2
; Дополнительный радиус бойцу с навыком Spotter
BINOCULAR_RADIUS_COEFF = 1.0
```

---

## 2. Артналёт ополчением через радиста (выбор боеприпаса)

**Фича:** радист может вызвать артналёт ополчения, выбирая тип снаряда; стоимость и доступность зависят
от прогресса игры.
**Секция:** `[Radio Operator]` — `Skills_Settings.ini`.
**Код:** `Tactical/Soldier Control.cpp`, `Tactical/ArtillerySAM.cpp`.
**Индексы боеприпасов:** `0 = HE`, `1 = Smoke`, `2 = Tear Gas`, `3 = Mustard Gas`, `4 = Napalm`
(enum `ARTILLERY_AMMO_*` в `Tactical/Soldier Control.h`).

### 2.1. Доступность, стоимость и минимальный прогресс

| Параметр | Тип | По умолчанию | Диапазон | Описание |
|---|---|---:|---:|---|
| `RADIO_OPERATOR_MILITIA_ARTILLERY_HE_ALLOWED` | BOOL | TRUE | — | Разрешить HE-снаряды |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_HE_COST` | INT | 1000 | 0..1000000 | Базовая стоимость HE |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_HE_MIN_PROGRESS` | INT | 0 | 0..100 | Мин. прогресс игры (%) для HE |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_ALLOWED` | BOOL | TRUE | — | Разрешить дымовые снаряды |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_COST` | INT | 500 | 0..1000000 | Базовая стоимость Smoke |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_MIN_PROGRESS` | INT | 0 | 0..100 | Мин. прогресс (%) для Smoke |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_ALLOWED` | BOOL | TRUE | — | Разрешить слезоточивый газ |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_COST` | INT | 1500 | 0..1000000 | Базовая стоимость Tear Gas |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_MIN_PROGRESS` | INT | 25 | 0..100 | Мин. прогресс (%) для Tear Gas |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_ALLOWED` | BOOL | TRUE | — | Разрешить иприт |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_COST` | INT | 2500 | 0..1000000 | Базовая стоимость Mustard Gas |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_MIN_PROGRESS` | INT | 50 | 0..100 | Мин. прогресс (%) для Mustard Gas |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_ALLOWED` | BOOL | TRUE | — | Разрешить напалм |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_COST` | INT | 3000 | 0..1000000 | Базовая стоимость Napalm |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_MIN_PROGRESS` | INT | 75 | 0..100 | Мин. прогресс (%) для Napalm |

### 2.2. Изменение стоимости от прогресса

Итоговая стоимость: `cost = base * (100 + COST_PROGRESS * progress / 100) / 100`.
`COST_PROGRESS = 100` означает удвоение к финалу кампании, `-100` — бесплатно на 100% прогресса.

| Параметр | Тип | По умолчанию | Диапазон |
|---|---|---:|---:|
| `RADIO_OPERATOR_MILITIA_ARTILLERY_HE_COST_PROGRESS` | INT | 100 | -100..1000 |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_COST_PROGRESS` | INT | 100 | -100..1000 |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_COST_PROGRESS` | INT | 100 | -100..1000 |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_COST_PROGRESS` | INT | 100 | -100..1000 |
| `RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_COST_PROGRESS` | INT | 100 | -100..1000 |

```ini
; ===== Артналёт ополчением (радист): боеприпасы =====
; HE-снаряды
RADIO_OPERATOR_MILITIA_ARTILLERY_HE_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_HE_COST = 1000
RADIO_OPERATOR_MILITIA_ARTILLERY_HE_MIN_PROGRESS = 0
RADIO_OPERATOR_MILITIA_ARTILLERY_HE_COST_PROGRESS = 100
; Дымовые снаряды
RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_COST = 500
RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_MIN_PROGRESS = 0
RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_COST_PROGRESS = 100
; Слезоточивый газ
RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_COST = 1500
RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_MIN_PROGRESS = 25
RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_COST_PROGRESS = 100
; Иприт
RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_COST = 2500
RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_MIN_PROGRESS = 50
RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_COST_PROGRESS = 100
; Напалм
RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_COST = 3000
RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_MIN_PROGRESS = 75
RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_COST_PROGRESS = 100
```

---

## 3. Артналёт через захваченный ПВО-комплекс (SAM)

**Фича:** радист может заказать артналёт с захваченного SAM-сайта (ПВО). Налёт требует наличия
сигнального снаряда, рабочего ПВО у команды и учёта таймера перезарядки сектора.
**Секция:** `[Radio Operator]` — `Skills_Settings.ini`.
**Код:** `Tactical/ArtillerySAM.cpp`.
**Тип снаряда** — те же индексы `0..4` (`ARTILLERY_AMMO_*`).

| Параметр | Тип | По умолчанию | Диапазон | Описание |
|---|---|---:|---:|---|
| `RADIO_OPERATOR_SAM_ARTILLERY` | BOOL | TRUE | — | Включить артналёт от ПВО |
| `RADIO_OPERATOR_SAM_ARTILLERY_AMMO_TYPE` | INT | 0 | 0..4 | Тип снаряда (0=HE, 1=Smoke, 2=Tear Gas, 3=Mustard Gas, 4=Napalm) |
| `RADIO_OPERATOR_SAM_ARTILLERY_MORTARS` | INT | 4 | 1..4 | Число миномётов (размер залпа) |
| `RADIO_OPERATOR_SAM_ARTILLERY_WAVES` | INT | 3 | 1..20 | Число волн налёта |
| `RADIO_OPERATOR_SAM_ARTILLERY_COST` | INT | 2000 | 0..1000000 | Базовая стоимость для игрока |
| `RADIO_OPERATOR_SAM_ARTILLERY_MIN_PROGRESS` | INT | 0 | 0..100 | Мин. прогресс игры (%) для налёта игрока |
| `RADIO_OPERATOR_SAM_ARTILLERY_COST_PROGRESS` | INT | 100 | -100..1000 | Изменение стоимости (%) к 100% прогресса |

```ini
; ===== Артналёт через захваченный ПВО-комплекс (SAM) =====
; Включить артналёт от ПВО
RADIO_OPERATOR_SAM_ARTILLERY = TRUE
; Тип снаряда: 0=HE, 1=Smoke, 2=Tear Gas, 3=Mustard Gas, 4=Napalm
RADIO_OPERATOR_SAM_ARTILLERY_AMMO_TYPE = 0
; Число миномётов (1-4)
RADIO_OPERATOR_SAM_ARTILLERY_MORTARS = 4
; Число волн
RADIO_OPERATOR_SAM_ARTILLERY_WAVES = 3
; Базовая стоимость для игрока
RADIO_OPERATOR_SAM_ARTILLERY_COST = 2000
; Минимальный прогресс игры (%) для налёта игрока
RADIO_OPERATOR_SAM_ARTILLERY_MIN_PROGRESS = 0
; Изменение стоимости в % от базовой к 100% прогресса
RADIO_OPERATOR_SAM_ARTILLERY_COST_PROGRESS = 100
```

---

## 4. Магазин снаряжения IMP

**Фича:** бюджет закупки снаряжения IMP и режим ассортимента (дополнение `IMPShopItems.xml` предметами
из `Items.xml` по крутости).
**Секция:** `[Recruitment Settings]` — `Ja2_Options.ini`.
**Код:** `Laptop/IMP Gear.cpp`, `Laptop/IMP Shop Assortment.cpp`.
**Подробнее:** `docs/wiki_imp_shop_assortment.md`, `docs/wiki_imp_gear_selection.md`.

| Параметр | Тип | По умолчанию | Диапазон | Описание |
|---|---|---:|---:|---|
| `IMP_SHOP_GEAR_BUDGET` | INT | 5000 | 0..500000 | Бюджет снаряжения; `0` — использовать цену профиля |
| `IMP_SHOP_COOLNESS` | INT | 0 | 0..10 | `0` — только `IMPShopItems.xml`; `1..10` — дополнительно `Items.xml` с `ubCoolness <= N` |

```ini
; ===== Магазин снаряжения IMP =====
; Бюджет снаряжения IMP (0 = равен цене профиля)
IMP_SHOP_GEAR_BUDGET = 5000
; Режим ассортимента: 0 = только IMPShopItems.xml, 1..10 = дополнительно Items.xml до указанной крутости
IMP_SHOP_COOLNESS = 0
```

---

## 5. Выкуп за военнопленных

**Фича:** награда за сдачу/выкуп военнопленного зависит от его типа и прогресса игры.
**Секция:** `[Strategic Gameplay Settings]` — `Ja2_Options.ini`.
**Код:** `Strategic/Assignments.cpp`, `Strategic/Campaign Types.h`.
**Типы пленных:** `PRISONER_ADMIN`, `PRISONER_REGULAR`, `PRISONER_ELITE`, `PRISONER_OFFICER`.
**Подробнее:** `docs/wiki_prisoner_ransom.md`.

Формула: `ransom = round(base[type] * (1 + K * P / 100))`, где `K` — коэффициент прогресса, `P` — прогресс игры (0..100).

| Параметр | Тип | По умолчанию | Диапазон | Описание |
|---|---|---:|---:|---|
| `PRISONER_RANSOM_MONEY_ADMIN` | INT | 100 | 0..1000000 | Базовая сумма за администратора |
| `PRISONER_RANSOM_MONEY_REGULAR` | INT | 200 | 0..1000000 | Базовая сумма за рядового |
| `PRISONER_RANSOM_MONEY_ELITE` | INT | 300 | 0..1000000 | Базовая сумма за элитного солдата |
| `PRISONER_RANSOM_MONEY_OFFICER` | INT | 500 | 0..1000000 | Базовая сумма за офицера |
| `PRISONER_RANSOM_PROGRESS_COEFFICIENT` | FLOAT | 1.0 | 0.0..10.0 | Прирост выкупа за каждые 100% прогресса (1.0 = удвоение к финалу) |

```ini
; ===== Выкуп за военнопленных =====
; Базовые суммы выкупа по типам пленных
PRISONER_RANSOM_MONEY_ADMIN = 100
PRISONER_RANSOM_MONEY_REGULAR = 200
PRISONER_RANSOM_MONEY_ELITE = 300
PRISONER_RANSOM_MONEY_OFFICER = 500
; Прирост выкупа за каждые 100% прогресса игры (1.0 = удвоение к финалу кампании)
PRISONER_RANSOM_PROGRESS_COEFFICIENT = 1.0
```

---

## 6. Защита результата допроса от Save/Load

**Фича:** результат броска при допросе военнопленного сохраняется, чтобы повторная загрузка не позволяла
перебросить исход.
**Секция:** `[Strategic Gameplay Settings]` — `Ja2_Options.ini`.
**Код:** `Strategic/Assignments.cpp` (`CPrisonerRng`).
**Подробнее:** `docs/wiki_prisoner_interrogation.md`.

| Параметр | Тип | По умолчанию | Описание |
|---|---|---|---|
| `PRISONER_INTERROGATION_SAVELOAD_PROTECTION` | BOOL | TRUE | Защита результата допроса от повторного броска после Save/Load |

```ini
; Защита результата допроса от повторного броска после Save/Load
PRISONER_INTERROGATION_SAVELOAD_PROTECTION = TRUE
```

---

## 7. Фортификации в любом секторе

**Фича:** разрешает установку мешков с песком и колючей проволоки в любом секторе (не только в
дружественных).
**Секция:** `[Tactical Fortification Settings]` — `Ja2_Options.ini`.
**Код:** `Feature/FortificationTiles/FortificationTiles.cpp`.

| Параметр | Тип | По умолчанию | Описание |
|---|---|---|---|
| `FORTIFICATION_ANYWHERE` | BOOL | FALSE | Разрешить установку фортификаций в любом секторе |

```ini
; ===== Фортификации =====
; Разрешить установку мешков с песком и колючей проволоки в любом секторе
FORTIFICATION_ANYWHERE = FALSE
```

---

## 8. Лагерь отряда (Squad Bivouac)

**Фича:** отрядный склад-бивуак с общим весом, штрафами за перегруз и переносом между секторами.
**Секция:** `[Extended Options]` — `Ja2_Options.ini`.
**Код:** `Feature/SquadBivouac/SquadBivouacManager.cpp`, `Feature/SquadBivouac/SquadBivouacXml.cpp`.
**Подробнее:** `docs/wiki/SQUAD_BIVOUAC.md`, `docs/wiki/SQUAD_BIVOUAC_TECH.md`.

| Параметр | Тип | По умолчанию | Диапазон | Описание |
|---|---|---:|---:|---|
| `BIVOUAC_MIN_MERCS_REQUIRED` | INT | 1 | 1..20 | Мин. число живых бойцов в отряде для доступа к бивуаку |
| `BIVOUAC_WEIGHT_CAPACITY` | INT | 1000 | 1..1000000 | Общая вместимость бивуака (внутренние единицы веса) |
| `BIVOUAC_MOVEMENT_PENALTY_MULTIPLIER` | INT | 15 | 0..1000 | Штраф к времени передвижения: +% за (ratio-1); 0 = отключить |
| `BIVOUAC_BREATH_PENALTY_MULTIPLIER` | INT | 15 | 0..1000 | Прирост расхода дыхания: пунктов на процент перегруза; 0 = отключить |
| `BIVOUAC_MOVE_MIN_MERCS` | INT | 2 | 1..20 | Мин. живых бойцов для переноса непустого бивуака между секторами |
| `BIVOUAC_SLOT_DEFAULT_POCKET` | INT | 255 | 0..255 | Шаблон карманов (Pockets.xml `pIndex`) для слотов без записи в `BivouacSlots.xml`; 255 = слот отключён |

> travnik: значение `BIVOUAC_WEIGHT_CAPACITY` по умолчанию в коде `1000`; в `docs/wiki/SQUAD_BIVOUAC*.md`
> указано `2000` — при расхождении ориентируйтесь на `GameSettings.cpp`.

```ini
; ===== Лагерь отряда (Bivouac) =====
; Минимальное число живых бойцов в отряде для доступа к бивуаку
BIVOUAC_MIN_MERCS_REQUIRED = 1
; Общая вместимость бивуака (внутренние единицы веса)
BIVOUAC_WEIGHT_CAPACITY = 1000
; Штраф к времени передвижения: +% за (ratio-1); 0 = отключить
BIVOUAC_MOVEMENT_PENALTY_MULTIPLIER = 15
; Прирост расхода дыхания: пунктов на процент перегруза; 0 = отключить
BIVOUAC_BREATH_PENALTY_MULTIPLIER = 15
; Минимальное число живых бойцов для переноса непустого бивуака между секторами
BIVOUAC_MOVE_MIN_MERCS = 2
; Шаблон карманов по умолчанию для слотов без записи в BivouacSlots.xml (255 = слот отключён)
BIVOUAC_SLOT_DEFAULT_POCKET = 255
```

---

## 9. Случайный лут в контейнерах (Container Loot)

**Фича:** процедурная генерация содержимого контейнеров по профилям `EnvironmentLoot.xml` и
`containerloot.lua`.
**Секция:** `[Tactical container loot]` — `Ja2_Options.ini`.
**Код:** `Feature/ContainerLoot/*`.
**Подробнее:** `docs/loot/container_loot_configuration.md`, `docs/loot/container_loot_feature.md`.

> travnik: `ENABLE_CONTAINER_LOOT` добавлен upstream-автором Seven (r3323); остальные параметры секции —
> фича travnik.

| Параметр | Тип | По умолчанию | Диапазон | Описание |
|---|---|---:|---:|---|
| `ENABLE_CONTAINER_LOOT` | BOOL | FALSE | — | Мастер-переключатель случайного лута |
| `AUDIT_LOG` | BOOL | FALSE | — | Писать диагностический `ContainerLoot_debug.log` |
| `ALLOW_VISITED_SECTORS` | BOOL | FALSE | — | Разрешить генерацию в уже посещённых секторах |
| `MAX_SPAWNS_PER_SECTOR` | INT | 400 | 1..4096 | Лимит точек спавна лута на сектор |
| `LOOT_PROGRESS_WEIGHT` | FLOAT | 1.0 | 0.0..10.0 | Влияние прогресса игры на tier |
| `LOOT_SECTOR_COOLNESS_WEIGHT` | FLOAT | 1.0 | 0.0..10.0 | Влияние coolness сектора на tier |
| `LOOT_MILITARY_TYPE_BONUS` | FLOAT | 1.0 | 0.0..10.0 | Бонус tier для военных типов |
| `LOOT_DIFFICULTY_BONUS` | FLOAT | 0.5 | 0.0..10.0 | Бонус tier от сложности |
| `LOOT_PROGRESS_TIER_CAP_BONUS` | FLOAT | 3.0 | 0.0..10.0 | Допустимое превышение tier над coolness |
| `LOOT_MAX_ITEM_COOLNESS_BONUS` | FLOAT | 2.0 | 0.0..10.0 | Потолок coolness предметов |
| `LOOT_MONEY_PROGRESS_SCALE` | FLOAT | 0.5 | 0.0..10.0 | Масштаб денег от прогресса |
| `LOOT_EMPTY_CHANCE_SCALE` | FLOAT | 1.0 | 0.0..10.0 | Множитель `EMPTY_CHANCE` |

```ini
; ===== Tactical container loot =====
; Мастер-переключатель случайного лута в контейнерах
ENABLE_CONTAINER_LOOT = FALSE
; Писать диагностический лог ContainerLoot_debug.log
AUDIT_LOG = FALSE
; Разрешить генерацию лута в уже посещённых секторах
ALLOW_VISITED_SECTORS = FALSE
; Лимит точек спавна лута на сектор
MAX_SPAWNS_PER_SECTOR = 400
; Влияние прогресса игры на tier лута
LOOT_PROGRESS_WEIGHT = 1.0
; Влияние coolness сектора на tier лута
LOOT_SECTOR_COOLNESS_WEIGHT = 1.0
; Бонус tier для военных типов секторов
LOOT_MILITARY_TYPE_BONUS = 1.0
; Бонус tier от сложности игры
LOOT_DIFFICULTY_BONUS = 0.5
; Допустимое превышение tier над coolness сектора
LOOT_PROGRESS_TIER_CAP_BONUS = 3.0
; Потолок coolness предметов
LOOT_MAX_ITEM_COOLNESS_BONUS = 2.0
; Масштаб денег от прогресса игры
LOOT_MONEY_PROGRESS_SCALE = 0.5
; Множитель EMPTY_CHANCE
LOOT_EMPTY_CHANCE_SCALE = 1.0
```

---

## 10. Lua-хуки и создание дополнительных гражданских
**Фича:** скриптовые хуки Lua (создание гражданских с фракциями, рейды, ежечасный хук) и режим
ежечасного обновления квестов.
**Секции:** `[Script Settings]` и `[Tactical Interface Settings]` — `Ja2_Options.ini`.
**Код:** `Strategic/Hourly Update.cpp`, `Strategic/LuaInitNPCs.cpp`.

### 10.1. Режим ежечасного обновления квестов

Enum `HOURLY_QUEST_UPDATE_MODES` (`GameSettings.h`):

| Значение | Константа | Описание |
|---:|---|---|
| 0 | `HOURLY_QUEST_CPP_ONLY` | (по умолчанию) только C++-код, Lua не вызывается |
| 1 | `HOURLY_QUEST_CPP_AND_LUA` | C++-код дополняется скриптом `HourlyUpdate.lua` |
| 2 | `HOURLY_QUEST_LUA_ONLY` | Lua полностью заменяет C++ (при наличии скрипта, иначе C++) |

### 10.2. Дополнительные гражданские через Lua

| Параметр | Тип | По умолчанию | Описание |
|---|---|---|---|
| `ALLOW_EXTRA_CIVILIANS` | BOOL | FALSE | Разрешить создание дополнительных гражданских через Lua |

| Параметр | Тип | По умолчанию | Диапазон |
|---|---|---:|---:|
| `HOURLY_QUEST_UPDATE_MODE` | INT | 0 | 0..2 |

```ini
; ===== Script Settings =====
; Режим ежечасного обновления квестов: 0 = только C++, 1 = C++ + Lua, 2 = только Lua
HOURLY_QUEST_UPDATE_MODE = 0

; ===== Tactical Interface Settings =====
; Разрешить создание дополнительных гражданских через Lua
ALLOW_EXTRA_CIVILIANS = FALSE
```

---

## 11. Зеркало консоли TacticalConsole.txt

**Фича:** дублирование внутриигровой консоли в файл `TacticalConsole.txt` (отладка).
**Секция:** `[Tactical Interface Settings]` — `Ja2_Options.ini`.
**Код:** `Utils/TacticalConsoleLog.cpp`.

| Параметр | Тип | По умолчанию | Описание |
|---|---|---|---|
| `TACTICAL_CONSOLE_LOG` | BOOL | FALSE | Писать внутриигровую консоль в `TacticalConsole.txt` |

```ini
; Дублировать внутриигровую консоль в файл TacticalConsole.txt
TACTICAL_CONSOLE_LOG = FALSE
```

---

## 12. Информация о крафте в меню трансформации

**Фича:** показывает в меню трансформации предметов список возможных крафтов.
**Секция:** `[Extended Options]` — `Ja2_Options.ini`.
**Код:** `Tactical/Interface Items.cpp`, `Tactical/CraftInfo.cpp`.
**Подробнее:** `docs/wiki/craft-info.md`.

> travnik: настройка добавлена upstream-автором Seven (r3301).

| Параметр | Тип | По умолчанию | Описание |
|---|---|---|---|
| `SHOW_ITEM_CRAFT_INFO` | BOOL | FALSE | Показывать опцию просмотра крафтов в меню трансформации |

```ini
; Показывать информацию о возможном крафте в меню трансформации предметов
SHOW_ITEM_CRAFT_INFO = FALSE
```

---

## 13. Радиоперехват реплик противника (Radio Taunts)

**Фича:** радиореплики врага слышны на большом расстоянии; перехват возможен только при наличии радиста
в режиме прослушивания.
**Секция:** `[Taunts Settings]` — `Taunts_Settings.ini`.
**Код:** `Tactical/Civ Quotes.cpp`.

> travnik: настройки добавлены upstream-автором Seven (r3318).

| Параметр | Тип | По умолчанию | Описание |
|---|---|---|---|
| `TAUNT_RADIO` | BOOL | TRUE | Разрешить радиореплики, если враг слишком далеко для обычной реплики |
| `TAUNT_RADIO_LISTEN` | BOOL | FALSE | Радиореплики слышны только при наличии радиста в режиме прослушивания |

```ini
; ===== Taunts Settings =====
; Разрешить радиореплики, если враг слишком далеко для обычной голосовой реплики
TAUNT_RADIO = TRUE
; Радиореплики слышны только при наличии радиста в режиме прослушивания
TAUNT_RADIO_LISTEN = FALSE
```

---

## 14. Увеличение радиуса пятна навыком Spotter

**Фича:** навык Spotter даёт +1 к радиусу пятна обзора.
**Секция:** `[Scouting]` — `Skills_Settings.ini`.
**Код:** `Laptop/personnel.cpp`, `Tactical/Soldier Control.cpp`.

> travnik: настройка добавлена upstream-автором Seven (r3278).

| Параметр | Тип | По умолчанию | Описание |
|---|---|---|---|
| `SPOTTING_RADIUS_INCREASED` | BOOL | TRUE | +1 к радиусу пятна обзора для бойца с навыком Spotter |

```ini
; ===== Scouting =====
; +1 к радиусу пятна обзора для бойца с навыком Spotter
SPOTTING_RADIUS_INCREASED = TRUE
```

---

## Приложение A. Полный пример блока для Ja2_Options.ini

```ini
; ===== Tactical container loot =====
ENABLE_CONTAINER_LOOT = FALSE
AUDIT_LOG = FALSE
ALLOW_VISITED_SECTORS = FALSE
MAX_SPAWNS_PER_SECTOR = 400
LOOT_PROGRESS_WEIGHT = 1.0
LOOT_SECTOR_COOLNESS_WEIGHT = 1.0
LOOT_MILITARY_TYPE_BONUS = 1.0
LOOT_DIFFICULTY_BONUS = 0.5
LOOT_PROGRESS_TIER_CAP_BONUS = 3.0
LOOT_MAX_ITEM_COOLNESS_BONUS = 2.0
LOOT_MONEY_PROGRESS_SCALE = 0.5
LOOT_EMPTY_CHANCE_SCALE = 1.0

; ===== Recruitment Settings =====
IMP_SHOP_GEAR_BUDGET = 5000
IMP_SHOP_COOLNESS = 0

; ===== Script Settings =====
HOURLY_QUEST_UPDATE_MODE = 0

; ===== Tactical Interface Settings =====
TACTICAL_CONSOLE_LOG = FALSE
ALLOW_EXTRA_CIVILIANS = FALSE

; ===== Tactical Gameplay Settings =====
BINOCULAR_BASE_RADIUS = 1
BINOCULAR_RADIUS_LEVEL_COEFF = 0.2
BINOCULAR_RADIUS_COEFF = 1.0

; ===== Tactical Fortification Settings =====
FORTIFICATION_ANYWHERE = FALSE

; ===== Strategic Gameplay Settings =====
PRISONER_RANSOM_MONEY_ADMIN = 100
PRISONER_RANSOM_MONEY_REGULAR = 200
PRISONER_RANSOM_MONEY_ELITE = 300
PRISONER_RANSOM_MONEY_OFFICER = 500
PRISONER_RANSOM_PROGRESS_COEFFICIENT = 1.0
PRISONER_INTERROGATION_SAVELOAD_PROTECTION = TRUE

; ===== Extended Options =====
SHOW_ITEM_CRAFT_INFO = FALSE
BIVOUAC_MIN_MERCS_REQUIRED = 1
BIVOUAC_WEIGHT_CAPACITY = 1000
BIVOUAC_MOVEMENT_PENALTY_MULTIPLIER = 15
BIVOUAC_BREATH_PENALTY_MULTIPLIER = 15
BIVOUAC_MOVE_MIN_MERCS = 2
BIVOUAC_SLOT_DEFAULT_POCKET = 255
```

## Приложение B. Полный пример блока для Skills_Settings.ini

```ini
; ===== Scouting =====
SPOTTING_RADIUS_INCREASED = TRUE

; ===== Radio Operator =====
RADIO_OPERATOR_MILITIA_ARTILLERY_HE_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_HE_COST = 1000
RADIO_OPERATOR_MILITIA_ARTILLERY_HE_MIN_PROGRESS = 0
RADIO_OPERATOR_MILITIA_ARTILLERY_HE_COST_PROGRESS = 100
RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_COST = 500
RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_MIN_PROGRESS = 0
RADIO_OPERATOR_MILITIA_ARTILLERY_SMOKE_COST_PROGRESS = 100
RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_COST = 1500
RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_MIN_PROGRESS = 25
RADIO_OPERATOR_MILITIA_ARTILLERY_TEARGAS_COST_PROGRESS = 100
RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_COST = 2500
RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_MIN_PROGRESS = 50
RADIO_OPERATOR_MILITIA_ARTILLERY_MUSTARDGAS_COST_PROGRESS = 100
RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_ALLOWED = TRUE
RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_COST = 3000
RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_MIN_PROGRESS = 75
RADIO_OPERATOR_MILITIA_ARTILLERY_NAPALM_COST_PROGRESS = 100
RADIO_OPERATOR_SAM_ARTILLERY = TRUE
RADIO_OPERATOR_SAM_ARTILLERY_AMMO_TYPE = 0
RADIO_OPERATOR_SAM_ARTILLERY_MORTARS = 4
RADIO_OPERATOR_SAM_ARTILLERY_WAVES = 3
RADIO_OPERATOR_SAM_ARTILLERY_COST = 2000
RADIO_OPERATOR_SAM_ARTILLERY_MIN_PROGRESS = 0
RADIO_OPERATOR_SAM_ARTILLERY_COST_PROGRESS = 100
```

## Приложение C. Полный пример блока для Taunts_Settings.ini

```ini
; ===== Taunts Settings =====
TAUNT_RADIO = TRUE
TAUNT_RADIO_LISTEN = FALSE
```
