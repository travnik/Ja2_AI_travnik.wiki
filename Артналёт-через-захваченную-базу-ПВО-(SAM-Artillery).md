# Артналёт через захваченную базу ПВО (SAM Artillery)

## Описание функционала

Радист (Radio Operator) может вызвать артиллерийский налёт через захваченную базу ПВО.
Налёт наводится средствами базы ПВО, поэтому для него не требуется ополчение или наёмники
с миномётом в соседнем секторе — снаряды «вызываются» с базы ПВО.

Противник (AI) тоже может вызывать артналёт через захваченную им базу ПВО.

## Условия вызова

1. **База ПВО под контролем** стороны, заказывающей налёт
   (`StrategicMap[...].fEnemyControlled` для игрока/ополчения = FALSE, для противника = TRUE).
2. **Компьютер базы ПВО не взорван** — центр управления в рабочем состоянии
   (`bSAMCondition >= MIN_CONDITION_FOR_SAM_SITE_TO_WORK`, т.е. >= 80).
3. **Сектор-цель находится в зоне поражения ПВО** — таблица `ubSAMControlledSectors`
   должна указывать именно на эту базу ПВО (`Map\SamSites.xml` + карта зон поражения).

Дополнительно для игрока:
- механика включена настройкой `RADIO_OPERATOR_SAM_ARTILLERY`;
- достигнут минимальный прогресс игры (`..._MIN_PROGRESS`);
- в игре существует снаряд выбранного типа (`..._AMMO_TYPE`);
- на балансе достаточно денег;
- с момента предыдущего налёта в этом секторе прошло `RADIO_OPERATOR_ARTILLERY_SECTOR_FREQUENCY` минут (общий таймер артиллерии).

## Порядок работы (для игрока)

1. Выбрать радиста, открыть меню навыков → пункт артналёта.
2. Откроется меню выбора сектора. В нём:
   - номера соседних секторов — доступны, если из них можно вызвать артиллерию
     (ополчение или свои отряды с миномётами); недоступные затемнены;
   - отдельный пункт **«Артналёт от базы ПВО»** — активен, если есть работающая база ПВО
     под нашим контролем, чья зона поражения накрывает сектор радиста.
3. При выборе пункта «Артналёт от базы ПВО» открывается подменю со списком **секторов,
   в которых расположены базы ПВО** под нашим контролем. Для каждого пункта показана цена,
   например «B15 ($1000)». Пункт затемняется, если:
   - компьютер базы ПВО уничтожен/повреждён (`bSAMCondition` ниже порога);
   - сектор радиста вне зоны поражения этой базы;
   - на балансе недостаточно денег.
4. После выбора базы ПВО деньги списываются и налёт выполняется по точке, выбранной радистом.

Esc или «Отмена» закрывает подменю.

## Формулы (цена)

Идентичны ополченческому артналёту:

- Множитель% = 100 + (K × P) / 100, где P — прогресс игры (0–100), K — `_COST_PROGRESS`.
- Цена = Base × Множитель% / 100.
- Списание: `AddTransactionToPlayersBook(FACILITY_OPERATIONS, ...)` непосредственно перед налётом.
- Цена в меню и при списании считаются одной функцией `SAMArtillery::GetSAMArtilleryCost`.

## Параметры конфига

Файл: `Skills_Settings.ini`, секция `[Radio Operator]`. Читаются при загрузке игры
(после правки нужен перезапуск). Если ключа нет — значение по умолчанию из кода
(GameSettings.cpp, `LoadSkillTraitsExternalSettings`).

| Параметр | Тип | Диапазон | По умолчанию | Описание |
|---|---|---|---|---|
| `RADIO_OPERATOR_SAM_ARTILLERY` | BOOLEAN | TRUE/FALSE | TRUE | включение механики (общий выключатель) |
| `RADIO_OPERATOR_SAM_ARTILLERY_AMMO_TYPE` | INT | 0–4 | 0 | тип боеприпаса: 0=фугас (HE), 1=дым, 2=слезоточивый газ, 3=горчичный газ, 4=напалм |
| `RADIO_OPERATOR_SAM_ARTILLERY_MORTARS` | INT | 1–4 | 4 | мощность удара — число миномётов (размер волны, снарядов за волну) |
| `RADIO_OPERATOR_SAM_ARTILLERY_WAVES` | INT | 1–20 | 3 | число волн налёта (по умолчанию 4 × 3 = 12 снарядов) |
| `RADIO_OPERATOR_SAM_ARTILLERY_COST` | INT | 0–1 000 000 | 2000 | базовая цена вызова, $ |
| `RADIO_OPERATOR_SAM_ARTILLERY_MIN_PROGRESS` | INT | 0–100 | 0 | минимальный прогресс игры, % |
| `RADIO_OPERATOR_SAM_ARTILLERY_COST_PROGRESS` | INT | -100–1000 | 100 | изменение цены в % от базовой при 100% прогресса |

Пример секции:

```ini
[Radio Operator]

; Артналёт через захваченную базу ПВО
RADIO_OPERATOR_SAM_ARTILLERY                 = TRUE
; Тип боеприпаса: 0=фугас, 1=дым, 2=слезоточивый газ, 3=горчичный газ, 4=напалм
RADIO_OPERATOR_SAM_ARTILLERY_AMMO_TYPE       = 0
; Мощность удара (число миномётов в волне, 1-4)
RADIO_OPERATOR_SAM_ARTILLERY_MORTARS         = 4
; Число волн налёта (4 x 3 = 12 снарядов)
RADIO_OPERATOR_SAM_ARTILLERY_WAVES           = 3
; Базовая цена вызова, $
RADIO_OPERATOR_SAM_ARTILLERY_COST            = 2000
; Минимальный прогресс игры для вызова, %
RADIO_OPERATOR_SAM_ARTILLERY_MIN_PROGRESS    = 0
; Изменение цены в % от базовой при 100% прогресса
RADIO_OPERATOR_SAM_ARTILLERY_COST_PROGRESS   = 100
```

Типовые сценарии:
- выключить механику: `RADIO_OPERATOR_SAM_ARTILLERY = FALSE`;
- фиксированная цена: `RADIO_OPERATOR_SAM_ARTILLERY_COST_PROGRESS = 0`;
- тяжёлый удар: `_MORTARS = 4`, `_WAVES = 5`.

## Для разработчиков

### Изменённые файлы

| Файл | Изменение |
|---|---|
| `Tactical\ArtillerySAM.h` | **новый**: класс `SAMArtillery` — вся логика механики (проверки ПВО, зоны, цена, параметры залпа) |
| `Tactical\ArtillerySAM.cpp` | **новый**: реализация |
| `GameSettings.h` | поля `fROSAMArtillery`, `ubVOSAMArtilleryAmmoType`, `ubVOSAMArtilleryMortars`, `usVOSAMArtilleryWaves`, `usVOSAMArtilleryCost`, `ubVOSAMArtilleryMinProgress`, `sVOSAMArtilleryCostProgress` |
| `GameSettings.cpp` | чтение 7 параметров в секции Radio Operator |
| `Tactical\Soldier Control.h` | метод `SOLDIERTYPE::OrderSAMArtilleryStrike` |
| `Tactical\Soldier Control.cpp` | `OrderSAMArtilleryStrike` (исполнение налёта), расширение `CanUseSkill(SKILLS_RADIO_ARTILLERY)` и AI-вызова в `UseSkill` |
| `Tactical\SkillMenu.h/.cpp` | класс `ArtillerySAM` (подменю выбора сектора с базой ПВО) и пункт «Артналёт от базы ПВО» в `ArtillerySector::Setup` |
| `Tactical\Turn Based Input.cpp` | обработка Esc для подменю |
| `Utils\Text.h` | `SKILLMENU_SAM_SITE`, `MSG113_SAM_ARTILLERY_UNAVAILABLE`, `MSG113_ARTILLERY_NOT_READY_YET` |
| `Utils\_<Lang>Text.cpp` (8 языков) | тексты пункта меню и сообщений (русский переведён, остальные на английском) |
| `Tactical\Tactical_VS2010/2013.vcxproj(.filters)` | добавление нового .h/.cpp |

### Ключевые функции

- `SAMArtillery::IsSAMSiteControlledByTeam(id, team)` — только контроль базы (без проверки компьютера), используется в меню выбора.
- `SAMArtillery::IsSAMSiteOperationalForTeam(id, team)` — контроль + целый компьютер.
- `SAMArtillery::IsSectorInSAMRange(id, x, y)` — зона поражения конкретной базы.
- `SAMArtillery::GetSAMArtilleryCost()` — единственное место расчёта цены.
- `SOLDIERTYPE::OrderSAMArtilleryStrike(gridNo)` — исполнение налёта: проверки → деньги → радио → снаряды в пул предметов от края карты со стороны ПВО.
- `SAMArtillery::CanTeamOrderSAMArtilleryStrike(x, y, team)` — быстрая проверка доступности (AI, `CanUseSkill`, затемнение меню).

### Как это работает внутри

Исполнение налёта повторяет механизм налёта ополчения:

1. Сначала в точку вызова запускается **сигнальный снаряд** (`ArtilleryStrike` с предметом,
   имеющим флаг `SIGNAL_SHELL`) — он прилетает в зону вызова и оставляет дымовую метку.
2. Затем в пул предметов сектора добавляются «миномётные снаряды» с детонатором `BOMB_TIMED`
   и флагами `ARTILLERY_STRIKE_COUNT_*` (число миномётов = размер волны) — по одному объекту
   на каждую волну.
3. Когда таймер снаряда срабатывает, `Explosion Control` находит цель по сигнальному дыму
   (`GetRandomSignalSmokeGridNo`), по сигналу радиста (`GetRadioOperatorSignal`) или случайно,
   и выполняет `ArtilleryStrike()` нужное число раз.

Стартовый gridno — край карты со стороны базы ПВО (визуально снаряды прилетают «от ПВО»).
Без сигнального снаряда налёт не выполняется — как и для обычной артиллерии.
