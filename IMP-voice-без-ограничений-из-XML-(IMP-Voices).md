# Перенос фичи: выбор IMP voice без ограничений из XML (IMP Voices)

> Анализ переноса фичи из основного репозитория JA2 1.13 (`1dot13/source`) в сборку
> JA2 1.13 7609 + AI (`Ja2_AI_travnik`). Дата анализа: 12.11.2026.
>
> **Статус: ПЕРЕНЕСЕНО по варианту Б (12.11.2026).** Весь солюшен собирается без ошибок
> (MSBuild, Release|Win32). Формат сейва не изменён. См. раздел 7 «Выполненные изменения».
>
> **Два варианта реализации:**
> - **Вариант А** (раздел 3) — как в upstream: новое поле `usVoiceIndex`, бамп сейв-версии до 152;
> - **Вариант Б** (раздел 3а, **рекомендуемый**) — без изменения формата сейва: голос хранится
>   в legacy-поле `_old_sPreCombatGridNo`. Промт в разделе 6 написан под вариант Б.

---

## 1. Суть фичи в 1.13

Реализована двумя коммитами в основном репозитории (локальная история `D:\Projects\Ja2_1dot13_source\source`):

| Коммит | SVN rev | Описание |
|---|---|---|
| `efd9ab472` | r8364 | *Voicesets are now independent from profile slots.* Voiceset задаётся в MercProfiles.xml тегом `<usVoiceIndex>`. IMP voices определяются в IMPVoices.xml. |
| `9a46c2a9f` | r8368 | *The number of possible IMP voices is no longer limited.* Массив → `std::vector`; запрет создания IMP, если список голосов пуст. |

Ключевая идея: **голос больше не привязан к номеру IMP-слота**. Появляется отдельное поле профиля
`UINT32 usVoiceIndex`, а список доступных голосов задаётся в `IMPVoices.xml` без ограничения
на количество (`std::vector<IMP_VOICESET> gIMPVoice`).

Формат `IMPVoices.xml` (эталон: `gamedir\Data-1.13\TableData\IMPVoices.xml`):

```xml
<IMPVOICELIST>
	<VOICE>
		<szVoiceSetName>Male 1</szVoiceSetName>
		<voiceset>51</voiceset>
		<bSex>0</bSex>   <!-- 0 - Male, 1 - Female -->
	</VOICE>
	...
</IMPVOICELIST>
```

`voiceset` — трёхзначный номер набора речевых файлов (`SPEECH\051_001.ogg`, `BATTLESNDS\051_OK1.ogg` и т.д.).

---

## 2. Текущее состояние сборки Ja2_AI_travnik

Важные находки:

- **`Laptop\XML_IMPVoices.cpp` уже существует**, но это старая, «мёртвая» версия:
  - **не включён** в `Laptop\Laptop_VS2013.vcxproj` (там только `XML_IMPPortraits.cpp`);
  - использует `IMP_VOICESET` из `IMP Confirm.h`, которого в текущем `IMP Confirm.h` **нет**;
  - использует `NUM_IMP_VOICESETS`, которое нигде не определено;
  - `ReadInIMPVoices()` нигде не вызывается: в корневом `Init.cpp` загрузки нет,
    `#define IMPVOICES` в `Tactical\XML.h` нет;
  - использует фиксированный массив `IMP_VOICESET gIMPVoice[NUM_IMP_VOICESETS]`.
- Поле `usVoiceIndex` в `MERCPROFILESTRUCT` **отсутствует** — голос = номер профиля/слота.
- `IMP Voices.cpp`: листаются **свободные IMP-слоты** из `gGameExternalOptions.iaIMPSlots[]`
  (`GetFirstFreeSlot`, `FixVoiceRange`, `IsIMPSlotFree`), а в `BtnIMPVoicesDoneCallback`:
  `LaptopSaveInfo.iIMPIndex = gGameExternalOptions.iaIMPSlots[iCurrentVoice];` — т.е. выбор голоса
  одновременно выбирает слот персонажа.
- Речь строится по номеру профиля:
  - `Dialogue Control.cpp` (`GetDialogueDataFilename`): `SPEECH\%03d_%03d`, `NPC_SPEECH\%03d_%03d`,
    `NPCDATA\%03d.EDT`, `MERCEDT\%03d.EDT` — по `ubCharacterNum`;
  - `Soldier Control.cpp` (`InternalDoMercBattleSound`): `UINT32 usVoiceSet = pSoldier->ubProfile;`
    (плюс sevenfm-расширения: alt-names, подсчёт числа звуков, `.ogg`/`.wav`);
  - `IMP Voices.cpp` (`PlayVoice`): `Speech\%03d_001` из `iaIMPSlots[iCurrentVoice]`.
- Есть отличия от базовой 1.13, которые нельзя затирать:
  - WDS-система гибких IMP-слотов (`IMP MainPage.cpp`: `GetFirstMaleSlot`, `GetFreeIMPSlot(iIMPId, iDefaultIMPId)` и т.п.);
  - русская ветка диалогов `SPEECH\r_%03d_%03d` + SB-патч RuGold-файлов;
  - `gSoundProfileValue[].EnabledSound` (Jazz);
  - sevenfm-правки в battle sounds;
  - `LoadImpCharacter` с версионированием IMP-файлов (`guiCurrentSaveGameVersion`, ADB 9999-маркер).
- `GameVersion.h`: собственная нумерация сейв-версий, `SAVE_GAME_VERSION = SNITCH_TRAIT_EXTENDED` (151).
- IMP-слоты задаются в `gGameExternalOptions.iaIMPSlots[]`, а не константами.

---

## 3. План переноса — Вариант А: с новым полем и бампом сейв-версии (по коммитам)

### Этап 1. Поле `usVoiceIndex` + сейв-совместимость

| Файл (наша сборка) | Изменение |
|---|---|
| `Tactical\soldier profile type.h` | `UINT32 usVoiceIndex;` в конец `MERCPROFILESTRUCT` (+ комментарий) |
| `Tactical\Soldier Profile.h` | то же поле в `TEMPPROFILETYPE` |
| `Tactical\Soldier Control.cpp` | `memset(&usVoiceIndex, 0, sizeof(UINT32));` в `MERCPROFILESTRUCT::initialize()` |
| `SaveLoadGame.cpp` | `MERCPROFILESTRUCT::Load` — условное чтение по `guiCurrentSaveGameVersion >= SEPARATE_VOICESETS`; `Save` — запись; `LoadSavedMercProfiles` — миграция `usVoiceIndex = cnt` для старых сейвов |
| `GameVersion.h` | добавить `#define SEPARATE_VOICESETS 152` (следующая после 151), `SAVE_GAME_VERSION` → `SEPARATE_VOICESETS` |
| `Laptop\IMP Confirm.cpp` (`LoadImpCharacter`) | миграция старых IMP-файлов: `if (guiCurrentSaveGameVersion < SEPARATE_VOICESETS) gMercProfiles[iProfileId].usVoiceIndex = iProfileId;` |
| `Tactical\Soldier Profile.cpp` (`LoadMercProfiles`, prof.dat) | `gMercProfiles[uiLoop].usVoiceIndex = uiLoop;` |

### Этап 2. XML: IMPVoices.xml + MercProfiles.xml

| Файл | Изменение |
|---|---|
| `Laptop\IMP Confirm.h` | добавить `IMP_VOICESET` (szVoiceSetName[20], voiceset, bSex, exists) и `extern std::vector<IMP_VOICESET> gIMPVoice;` |
| `Laptop\XML_IMPVoices.cpp` | заменить на векторную версию из 1.13: `std::vector<IMP_VOICESET> gIMPVoice;` + `push_back` (+ `#ifdef PRECOMPILEDHEADERS` шапка, как в остальных файлах сборки) |
| `Tactical\XML.h` | `#define IMPVOICES "IMPVoices.xml"`, `extern BOOLEAN ReadInIMPVoices(STR fileName);` |
| `Init.cpp` (корень сборки) | загрузка после блока IMPPortraits: `SGP_THROW_IFFALSE(ReadInIMPVoices(fileName), IMPVOICES);` |
| `Tactical\XML_Profiles.cpp` | чтение тега `usVoiceIndex` (start/end handler, копирование в tempProfiles) и запись в `WriteMercProfiles` |
| GameDirectory | положить `IMPVoices.xml` (эталон из `gamedir\Data-1.13\TableData\`) |
| `Laptop\Laptop_VS2013.vcxproj` (+ VS2010) | включить `XML_IMPVoices.cpp` в проект |

**Критично (отличие от 1.13):** в 1.13 после переноса NPC/RPC-речь тоже берётся из `usVoiceIndex`,
и в их `MercProfiles.xml` у всех NPC прописан `usVoiceIndex = uiIndex`. В нашем `MercProfiles.xml`
тега нет → все NPC получили бы голос 000. Решение без правки XML: в парсере
`XML_Profiles.cpp` инициализировать дефолт `tempProfiles[i].usVoiceIndex = i`
(отсутствие тега = голос равен номеру профиля).

### Этап 3. UI IMP-голосов (`Laptop\IMP Voices.cpp`, `.h`)

Заменить логику на версию 1.13 с адаптацией:

- `iSelectedIMPVoiceSet` (глобальная, `extern` в `IMP Voices.h`), листание `gIMPVoice` с фильтром
  по полу (`!fCharacterIsMale == gIMPVoice[i].bSex`) — `EnterIMPVoices`, `IncrementVoice`, `DecrementVoice`;
- `BtnIMPVoicesDoneCallback`: убрать `LaptopSaveInfo.iIMPIndex = iaIMPSlots[...]`,
  вместо этого `iSelectedIMPVoiceSet = gIMPVoice[iCurrentVoice].voiceset;`;
- `RenderVoiceIndex`: показывать `szVoiceSetName` вместо номера слота;
- `PlayVoice`: `iSlot = gIMPVoice[iCurrentVoice].voiceset` — **сохранить** нашу проверку
  `.ogg` → `.wav` (`FileExists`);
- удалить/не переносить: `FixVoiceRange`, `GetVoiceCountFromVoiceSlot`, `fVoiceA/B/CVisited`;
- **определение свободного слота** переносится в `IMP Compile Character.cpp`
  (`CreateACharacterFromPlayerEnteredStats`), как в 1.13, но с нашей сигнатурой:
  ```cpp
  INT32 impslot = fCharacterIsMale ? GetFirstMaleSlot() : GetFirstFemaleSlot();
  INT32 impid   = gGameExternalOptions.iaIMPSlots[impslot];
  LaptopSaveInfo.iIMPIndex = GetFreeIMPSlot(impid, -1);
  ```
  и `gMercProfiles[LaptopSaveInfo.iIMPIndex].usVoiceIndex = iSelectedIMPVoiceSet;`;
- `CharProfile.cpp` (`GameInitCharProfile`): `iSelectedIMPVoiceSet = 0;`;
- `IMP Voices.h`: `extern UINT32 iSelectedIMPVoiceSet;`.

### Этап 4. Озвучка по `usVoiceIndex`

| Файл | Изменение |
|---|---|
| `Tactical\Dialogue Control.cpp` (`GetDialogueDataFilename`) | в начале: `UINT32 usVoiceSet = gMercProfiles[ubCharacterNum].usVoiceIndex;`; заменить подстановку `ubCharacterNum`/`ubFileNumID` на `usVoiceSet` в путях `SPEECH\`, `NPC_SPEECH\`, `NPCDATA\d_%03d.EDT`, `MERCEDT\`. **Не трогать**: русскую ветку `r_%03d` (менять только номер), SB-патч RuGold, `gSoundProfileValue`, bartender-логику (HERVE/PETER/...) |
| `Tactical\Dialogue Control.cpp` (`GetSnitchDialogueDataFilename`) | то же для `SPEECH\SNITCH\`, `MERCEDT\SNITCH\` |
| `Tactical\Soldier Control.cpp` (`InternalDoMercBattleSound`) | одна строка: `UINT32 usVoiceSet = pSoldier->ubProfile;` → `gMercProfiles[pSoldier->ubProfile].usVoiceIndex;` — sevenfm-логику не трогать |
| `Tactical\Soldier Profile.cpp` | (опционально) `DialogueDataFileExistsForProfile(gMercProfiles[uiLoop].usVoiceIndex, ...)` |

### Этап 5. Мелочи

- `Laptop\IMP HomePage.cpp` (`ProcessPlayerInputActivationString`): блокировка создания IMP при
  пустом `gIMPVoice` + `DoLapTopMessageBox(... pImpPopUpStrings[13] ...)`;
- `Utils\_RussianText.cpp`: `L"No voicesets found.",` в `pImpPopUpStrings[]` (13-й элемент;
  проверить `_EnglishText.cpp`, т.к. сборка русская);
- проверить `GetVoiceCountFromVoiceSlot` — остаётся только в закомментированном коде, удалить объявление.

---

## 3а. Вариант Б: реализация БЕЗ изменения версии сохранений (рекомендуемый)

Проверка показала, что бамп `SAVE_GAME_VERSION` можно избежать полностью.

### Почему обычно нужен бамп версии

`MERCPROFILESTRUCT` в сейве хранится так:
- **POD-часть** (до маркера `endOfPOD`) пишется сырым дампом (`FileWrite(hFile, this, SIZEOF_MERCPROFILESTRUCT_POD)`,
  `SaveLoadGame.cpp`), читается по-полей через `ReadFieldByField`, в конце — проверка
  `numBytesRead + buffer == SIZEOF_MERCPROFILESTRUCT_POD`. Добавление поля внутрь POD меняет
  размер → старые сейвы не читаются.
- Хвостовые поля после POD (`records`, `usBackground`, `ubSnitchExposedCooldown`) читаются
  условно по `guiCurrentSaveGameVersion` → их добавление тоже требует новой версии.
- `GetChecksum()` (`Soldier Control.cpp`) учитывает только статы и инвентарь — поля голоса в нём нет.

### Решение: «мёртвое» поле `_old_sPreCombatGridNo`

В `Tactical\soldier profile type.h` (~строка 973) есть поле-рудимент:

```cpp
INT16 _old_sPreCombatGridNo;   // WANNE - BMP: legacy
```

Проверка по всей кодовой базе: оно используется **только дважды** — объявление и чтение
в `SaveLoadGame.cpp` (строка ~1458) для старых сейвов. Никто не пишет и не читает его по смыслу.
При этом:
- оно **внутри POD** → уже сохраняется и загружается без каких-либо изменений кода сейва;
- `SIZEOF_MERCPROFILESTRUCT_POD` не меняется → проверка размера проходит;
- `GetChecksum()` его не учитывает → контрольная сумма не ломается;
- `initialize()` обнуляет его (в текущих сейвах там всегда 0);
- копирующий конструктор копирует POD через memcpy — поле переносится корректно.

### Правила использования

```cpp
// Tactical\soldier profile type.h — вместо добавления usVoiceIndex:
INT16 _old_sPreCombatGridNo;   // legacy (BMP); re-used as storage for voice set index (см. docs/wiki_imp_voice_selection.md)

// В MERCPROFILESTRUCT добавить accessor'ы:
UINT32 GetVoiceIndex() const { return (UINT32)_old_sPreCombatGridNo; }
void   SetVoiceIndex(UINT32 aVoiceIndex) { _old_sPreCombatGridNo = (INT16)aVoiceIndex; }
```

- **`0` = «голос не задан»** → fallback `voice = profileId`. Старые сейвы ведут себя
  **точно как сейчас** (в них это поле всегда 0);
- IMP-создание пишет выбранный voiceset: `SetVoiceIndex(iSelectedIMPVoiceSet)`.
  INT16 вмещает до 32767, голоса до 999 — с большим запасом;
- NPC из XML — дефолт `tempProfiles[i].voice = i` (как в основном плане);
- защита от мусора из сейвов других сборок: при загрузке принимать значение как голос,
  только если оно совпадает с одним из `gIMPVoice[].voiceset`, иначе fallback на `profileId`.

### Что меняется в плане переноса

| Этап основного плана | Изменение при варианте Б |
|---|---|
| Этап 1 (поле + сейвы) | **Отменяется.** Вместо него: accessor'ы над `_old_sPreCombatGridNo` + валидация голоса при загрузке. `SaveLoadGame.cpp` и `GameVersion.h` не трогаем вовсе |
| Этап 2 (XML) | Без изменений, но `tempProfiles` хранит голос в своём поле (например, `usVoiceIndex` в TEMPPROFILETYPE — это только runtime/XML, в сейв не пишется) |
| Этап 3 (UI) | Вместо `gMercProfiles[...].usVoiceIndex = ...` → `gMercProfiles[...].SetVoiceIndex(...)` |
| Этап 4 (озвучка) | Вместо `.usVoiceIndex` → `.GetVoiceIndex()` |
| Этап 5 (мелочи) | Без изменений |

### Плюсы / минусы

**Плюсы:**
- сейвы, `.imp`-файлы, prof.dat, мультиплеер — работают без единого изменения
  `SaveLoadGame.cpp` и `GameVersion.h`;
- полная обратная совместимость: сейвы до патча читаются, поведение голосов не меняется
  (для всех существующих персонажей `voice = profileId`, как и было);
- можно перейти на вариант А (честный `usVoiceIndex`) позже одной строкой миграции.

**Минусы:**
- семантический хак — обязательно задокументировать в коде и в этой вики;
- при будущем слиянии с upstream (там честное `usVoiceIndex` + сейв-версия 173) понадобится
  миграция в `MERCPROFILESTRUCT::Load`: `usVoiceIndex = GetVoiceIndex()` — одна строка.

### Поведение персонажей, созданных до фичи

Главное свойство варианта Б: у всех существующих персонажей в месте голоса лежит `0`
(поле никогда не заполнялось, `initialize()` обнуляет POD), а `0` = fallback `voice = profileId`.

| Сценарий | Поведение после патча | Как до патча |
|---|---|---|
| Старый сейв, IMP: диалоги и боевые звуки | fallback → `profileId` | ✅ совпадает |
| Старый сейв, NPC/RPC | дефолт из XML `voice = i` → `profileId` | ✅ совпадает |
| prof.dat / MERC-наёмники | 0 → fallback | ✅ совпадает |
| Старый `.imp`-файл (до патча) | голос 0 → fallback = новый слот | ✅ совпадает |
| Новый `.imp`-файл (после патча) | голос сохранён в дампе профиля, переносится автоматически | ➕ лучше, чем до патча |
| Чек-сумма профиля | `GetChecksum()` поле не учитывает | ✅ не ломается |

**Ни один существующий персонаж не изменит голос.** Фича влияет только на IMP, созданных
после патча через экран выбора голоса.

Пограничные случаи:

1. **Сейвы из чужих сборок** — байты на месте поля могут быть не нулём (исторически это был
   `sPreCombatGridNo`). Отсюда правило валидации: принимать значение как голос, только если оно
   совпадает с одним из `gIMPVoice[].voiceset`, иначе fallback на `profileId`. Худший случай —
   смена голоса на валидный, без краша.
2. **Voiceset 0** — неотличим от «не задан». Правило для моддеров: нумеровать voiceset с 1
   (в эталонном XML значения начинаются с 51).

### Альтернативы, отклонённые

- **Дописать блок в конец файла сейва** — нужно проверять, что ни один загрузчик не валидирует
  размер файла и не читает «до EOF» (в JA2-сейве много секций). Риск выше, выигрыш меньше.
- **Хранить выбор в `LaptopSaveInfo`** — та же проблема «мёртвого места», но менее удобно.

---

## 4. Риски

| Риск | Митигация |
|---|---|
| Сейвы ломаются | **Вариант А:** новая версия сейва (152) + миграция `usVoiceIndex = profileId`. **Вариант Б (рекомендуемый):** хранение в `_old_sPreCombatGridNo` — сейвы не ломаются вообще (см. раздел 3а) |
| NPC-речь «у всех голос 000» | Дефолт `usVoiceIndex = i` в парсере MercProfiles.xml — без правки самого XML |
| Конфликты с AI-правками | `Soldier Control.cpp` и `Dialogue Control.cpp` содержат правки sevenfm/SB/Jazz — переносить **точечно**, только подстановку номера голоса |
| Multiplayer | **Вариант А:** поле в конце структуры, проверить синхронизацию. **Вариант Б:** структура не меняется — риска нет |
| prof.dat | **Вариант А:** `LoadMercProfiles`: `usVoiceIndex = uiLoop`. **Вариант Б:** не нужен (0 → fallback `voice = profileId`) |
| Старые IMP-файлы (*.imp) | **Вариант А:** миграция в `LoadImpCharacter` по `guiCurrentSaveGameVersion`. **Вариант Б:** не нужен (0 → fallback) |
| Косметика из диффа | Большая часть диффа коммита — чистка `return;`/пустых строк — **не переносить** |

## 5. Трудоёмкость

Дифф коммитов: 423+/460− по ~30 файлам, но реально переносится ~14 файлов + `IMPVoices.xml`
в GameDirectory + правка 1–2 `.vcxproj`. С учётом адаптации (WDS-слоты, русская ветка диалогов,
sevenfm battle sounds) — этапы 1–2 механические, этапы 3–4 требуют внимания.

Порядок реализации с проверкой компиляции после каждого этапа:
**структура+сейвы → XML → UI → озвучка → тесты (создание IMP, речь, боевые звуки, старые сейвы/IMP-файлы).**

---

## 6. Промт для задачи (реализация)

> Скопировать блок ниже в новую сессию агента.

```text
Контекст: сборка JA2 1.13 7609 + AI (репозиторий в текущей рабочей директории,
проект ja2_VS2013.sln). Эталон фичи — основной репозиторий 1.13 в
D:\Projects\Ja2_1dot13_source\source, коммиты efd9ab472 и 9a46c2a9f
(перенос фичи «выбор IMP voice без ограничений из XML»).
Полный план переноса описан в docs/wiki_imp_voice_selection.md — сначала прочитай его,
ОСОБЕННО раздел 3а «Вариант Б: реализация БЕЗ изменения версии сохранений».

Задача: перенести фичу в эту сборку по варианту Б (БЕЗ бампа сейв-версии —
голос хранится в legacy-поле _old_sPreCombatGridNo через accessor'ы GetVoiceIndex/SetVoiceIndex).
После КАЖДОГО этапа проверять компиляцию
(msbuild ja2_VS2013.sln /p:Configuration=Release или через IDE-диагностику изменённых файлов).

Этап 1. Хранилище голоса (без изменения сейв-формата):
- Tactical\soldier profile type.h: в MERCPROFILESTRUCT добавить accessor'ы над
  _old_sPreCombatGridNo (комментарий: legacy BMP field re-used as voice set storage):
  UINT32 GetVoiceIndex() const; void SetVoiceIndex(UINT32);
- SaveLoadGame.cpp и GameVersion.h НЕ ТРОГАТЬ (формат сейва не меняется).

Этап 2. XML:
- Laptop\IMP Confirm.h: struct IMP_VOICESET { CHAR16 szVoiceSetName[20]; UINT16 voiceset; BOOLEAN bSex; BOOLEAN exists; }
  и extern std::vector<IMP_VOICESET> gIMPVoice;
- Laptop\XML_IMPVoices.cpp: заменить на версию из D:\Projects\Ja2_1dot13_source\source\Laptop\XML_IMPVoices.cpp
  (std::vector + push_back), сохранив шапку #ifdef PRECOMPILEDHEADERS как в соседних файлах сборки;
- Tactical\XML.h: #define IMPVOICES "IMPVoices.xml" и extern ReadInIMPVoices;
- Init.cpp (корень): ReadInIMPVoices после блока IMPPortraits;
- Tactical\XML_Profiles.cpp: чтение/запись usVoiceIndex; ОБЯЗАТЕЛЬНО дефолт
  tempProfiles[i].usVoiceIndex = i (в нашем MercProfiles.xml тега нет, иначе все NPC получат голос 000);
- включить XML_IMPVoices.cpp в Laptop\Laptop_VS2013.vcxproj;
- скопировать IMPVoices.xml из D:\Projects\Ja2_1dot13_source\source\gamedir\Data-1.13\TableData\
  в GameDirectory (туда же, где лежат остальные TableData-XML этой сборки; найти расположение по IMPPortraits.xml).

Этап 3. UI (Laptop\IMP Voices.cpp / .h):
- глобальная iSelectedIMPVoiceSet (extern в .h);
- EnterIMPVoices/IncrementVoice/DecrementVoice: листать gIMPVoice с фильтром
  (!fCharacterIsMale == gIMPVoice[i].bSex);
- BtnIMPVoicesDoneCallback: убрать LaptopSaveInfo.iIMPIndex = iaIMPSlots[iCurrentVoice],
  вместо этого iSelectedIMPVoiceSet = gIMPVoice[iCurrentVoice].voiceset;
- RenderVoiceIndex: выводить szVoiceSetName;
- PlayVoice: iSlot = gIMPVoice[iCurrentVoice].voiceset, СОХРАНИТЬ проверку .ogg -> .wav;
- Laptop\IMP Compile Character.cpp (CreateACharacterFromPlayerEnteredStats):
  определить свободный слот как в 1.13, но через наши функции:
  impslot = fCharacterIsMale ? GetFirstMaleSlot() : GetFirstFemaleSlot();
  LaptopSaveInfo.iIMPIndex = GetFreeIMPSlot(gGameExternalOptions.iaIMPSlots[impslot], -1);
  и gMercProfiles[LaptopSaveInfo.iIMPIndex].SetVoiceIndex(iSelectedIMPVoiceSet);
- CharProfile.cpp (GameInitCharProfile): iSelectedIMPVoiceSet = 0;
- Laptop\IMP Confirm.cpp (LoadImpCharacter): после загрузки профиля — валидация:
  если GetVoiceIndex() == 0 или не совпадает ни с одним gIMPVoice[].voiceset,
  оставить fallback voice = profileId (старые сейвы/imp-файлы);
- удалить FixVoiceRange, fVoiceA/B/CVisited; GetVoiceCountFromVoiceSlot больше не используется.

Этап 4. Озвучка:
- Tactical\Dialogue Control.cpp: в GetDialogueDataFilename и GetSnitchDialogueDataFilename
  получить голос: UINT32 usVoiceSet = gMercProfiles[ubCharacterNum].GetVoiceIndex();
  если 0 — использовать ubCharacterNum (fallback); подставлять usVoiceSet
  в пути SPEECH\, NPC_SPEECH\, NPCDATA\, MERCEDT\ вместо ubCharacterNum/ubFileNumID.
  НЕ ТРОГАТЬ: русскую ветку r_%03d (менять только номер), SB-патч RuGold, gSoundProfileValue,
  bartender-логику HERVE/PETER/ALBERTO/CARLO;
- Tactical\Soldier Control.cpp (InternalDoMercBattleSound): вместо
  UINT32 usVoiceSet = pSoldier->ubProfile; использовать
  gMercProfiles[pSoldier->ubProfile].GetVoiceIndex() с fallback на ubProfile при 0;
  sevenfm-логику (alt-names, подсчёт звуков) не трогать.

Этап 5. Мелочи:
- Laptop\IMP HomePage.cpp (ProcessPlayerInputActivationString): если gIMPVoice пуст —
  сообщение pImpPopUpStrings[13] и отказ;
- Utils\_RussianText.cpp и _EnglishText.cpp: добавить строку L"No voicesets found." в pImpPopUpStrings
  (13-й элемент, проверить текущее количество элементов).

Ограничения:
- НЕ переносить косметику из диффов (удаление return;, пустых строк и т.п.);
- не переписывать функции целиком — вносить только точечные правки, т.к. файлы содержат
  локальные правки (WDS-слоты, sevenfm, SB, Jazz), которых нет в эталоне;
- НЕ менять SaveLoadGame.cpp и GameVersion.h — сейвы до и после патча должны быть взаимно совместимы;
- после всех этапов: проверить сценарии — создание нового IMP (выбор голоса из XML,
  разные наборы для male/female), речь IMP в бою и диалогах, загрузка сейва, сделанного
  ДО патча (голоса всех существующих персонажей должны остаться прежними — fallback voice = profileId),
  NPC с дефолтным голосом.
- в конце обновить docs/wiki_imp_voice_selection.md: отметить выполненные этапы.
```

---

## 7. Выполненные изменения (факт переноса по варианту Б)

Перенос выполнен 12.11.2026. Версия сохранений (`SaveLoadGame.cpp`, `GameVersion.h`) **не тронута**.
Солюшен `ja2_VS2013.sln` (Release|Win32) собирается без ошибок.

### Хранилище голоса

| Файл | Изменение |
|---|---|
| `Tactical\soldier profile type.h` | В `MERCPROFILESTRUCT` добавлены `GetVoiceIndex()/SetVoiceIndex(UINT32)` — accessor'ы над legacy-полем `_old_sPreCombatGridNo` (внутри POD, формат сейва не меняется). `0` = не задан → fallback `voice = profileId` |

### XML

| Файл | Изменение |
|---|---|
| `Laptop\IMP Confirm.h` | `IMP_VOICESET` + `extern std::vector<IMP_VOICESET> gIMPVoice;` |
| `Laptop\XML_IMPVoices.cpp` | Векторная версия из 1.13 (`push_back`), шапка `#ifdef PRECOMPILEDHEADERS` |
| `Tactical\XML.h` | `#define IMPVOICES "IMPVoices.xml"`, `extern ReadInIMPVoices` |
| `Init.cpp` | `ReadInIMPVoices` после блока IMPPortraits |
| `Tactical\XML_Profiles.cpp` | Чтение/запись `usVoiceIndex` в MercProfiles.xml |
| `Tactical\Soldier Profile.h` | `usVoiceIndex` в `TEMPPROFILETYPE` (runtime/XML only) |
| `Tactical\Soldier Profile.cpp` | `OverwriteMercProfileWithXMLData`: `usVoiceIndex > 0` → `SetVoiceIndex`, иначе дефолт `uiLoop` (NPC без тега сохраняют свой голос) |
| `Laptop\Laptop_VS2013.vcxproj`, `Laptop_VS2010.vcxproj` | `XML_IMPVoices.cpp` включён в проекты |
| `D:\Projects\JA2_Game\Data-1.13\TableData\IMPVoices.xml` | Скопирован из эталонного gamedir 1.13 |

### UI

| Файл | Изменение |
|---|---|
| `Laptop\IMP Voices.cpp` | Листание `gIMPVoice` с фильтром по полу (`VoiceFitsGender`), циклический перебор; `iSelectedIMPVoiceSet` в `BtnIMPVoicesDoneCallback`; имя голоса в `RenderVoiceIndex`; сохранена проверка `.ogg`→`.wav`; защита от пустого списка |
| `Laptop\IMP Voices.h` | `extern UINT32 iSelectedIMPVoiceSet;` |
| `Laptop\IMP MainPage.h` | `#include "IMP Voices.h"` (для видимости `iSelectedIMPVoiceSet`); удалено объявление `GetVoiceCountFromVoiceSlot` |
| `Laptop\IMP MainPage.cpp` | Удалена `GetVoiceCountFromVoiceSlot` |
| `Laptop\IMP Compile Character.cpp` | Свободный слот определяется через `GetFirstMaleSlot()/GetFirstFemaleSlot()` + `GetFreeIMPSlot(impid, -1)`; `SetVoiceIndex(iSelectedIMPVoiceSet)` |
| `Laptop\CharProfile.cpp` | `iSelectedIMPVoiceSet = 0;` в `GameInitCharProfile` |
| `Laptop\IMP Confirm.cpp` | `LoadImpCharacter`: валидация сохранённого голоса (0 или не совпадает с `gIMPVoice[].voiceset` → fallback `voice = profileId`) — старые `.imp`-файлы и файлы чужих сборок работают как раньше |
| `Laptop\IMP HomePage.cpp` | Блокировка создания IMP при пустом `gIMPVoice` + сообщение `pImpPopUpStrings[13]` |
| `Utils\_RussianText.cpp`, `_EnglishText.cpp` | Строка «Не найдено ни одного набора голосов (IMPVoices.xml).» / «No voicesets found (IMPVoices.xml).» (индекс 13) |

### Озвучка

| Файл | Изменение |
|---|---|
| `Tactical\Dialogue Control.cpp` | `GetDialogueDataFilename` и `GetSnitchDialogueDataFilename`: `usVoiceSet = GetVoiceIndex()`, при 0 → `ubCharacterNum`. Подстановки в `SPEECH\`, `NPC_SPEECH\d_`, `NPCDATA\d_`, `MERCEDT\`, `SNITCH\`. `ubFileNumID` расширен до `UINT32`. Русская ветка `r_%03d`, SB-патч RuGold, `gSoundProfileValue`, bartender-логика не тронуты |
| `Tactical\Soldier Control.cpp` | `InternalDoMercBattleSound`: `usVoiceSet = GetVoiceIndex()` с fallback на `ubProfile`; sevenfm-логика не тронута |
| `Tactical\Soldier Profile.cpp` | `DialogueDataFileExistsForProfile` использует голос профиля (с fallback) |

### Не перенесено (намеренно)

- Косметика из диффов upstream (удаление `return;`, пустых строк).
- Изменения `SaveLoadGame.cpp` / `GameVersion.h` (вариант А).
- `Soldier Control.cpp` `initialize()` memset — не нужен: `_old_sPreCombatGridNo` внутри POD и обнуляется общим `memset`.

### Что проверить в игре

- [ ] Создание нового IMP: выбор голоса из XML (имена отображаются), разные наборы male/female
- [ ] Речь и боевые звуки нового IMP соответствуют выбранному voiceset
- [ ] Слоты: два IMP одного пола получают разные свободные слоты, голос не «уезжает»
- [ ] Загрузка сейва, сделанного до патча: голоса всех персонажей прежние (fallback `profileId`)
- [ ] Загрузка старого `.imp`-файла (90210) — работает, голос = слот
- [ ] NPC/RPC-речь (в т.ч. русские `r_`-файлы) не изменилась
- [ ] `IMPVoices.xml` отсутствует/пуст → сообщение и отказ создания IMP (не краш)

---

## 8. Добавление новых озвучек (руководство для моддеров)

Голос = номер **voiceset** из `IMPVoices.xml`. По этому номеру движок ищет файлы через VFS.
Игровая директория сборки: `D:\Projects\JA2_Game`.

### 8.1 Где хранятся озвучки

| Тип | Путь внутри VFS | На диске | Что это |
|---|---|---|---|
| Речь (диалоги, цитаты) | `SPEECH\NNN_QQQ.ogg/.wav` | `Data-1.13\Speech\` | Реплики наёмника (QQQ = номер цитаты, 3 цифры) |
| Превью на IMP-экране | `SPEECH\NNN_001.ogg` | `Data-1.13\Speech\` | Проигрывается при выборе голоса (`PlayVoice()`, fallback на `.wav`) |
| Боевые выкрики | `BATTLESNDS\NNN_ИМЯ.ogg/.wav` | `Data-1.13\BattleSNDS\` | Имена после префикса — из `gBattleSndsData` (`Soldier Control.cpp`): `OK1`, `ATTN`, `CURS`, `HUMM`, `DIE1`, `HIT1` и т.д. |
| Текст цитат | `MERCEDT\NNN.EDT` | `Data-1.13\MercEdt\` | Субтитры (EDT-записи) |
| Регистрация голоса | `TableData\IMPVoices.xml` | `Data-1.13\TableData\IMPVoices.xml` | Список голосов для IMP-экрана |

**Важно про VFS:** базовые голоса (51–56, 300–304) лежат в архивах `Data\Speech.slf`,
`Data\BATTLESNDS.SLF`; расширенные (149, 169–253) — loose-файлами в `Data-1.13\Speech\`.
Loose-файлы из `Data-1.13` **перекрывают** содержимое SLF из `Data`, поэтому новые голоса
добавляются простыми файлами на диск — пересобирать архивы не нужно.

Эталон полного набора: voiceset 169 (`Data-1.13\Speech\169_*` — ~136 файлов,
`Data-1.13\BattleSNDS\169_*` — ~48 файлов). Стартовые голоса 51–56 и «характерные»
300–304 существуют только внутри SLF.

### 8.2 Как добавить голос (пример: voiceset 305)

**Шаг 1. Речевые файлы** — скопировать набор с существующего голоса, переименовать префикс:

```
Data-1.13\Speech\305_001.ogg     ← превью IMP (минимально необходим)
Data-1.13\Speech\305_002.ogg ...  (реплики; имена/номера цитат — как у эталона)
Data-1.13\MercEdt\305.EDT        ← субтитры (можно скопировать 169.EDT и отредактировать текст)
```

Проще всего взять готовый набор (169/192/193) и заменить файлы своей озвучкой,
сохранив имена. Формат: OGG или WAV (ogg проверяется первым).

**Шаг 2. Боевые выкрики:**

```
Data-1.13\BattleSNDS\305_OK1.ogg
Data-1.13\BattleSNDS\305_OK1_2.ogg   ← второй вариант (опционально)
Data-1.13\BattleSNDS\305_ATTN.ogg
Data-1.13\BattleSNDS\305_DIE1.ogg
...
```

Варианты (`_2`, `_3`, ...) подхватываются **автоматически**: sevenfm-код в
`InternalDoMercBattleSound` при первом воспроизведении сканирует номера и запоминает
количество — просто кладите файлы с возрастающими номерами. legacy-имя без номера
(`305_HUMM.ogg`) тоже допустимо.

**Шаг 3. Регистрация в `Data-1.13\TableData\IMPVoices.xml`** — в конец списка,
перед `</IMPVOICELIST>`:

```xml
<VOICE>
    <szVoiceSetName>Female new</szVoiceSetName>
    <voiceset>305</voiceset>
    <bSex>1</bSex>        <!-- 0 = мужской, 1 = женский -->
</VOICE>
```

**Шаг 4.** Перезапустить игру — XML читается при старте, пересборка не нужна.

### 8.3 Ограничения

- `voiceset`: **1–999** (Assert в `PlayVoice`; **0 использовать нельзя** — это маркер
  «голос не задан», включающий fallback `voice = profileId`);
- `szVoiceSetName`: до **19 символов** (буфер `CHAR16[20]`);
- минимум для работоспособности голоса: `305_001.ogg` + `305_OK1.ogg` + `305.EDT` —
  остальное деградирует тихо (пропуск цитаты / фолбэк-звук без краша);
- имена файлов — латиница, предпочтительно нижний регистр;
- голос, выбранный IMP при создании, сохраняется в профиле навсегда (см. раздел 3а) —
  удаление голоса из XML не сломает старых персонажей: значение не совпадёт ни с одним
  voiceset → сработает валидация в `LoadImpCharacter` и fallback `voice = profileId`.
