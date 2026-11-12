# Выбор снаряжения IMP (IMP Gear Selection)

> Порт фичи из основного репозитория JA2 1.13 (`1dot13/source`, авторы Flugente,
> Asdow). Позволяет игроку вручную выбрать стартовое снаряжение создаваемого
> IMP-наёмника вместо случайной выдачи по ответам анкеты.
>
> Перенесены обе стадии: выбор через выпадающие списки (2014) и современный
> графический интерфейс с инвентарной сеткой (2022), который заменяет списки.

---

## Игровое описание

После экрана распределения атрибутов появляется страница **«Как будет
выбираться снаряжение?»** с двумя кнопками:

- **Автоматически** (старый метод) — снаряжение выдаётся случайно согласно
  ответам анкеты, как в оригинале. Дополнение: IMP всегда получает пистолет
  из категории `Sidearm` (`IMPItemChoices.xml`, uiIndex 52), поэтому не может
  остаться без оружия.
- **Вручную** (новый метод) — графический экран выбора снаряжения в стиле
  тактического инвентаря:

  - слева — фигура наёмника с контуром инвентарных слотов (шлем, броня,
    руки, LBE-подсумки, карманы);
  - справа — сетка инвентарного пула: все доступные предметы текущей
    категории, 5 колонок × 5 строк на страницу, листается стрелками;
  - **ЛКМ** по предмету в сетке — назначить его в выбранный слот,
    **ПКМ** — закрыть пул;
  - в слоте всегда можно выбрать «пусто»;
  - hover-подсветка (glow) выбранного предмета в сетке и превью в слоте;
  - тултипы предметов с названием и стоимостью.

Стоимость выбранных предметов суммируется. Бесплатная часть — `IMP_PROFILE_COST`
(по умолчанию 3000$, параметр `Ja2.ini`). Сверх этой суммы стоимость
**доплачивается отдельно** к цене профиля. Стоимость показывается только
если она превышает бесплатную часть: `Additional Cost: %d$ (%d$ prepaid)`.

### Слоты (инвентарь нового UI)

Экран повторяет структуру инвентаря наёмника (`NUM_INV_SLOTS`):

| Группа | Слоты |
|--------|-------|
| Голова/броня | шлем, бронежилет, штаны, 2 слота лицевого снаряжения |
| Оружие | руки (основное/второе), кобура-винтовка (`GUNSLINGPOCK`), нож |
| LBE | жилет, 2 кобуры на бёдрах, боевой подсумок, рюкзак |
| Большие карманы | 7 × «доп. предметы» |
| Средние карманы | 4 × «аптечка/набор» |
| Малые карманы | 5 × боеприпасы основного оружия, 5 × гранатомёт/винтовка, 8 × боеприпасы пистолета, 12 × «доп. предметы» |

Список доступных предметов формируется из двух источников:

1. Все категории `IMPItemChoices.xml` кроме трейтовых (`IMP_DEFAULT`,
   `IMP_RANDOMDEFAULT`, характеристики, трейтовые наборы) — базовый пул;
2. Категории выбранных трейтов (обычных и экспертных) — добавляются к пулу.

При выборе оружия автоматически фильтруются совместимые боеприпасы:
карманы боеприпасов сбрасываются при смене оружия в слоте.

---

## Поток выполнения (полная цепочка)

```
IMP Attribute Selection: кнопка Finish
  └─ iCurrentImpPage = IMP_GEAR_ENTRANCE, SetGeneratedCharacterAttributes()
IMP Gear Entrance: выбор метода
  ├─ «Автоматически» → fNewIMPGearMethodUsed = FALSE
  │    └─ iCurrentImpPage = IMP_FINISH, iCurrentProfileMode = IMP__FINISH
  └─ «Вручную» → fNewIMPGearMethodUsed = TRUE
       └─ iCurrentImpPage = IMP_GEAR
IMP Gear: графический выбор предметов
  └─ CalculatePossibleItems()      → пул предметов (XML + трейты)
  └─ сетка пула (25 слотов/страница) + инвентарные регионы слотов
  └─ выбор предмета в слот → gIMPPocketSelectedItems[pocket]
  └─ кнопка Finish → StoreSelectedIMPGear() → gIMPGearSelectedItems
  └─ iCurrentImpPage = IMP_FINISH
IMP Confirm: подтверждение
  └─ GiveItemsToPC()
       ├─ IsIMPGearUsed() → GiveIMPSelectedGear(pProfile)
       │    └─ MakeProfileInvItemAnySlot() на каждый выбранный предмет
       └─ иначе стандартная выдача (+ GiveIMPRandomItems(IMP_SIDEARM))
  └─ DistributeInitialGear() — раскладка по карманам
  └─ оплата: iGetProfileCost(TRUE) = профиль + снаряжение сверх лимита
```

При найме IMP со старым инвентарём письмо Энрико, не поместившееся в
свободный карман, принудительно кладётся в `SMALLPOCK8POS`
(`Merc Hiring.cpp`) — раньше fallback работал только для нового инвентаря.

---

## Стоимость

| Функция | Назначение |
|---------|-----------|
| `GetIMPGearCost()` | Стоимость снаряжения **сверх лимита**: `max(0, gIMPGearCost - iIMPProfileCost)`, только при новом методе |
| `iGetProfileCost( aWithGearCost )` | Полная стоимость профиля. `aWithGearCost=TRUE` — при создании IMP (профиль + перерасход снаряжения), `FALSE` — при проверке баланса на главной странице IMP и при загрузке существующего профиля |
| `GetEquippedGearCost( pProfile )` | Стоимость всего инвентаря профиля (цена × количество по каждому слоту). Используется при загрузке существующего IMP — стоимость снаряжения не сохраняется в файле профиля, поэтому вычисляется по факту |

Логика оплаты при загрузке ранее созданного IMP (коммит b988df876):

```cpp
INT32 iIMPCost = iGetProfileCost( FALSE );
iIMPCost += max( 0, GetEquippedGearCost( &gMercProfiles[iProfileId] )
                  - gGameExternalOptions.iIMPProfileCost );
```

При динамической стоимости (`DYNAMIC_IMP_PROFILE_COST`) цена профиля
умножается на число занятых IMP-слотов, перерасход снаряжения добавляется
сверху.

---

## Конфигурация

### `Ja2.ini` → `[Recruitment Settings]`

| Параметр | По умолчанию | Назначение |
|----------|:---:|-----------|
| `IMP_PROFILE_COST` | 3000 | Бесплатная часть стоимости профиля/снаряжения |
| `DYNAMIC_IMP_PROFILE_COST` | FALSE | Цена профиля растёт с каждым занятым IMP-слотом |

### XML

- `TableData\IMPItemChoices.xml` — категории предметов. Существующие
  категории используются как есть; новая категория `Sidearm` (uiIndex 52)
  добавлена в выдачу старого метода. Полнота категорий на совести
  мод-сборки: пустые категории просто не дают предметов в пул.

### Графика

- `Interface\ImpGearSelection.sti` — фон экрана выбора и сетка пула
  (GameDir rev 2652, автор Asdow). В базовой поставке 7609 отсутствует,
  файл извлечён из upstream и установлен в `Data-User\Interface\`
  (VFS загружает Data-User поверх SLF-архивов). Содержит разные варианты
  раскладки для нового/старого инвентаря (индексы subimage 0/5) и сетку пула
  (индекс 1).
- `LAPTOP\button_5.sti` — кнопка Finish экрана снаряжения, есть в `LAPTOP.SLF`.
- `INTERFACE\done_button.sti`, `INTERFACE\map_screen_bottom_arrows.sti` —
  кнопка закрытия пула и стрелки листания страниц, есть в `INTERFACE.SLF`.

---

## Новые страницы IMP (CharProfile.h)

```cpp
enum{
    ...
    IMP_BACKGROUND,
    IMP_PREJUDICE,
    IMP_GEAR_ENTRANCE,   // выбор метода снаряжения
    IMP_GEAR,            // экран ручного выбора

    IMP_NUM_PAGES,
};
```

Обе страницы подключены во всех четырёх switch'ах `CharProfile.cpp`:
`HandleCharProfile`, `RenderCharProfile`, `ExitOldIMPMode`, `EnterNewIMPMode`.
Графика экрана загружается/выгружается в `LoadImpGraphics`/`RemoveImpGraphics`
(`LoadImpGearSelection` / `DeleteImpGearSelection`).
Переход на страницы — из `IMP Attribute Selection.cpp`
(`BtnIMPAttributeFinishCallback`), возврат — в `IMP_FINISH` (страница Finish,
как и в upstream, пропускается кнопкой Finish экрана снаряжения).

---

## Экран выбора: как устроен (IMP Gear.cpp)

Ключевые структуры:

```cpp
INV_REGIONS  gIMPGearInvData[NUM_INV_SLOTS];   // координаты всех слотов экрана
MOUSE_REGION gIMPGearInvRegion[NUM_INV_SLOTS]; // кликабельные области слотов
MOUSE_REGION gIMPGearInvPoolRegion[25];        // сетка пула предметов
std::map<UINT16, UINT8> gIMPGearSelectedItems; // предмет → количество (финальный выбор)
gIMPPocketSelectedItems[pocket]                // выбранный предмет слота
gIMPPossibleItems[pocket]                      // пул предметов слота
```

- Координаты слотов заданы в `InitImpGearCoords()` относительно
  `gIMPGearLayout` — под обе раскладки STI (новый/старый инвентарь).
- Пул отображается постранично: `gIMPCurrentInventoryPoolPage`,
  25 предметов на страницу, `RenderImpGearSelectionChoices()`.
- Выбранный предмет в пуле подсвечивается анимированным свечением
  (`GlowImpInvPoolItem`, цвета `GlowColorsA[]`, по таймеру
  `gfGlowTimerExpired`). Фикс upstream 9f0a3e03b: свечение сбрасывается при
  выходе с экрана, чтобы не «залипало» после повторного входа.
- Тултипы пула строятся динамически; фикс upstream 1770f7f08:
  `SetRegionFastHelpText(&gIMPGearInvPoolRegion[i - pageShift], ...)`
  (без вычитания сдвига страницы текст попадал не в тот регион).
- Текст под предметами в пуле — `DrawItemTextToInvPool()` (имя и цена).

---

## Изменения в C++ коде

### Новые файлы

| Файл | Содержимое |
|------|-----------|
| `Laptop\IMP Gear.cpp` (~1300 строк, версия 2022) | Графический экран выбора: инвентарная сетка, пул предметов с пагинацией, подсветка, тултипы, хранение выбора, стоимость |
| `Laptop\IMP Gear.h` | Интерфейс: `EnterIMPGear`, `GiveIMPSelectedGear`, `GetIMPGearCost`, `DisplayGear` |
| `Laptop\IMP Gear Entrance.cpp` | Страница выбора метода: `IsIMPGearUsed()`, флаг `fNewIMPGearMethodUsed` |
| `Laptop\IMP Gear Entrance.h` | Интерфейс страницы |

### Изменённые файлы

| Файл | Изменение |
|------|-----------|
| `Laptop\CharProfile.h/.cpp` | Две новые страницы в enum и switch'ах; загрузка/выгрузка графики экрана |
| `Laptop\IMPVideoObjects.h/.cpp` | `LoadImpGearSelection` / `DeleteImpGearSelection` / `RenderImpGearSelection` / `RenderImpGearSelectionGrid`, `gIMPINVENTORY`, раскладки `gIMPGearLayout` / `gIMPInvPoolLayout` |
| `Standard Gaming Platform\Types.h` | Структура `SGPRectangle { x, y, width, height }` (аналог `SGPRect`, но с шириной/высотой) |
| `Laptop\IMP Attribute Selection.cpp` | Кнопка Finish → `IMP_GEAR_ENTRANCE` (ключевой стык!) |
| `Laptop\IMP Confirm.cpp` | Ветвление `GiveItemsToPC`, `GetEquippedGearCost`, перерасчёт стоимости при загрузке, `IMP_SIDEARM`, `ItemIsLegal` пропускает оружие |
| `Laptop\IMP Confirm.h` | `iGetProfileCost( BOOLEAN )`, `MakeProfileInvItemAnySlot`, `GetEquippedGearCost` |
| `Laptop\IMP MainPage.cpp` | Проверка баланса без gear-стоимости (`iGetProfileCost( FALSE )`) |
| `Laptop\IMP Text System.cpp` | Полная стоимость на странице подтверждения |
| `Tactical\Merc Hiring.cpp` | Письмо Энрико в `SMALLPOCK8POS` при старом инвентаре |
| `Tactical\Item Types.h` | `IMP_SIDEARM` в enum категорий |
| `Utils\Text.h` + 8 локализаций | `szIMPGearWebSiteText`, `szIMPGearPocketText` (56 строк: по одной на слот + подсказка) |
| `Laptop\Laptop_VS2013.vcxproj` | Новые файлы в проекте |

---

## Хранение выбора

Выбор снаряжения живёт только в памяти (`gIMPGearSelectedItems`,
`gIMPPocketSelectedItems`) и **не сохраняется** в файл IMP-профиля. В файл
попадают уже распределённые предметы (`gMercProfiles[].inv[]`), поэтому:

- перерасход стоимости при повторном найме/загрузке вычисляется по факту
  через `GetEquippedGearCost`;
- флаг метода (`fNewIMPGearMethodUsed`) сбрасывается при выходе с экрана
  подтверждения — это переменная создания персонажа, не профиля.

Дубликаты: один и тот же предмет в нескольких слотах учитывается один раз
(фикс upstream 200899593).

---

## Адаптация под базу 7609+AI

База 2014 года не содержит ряда upstream-изменений, учтённых при переносе:

| Отличие | Решение |
|---------|---------|
| Нет трейта SURVIVAL (появился в 2015) | Кейс `IMP_SKILL_TRAITS_NEW_SURVIVAL` и категория `IMP_SURVIVAL` убраны из `IMP Gear.cpp` |
| Нет `SGPRectangle` | Добавлена в `Standard Gaming Platform\Types.h` (по образцу upstream) |
| `iGetProfileCost()` без параметров (в upstream переименована в `GetProfileCost(BOOLEAN,BOOLEAN)`) | Имя сохранено, добавлен параметр `aWithGearCost` с default-значением; внутренняя логика `CountFilledIMPSlots(-1)` из вашей сборки сохранена |
| В upstream `Laptop All.h` не включает IMP-страницы Flugente | Все новые файлы используют явные инклуды (в вашем проекте PCH отключён — `NotUsing`) |
| Нет `IMP_SIDEARM` | Добавлен в конец enum (совместимо с существующими XML: несуществующая категория просто пуста) |
| `gIMPFIGURES[3]` из upstream — мёртвое объявление | Не переносилось |

Из стадии 1 (дропдауны) в итоге не осталось кода — новый UI заменил её
полностью, но расширение `DropDown` из стадии 1 оставлено: API
(`SetNthEntry`, `HasEntries` и др.) безвредно и может пригодиться другим
фичам. `plusminusbuttons.sti` более не требуется (кнопки +/− заменены
инвентарной сеткой).

### Коммиты-источники (1dot13/source)

Стадия 1 — выбор через дропдауны (частично вошла как основа):

| Коммит | Что взято |
|--------|-----------|
| `7558c84bc` | Базовая фича (2014): файлы экранов, навигация, тексты |
| `1d8136aa0` | Sidearm-категория: IMP не остаётся без оружия |
| `200899593` | Дедупликация предметов между слотами |
| `46b34e55d` | `IMP_SIDEARM`, `ItemIsLegal` пропускает оружие |
| `b988df876` | Перерасход снаряжения вычитается всегда (в т.ч. при загрузке) |
| `f53ec6025` | Баланс на главной странице без gear-стоимости |
| `8c2c0dd71` | Стоимость показывается только при превышении лимита |

Стадия 2 — новый графический интерфейс (актуальный вид фичи):

| Коммит | Что взято |
|--------|-----------|
| `4df7d090f` | Графика `ImpGearSelection.sti` |
| `1f095b7d3` | Новый UI: переработка `IMP Gear.cpp`, `IMPVideoObjects`, `Merc Hiring.cpp`, тексты `szIMPGearPocketText` |
| `9f0a3e03b` | Фикс «залипшего» свечения предмета |
| `1770f7f08` | Фикс выхода за границы массива тултипов пула (`i - pageShift`) |

Бранч `feature/gear-imp` (старая попытка переноса, коммит `ca8e95d`) не
использовался — перенос выполнен заново из upstream.

---

## Известные ограничения

- Страница Finish после выбора снаряжения, как и в upstream, не показывается
  отдельно — она вызывается напрямую (`IMP_FINISH`), пользователь видит её
  как финальное подтверждение с полной стоимостью.
- Экран выбора имеет две раскладки (новый/старый инвентарь), выбор
  subimage и координат — в `LoadImpGearSelection()` по
  `UsingNewInventorySystem()`.
- Пул предметов постраничный (25 шт./страница); если предметов больше,
  листание стрелками.
- Русская локализация выполнена полностью (включая слоты, у которых в
  upstream-русском остались английские строки); остальные 6 языков содержат
  английские строки с пометкой `TODO.Translate`.
- Стоимость снаряжения не сохраняется в IMP-файле — при загрузке профиля
  она вычисляется по текущим ценам `Items.xml`; изменение цен в XML меняет
  и доплату за старые профили.
- Требуется графика `ImpGearSelection.sti` в `Data-User\Interface` — без неё
  `LoadImpGearSelection()` вернёт FALSE и экран будет без фона/сетки.
- Раскладка слотов (`InitImpGearCoords`) привязана к геометрии STI из
  GameDir rev 2652; при замене графики на другую версию координаты
  потребуют сверки.
