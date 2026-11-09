# Справочник: перенос Lua-функций и хуков из JA2 1.13 (trunk) в Ja2_AI_travnik

Обновлён: 08.11.2026 (после верификации всех зависимостей). Источник: `D:\Projects\Ja2_1dot13_source`, приёмник: `D:\Projects\Ja2_AI_Travnik_debug\Ja2_AI_travnik` (7609+AI, ветка `feature/lua-port-515`).

**Принятые решения:**
- Laptop-функциональность (Intelmarket, фото, intel) **не переносится**
- Переносится только **безопасный список**: без изменения структур в сейвах, без балансовых систем

---

## Часть 1. Переносим сейчас (безопасный список)

### 1.1. Lua-функции (только обёртки, все зависимости уже в AI)

| Lua-имя | Что делает | Зависимости (проверено) |
|---|---|---|
| `SECTORX(sector)` | X-координата из линейного номера | макрос есть |
| `SECTORY(sector)` | Y-координата | макрос есть |
| `GetFact(fact)` | чтение факта | `gubFact[NUM_FACTS]` extern в `Quests.h:686` |
| `SetFact(fact, val)` | установка факта | там же |
| `GetModderLUAFact(num)` | моддер-данные | добавить массив `gubModderLuaData[1000]` (~5 строк, не в сейве) |
| `SetModderLUAFact(num, val)` | моддер-данные | там же |
| `GetNumHostilesInSector(x,y,z)` | число врагов в секторе | `NumHostilesInSector` есть |
| `NumNonPlayerTeamInSector(x,y,team)` | бойцы команды | `NumNonPlayerTeamMembersInSector` есть (`Queen Command.h`) |
| `GiveExp(ubID, stat, chances)` | прокачка | `StatChange`, `FIRST/LAST_CHANGEABLE_STAT`, `FROM_SUCCESS` — `Campaign.h` |
| `HealBoxers()` | лечение боксёров | `gubBoxerID`, `NUM_BOXERS` — `Boxing.h` |
| `PlaySound(file, vol)` | проиграть WAV | `PlayJA2SampleFromFile` — `Dialogue Control.cpp`, `Civ Quotes.cpp` |
| `HasItemInInventory(ubID, item)` | предмет в инвентаре | `inv` (STL vector), `exists()` — как в 1.13; тело метода перенести в `LuaInitNPCs.cpp` как свободную функцию |
| `DestroyOneItemInInventory(ubID, item)` | удалить предмет | `RemoveObjectsFromStack`, `DeleteObj` есть |
| `CreateItemInvOrFloor(ubID, item)` | создать предмет | `CreateItem`, `AutoPlaceObject`, `AddItemToPool` есть |
| `RemoveFortificationAI(grid)` | **НЕ переносить** — см. 1.3 |
| `DestroyAndReplaceDecal(grid, "name", idx)` | заменить декаль | `ApplyMapChangesToMapTempFile`, `RemoveAllStructsOfTypeRange` есть; ⚠️ `BuildStructFromName` в AI **нет** — функция откладывается, если не найдётся аналог |
| `SetSamSiteHackStatus(x,y,st)` / `GetSamSiteHackStatus(x,y)` | взлом SAM | ⚠️ поле `sSamHackStatus` в AI **отсутствует** — переносится вместе с полем? НЕТ: **отложено** (поле в сейве StrategicMap) |

### 1.2. Функции с компактными движковыми зависимостями

| Lua-имя | Движковая функция | Объём | Примечание |
|---|---|---|---|
| `SoldierSpendMoney(ubID, amount)` | `SpendMoney` (~40 строк) | мал | `TRANSFER_FUNDS_TO_MERC`, `ANONYMOUS_DEPOSIT` — `finances.h` есть; ⚠️ в 1.13 использует `pSoldier->inv[bLoop]` STL — в AI то же |
| `SetStartingCashDifLevel(level)` | своя обёртка | мал | `zDiffSetting` нет → читаем `gGameExternalOptions.iStartingCash*` по уровню |
| `GetUsedLanguage()` | своя обёртка | мал | `g_lang` нет; в AI язык определяется препроцессором (`RUSSIAN` в `Language Defines.h`); обёртка вернёт константу компиляции |
| `AddEmailFromXML(...)` | `AddEmailFromXML` (~20 строк) | мал | `AddEmailMessage` есть (сигнатура та же, что в 1.13 минус 2 параметра EmailType/EmailAIM — проверить); требует `gEmails` XML-структуры — **проверить при переносе**, в AI есть `AddEmailXML`-семейство |

### 1.3. НЕ переносится (Laptop / меняет баланс / меняет сейвы)

| Что | Причина |
|---|---|
| `AddIntel`, `GetIntel`, `AddArmsDealerAdditionalIntelDataItem`, `SetPhotoFactLaptopData` | Laptop/Intelmarket — решение пользователя |
| `AddVolunteers`, `GetVolunteers`, `AddMilitiaResources`, `GetMilitiaResources_*` | пул волонтёров/ресурсов — новая экономика ополчения (баланс, `LaptopSaveInfo` поля → сейвы, `CalcHourlyVolunteerGain`, `IsSectorFarm`, `GetSectorPopulation` — нет в AI) |
| `AddTownWorkers`, `GetTownWorkers` | рабочие: поле `usWorkers` в `SECTORINFO` → сейвы |
| `BuildFortification` (grid-версия 1.13), `RemoveFortification` (grid-версия) | в AI уже есть свои версии с ДРУГОЙ сигнатурой (`BuildFortification(SOLDIERTYPE*, grid, flag)`); grid-версия требует `BuildStructFromName` — нет в AI |
| `CreateArmedCivilain`, `CreateCivilian` | требуют `sNonNPCTraderID` (нет в AI → поле SOLDIERTYPE, попадает в сейвы), `SetClothes`, `SET_PALETTEREP_ID`, `bExtraMerchants`/`bExtraCivilians` |
| `DisplayPictureTactical`, `SetMiniGameType` | требуют системы миниигр/PICTURE screen (`MiniGame.h`) — нет в AI |
| `GetNumberOfWorldItems` | в 1.13 основан на `gAllWorldItems` (новая система хранения unloaded-секторов); в AI аналог — `GetNumberOfWorldItemsFromTempItemFile` (уже экспортирован!) |
| `DoInteractiveActionDefaultResult` + хук `LuaHandleInteractiveActionResult` | интерактивные структуры (`INTERACTIVE_STRUCTURE_TYPE`, `luaactionid`) — нет в AI (~48 правок в 4 файлах) |
| `SetFactoryLeftoverProgress`, `GetFactoryLeftoverProgress` | фабрики (`fFactories`, `PRODUCTION_LINE`, `HourlyFactoryUpdate`) — нет в AI |
| Хуки: `LuaAddPhotoData`, `LuaGetPhotoData`, `LuaSetPhotoState`, `LuaVerifyPhotoState`, `LuaAddArmsDealerAdditionalIntelData` | Intelmarket/Laptop |

---

## Часть 2. Хуки (переносимые, в стиле AI)

В AI **другой шаблон**: временный `LuaScopeState` + загрузка скрипта при каждом вызове (`LuaHandleQuestCodeOnSector`, `LuaHandleNPCTeamMemberDeath`). Новые хуки делаем в этом стиле — не нужны ни новые Lua-стейты, ни `fEvaluateLuaScriptsOnlyOnce`.

| Хук | Lua-функция | Скрипт | Место вставки (AI) | Статус |
|---|---|---|---|---|
| `LuaHandleSectorTacticalEntry(x,y,z,everCtrl)` | `HandleSectorTacticalEntry` | strategicmap.lua | `Soldier Init List.cpp` → `AddSoldierInitListTeamToWorld`, после блока `SectorAddPrisonersofWar` (~строка 1093) | ✅ переносим |
| `LuaRecruitRPCAdditionalHandling(profile)` | `RecruitRPCAdditionalHandling` | strategicmap.lua | `Soldier Profile.cpp` → конец `RecruitRPC` (перед `return(TRUE)` ~2031) | ✅ переносим |
| `LuaHandleSectorLiberation(x,y,z,firstTime)` | `HandleSectorLiberation` | strategicmap.lua | `Player Command.cpp` → после `fSurfaceWasEverPlayerControlled = TRUE` (~408) | ✅ переносим |
| `LuaHandleAdditionalDialogue(...)` | `HandleAdditionalDialogue` | Overhead.lua | требует `ExecuteAdditionalCharacterDialogue` + систему ADE-событий — **отложено** (система доп. диалогов Flugente нет в AI) | ⛔ |
| `LuaHandleReplaceQuote(profile, quote)` | `HandleReplaceQuote` | Overhead.lua | `Dialogue Control.cpp` → `ExecuteCharacterDialogue` после `GetDialogue` (1972); ⚠️ требует `PROFILETYPE_RPC` (нет в AI) → упростить условие или отложить | ⚠️ упрощённая версия |
| `LuaHandleNPCMerchantQuote(...)` | `HandleNPCMerchantQuote` | Overhead.lua | требует merchant-систему 1.13 — отложено | ⛔ |

Реализации хуков: копировать тела из 1.13, заменить:
- `LuaState _LS(LuaState::GET(lua::LUA_STATE_STRATEGIC_MAP));` → `LuaScopeState _LS(true);`
- `EvalStrategicMapScript(_LS)` / `EvalOverheadScript(_LS)` → прямая загрузка: `lua_register` (CheckFact, IniFunction, IniGlobalGameSetting) + `_LS.L.EvalFile("scripts\\strategicmap.lua")` — по образцу `LuaHandleQuestCodeOnSector` (AI `LuaInitNPCs.cpp:2576+`)
- убрать `static bool firstCall` / `fEvaluateLuaScriptsOnlyOnce`

---

## Часть 3. Правки `LuaInitNPCs.cpp` (AI)

1. **Форвард-объявления** — вставить перед `using namespace std` (строка ~849): 20 объявлений `static int l_X(lua_State* L);`
2. **Реализации** — вставить в конец файла (после `l_SetScreenMsg`), с адаптацией:
   - `SoldierID ubID` → `UINT8 ubID`; `ubID->M()` → `MercPtrs[ubID]->M()`
   - `HasItemInInventory` / `DestroyOneItemInInventory`: тела методов SOLDIERTYPE из 1.13 (`Soldier Control.cpp:2076+`) перенести как свободные функции
   - `SetStartingCashDifLevel`: `zDiffSetting[d].iStartingCash` → switch по `gGameExternalOptions.iStartingCashNovice/Experienced/Expert/Insane`
   - `GetUsedLanguage`: вернуть константу по `#ifdef RUSSIAN` и т.п.
3. **Регистрация** — в конец `IniFunction` (после `lua_register(L, "SetScreenMsg", l_SetScreenMsg);`, строка ~1702)
4. **`gubModderLuaData`** — массив в `LuaInitNPCs.cpp` (не в Quests, чтобы не трогать сериализацию Quests.cpp): `UINT32 gubModderLuaData[MODDER_LUA_DATA_MAX]` с `#define MODDER_LUA_DATA_MAX 1000`
5. **Прототипы хуков** — в `LuaInitNPCs.h`: 3 хука (SectorTacticalEntry, RecruitRPCAdditionalHandling, SectorLiberation)

## Часть 4. Вставки хуков в движке

1. **`Tactical\Soldier Init List.cpp`**: в `AddSoldierInitListTeamToWorld`, в ветку `if (!ubSlotsAvailable)` после `SectorAddPrisonersofWar` (там же где 1.13) — вызов + include `LuaInitNPCs.h`
2. **`Tactical\Soldier Profile.cpp`**: конец `RecruitRPC` (перед финальным `return(TRUE)`, ~2031): `if (first_time_recruited) LuaRecruitRPCAdditionalHandling( ubCharNum );` — include уже есть? (Quests.h есть; добавить LuaInitNPCs.h)
3. **`Strategic\Player Command.cpp`**: после `fSurfaceWasEverPlayerControlled = TRUE` (~408) — `LuaHandleSectorLiberation( sMapX, sMapY, bMapZ, ... )` + include

## Часть 5. Скрипты

Lua-сторона (функции `HandleSectorTacticalEntry`, `RecruitRPCAdditionalHandling`, `HandleSectorLiberation`) отсутствует в текущих скриптах — они должны появиться в `GameDirectory\scripts\strategicmap.lua` при копировании скриптов из 1.13 (отдельный шаг 7). Обёртки безопасно вызывают отсутствующую функцию — `LuaFunction.Call` не падает (проверить поведение; в 1.13 вызов отсутствующей функции даёт ошибку в лог).

## Порядок работ (обновлённый)

1. ✅ ВЫПОЛНЕНО: `LuaInitNPCs.cpp`: `gubModderLuaData[1000]` + 17 форвардов + 17 реализаций + регистрации в `IniFunction`
   - **Состав изменился при верификации:** убраны `AddEmailFromXML` (в 1.13 опирается на XML-структуру `gEmails`, которой в AI нет), `GetSamSiteHackStatus/SetSamSiteHackStatus` (поле `sSamHackStatus` в `StrategicMap` отсутствует → сейвы), `BuildFortification/RemoveFortification` (grid-версия требует `BuildStructFromName`; в AI свои soldier-версии), `DestroyAndReplaceDecal` (та же причина), `GetNumberOfWorldItems` (нужна `gAllWorldItems`; в AI есть свой `GetNumberOfWorldItemsFromTempItemFile`)
   - Итоговый список: SECTORX, SECTORY, GetFact, SetFact, GetModderLUAFact, SetModderLUAFact, GetNumHostilesInSector, NumNonPlayerTeamInSector, GiveExp, HealBoxers, PlaySound, HasItemInInventory, DestroyOneItemInInventory, CreateItemInvOrFloor, SoldierSpendMoney, SetStartingCashDifLevel, GetUsedLanguage
   - `HasItemInInventory`/`DestroyOneItemInInventory`/`SpendMoney` перенесены как свободные функции (`LuaPortHasItemInInventory`, `LuaPortDestroyOneItemInInventory`) — SOLDIERTYPE в AI не содержит этих методов
2. ✅ ВЫПОЛНЕНО: `LuaInitNPCs.h`: 3 прототипа хуков
3. ✅ ВЫПОЛНЕНО: 3 хука в `LuaInitNPCs.cpp` (стиль AI: `LuaScopeState` + `SGP_THROW_IFFALSE` + `LuaFunction`) + 3 вставки в движке:
   - `Soldier Init List.cpp`: include + вызов `LuaHandleSectorTacticalEntry` в `AddSoldierInitListTeamToWorld`
   - `Soldier Profile.cpp`: include + вызов `LuaRecruitRPCAdditionalHandling` в конце `RecruitRPC`
   - `Player Command.cpp`: include + вызов `LuaHandleSectorLiberation` после установки `fSurfaceWasEverPlayerControlled`
4. ✅ ВЫПОЛНЕНО: сборка успешна (`Ja2+AI_travnik_debug.exe`).
5. ✅ ВЫПОЛНЕНО (оптимизация хуков): вместо `LuaScopeState` на каждый вызов добавлены персистентные стейты `LUA_STATE_STRATEGIC_MAP` и `LUA_STATE_OVERHEAD` (`lua\lua_state.h` + инициализация в `Init.cpp` рядом с `LUA_STATE_STRATEGIC_MINES_AND_UNDERGROUND`). Хуки переписаны на `LuaState::GET` + переоценка скрипта на каждый вызов (как режим `fEvaluateLuaScriptsOnlyOnce=false` в 1.13) + `lua_settop(0)` после вызова. `lua_open/openlibs` теперь выполняется один раз за сессию, а не при каждом входе в сектор.
6. Осталось вручную: smoke-тест (новая игра, диалоги, вход/выход из сектора, освобождение сектора, найм RPC).
7. Отдельные будущие шаги: скрипты из 1.13 (функции-обработчики `HandleSectorTacticalEntry`, `RecruitRPCAdditionalHandling`, `HandleSectorLiberation` в strategicmap.lua), MiniEvents, интерактивные структуры, волонтёры/ресурсы (при решении по балансу), Laptop-функционал (исключён).

## Дополнительные выполненные шаги (очистка)

- ✅ Удалены из репозитория неиспользуемые `lua51.lib` и `lua51.vc9.lib` (прекомпилированная Lua 5.1.2)
- ✅ Удалён legacy-файл `lua\lua_VS2005.vcproj` (ни один .sln на него не ссылался)
- ✅ `lua\lua_VS2010.vcxproj` синхронизирован с VS2013-версией (C-ядро Lua в компиляции)
- ✅ Добавлен `lua\core\README.md` (происхождение, история, инструкции по обновлению ядра)
