# Changelog — PTs (Pro Theatre Show)

All notable changes to **PTs (Pro Theatre Show)** from 1.0.0 to 1.5.0 [Lyrebird] are documented in this file.

---

## [Version 1.5.0] [Lyrebird] — 2026-12-27

### [RU] Финальный релиз PTs 1.5.0 [Lyrebird]
* **Финализация релизной сборки `1.5.0 [Lyrebird]` (`Source/AppVersion.h`, `Source/MainComponent_UI.cpp`, `Source/Translations.cpp`):**
  * Снят флаг `RC1`: версия в `Project Hub`, `About`, UDP Discovery и диагностике переведена на стабильную `1.5.0 [Lyrebird]`.
  * В окне `About` добавлены кликабельные ссылки на **Telegram** (`https://t.me/PTSHOWSS`) и **почту для связи** (`mailto:xturbopenguinx@gmail.com`) в единой сетке с `GitHub`.
  * В окне поддержки проекта (❤️ в верхней панели) подключены рабочие ссылки на **Boosty** (`https://boosty.to/ptshowss`), **Lava.top** (`https://app.lava.top/protheatreshow`), **Telegram** и **GitHub**; удалены временные заглушки.
  * Убран дублирующий пункт `Live Show Log` из меню `View → Windows` (оставлен в `Tools → Logs`).
* **Обновлённое двуязычное руководство пользователя v1.5 (`docs/PTs_UserGuide_v1.5.html`, `docs/PTs_UserGuide_v1.5_offline.html`, `G:\Мой диск\PTs\PTShowSS_Manual_{RU,EN}.md`):**
  * Полное руководство на русском и английском языках (24 главы + справочник форматов и сетевых портов) с живым авторским слогом, интерактивной схемой интерфейса и 7 актуальными скриншотами PTs 1.5 (Hub, главный экран, Sidechain TO, Карт-машина, Yamaha RCP + Macros, Debug Console, WebRemote 2.0 / Android).
* **Инсталлятор Windows (`Setup 1.5/build_setup.ps1`, `Setup 1.5/installer/PTs_1.5.iss`):**
  * Собран установщик `PTs_Setup_1.5.0_Lyrebird.exe` с сохранением стабильного имени `PTs.exe` (для ярлыков, ассоциаций `.ptsh` и правил брандмауэра Windows), офлайн-документацией v1.5 и встроенным `VC++ Redistributable x64`.

### [EN] Final Release PTs 1.5.0 [Lyrebird]
* **Release Finalization (`Source/AppVersion.h`, `Source/MainComponent_UI.cpp`, `Source/Translations.cpp`):**
  * Promoted version from `1.5.0-RC1` to stable **`1.5.0 [Lyrebird]`** across Project Hub, About dialog, UDP Discovery, project exports, and Debug Console diagnostics.
  * Added clickable **Telegram** (`https://t.me/PTSHOWSS`) and **Contact email** (`mailto:xturbopenguinx@gmail.com`) links to the `About` dialog alongside GitHub.
  * Replaced placeholder links in the Support Project (❤️) dialog with live **Boosty** (`https://boosty.to/ptshowss`), **Lava.top** (`https://app.lava.top/protheatreshow`), **Telegram**, and **GitHub** links.
  * Removed the duplicate `Live Show Log` entry from `View → Windows` (kept cleanly in `Tools → Logs`).
* **Updated Bilingual Operator Manual v1.5 (`docs/PTs_UserGuide_v1.5.html`, `docs/PTs_UserGuide_v1.5_offline.html`):**
  * Complete 24-chapter + Appendix RU/EN manual covering all 1.5 features with interactive clickable UI zone pins and 7 fresh screenshots.
* **Windows Installer (`Setup 1.5/build_setup.ps1`, `Setup 1.5/installer/PTs_1.5.iss`):**
  * Packaged `PTs_Setup_1.5.0_Lyrebird.exe` installing stable `PTs.exe`, offline v1.5 documentation, and embedded `VC++ Redistributable x64`.

---

## [Version 1.5.0-RC1] [Lyrebird] — 2026-12-27

### [RU] Release Candidate 1 — переход на ветку 1.5 [Lyrebird]
* **Фундамент ветки `1.5 [Lyrebird]` (`Source/AppVersion.h`, `PTShowSS.jucer`, `ProjectHubComponent.h`, `MainComponent_UI.cpp`, `AGENTS.md` / `GEMINI.md`):**
  * Введён единый источник версии `Source/AppVersion.h` (`1.5.0-RC1 [Lyrebird]`), подключённый в Project Hub (расширенная пилюля `1.5 [Lyrebird]` + силуэт лирохвоста `Lyrebird.png`), окно `About`, UDP Discovery, экспорт проектов и диагностику `DebugConsole` (`status`).
  * Чекер обновлений в `About` обновлён до **4-компонентного SemVer с поддержкой RC** (`1.5.0-RC1 < 1.5.0 < 1.5.0.1 < 1.5.1`) — готов к долгосрочному развитию ветки `1.5.X` на GitHub и тестовым билдам `1.5.X.Y` на Google Диске.
  * Таргет релизной сборки и ресурсы Windows (`resources.rc`, `PTs_App.vcxproj`, `Makefile`) переведены на `PTs_1.5` / `1.5.0`.
* **Ключевые возможности, вошедшие в релиз `1.5 [Lyrebird]` (накопленные за 68 билдов `1.4.1 → 1.4.68`):**
  * **Звуковой движок и DSP:** Lock-Free Streaming с RAM Preload и Anti-Idle Keep-Alive, **Sidechain Ducking (`Sidechain TO`)**, Cue FX Rack и Master Output DSP, гибкий Master Patch, индивидуальный `Manual Fade` для кью, аудио-теги с записью в файл и `Clear All Tags`, авто-сбор медиа в папку `AudioFiles/`.
  * **Карт-машина и редакторский цикл:** **Cart Machine** (с докингом L/R, хоткеями, цветами и перетаскиванием), система версий кью (`versions/<трек>/`) с режимами **REAPER (.rpp)** и **Audacity / Wave Editor** (авто `_v{N+1}`, `audacity.cfg`, буфер обмена и Show-Safe автоподхват экспорта).
  * **Show Control и автоматизация:** **Yamaha RCP** (QL5 / TF5 каталоги, фейды, Toggle), **Macros Cue** (фоновый таргетинг окон Windows), расширенный «золотой набор» действий **Cue Points**, **Stop/Fade Sends**, **SyncLink 2.0** (горячий резерв с авто-перехватом и хешированием проекта), умный 2-режимный Drag-and-Drop групп и подсказка Alt-привязки.
  * **Удалённое управление и диагностика:** **WebRemote 2.0** (Оператор с PIN + Read-Only Монитор + Карт-машина + плавный слайдер громкости), собственное Android-приложение **`PTs_Remote.apk`** (Хаб устройств, QR-сканер, Wi-Fi автообнаружение UDP `48080`), встроенная **Debug Console / CLI**, чекер обновлений в `About` и окно поддержки проекта.

### [EN] Release Candidate 1 — Transition to the 1.5 [Lyrebird] Release Line
* **1.5 [Lyrebird] Foundation (`Source/AppVersion.h`, `PTShowSS.jucer`, `ProjectHubComponent.h`, `MainComponent_UI.cpp`, `AGENTS.md` / `GEMINI.md`):**
  * Introduced a single-source-of-truth `Source/AppVersion.h` (`1.5.0-RC1 [Lyrebird]`) wired into the Project Hub (`1.5 [Lyrebird]` pill + monochrome `Lyrebird.png` silhouette), `About` dialog, UDP Discovery beacon, project exports, and Debug Console `status`.
  * Upgraded the `About` GitHub Update Checker to **4-part SemVer with pre-release awareness** (`1.5.0-RC1 < 1.5.0 < 1.5.0.1 < 1.5.1`) to support long-term `1.5.X` public GitHub releases alongside `1.5.X.Y` test/community builds.
  * Switched build targets and Windows version resources (`PTShowSS.jucer`, `PTs_App.vcxproj`, `resources.rc`, `Makefile`) to `PTs_1.5` / `1.5.0`.
* **Headline Capabilities Rolled Up Into `1.5 [Lyrebird]`:**
  * Lock-Free Audio Streaming + RAM Preload + Anti-Idle Keep-Alive, Sidechain Ducking (`Sidechain TO`), Cue FX Rack & Master Output DSP, Per-Cue Manual Fade, Audio Tags + `Clear All Tags`, Project Media Auto-Import (`AudioFiles/`).
  * Dockable Cart Machine, Cue Versions workflow with REAPER (`.rpp`) and Audacity / Wave Editor (auto `_v{N+1}` + auto-reload), Yamaha RCP (QL5/TF5), Macros Cue (background Windows targeting), expanded Cue Points "Golden Set", Stop/Fade Sends, SyncLink 2.0 Hot Standby, dual-state Group Drag-and-Drop.
  * WebRemote 2.0 (Operator + PIN & Read-Only Monitor), standalone `PTs_Remote.apk` Android app with UDP `48080` LAN auto-discovery, built-in Debug Console / CLI, and `About` Update Checker.

---

## [Version 1.4.68] [Owl] — 2026-12-26

### [RU] Внешние редакторы: режим `Audacity / Wave Editor` с авто-версиями (`_vN`) и автоподхватом экспорта
* **3 режима работы в `Global Settings -> External Tools` (`MainComponent.h`, `Dialogs.h`, `ProjectManager.cpp`):**
  * Чекбокс `REAPER Mode` заменён на выпадающий список из 3 режимов: **`Standard`**, **`REAPER (.rpp -> versions/)`** и новый **`Audacity / Wave Editor (auto _vN -> versions/)`** (100% обратная совместимость со старым `settings.xml`).
  * При выборе `.exe` через `...` режим определяется автоматически (`reaper` → `REAPER`, `audacity` / `audition` / `ocenaudio` / `soundforge` / `wavelab` / `izotope` → `Audacity / Wave Editor`).
* **Неразрушающий версионный цикл для Audacity и волновых редакторов (`MainComponent_Logic.cpp`):**
  * При запуске кью PTs изолирует оригинал как `_v1` в `versions/<трек>/` (кью остаётся на `_v1`), автоматически создаёт свежую рабочую копию **`_v{N+1}`** и открывает в редакторе именно её — без блокировки файла Windows и без риска затереть оригинал.
  * Для Audacity: если `audacity.exe` ещё не запущен, PTs аккуратно выставляет `[Directories/Export] LastUsed` в `%APPDATA%\audacity\audacity.cfg` на папку `versions/<трек>/`, а также всегда копирует путь этой папки в буфер обмена (`Ctrl+V` при экспорте).
  * **Show-Safe автоподхват (`ExternalVersionWatcher`):** после сохранения/экспорта в Audacity PTs проверяет завершение записи и автоматически переключает кью на новую версию с поддержкой `Ctrl+Z` (Undo), обновлением волноформы и RAM-кэша — строго только если кью не играет и `FedorWall` выключен (иначе просто обновляет список версий и показывает тост).

### [EN] External Tools: `Audacity / Wave Editor` Mode with Auto `_vN` Versioning & Auto-Reload
* **3-Mode External Tools Selector (`MainComponent.h`, `Dialogs.h`, `ProjectManager.cpp`):**
  * Replaced the `REAPER Mode` checkbox with a 3-mode dropdown (`Standard`, `REAPER (.rpp -> versions/)`, `Audacity / Wave Editor (auto _vN -> versions/)`) with `.exe` auto-detection and full `settings.xml` backward compatibility.
* **Non-Destructive Audacity / Wave Editor Workflow (`MainComponent_Logic.cpp`):**
  * Isolates `_v1` in `versions/<cue>/`, spawns a fresh `_v{N+1}` working copy for editing (zero Windows file-lock conflicts), pre-configures Audacity's `[Directories/Export] LastUsed` when Audacity isn't running + copies the `versions/<cue>/` path to clipboard, and watches with a zero-cost-idle watcher to auto-switch idle unlocked cues (with full Undo) once export finishes.

---

## [Version 1.4.67] [Owl] — 2026-12-26

### [RU] Исправлена вертикальная «призрачная» полоса поверх плейлиста при открытии Карт-машины
* **Исправлен артефакт сворачивания `NotesSidebar` (`MainComponent_UI.cpp`, `MainComponent.cpp`):**
  * При открытии Карт-машины (которая автоматически сворачивала правую панель заметок `NotesSidebar`) на предпоследнем кадре анимации панель заметок сужалась до `1 px` ровно на границе Карт-машины, а при достижении `sidebarWidth == 0` не скрывалась (`setVisible(false)`) и не сбрасывала ширину в `0`, оставляя тонкую чёрную вертикальную линию (свою левую тень) прямо посреди плейлиста.
  * Теперь при `sidebarWidth == 0` панель `notesSidebar` гарантированно обнуляет ширину и скрывается (`setVisible(false)`), а при открытии снова включается.

### [EN] Fixed 1px Vertical Ghost Line Over Playlist When Opening Cart Machine
* **Fixed `NotesSidebar` Collapse Artifact (`MainComponent_UI.cpp`, `MainComponent.cpp`):**
  * When opening the right-docked Cart Machine auto-collapsed `NotesSidebar`, the sidebar's bounds froze at its penultimate `1 px` animated width (painting its dark left-edge shadow directly down the playlist) because `resized()` had no `else` branch for `sidebarWidth == 0`. `notesSidebar` is now explicitly collapsed to width `0` and hidden (`setVisible(false)`) whenever `sidebarWidth == 0`.

---

## [Version 1.4.66] [Owl] — 2026-12-26

### [RU] Силуэт лирохвоста (Lyrebird) в Хабе и About + новый стандарт именования бинарников
* **Фирменная эмблема `Lyrebird` (`Source/Lyrebird.png`, `BinaryData`, `ProjectHubComponent.h`, `MainComponent_UI.cpp`):**
  * Подготовлен чистый монохромный силуэт лирохвоста с прозрачным альфа-каналом (`256×256` RGBA PNG), зарегистрирован в `PTShowSS.jucer` и встроен в `BinaryData`.
  * Добавлен миниатюрный силуэт в шапку **Project Hub** рядом с пилюлей версии и крупная студийная эмблема (`112×112 px`) в окне **`About`**.
* **Стандарт именования релизов (`AGENTS.md`, `GEMINI.md`):**
  * Закреплён формат `PTs_<version>_<Codename>.exe` (портативный бинарник) и `PTs_Setup_<version>_<Codename>.exe` (установщик), начиная с `PTs_1.4.66_Owl.exe`.

### [EN] Lyrebird Silhouette Emblem in Hub & About + Release Naming Standard
* **Monochrome Lyrebird Emblem (`Source/Lyrebird.png`, `BinaryData`, `ProjectHubComponent.h`, `MainComponent_UI.cpp`):**
  * Added a transparent monochrome `256×256` Lyrebird silhouette to `PTShowSS.jucer` / `BinaryData`, rendered beside the version pill in the **Project Hub** and as a `112×112 px` studio emblem in the **`About`** dialog.
* **Release Naming Policy (`AGENTS.md`, `GEMINI.md`):**
  * Standardized portable & installer names to `PTs_<version>_<Codename>.exe` and `PTs_Setup_<version>_<Codename>.exe`, starting with `PTs_1.4.66_Owl.exe`.

---

## [Version 1.4.65] [Owl] — 2026-12-26

### [RU] UI-полировка, чекер обновлений в About, сердечко поддержки и умный Drag-and-Drop групп
* **Окно `About` (`MainComponent_UI.cpp`, `Translations.cpp`):**
  * Переведено на компактное тёмное студийное диалоговое окно с **кликабельной ссылкой** `github.com/KoshkuPoteryali/PTShowSS`.
  * Встроен Show-Safe **чекер обновлений через GitHub Releases API** (кнопка `Проверить обновления` — работает в фоновом потоке только по нажатию, корректно сравнивает SemVer и показывает кликабельную ссылку `Открыть релиз`, а в офлайн-рубке тихо сообщает об отсутствии сети).
* **Поддержка проекта (`MainComponent.{h,cpp}`, `MainComponent_UI.cpp`):**
  * В верхнюю панель меню сразу справа от `Help` / `Справка` добавлена кликабельная векторная кнопка-сердечко, открывающая диалог с благодарностью и карточкой ссылок поддержки (пока с заглушками + живой ссылкой на GitHub).
* **Выравнивание каретки во всех строках поиска (`ProjectHubComponent.h`, `StudioFileBrowser.h`, `AppHelpWindow.h`, `CartMachineComponent.cpp`, `LogViewer.h`, `AudioTagsInspector.h`, фильтры целей):**
  * Для всех строк поиска и полей тегов выставлено точное вертикальное центрирование (`centredLeft`, симметричный `border`, `topIndent = 0`) — мигающая каретка и текст теперь стоят строго по центру. В Project Hub также вынесена иконка лупы в `paintOverChildren()`, чтобы её не перекрывал фон поля.
* **Кнопка `Clear All Tags` для Audio Cue (`AudioTagsInspector.h`, `MainComponent_Logic.cpp`):**
  * Добавлена кнопка `Очистить теги` рядом с `Записать в файл` и `Перечитать` с поддержкой мультивыделения, `FedorWall` и полного `Ctrl+Z` (Undo/Redo).
* **Playlist Cue и таблица автоматизации (`PlaylistComponent.cpp`, `AutomationsInspector.cpp`):**
  * В колонке `Name` у `Playlist Cue` больше не дописывается `> [Имя играющего трека]`, благодаря чему автовыравнивание ширины колонок остаётся стабильным.
  * Клик по строке точки автоматизации больше не переводит фокус в первое поле ввода (`Time (s)`) — фокус остаётся на таблице (сразу работают `Delete`, `Ctrl+C`/`V`, стрелки), а редактирование запускается только по прямому клику в само поле `Time` или `Value`.
* **Умный индикатор Drag-and-Drop для групп и подсказка Alt-привязки (`PlaylistComponent.{h,cpp}`, `MainComponent_UI.cpp`):**
  * Полоска вставки при перетаскивании кью теперь имеет **два чётких состояния**: полноширинная оранжевая полоса (`корень / вне группы`) и сдвинутая вправо полоса в цвете целевой группы с точкой-узлом и бейджем `↳ <Имя группы>` (`внутри группы`), плюс увод курсора к левому краю под последним кью группы вытягивает его наружу.
  * Внизу плейлиста при перетаскивании кью отображается аккуратная полупрозрачная подсказка `Удерживайте Alt для привязки к Control Cue`, мягко подсвечивающаяся при работе с `Control Cue`.

### [EN] UI Polish, About Update Checker, Support Heart & Dual-State Group Drag Indicator
* **About Dialog & GitHub Update Checker:** Upgraded `About` to a dark studio dialog with a clickable GitHub link and an on-demand, background-threaded GitHub Releases SemVer update checker (`Check Updates` -> `Open Release`).
* **Project Support Heart:** Added a subtle clickable vector heart button next to `Help` in the top menu bar opening a thank-you & support links dialog (placeholder donation links + live GitHub link).
* **Search Caret Alignment & Clear All Tags:** Centered blinking carets vertically across all search boxes and audio tag inputs (plus restored the Hub search magnifying glass over opaque background); added Undo/Redo-capable `Clear All Tags` button to `AudioTagsInspector`.
* **Playlist & Automation Table UX:** Stopped appending active track names to `Playlist Cue` titles in the `Name` column (preserving auto-column sizing); prevented clicking automation point rows from stealing keyboard focus into the `Time (s)` box.
* **Dual-State Group Drag-and-Drop + Alt-Link Hint:** Distinct root-level (full-width orange) vs in-group (indented group-colored + `↳ Group` badge) drop indicators, plus a subtle bottom drag hint (`Hold Alt to link with Control Cue`) that softly highlights around Control Cues.

---

## [Version 1.4.64] [Owl] — 2026-12-26

### [RU] Кью-поинты: «золотой набор» действий для ведения спектакля
* **Расширенный набор действий `CuePointAction` (`CueData.h`, `LogicEngine.{h,cpp}`):**
  * Вместо 2 базовых действий и пустой заглушки `Custom Action` добавлен полный набор практичных театральных экшнов (с сохранением 100% обратной совместимости числовых ID в `.ptsh`):
    * **Управление целевым кью или группой (`Target Cue`):**
      * `Play Target Cue` — запуск целевого кью/группы.
      * `Stop Target Cue` — остановка целевого кью (или всех кью внутри целевой группы) с учётом `Stop Tail` / `Stop Release` и `Stop/Fade Sends`.
      * `Fade Target Cue` — плавный фейд-аут целевого кью (или группы) по его штатному времени ручного фейда.
      * `Pause Target Cue` и `Resume Target Cue` — пауза и продолжение целевого аудио/плейлист/Wait кью (или группы).
      * `Select Target Cue` — перевод курсора готовности плейлиста на целевое кью без запуска (с автоматическим раскрытием свёрнутой группы и синхронизацией через `SyncLink`).
    * **Этот трек и шоу (`This Cue / Show`):**
      * `Pause Self` — авто-пауза текущего аудиотрека в заданной точке (удобно для многочастных треков/отбивок).
      * `Fade All Cues` — плавный общий фейд всех играющих кью (с учётом `Ignore Fade All`).
      * `Stop All Cues` — общая остановка.
      * `Stage Prompt (Toast)` — всплывающая подсказка оператору в HUD (текст берётся из поля `Point Name`, показывается 4 с, работает в том числе на `Passive Standby`).
  * Все транспортные действия синхронизируются с резервным ПК по `SyncLink`.
* **Инспектор, волноформа и консоль (`CuePointsInspector.cpp`, `WaveformComponent.cpp`, `DebugConsoleCommands.cpp`, `Translations.cpp`):**
  * В комбобоксе `Action` пункты сгруппированы по разделам (`Target Cue` / `This Cue / Show`), для `Stage Prompt` в колонке цели отображается подсказка `(текст из Имени точки)`, кнопка `Show Cue` и ПКМ-пункт «Показать целевое кью» работают для всех 6 целевых действий.
  * Флажки кью-поинтов в инспекторе и на волноформе получили цветовую кодировку по типу действия (золото — Play, красный — Stop, оранжевый — Fade, янтарный — Pause/Resume, cyan — Select, фиолетовый — HUD-подсказка) и информативные бейджи на волноформе (`Stop Q#...`, `Fade Q#...`, `Pause Self`, `HUD: ...`).
  * Команда терминала `cue info <id>` (`ReadOnly`) теперь также выводит список всех `CuePoints` кью с их действиями, целями и статусом `ARMED`/`FIRED`.

### [EN] Cue Points: Theatrical "Golden Set" of Actions
* **Expanded `CuePointAction` Set (`CueData.h`, `LogicEngine.{h,cpp}`):**
  * Replaced the placeholder `Custom Action` in the UI with a full show-ready set of actions (preserving 100% `.ptsh` XML backward compatibility):
    * **Target Cue (supports single cues & groups):** `Play Target Cue`, `Stop Target Cue`, `Fade Target Cue`, `Pause Target Cue`, `Resume Target Cue`, `Select Target Cue` (auto-expands collapsed parent group, selects without firing).
    * **This Cue / Show:** `Pause Self` (auto-pause current track at timestamp), `Fade All Cues`, `Stop All Cues`, and `Stage Prompt (Toast)` (4s HUD operator alert using `Point Name`, also shown locally on Passive Standby).
  * Full SyncLink propagation for all transport & selection actions.
* **Inspector, Waveform & Debug Console (`CuePointsInspector.cpp`, `WaveformComponent.cpp`, `DebugConsoleCommands.cpp`, `Translations.cpp`):**
  * Categorized `Action` dropdown (`Target Cue` / `This Cue / Show`), smart `Show Cue` / target selector enabling across all 6 target actions, color-coded flags & accurate waveform badges, and `CuePoints` breakdown in `cue info <id>` (`ReadOnly`).

---

## [Version 1.4.63] [Owl] — 2026-12-26

### [RU] Инспекторы Cue Points и Markers: отказ от авто-перемотки при клике по строке + кнопка «Показать» (`Show Cue`)
* **Безопасный клик по строкам таблиц (`CuePointsInspector.{h,cpp}`, `MarkersInspector.h`):**
  * Клик или выделение строки в таблицах `Cue Points` и `Markers` (а также операции редактирования/Undo/Redo) больше **не сдвигают плейхед** аудио — теперь выделение работает исключительно для выбора строк (`Delete`, `Copy`, `Permanent Reload`, хоткеи).
  * При обновлении состояния срабатывания (`isTriggered`) для текущего кью в `CuePointsInspector::setTargetCue` выделение строки в таблице сохраняется.
* **Колонка навигации `Navigate` (`Переход`) в `CuePointsInspector`:**
  * Рядом с кнопкой `@ Playhead` (привязка тайминга кью-поинта к текущему курсору) добавлена компактная колонка `Navigate` с двумя кнопками:
    * **`Seek` (`Перейти`)** — перемещает плейхед точно в тайминг выбранного кью-поинта.
    * **`Show Cue` (`Показать`)** — показывает целевое триггер-кью в плейлисте. Кнопка автоматически становится неактивной (`disabled`) с поясняющим tooltip, если действие не использует целевое кью, цель не выбрана или удалена из плейлиста.
  * Пункт **`Show Target Cue in Playlist` (`Показать целевое кью в плейлисте`)** также продублирован в контекстном меню ПКМ по строке кью-поинта.
* **Мягкая подсветка целевого кью в плейлисте без потери инспектора (`MainComponent.{h,cpp}`, `PlaylistComponent.{h,cpp}`, `Translations.cpp`):**
  * Кнопка `Show Cue` плавно скроллит плейлист к целевому кью и временно подсвечивает его строку акцентной cyan-рамкой (`#00d2ff`, ~1.8 с, плавное затухание), **не меняя текущее выделение** и **не закрывая инспектор текущего аудиотрека**.
  * Если целевое кью находится внутри свёрнутой группы (`Group`), группа автоматически раскрывается, а выделение остаётся на текущем аудиотреке.

### [EN] Cue Points & Markers Inspectors: Explicit Seek + "Show Cue" Reveal in Playlist
* **No Accidental Playhead Jumps on Row Selection (`CuePointsInspector.{h,cpp}`, `MarkersInspector.h`):**
  * Clicking or selecting rows (and editing/Undo/Redo) in `Cue Points` and `Markers` tables no longer auto-seeks the audio playhead; seeking now happens only via explicit `Seek` / `Prev` / `Next` controls or context menu actions.
  * Preserved selected row in `CuePointsInspector` when live playback/seek updates `isTriggered` flags on the currently inspected cue.
* **Compact `Navigate` Column in `CuePointsInspector`:**
  * Kept `@ Playhead` (snaps cue point time to current playhead) and added a `Navigate` column beside it with two compact buttons: **`Seek`** (moves playhead to cue point timing) and **`Show Cue`** (reveals the target trigger cue in the playlist, auto-disabled with explanatory tooltips when action has no target, target is empty, or target cue is missing).
  * Added **`Show Target Cue in Playlist`** to the row right-click context menu.
* **Non-Destructive Playlist Reveal & Cyan Highlight (`MainComponent.{h,cpp}`, `PlaylistComponent.{h,cpp}`, `Translations.cpp`):**
  * Clicking `Show Cue` automatically expands any collapsed parent group, smoothly centers the target cue in the playlist, and flashes a ~1.8s fading cyan (`#00d2ff`) highlight without changing playlist selection or switching the Inspector away from the current audio track.

---

## [Version 1.4.62] [Owl] — 2026-12-26

### [RU] Control Cue: новый экшн «Set Toggle State» (управление состояниями ON / OFF / Flip)
* **Централизованное управление Toggle-кью из `Control Cue` (`ShowEnums.h`, `CueData.h`, `LogicEngine.{h,cpp}`):**
  * В список действий `Control Cue` добавлен экшн **`Set Toggle State`**, поддерживающий все 4 типа кью с состояниями Toggle: **OSC** (`Toggle` и `Fade + Toggle`), **MIDI** (`Toggle` и `Fade + Toggle`), **RCP** (`Toggle` и `Fade + Toggle`) и **Macros** (`ToggleSameKey`, `ToggleTwoKeys`, `ToggleHoldKey`).
  * **Три целевых состояния (`State`):** **`ON`**, **`OFF`** и **`Flip (ON / OFF)`** (инверсия текущего состояния).
  * **Два режима применения (`Apply`):**
    * **`Set & Execute`** — идемпотентно переводит целевые кью в нужное состояние и сразу отправляет команды (с учётом `delayMs` и плавного `Fade` для `Fade + Toggle` кью), пропуская кью, которые уже находятся в целевом состоянии (безопасно для `Macros ToggleSameKey`). Запуск идёт напрямую, не дёргая чужие `Pre-Wait` и `On Start / On End` — курсор плейлиста остаётся строго под контролем самого `Control Cue`.
    * **`State Only (Silent)`** — отменяет активные фейды и отложенные команды для выбранных кью и тихо переводит их внутренний флаг состояния `ON/OFF` без отправки пакетов/клавиш (для ресинхронизации состояния или подготовки следующей сцены).
  * **Режимы выбора целей (`Mode`) и фильтрация (`TargetSelectorCallout.h`, `MainComponent.{h,cpp}`, `MainComponent_UI.cpp`):**
    * Добавлен третий режим выбора целей **`All Toggle Cues`** (динамически воздействует на все Toggle-кью в шоу).
    * В окне `Select Targets...` при выбранном `Set Toggle State` отображаются только Toggle-кью с цветными бейджами типа (`OSC`/`MIDI`/`RCP`/`MACRO`) и живого состояния (`ON`/`OFF`), а кнопка быстрого выбора заменена на **`All Toggles`**.
  * **Визуализация, сериализация и SyncLink (`PlaylistComponent.cpp`, `ProjectManager.cpp`, `MainComponent_Logic.cpp`):**
    * В плейлисте добавлена собственная векторная иконка тумблера, акцентный цвет, бейджи `TOGGLE ON / OFF / FLIP [(SILENT)]` и `-> ALL TOGGLES`, а также входящие бейджи на целевых кью.
    * Поля `controlToggleState` и `controlToggleExecMode` сохраняются в `.ptsh` XML, копируются через буфер обмена и учитываются в `SyncLink` (на `Passive Standby` состояния обновляются тихо без внешней отправки, чтобы при failover все флаги совпадали с мастером).
  * **Отладочная консоль (`DebugConsoleCommands.cpp`, `docs/Debug_Console_Guide_RU.md`):**
    * Добавлена команда **`toggle`**: `toggle list` (`ReadOnly` — список всех Toggle-кью, их типов, режимов и живого состояния `ON/OFF/FADING`) и `toggle set <q#|all> <on|off|flip> [--silent]` (`Active`, защищена `FedorWall`).

### [EN] Control Cue: New "Set Toggle State" Action (ON / OFF / Flip + Silent Mode)
* **Centralized Toggle Control from `Control Cue` (`ShowEnums.h`, `CueData.h`, `LogicEngine.{h,cpp}`):**
  * Added **`Set Toggle State`** action to `Control Cue`, supporting all 4 toggle-capable cue types: **OSC** (`Toggle` & `Fade + Toggle`), **MIDI** (`Toggle` & `Fade + Toggle`), **RCP** (`Toggle` & `Fade + Toggle`), and **Macros** (`ToggleSameKey`, `ToggleTwoKeys`, `ToggleHoldKey`).
  * **Three Target States (`State`):** **`ON`**, **`OFF`**, and **`Flip (ON / OFF)`**.
  * **Two Execution Modes (`Apply`):**
    * **`Set & Execute`** — idempotently switches target cues to the desired state and dispatches their toggle payload / smooth fade (preserving `delayMs`), skipping cues already in the target state (safe for `Macros ToggleSameKey`) and executing directly without firing targets' `Pre-Wait` or `On Start`/`On End` playlist jumps.
    * **`State Only (Silent)`** — cancels active fades/pending commands and silently flips the internal `ON/OFF` flag and UI indicators without sending any external packets or keystrokes.
  * **Target Modes, Filtered Picker, Playlist Badges, Serialization & SyncLink (`TargetSelectorCallout.h`, `PlaylistComponent.cpp`, `ProjectManager.cpp`):**
    * Added **`All Toggle Cues`** target mode, filtered `Select Targets...` list with type + live `ON/OFF` pills and **`All Toggles`** quick-select button, custom toggle-switch playlist icon/badges, full `.ptsh` XML + clipboard persistence, and silent `Passive Standby` state mirroring in SyncLink.
  * **Debug Console (`DebugConsoleCommands.cpp`):**
    * Added `toggle list` (`ReadOnly`) and `toggle set <q#|all> <on|off|flip> [--silent]` (`Active`, FedorWall-protected).

---

## [Version 1.4.61] [Owl] — 2026-12-25

### [RU] PTs Remote для Android (.APK) + автообнаружение по Wi-Fi (UDP Discovery)
* **Собственное Android-приложение `PTs Remote 1.0.0.apk` (`AndroidRemote/`):**
  * **Хаб сохранённых устройств (`MainActivity`):** хранение списка компьютеров PTs (`Имя`, `IP`, `Порт`, роль `Оператор` или `Монитор RO`, опциональный `PIN`), параллельная живая проверка статуса `ONLINE` / `OFFLINE` и текущего активного кью на каждом ПК.
  * **Встроенный QR-сканер:** считывает QR-код прямо из окна `QR-Remote` в PTs, автоматически распознаёт `IP`, `порт` и роль (`/` Оператор или `/monitor` Монитор).
  * **Автообнаружение в Wi-Fi (`Found in Wi-Fi`):** находит все запущенные копии PTs в локальной сети по UDP (`48080`) без ручного ввода IP и позволяет подключиться или сохранить ПК в 1 тап.
  * **Быстрое переключение между ПК (`RemoteActivity`):** тонкая нативная верхняя панель `38dp` (`◄ Хаб` | `Имя ПК ▾` — переключение между сохранёнными компьютерами в 1 тап | `⟳` обновление) поверх полноэкранного `WebRemote 2.0`, защита от засыпания экрана (`KEEP_SCREEN_ON`), двойное нажатие «Назад» для защиты от случайного выхода во время спектакля и автоматическая подстановка сохранённого `PIN` через `window.PTsAndroid.getPin()`.
* **Маяк автообнаружения PTs и мост PIN (`WebRemoteServer.{h,cpp}`, `MainComponent_UI.cpp`, `DebugConsoleCommands.cpp`):**
  * В `WebRemoteServer` добавлен лёгкий фоновый **UDP LAN Discovery Beacon** на порту `48080`: транслирует анонс раз в 2 секунды и мгновенно отвечает на запросы `PTs_DISCOVER` JSON-метаданными (`host`, `show`, `version`, `port`, `pin`, `readOnly`, `syncRole`).
  * Встроенный JS WebRemote теперь автоматически читает `window.PTsAndroid.getPin()` при запуске внутри приложения `PTs Remote` — без вспышки окна ввода PIN и без передачи PIN в URL.
  * Команда терминала `web status` теперь дополнительно показывает статус `UDP Discovery` (`:48080`).

### [EN] PTs Remote Android Companion (.APK) + LAN Auto-Discovery (UDP 48080)
* **Dedicated Android Companion App `PTs Remote 1.0.0.apk` (`AndroidRemote/`):**
  * **Saved Device Hub (`MainActivity`):** Stores multiple PTs computers (`Name`, `IP`, `Port`, `Operator` / `Monitor RO` role, optional `PIN`) with parallel live `ONLINE`/`OFFLINE` polling and active cue previews.
  * **Built-in QR Scanner & LAN Auto-Discovery:** Scans PTs `QR-Remote` codes directly and discovers running PTs instances on Wi-Fi automatically via UDP port `48080`.
  * **1-Tap PC Switcher & Live Show Safeguards (`RemoteActivity`):** Slim `38dp` native switcher bar above full-screen `WebRemote 2.0`, `KEEP_SCREEN_ON`, double-press Back confirmation, and zero-flash auto-PIN login via `window.PTsAndroid.getPin()`.
* **PTs UDP Discovery Beacon & Diagnostics (`WebRemoteServer.{h,cpp}`, `MainComponent_UI.cpp`, `DebugConsoleCommands.cpp`):**
  * Added a lightweight UDP `48080` discovery beacon & `PTs_DISCOVER` responder inside `WebRemoteServer`, reporting host/show/port/PIN metadata to LAN clients; surfaced UDP Discovery status in Debug Console `web status`.

---

## [Version 1.4.60] [Owl] — 2026-12-25

### [RU] WebRemote 2.0: плавная синхронизация слайдера громкости без рывков
* **Устранены рывки при перетаскивании `Master Volume` (`WebRemoteServer.cpp`, `MainComponent_UI.cpp`):**
  * Заменён `40ms` debounce (который сбрасывал отправку на каждом движении пальца, пока палец не остановится) на **последовательный coalescing-насос с нулевой задержкой старта** — первый сдвиг уходит мгновенно (`0 мс`), а пока пакет летит по сети, сохраняется самое свежее положение ползунка и отправляется сразу по ответу сервера (плавные ~30–60 Гц без очереди запросов и без потерь финального значения).
  * Возвращён мелкий шаг ползунка **`0.1 dB`** (вместо `0.5 dB`) и добавлено окно защиты от отката (`500 мс` после отпускания пальца + поддержка `touchstart/touchend` для iOS/Android), чтобы опрос `/api/status` не дёргал бегунок назад.
  * Убраны лишние дисковые записи в лог и повторные вызовы `markUnsaved()` на каждый тик движения ползунка на стороне ПК (логирование громкости ограничено до 1 записи / 1.5 с), а при открытой шторке `VOL / SEL` обратная синхронизация ПК -> телефон ускорена до **`10 Гц` (`100 мс`)**.

### [EN] WebRemote 2.0: Silky-Smooth Real-Time Master Volume Sync
* **Eliminated Volume Slider Stutter (`WebRemoteServer.cpp`, `MainComponent_UI.cpp`):**
  * Replaced the `40 ms` trailing debounce (which starved updates while dragging continuously) with a **zero-latency sequential coalescing pump** so the first movement fires immediately and the latest position flushes as soon as each LAN request completes, with `0.1 dB` slider resolution and a `500 ms` post-release anti-snapback guard (`pointer` + `touch` events).
  * Eliminated per-tick disk log spam and redundant `markUnsaved()` refreshes on the PC Message Thread during drags (throttled volume logging to 1.5s) and increased PC -> client status polling to `100 ms` (`10 Hz`) while the `VOL / SEL` drawer is open.

---

## [Version 1.4.59] [Owl] — 2026-12-25

### [RU] WebRemote 2.0: единый экран «Шоу + Плейлист» с закреплённым транспортом и мгновенный тап
* **Единый главный экран Оператора (`WebRemoteServer.cpp`):**
  * Вкладки «Шоу» и «Плейлист» объединены в один экран: сверху — компактная полоса активных кью с прогресс-барами `Track-Box` и обратным отсчётом `-5.0s`, в центре (~70% высоты) — скроллируемый плейлист с поиском и мгновенным выбором кью тапом, внизу — закреплённый транспорт-док прямо под большим пальцем.
  * В режиме Оператора теперь 3 логичные вкладки: **`Шоу`**, **`Карт`**, **`Монитор`** (в режиме Монитор `/monitor` — 2 вкладки: **`Монитор`** и **`Плейлист`** без кнопок управления).
* **Мгновенный транспорт и компактный док `VOL / SEL` (`WebRemoteServer.cpp`):**
  * Убрано удержание (`hold`) со всех кнопок транспорта: **`GO`**, **`STOP ALL`**, **`PAUSE`** и **`FADE ALL`** срабатывают мгновенно по одному касанию (оставлен только лёгкий анти-дребезг `250 мс` на `GO`).
  * В строку рядом с `GO` добавлена кнопка **`VOL / SEL`** с отображением текущих дБ, которая в один тап раскрывает выдвижную шторку с ползунком `Master Volume` (+ замок) и кнопками `STOP SEL / PAUSE SEL / FADE SEL`.

### [EN] WebRemote 2.0: Unified Show+Playlist Operator Screen & Instant Single-Tap Transport
* **Unified Operator Screen (`WebRemoteServer.cpp`):**
  * Merged `Show` and `Playlist` into a single thumb-friendly Operator screen: compact multi-cue active strip at top, scrollable searchable playlist in the middle (~70% height, optimistic tap selection), and a sticky bottom transport dock. Operator now has 3 clean tabs (`Show`, `Cart`, `Monitor`).
* **Instant Single-Tap Transport & Expandable `VOL / SEL` Drawer (`WebRemoteServer.cpp`):**
  * Removed hold-to-confirm from all transport buttons (`GO`, `STOP ALL`, `PAUSE`, `FADE ALL` fire immediately on tap; `250 ms` anti-double-tap kept on `GO`).
  * Added a `VOL / SEL` drawer toggle beside `GO` showing live dB and expanding `Master Volume` (with swipe-lock) + `STOP SEL / PAUSE SEL / FADE SEL` on demand.

---

## [Version 1.4.58] [Owl] — 2026-12-25

### [RU] WebRemote 2.0: две роли (`Оператор` / `Монитор`), защита PIN, Карт-машина в браузере и честный HTTP-движок
* **Две роли доступа и защита живого показа (`WebRemoteServer.{h,cpp}`, `Dialogs.h`, `ProjectManager.cpp`):**
  * **`/monitor` (Монитор, Read-Only):** открывается мгновенно без пароля для светорежиссёра и помрежа — показывает живые кью, крупный обратный отсчёт `-5.0s`, прогресс, заметки текущего и следующего кью, плейлист и секундомер; все управляющие `POST`-эндпоинты физически отклоняются сервером (`403`).
  * **`/` (Оператор):** защищён опциональным **PIN-кодом** (задаётся в `Global Settings` -> `General` рядом с тумблером `Web Remote` и портом, сохраняется в `settings.xml`). При `SyncLink Standby` сервер автоматически переводится в Read-Only (`423`), а при `F-WALL` управление воспроизведением с Оператора остаётся доступным (как GO/OSC).
* **Полностью переработанный мобильный/планшетный Dark Studio UI (100% офлайн, 4 вкладки):**
  * **Show:** мульти-плейбек (карточки всех одновременно играющих/фейдящихся/на паузе/Pre-Wait кью с `Track-Box` прогрессом и `-5.0s`), `Up Next`, системные часы + секундомер, крупная кнопка `GO` с анти-дребезгом `300 мс`, **Hold-to-confirm (`0.6 с`)** с визуальной полосой удержания для `STOP ALL` и `FADE ALL`, кнопки `STOP/PAUSE/FADE SEL`, двусторонне синхронизированный `Master Volume` с кнопкой замка от случайного свайпа.
  * **Playlist:** безопасный DOM-рендер без `innerHTML` (защита от XSS и поломок на спецсимволах), инкрементальное обновление строк без сброса скролла, бейджи типов, группы, комментарии, поиск и живой прогресс.
  * **Cart Machine:** живая сетка пэдов Карт-машины с цветами, прогрессом, пуском по политике `Repeat` и отдельной мини-кнопкой стопа на играющих пэдах (`POST /api/cart/trigger`, `/api/cart/stop`).
  * **Notes / Monitor View:** крупный высококонтрастный экран для светаря и помрежа (огромный таймер, янтарная подсветка `< 5 с`, заметки текущего и следующего кью).
  * **Театральная полировка:** авто-язык `RU / EN` из настроек PTs, кнопка **Wake Lock** («Не гасить экран»), мягкий реконнект (`Reconnecting...` при кратком лаге Wi-Fi, красный оверлей только после 3+ с обрыва).
* **Надёжность бэкенда и Zero-Idle CPU (`WebRemoteServer.cpp`, `MainComponent_UI.cpp`):**
  * Синхронный `bind_to_port()` до запуска фонового потока (`listen_after_bind()`) — если порт занят, `isRunning()` честно возвращает `false` и пишет `WEB_ERR` с причиной.
  * **Zero-Idle на ПК:** `refreshWebStatusCache()` не пересобирает JSON на Message Thread, если ни один клиент не опрашивал `/api/status` за последние 10 секунд.
  * Полная валидация числовых параметров (`try/catch`, `std::isfinite`, ограничение громкости `[-60..+6 dB]`), таймауты сокета `3 с`, `Cache-Control: no-store` и `UTF-8`.
* **Окно `QR-Remote` и отладочная консоль (`QrRemoteComponent.h`, `DebugConsoleCommands.cpp`, `docs/Debug_Console_Guide_RU.md`):**
  * В `QR-Remote` добавлен переключатель **`QR Оператора` / `QR Монитора (Только просмотр)`**, статус защиты PIN, отображение ошибки bind и живой счётчик подключённых клиентов.
  * В Debug Console добавлена команда **`web`** (`web status`, `web clients`, `web start [port]`, `web stop`, `web pin <code|off>`) + расширенная телеметрия в `status` и `diag dump`.

### [EN] WebRemote 2.0: Dual-Role (`Operator` / `Monitor`), PIN Auth, Live Cart Machine, and Hardened HTTP Engine
* **Dual Access Roles & Live-Show Safety (`WebRemoteServer.{h,cpp}`, `Dialogs.h`, `ProjectManager.cpp`):**
  * **`/monitor` (Read-Only Monitor):** instant zero-password view for lighting & stage managers; server rejects control requests (`403`).
  * **`/` (Operator):** optional PIN protection configured in `Global Settings` (alongside Enable toggle and TCP Port, persisted in `settings.xml`); auto-locks to Read-Only (`423`) under `SyncLink Standby` while allowing show playback under `F-WALL`.
* **Redesigned 100%-Offline Dark Studio 4-Tab Web UI:**
  * **Show** (multi-cue active playback cards with Track-Box & `-5s` countdown, Up Next, Clock + Stopwatch, 300ms debounced `GO`, 0.6s hold-to-confirm `STOP ALL`/`FADE ALL`, Selected Cue controls, two-way synced `Master Volume` with swipe-lock), **Playlist** (XSS-safe incremental DOM diffing, types, groups, search, comments), **Cart Machine** (live pad grid with trigger/stop & progress), and **Notes / Monitor View** (high-contrast large countdown + current/next cue notes). Auto `RU/EN` sync, Screen Wake Lock, and soft Wi-Fi reconnect banner.
* **Backend Hardening & Zero-Idle CPU (`WebRemoteServer.cpp`, `MainComponent_UI.cpp`):**
  * Synchronous `bind_to_port()` before `listen_after_bind()` for truthful `isRunning()` and bind error reporting; Zero-Idle snapshot skipping when no clients polled in 10s; safe numeric validation (`try/catch`, `std::isfinite`, clamped volume), `no-store` headers, and UTF-8 responses.
* **`QR-Remote` & Debug Console (`QrRemoteComponent.h`, `DebugConsoleCommands.cpp`):**
  * Added `Operator QR` / `Monitor QR (Read-Only)` switcher, PIN badge, and live client counter in `QR-Remote`, plus `web status | clients | start [port] | stop | pin <code|off>` commands and enriched `status`/`diag dump` telemetry.

---

## [Version 1.4.57] [Owl] — 2026-12-25

### [RU] Критический фикс зависания и вылета при возврате в Хаб / закрытии проекта с `Macros`-кью и OSC
* **Устранён use-after-free в `MacrosCueInspector` при выходе в Хаб и смене проекта (`MacrosCueInspector.h`, `ProjectManager.cpp`, `MainComponent.cpp`):**
  * Ранее в `ProjectManager::startReturnToHubSequence()`, шаге 3 `HubReturnSequence` (перед `playlist.clear()`), а также при загрузке нового проекта и импорте MultiPlay сбрасывались все инспекторы, кроме `macrosInspector`. После `playlist.clear()` инспектор `macrosInspector` сохранял висячий указатель `currentCue` на уже удалённое `Macros`-кью, а при перерисовке, тике таймера, потере фокуса или вызове `~MainComponent()` (`inspectorTabs.clearTabs()` / `setTargetCue(nullptr)`) происходило обращение к освобождённой памяти и вылет.
  * Добавлен безопасный метод `MacrosCueInspector::detachForShutdown()`, который сначала обнуляет `currentCue` и `textDirty` (исключая `commitPendingTextEdits()` по удалённому кью), останавливает таймер, закрывает `MacroChildExplorerWindow` и снимает низкоуровневые хуки. Вызывается во всех 5 точках сброса шоу и в начале `~MainComponent()`.
* **Устранён use-after-free и 10-секундное зависание при закрытии OSC-входов (`LogicEngine.cpp`):**
  * В `LogicEngine::shutdownOscSocketsForExit()`, `restartOscListener()` и `~LogicEngine()` ранее `slot->socket.reset()` удалял `DatagramSocket` **до** остановки фонового потока `juce::OSCReceiver` (`receiver->disconnect()`), который хранит невладеющий указатель на этот сокет. Теперь порядок строго безопасный: `removeListener()` -> `socket->shutdown()` (мгновенно будит `read/waitUntilReady`) -> `receiver->disconnect()` + `receiver.reset()` -> `socket.reset()`.
* **Усилена защита деструктора `MainComponent` и асинхронных коллбэков (`MainComponent.h`, `MainComponent.cpp`, `ProjectManager.cpp`, `MacroEngine.h`):**
  * В `~MainComponent()` и `startReturnToHubSequence()` подавляются анимации и коллбэк фокуса `inspectorTabs` до `clearTabs()`, а также отменяются все активные анимации `ComponentAnimator`.
  * Цикл закрытия модальных окон в `startReturnToHubSequence()` ограничен защитным счётчиком и проверкой прогресса; в шаге 4 `HubReturnSequence` виртуальные аудиоустройства и `onDeviceLost` корректно отключаются под `AudioCallbackLock`.
  * Асинхронные коллбэки `MacroEngine::KeyCaptureSession` / `WindowPickSession` защищены `alive`-токеном, а `checkCrashRecovery` в `MainComponent` переведён на `SafePointer<MainComponent>`.

### [EN] Critical Hang & Crash Fix on Return to Hub / Project Teardown with `Macros` Cues & OSC
* **Fixed `MacrosCueInspector` Use-After-Free on Hub Return & Project Reset (`MacrosCueInspector.h`, `ProjectManager.cpp`, `MainComponent.cpp`):**
  * `macrosInspector` was omitted from all 5 inspector-reset sites in `ProjectManager.cpp` (including `startReturnToHubSequence()` and `HubReturnSequence` Step 3 right before `playlist.clear()`), leaving `currentCue` dangling and causing crashes during repaint, status timer, focus-loss, or `~MainComponent()`.
  * Added `MacrosCueInspector::detachForShutdown()` (clears `currentCue`/`textDirty` first without committing edits, stops timer/hooks/child explorer) and wired it into every show-reset site and the top of `~MainComponent()`.
* **Fixed `OSCReceiver` External `DatagramSocket` Use-After-Free & 10s Hang (`LogicEngine.cpp`):**
  * Fixed `shutdownOscSocketsForExit()`, `restartOscListener()`, and `~LogicEngine()` which previously destroyed `slot->socket` before calling `slot->receiver->disconnect()` while `OSCReceiver`'s background thread still held a non-owning pointer to `socket`. Now strictly executes `removeListener -> socket->shutdown -> receiver->disconnect -> receiver.reset -> socket.reset`.
* **Hardened `MainComponent` Teardown & Async Lifetimes (`MainComponent.h`, `MainComponent.cpp`, `ProjectManager.cpp`, `MacroEngine.h`):**
  * Suppressed `AnimatedTabbedComponent` animations and `onTabChangedCallback` before `inspectorTabs.clearTabs()`, bounded the modal-exit loop in `startReturnToHubSequence()`, safely detached virtual outputs in Hub Return Step 4, guarded `KeyCaptureSession`/`WindowPickSession` async callbacks with an `alive` token, and switched startup `checkCrashRecovery` `callAsync` to `SafePointer<MainComponent>`.

---

## [Version 1.4.56] [Owl] — 2026-12-25

### [RU] Полировка плейлиста, перенос обратного отсчёта в `Status & Triggers`, версии кью в `[IP]` и верстка вкладки `Triggers`
* **Плейлист — единый левый отступ названий кью (`PlaylistComponent.cpp`):**
  * Всем названиям кью в колонке `Name` добавлен аккуратный левый отступ **`6px`** — шрифт названия больше не прилипает к левой границе рамки прогресса `Track-Box` при старте воспроизведения, а все строки выровнены по единой вертикальной линии.
* **Обратный отсчёт последних 5 секунд (`-X.Xs`) перенесён в `Status & Triggers` (`PlaylistComponent.cpp`):**
  * Бейдж обратного отсчёта (`-4.9s ... -0.1s`) убран из ячейки названия трека и перенесён в колонку **`Status & Triggers`** сразу после статуса `PLAYING` / `FADING IN` / `FADING OUT` (поддерживается для `Audio`, `Playlist` и `Wait` кью).
  * Добавлены недостающие статусные бейджи (`PLAYING` / `FADING OUT` / `PAUSED`) для `Playlist`-кью в колонке `Status & Triggers`.
* **Спокойная и высококонтрастная цветовая схема `Track-Box` на выделенной воспроизводимой кью (`PlaylistComponent.cpp`):**
  * Незаполненный бокс оставшейся продолжительности на выделенной строке теперь рисуется плотным тёмно-графитовым фоном (`#141820`, без просвечивания оранжевого выделения и коричнево-красного оттенка).
  * Полоса прогресса на выделенной (оранжевой) строке переведена на спокойный фирменный студийный сине-бирюзовый градиент (`#0c5e7a -> #00b8e6`), который отлично читается на оранжевом фоне и не создаёт тревожного «красного» ощущения; на невыделенных строках финишный акцент `< 5 с` также смягчён до спокойного тёплого янтарно-кораллового.
* **Файловый менеджер — учёт всех версий кью для бейджа `[IP]` (`MainComponent.cpp`):**
  * При построении карты использования файлов (`onRequestProjectFileUsage`) для каждой `Audio`-кью теперь автоматически учитываются все её версии из `versions/<имя>/` (и плоские `versions/<имя>_vN.*`), а также исходный оригинал в папке проекта / `AudioFiles/`. Все версии получают бейдж **`[IP]`**, тултип со списком кью и переход **`Select in Playlist`**.
* **Инспектор `Triggers` — фикс наслоения `OSC OFF` в режиме `Macros Toggle` (`MainComponent_UI.cpp`, `MainComponent.cpp`):**
  * Уплотнена правая колонка триггеров (`Hotkey`, `Repeat`, `Loop`, `MIDI Trig`, `OSC Trig`, `OSC OFF`: шаг `25px`, высота `22px`) и горизонтальный разделитель сдвинут на `y = 159` — поле `OSC OFF` больше не пересекает линию разделителя.

### [EN] Playlist Track-Box Polish, Countdown in `Status & Triggers`, Cue Versions in `[IP]`, and `Triggers` Tab Layout Fix
* **Playlist Cue Name Left Padding (`PlaylistComponent.cpp`):**
  * Added a uniform **`6px`** left margin to all cue names in the `Name` column so text stays neatly aligned across rows and never touches the left border of the active playback Track-Box.
* **Moved `< 5s` Countdown Badge (`-X.Xs`) to `Status & Triggers` (`PlaylistComponent.cpp`):**
  * Relocated the monospaced `-X.Xs` final-5-second countdown pill from the `Name` column to the **`Status & Triggers`** column right beside `PLAYING` / `FADING IN` / `FADING OUT` (now covering `Audio`, `Playlist`, and `Wait` cues, and adding live playback status badges for `Playlist` cues).
* **Calm, High-Contrast Selected Playing Track-Box Palette (`PlaylistComponent.cpp`):**
  * Replaced the translucent Track-Box background on selected rows with high-opacity cool studio slate (`#141820`), eliminating orange-row bleed and reddish-brown tinting on the remaining-duration area.
  * Switched the selected-row playback progress bar to calm, high-contrast studio teal-cyan (`#0c5e7a -> #00b8e6`) and softened the `< 5s` ending accent from harsh alarm red to warm studio amber-coral.
* **File Manager `[IP]` Badge Covers All Cue Versions (`MainComponent.cpp`):**
  * `onRequestProjectFileUsage` now indexes all version files in `versions/<baseStem>/` (plus legacy flat `versions/` files) and matching original files in `<ProjectDir>` / `AudioFiles/` so every version of an in-project cue receives the **`[IP]`** badge, hover tooltip, and `Select in Playlist` action.
* **Fixed `Macros` Toggle `OSC OFF` Divider Overlap in `Triggers` Tab (`MainComponent_UI.cpp`, `MainComponent.cpp`):**
  * Compacted the right triggers column (`25px` pitch, `22px` row height) and adjusted the horizontal divider to `y = 159`, preventing `OSC OFF` controls from overlapping the divider line.

---

## [Version 1.4.55] [Owl] — 2026-12-25

### [RU] Режим `Repeat` и фикс остановок плейлиста, бесшовный старт без скачка и глубокий апгрейд RAM Preload
* **Плейлисты — тумблер `Repeat`, честная «Shuffle-колода» и фикс зависания престейджера (`CueData.h`, `CustomUI.h`, `LogicEngine.{h,cpp}`, `ProjectManager.cpp`):**
  * В инспектор `Playlist Cue` добавлен тумблер **`Повтор` (`Repeat`)**, включённый по умолчанию для новых и уже сохранённых проектов (сохраняется в `.ptsh`, SyncLink и Clipboard).
  * При `Repeat = ON` последовательный список закольцовывается (`последний -> 1-й`, включая плейлист из 1 трека), а в режиме `Shuffle` работает «колода» без повторов треков внутри круга и без повтора на стыке кругов. При `Repeat = OFF` плейлист (в том числе в `Shuffle`) проигрывает каждый трек по разу, останавливается и запускает `On End`.
  * **Устранён критический баг-гонка `PlaylistPrestageWorker`:** если текущий трек доходил до конца (`EOF`), пока фоновый поток ещё готовил следующий трек, ранее `onPlaylistTrackStaged` отбрасывал готовый трек проверкой `!isPlaying()` и плейлист «замирал». Теперь следующий трек гарантированно стартует сразу по готовности.
* **Устранение микрозаикания и задержки старта треков плейлиста (`LogicEngine.cpp`, `ProjectManager.cpp`):**
  * После остановки `Playlist`-кью с `Shuffle = ON` следующий случайный трек заранее подгружается в фоне — повторный запуск с Карт-машины или GO переключает деку за **0 мс** без обращения к диску и без захвата `AudioCallbackLock`.
  * В `loadPlaylistTrack()` убран лишний повторный вызов `routeCueToDevice()` (двойной захват `AudioCallbackLock`) при смене трека внутри уже смаршрутизированного плейлиста.
* **Ревизия и ускорение движка RAM Preload для SSD и медленных HDD `D:` (`LockFreeAudioStream.h`, `WindowsShowHardening.h`, `MediaFoundationAudioFormat.cpp`, `AudioCore.h`, `AudioEngine.{h,cpp}`, `MainComponent*.cpp`, `DebugConsoleCommands.cpp`):**
  * **Экономия памяти ×2 для MP3/M4A/OGG/WMA:** сжатые форматы MediaFoundation теперь хранятся в RAM как **`int16`** (`~10.5 МБ/мин` вместо `~21 МБ/мин` в `float32`), а `float32` сохраняется для честных 24/32-битных WAV/AIFF/FLAC.
  * **Повышенный автобюджет RAM:** до **45%** свободной оперативной памяти (потолок **3.0 ГБ** при гарантированном запасе ОС `>= 1 ГБ`).
  * **Посэмплово-точный стык `4.0s Head RAM -> Disk Streaming` для MP3/M4A:** длина стартовой RAM-головы увеличена с `2.8 с` до **`4.0 с`**, а в `MediaFoundationAudioReader` для позиций до `10 с` неточный `SetCurrentPosition` (дававший скачок 20–50 мс из-за encoder delay в MP3) заменён последовательным декодированием от `0` на фоновом потоке — стык стал **100% бесшовным**.
  * **Инкрементальная авто-догрузка:** кэш больше не передекодируется с нуля при добавлении одного файла и теперь автоматически запускается после **Drag & Drop**, **`+ Audio`**, **`Replace File...`**, **`Switch Version`** и изменения **`Start Time`** (в слайдере и на волноформе). Холодный старт без RAM-головы ждёт до `35 мс` вместо `12 мс`.
  * **Диагностика `audio cache` в отладочной консоли:** теперь выводит статус воркера, использованную RAM против бюджета, а также разбивку по шоу — сколько Audio-кью и треков Playlist находятся в **`Full RAM`**, **`Head+Stream`** и **`Disk-Only`** (с перечислением незагруженных кью).

### [EN] Playlist `Repeat` & Stall Fix, Zero-Stutter Playlist Launches, and Major RAM Preload Engine Overhaul
* **Playlist `Repeat` Toggle, True Shuffle Deck & Prestage EOF Deadlock Fix (`CueData.h`, `CustomUI.h`, `LogicEngine.{h,cpp}`, `ProjectManager.cpp`):**
  * Added **`Repeat`** toggle to `PlaylistInspector` (default ON for both new and legacy `.ptsh` files, persisted in XML/SyncLink/Clipboard).
  * `Repeat = ON` loops sequential playlists (including 1-track playlists) and runs a no-repeat shuffle deck across rounds; `Repeat = OFF` plays every track once without repeats (even in Shuffle) then stops and triggers `On End`.
  * Fixed the `PlaylistPrestageWorker` EOF race where a track reaching `streamFinished` while background staging was in flight caused `onPlaylistTrackStaged()` to discard the staged track and stall the playlist indefinitely.
* **Eliminated Playlist Launch Stutter (`LogicEngine.cpp`, `ProjectManager.cpp`):**
  * Added background pre-rolling of the next random start track immediately after Stop when `Shuffle = ON`, making subsequent Cart Machine / GO launches instantaneous (`0 ms`, zero disk I/O, zero `AudioCallbackLock`).
  * Avoided redundant `routeCueToDevice()` (`AudioCallbackLock`) calls inside `loadPlaylistTrack()` when swapping tracks on an already-routed Playlist cue.
* **RAM Preload & Slow-Disk Overhaul (`LockFreeAudioStream.h`, `WindowsShowHardening.h`, `MediaFoundationAudioFormat.cpp`, `AudioCore.h`, `AudioEngine.{h,cpp}`, `MainComponent*.cpp`, `DebugConsoleCommands.cpp`):**
  * **2× MP3/M4A/WMA RAM Capacity:** compressed MediaFoundation formats now store in RAM as `int16` (`~10.5 MB/min` vs `~21 MB/min`), while true 24/32-bit lossless WAV/AIFF/FLAC remain `float32`.
  * **Higher Safe RAM Budget:** up to **45%** of available RAM (ceiling **3.0 GB**, keeping `>= 1 GB` OS headroom).
  * **Sample-Exact MP3 `4.0s Head -> Streaming` Handoff:** increased start heads from `2.8 s` to **`4.0 s`** and replaced imprecise MP3 `SetCurrentPosition` (which caused 20–50 ms glitches at the head-to-stream boundary) with sample-exact sequential background decode from sample `0` for offsets `<= 10 s`.
  * **Incremental Auto-Preload:** preserves existing RAM cache entries and automatically preloads newly added/replaced/version-switched/start-trimmed cues across Drag & Drop, `+ Audio`, `Replace File`, `Switch Version`, and `Start Time` edits; cold-start wait extended to `35 ms`.
  * **Enhanced Console `audio cache`:** reports preload worker state, RAM usage vs budget, and exact `Full RAM | Head+Stream | Disk-Only` coverage counts for Audio cues and Playlist pools.

---

## [Version 1.4.54] [Owl] — 2026-12-24

### [RU] Микробейдж `[IP]` в Файловом менеджере и отдельная длительность ручного фейда (`Manual Fade`) для кью
* **Файловый менеджер — индикатор использования файла в проекте (`StudioFileBrowser.h`, `FileManagerComponent.h`, `MainComponent.cpp`, `ProjectManager.cpp`):**
  * Файлы, задействованные в `Audio`-кью или треках `Playlist`-кью текущего шоу, теперь помечаются аккуратным зелёным микробейджем **`[IP]`** (или **`[IP×N]`**, если файл используется в нескольких кью) справа перед размером файла.
  * При наведении курсора отображается тултип со списком ID и имён кьюшек (`В проекте: A3 (Фон), A12 (Финал)`).
  * В контекстном меню ПКМ по файлу с бейджем добавлен пункт **«Найти в плейлисте»** (мгновенно выделяет кью и раскрывает свёрнутую группу, либо открывает подменю со списком всех кью, использующих этот файл).
  * Кэш использования обновляется автоматически при загрузке проекта, правках плейлиста, Undo/Redo и переносе файлов.
* **Отдельная длительность ручного фейда кью — `Manual Fade` (`CueData.h`, `MainComponent.{h,cpp}`, `MainComponent_Logic.cpp`, `MainComponent_UI.cpp`, `LogicEngine.cpp`, `ProjectManager.cpp`, `Dialogs.h`, `DebugConsoleCommands.cpp`):**
  * Автоматический фейдаут в конце трека (`Fade Out` на волноформе) и ручной фейд кью теперь полностью разделены.
  * В **Audio Inspector** (Зона 2, прямо под `Fade In` и `Fade Out`) добавлен слайдер **`Ручн. фейд`** (`Man. Fade:`, `0.0..60.0 s`, мультивыбор + Undo/Redo, активен и для `Audio`, и для `Playlist`-кью).
  * В положении **`0.0 s`** отображается **`Мастер`** (`Master`) — кью наследует текущую длительность верхнего слайдера `Master Fade`; при значениях `> 0.0 s` используется индивидуальная длительность ручного фейда кью. Кривая общая с `Fade Out`.
  * Используется всеми ручными фейдами кью: хоткей **Fade Selected (`F`)**, OSC `/selected/fade` и `/cue/{X}/fade`, **Repeat Action = FadeOut** (в том числе в Карт-машине), SyncLink и команды консоли `cue fade` / `fade`. **Master Fade All (`]`)** по-прежнему работает от общего `Master Fade`.
  * В **`Global Settings -> Cue Defaults`** добавлен слайдер **`Ручн. фейд по умолч.`** (`Default Manual Fade:`, по умолчанию `3.0 s`, с поддержкой `0 = Master` и сохранением в `.ptsettings`).
  * **Полная обратная совместимость:** при открытии старых `.ptsh` без атрибута `manualFade` значение автоматически мигрируется из `fadeOut` (если `> 0`) или `3.0 s`, чтобы уже собранные спектакли сохранили прежнее поведение.
  * В отладочной консоли команда `cue info` теперь выводит `ManFade`.

### [EN] File Manager `[IP]` In-Project Badge & Dedicated Per-Cue `Manual Fade` Duration
* **File Manager — In-Project `[IP]` Indicator (`StudioFileBrowser.h`, `FileManagerComponent.h`, `MainComponent.cpp`, `ProjectManager.cpp`):**
  * Files referenced by any `Audio` cue or `Playlist` cue track in the active show now display a compact emerald **`[IP]`** (or **`[IP×N]`** when used by multiple cues) pill badge right before the file size.
  * Hovering shows a tooltip listing the cue IDs/names (`In project: A3 (Intro), A12 (Finale)`), and right-clicking adds a **Select in Playlist** item (or submenu when used in multiple cues) that auto-expands collapsed groups and jumps straight to the cue.
* **Dedicated Per-Cue `Manual Fade` Duration (`CueData.h`, `MainComponent.{h,cpp}`, `MainComponent_Logic.cpp`, `MainComponent_UI.cpp`, `LogicEngine.cpp`, `ProjectManager.cpp`, `Dialogs.h`, `DebugConsoleCommands.cpp`):**
  * Decoupled manual cue fading from end-of-track auto `Fade Out`.
  * Added **`Man. Fade`** (`0.0..60.0 s`, multi-edit + Undo, enabled for both Audio & Playlist cues) directly below `Fade In` / `Fade Out` in Audio Inspector Zone 2. Setting **`0.0 s` (`Master`)** dynamically follows the top `Master Fade` slider; any value `> 0.0 s` sets a per-cue manual fade duration sharing the cue's `Fade Out` curve.
  * Wired into **Fade Selected (`F`)**, OSC `/selected/fade` & `/cue/{X}/fade`, **Repeat Action = FadeOut** (including Cart Machine), SyncLink, and Debug Console `cue fade` / `fade` (`cue info` now reports `ManFade`).
  * Added **`Default Manual Fade`** to `Global Settings -> Cue Defaults` (persisted in `.ptsettings`, default `3.0 s`) and seamless migration for legacy `.ptsh` files (`fadeOut > 0 ? fadeOut : 3.0 s`).

---

## [Version 1.4.53] [Owl] — 2026-12-24

### [RU] Устранение Underrun после паузы, умная автонумерация с защитой кастомных ID, автоимпорт медиа в `AudioFiles/` и трек-бокс прогресса в плейлисте
* **Исправление микробага `Pause -> Cue Stream Underrun` (`AudioCore.h`):**
  * В `CueTransportSource::start()` и `beginBackgroundPrime()` добавлена проверка покрытия целевой позиции уже прогретым FIFO-буфером (`ringCoversDesired`): при снятии с паузы (`Pause -> Resume`) прогретый стриминговый буфер больше не сбрасывается лишним `requestSeek()`, что полностью убирает однократный `Cue Stream Underrun` при возобновлении трека.
  * Добавлен короткий догрев (до 12 мс) только при реальном новом seek без RAM-головы и защита счётчика `underrunCount` от ложных срабатываний на границе остановки/паузы.
* **Умная автонумерация (`Auto-Renumber`) с запросом по кастомным ID (`MainComponent.h`, `MainComponent_Logic.cpp`):**
  * Перед перенумерацией PTs сканирует целевые кью и находит пользовательские ID (нестандартные, вроде `2A`, `5A`, `INTRO`, `ACT2`).
  * Если кастомные ID найдены, появляется диалог со списком найденных ID и выбором: **«Оставить кастомные ID»** (перенумерует только стандартные и пустые кью без конфликтов), **«Переименовать все»** или **«Отмена»**.
  * Ремаппинг ссылок (`On Start`, `On End`, `CuePoints`, `Control`, `Cart Machine`, `Sidechain`) сделан регистронезависимым (`toUpperCase()`), поэтому все внутренние привязки сохраняются при любом выборе.
* **Автоматический импорт внешних медиафайлов в `<ПапкаПроекта>/AudioFiles/` (`ShowEnums.h`, `MainComponent.{h,cpp}`, `MainComponent_Logic.cpp`, `MainComponent_UI.cpp`, `CustomUI.h`, `Dialogs.h`, `ProjectManager.cpp`):**
  * В `Global Settings -> General` добавлена настройка **«Импорт внешних медиа»** (`Ask Every Time` / `Copy to AudioFiles/` / `Move to AudioFiles/` / `Keep Original Path`), сохраняемая в глобальных настройках и `.ptsettings`, а также отображаемая в `status` и `diag dump` отладочной консоли.
  * Работает на всех точках входа внешних медиа: `+ Audio`, Drag & Drop в плейлист, импорт в Карт-машину, `Replace File...`, добавление и перетаскивание треков в `Playlist Cue`.
  * Для пакета файлов в режиме «Спрашивать» диалог появляется один раз с галочкой **«Запомнить по умолчанию»**. Защита от перезаписи: если файл с таким же именем и размером уже есть в `AudioFiles/`, он безопасно переиспользуется; при другом размере создаётся уникальное имя (`_2`, `_3`...).
  * При работе в новом несохранённом проекте файлы не копируются до сохранения, а при **`Save Project As...`** PTs предлагает перенести/скопировать все внешние медиа в `AudioFiles/` с визуальным прогресс-баром (`LoadingOverlay`), безопасным переподключением неактивных кью и автоматическим пересохранением `.ptsh` (играющие кью не прерываются и их исходники не удаляются).
* **Трек-бокс прогресса для играющих и поставленных на паузу кью (`PlaylistComponent.cpp`):**
  * В ячейке названия активной или стоящей на паузе кью теперь рисуется аккуратный тёмный студийный контейнер `0%..100%` с тонкой рамкой `1px` (плавно краснеющей за 5 секунд до конца трека), метками `25% / 50% / 75%` по нижнему краю и чётким правым маркером финиша `100%` — художнику по свету и оператору с расстояния сразу видно точный момент окончания трека, при этом таблица не превращается в сетку Excel (неактивные строки остаются без рамок).
* **Окно `About PTs` (`MainComponent_UI.cpp`, `Translations.cpp`):**
  * В список благодарностей добавлен **«Александр Макаров - тесты на живых показах»** (`Live show testing: Alexander Makarov`).

### [EN] Pause-Resume Underrun Fix, Smart Auto-Renumber with Custom ID Prompt, Auto Media Import to `AudioFiles/` & Active Cue Progress Track-Box
* **Fixed `Pause -> Cue Stream Underrun` micro-bug (`AudioCore.h`):**
  * Added a `ringCoversDesired` check in `CueTransportSource::start()` and `beginBackgroundPrime()` so resuming from pause keeps the warm streaming FIFO instead of issuing a redundant `requestSeek()` that flushed buffered audio; guarded `underrunCount` increments when stopping/pausing mid-block.
* **Smart `Auto-Renumber` with Custom Cue ID Confirmation (`MainComponent.h`, `MainComponent_Logic.cpp`):**
  * Detects non-standard custom IDs (`2A`, `5A`, `INTRO`, etc.) before renumbering and prompts the operator (`Keep Custom IDs` / `Rename All` / `Cancel`) with a preview of found IDs; reference remapping (`On Start`, `On End`, `CuePoints`, `Control`, `Cart Machine`, `Sidechain`) is now case-insensitive.
* **Automatic External Media Import into `<ProjectDir>/AudioFiles/` (`ShowEnums.h`, `MainComponent.{h,cpp}`, `MainComponent_Logic.cpp`, `MainComponent_UI.cpp`, `CustomUI.h`, `Dialogs.h`, `ProjectManager.cpp`):**
  * Added **External Media Import** setting in `Global Settings -> General` (`Ask Every Time` / `Copy to AudioFiles/` / `Move to AudioFiles/` / `Keep Original Path`) with `.ptsettings` persistence and `status`/`diag dump` console reporting.
  * Wired across all external import paths (`+ Audio`, Drag & Drop, Cart Machine import, `Replace File...`, and `Playlist Cue` add/drop) with once-per-batch prompt + "Remember as default", non-destructive collision handling (reuses identical-size files, appends `_2`/`_3` otherwise), and background **Save Project As...** media collection with `LoadingOverlay` progress bar.
* **Active/Paused Cue Progress Track-Box in Playlist (`PlaylistComponent.cpp`):**
  * Playing and paused cues now render a clean dark studio `0%..100%` progress track container with a `1px` border (smoothly shifting red under 5 s remaining), subtle `25%/50%/75%` bottom ticks, and a crisp right-edge `100%` finish line so lighting and sound operators can read exact cue endings at a glance while idle rows remain clean.
* **`About PTs` Credits (`MainComponent_UI.cpp`, `Translations.cpp`):**
  * Added **Live show testing: Alexander Makarov** (`Александр Макаров - тесты на живых показах`).

---

## [Version 1.4.52] [Owl] — 2026-12-24

### [RU] Театральный Сайдчейн-дакинг («Sidechain TO») в Audio Inspector
* **Lock-Free движок сайдчейн-дакинга (`ShowEnums.h`, `CueData.h`, `AudioCore.h`, `AudioEngine.{h,cpp}`):**
  * Реализован полностью RT-безопасный push-дакер **«Sidechain TO»** для `Audio Cue` и `Playlist Cue`: без мьютексов, аллокаций и межуказательных разыменований в аудиопотоке (triple-buffered таблица маршрутизации `SidechainCoordinator` + атомарные слоты подавления + бесщелчковое сглаживание в матрице `CueAudioSource`).
  * **3 режима целей:**
    1. **All Other Playing** — приглушает все остальные играющие Audio/Playlist кью (кроме самого источника; `Ignore Fade All` сайдчейн не блокирует).
    2. **Cues / Groups** — мультивыбор конкретных Audio/Playlist кью и `Group Cue` (приглушаются все аудио/плейлист кью внутри выбранной группы).
    3. **Output Channels** — мультивыбор проектных выходных каналов и связанных стерео/квадро-групп из `Output Patch` (приглушаются посылы всех *остальных* кью на выбранные выходы без самоподавления источника).
  * **5-параметровый театральный Ducker:** `Threshold` (`-60..0 дБ`, крайнее левое положение **`Always`** = безусловный дакинг пока кью играет), `Depth` (`-60..0 дБ`), `Attack` (`1..2000 мс`), `Hold` (`0..2000 мс`, убирает «дыхание» музыки в паузах речи) и `Release` (`10..5000 мс`).
  * Детектор работает **Post-Fader / Post-FX**, но **до** входящего дакинга (защита от «качелей» при взаимном сайдчейне); при наложении нескольких триггеров берётся максимальная глубина подавления (`min(gain)` без суммирования дБ); при Stop/Pause триггера дакинг сразу уходит в плавный Release (Stop Tail не удерживает приглушение); **PFL Audition** полностью изолирован.
* **UI Audio Inspector, пресеты и индикация в плейлисте (`SidechainTargetCallout.h`, `MainComponent.{h,cpp}`, `MainComponent_UI.cpp`, `PlaylistComponent.cpp`, `Translations.cpp`):**
  * На вкладке **Audio** добавлена правая секция **Sidechain Ducking**: тумблер `Sidechain`, кнопка **`To: ...`** (открывает `SidechainTargetCallout` с 3 режимами, поиском, чекбоксами и быстрым переключением связанных стерео/квадро-групп `[Link G#]`), меню быстрых пресетов (**Voice Over**, **Soft BG**, **Hard Duck**, **Always Gate**), 5 слайдеров с мультиредактированием/Undo и живой **GR-метр** (`SidechainGrMeter`).
  * В плейлисте отображаются живые бейджи **`SC`** (подсвечивается оранжевым с дБ при срабатывании) и **`DUCK -XdB`** на приглушаемых в реальном времени кью.
* **Полная интеграция в проект и консоль (`ProjectManager.cpp`, `MainComponent_Logic.cpp`, `DebugConsoleCommands.cpp`, `docs/Debug_Console_Guide_RU.md`):**
  * Поддержка сохранения/загрузки `<SIDECHAIN>` в `.ptsh`, SyncLink, Copy/Paste (`ClipboardItem`), Undo/Redo, перенумерации кью (`Auto-Renumber`) и удаления выходов (`removeProjectOutput`).
  * В отладочную консоль добавлена группа команд `sidechain` (`sc`): `sidechain status`, `sidechain cue <q#>` (`ReadOnly`), `sidechain set <q#> <on|off|toggle>`, `sidechain preset <q#> <voiceover|softbg|hardduck|always>`, `sidechain reset` (`Active`, с защитой `FedorWall`), а также телеметрия в `status` и `diag dump`.

### [EN] Theatrical Sidechain Ducking ("Sidechain TO") in Audio Inspector
* **Lock-Free Sidechain Ducking Engine (`ShowEnums.h`, `CueData.h`, `AudioCore.h`, `AudioEngine.{h,cpp}`):**
  * Added a real-time safe push-style **"Sidechain TO"** ducker for `Audio` and `Playlist` cues using a lock-free `SidechainCoordinator` (triple-buffered routing table, atomic gain slots, zero audio-thread locks/allocations/cross-cue dereferences, and per-sample smoothed matrix crosspoint attenuation).
  * **3 Target Modes:** `All Other Playing` (all other playing Audio/Playlist cues, excluding self), `Cues / Groups` (multi-select specific cues and Group cues), and `Output Channels` (project output strips / linked stereo-quad groups from Output Patch without self-ducking).
  * **5-Parameter Theatrical Ducker:** `Threshold` (`-60..0 dB`, full-left = **`Always`** continuous ducking while playing), `Depth` (`-60..0 dB`), `Attack` (`1..2000 ms`), `Hold` (`0..2000 ms`), and `Release` (`10..5000 ms`).
  * Uses a Post-Fader / Post-FX, Pre-Incoming-Ducking detector (prevents mutual sidechain pumping), minimum-gain multi-trigger combining (no dB stacking), immediate smooth Release on Stop/Pause (Stop Tail does not hold ducking), and strict PFL Audition isolation.
* **Audio Inspector UI, Presets & Playlist Badges (`SidechainTargetCallout.h`, `MainComponent.{h,cpp}`, `MainComponent_UI.cpp`, `PlaylistComponent.cpp`, `Translations.cpp`):**
  * Added right-hand **Sidechain Ducking** section on the `Audio` Inspector tab with ON/OFF toggle, `To: ...` target picker (`SidechainTargetCallout` with search and 1-click `[Link G#]` output group toggle), quick presets (`Voice Over`, `Soft BG`, `Hard Duck`, `Always Gate`), 5 Undo-safe batch sliders, and a live Gain Reduction meter (`SidechainGrMeter`).
  * Added live **`SC`** (source) and **`DUCK -XdB`** (attenuated target) badges in the cue list.
* **Persistence & Debug Console Integration (`ProjectManager.cpp`, `MainComponent_Logic.cpp`, `DebugConsoleCommands.cpp`):**
  * Full `.ptsh` XML, SyncLink, Clipboard, Undo/Redo, Auto-Renumber, and Output Removal synchronization.
  * Added `sidechain` (`sc`) console commands (`status`, `cue`, `set`, `preset`, `reset`) with FedorWall Show Lock enforcement plus `status` / `diag dump` summaries.

---

## [Version 1.4.51] [Owl] — 2026-12-23

### [RU] Устранение лага подменю, строгая изоляция версий треков и выбор версии в инспекторе Audio
* **Плавность подменю ПКМ (`CustomUI.h`):** в `FlatTabLookAndFeel` отключены слои `WS_EX_LAYERED` и 120 Гц fade-анимация для вложенных подменю (`Switch Version`, `Open in External Tool` и др.), а также кэшируются метки времени файлов при сортировке — переключение между соседними подменю теперь происходит мгновенно без подлагивания DWM.
* **Строгая изоляция версий по трекам (`MainComponent_Logic.cpp`, `MainComponent.h`):**
  * Для каждого трека создаётся собственная изолированная подпапка `<ПапкаПроекта>/versions/<ИмяТрека>/` (туда сохраняются `<ИмяТрека>_v1.<ext>`, `<ИмяТрека>.rpp` и рендеры REAPER).
  * `Switch Version` и селектор инспектора никогда не подмешивают версии других треков шоу; для обратной совместимости со старыми файлами в корне `versions/` выполняется строгое совпадение базового имени без суффикса `_vN`.
* **Выбор версии во вкладке Audio инспектора (`MainComponent.cpp`, `MainComponent_UI.cpp`, `MainComponent_Logic.cpp`, `Translations.cpp`):**
  * В панель **Audio** (Зона 5, сразу под `Auto Trim` / `Reset Trim`) добавлен выпадающий список **`Version:`** (`Версия:`).
  * Список автоматически обновляется при клике перед раскрытием (новые рендеры из REAPER появляются сразу без перевыбора кью) и переключает версию с полной поддержкой отмены (**Undo**).

### [EN] Submenu Hover Lag Fix, Strict Per-Cue Version Isolation & Audio Inspector Version Selector
* **Instant Submenu Switching (`CustomUI.h`):** disabled `WS_EX_LAYERED` translucency and 120 Hz fade animations on nested submenus in `FlatTabLookAndFeel` (keeping fade on root menus only) and cached file modification timestamps during version sorting, eliminating Windows DWM stutter when hovering between `Open in External Tool` and `Switch Version`.
* **Strict Per-Track Version Isolation (`MainComponent_Logic.cpp`, `MainComponent.h`):**
  * Each cue now stores its `_v1` copy, `.RPP` project, and REAPER renders in a dedicated subfolder `<ProjectDir>/versions/<TrackStem>/`.
  * Version discovery never cross-contaminates versions belonging to other cues; legacy flat files in `versions/` are only matched when their version-stripped stem strictly matches the cue's base stem.
* **Audio Inspector Version Selector (`MainComponent.cpp`, `MainComponent_UI.cpp`, `MainComponent_Logic.cpp`, `Translations.cpp`):**
  * Added a **`Version:`** ComboBox to the **Audio** Inspector tab (Zone 5, below `Auto Trim` / `Reset Trim`).
  * Refreshes automatically on click before opening (picking up new REAPER renders immediately) and switches versions with full Undo support.

---

## [Version 1.4.50] [Owl] — 2026-12-23

### [RU] Автоприсвоение v1 при открытии в REAPER и именованные входящие OSC-слоты
* **External Tools / REAPER (`MainComponent_Logic`):** при первом открытии аудио-кью в REAPER оригинальный файл сразу копируется в `<ПапкаПроекта>/versions/<Имя>_v1.<ext>` (без удаления исходника) и назначается кью; генерируемый `.RPP`-проект настроен на шаблон рендера `$project_v2`, а `Switch Version` автоматически группирует все версии (`_v1`, `_v2`, `_v3`...) независимо от суффикса.
* **Именованные входящие OSC-слоты (`LogicEngine`, `Dialogs.h`, `ProjectManager`, `MainComponent`, `DebugConsoleCommands`):**
  * Вкладка **OSC Input** в `Global Settings` переработана в двухпанельный редактор слотов (`+ Add Input` / `Remove`): можно создавать и именовать произвольное число входящих OSC-интерфейсов, для каждого выбирать **`All Interfaces (0.0.0.0)`** или конкретный сетевой адаптер, задавать порт UDP и флаг `Enabled`.
  * Все активные именованные OSC-входы отображаются в светофоре `NET` (с независимым мьютом на репетицию), в команде консоли `osc status`, сохраняются в `<OSC_INPUT_SLOTS>` и переносятся через `Export / Import Global Settings`.

### [EN] Automatic v1 Assignment on REAPER Launch & Named OSC Input Slots
* **External Tools / REAPER (`MainComponent_Logic`):** opening an audio cue in REAPER mode now immediately copies the original file to `<ProjectDir>/versions/<Stem>_v1.<ext>` (non-destructively), assigns `v1` to the cue, and pre-configures the `.RPP` render pattern to `$project_v2`; `Switch Version` strips `_vN` suffixes when grouping cue versions.
* **Named OSC Input Slots (`LogicEngine`, `Dialogs.h`, `ProjectManager`, `MainComponent`, `DebugConsoleCommands`):**
  * Redesigned `Global Settings -> OSC Input` into a 2-pane slot manager (`+ Add Input` / `Remove`) supporting multiple named OSC inputs, each with its own Interface selector (`All Interfaces (0.0.0.0)` or any specific NIC), UDP port, and `Enabled` toggle.
  * Exposed per-slot live bind status & mute toggles in the `NET` Traffic Light, `osc status` console command, and `<OSC_INPUT_SLOTS>` global persistence / export-import.

---

## [Version 1.4.49] [Owl] — 2026-12-23

### [RU] Вертикальное центрирование кнопок Q / M / A у волноформы
* **Волноформа (`MainComponent_UI`):** блок кнопок `Q` / `M` / `A` вертикально отцентрован между верхней панелью меню и нижней шапкой плейлиста.

### [EN] Vertically Centered Waveform Q / M / A Toggles
* **Waveform (`MainComponent_UI`):** centered the `Q` / `M` / `A` overlay toggle stack vertically between the top menu bar and the playlist header.

---

## [Version 1.4.48] [Owl] — 2026-12-23

### [RU] Студийные улучшения UI, External Tools (REAPER), мульти-интерфейсный OSC Input, новые OSC-команды и гибридный справочник
* **Меню приложения (`MainComponent_UI`):** во всех верхних меню (`File`, `Edit`, `Cues`, `Tools`, `Help`) добавлены студийные разделители-категории (`addSectionHeader`), аналогичные `View` и `Setup`, а также выровненные подсказки хоткеев (включая динамические глобальные хоткеи в `View`).
* **Кнопки слоёв волноформы (`Q` / `M` / `A`):** отлеплены от верхнего меню и выровнены по нижней границе панели волноформы.
* **OSC Patch Manager (`Dialogs.h`):** подпись `Network Interface:` сокращена до `Interface:` (`Интерфейс:`), все 4 поля и подписи выровнены по единой сетке.
* **Внешние редакторы и REAPER (`External Tools`):**
  * Новая вкладка **External Tools** в `Global Settings` — список редакторов (`Name`, путь к `.exe`, опциональные аргументы `{file}` / `{audio}` / `{versions}`, галочка **REAPER mode** с автоопределением `reaper.exe`).
  * В ПКМ по аудио-кью: **`Open in External Tool`** (в режиме REAPER автоматически создаётся или переоткрывается `.RPP`-проект в `<ПапкаПроекта>/versions/` с дорожкой исходного файла и преднастроенным `RENDER_FILE` в папку `versions/`) и **`Switch Version`** (список отрендеренных файлов из `versions/` с мгновенной заменой медиафайла кью и поддержкой Undo).
* **Cue Defaults (`Global Settings`):** добавлены настройки по умолчанию для `On Start`, `On End`, `Group Action` (`groupMode`), `Stop Tail (s)`, `Stop Step` и `Fade Step` (вместе с `Volume`, `Fade-In`, `Fade-Out`, `Fade All Curve`), применяемые ко всем новым кью.
* **Хоткей Debug Console:** добавлен настраиваемый хоткей **`Debug Console`** в `Global Settings -> Hotkeys` (`GLOBAL ACTIONS`, по умолчанию `` Ctrl+` ``) с отображением в меню `View`.
* **Мульти-интерфейсный OSC Input (`LogicEngine`, `Dialogs.h`, `DebugConsoleCommands`):** в `Global Settings -> OSC Input` теперь можно принимать OSC на всех интерфейсах (`0.0.0.0`) или отметить галочками сразу несколько конкретных сетевых адаптеров одновременно на одном порту; `osc status` в консоли отображает статус привязки каждого интерфейса.
* **Новые входящие OSC-команды (`LogicEngine`):** добавлены `/selected/(stop|pause|fade)`, `/cue/{X}/select`, `/cue/{X}/volume` (`0.0..1.0`), `/cue/{X}/volume/db`, `/cue/{X}/seek`, `/cue/{X}/exitloop`, `/cue/{X}/(on|off|reset)` (для Toggle-кью Macros/MIDI/RCP/OSC), `/cue/{X}/fx/bypass`, `/cue/{X}/track/(next|prev|{N})`, а также задокументированы `/playnext` и `/playprev`.
* **Аудит Global Settings Export / Import (`ProjectManager`):** исправлена потеря `defaultFadeOut` при сохранении `settings.xml`; все новые настройки (расширенные Cue Defaults, External Tools, мульти-интерфейсный OSC Input, хоткей консоли) включены в `.ptsettings` с немедленным применением после импорта (UI, WebRemote, SyncLink, OSC, меню).
* **Новый гибридный User Guide & OSC Commands (`AppHelpWindow.h`):** переработанное нативное студийное окно справки с боковым оглавлением, живым поиском, переключателем `EN / RU`, таблицей OSC-команд с кнопкой `Copy` в каждой строке и кнопкой **`Open HTML in Browser`** (автономный двуязычный HTML-справочник без WebView2/DLL).

### [EN] Studio UI Polish, External Tools (REAPER), Multi-NIC OSC Input, Extended OSC Commands & Hybrid User Guide
* **Menu Section Headers (`MainComponent_UI`):** added consistent studio section headers (`addSectionHeader`) across `File`, `Edit`, `Cues`, `Tools`, and `Help` menus alongside aligned hotkey hints (including dynamic global hotkeys in `View`).
* **Waveform Overlay Toggles (`Q` / `M` / `A`):** detached from the top menu bar and aligned flush with the bottom of the waveform panel.
* **OSC Patch Manager (`Dialogs.h`):** shortened `Network Interface:` to `Interface:` and aligned all 4 label/control rows uniformly.
* **External Tools & REAPER `versions/` Workflow:** added `External Tools` tab in Global Settings (multiple tools, `.exe` picker, optional arguments, auto-detected REAPER mode). Playlist RMB menu now provides `Open in External Tool` (REAPER mode generates/reopens `<ProjectDir>/versions/<Cue>.rpp` with Track 1 source audio and `RENDER_FILE` pre-set to `versions/`) and `Switch Version` (1-click Undo-safe media swap from `versions/`).
* **Expanded Cue Defaults (`Global Settings`):** added `On Start`, `On End`, `Group Action`, `Stop Tail`, `Stop Step`, and `Fade Step` defaults applied consistently to newly created cues.
* **Debug Console Hotkey:** added configurable `Debug Console` hotkey (default `` Ctrl+` ``) under Global Settings -> Hotkeys and synced its label in `View -> Debug Console`.
* **Multi-Interface OSC Input (`LogicEngine`, `Dialogs.h`, `DebugConsoleCommands`):** replaced single NIC dropdown with checkbox multi-select (All Interfaces `0.0.0.0` or multiple specific NICs simultaneously on one port); updated `osc status` telemetry.
* **Extended Incoming OSC Commands:** added `/selected/(stop|pause|fade)`, `/cue/{X}/select`, `/cue/{X}/volume`, `/cue/{X}/volume/db`, `/cue/{X}/seek`, `/cue/{X}/exitloop`, `/cue/{X}/(on|off|reset)`, `/cue/{X}/fx/bypass`, `/cue/{X}/track/(next|prev|{N})`, and documented `/playnext` / `/playprev`.
* **Global Settings Export / Import Audit (`ProjectManager`):** fixed missing `defaultFadeOut` persistence bug, added all new global settings to `.ptsettings`, and ensured immediate post-import refresh of WebRemote, SyncLink, OSC, and menus.
* **Hybrid Bilingual User Guide & OSC Reference (`AppHelpWindow.h`):** redesigned native dark-studio Help window with sidebar TOC, live search, instant `EN / RU` switcher, copyable OSC command table, and an `Open HTML in Browser` button generating a compact standalone bilingual HTML manual.

---

## [Version 1.4.47] [Owl] — 2026-12-23

### [RU] Фикс захвата имени другой кью при редактировании поля Name
* **Инспектор кью (`MainComponent`, `MainComponent_UI`, `UndoActions`):** исправлена гонка между асинхронным событием `TextEditor::onFocusLost` и синхронной сменой выделения в `onSelectedRowsChanged()` — ранее при редактировании имени кью и последующем клике мышью на другую кью в плейлисте асинхронный `onFocusLost` считывал уже подставленное имя новой кью и перезаписывал им предыдущую кью.
  * Добавлена синхронная фиксация незавершённой правки имени (`flushPendingNameEdit()`) до смены `currentCueIndex` и обновления `nameEditor`, а также сброс состояния при смене/очистке проекта (`resetPendingNameEdit()`).
  * Сессия Undo поля имени выделена в отдельный `nameFieldSession` (изолирована от `stringFieldSession`), а `nameEditor.onTextChange` защищён от устаревших асинхронных уведомлений после программной синхронизации текста (`setNameEditorText()`).

### [EN] Fixed Cue Name Capture When Clicking Another Cue While Editing
* **Cue Inspector (`MainComponent`, `MainComponent_UI`, `UndoActions`):** fixed a race condition between JUCE's asynchronous `TextEditor::onFocusLost` and synchronous row switching in `onSelectedRowsChanged()`, where clicking another cue while editing a cue's name caused the previous cue to capture and be overwritten with the newly clicked cue's name.
  * Added synchronous `flushPendingNameEdit()` before changing `currentCueIndex` or updating `nameEditor` text, plus `resetPendingNameEdit()` on project clear/load.
  * Isolated cue name editing into a dedicated `nameFieldSession` and guarded `nameEditor.onTextChange` against stale queued change notifications via `setNameEditorText()`.

---

## [Version 1.4.46] [Owl] — 2026-12-23

### [RU] Фикс жирного выделения кью при свёрнутых группах и расширенный контроль перемотки стрелками
* **Плейлист (`PlaylistComponent`):** исправлен баг со смещением жирного шрифта названия выделенной кью при наличии свёрнутых групп выше по списку (в `paintCell` сравнивался визуальный индекс строки таблицы `rowNumber` вместо реального индекса `playlistIndex`).
* **Перемотка плейхеда по волноформе (`LogicEngine`, `MainComponent_UI`):**
  * **`← / →`** — прыжок на **3 сек** (как раньше);
  * **`Shift + ← / →`** — быстрый прыжок на **5 сек**;
  * **`Ctrl + ← / →`** — точный прыжок на **1 сек**.
  * Также поддержана синхронная перемотка при активном PFL-предпрослушивании (`auditionCue`).

### [EN] Fixed Bold Cue Name Offset with Collapsed Groups & Multi-Step Arrow Seek
* **Playlist (`PlaylistComponent`):** fixed bold font highlighting drifting downward from the selected cue when collapsed groups existed above it (`paintCell` compared visual `rowNumber` instead of `playlistIndex` against `currentCueIndex`).
* **Waveform Playhead Arrow Seek (`LogicEngine`, `MainComponent_UI`):**
  * **`Left / Right`** — jump **3s** (default);
  * **`Shift + Left / Right`** — jump **5s**;
  * **`Ctrl + Left / Right`** — fine jump **1s**.
  * Also keeps PFL audition playback (`auditionCue`) synchronized while seeking.

---

## [Version 1.4.45] [Owl] — 2026-12-20

### [RU] Полный аудит и рефакторинг DSP-подсистемы (Cue FX Rack + Master Output DSP)
* **Новая RT-безопасная модульная архитектура (`Source/DSP/DspPrimitives.h`, `Source/DSP/DspModules.h`):**
  * **Ноль блокировок и аллокаций на аудиопотоке:** удалён блокирующий `SpinLock` (`rackLock`) из `CueAudioSource::getNextAudioBlock()` — переход на lock-free Epoch-Based публикацию снапшота рэка с отложенным освобождением памяти на UI-потоке. `OutputDspProcessor`, `EqModule` и `DelayModule` переведены на стековые allocation-free RBJ Biquad фильтры; `OutputDspSettings::operator==` переписан на точное пополевое сравнение без `std::memcmp`.
  * **Исправлен баг частоты дискретизации (48 / 96 кГц):** коэффициенты `Parametric EQ` и фильтров `Delay` теперь пересчитываются под реальный `sampleRate` в `prepare()`, добавлена Nyquist-защита (`< sr * 0.48`) и пропуск неактивных (`Off`) полос EQ.
  * **Полная многоканальность Cue FX Rack (до 32 каналов):** эффекты теперь обрабатывают все активные каналы кью (`activeInputs` до `MAX_MATRIX_INPUTS`), а не только стерео 1–2 — общий linked-детектор для Compressor/Limiter, стерео-пары для Reverb, поканальная обработка для EQ/Delay/Chorus. Оффлайн-рендеринг (`Tasks.h`) также переведён на единую фабрику `DspModuleFactory` с поддержкой многоканальности и `Global Bypass`.
  * **Click-free Live Editing:** плавный ~7 мс кроссфейд при переключении `Bypass` любого модуля и `Global Rack Bypass`, бесшовный ~6 мс кроссфейд при смене состава/порядка цепи, точечное обновление параметров (в т.ч. при применении пресета одного модуля) без пересборки рэка и чистый сброс фильтров при остановке кью (без остатков хвостов при повторном старте).
* **Качественный апгрейд всех 6 DSP-модулей и Master Output DSP:**
  * **Parametric EQ:** 6-полосный allocation-free RBJ Biquad со сглаживанием коэффициентов (без zipper noise) и пропуском `Off`-полос.
  * **Compressor:** новый многоканальный linked-компрессор с регулируемым **Soft Knee** (`0..24 дБ`, по умолчанию `6 дБ`), сглаженным Makeup и честным GR-метром, независимым от размера аудио-буфера (общий движок с `OutputDspProcessor`).
  * **Limiter:** **Zero-Latency Brickwall** по умолчанию (0 сэмплов задержки — без фазовых разъездов синхронных стемов, защитный потолок `Out Ceiling`) + опциональный тумблер **Lookahead (1.5 мс)** с обратной совместимостью старых пресетов.
  * **Delay:** добавлен реальный режим **Stereo / Ping-Pong** (включён в стоковом пресете `"Ping-Pong Spatial (350ms)"`), **Tap Tempo** (кнопка и кликабельный индикатор `TAP`), мягкое насыщение `tanh` в петле обратной связи, клэмп задержки и сглаживание `Time`/`Feedback`/`Mix`.
  * **Reverb:** переход с базового Freeverb на студийный **Dattorro Plate/Hall Reverb** (с сохранением 4 базовых параметров для 100% совместимости проектов), исправлен закон Dry/Wet (на `100% Wet` сухой сигнал полностью убирается в `0%`), сглаженный `Pre-Delay`.
  * **Chorus:** переименован внутренний тип `DspType::Pitch -> DspType::Chorus` (с сохранением `type="5"` в XML), многоканальный квадратурный LFO и soft-clip в петле обратной связи.
* **UI/UX, стабильность и пресеты (`FxRackUI.h`, `DspPresetManager.h`, `Translations.cpp`):**
  * Все асинхронные колбэки переведены на `SafePointer<FxRackUI>`, `UndoAction` защищён проверкой жизни кью (`isCueAlive`), убраны холостые таймеры и перерисовки в тишине (`ChorusVisualizer`, двойной таймер в `FxRackUI`, dirty-check в визуализаторах), исправлены out-of-bounds в `LimiterVisualizer` и деление на ноль в `DelayVisualizer`.
  * Добавлены **Global Rack Bypass (`FX Active (A/B)`)** с сохранением в `.ptshow` и Undo/Redo, кнопки **Copy / Paste** всей DSP-цепи между кью, подтверждение перезаписи пользовательских пресетов и защита стоковых пресетов, а также полная русская локализация `FxRackUI`.
* **Консоль отладки (`DebugConsoleCommands`):** добавлена группа команд `dsp` (`fx`): `dsp status`, `dsp cue <q#>`, `dsp out [index]` (`ReadOnly`) и `dsp bypass <q#> <on|off|toggle> [modIndex]` (`Active`, с защитой FedorWall), а также сводка DSP Health в `status` и `diag dump`.

### [EN] Full DSP Effects Audit & Overhaul (Cue FX Rack + Master Output DSP)
* **RT-Safe Modular DSP Core (`Source/DSP/DspPrimitives.h`, `Source/DSP/DspModules.h`):**
  * **Zero Audio-Thread Locks or Allocations:** removed `SpinLock` (`rackLock`) from `CueAudioSource::getNextAudioBlock()` in favor of lock-free Epoch-Based rack snapshots with deferred UI-thread reclamation; replaced heap-allocating `IIR::Coefficients` in `OutputDspProcessor`, `EqModule`, and `DelayModule` with stack allocation-free RBJ Biquads; replaced `std::memcmp` in `OutputDspSettings::operator==` with exact field-by-field comparison.
  * **Fixed 48/96 kHz Sample-Rate Mismatch:** EQ and Delay filter coefficients now recompute for the actual device sample rate inside `prepare()`, with Nyquist clamping (`< sr * 0.48`) and zero-CPU skipping of `Off` EQ bands.
  * **Full Multichannel Cue FX Rack (up to 32 ch):** processes all active cue input channels (`activeInputs` up to `MAX_MATRIX_INPUTS`) using linked detectors for Comp/Limiter, stereo pairs for Reverb, and per-channel EQ/Delay/Chorus; offline bounce (`Tasks.h`) unified onto `DspModuleFactory`.
  * **Click-Free Live Editing:** ~7 ms dry/wet bypass crossfades per module and on Global Rack Bypass, ~6 ms crossfade on rack reorder/add/remove, in-place parameter & single-module preset updates without dropping tails, and clean filter reset on stop.
* **Upgraded DSP Algorithms (All 6 Modules + Output DSP):**
  * **Parametric EQ:** 6-band smoothed allocation-free RBJ Biquad.
  * **Compressor:** multichannel linked **Soft-Knee** (`0..24 dB`) compressor with smoothed makeup and buffer-size-independent GR metering (shared with `OutputDspProcessor`).
  * **Limiter:** **Zero-Latency Brickwall** by default (0-sample latency for phase-coherent stems, strict `Out Ceiling` clamp) + optional **Lookahead (1.5 ms)** toggle.
  * **Delay:** true **Stereo / Ping-Pong** mode (enabled on stock `"Ping-Pong Spatial (350ms)"`), **Tap Tempo** button & clickable `TAP` pad, `tanh` feedback soft-clipping, and smoothed parameters.
  * **Reverb:** studio **Dattorro Plate/Hall Reverb** with backward-compatible 4-knob interface, true equal-power Dry/Wet (`100% Wet = 0% Dry`), and smoothed Pre-Delay.
  * **Chorus:** renamed `DspType::Pitch -> DspType::Chorus` (preserving XML `type="5"`), multichannel quadrature LFO, and soft-clipped feedback.
* **FxRackUI, Presets & Debug Console:** hardened all async callbacks with `SafePointer` and Undo with `isCueAlive`, eliminated idle timer repaints and visualizer bounds/div-by-zero bugs, added Global A/B Rack Bypass, Copy/Paste full rack between cues, preset overwrite confirmation, full RU localization (`TRANS`), and `dsp` (`fx`) Debug Console commands (`status`, `cue`, `out`, `bypass`) plus `status`/`diag dump` telemetry.

---

## [Version 1.4.44] [Owl] — 2026-12-20

### [RU] Редизайн окна Audio & Matrix Setup (Вариант B), компактные категории меню и фикс About PTs
* **Редизайн окна `Audio & Matrix Setup` (`MasterPatchDialog` — Вариант B):**
  * **Перенос PFL Audition в левую колонку (`MONITORING`):** карточка PFL теперь сворачивается/разворачивается плавной 60 FPS анимацией под списком слотов `Audio Devices & Slots` (в свёрнутом виде показывает статус `Online/Offline`, активный слот/пару, кнопку `Mute` и живой горизонтальный циановый VU-метр), освобождая `+245px` ширины под матрицу.
  * **Две вертикальные секции вместо узкой горизонтальной ленты:** правая зона теперь использует всю высоту и ширину окна с вертикальной прокруткой — сверху **`OUTPUT BUSES`**, снизу **`STANDALONE OUTPUTS`**.
  * **Полноширинные сворачиваемые карточки шин (`OutputGroupCard`):** верхняя полоса Bus Master содержит кнопку сворачивания/разворачивания каналов, бейдж `BUS N [X CH]`, имя шины, живой горизонтальный VU-метр пика по шине, `+ CH`, `DSP`, `Mute`, `Ungroup`, а на второй строке — `Bus Trim`, `Bus Delay (+ м)` и краткую сводку роутинга (`OUT 1->S1:Ch1 | OUT 2->S1:Ch2`). В развёрнутом виде каждый канал шины отображается отдельной строкой с полными необрезаемыми списками `Audio Device` и `Hardware Channel`, живым горизонтальным VU-метром, `Phase` и кнопкой отвязки `x`.
  * **Одиночные выходы (`OutputStripCard`) в том же строковом стиле:** 2-строчные полноширинные полосы с LED-индикатором, полными списками устройства и аппаратного канала, живым горизонтальным VU-метром, `Trim`, `Delay (+ м)`, `Phase`, `Mute`, выбором шины `Bus` и `DSP`.
  * **Шапка матрицы:** добавлены живой счётчик шин/одиночных выходов, кнопка **`Collapse Buses` / `Expand Buses`**, быстрое создание шины **`+ Add Bus`** (`Stereo 2 CH`, `Quad 4 CH`, `Surround 6 CH`) и **`+ Add Output`**.
* **Компактные категории и шорткаты в `PopupMenu` (`FlatTabLookAndFeel`):** высота заголовков категорий ужата до `19px`, добавлена встроенная тонкая линия справа (`AUDIO & TIMECODE ────`) без лишних пустых разделителей над секциями; горячие клавиши (`Ctrl+T`, `Ctrl+H`, `` Ctrl+` ``, `Alt+Enter`, `Ctrl+C` и др.) теперь выравниваются ровно по правому краю моноширинным шрифтом.
* **Окно `About PTs`:** исправлена кодировка символа копирайта (`Â©` -> `©`).

### [EN] Audio & Matrix Setup Redesign (Variant B), Compact Menu Section Headers & About PTs Fix
* **Audio & Matrix Setup Overhaul (`MasterPatchDialog` — Variant B):**
  * **Collapsible PFL Audition in Left Column (`MONITORING`):** moved PFL beneath `Audio Devices & Slots` as a smooth 60 FPS collapsible card (showing Online/Offline status, slot/pair summary, quick `Mute`, and a live horizontal cyan VU meter when collapsed), freeing `+245px` for the matrix area.
  * **Vertical Two-Section Matrix Layout:** replaced the cramped horizontal ribbon with a full-width vertically scrolling deck split into **`OUTPUT BUSES`** (top) and **`STANDALONE OUTPUTS`** (bottom).
  * **Full-Width Collapsible Bus Strips (`OutputGroupCard`):** persistent Bus Master header with collapse/expand chevron, `BUS N [X CH]` pill, editable name, live horizontal bus peak VU meter, `+ CH`, `DSP`, `Mute`, `Ungroup`, plus `Bus Trim`, `Bus Delay (+ m)`, and compact patch summary; expanding reveals full-width channel rows where device and hardware channel ComboBoxes never clip, each with its own live horizontal VU meter, `Phase`, and detach button.
  * **Full-Width Standalone Output Strips (`OutputStripCard`):** matching 2-row strips with Online LED, unclipped Device/Channel selectors, horizontal VU meter, `Trim`, `Delay`, `Phase`, `Mute`, `Bus` assignment, and `DSP`.
  * **Matrix Toolbar:** added live Bus/Standalone counter, **`Collapse Buses` / `Expand Buses`**, **`+ Add Bus`** menu (`Stereo 2 CH`, `Quad 4 CH`, `Surround 6 CH`), and **`+ Add Output`**.
* **Compact `PopupMenu` Section Headers & Right-Aligned Shortcuts (`FlatTabLookAndFeel`):** tightened section headers to `19px` with inline right-extending rules (removing redundant separators) and split `\t` shortcut hints into crisp right-aligned monospace labels.
* **`About PTs` Dialog:** fixed `Â©` encoding artifact (`juce::String::charToString(0x00A9)`).

---

## [Version 1.4.43] [Owl] — 2026-12-20

### [RU] UI-полировка: терминал, меню View и Setup, файловый менеджер, тёмные тултипы и фикс Bus Trim
* **Терминал / Консоль отладки (`LogViewer`, `DebugConsoleCommands`, `NativeConsoleBridge`):** исправлена кодировка длинных тире (`â□□` в плейсхолдере и баннерах консоли) — заменены на безопасные ASCII-разделители `-` / `|`.
* **Тёмные студийные подсказки (`FlatTabLookAndFeel`):** убран жёлтый фон JUCE по умолчанию; настроены нейтральный тёмный фон `#1c1f24`, рамка `#3a404a` и высококонтрастный светлый текст `#e6eaf0` с едиными отступами и скруглением `2.5px`.
* **Расширенное меню `View`:** добавлены все панели и окна приложения с галочками активного состояния и учётом защиты FedorWall — *Workspace Panels* (File Manager, Cue Library, Scheduler, Script Editor, Notes Sidebar, Cue Inspector, Cart Machine `Ctrl+T`), *Windows* (Project Hub `Ctrl+H`, Live Show Log, Debug Console `` Ctrl+` ``) и *Display* (Toggle Fullscreen `Alt+Enter`, Show Dropout Counter in Transport).
* **Новая иерархия меню `Setup`:** пункты сгруппированы с аккуратными студийными заголовками секций — *Audio & Timecode* (Audio & Matrix Setup, LTC Audio Setup), *Control & Protocols* (OSC / RCP / MIDI Patch Managers) и *Preferences* (Global Settings + подменю *Settings Profile* с Export/Import Global Settings); удалён лишний двойной разделитель.
* **Файловый менеджер (`StudioFileBrowser`):**
  * Добавлена отдельная кнопка перехода в папку проекта на панели навигации (`Go to Project Directory`), а также пункт перехода в меню дисков/хлебных крошек и в контекстном меню ПКМ.
  * В контекстном меню ПКМ для выделенных файлов/папок вне директории проекта добавлены действия **`Move to Project Directory`** и **`Copy to Project Directory`** (с защитой от перезаписи и автоматическим обновлением путей в существующих кью плейлиста при перемещении).
  * Автоматическое обновление кнопки и пина проекта после `Save Project As` и создания нового проекта.
* **Исправление бага в `Audio & Matrix Setup` (`MasterPatchDialog`):** исправлена опечатка `gainToDecibels` -> `decibelsToGain` в ползунке `Bus Trim` у сгруппированных шин (`OutputGroupCard`).

### [EN] UI Polish: Console Encoding, View & Setup Menus, File Manager Project Directory, Dark Tooltips & Bus Trim Fix
* **Debug Console Encoding (`LogViewer`, `DebugConsoleCommands`, `NativeConsoleBridge`):** replaced raw UTF-8 em-dashes that rendered as garbled glyphs (`â□□`) with clean ASCII separators.
* **Neutral Dark Tooltips (`FlatTabLookAndFeel`):** replaced default yellow JUCE tooltips with dark graphite `#1c1f24` background, `#3a404a` outline, and crisp `#e6eaf0` text.
* **Expanded `View` Menu:** added section-grouped toggles for all workspace panels (*File Manager*, *Cue Library*, *Scheduler*, *Script Editor*, *Notes Sidebar*, *Cue Inspector*, *Cart Machine*), windows (*Project Hub*, *Live Show Log*, *Debug Console*), and display options (*Toggle Fullscreen*, *Dropout Counter*).
* **Reorganized `Setup` Menu:** grouped items into *Audio & Timecode* (Audio & Matrix Setup, LTC Audio Setup), *Control & Protocols* (OSC / RCP / MIDI Patch Managers), and *Preferences* (Global Settings + *Settings Profile* submenu for Export/Import).
* **File Manager Project Directory Tools (`StudioFileBrowser`):** added dedicated toolbar button, breadcrumb menu entry, and context menu item for **Go to Project Directory**, plus **Move to Project Directory** and **Copy to Project Directory** actions with collision-safe naming and automatic cue path remapping; synced project directory pin/button on Save As and New Project.
* **Matrix Bus Trim Bugfix (`MasterPatchDialog`):** fixed `gainToDecibels` -> `decibelsToGain` typo in `OutputGroupCard` Bus Trim slider callback.

---

## [Version 1.4.42] [Owl] — 2026-12-20

### [RU] Macros Cue v2: Парсер дочерних окон, регистрозависимая фоновая отправка и Toggle с двумя OSC-триггерами
* **Точный таргетинг дочерних окон (`MacroEngine` + `MacroChildExplorerDialog`):**
  * Кнопка **`Pick`** теперь итеративно находит глубочайший видимый дочерний контрол под курсором (`ChildWindowFromPointEx`), подсвечивает его на экране клик-сквозной цветной рамкой (`HighlightOverlay`, голубая для дочернего контрола / оранжевая для главного окна) и сохраняет устойчивый отпечаток контрола (`ChildClass`, `ChildTitle`, `ChildControlId`, `ChildIndex`) для надёжного повторного поиска после перезапуска целевого софта (например, Pangolin QuickShow).
  * Добавлен диалог **Парсер дочерних окон (`Tree...`)** — полное дерево всех дочерних контролов выбранного процесса (класс, `#индекс`, Control ID, размеры `WxH`, заголовок), живой фильтр, переключатель «Только видимые», подсветка выбранного узла на экране и кнопка **`Test Key`** с мгновенным выбором метода отправки прямо из окна дерева.
* **Методы фоновой отправки (`Background PostMessage`) для регистрозависимых клавиш (`'w'` / `'W'`):**
  * Добавлен выбор метода отправки: **`KeyDown + Shift`** (синхронизация состояния модификаторов целевого потока через `AttachThreadInput` + `SetKeyboardState`), **`WM_CHAR (Case)`** (прямая отправка точного символа `'w'`/`'W'` через US-раскладку `0x0409` полностью независимо от текущей раскладки Windows) и **`KeyDown + Char`** (комбинированная отправка).
* **Режимы Toggle и два OSC-триггера (`OSC ON` / `OSC OFF`):**
  * Добавлено 4 режима работы Macro Cue: **`Single (One-Shot)`**, **`Toggle (1 Key)`**, **`Toggle (ON / OFF Keys)`** (отдельные клавиши включения и выключения) и **`Hold (Down / Up)`** (зажатие клавиши на ON и отпускание на OFF).
  * Идемпотентное отслеживание состояния `ON`/`OFF`: повторный `OSC ON` в состоянии `ON` и повторный `OSC OFF` в состоянии `OFF` безопасно игнорируются; кнопка **`Reset`** сбрасывает состояние в `OFF` без отправки клавиши; **`Stop All`** автоматически выключает все активные Macro Toggle кьюшки (кроме защищённых `Ignore Stop All`).
  * Второй OSC-триггер **`OSC OFF`** доступен и во вкладке **`Triggers`**, и в новой 3-й колонке **`Basics`** у Macro Cue (полностью синхронно с Undo/Redo). Если задан только `OSC ON`, числовой аргумент OSC (`1`/`0`) трактуется как `ON`/`OFF`; общий адрес вроде `/laser/all/off` выключает сразу все совпавшие Macro Cue.
  * Добавлен индикатор `[OFF | ON]` в плейлисте (`PlaylistComponent`), карточке `WaveformComponent` и Карт-машине (`CartMachineComponent`).
* **Консоль отладки (`DebugConsoleCommands`):** добавлена группа команд `macro status [q#]`, `macro windows`, `macro tree <process> [filter]` (`ReadOnly`) и `macro test <q#> [on|off]`, `macro reset <q#|all>` (`Active`).

### [EN] Macros Cue v2: Child Window Explorer, Case-Exact Background Delivery & Dual-OSC Toggle Modes
* **Deep Child Window Targeting (`MacroEngine` + `MacroChildExplorerDialog`):** `Pick` now captures the deepest visible child control under the cursor with a live click-through highlight border (`HighlightOverlay`) and persists a restart-stable fingerprint (`ChildClass`, `ChildTitle`, `ChildControlId`, `ChildIndex`). New **`Tree...`** dialog browses the full child control hierarchy with filtering, live on-screen highlighting, method switcher, and direct **`Test Key`** dispatch.
* **Case-Sensitive Background Methods:** added `KeyDown + Shift` (thread keyboard-state modifier sync), `WM_CHAR (Case)` (layout-independent US-English `'w'`/`'W'` character posting), and `KeyDown + Char`.
* **Toggle Modes & Dual OSC Triggers (`OSC ON` / `OSC OFF`):** added `Single`, `Toggle (1 Key)`, `Toggle (ON / OFF Keys)`, and `Hold (Down / Up)` with idempotent state tracking, `Stop All` auto-off (respecting `Ignore Stop All`), manual `Reset`, `[OFF | ON]` indicators across Playlist/Waveform/Cart Machine, shared multi-cue OSC OFF matching (e.g. `/laser/all/off`), single-OSC `1`/`0` argument support, and synchronized `OSC ON`/`OSC OFF` controls in both `Basics` (column 3) and `Triggers`.
* **Debug Console:** added `macro status`, `macro windows`, `macro tree`, `macro test`, and `macro reset` commands with FedorWall safety.

---

## [Version 1.4.41] [Owl] — 2026-12-20

### [RU] Выравнивание сетки полей в `AudioTagsInspector`
* **Единая 2-колоночная сетка тегов аудио-кью (`AudioTagsInspector`):** поля `Title`, `Album`, `Genre`, `Artist` и `Composer` теперь имеют строго одинаковую ширину и общие вертикальные направляющие; подпись `Year:` выровнена по одной линии с `Artist:` и `Composer:` (с запасом под русские подписи), а поля `Year` и `Track #` ровно делят ширину второй колонки на два одинаковых поля, совпадая по левой и правой границам с верхними строками.

### [EN] Uniform 2-Column Field Grid in `AudioTagsInspector`
* **Aligned Audio Cue Tag Fields (`AudioTagsInspector`):** `Title`, `Album`, `Genre`, `Artist`, and `Composer` now share an identical box width and vertical edges; `Year:` aligns directly beneath `Artist:`/`Composer:` (with comfortable width for Russian labels), while `Year` and `Track #` split column 2 into two equal boxes aligned flush with the upper editors.

---

## [Version 1.4.40] [Owl] — 2026-12-20

### [RU] Типографика Хаба (+6–7%) и выравнивание полей в Global Preferences
* **Крупнее типографика Хаба (`ProjectHubComponent`):** весь текст в Хабе (заголовки, сайдбар, поиск, список проектов, чипы тегов, «Паспорт шоу», записки сменщика и кнопки) увеличен на ~6–7% с пропорциональной подстройкой высоты строк и карточки паспорта, а также исправлено склонение `1 bus` / `N buses`.
* **Единая сетка полей в `Global Preferences` (`Dialogs.h`):** выровнены ширины всех выпадающих списков и полей ввода на вкладке **General** (`260px` с ровным вертикальным шагом), **Cue Defaults** (`240px`) и **OSC Input** (`250px`).

### [EN] Project Hub Typography (+6–7%) & Global Preferences Field Alignment
* **Larger Project Hub Typography (`ProjectHubComponent`):** increased all font sizes across the Hub by ~6–7% (headers, sidebar, search, show rows, chips, Show Passport, Shift Log, and buttons) with matched row/card heights, and fixed singular/plural `1 bus` / `N buses` display.
* **Uniform Input Widths in `Global Preferences` (`Dialogs.h`):** aligned all ComboBox/TextEditor fields on the **General** tab (`260px` uniform width & clean vertical rhythm), **Cue Defaults** (`240px`), and **OSC Input** (`250px`).

---

## [Version 1.4.39] [Owl] — 2026-12-20

### [RU] Студийный редизайн Хаба проектов (`ProjectHubComponent` + `WorkspaceManager`)
* **Единый студийный стиль PTs 1.4 (`1080×680`, мин. `880×600`):** три полноразмерные колонки без нижней строки статуса — левый сайдбар `#121315` с брендированной шапкой (`Ico.png` + `PTs 1.4 [Owl]`), центральная лента `#16181c` и правый инспектор `#181a1d` с чёткими `1px` разделителями `#23272f` и скруглениями `2px`.
* **Умный левый сайдбар и разделение действий:** разделы «Все проекты», «Закреплённые», «Шаблоны», пользовательские теги со счётчиками и «Без категории» (с тёмным студийным выделением и `3px` левой акцентной полосой вместо сплошной оранжевой заливки). Глобальные действия `+ Новый проект` (`Ctrl+N`) и `Обзор...` (`Ctrl+O`) вынесены в подвал сайдбара.
* **Живой поиск (`Ctrl+F`) и студийные строки проектов (`62px`):** мгновенный поиск по названию, пути, тегам и запискам сменщика + сохраняемая сортировка (`По дате` / `А–Я`). Каждая строка показывает название, бейдж `TPL`, до 2 компактных чипов тегов, относительную дату (`Сегодня` / `Вчера`), кликабельную векторную звезду закрепления, укороченный путь или бейдж `НЕТ ФАЙЛА` (`MISSING`), а также циановый Drop Zone оверлей при перетаскивании `.ptsh`.
* **«Паспорт шоу» и обновлённый инспектор:** кэшированная в `workspace.xml` (с фоновым неблокирующим сканированием XML) утопленная приборная карточка `#111316` показывает число кью, разбивку Audio / Протоколы (`OSC`/`MIDI`/`RCP`/`Macro`), суммарную длительность аудио, число аудио-шин и бейджи `CART`, `SCRIPT`, `SCHED`. Теги переносятся по строкам с точным измерением ширины; «Записки сменщика» получили автосохранение с индикатором `Сохранено`. Главная кнопка `▶ ОТКРЫТЬ ШОУ` выполнена в стиле транспортной `GO`, а ниже размещены `Папка`, `Экспорт` и `Из шаблона`.
* **Шаблоны спектаклей, оффлайн-защита и надёжность:**
  * Любой проект можно пометить как шаблон (`ПКМ -> Пометить как шаблон`), а кнопка «Из шаблона» предлагает создать новое несохранённое шоу в одном из двух режимов: **Чистая площадка** (аудио-шины, матрица и протоколы без кью) или **Полная копия** (вместе с кью и Карт-машиной).
  * Пропавшие проекты со съёмных/сетевых дисков больше не удаляются молча при старте — они сохраняют все теги и заметки с бейджем `НЕТ ФАЙЛА` и кнопкой `УКАЗАТЬ ФАЙЛ...` (`Relink`).
  * Обновлён баннер `Crash Recovery`: показывает дату/время автосохранения и кнопки `Восстановить` / `Отклонить`.
  * Все асинхронные коллбэки (`PopupMenu`, `AlertWindow`, `FileChooser`, фоновый сканер) переведены на `SafePointer` с отменой при закрытии Хаба.

### [EN] Studio Redesign of Project Hub (`ProjectHubComponent` + `WorkspaceManager`)
* **Cohesive PTs 1.4 Studio Design (`1080×680`, min `880×600`):** three full-height columns — `#121315` sidebar with `Ico.png` + `PTs 1.4 [Owl]` branding, `#16181c` center show feed, and `#181a1d` inspector with `1px` dividers and `2px` corners.
* **Smart Sidebar & Clear Action Hierarchy:** virtual views (`All Projects`, `Pinned`, `Templates`), user tags with item counts, and `Uncategorized` using dark studio selection + `3px` accent strips; global `+ New Project` (`Ctrl+N`) and `Browse...` (`Ctrl+O`) anchored in the sidebar footer.
* **Live Search (`Ctrl+F`) & 62px Studio Show Rows:** instant filtering across name, path, tags, and shift notes + persisted sort mode (`Date` / `A–Z`); rows display title, `TPL` chip, up to 2 compact tag chips, relative timestamp, clickable vector Pin star, compact path or `MISSING` pill, plus a cyan Drop Zone overlay on `.ptsh` drag-and-drop.
* **Show Passport & Upgraded Inspector:** recessed `#111316` telemetry card cached in `workspace.xml` (populated lazily on a background thread) displays total cues, Audio / Protocol breakdown, total audio duration, audio bus count, and `CART` / `SCRIPT` / `SCHED` feature pills; flow-wrapped tag chips; auto-saving Shift Log with `Saved` indicator; emerald `GO`-style `OPEN SHOW` primary button (switching to `RELINK FILE...` when missing) + `Folder`, `Export`, and `Template` utilities.
* **Templates, Offline Protection & Stability:**
  * Mark any show as a template (`Templates` view + `TPL` chip) and launch new unsaved shows via **Clean Venue Setup (No Cues)** or **Full Copy (With Cues & Cart)**.
  * Offline/disconnected projects are preserved in `workspace.xml` with a `MISSING` badge and one-click `Relink File...` (keeping all tags, pin, template flag, and notes).
  * Upgraded `Crash Recovery` banner displays autosave timestamp plus `Recover Session` and `Dismiss` actions.
  * Hardened all async menu, dialog, file-chooser, and background-thread callbacks with `Component::SafePointer`.

---

## [Version 1.4.38] [Owl] — 2026-12-20

### [RU] Тонкая настройка масштаба новой транспортной панели (+5–6%)
* Увеличены пропорции обновлённой нижней панели транспорта на +5–6% для более комфортного попадания в тёмной аппаратной при сохранении компактности и всех визуальных пропорций: общая высота `60px` (`GO`/`PREV`/`NEXT` — `81×42px`, `STOP`/`PAUSE`/`FADE` — `70×36px`, правые LED-тогглы — высота `36px`, таймкод-модуль — `142×44px`, блок `CPU` и мастер-слайдеры — высота `44px`).

### [EN] Transport Bar Scale Fine-Tuning (+5–6%)
* Scaled the redesigned bottom transport console up by ~5–6% for comfortable dark-booth ergonomics while preserving its compact studio proportions: overall height `60px` (`GO`/`PREV`/`NEXT` `81×42px`, `STOP`/`PAUSE`/`FADE` `70×36px`, right LED toggles `36px` tall, Timecode module `142×44px`, `CPU` status & master sliders `44px` tall).

---

## [Version 1.4.37] [Owl] — 2026-12-20

### [RU] Компактный студийный редизайн нижней транспортной панели
* **Компактная консоль (`56px` вместо `74px`):** вся нижняя панель приведена к единой тёмно-графитовой подложке `#16181c` с чётким верхним `1px` разделителем, углами `2px` и освобождением `18px` вертикального пространства для плейлиста.
* **Два чётких размерных класса левого транспорта (`HeaderTransport`):**
  * **Группа запуска и навигации (`GO`, `PREV`, `NEXT`):** единый крупный формат `76×40px` в привычном порядке. `GO` остался единственной насыщенно-зелёной доминантой с armed-дыханием и тактильным откликом; `PREV` и `NEXT` переведены в строгий тёмный графит с циановым верхним акцентом `#00d2ff` и чёткими векторными стрелками.
  * **Группа остановки и паники (`STOP`, `PAUSE`, `FADE`):** отделена вертикальным `1px` разделителем и выполнена в едином компактном формате `66×34px` по центральной оси. Тёмно-тонированный графит с `2px` верхней цветовой полосой и цветной векторной иконкой (`STOP` — красный, `PAUSE` — янтарно-жёлтый, `FADE` — фирменный оранжевый PTs) и лаконичными подписями (полные описания в tooltip).
* **Единый таймкод-модуль:** системные часы и секундомер объединены в один утопленный приборный дисплей `#111316` (`134×42px`, рамка `#2c313a`) с тонким горизонтальным разделителем и живым LED-индикатором хода секундомера.
* **Правые служебные LED-тогглы и телеметрия:**
  * Кнопки `F-WALL`, `SCROLL`, `SCRIPT`, `FILES`, `CART`, `HOME` выстроены в единую компактную строку высотой `34px` (вровень с `STOP`/`PAUSE`/`FADE`), разделены вертикальной линией на режимы шоу `[F-WALL | SCROLL]` и панели `[SCRIPT | FILES | CART | HOME]`, и получили студийный LED-стиль (без суффиксов `: ON/: OFF`; активный `F-WALL` выделяется красной подсветкой и иконкой замка).
  * Индикатор `AudioStatusComponent` (`CPU / Dropouts`) приведён к тому же `2px` утопленному стилю `#111316` высотой `42px`; секция мастер-слайдеров `MASTER VOL` и `PANIC FADE` выровнена по той же высоте с аккуратной типографикой и плавным ховером.

### [EN] Compact Studio Redesign of the Bottom Transport Bar
* **Compact Console Strip (`56px`, down from `74px`):** unified dark `#16181c` recessed backdrop with crisp `1px` top groove/bevel and `2px` studio corners, freeing `18px` of vertical workspace for the playlist.
* **Two Uniform Size Tiers for Transport Controls (`HeaderTransport`):**
  * **Trigger & Navigation Group (`GO`, `PREV`, `NEXT`):** uniform `76×40px` size in the familiar left-to-right order. `GO` remains the single rich emerald primary button with armed cardio pulse; `PREV` and `NEXT` now use sleek dark graphite with cyan `#00d2ff` top accents and crisp vector chevrons.
  * **Playback & Panic Group (`STOP`, `PAUSE`, `FADE`):** separated by a `1px` console divider in a uniform compact `66×34px` format aligned on the horizontal centerline, using dark-tinted graphite with `2px` color-coded top bars and colored vector icons (`STOP` crimson, `PAUSE` amber-yellow, `FADE` signature PTs orange) and clean short labels (full details in tooltips).
* **Unified Recessed Timecode Module:** merged the system clock and stopwatch into a single `#111316` instrument readout (`134×42px`, `#2c313a` border) with a thin hairline divider and a live stopwatch running LED dot.
* **Studio LED Utility Toggles & Aligned Telemetry:**
  * Restyled `F-WALL`, `SCROLL`, `SCRIPT`, `FILES`, `CART`, and `HOME` into a single `34px` row matching `STOP`/`PAUSE`/`FADE`, split by a vertical console divider into `[F-WALL | SCROLL]` and `[SCRIPT | FILES | CART | HOME]` with precision LED indicators (clean labels without `: ON/: OFF`; active `F-WALL` displays a crimson alert fill and mini vector padlock).
  * Updated `AudioStatusComponent` (`CPU / Dropouts`) to `2px` corners and `#111316` recessed styling at `42px` height, matching the Timecode module and the compact 2-row `MASTER VOL` / `PANIC FADE` master controls.

---

## [Version 1.4.36] [Owl] — 2026-12-20

### [RU] PTs SyncLink 2.0: двусторонняя синхронизация, изоляция резерва, анти-split-brain и команды `sync` в консоли
* **Двусторонний протокол 2.0 (`port` + `port + 1`) и анти-split-brain:**
  * Реализован обратный канал ACK/телеметрии (`port + 1`, по умолчанию `7008`) от Standby к Master: Master теперь видит реальное состояние резерва (`MASTER (standby linked, N ms)` / `STANDBY PROJECT MISMATCH` / `STANDBY LINK LOST`), RTT, режим и число активных кью, а также ошибки бинда UDP-порта (`SYNC PORT ERROR`) с автопереподключением.
  * Добавлена защита от **split-brain (`epoch` + `/pts/sync/demote`)**: при ручном или автоматическом `TAKE OVER` новый Master повышает эпоху и отправляет `/pts/sync/demote`; старый Master при получении пакета мгновенно мьютит аудио, останавливает LTC/внешние очереди и переходит в `Standby`.
  * Переработка чанкинга `/pts/sync/cue_xml_chunk`: MTU-безопасные чанки (`1100` символов) с `transferId` и сборкой по индексу `seq` (устойчивость к перестановке и дубликатам UDP-пакетов).
* **Полная изоляция пассивного резерва (`Takeover`) и починка `Double (Twin)`:**
  * Восстановлена событийная рассылка из `LogicEngine` и `MainComponent` (`sendStartCue`, `sendStopCue`, `sendTransportAction`, `sendSelectCue`, `sendSeekCue`, `sendGlobals`) с RAII-гардой `ScopedRemoteAction`.
  * На пассивном Standby строго подавлены утечки внешних протоколов (`OSC`, `MIDI`, `RCP`, `Macros`, `StopFadeSends`), таймкода (`MTC` и независимого `LTC Audio`), `CuePoints`, `Scheduler`, а также заблокировано локальное управление через входящий `OSC`, `WebRemote`, хоткеи, транспорт и `Cart Machine`.
  * В режиме `Double (Twin)` теперь синхронно исполняются **все** типы кью (включая `OSC`, `MIDI`, `RCP`, `Macros`, `Control`, `Wait`, `Group`) без двойных срабатываний.
* **Точное зеркалирование, live-правки и надёжный `Takeover`:**
  * Включена периодическая отправка правок инспектора `flushCueSync()` (~10 Гц); `applyCueParametersFromXml` дополнен всеми 13 полями `Macros Cue`, флагами `ShowTail` (`Reverb`/`Delay`/`TapeStop`), `shufflePlaylist` и отложенным применением `dspRack`/`cuePoints`/`automations` после остановки кью.
  * Расширенный `SyncState`: передаётся точная позиция (`double`), пауза (больше не сбрасывается в начало), `preWait`, фейды/дакинг (`isFadingOut`, `isLevelFade`, `currentLevelGain`), `currentLoop`, `Wait`-таймеры, смена/shuffle треков `Playlist Cue`, `Stopwatch`, кривая `Fade All`, логический микс шин `MasterPatch` и сетка `Cart Machine`.
  * Исправлен `performSyncTakeOver`: учитываются `playbackSpeed`, `endTime`, перенос через границу лупа (`loopCount`), `skipPreWait` при холодном перехвате и проверка `trackIndex` при горячем.
* **Окно настроек и инженерная консоль (`sync` + piped `--console`):**
  * В `SyncLinkSettingsComponent` исправлена активация чекбокса `Auto take over` до нажатия `Apply`, добавлены подсказка портов (`Data`/`ACK`), кнопка `Resync / Ping` и блок живой телеметрии.
  * В `DebugConsoleCommands` добавлена группа команд `sync` (`status`, `stats`, `hash`, `ping`, `role`, `mode`, `target`, `failover`, `resync`, `takeover`, `reset-stats`) с `Tab`-автодополнением и защитой `FedorWall`, а `NativeConsoleBridge` получил поддержку piped `stdin`/`stdout` для автоматического тестирования и скриптов.

### [EN] PTs SyncLink 2.0: Bidirectional Protocol, Passive Standby Isolation, Anti-Split-Brain & `sync` Console Commands
* **Bidirectional Protocol 2.0 (`port` + `port + 1`) & Anti-Split-Brain:**
  * Added Standby → Master ACK/telemetry channel (`port + 1`, default `7008`): Master now displays real-time peer status (`MASTER (standby linked, N ms)` / `STANDBY PROJECT MISMATCH` / `STANDBY LINK LOST`), RTT, peer mute/mode, and UDP port bind errors (`SYNC PORT ERROR`) with auto-retry.
  * Added **split-brain protection (`epoch` + `/pts/sync/demote`)**: promoting Standby increments the epoch and broadcasts `/pts/sync/demote`, causing a recovered old Master to immediately mute audio, stop LTC/external queues, and demote cleanly to `Standby`.
  * Rebuilt `/pts/sync/cue_xml_chunk` with MTU-safe `1100`-char chunks, `transferId`, and indexed `seq` reassembly (immune to out-of-order or duplicate UDP packets).
* **Strict Passive Standby Isolation & Working `Double (Twin)` Mode:**
  * Restored event-driven dispatch from `LogicEngine` and `MainComponent` (`sendStartCue`, `sendStopCue`, `sendTransportAction`, `sendSelectCue`, `sendSeekCue`, `sendGlobals`) guarded by RAII `ScopedRemoteAction`.
  * Suppressed all external leaks on Passive Standby (`OSC`, `MIDI`, `RCP`, `Macros`, `StopFadeSends`, `MTC`, independent `LTC Audio`, `CuePoints`, `Scheduler`) and blocked unsolicited local triggers via incoming `OSC`, `WebRemote`, hotkeys, transport controls, and `Cart Machine`.
  * `Double (Twin)` mode now reliably executes all cue types (`OSC`, `MIDI`, `RCP`, `Macros`, `Control`, `Wait`, `Group`) in lockstep with Master without duplicate triggers.
* **Rich State Mirroring, Live Inspector Sync & Improved Takeover:**
  * Wired `flushCueSync()` at ~10 Hz and updated `applyCueParametersFromXml` with all 13 `Macros Cue` fields, `ShowTail` flags (`Reverb`/`Delay`/`TapeStop`), `shufflePlaylist`, and deferred post-playback re-application of `dspRack`/`cuePoints`/`automations`.
  * Extended `SyncState` with full-precision positions, paused state preservation, `preWait`, fades/ducking (`currentLevelGain`/`fadeRemainingSec`), `currentLoop`, `Wait` countdowns, `Playlist` track/shuffle sync, `Stopwatch`, `masterFadeAllCurve`, logical `MasterPatch` bus mix, and `Cart Machine` grid sync.
  * Fixed `performSyncTakeOver` to honor `playbackSpeed`, `endTime`, loop wrap-around, `skipPreWait` on cold takeover, and playlist `trackIndex` on hot takeover.
* **Settings UI Polish & Debug Console (`sync` + Piped `--console`):**
  * Fixed `Auto take over` toggle enablement before clicking `Apply`, added dual-port hint, `Resync / Ping` button, and live peer telemetry in `SyncLinkSettingsComponent`.
  * Added `sync` command group (`status`, `stats`, `hash`, `ping`, `role`, `mode`, `target`, `failover`, `resync`, `takeover`, `reset-stats`) to `DebugConsoleCommands` with `Tab` completion and `FedorWall` safety, plus redirected pipe `stdin`/`stdout` support in `NativeConsoleBridge`.

---

## [Version 1.4.35] [Owl] — 2026-12-19

### [RU] Встроенная отладочная консоль (`Live Show Log`) и нативный REPL-терминал (`--console`)
* **Движок команд (`DebugConsoleService`):** добавлена потокобезопасная система терминального ввода (выполнение строго на Message Thread без блокировки real-time аудиопотока) с парсером аргументов в кавычках, историей до 200 команд и контекстным `Tab`-автодополнением команд, подкоманд, номеров кью и слотов протоколов.
* **Защита спектакля FedorWall (`ReadOnly` vs `Active`):** безопасные диагностические команды доступны всегда, в том числе во время спектакля под замком FedorWall. Активные/изменяющие команды при включённом FedorWall автоматически блокируются (бейдж `LOCKED >`), с возможностью явного обхода `--force` и обязательной записью аудита (`CMD | FORCE_EXEC`) в лог шоу.
* **4 модуля инженерных команд:**
  * *Диагностика и логи:* `help`, `status`, `sysinfo`, `log tail [N] [cat]`, `log clear`, `clear`, `diag dump [clipboard|desktop]` (единый диагностический отчёт системы, аудио, матрицы, кэша, активных кью, протоколов и последних ошибок).
  * *Аудио-движок:* `audio status`, `audio xrun` (все 6 счётчиков дропаутов), `audio matrix`, `audio cache` (RAM-кэш предзагрузки), `audio reset-xrun`, `audio restart`, `audio pfl [stop|<cue>]`.
  * *Плейлист и кью:* `cue list [filter]`, `cue active`, `cue info <id>`, `cue go/stop/fade/select`, а также быстрые команды `go`, `stop`, `fade`, `pause`.
  * *Внешние протоколы:* `osc status` / `osc send <slot|ip:port> <addr> [args...]`, `midi list` / `midi send <slot> cc|note|pc ...`, `rcp status` / `rcp send <slot> <raw_cmd>`, плюс условный хук `dmx status`.
* **Режим `[Console]` в `Live Show Log` + хоткей `Ctrl + \`` (Ctrl + Ё):** окно `Live Show Log` получило переключатель `[Events Table]` / `[Console]` с моноширинным выделяемым терминалом, фильтр категории `CMD` и постоянную командную строку внизу.
* **Нативный терминал (`PTs.exe --console`):** опциональный запуск с флагом `--console` (или `-c`) подключается к родительскому терминалу PowerShell/CMD или открывает UTF-8 ANSI окно консоли с синхронным зеркалированием ранних логов `AppLogger` и интерактивным вводом команд через `stdin` (также добавлены флаги `--open-log` и `--project <path>`). При обычном запуске системное окно консоли не появляется.

### [EN] Built-in Debug Console (`Live Show Log`) & Native REPL Terminal (`--console`)
* **Command Engine (`DebugConsoleService`):** added a message-thread-safe terminal command engine (zero real-time audio thread locking) with quote-aware argument parsing, 200-entry history, and contextual `Tab` auto-completion for commands, subcommands, cue IDs, and protocol slots.
* **FedorWall Show Protection (`ReadOnly` vs `Active`):** Read-Only diagnostic commands always work even while FedorWall is locked. Active/mutating commands are blocked under FedorWall (`LOCKED >` prompt badge) unless explicitly overridden with `--force` (audited as `CMD | FORCE_EXEC` in ShowLog).
* **4 Engineering Command Groups:**
  * *Diagnostics & Logs:* `help`, `status`, `sysinfo`, `log tail [N] [cat]`, `log clear`, `clear`, `diag dump [clipboard|desktop]`.
  * *Audio Engine:* `audio status`, `audio xrun`, `audio matrix`, `audio cache`, `audio reset-xrun`, `audio restart`, `audio pfl [stop|<cue>]`.
  * *Playlist & Cues:* `cue list [filter]`, `cue active`, `cue info <id>`, `cue go/stop/fade/select`, plus `go`, `stop`, `fade`, `pause`.
  * *External Protocols:* `osc status` / `osc send <slot|ip:port> <addr> [args...]`, `midi list` / `midi send <slot> cc|note|pc ...`, `rcp status` / `rcp send <slot> <raw_cmd>`, and conditional `dmx status` hook.
* **`Live Show Log` Console Mode & `Ctrl + \`` Shortcut:** added `[Events Table]` / `[Console]` toggle with selectable monospace terminal output, `CMD` category filter, and persistent bottom command bar.
* **Native Windows REPL (`--console`):** launching with `--console` / `-c` attaches to the parent terminal or opens a UTF-8 ANSI console window mirroring `AppLogger` entries synchronously (including early boot) with interactive `stdin` command execution (`--open-log` and `--project <path>` flags also added). Normal GUI launches remain console-free.

---

## [Version 1.4.34] [Owl] — 2026-12-19

### [RU] Полировка интерфейса инспектора Macros Cue
* **Штатный вертикальный разделитель:** между колонками `Key / Action` и `Mode / Window` теперь используется стандартный чёрный 2px разделитель (`0xff151618`), полностью совпадающий с остальными вкладками инспектора `Basics`.
* **Компактная вёрстка правой секции:** ширина колонки настроек целевого окна ограничена до `470 px` (больше не растягивается на всю ширину экрана), а все строки выровнены по общей горизонтальной сетке с полями `Q# / Name / Comments`.

### [EN] Macros Cue Inspector Layout Polish
* **Standard Studio Divider:** replaced the hairline divider between the Key/Action and Target/Mode columns with the standard 2px dark divider (`0xff151618`) matching `basicsPage`.
* **Compact Right Column:** capped the target settings column width to `470 px` so it no longer stretches across ultrawide monitors, and aligned rows on the exact `Q# / Name / Comments` vertical grid (`y = 15, 45, 75, 105, 135`).

---

## [Version 1.4.33] [Owl] — 2026-12-19

### [RU] Улучшение фоновой доставки Macros Cue (`Background (PostMessage)`)
* **Автопоиск дочернего окна ввода:** в фоновом режиме (когда `GUITHREADINFO::hwndFocus` равен `NULL`) `MacroEngine` теперь автоматически находит рабочее дочернее окно ввода (`_WwG` в Word, `EXCEL7` в Excel, `paneClassDC` в PowerPoint, `RichEditD2DPT`/`Edit` в Блокноте, `Scintilla` и др.) вместо отправки в внешнюю рамку окна.
* **Пробуждение неактивных фреймворков без кражи фокуса:** перед `WM_KEYDOWN` в неактивное окно отправляются `WM_ACTIVATE(WA_ACTIVE)` и `WM_SETFOCUS`, что позволяет Chromium / WPF / Office обрабатывать входящие фоновые клавиши без переключения фокуса ОС.
* **Реалистичный интервал Tap (`25 мс`):** отпускание `WM_KEYUP` в фоновом режиме теперь отправляется с задержкой 25 мс вместо 0 мс.

### [EN] Improved Background Delivery for Macros Cue (`Background (PostMessage)`)
* **Smart Input Child Window Discovery:** when the target window is unfocused (`GUITHREADINFO::hwndFocus == NULL`), `MacroEngine` now discovers the real visible input child HWND (`_WwG` in Word, `EXCEL7` in Excel, `paneClassDC` in PowerPoint, `RichEditD2DPT`/`Edit` in Notepad, `Scintilla`, etc.) instead of posting to the outer frame.
* **Non-Stealing Focus Priming:** posts `WM_ACTIVATE(WA_ACTIVE)` and `WM_SETFOCUS` before `WM_KEYDOWN` to wake up unfocused WPF / Chromium / Office input handlers without changing OS foreground focus.
* **25 ms Background Tap Spacing:** schedules `WM_KEYUP` 25 ms after `WM_KEYDOWN` to prevent frame-polled apps from coalescing 0 ms press/release pairs.

---

## [Version 1.4.32] [Owl] — 2026-12-19

### [RU] Улучшенный Macros Cue: адресная отправка в окно процесса, фоновый режим, анти-сбой фокуса и Win32-захват
* **Адресная отправка и три режима доставки (на уровне каждого Macros Cue):**
  * **Active Window (Global)** — классический глобальный `SendInput` в текущее активное окно (полная обратная совместимость со старыми проектами).
  * **Background (`PostMessage`)** — отправка оконных сообщений (`WM_KEYDOWN`/`WM_KEYUP` и `WM_APPCOMMAND` для медиа-клавиш) напрямую в целевой `HWND` (или его активный дочерний контрол) без переключения фокуса, в том числе когда окно перекрыто уведомлением Windows или свёрнуто.
  * **Focus & Send** — защита от сбоя фокуса: если целевое окно уже активно, `SendInput` уходит мгновенно без задержки; если фокус сбит уведомлением Windows или окно свёрнуто — PTs автоматически возвращает ему фокус (разворачивая при необходимости) и отправляет клавишу. Опциональный чекбокс **Restore focus** (выкл. по умолчанию) позволяет вернуть фокус обратно в предыдущее окно (например, PTs).
* **Удобный выбор цели и интерактивный захват окна (`Pick`):**
  * Выпадающий список всех запущенных окон с кнопкой обновления (`↻`), кнопка **`Pick`** (захват окна кликом мыши на экране с живым превью под курсором и поглощением клика, чтобы не нажать кнопку в целевой программе; `Esc` / ПКМ — отмена), а также ручные фильтры **Process (`.exe`)**, **Title** (подстрока заголовка) и **Class** (Win32-класс) — в проект сохраняются устойчивые критерии, работающие после перезапуска программ.
* **Точный Win32-захват клавиш и режимы действия:**
  * Захват переведён на временный низкоуровневый хук `WH_KEYBOARD_LL` с сохранением нативных Win32 `VK`, `scanCode` и флага `extended` — корректно работают `F1–F24`, `Numpad`, медиа-клавиши, `Esc`, `Tab`, `Space` и `Ctrl/Alt/Shift/Win`-комбинации независимо от раскладки клавиатуры, не срабатывая в ОС во время обучения.
  * Добавлены режимы действия: **Tap**, **Hold (ms)** (с настраиваемым временем удержания 10–5000 мс), **Key Down Only** и **Key Up Only**.
* **Диагностика, тестирование и пакетное редактирование:**
  * Кнопка **`Test Macro`** прямо в инспекторе для проверки совместимости целевой программы на репетиции.
  * Живой статус цели в инспекторе и на карточке волноформы (**Готово (в фокусе / в фоне)**, **Свёрнуто**, **Не запущено**, **Нужны права Админа (UIPI)**). Если целевой процесс не найден или заблокирован UIPI, макрос безопасно пропускается с записью предупреждения в `AppLogger` (не улетает в чужое окно).
  * Мультивыделение в плейлисте обновляет цель/режим сразу на всех выделенных Macros Cue (сохраняя индивидуальные клавиши каждого кью и поддерживая `Ctrl+Z`/`Ctrl+Y`), а новые Macros Cue автоматически наследуют последнюю настроенную цель.

### [EN] Upgraded Macros Cue: Targeted Window Delivery, Background Mode, Anti-Focus-Loss & Win32 Key Capture
* **Three Per-Cue Delivery Modes:**
  * **Active Window (Global)** — classic global `SendInput` to whichever window currently has focus (100% backward compatible with existing projects).
  * **Background (`PostMessage`)** — posts `WM_KEYDOWN`/`WM_KEYUP` (and `WM_APPCOMMAND` for media keys) directly to the resolved target `HWND` (or focused child control) without stealing focus, even when covered by Windows notifications or minimized.
  * **Focus & Send (Anti-Focus-Loss)** — fast-paths directly to `SendInput` with 0 ms overhead when the target window is already focused; if focus was stolen or the window was minimized, restores/activates the target asynchronously and sends `SendInput`. Includes an optional **Restore focus** toggle (off by default) to return focus back to PTs when desired.
* **Target Window Selection & Interactive Picker (`Pick`):**
  * Running windows dropdown with refresh (`↻`), click-to-capture **`Pick`** button (live hover preview, swallows click so the target app is not accidentally clicked, `Esc` / right-click cancels), plus editable **Process (`.exe`)**, **Title** substring, and **Class** filters persisted across restarts.
* **Win32 Low-Level Key Capture & Key Actions:**
  * Replaced JUCE `keyPressed` capture with a temporary `WH_KEYBOARD_LL` hook storing native Win32 `VK`, `scanCode`, and `extended` flags — fixing `F1–F24`, `Numpad`, media keys, `Esc`, `Tab`, `Space`, and `Win/Alt` combos regardless of keyboard layout.
  * Added **Tap**, **Hold (ms)** (`10–5000 ms`), **Key Down Only**, and **Key Up Only** actions.
* **Diagnostics, Testing & Batch Editing:**
  * Built-in **`Test Macro`** button in the Basics inspector, live status strip & Waveform badge (**Ready**, **Minimized**, **Not Running**, **Admin Required (UIPI)**), and safe abort + `AppLogger` warning when the target is unavailable.
  * Multi-selecting Macros cues batch-updates only the edited fields (preserving each cue's unique key) with full Undo/Redo, and newly created Macros cues inherit the last configured target.

---

## [Version 1.4.31] [Owl] — 2026-12-19

### [RU] Исправления фейдов на лупах, кью-поинтов, оптимизация RCP-фейдов и категории целей триггеров
* **Фейды на зацикленных кью (`F`, `Fade All`, Control / Group / Repeat / Stop-Release):**
  * Расчёт прогресса всех ручных, паник- и управляемых фейдов (включая `TargetDucking` и `Playlist`-кью) переведён на реальное время (`wall-clock`), а зацикленным кью разрешено плавно переходить через границу лупа во время фейда.
  * Исправлен баг, при котором нажатие `F` в конце волноформы луп-кью сбрасывало громкость обратно на 100% при переходе на новый круг и не давало фейду завершиться; в `Fade All` луп-кью больше не обрывается резко на границе файла.
  * Для `Fade Selected` (`F`), Web Remote и Standby Sync исправлено использование кривой затухания `fadeOutCurve`. При достижении конца незацикленного файла во время ручного фейда подавляется ложный запуск `On End`.
* **Флаг `Reload` (`permanentReload`) у кью-поинтов:**
  * При переходе лупа, ручной перемотке (`←`/`→`), переходе по маркерам, клике по волноформе и возобновлении с паузы теперь перевзводятся **только** точки с включённым флагом `Reload`. Одноразовые точки (`Reload` выкл.) больше не срабатывают повторно на следующих кругах лупа и сбрасываются только при полном новом запуске/остановке кью.
* **Плавный интерфейс при многоканальных RCP-фейдах (8+ каналов):**
  * Убрана блокировка UI-потока в `RcpDeviceSlot`: все операции TCP-сокета (`waitUntilReady`, `write`, `read`) выполняются в фоновом потоке полностью вне мьютекса.
  * Команды всех каналов одного тика фейда отправляются единым TCP-батчем под одной блокировкой, добавлено кэширование описаний параметров каталога QL5/TF5, адаптивное замедление шага при накоплении очереди и lock-free опрос входящих ответов.
  * Во время активного RCP-фейда подавляется флуд рутинных `OK`-эхо в мониторе ответов (`ERROR` и `NOTIFY` всегда сохраняются), а обновление `RcpCommandsInspector` переведено на инкрементальную вставку вместо пересборки всего текста.
* **Категории выбора целевого кью для триггеров:**
  * Выпадающие списки выбора целевого кью для `On Start` (`Select/Play Custom`), `On End` (`Select/Play Custom`) во вкладке **Triggers**, в контекстном меню **Cart Machine** и в поле цели **Control**-кью теперь сгруппированы по типам кью (`Audio`, `MIDI`, `OSC`, `RCP`, `Control`, `Playlist`, `Group`, `Wait`, `Macros`, `Memo`) со счётчиком, единообразно с `Cue Points` и `Scheduler`.

### [EN] Loop Fade Fix, Cue Point Reload Fix, Multi-Channel RCP Fade Performance & Categorized Trigger Pickers
* **Wall-Clock Fades on Looped Cues (`F`, `Fade All`, Control / Group / Repeat / Stop-Release):**
  * Switched all triggered fades (including `TargetDucking` and `Playlist` cues) to wall-clock elapsed time and allowed looped cues to wrap seamlessly across loop boundaries while fading out, then stop cleanly without firing `On End`.
  * Fixed the bug where pressing `F` near the end of a looped cue snapped volume back to 100% upon wrapping to `startTime` and looped forever; `Fade All` also no longer cuts looped cues abruptly at the loop boundary.
  * Fixed `Fade Selected` (`F`), Web Remote, and Standby Sync to honor `fadeOutCurve`, and suppressed spurious `On End` actions when a non-looped cue reaches EOF during a manual/panic fade.
* **Cue Points `Reload` (`permanentReload`) Flag on Loop & Seek:**
  * Loop wraps, skip backward/forward, marker jumps, waveform seeks, and mid-track resume now re-arm **only** cue points with `permanentReload` enabled. One-shot points stay triggered across loop iterations and reset only on a fresh cue launch/stop.
* **Lag-Free UI During 8+ Channel RCP Fades:**
  * Eliminated UI-thread mutex contention in `RcpDeviceSlot`: all TCP socket I/O (`waitUntilReady`, `write`, `read`) now executes outside the lock on the worker thread.
  * Batched all channels per fade tick into a single lock/wake + TCP write, cached QL5/TF5 catalog parameter lookups per fade track, added queue-backlog adaptive pacing (~28.5 Hz base), and made engine incoming-sequence polling lock-free.
  * Suppressed routine `OK` echo flooding in the RCP monitor during active fades (while always keeping `ERROR` and `NOTIFY` lines) and switched `RcpCommandsInspector` to incremental text appends.
* **Categorized Cue Target Pickers for Start / End Triggers:**
  * Grouped cue target selection menus by `CueType` (`Audio`, `MIDI`, `OSC`, `RCP`, `Control`, `Playlist`, `Group`, `Wait`, `Macros`, `Memo`) with counts across **Triggers Inspector** (`On Start` / `On End`), **Cart Machine** context menus (`On Start` / `On End` Custom), and **Control Target**, matching `Cue Points` and `Scheduler`.

---

## [Version 1.4.30] [Owl] — 2026-12-16

### [RU] Порядок фокуса по клавише Tab в инспекторе Basics и Script Notes
* **Предсказуемый порядок `Tab` для быстрого нейминга кью:** задан явный порядок фокуса (`ExplicitFocusOrder`): из таблицы плейлиста фокус по `Tab` всегда сначала попадает в **`Q#` (ID)** → **`Name`** → поля **тегов** (`Title` → `Artist` → `Album` → `Composer` → `Genre` → `Year` → `Track #`) → **`Comments`** → **`Script Notes`** (при открытой боковой панели заметок).
* **Оптимизация фокуса в `Script Notes`:** нередактируемые блоки предыдущего и следующего кью больше не перехватывают `Tab` — фокус сразу переходит в поле заметок текущего кью.

### [EN] Deterministic Tab Focus Order for Basics Inspector & Script Notes
* **Fast Cue Naming Tab Order:** assigned explicit focus order so pressing `Tab` from the playlist reliably steps through **`Q#` (ID)** → **`Name`** → **Audio Tags** (`Title` → `Artist` → `Album` → `Composer` → `Genre` → `Year` → `Track #`) → **`Comments`** → **`Script Notes`** (when open), instead of jumping into Tags or Script Notes first.
* **Script Notes Focus Cleanup:** disabled keyboard focus on read-only Previous/Next note blocks so `Tab` goes straight to the editable Current cue note editor.

---

## [Version 1.4.29] [Owl] — 2026-12-16

### [RU] Работа с тегами музыкальных кью, пакетное редактирование и кнопка Swap
* **Панель метаданных во вкладке `Basics` (для Audio-кью):** добавлена встроенная панель просмотра и редактирования тегов с поддержкой полей **Title (Название)**, **Artist (Исполнитель)**, **Album (Альбом)**, **Year (Год)**, **Genre (Жанр)**, **Track # (Трек №)** и **Composer (Композитор)**, а также ленивое мини-превью обложки альбома (только просмотр, без лишней нагрузки на загрузку проекта и RAM).
* **Пакетное редактирование тегов при мультивыделении:** при выделении нескольких Audio-кью совпадающие значения отображаются как есть, а различающиеся — с плейсхолдером `<разные>`. Изменение любого поля применяется только к этому полю у всех выделенных аудио-кью, не затрагивая остальные теги (с полной поддержкой `Ctrl+Z` / `Ctrl+Y`).
* **Кнопка `⇄` (Swap) и режим именования при добавлении:**
  * Рядом с полем `Name` во вкладке `Basics` появилась компактная кнопка **`⇄` (Swap)**, переключающая имя кью между именем файла и названием по тегам (`Исполнитель - Название`, при пустом исполнителе — `Название`, при пустых тегах — имя файла). Работает как для одного, так и для нескольких выделенных аудио-кью с поддержкой Undo/Redo.
  * В режиме «По тегам» редактирование `Artist` или `Title` автоматически обновляет `Name` кью; ручное переименование поля `Name` отключает автосинхронизацию.
  * В **Settings → General** добавлена настройка **«Имя новых аудио-кью»** (`Имя файла` / `По тегам (Исполнитель - Название)`), применяемая при добавлении файлов через Drag & Drop, кнопку добавления, Файловый менеджер и Карт-машину.
* **Безопасное хранение и запись тегов в файлы на диске:**
  * Все правки тегов сохраняются внутри проекта `.ptsh`, не трогая аудиофайлы во время живого шоу.
  * Кнопка **«Записать в файл»** подсвечивается оранжевым при наличии незаписанных правок и атомарно записывает теги обратно в файлы (**MP3** ID3v2.3 UTF-16, **FLAC** Vorbis Comments, **WAV** RIFF INFO + ID3v2, **AIFF** ID3v2, **M4A/MP4/WMA** через Windows PropertyStore) с сохранением обложек и прочих фреймов; играющие в данный момент файлы безопасно пропускаются с итоговым Toast-уведомлением. Для чтения также поддерживаются **OGG / Opus** и видеоконтейнеры.
  * Кнопка **`↻` (Перечитать из файла)** обновляет теги кью с диска (одиночно и пакетно, с Undo/Redo).
  * **Обратная совместимость и Replace Media:** при открытии старых проектов `.ptsh` без сохранённых тегов текстовые метаданные автоматически дочитываются из аудиофайлов (без изменения существующих имён кью); при замене файла (`Replace Media`) теги перечитываются из нового файла.

### [EN] Music Cue Audio Tags, Batch Editing & Name Swap
* **Audio Metadata Panel in `Basics` Inspector (Audio Cues):** added a dedicated tags editor displaying **Title**, **Artist**, **Album**, **Year**, **Genre**, **Track #**, and **Composer**, plus a lazy-loaded miniature album cover art preview (view-only, keeping project load fast and RAM footprint low).
* **Multi-Selection Batch Tag Editing:** when multiple Audio cues are selected, matching values display normally while differing fields show `<multiple>`. Editing any field updates only that field across all selected Audio cues without overwriting untouched metadata (with full `Ctrl+Z` / `Ctrl+Y` Undo/Redo).
* **Swap (`⇄`) Button & Default Import Naming Setting:**
  * Added a compact **`⇄` (Swap)** button next to the `Name` field in `Basics` to toggle cue names between Filename and Tag Display Name (`Artist - Title`, falling back to `Title` or filename). Supports both single and multi-selection with Undo/Redo.
  * While a cue is in Tag Name mode, editing `Artist` or `Title` keeps `Name` automatically synchronized; manually editing `Name` detaches auto-sync.
  * Added **New Audio Cue Name** (`Filename` / `From Tags (Artist - Title)`) in **Settings → General**, respected across Drag & Drop, Open File, File Manager, and Cart Machine imports.
* **Show-Safe Persistence & Explicit Write-to-File:**
  * Tag edits are stored inside `.ptsh` projects so live playback is never interrupted by disk writes.
  * The **Write to File** button highlights in orange when project tags differ from disk and atomically writes tags back to **MP3** (ID3v2.3 UTF-16), **FLAC** (Vorbis Comments), **WAV** (RIFF INFO + ID3v2), **AIFF** (ID3v2), and **M4A / MP4 / WMA** (Windows PropertyStore), preserving embedded artwork and unknown frames while safely skipping any currently playing files with a summary Toast. Read support also covers **OGG / Opus** and video containers.
  * Added **Reload from File (`↻`)** to re-read tags from disk (single or batch, with Undo/Redo).
  * **Backward Compatibility & Replace Media:** opening legacy `.ptsh` projects without saved tags automatically populates text tags from the underlying audio files without altering existing cue names; **Replace Media** refreshes tags from the newly chosen file.

---

## [Version 1.4.28] [Owl] — 2026-12-15

### [RU] Умная автонумерация плейлиста (Auto-Renumber Cues)
* **Раздельные счётчики по типам кью:** автонумерация больше не ведёт общий сквозной счётчик через весь плейлист. Теперь каждый тип кью нумеруется независимо (`A1, A2...`, `P1, P2...`, `W1, W2...`, `M1, M2...`, `MD1, MD2...`, `O1, O2...`, `R1, R2...`, `K1, K2...`, `C1, C2...`). Например, MIDI-кью после трёх аудио-кью получает `MD1`, а не `MD4`.
* **Особые типы и защита ID Карт-машины:**
  * Кью типа `Playlist` получили собственный префикс **`P`** вместо `Q`.
  * Заголовки групп (`Group`) пропускаются и не получают номер (случайный прежний номер очищается).
  * Кью Карт-машины с ID вида **`CM ...`** сохраняют свои идентификаторы нетронутыми при автонумерации.
* **Безопасная нумерация выделенной области (без дубликатов):** при выделении более одной строки (включая дочерние кью свёрнутых групп, попавших в выделение) счётчик каждого типа продолжается от последнего кью этого же типа выше выделения (или с `1`, если выше таких нет) и пропускает все уже занятые ID за пределами выделения.
* **Атомарное обновление всех внутренних ссылок и Undo/Redo:** при перенумерации автоматически обновляются все привязки к переименованным ID — ячейки `Cart Machine`, переходы `OnStart` / `OnEnd` (`Custom`), цели `Control`-кью, триггер-точки на волноформе (`Cue Points`) и события `Scheduler`. Вся операция полностью поддерживается через `Ctrl+Z` / `Ctrl+Y`.
* **Быстрый доступ из контекстного меню:** пункт **Auto-Renumber Cues** добавлен в контекстное меню плейлиста (ПКМ по строкам и по пустому фону таблицы).

### [EN] Smart Per-Type Cue Auto-Renumbering
* **Independent Per-Type Counters:** `Auto-Renumber Cues` now maintains separate counters per cue type (`A`, `P`, `W`, `M`, `MD`, `O`, `R`, `K`, `C`) instead of a single global sequence. For example, a MIDI cue placed after three Audio cues now receives `MD1` instead of `MD4`.
* **Special Cue Types & Cart Machine ID Preservation:**
  * `Playlist` cues now use the dedicated **`P`** prefix instead of falling back to `Q`.
  * `Group` headers are skipped (and any stray ID is cleared).
  * Cart Machine cues with **`CM ...`** IDs are preserved untouched during auto-renumbering.
* **Collision-Free Selection Renumbering:** when multiple rows are selected (including hidden children of collapsed groups inside the selection), each cue type continues from the last cue of the same type above the selection (or `1` if none) while skipping any IDs already used outside the selection.
* **Atomic Reference Updates & Full Undo/Redo:** automatically remaps all internal cue ID references — `Cart Machine` cells, `OnStart`/`OnEnd` custom targets, `Control` cue targets, waveform `Cue Points`, and `Scheduler` events — wrapped in a single `UndoManager` transaction (`Ctrl+Z` / `Ctrl+Y`).
* **Playlist Context Menu Access:** added **Auto-Renumber Cues** directly to the playlist right-click menu (both row and empty-background menus).

---

## [Version 1.4.27] [Owl] — 2026-12-15

### [RU] Полная переработка импорта проектов MultiPlay (`.mpp`)
* **Исправлена логика переходов `<Advance>` и `SecondTrigger`:** устранено смещение enum-значений и неверная трактовка кодов MultiPlay 3. Теперь `No Advance (0)`, `Start Advance (1)`, `Start Play (2)`, `End Advance (3)` и `End Play (4)` (включая кастомные переходы по UID) переносятся точно. `SecondTrigger` корректно маппится на `RepeatAction` (`FadeOut` использует длительность фейда кью, если она задана).
* **Полноценный импорт OSC (`Type 13`) и сетевых патчей (`<Network>`):** все OSC-команды заполняют современный `oscPayload` (поддержка нескольких сообщений с интервалом `Interval`), патчи `<Network><Patch>` (например, `EOS` с IP и портом) автоматически создаются в списке OSC-устройств, а индекс `<Patch>` привязывается к кью.
* **Исправлен импорт MIDI (`Type 6`) и MIDI-патчей (`<MIDI>`):** исправлена ошибка, из-за которой `Program Change (4)` (например, загрузка сцен на Yamaha QL5) импортировался как `Note On`. Теперь поддерживаются все типы команд (`NoteOff`, `NoteOn`, `KeyPressure`, `ControlChange`, `ProgramChange`, `ChannelPressure`), импортируются патчи `<MIDI><Patch>` с автопоиском порта по имени устройства.
* **Поддержка Control-кью (`Type 5`):** вместо заглушек Wait теперь корректно импортируются `StopwatchStart/Pause/Reset`, `TargetGo/Stop/Pause/Resume/Fade`, `StopAll`, `FadeAll` с привязкой целевого UID и `FadeTime`.
* **Полный импорт Playlist-кью (`Type 4`):** переносятся режим перемешивания (`PlayMode` -> `shufflePlaylist`), кроссфейды (`Transition` / `TransitionTime`), длительности треков, громкость (`<Volume>`), фейды, циклы, панорама, скорость и маршрутизация.
* **Аудио-маршрутизация (`<Audio><Patch>` и `<AudioChannel>`):** патчи MultiPlay (например, `Pc1`, `Pc2`, `Pc3`) создают именованные стерео-пары в Аудио Матрице, а `AudioChannel` сохраняется в матрице кью даже для ещё не привязанных (`missing`) аудиофайлов.
* **Расширенный декодер RTF-заметок (CP1251 + Unicode):** корректно расшифровываются кириллические hex-коды `\'xx` (CP1251/CP1252), `\uN`, `\line`, `\tab`, пропускаются таблицы шрифтов/цветов и очищаются двойные XML-сущности `&#xD;`.
* **Хоткеи (Windows VK -> JUCE), Планировщик (`<Schedule>`), HotButtons (`<HotButtons>` -> Карт-машина) и безопасность:**
  * Исправлен маппинг виртуальных клавиш Windows (Numpad 0–9, F1–F12, буквы, спецклавиши) в коды JUCE `KeyPress`.
  * События `<Schedule>` переносятся в Планировщик PTs с точным временем, днями недели и привязкой к целевому кью.
  * `<HotButtons>` с привязанными UID переносятся в Карт-машину.
  * Типизированная нумерация кью (`A`, `P`, `MD`, `O`, `C`, `M`, `W`) с сохранением явных номеров `<Q>`; автоподпись точек кью (`New Cue Point` -> имя целевого кью); автопоиск медиа через `resolveAudioFilePath`; сброс `currentProjectFile` при импорте, чтобы `Ctrl+S` случайно не перезаписал предыдущий `.ptsh`; подробный отчёт об импорте.

### [EN] Major MultiPlay (`.mpp`) Project Importer Overhaul
* **Fixed `<Advance>` & `SecondTrigger` Mapping:** resolved off-by-one enum casts and MultiPlay 3 action semantics. `No Advance (0)`, `Start Advance (1)`, `Start Play (2)`, `End Advance (3)`, and `End Play (4)` (including custom UID jumps) now import accurately. `SecondTrigger` maps cleanly to `RepeatAction` (with `FadeOut` honoring per-cue fade duration).
* **Full OSC (`Type 13`) & Network Patch Import:** populates the active `oscPayload` array (supporting multi-message payloads and `Interval` delays), imports `<Network><Patch>` slots (IP/port) into OSC devices, and binds `<Patch>` indices.
* **Fixed MIDI (`Type 6`) & MIDI Patch Import:** fixed `Program Change (4)` being mis-mapped to `Note On`; now supports all MIDI message types (`NoteOff`, `NoteOn`, `KeyPressure`, `ControlChange`, `ProgramChange`, `ChannelPressure`) and imports `<MIDI><Patch>` device slots with automatic port matching.
* **Control Cues (`Type 5`):** maps Stopwatch (`Start`/`Pause`/`Reset`), target actions (`Go`/`Stop`/`Pause`/`Resume`/`Fade`), `StopAll`, and `FadeAll` with resolved UID targets and fade durations instead of falling back to 0s Wait cues.
* **Full Playlist Cues (`Type 4`):** imports shuffle (`PlayMode`), crossfade (`Transition` / `TransitionTime`), track durations, `<Volume>`, fades, loops, pan, speed, and audio routing.
* **Audio Patch & Bus Routing (`<Audio><Patch>` / `<AudioChannel>`):** creates named stereo bus pairs in the Audio Matrix and preserves per-cue matrix routing even when audio files are initially missing (ready for Relink).
* **Full RTF Notes Decoder (CP1251 + Unicode):** decodes `\'xx` Windows-1251/1252 escapes, `\uN`, `\line`, `\tab`, skips RTF header groups, and cleans up double-escaped `&#xD;` entities.
* **Hotkeys, Scheduler, HotButtons & Safety:** maps Windows VK codes (Numpad, F1–F12, letters, OEM keys) to JUCE `KeyPress` codes; imports `<Schedule>` events into the Scheduler and `<HotButtons>` into the Cart Machine; preserves explicit `<Q>` numbers with typed prefixes (`A`/`P`/`MD`/`O`/`C`/`M`/`W`); enriches generic `"New Cue Point"` labels with target cue names; auto-heals audio paths; detaches `currentProjectFile` on import so `Ctrl+S` never overwrites an open `.ptsh`; shows a detailed import summary.

---

## [Version 1.4.26] [Owl] — 2026-12-14

### [RU] Фикс центровки стрелки инспектора
* **Стрелка открытия инспектора (`^`) всегда по центру окна.** Открытие Карт-машины или боковых панелей больше не смещает стрелку инспектора относительно центра экрана и часов транспорта.

### [EN] Fixed Inspector Toggle Arrow Centering
* **Window-Centered Inspector Toggle Arrow (`^`).** Opening the Cart Machine or side panels no longer shifts the bottom inspector toggle arrow off-center from the transport clock.

---

## [Version 1.4.25] [Owl] — 2026-12-13

### [RU] Баланс насыщенности ячеек Карт-машины
* **Спокойная студийная насыщенность ячеек Карт-машины.** Снижена насыщенность цветных и базовых ячеек примерно на 28% и смягчён градиент яркости для более комфортной работы в тёмной рубке.

### [EN] Cart Machine Pad Saturation Balance
* **Toned Studio Pad Saturation.** Reduced custom and cue-type pad color saturation by ~28% with a slightly calmer brightness gradient for comfortable dark-booth operation.

---

## [Version 1.4.24] [Owl] — 2026-12-13

### [RU] Полировка Карт-машины и инлайн-редактор Планировщика
* **Карт-машина — визуал, меню и авто-ID:**
  * Контекстное меню ПКМ по ячейке теперь открывается ровно от курсора мыши (убрано смещение к краю ячейки).
  * Заливка цветных ячеек стала значительно насыщеннее (глубокий цветовой градиент + контрастная яркая рамка и подсветка).
  * Название кьюшки в ячейках центровано по горизонтали и вертикали и плавно масштабируется от размера ячейки (`10–24 px`).
  * В пустых ячейках оставлен минималистичный масштабируемый символ **`+`** вместо `+ add`.
  * Автоматически присваиваемый ID для кьюшек без ID и файлов из проводника теперь использует заглавные буквы **`CM 1`**, **`CM 2`** и т.д.
* **Планировщик — интерактивные инлайн-строки без модальных окон и ПКМ от курсора:**
  * Исправлено позиционирование контекстного меню ПКМ в Планировщике (и на строках, и по пустому фону меню теперь всегда появляется прямо у курсора).
  * Убрано отдельное модальное окно настройки события: кнопка **`+ Add Event`** сразу добавляет интерактивную строку в список и раскрывает её на месте.
  * В свёрнутой строке в 1 клик работают переключатель `ON/OFF`, кликабельные дни недели `M–S`, выбор целевой кью (категоризированное меню у курсора) и `▶ Run Now`.
  * Клик по времени/названию или стрелке `▾` раскрывает встроенный редактор прямо в строке: три инлайн-поля `HH : MM : SS` (поддерживают ввод цифр, колесо мыши и стрелки `↑/↓`), кнопка `+1m`, поле названия, выпадающий выбор целевой кью, пресеты дней (`All` / `Wk` / `End`), кнопки `OK` и удаления. Хронологическая сортировка выполняется по завершении ввода (`OK` / `Enter` / сворачивание), чтобы строка не прыгала во время редактирования.

### [EN] Cart Machine Polish & Inline Accordion Scheduler
* **Cart Machine — Visuals, Cursor Menu & Uppercase `CM` IDs:**
  * RMB context menu on cells now spawns precisely at the mouse cursor instead of offset to the pad edge.
  * Custom cell colors now render with rich, saturated full-pad gradients and vibrant borders.
  * Cue names are centered both horizontally and vertically and scale smoothly with cell dimensions (`10–24 px`).
  * Empty cells now display a clean, scaled **`+`** symbol instead of `+ add`.
  * Auto-assigned Cart Machine cue IDs now use uppercase **`CM 1`**, **`CM 2`**, etc.
* **Scheduler — Dialog-Free Inline Accordion Rows & Cursor RMB Menus:**
  * Fixed Scheduler RMB menus (both row menu and empty-background menu) to open precisely at the mouse cursor.
  * Replaced the modal event dialog with interactive accordion rows inside the Scheduler list: clicking **`+ Add Event`** immediately inserts and expands a live inline row.
  * Collapsed rows support 1-click `ON/OFF`, clickable `M–S` day pills, categorized Target Cue picker at cursor, and `▶ Run Now`.
  * Clicking time/description or the expand chevron opens inline controls right inside the row (`HH : MM : SS` numeric boxes with scroll-wheel and arrow stepping, `+1m`, description editor, categorized target cue selector, `All / Wk / End` day presets, `OK`, and Delete), sorting chronologically on commit so the row never jumps while typing.

---

## [Version 1.4.23] [Owl] — 2026-12-12

### [RU] Окно Карт-машины (`Ctrl+T`) и унификация OSC Toggle / Fade
* **Выдвижная студийная панель Карт-машины (`CartMachineComponent`).** Открывается по `Ctrl+T` (хоткей настраивается в `Global Settings -> Hotkeys`), через пункт меню `View -> Карт-машина` или компактную кнопку `CART` в нижней панели транспорта.
  * **Стыковка Left / Right и ресайз.** Панель плавно выезжает слева или справа, сдвигая плейлист и инспектор; кнопка перекрепления `⇄ L / R ⇄` в шапке мгновенно переносит панель на противоположную сторону экрана (с автосворачиванием конкурирующей панели на этой стороне). Внутренний разделитель позволяет менять ширину (`280–760px`), ширина и сторона сохраняются глобально.
  * **Настраиваемая сетка (`1..8` колонок × `1..10` строк, по умолчанию `4×4`).** При уменьшении размера скрытые ячейки сохраняют привязки и цвета на случай обратного расширения. Сетка и ячейки сохраняются в файле проекта (`.ptsh`).
  * **Добавление кьюшек и авто-ID `cm x`.** Клик по пустой ячейке `+ add` открывает пикер с поиском по ID/названию среди функциональных кьюшек с ID. Поддерживается **Drag & Drop** из плейлиста, Файлового менеджера, проводника Windows и перестановка ячеек внутри карт-машины:
    * Кьюшка из плейлиста без ID при перетаскивании автоматически получает уникальный ID `cm x` и остаётся на своей позиции в плейлисте.
    * Аудио/видеофайлы, перетащенные из проводника Windows или Файлового менеджера, автоматически добавляются в конец плейлиста с уникальными ID `cm x` (с поддержкой `Ctrl+Z`) и привязываются к ячейкам.
    * При переименовании ID в инспекторе или через `Auto-Renumber` привязки в ячейках обновляются автоматически; при удалении кьюшки или очистке ID ячейка отображается в статусе `UNLINKED`.
  * **Запуск, `Repeat Action` и `F-WALL`.** ЛКМ по ячейке полностью дублирует запуск кьюшки из плейлиста (триггеры, Pre/Post-Wait, Cue Points, `On Start`/`On End`, `Repeat Action` при повторном клике), не сбивая текущее выделение в плейлисте; `Ctrl+ЛКМ` / средняя кнопка — принудительный `Stop`. В режиме `F-WALL` запуск и перекрепление Left/Right продолжают работать, а редактирование заблокировано.
  * **Контекстное меню ПКМ с синхронизацией в инспекторе.** Быстрая настройка `On Start` и `On End` (включая подменю целей `Select Custom` / `Play Custom`), inline-захват и очистка `Hotkey` прямо на ячейке, `Repeat Action`, выбор цвета ячейки (10 студийных пресетов + цвет типа кью), `Select in Playlist`, `Change Cue...` и `Clear Cell`. Все изменения параметров кью идут через `UndoManager`, обновляют инспектор, плейлист и `SyncLink`.
  * **Прогресс-бар и состояние Toggle / Fade.** Внизу каждой активной ячейки отображается тонкий прогресс-бар (`Audio`, `Playlist`, `Wait`, `Pre/Post-Wait`, `MIDI/RCP/OSC Fade`) с обратным отсчётом и предупреждением на последних 5 секундах, а для команд с Toggle — светофор `[OFF | ON]`.
* **Единое отображение OSC Toggle и OSC Fade в плейлисте.** В `CueItem`, `LogicEngine` и `PlaylistComponent` добавлены живой прогресс-бар фейда, таймер обратного отсчёта в колонке `Duration`, теги `FADING ON / FADING OFF / FADING` и двухпозиционный светофор `[OFF | ON]` для OSC-кью (полностью единообразно с MIDI и RCP).

### [EN] Cart Machine Panel (`Ctrl+T`) & Unified OSC Toggle / Fade Display
* **Slide-Out Studio Cart Machine (`CartMachineComponent`).** Toggle via `Ctrl+T` (customizable in `Global Settings -> Hotkeys`), `View -> Cart Machine`, or the `CART` button in the bottom transport bar.
  * **Left / Right Docking & Resizable Splitter.** Slides out from either edge pushing the playlist/inspector; header `⇄ L / R ⇄` button swaps docking sides on the fly (auto-collapsing competing sidebars on the target side). Inner-edge splitter resizes width (`280–760px`), persisted globally alongside dock side.
  * **Customizable Grid (`1..8` cols × `1..10` rows, default `4×4`).** Shrinking preserves hidden cell bindings/colors when expanded back. Grid layout, cell bindings, and custom colors are saved in `.ptsh` project files.
  * **Searchable `+ add` Picker & Smart Drag & Drop (`cm x` Auto-ID).** Clicking `+ add` opens a searchable cue picker of functional cues with IDs. Supports Drag & Drop from Playlist, Studio File Browser, Windows Explorer, and internal cell swapping:
    * Dragging a functional playlist cue without an ID auto-assigns a unique `cm x` ID while keeping its playlist position intact.
    * Dragging audio/video files from Windows Explorer or File Browser appends new audio cues to the end of the playlist with unique `cm x` IDs (Undo-capable) and binds them starting at the target cell.
    * Renaming cue IDs in the Inspector or via `Auto-Renumber` keeps cart bindings in sync; deleted/cleared IDs display as `UNLINKED`.
  * **Full Playback Parity & `F-WALL` Show Safety.** LMB duplicates playlist/hotkey cue launch (triggers, Pre/Post-Wait, Cue Points, `On Start`/`On End`, and `Repeat Action` on re-click) without disturbing playlist cursor selection; `Ctrl+LMB` / Middle-click stops the cue. Live firing and Left/Right swap remain active in `F-WALL` mode while editing is locked.
  * **RMB Quick-Edit Menu Synced with Inspector.** Configure `On Start`, `On End` (including `Select/Play Custom` target pickers), inline `Hotkey` capture/clear, `Repeat Action`, custom studio `Cell Color`, `Select in Playlist`, `Change Cue...`, and `Clear Cell` — all cue edits go through `UndoManager` and immediately sync Inspector, Playlist, and `SyncLink`.
  * **Bottom Progress Bar & Toggle/Fade Indicators.** Active cells show a sleek 4px bottom progress bar (Audio, Playlist, Wait, Pre/Post-Wait, MIDI/RCP/OSC Fade) with remaining time and 5-second warning tint, plus an `[OFF | ON]` toggle pill.
* **Unified OSC Toggle & Fade Visualization in Playlist.** Added runtime OSC fade progress tracking in `CueItem` / `LogicEngine` and rendered the `[OFF | ON]` traffic light, fade progress bar, duration countdown, and `FADING` status badges in `PlaylistComponent` matching MIDI and RCP.

---

## [Version 1.4.22] [Owl] — 2026-12-12

### [RU] Редизайн и ускорение боковой панели (`Ctrl+F`)
* **Единая студийная оболочка с ресайзом (`260–520px`).** Боковая панель Файлов / Библиотеки / Планировщика приведена к тёмной студийной палитре программы (`0xff121315` / `0xff181a1d` / `0xff222529`), получила плавный ресайз за правый край с сохранением ширины в `settings.xml`, плоские вкладки с векторными иконками и быстрое переключение `Ctrl+1` / `Ctrl+2` / `Ctrl+3`. При открытии по `Ctrl+F` фокус не перехватывается из плейлиста (безопасный `Space / GO` на спектакле); фокус в поиск — по клику или `Ctrl+Shift+F`, выход по `Esc`.
* **Новый студийный Файловый Менеджер (`StudioFileBrowser`).** Полностью заменён устаревший стоковый `juce::FileBrowserComponent`:
  * Кликабельные «хлебные крошки» пути (breadcrumbs) с быстрым выбором дисков, кнопки `←` Назад / `↑` Вверх / `⟳` Обновить / `+ Папка` / `Показать в проводнике`.
  * Панель чипов закреплённых папок + динамический чип **`Project`** для мгновенного перехода в папку текущего шоу.
  * Мгновенный поиск по имени + чипы фильтра типов (`All` / `Audio` / `Video` / `Show`).
  * Быстрый список файлов с цветными форматными бейджами (`WAV`, `MP3`, `FLAC`, `MP4`, `PTSH`) и размером файла, мультивыделением и **Drag-and-Drop** напрямую в нужную строку или группу плейлиста.
  * Нижний студийный **PFL-док**: `Play/Stop`, тумблер `AUTO` (автопрослушка по клику), имя файла, время/длительность, кликабельная полоса прогресса для перемотки и кнопка `+ Add to Show` (с подсчётом выбранных файлов).
* **Обновлённая Библиотека кью (`CueLibraryPage` + `LibraryManager`).**
  * Расширенный формат пресетов с автоматическим извлечением метаданных (тип кью, цвет, количество кью в `CUE_BUNDLE`, краткое описание файла/команды) и реальным сохранением пустых категорий в `library.xml` (создание, переименование, удаление).
  * Мгновенный поиск, фильтр категорий со счётчиками, информативные карточки с цветной полосой и бейджем типа (`AUDIO`, `OSC`, `RCP`, `MIDI`, `BUNDLE ×N`), **Drag-and-Drop** пресета прямо в плейлист и быстрая кнопка **`+ Save Selected`** прямо в панели.
* **Живой Планировщик (`SchedulerPage` + `SchedulerEventDialog`).**
  * Живой статус-бар с главным тумблером `ARMED / DISARMED`, системными часами и обратным отсчётом до ближайшего события (`NEXT: HH:MM:SS ...`).
  * Карточки событий с 7 компактными индикаторами дней недели (`M–S`), подсветкой сегодняшнего дня, бейджами `NEXT` / `DONE`, проверкой существования целевого `Q#` (предупреждение `missing`, если кью удалено), и кнопкой быстрого тест-запуска **`▶` (Run Now)**.
  * Компактное меню `⋯` для `.ptsev` библиотек и массовых действий (`Enable All` / `Disable All`).
  * Обновлённый студийный диалог события с быстрыми пресетами дней (`Everyday` / `Weekdays` / `Weekends`), кнопкой `+1m` и категоризированным выбором целевого кью (как в Cue Points). Исправлен баг добавления пустого события при нажатии `Cancel`.

### [EN] Sidebar (`Ctrl+F`) Studio Redesign & Speed Upgrade
* **Resizable Studio Shell (`260–520px`).** Unified the Files / Library / Scheduler sidebar with the dark studio palette (`0xff121315` / `0xff181a1d` / `0xff222529`), added right-edge drag resizing persisted in `settings.xml`, flat vector-icon tabs with `Ctrl+1/2/3` quick switching, and show-safe focus behavior (`Ctrl+F` keeps `Space / GO` live; `Ctrl+Shift+F` focuses search; `Esc` returns focus to playlist).
* **Custom Studio File Browser (`StudioFileBrowser`).** Replaced the legacy stock `juce::FileBrowserComponent` with a fast custom browser featuring clickable path breadcrumbs + drive switcher, pinned folder chips + dynamic **`Project`** folder chip, instant search + `All / Audio / Video / Show` filter chips, color-coded format badges + file sizes, direct **Drag-and-Drop** into any playlist row or group, and a compact bottom **PFL Audition Dock** (Play/Stop, `AUTO` click-preview toggle, track name, elapsed/total time, seekable progress bar, and smart `+ Add to Show` / `Open Project` action button).
* **Upgraded Cue Library (`CueLibraryPage` + `LibraryManager`).** Added instant search, category filter with counts, persistent empty categories in `library.xml` (create/rename/delete), rich preset cards with cue-type accent stripe, `AUDIO / OSC / RCP / MIDI / BUNDLE xN` badge, category pill, and content summary, direct **Drag-and-Drop** into the playlist, and a **`+ Save Selected`** button right inside the panel.
* **Live Scheduler & Studio Event Dialog (`SchedulerPage` + `SchedulerEventDialog`).** Added a live status header (`ARMED / DISARMED` toggle, system clock, live `NEXT` event countdown), event cards with 7 day-of-week pills, missing target `Q#` warning, `NEXT` / `DONE` status badges, and one-click **`▶` Run Now** test trigger. Upgraded `SchedulerEventDialog` with day presets (`Everyday / Weekdays / Weekends`), `+1m` quick time button, categorized Target Cue menu, and fixed the bug where clicking `Cancel` on new event creation left an empty event behind.

---

## [Version 1.4.21] [Owl] — 2026-12-12

### [RU] Улучшения и исправления
* **Пустые новые RCP / OSC / MIDI кью.** Убрано автодобавление двух тестовых команд при создании `OSC` и `RCP` кью (новые кью создаются чистыми, без лишних шаблонных строк).
* **Актуальная OSC-команда на волноформе.** Волноформа теперь отображает реальную первую команду из инспектора `OSC` (`адрес + аргументы`) и мгновенно перерисовывается при редактировании команд вместо устаревшего `/ch/01/mix/on`.
* **Исправление кодировки в `Send/Band` (OSC X32).** Убраны «кракозябры» (`â□□`) в неактивном поле `Send/Band` за счёт корректного UTF-8 декодирования `—`.
* **Удобный ползунок громкости фейдера (RCP и OSC X32).** В ячейке `Value` для фейдерных параметров `RCP` (вместо выпадающего списка из 101 пункта) и `OSC X32` (`Fader` / `Send Level`) добавлен горизонтальный ползунок `LinearBar` со встроенным ручным вводом числа по двойному клику и живым отображением значения в `dB` справа.
* **Очистка Live Log от спама консоли QL5 (RCP) и расширенный буфер.** Входящие `NOTIFY`/`OK`/`REPLY` возвраты от консоли больше не засоряют общий Live Log и не дублируются из `LogicEngine::pollRcpIncoming()` (в Live Log остаются исходящие команды `Sent`, ошибки `ERROR` и статусы подключения; сырые ответы по-прежнему доступны в мониторе RCP-инспектора). Буфер истории `AppLogger` и `LogViewer` увеличен до 25 000 записей.
* **Счётчик количества кью под плейлистом.** В полосе под плейлистом (справа на одной линии со стрелкой сворачивания инспектора) добавлен ненавязчивый приглушённый индикатор `Cues: N`.

### [EN] Improvements & Fixes
* **Clean New RCP / OSC / MIDI Cues.** Removed the two pre-populated test commands when creating new `OSC` and `RCP` cues.
* **Live OSC Command Display on Waveform.** `WaveformComponent` now displays the actual first command (`address + arguments`) from `oscPayload` and repaints immediately on edits instead of showing a stale `/ch/01/mix/on`.
* **Fixed `Send/Band` Encoding Glitch (OSC X32).** Fixed garbled UTF-8 em-dash (`â□□`) in disabled `Send/Band` cells using explicit `juce::String::fromUTF8`.
* **Inline Fader Slider + Double-Click Input (RCP & OSC X32).** Replaced the 101-item RCP fader dropdown and X32 `Fader`/`Send Level` preset box with a `LinearBar` horizontal slider supporting drag, scroll wheel, double-click numeric entry, and live `dB` readout.
* **Filtered RCP Console Echoes in Live Log & Larger History Buffer.** Stopped logging incoming RCP `NOTIFY`/`OK`/`REPLY` echoes to `AppLogger` (retaining outgoing `Sent`, `ERROR`, and connection logs; raw echoes remain in the RCP Inspector monitor), removed duplicate `RCP_IN` logging in `LogicEngine::pollRcpIncoming()`, and expanded `AppLogger`/`LogViewer` history capacity to 25,000 entries.
* **Subtle Playlist Cue Counter.** Added a muted `Cues: N` indicator in the strip below the playlist aligned with the inspector toggle arrow.

---

## [Version 1.4.20] [Owl] — 2026-12-12

### [RU] Новые возможности и исправления
* **Светофор устройств I/O (`NET / MIDI / RCP`) и сессионный мьют для прогонов.** В верхней панели рядом с индикаторами `Sync` и `System Status` добавлены три компактных индикатора `NET`, `MIDI`, `RCP`. Клик по любому из них открывает окно управления со списком всех OSC Out/In, MIDI Out/In и RCP устройств и тумблерами `ON/OFF` (плюс быстрые кнопки `All ON` и `Mute Outputs`). Состояние `OFF` действует временно в рамках сессии (автоматически сбрасывается в `ON` при загрузке/создании проекта), позволяя проверять плейлист на репетиции без отправки команд на световой или звуковой пульт.
* **Точные Start / End поинты и синхронизация волноформы.** В `MediaFoundationAudioReader` добавлена обрезка pre-roll семплов по presentation timestamp после `SetCurrentPosition()`, устранившая опоздание атаки при старте сжатых файлов (MP3/M4A/WMA) относительно визуального Start Point. Унифицирован источник длины трека (`getReliableTotalLength()`) во всех слоях `WaveformComponent`, уменьшен ранний срез `endTime` с 50 мс до 5 мс, исправлен `Shift+ЛКМ` при пустом `endTime`, обновление позиции транспорта при изменении `startTimeSlider` и соблюдение `endTime` в PFL Audition.
* **Улучшенный выбор целевой кью в Cue Points.** Выпадающий список целевых кью теперь всегда синхронизируется с актуальным плейлистом при открытии (исправлены устаревшие ID) и сгруппирован по категориям типов кью (`Audio`, `MIDI`, `OSC`, `RCP`, `Control`, `Playlist`, `Group`, `Wait`, `Memo`, `Macros` — показываются только непустые категории с ID).
* **Остановка таймкода (LTC/MTC) при остановке трека.** LTC-генератор теперь автоматически останавливается при естественном завершении аудио-кью, окончании фейдаута, `Stop Selected` и `Pause Selected` (если не воспроизводится другая кьюшка с генерацией таймкода), не отправляет таймкод во время `tailTapeStop` и корректно ресинхронизируется при повторном запуске.
* **Протокол RCP (Yamaha QL5/TF5) в StopSend / FadeSend.** В `StopFadeSendsInspector` добавлен протокол `RCP` с выбором целевого RCP-устройства, каталогом параметров Yamaha QL5/TF5 (Scene, Fader, Mute, DCA и др.) и режимом `Raw / Custom RCP`, а также сериализацией в проект и учётом сессионного мьюта светофора.
* **Инспекторы OSC / MIDI / RCP — выделение и копирование строк.** Все текстовые ячейки переведены на модель `DoubleClickTextEditor`: одинарный клик только выделяет строку (сразу работают `Ctrl+C`, `Ctrl+X`, `Ctrl+V`, `Delete`, `Ctrl+Z` и ПКМ-меню), а двойной клик активирует редактирование текста. В контекстное меню `MidiCommandsInspector` добавлены `Cut` и `Paste`, убран дублирующийся `KeyListener`.
* **Расширенное покрытие Undo (`Ctrl+Z`).** Добавлена поддержка отмены для всех захватов и ручного ввода триггеров (`Hotkey`, `MIDI Trigger` + фильтры устройства/канала, `OSC Trigger`, `Macro Key`), отмены режима захвата MIDI/OSC по `Escape` и при смене строки, а также Undo для `Repeat Action`, `Loop Count`, `On Start / On End` (+ targets) и кривых фейдов.
* **Диалог закрытия «Save and Exit» и «Save and Return».** Добавлена третья кнопка «Save and Exit» при выходе с несохранёнными изменениями и «Save and Return» при возврате в Hub (для новых проектов открывается `Save As`, отмена которого отменяет выход).
* **Настройка режима запуска в Global Settings.** Добавлен выбор поведения при старте программы (`Project Hub` / `New Project` / `Last Project`) с фолбеком в Hub, если последний проект не найден, и исправлено чтение `settings.xml` в `Main.cpp`.

### [EN] New Features & Fixes
* **Device I/O Traffic Light (`NET / MIDI / RCP`) & Rehearsal Mute.** Added 3 compact status pills (`NET`, `MIDI`, `RCP`) in the top bar next to `Sync` and `System Status`. Clicking opens a quick session `ON/OFF` popup for all OSC Out/In, MIDI Out/In, and RCP slots (plus `All ON` / `Mute Outputs`). Mutes automatically reset to `ON` on project load/new for live-show safety.
* **Sample-Accurate Start/End Points & Waveform Alignment.** Trimmed Media Foundation keyframe pre-roll samples by presentation timestamp after `SetCurrentPosition()`, fixing late attack playback on MP3/M4A/WMA cues relative to visual waveform Start Points. Unified `getReliableTotalLength()` across `WaveformComponent`, tightened `endTime` stop margin from 50 ms to 5 ms, fixed Shift+Click when `endTime == 0`, fixed `startTimeSlider` bounds/repositioning, and enforced `endTime` during PFL Audition.
* **Live & Categorized Cue Points Target Selector.** Target cue dropdown now always syncs with the live playlist on open (fixing stale cue IDs) and groups cues into submenus by `CueType` (showing only non-empty categories with IDs).
* **Automatic Timecode Stop on Track End/Stop.** LTC now stops automatically on natural track end, fade-out completion, `Stop Selected`, and `Pause Selected` (unless another cue is actively generating timecode), pauses during `tailTapeStop`, and resyncs cleanly on restart.
* **RCP Protocol in StopSend / FadeSend.** Added Yamaha QL5/TF5 `RCP` protocol support to `StopFadeSendsInspector`, `CueData`, `ProjectManager`, and `LogicEngine` with both guided catalog selection and Raw/Custom command mode.
* **Double-Click Cell Editing & Reliable Row Copy/Paste (OSC / MIDI / RCP).** Switched all OSC/MIDI/RCP table text cells to `DoubleClickTextEditor` (single click selects row & keeps `Ctrl+C`/`X`/`V`/`Del` working; double click edits text). Added Cut/Paste to MIDI context menu and removed duplicate `KeyListener`.
* **Expanded Undo (`Ctrl+Z`) Coverage.** Added undoable transactions for Hotkey, MIDI Trigger (capture/manual/filters/clear), OSC Trigger, Macro Key capture, `Repeat Action`, `Loop Count`, `On Start / On End` (+ targets), and fade curves, plus `Escape`/row-change cancellation for MIDI/OSC capture.
* **«Save and Exit» & «Save and Return» Dialogs.** Added 3-button unsaved changes prompts for exiting the app and returning to Hub (with Save As support for unnamed projects).
* **Startup Mode in Global Settings.** Added `On Startup` option (`Project Hub` / `New Project` / `Last Project`) in `SettingsDialog` and `Main.cpp` (also fixed `Main.cpp` reading `settings.xml` instead of `global_settings.xml`).

---

## [Version 1.4.17] [Owl] — 2026-12-09

### [RU] Устойчивое завершение показа
* **Упорядочено завершение фоновых потоков и сетевых соединений.** RCP worker теперь прерывается закрытием сокета до ожидания завершения; подключения по hostname больше не удерживают UI при медленном DNS. Audio preload, prestage, общий аудиопоток, OSC, MIDI и RCP останавливаются до освобождения кью. Закрытие окна во время возврата в Hub не прерывает переход.
* **Защищены от обращения к удалённым компонентам отложенные задачи Hub и File Manager.**


## [Version 1.4.16] [Owl] — 2026-12-09

### [RU] Исправлено и улучшено (MIDI Аудит)
* **Полностью восстановлена работа глобальных кнопок и фейдеров MIDI-контроллеров (Akai и др.) после `MIDI Learn`.** Устранён вызов устаревших неактивных виджетов `MainComponent` — все транспортные команды (`GO`, `STOP ALL`, `PAUSE ALL`, `FADE ALL`, `PREV`, `NEXT`, `Master Volume`, `Panic Fade`) теперь напрямую управляют живой панелью `HeaderTransport` (заодно исправлена команда OSC `/volume/master`).
* **Расширенный `MIDI Learn` (Note On + CC + MIDI-канал + сброс).** Все 10 глобальных кнопок транспорта и навигации теперь обучаются как на ноты (`Note On`), так и на сервисные `CC`-клавиши контроллеров Akai (с детектором нажатия `>= 64`), сохраняют MIDI-канал (клик по назначению позволяет выбрать `Omni` или конкретный канал `1..16`), снабжены кнопкой быстрой очистки `[X]` и безопасно откатываются при нажатии `Cancel`.
* **Строгая изоляция `[MASTER]` контроллера и работа нескольких MIDI-устройств одновременно.** При отключении USB у основного Master-контроллера второстепенные MIDI-входы (педали, триггеры от пультов) больше не перехватывают управление глобальным транспортом. Устранён конфликт захвата чужих портов и перезаписи GUID при горячем переподключении нескольких контроллеров; добавлены hotplug-переподключение и честная индикация `Connected / Offline` для выходных MIDI-портов, а также контроль отвала MIDI In/Out в системном светофоре.
* **Точный захват и защита от дребезга триггеров отдельных кью.** Исправлена индексация выбранных строк при свёрнутых группах для захвата/очистки MIDI- и OSC-триггеров, добавлена защёлка переднего фронта для CC-триггеров кью (`< 64 -> >= 64`) и блокировка локальных срабатываний на ведомом узле SyncLink (`Read-Only`).
* **Стерильная чистота исходящего MIDI-потока на световые консоли.**
  * Исправлен аппаратный 2 мс пейсинг пакетов в `MidiDeviceSlot::SenderThread` (разделены события пробуждения очереди и остановки потока), что исключает склейку и потерю байтов в переходниках USB-DIN (CH345 и др.) при пачках команд.
  * Отключена автоматическая привязка MTC к первому выходному слоту по умолчанию (`timecodeMidiDeviceIndex = -1`, пока порт явно не отмечен галочкой `Use for Timecode Output (MTC)`). Генератор MTC приведён к стандарту MMA (4 Quarter-Frame на кадр в непрерывном цикле `0..7` с учётом стартового кадра `tcGenF` и без паразитных `Full-Frame SysEx` на ходу).
  * В режиме `Fade` у MIDI-кью дискретные команды `Note On`, `Note Off` и `Program Change` исключены из 33 Гц интерполяции (отправляются однократно), а `Note On` с `velocity = 0` передаётся явным `Note Off (0x8n)`, исключая моргание экзекьюторов на световом пульте.
  * При остановке или перезапуске MIDI-кью ожидающие в очереди парные команды `Note Off` гарантированно досылаются в порт, предотвращая «залипание» кнопок Flash/Bump на световой консоли.

### [EN] Fixed & Improved (MIDI Subsystem Overhaul)
* **Restored Global MIDI Transport buttons and faders after `MIDI Learn` (Akai & all controllers).** Routed `GO`, `STOP ALL`, `PAUSE ALL`, `FADE ALL`, `PREV`, `NEXT`, `Master Volume`, and `Panic Fade` directly to `HeaderTransport` instead of legacy inactive `MainComponent` controls (also fixed OSC `/volume/master`).
* **Upgraded Global `MIDI Learn` (Note On + CC + MIDI Channel + Clear).** All 10 transport and navigation actions now accept both `Note On` pads and `CC` transport buttons (`>= 64` rising-edge press), record the MIDI channel (click the value badge to choose `Omni` or `Channel 1..16`), include a 1-click `[X]` clear button, and use transactional dialog state (`Cancel` cleanly discards edits).
* **Strict `[MASTER]` isolation & simultaneous multi-device hardening.** Disconnecting the `[MASTER]` controller no longer promotes secondary trigger inputs to global transport control. Eliminated port hijacking and GUID overwrites across multiple controllers during hotplug; added automatic hotplug reconnection and true `Connected / Offline` status for MIDI Output ports, plus System Status traffic-light monitoring for offline MIDI inputs and outputs.
* **Per-cue MIDI trigger accuracy & rising-edge debounce.** Fixed collapsed-group row mapping during MIDI/OSC trigger capture and clear, added rising-edge `< 64 -> >= 64` latching for CC cue triggers, and blocked local MIDI playback actions on read-only SyncLink Backup nodes.
* **Clean, flicker-free outgoing MIDI stream for lighting consoles.**
  * Fixed the 2.0 ms hardware inter-packet pacing in `MidiDeviceSlot::SenderThread` by separating `wakeEvent` from `stopEvent`, preventing burst overruns and UART byte corruption on USB-to-DIN MIDI adapters.
  * Disabled implicit MTC output on Slot 0 by default (`timecodeMidiDeviceIndex = -1` until `Use for Timecode Output (MTC)` is explicitly enabled). Rebuilt the MTC Quarter-Frame transmitter to strict MMA spec (4 quarter-frames per frame, unbroken `0..7` nibble sequence across 25 FPS boundaries, `tcGenF` offset support, and zero mid-playback `Full-Frame SysEx` bursts on UI timer jitter).
  * Excluded discrete `Note On`, `Note Off`, and `Program Change` commands from 33 Hz continuous `Fade` interpolation (eliminating 128-packet `Note On` strobing on lighting desks) and emitted explicit `0x8n Note Off` when `Note On` velocity resolves to `0`.
  * Flushed paired pending `Note Off` commands upon cue Stop, Stop All, or re-trigger so momentary lighting executors never stick on.

---

## [Version 1.4.15] [Owl] — 2026-12-09

### [RU] Исправлено
* **Устранена утечка буфера и короткий всплеск сэмпла при резких переходах, фейдах и автоматизации.** Полностью запрещено подмешивание старого буфера `lastOutputTailBuffer` при любых стартах, перезапусках, переключениях треков плейлиста и перемотке (Live Seek) — все запуски теперь выполняются строго из тишины с чистым 2 мс антиклик fade-in, а `lastOutputTailBuffer` используется только для 12 мс сглаживания StopTail (Reverb/Delay).
* **Исправлен «выстрел» 100% громкости на первом блоке при Fade-In и кроссфейде.** Добавлен мгновенный снэп гейна (`CueTransportSource::setGainImmediate` / `snapGainOnNextBlock`), а также проверка позиции чтения кольцевого FIFO при повторном старте.
* **Точный старт и отклик автоматизации Volume/Pan и матрицы.** В `CueAudioSource` параметры автоматизации, панорамы и матрицы маршрутизации синхронизируются до запуска и мгновенно снэпятся на 0-м сэмпле (без 50 мс инерции); во время воспроизведения кривые автоматизации рассчитываются посэмплово с 1 мс антизиппером.
* **Полный сброс Insert FX Rack на старте и после паузы.** Буферы `Delay`, `Reverb`, `Chorus`, `EQ`, `Compressor` и `Limiter` сбрасываются на аудиопотоке при старте, перезапуске, смене трека плейлиста и Resume после Pause, исключая выстрелы «замороженных» хвостов.
* **Устранена гонка `stop()` + `setGain(1.0f)` и улучшена стабильность StopTail.** Сняты гонки потоков в `UnifiedTailEngine` (`resetTail` / `abortPanic` / `panicFadeGain`), отключена лишняя зарядка StopTail-танков на кью с выключенным StopTail, унифицирована обработка `TapeStop` и сброс флагов фейда в `ExclusiveCut`, `TargetStop`, `FadeAll`, `StopSelected` и OSC `fade`.
* **Панель реплик (Notes) при развёрнутом инспекторе.** Когда инспектор развёрнут на весь экран (`isInspectorMaximized`), стрелка и сама панель реплик больше не схлопываются в нулевую высоту плейлиста: панель корректно открывается справа поверх инспектора на всю его высоту.

### [EN] Fixed
* **Eliminated stale audio buffer burst on hard transitions, fades, and automation starts.** Strictly prevented `lastOutputTailBuffer` from being mixed into any start, restart, playlist track transition, or Live Seek — every start now launches cleanly from absolute silence with a pure 2 ms anti-click fade-in, reserving `lastOutputTailBuffer` exclusively for StopTail (Reverb/Delay) 12 ms dry-release crossfading.
* **Fixed full-volume burst on the first audio block of Fade-In and crossfades.** Added instant gain snapping (`CueTransportSource::setGainImmediate` / `snapGainOnNextBlock`) and verified FIFO read-cursor consistency on restart.
* **Sample-accurate Volume/Pan automation & matrix start snap.** `CueAudioSource` now syncs and snaps Volume/Pan automation and matrix crosspoints instantaneously at sample 0 (eliminating the 50 ms start ramp), with per-sample automation curve evaluation and a 1 ms de-zipper during playback.
* **Full Insert FX Rack flush on start and resume.** `Delay`, `Reverb`, `Chorus`, `EQ`, `Compressor`, and `Limiter` buffers are reset on the audio thread on every start, restart, playlist track switch, and resume after pause.
* **Eliminated `stop()` + `setGain(1.0f)` race and hardened StopTail.** Fixed thread-safety in `UnifiedTailEngine` (`resetTail` / `abortPanic` / `panicFadeGain`), gated StopTail playback tank feeding on active tail flags, and unified `TapeStop` and fade-flag cleanup across `ExclusiveCut`, `TargetStop`, `FadeAll`, `StopSelected`, and OSC `fade`.
* **Notes sidebar with maximized inspector.** When the inspector is maximized, the Notes toggle arrow and sidebar no longer collapse to the zero-height playlist area and now slide out cleanly on the right over the full height of the inspector.

## [Version 1.4.14] [Owl] — 2026-12-09

### [RU] Улучшено
* **Компактный мини-режим инспектора OSC Cue.** В мини-режиме скрыта строка вспомогательных кнопок (`Delete`, `Copy`, `Paste`, подсказка по горячим клавишам), а `+ Add Cmd` и `Send All` вынесены в правую колонку (`78px`), аналогично RCP-инспектору. Вторая строка параметров Fade (`Fade s`, `Curve`) теперь резервируется и отображается только в режиме `Fade`.
* **Расширенное ПКМ-меню таблицы OSC.** Контекстное меню таблицы дополнено пунктами `Paste (Ctrl+V)`, `Cut (Ctrl+X)`, `+ Add Cmd` и `Select All`, а также работает по правому клику на пустой области таблицы.

### [EN] Improved
* **Compact OSC Cue mini-mode inspector.** In mini-mode, the secondary button row (`Delete`, `Copy`, `Paste`, shortcut hint) is hidden and `+ Add Cmd` / `Send All` are placed in a `78px` right-hand strip, matching the RCP inspector. The Fade parameters row (`Fade s`, `Curve`) is now only shown and reserved in `Fade` mode.
* **Expanded OSC table context menu.** Right-clicking a row or empty area of the OSC table now includes `Paste (Ctrl+V)`, `Cut (Ctrl+X)`, `+ Add Cmd`, and `Select All`.

## [Version 1.4.13] [Owl] — 2026-12-09

### [RU] Улучшено
* **Компактный мини-режим инспектора RCP Cue.** В мини-режиме инспектора скрыты панель «Console Reply (TCP)» и дублирующий верхний ряд кнопок (`Delete`, `Copy`, `Paste`), благодаря чему вся высота инспектора отдана таблице команд. Кнопки `+ Add Cmd` и `Send All` вместе со статусом подключения вынесены в компактную правую колонку.
* **Контекстное меню таблицы RCP.** По правому клику на строке или пустом месте таблицы доступны `Send Command (Test)`, `Send All Commands`, `Duplicate Command`, `Copy`, `Paste`, `Cut`, `Delete`, `+ Add Cmd` и `Select All`.
* **Логирование ответов RCP.** Входящие ответы консоли (`OK` / `ERROR` / `NOTIFY`, кроме keepalive `devstatus runmode`) теперь записываются в общий лог приложения (`AppLogger`), а панель «Console Reply (TCP)» по-прежнему доступна при разворачивании инспектора.

### [EN] Improved
* **Compact RCP Cue mini-mode inspector.** In mini-mode, the "Console Reply (TCP)" panel and the secondary top button bar (`Delete`, `Copy`, `Paste`) are hidden so the command table gets the full inspector height. `+ Add Cmd`, `Send All`, and connection status are placed in a compact right-hand strip.
* **RCP table context menu.** Right-clicking a row or empty table area now opens a context menu with `Send Command (Test)`, `Send All Commands`, `Duplicate Command`, `Copy`, `Paste`, `Cut`, `Delete`, `+ Add Cmd`, and `Select All`.
* **RCP reply logging.** Incoming console replies (`OK` / `ERROR` / `NOTIFY`, excluding `devstatus runmode` keepalives) are now recorded in `AppLogger`, while the "Console Reply (TCP)" pane remains visible when the inspector is maximized.

## [Version 1.4.7] [Owl] — 2026-12-09

### [RU] Добавлено
* **Macros cue.** Новый тип кью отправляет нажатие и отпускание выбранной клавиши в текущее активное окно Windows. В Basics можно назначить одну клавишу с Ctrl, Alt, Shift и/или Win. Срабатывает при ручном запуске и через входящие OSC/MIDI-триггеры, даже если PTs свёрнуто. Настройки сохраняются в проекте и при копировании кью.

### [EN] Added
* **Macros cue.** New cue type sends a key-down/key-up pair to the currently focused Windows window. Basics lets you assign one key with optional Ctrl, Alt, Shift and/or Win. It runs from manual launch and incoming OSC/MIDI triggers while PTs is minimized. Settings are saved in projects and copied with the cue.

## [Version 1.4.6] [Owl] — 2026-12-07

**PTs v1.4.6 — RCP-кью: нативные быстрые команды для Yamaha TF5 (по аналогии с QL5).**

### Исправления интеграции
* Каталог TF5 зарегистрирован в проекте JUCE и Visual Studio; пересекающиеся адреса теперь разрешаются по активному типу консоли, сцены TF5 ограничены диапазоном 0–99, добавлены алиасы `ToStereo/Pan` из справочника RCP.

### [RU] Добавлено
* **Редактор команд TF5.** В инспекторе Basics у RCP-кью появился третий режим редактора — `TF5 (categories)`. Он полностью повторяет работу режима QL5: строка команды собирается встроенными селекторами `Категория / Действие / Канал / Посыл / Значение`, а точный текст RCP автоматически создаётся в колонке `RCP Command`.
* **Полный реестр TF5.** В TF-режиме доступны все параметры, которые реально есть в RCP TF: входные моно-каналы `CH1..CH40` (фейдер, ON/mute, панорама в STEREO, посылы в FX1–2, MIX1–20 и моно-шину SUB, Pre/Post, имя, цвет, код иконки, код категории), стерео-входы `ST IN 1L–2R`, возвраты `FX1L–2R`, шины `MIX1–20`, `MATRIX1–4`, `STEREO L/R`, моно-шина `SUB`, группы `DCA1–8`, mute-группы `MUTE1–6`, пароль MonitorMix и recall сцен с выбором банка **A** или **B** (0–99).
* **Тип пульта у RCP-слота.** В `Setup -> RCP Patch Manager` появился селектор `Console: Yamaha QL5 / CL` или `Yamaha TF5 / TF3 / TF1`. Кнопки-пресеты теперь также переключают тип пульта: `QL5/CL :49280` и `TF5 :50003`. Тип пульта сохраняется вместе с проектом и в глобальных настройках; для старых проектов он восстанавливается по имени слота или по порту.
* **Режим редактора подстраивается под пульт автоматически.** Если в RCP-слоте выбран TF5, открытие RCP-кью сразу показывает реестр TF5, и наоборот — переключать режим вручную не нужно. Ручной режим `Manual` не затрагивается.
* **Понятные подписи каналов и посылов.** В TF-режиме вместо безликих номеров отображаются реальные названия: `CH1…CH40`, `ST IN 1L/1R/2L/2R`, `FX1L/FX1R/FX2L/FX2R`, `MIX1…MIX20`, `MTX1…MTX4`, `ST L/ST R`, `SUB`, `DCA1…DCA8`, `MUTE1…MUTE6`; для сцен — `A#00…A#99` и `B#00…B#99`.
* **Характеристики TF учтены.** Иконки и категории в TF — это двоичные коды (0…12 и 0…16), поэтому они выбираются как `Code N`, а не названиями. Сохранение сцены, переход к следующей/предыдущей сцене, DCA Assign, CUE, патчи и кастомные банки фейдеров в RCP TF отсутствуют — их нет и в списке.
* **Шкала фейдеров, режимы и утилиты.** Фейдеры TF используют ту же удобную шкалу `0..100` (0 = −бесконечность, 1 = −60 дБ, 90 = 0 дБ, 100 = +10 дБ). Режимы `Normal / Toggle / Fade`, колонки `Min` / `Max`, копирование строк через `Ctrl+C / Ctrl+V / Ctrl+X` и тестовая отправка работают для TF5 точно так же, как для QL5.

### [EN] Added
* **TF5 command editor.** The Basics inspector for RCP cues gains a third editor mode — `TF5 (categories)`. It mirrors QL5 mode exactly: each command row is assembled with inline `Category / Action / Channel / Send / Value` selectors and the exact RCP text is generated in the `RCP Command` column.
* **Full TF5 registry.** TF mode exposes every parameter RCP actually offers on a TF: input mono channels `CH1..CH40` (fader, ON/mute, pan to STEREO, sends to FX1–2, MIX1–20 and the SUB mono bus, Pre/Post, name, colour, icon code, category code), stereo inputs `ST IN 1L–2R`, returns `FX1L–2R`, `MIX1–20`, `MATRIX1–4`, `STEREO L/R`, the `SUB` mono bus, `DCA1–8`, mute groups `MUTE1–6`, the MonitorMix password and scene recall with an **A**/**B** bank selector (0–99).
* **Console type per RCP slot.** `Setup -> RCP Patch Manager` now has a `Console:` selector (`Yamaha QL5 / CL` or `Yamaha TF5 / TF3 / TF1`); the port presets also switch the console type (`QL5/CL :49280`, `TF5 :50003`). The type is saved with the project and in global settings, and is recovered from the slot name or the TCP port for older projects.
* **The editor mode follows the patched console automatically.** Selecting a TF5 slot shows the TF5 registry when an RCP cue is opened (and QL5 the QL5 one) — no manual switching needed. `Manual` mode is never overridden.
* **Readable channel and send labels.** TF mode shows real names instead of bare numbers: `CH1…CH40`, `ST IN 1L/1R/2L/2R`, `FX1L/FX1R/FX2L/FX2R`, `MIX1…MIX20`, `MTX1…MTX4`, `ST L/ST R`, `SUB`, `DCA1…DCA8`, `MUTE1…MUTE6`, and `A#00…A#99` / `B#00…B#99` for scenes.
* **TF specifics respected.** Icons and categories on TF are binary codes (0…12 / 0…16), so they are picked as `Code N` rather than by name. Scene store, next/previous scene, DCA assign, CUE, patching and custom fader banks do not exist in TF RCP and are therefore not listed.
* **Fader scale, run modes and utilities.** TF faders use the same friendly `0..100` scale (0 = −infinity, 1 = −60 dB, 90 = 0 dB, 100 = +10 dB). `Normal / Toggle / Fade` modes, the `Min` / `Max` columns, `Ctrl+C / Ctrl+V / Ctrl+X` row editing and command testing all work for TF5 exactly as for QL5.

---

## [Version 1.4.5] [Owl] — 2026-12-07

**PTs v1.4.5 — RCP-кью: режимы `Normal` / `Toggle` / `Fade`, как у MIDI-кью.**

### [RU] Добавлено
* **Режимы запуска RCP-кью (`Mode: Normal / Toggle / Fade`).** В инспекторе Basics для RCP-кью появился выбор режима, полностью повторяющий MIDI-кью: `Toggle` чередует `Min (Off) ↔ Max (On)` при каждом запуске, `Fade` плавно ведёт параметры от `Min` к `Max` за заданное время с выбранной кривой, а включённый тумблер `Toggle` в режиме Fade даёт двунаправленный `Fade + Toggle` (повторный запуск разворачивает фейд прямо с текущего значения без скачка).
* **Конечные точки `Min` / `Max`.** В таблице команд RCP (QL5) в режимах `Toggle`/`Fade` появляются колонки `Min` / `Max`; для каждой команды задаются значение, состояние `ON/OFF` и признак `-inf` для фейдеров.
* **Управление фейдом.** `Duration` (0..600 с), `Curve` (Linear / Exponential / Logarithmic / S-Curve / Equal Power), индикатор состояния `ON/OFF` и кнопка `Reset`.
* **Визуализация.** В плейлисте — полоса прогресса фейда, светофор `[OFF | ON]` для toggle-кью, обратный отсчёт в колонке `Duration` и теги `FADING` / `FADING ON` / `FADING OFF`; на волноформе — кривая фейда с живой позицией и статус `ON/OFF`.
* **Копирование и дублирование** RCP-кью сохраняют режим запуска, тумблер `Toggle`, длительность и кривую фейда.
* **`Test` / `Send All`** в инспекторе RCP учитывают режим: тест отдельной команды подставляет текущее toggle-состояние, `Send All` в режиме `Fade` запускает фейд, в `Toggle` — переключает состояние.

### [EN] Added
* **RCP cue run modes (`Mode: Normal / Toggle / Fade`).** The Basics inspector for RCP cues now offers the same modes as MIDI cues: `Toggle` alternates `Min (Off) ↔ Max (On)` on every launch, `Fade` smoothly ramps parameters from `Min` to `Max` over the configured time with a selectable curve, and enabling the `Toggle` switch in Fade mode yields a bidirectional `Fade + Toggle` (re-launch reverses the fade from the current value with no jump).
* **`Min` / `Max` endpoints.** In QL5 mode, the RCP command table shows `Min` / `Max` columns in `Toggle`/`Fade` modes; each command defines a value, an `ON/OFF` state and an `-inf` flag for faders.
* **Fade controls.** `Duration` (0..600 s), `Curve` (Linear / Exponential / Logarithmic / S-Curve / Equal Power), an `ON/OFF` status badge and a `Reset` button.
* **Visual feedback.** The playlist shows a fade progress bar, an `[OFF | ON]` traffic light for toggle cues, a countdown in the `Duration` column and `FADING` / `FADING ON` / `FADING OFF` tags; the waveform draws the fade curve with a live playhead and the `ON/OFF` status.
* **Copy/duplicate** of an RCP cue preserves the run mode, the `Toggle` switch, the fade duration and the curve.
* **`Test` / `Send All`** in the RCP inspector now honor the mode: single-command test applies the current toggle state, and `Send All` starts the fade in `Fade` mode or toggles the state in `Toggle` mode.

---

## [Version 1.4.4] [Owl] — 2026-12-07

**PTs v1.4.4 — RCP-кью: команды больше не «замолкают» после серии отправок, лог ответов пульта автоматически показывает свежие строки.**

### [RU] Исправлено
* **Команды переставали доходить до пульта.** На Windows JUCE оставляет TCP-сокет блокирующим после `connect()`, поэтому чтение ответов с нулевым таймаутом могло заблокировать фоновый поток прямо внутри критической секции устройства. Поток переставал разбирать очередь отправки и регистрировать ответы внешне выглядело так, будто программа «накопила буфер»: keepalive ещё какое-то время шли, а потом всё замолкало. Чтение теперь выполняется только после `waitUntilReady(true, 5)` и никогда не блокирует поток.
* **Безопасная запись в сокет.** Отправка выполняется только когда сокет готов к записи (`waitUntilReady(false, 0)`), поддерживается частичная запись: переполненный TCP-буфер не в состоянии заморозить ни фоновый поток, ни интерфейс, а очередь продолжается с того же места, когда буфер освобождается.
* **Лог ответов пульта (Console Reply (TCP)).** `TextEditor::setText()` сбрасывал прокрутку в самый верх, поэтому приходящие ответы уходили вниз за пределы видимой области и лог выглядел почти пустым. Теперь после обновления текста прокрутка принудительно переводится к последней строке, а завершающая пустая строка не даёт обрезать реальный ответ у нижней кромки.
* **Индикатор соединения в плейлисте** больше не мигает «ошибкой» при кратковременных переподключениях: состояние подключения для бейджа подтверждается с задержкой 1,2 с.

### [EN] Fixed
* **Commands stopped reaching the console.** On Windows JUCE leaves the TCP socket blocking after `connect()`, so a zero-timeout read could block the worker thread while it held the device lock. The worker then stopped draining the send queue and recording replies — it looked like an accumulating buffer: keepalives continued for a while, then everything went silent. Reads now happen only after `waitUntilReady(true, 5)` and never block.
* **Safe socket writes.** Sends run only when the socket reports writable (`waitUntilReady(false, 0)`) and support partial writes, so a full TCP buffer can neither freeze the worker nor the UI; the queue resumes where it left off once the buffer drains.
* **Console Reply (TCP) log.** `TextEditor::setText()` reset the viewport to the top, so incoming replies were pushed below the visible area and the log looked almost empty. The log now scrolls to the newest line after each refresh, and a trailing empty row keeps the last real reply from being clipped at the bottom edge.
* **Playlist connection badge** no longer flashes "error" on short reconnects: the badge state is confirmed with a 1.2 s hysteresis.

---

## [Version 1.4.3] [Owl] — 2026-12-05

**PTs v1.4.3 — горячие клавиши Ctrl+C / Ctrl+V / Ctrl+X в инспекторе RCP-кью.**

### [RU] Добавлено
* В таблице команд RCP (режимы Manual и QL5) работают `Ctrl+C` (копировать выделенные строки), `Ctrl+V` (вставить) и `Ctrl+X` (вырезать). Клик по строке переводит фокус в таблицу; при редактировании текстовых полей сохраняется системное поведение этих клавиш. Сочетания обрабатываются один раз за нажатие.

### [EN] Added
* RCP command table (both Manual and QL5 modes) now supports Ctrl+C / Ctrl+V / Ctrl+X for copying, pasting and cutting selected rows. Clicking a row focuses the table; text editors keep native key behaviour. Each shortcut is handled exactly once per keypress.

---

## [Version 1.4.2] [Owl] — 2026-12-05

**PTs v1.4.2 —hotfix: устранено зависание при открытии инспектора RCP-кью.**

### [RU] Исправлено
* **Критическое зависание RCP-инспектора:** при создании RCP-кью и открытии инспектора программа могла «зависнуть намертво». Причина — `juce::ComboBox::clear()` асинхронно генерирует `onChange`; обработчик пересобирал таблицу команд, что снова очищало комбобоксы и запускало бесконечный цикл. Программное обновление ячеек теперь выполняется без уведомлений (`dontSendNotification`), а коммит по потере фокуса убран во избежание ре-ентри. Редактирование Combobox пользователем работает как прежде.

### [EN] Fixed
* **Critical RCP inspector hang:** creating an RCP cue and opening its inspector could freeze the app. `juce::ComboBox::clear()` fires an asynchronous `onChange`; the handler rebuilt the command table, which cleared the combos again — an endless loop. Programmatic cell updates now suppress notifications, and focus-loss commits were removed to prevent re-entrancy. User-driven combo edits are unaffected.

---

## [Version 1.4.1] [Owl] — 2026-12-05

**PTs v1.4.1 — RCP-кью для Yamaha QL5/CL/TF5: патчи пультов по IP/TCP, два режима редактирования команд, ни один blocking-коннект в UI и безопасный выход в Хаб.**

### [RU] Что изменилось
* **Патчинг RCP:** в Setup -> RCP Patch Manager можно добавлять пульты с именем, IP и TCP-портом, пресеты 49280 (QL5/CL) и 50003 (TF5). Адрес применяется по Enter, потери фокуса или кнопке Apply & Connect — программа больше не пытается подключиться после каждого нажатия клавиши, интерфейс не подвисает. Подключение и повторные попытки выполняются в фоновом потоке; добавлены рукопожатие `devstatus runmode` и keepalive каждые 3 с.
* **Ответы пульта:** в инспекторе RCP внизу отображается живой лог `OK` / `OKm` / `NOTIFY` / `ERROR` с временными метками; служебные ответы keepalive отфильтрованы.
* **Режимы команд:** в инспекторе Basics появился выбор Manual (свободный ввод строк RCP) и QL5 (категории). В режиме QL5 каждая строка таблицы содержит встроенные селекторы Category / Action / CH / Send / Value (как в MIDI- и OSC-кьюшках, без дополнительных диалоговых окон); команды берутся из справочника QL5 (входные каналы, ST IN, MIX, MATRIX, STEREO/MONO, DCA, MUTE, MONITOR, CUE, SCENE, FADER BANK), действием, номером канала/посыла и значением. Точная команда формируется автоматически и показывается в колонке RCP Command.
* **Шкала фейдеров:** вместо «сырых» значений до 32768 пользователь работает с позицией 0..100 (0 = -∞, 1 = -60 дБ, 90 = 0 дБ, 100 = +10 дБ). На пульт отправляется корректное значение dB × 100; ручной режим (Manual) остаётся для произвольных команд.
* **Заготовки:** новое RCP-кью содержит две готовые команды — включить CH1 и поднять фейдер CH1 до 0 дБ.
* **Стабильность:** при возврате в Хаб и закрытии программы потоки RCP-устройств останавливаются, сокеты и отложенные команды очищаются, указатель инспектора сбрасывается — устранён вылет при выходе в Хаб.
* **Совместимость:** старые проекты с текстовыми RCP-командами открываются в режиме Manual и при переключении в QL5 автоматически разбираются в структурированные поля.

### [EN] Summary
* RCP console patch manager with IP/TCP port, QL5 (49280) and TF5 (50003) presets; connections are applied on Enter/focus loss/Apply instead of on every keystroke, and all socket work runs on a background worker with handshake and 3 s keepalive.
* Live console reply log in the inspector; guided QL5 command editor with documented categories/actions and a friendly 0..100 fader scale (raw dB × 100 still sent to the console); Manual mode retained for arbitrary commands.
* Two ready-made templates in every new RCP cue; safe RCP teardown fixes the crash when returning to the Project Hub; legacy projects remain loadable.

---

---

## [Version 1.4] [Owl] — 2026-11-30

**PTs v1.4 [Owl] — крупный релиз нового поколения: переработанный движок без просадок звука (FastMixerAudioSource, ActiveAwareAudioSource, Zero-Cost Idle), бесшовные хвосты эффектов (Stop Tail: Reverb / Delay / Tape Down с 12-мс AC-кроссфейдом), обновлённая матрица выходов и DSP-стойка шин, Плейлист-кью с предзагрузкой без дропаутов, режимы Toggle и Fade для MIDI-кью с асинхронной очередью, матрица StopSend / FadeSend, система Auto-Heal и верифицированный Export Bundle, защита от отключения аудиоустройства на шоу, 6-цветный маркер сценария, а также полное двуязычное интерактивное руководство оператора v1.4.**

*Official Release: major milestone consolidating all architectural, DSP, MIDI/OSC, UI/UX, and stability upgrades from v1.3 [Cicada] through v1.3.33 into PTs v1.4 [Owl], accompanied by the new 21-chapter bilingual operator manual.*

### [RU] Ключевые итоги перехода с 1.3 [Cicada] на 1.4 [Owl]

* **Аудиодвижок и производительность:** FastMixerAudioSource (Active-Only routing), Zero-Cost Idle для UI-таймеров, пакетная асинхронная загрузка проектов (~200 мс на 300 кью), снижение размера бинарника и защита Windows Show Hardening.
* **Художественные хвосты (Stop Tail):** Reverb, Delay и Tape Down (FIFO-замедление на аудиопотоке), 12-мс AC-кроссфейд по кольцевому буферу при остановке и перемотке по волноформе без щелчков, корректное взаимодействие с Fade Out.
* **Плейлист-кью:** табличный инспектор TableListBox, предзагрузка следующего трека (PlaylistPrestageWorker), кроссфейд и режим Shuffle без дропаутов, отображение волноформы активного трека и HUD-индикатор.
* **MIDI и OSC:** режимы Normal, Toggle и Fade (Fade + Toggle) для MIDI-кью, выделенный асинхронный SenderThread с коалесценцией и 2 мс шейпингом против перегрузки адаптеров, подавление системного автоповтора клавиш, матрица StopSend / FadeSend.
* **Маршрутизация и DSP:** обновлённый Audio & Matrix Setup с произвольной группировкой каналов (OutputGroupCard), встроенный Bus DSP Rack на каждую шину, окно AudioDeviceLostDialog при обрыве аудиокарты.
* **Надёжность и интерфейс:** Auto-Heal путей аудиофайлов, верифицированный Export Bundle, разворачивание инспектора на 60 FPS по ПКМ, цветные фильтры волноформы Q/M/A, горизонтальный скролл Shift + колесо и сброс зума по ПКМ, 6-цветное выделение в Script Capture.
* **Документация:** новое интерактивное двуязычное руководство оператора (PTs_UserGuide_v1.4_offline.html, 21 глава + справочник + скриншоты) и полные руководства RU / EN.

---
## [Version 1.3.33] — 2026-11-29

**PTs v1.3.33 — Бесшовный 12-мс AC-кроссфейд при остановке со Stop Tail (Reverb/Delay) и при перемещении плейхеда по волноформе во время воспроизведения.**

### [RU] Список изменений на русском языке

* **Устранение щелчка при остановке со Stop Tail (`AudioCore.h`, `ShowTailEngine.h`):**
  * Вместо удержания одного сэмпла `lastDrySample` реализован кольцевой буфер последних 1024 выходных сэмплов (`lastOutputTailBuffer`, post-FX/vol/pan) в `CueAudioSource`. При остановке с `Reverb` / `Delay` предыдущий сигнал плавно затухает за 12 мс с сохранением AC-волны, одновременно с плавным 12-мс нарастанием хвоста эффекта.
* **Устранение щелчка при перемещении плейхеда по волноформе во время воспроизведения (`AudioCore.h`):**
  * При перемотке (`Seek`) во время воспроизведения вместо резкого обрыва старого участка к нулю выполняется плавный 12-мс кроссфейд между старым хвостом из `lastOutputTailBuffer` и новой позицией воспроизведения.

---

## [Version 1.3.32] — 2026-11-29

**PTs v1.3.32 — Устранение щелчка при остановке с Reverb/Delay Stop Tail и исправление Fade Out при активном Tail Reverb.**

### [RU] Список изменений на русском языке

* **Бесшовный кроссфейд при остановке с Reverb / Delay (`ShowTailEngine.h`):**
  * Добавлен плавный 5-мс `dry-release` (от последнего сухого сэмпла до нуля) и 5-мс `wet-fade-in` на старте хвоста реверберации/дилея при остановке без `Tape Down`, что полностью устраняет щелчок на границе аудио-блока.
* **Корректная кривая `Fade Out` при активном `Tail Reverb` / `Tail Delay` (`LogicEngine.cpp`):**
  * Убрано принудительное обрезание сухого сигнала за 0.2 с в начале естественного `Fade Out`, из-за которого трек затухал раньше времени и оставлял пустой хвост в конце. Теперь `Fade Out` следует заданной кривой затухания до конца трека.

---

## [Version 1.3.31] — 2026-11-29

**PTs v1.3.31 — Исправление хвостов эффектов (Stop Tail / Tail Reverb) при естественном окончании трека, навигация и сброс зума волноформы, многоцветный маркер в Script Capture и цветные фильтры волноформы.**

### [RU] Список изменений на русском языке

#### 🔊 Исправление Stop Tail + Tail Reverb при естественном окончании трека:
* **Потокобезопасный запуск хвоста (`UnifiedTailEngine`):**
  * Перенесён вызов настройки DSP-параметров ревербератора (`ReverbTailProcessor`) и счётчиков длительности хвоста на аудиопоток через lock-free атомарную очередь (`applyPendingTriggerIfNeeded`), что исключило гонку данных и лаги/щелчки при срабатывании эффекта.
  * Инициализация `ReverbTailProcessor` теперь сразу использует целевой wet/dry баланс (`wetLevel = 0.90`, `dryLevel = 0.0`), убирая скачок громкости в момент активации хвоста.
* **Фиксация автоматизации громкости/панорамы на время хвоста (`CueAudioSource`):**
  * После остановки и перемотки транспорта в `startTime` при доигрывании хвоста больше не пересчитывается огибающая автоматизации по началу трека — удерживается последнее значение уровня и панорамы.
* **Исправление взаимодействия `Fade Out` и `Stop Tail` (`LogicEngine`):**
  * При естественном затухании в конце трека (`Fade Out` / `End Fade`) хвост эффектов больше не перехватывает воспроизведение до окончания трека, что ранее замораживало позицию транспорта и вызывало повторный перезапуск эффекта.

#### 🌊 Навигация и зум волноформы (`WaveformComponent`):
* **Горизонтальная прокрутка при увеличении:** добавлено перемещение по увеличенной волноформе сочетанием `Shift + колесо мыши`.
* **Быстрый сброс зума:** правый клик мыши (ПКМ) по свободной области волноформы мгновенно сбрасывает масштаб к 100% (1.0x).

#### 📝 Многоцветное выделение строк в Script Capture (`ScriptEditor`):
* Добавлена палитра из 6 цветов маркера (`Gold`, `Cyan`, `Green`, `Pink`, `Orange`, `Purple`).
* На тулбар рядом с кнопкой `HL` добавлена кнопка-индикатор активного цвета маркера для быстрого выбора, а в контекстное меню ПКМ — подменю **Highlight Color**.

#### 🎨 Цветные кнопки-фильтры волноформы (`MainComponent`):
* Кнопки-фильтры слева от волноформы получили индивидуальные цвета:
  * **Q (Cue Points)** — голубой (`#0091ea` / `#40c4ff`),
  * **M (Markers)** — оранжевый (`#ef6c00` / `#ffab40`),
  * **A (Automations)** — зелёный (`#00a152` / `#69f0ae`).

---

## [Version 1.3.30] — 2026-11-28

**PTs v1.3.30 — Устранение перегрузки MIDI (асинхронная очередь с коалесценцией и интервальным шейпингом), защита от автоповтора клавиш и устранение вылета при возврате в Project Hub.**

### [RU] Список изменений на русском языке

#### 🎹 Устранение перегрузки MIDI-контроллеров (режимы `Toggle` и `Fade`):
* **Выделенный асинхронный поток вывода с коалесценцией (`MidiDeviceSlot::SenderThread`):**
  * Отправка MIDI-сообщений перенесена с UI/Message-потока в выделенный фоновый поток на каждый открытый порт `MidiDeviceSlot`.
  * Внедрён аппаратно-безопасный минимальный интервал между последовательными сообщениями (`2.0 мс`, пик до ~500 сообщ/с), исключающий переполнение буферов USB-UART/DIN-MIDI адаптеров (включая CH345 / USB2.0-MIDI `VID_1A86&PID_752D`) при пачках команд и непрерывных фейдах.
  * Внедрена **коалесценция очереди** (`CC`, `Channel Pressure`, `Pitch Wheel`): если предыдущее изменение того же контроллера/канала ещё не ушло в порт, оно обновляется на месте вместо накопления устаревшего хвоста (лимит очереди — 512 сообщений).
* **Оптимизация MIDI `Fade` и `Toggle`:**
  * Частота шагов непрерывного MIDI-фейда снижена с ~55 Гц (18 мс) до ~33 Гц (30 мс) при сохранении полной плавности 7-битных фейдеров и снижении трафика на ~40%.
  * При повторном триггере активного фейда сохраняется отметка `lastTickMs`, что исключает обход 30 мс лимита при быстрых переключениях; в ветке предзадержки корректно переносится `lastSentVal`.
  * Введена отмена отложенных команд для того же кью (`cancelPendingMidiForCue`) при повторном запуске и остановке, а также очистка очереди порта при `Stop All`.
* **Подавление автоповтора клавиатуры на транспортных и кью-хоткеях:**
  * Удержание клавиш `GO` (`Enter`), `Stop/Pause/Fade` и горячих клавиш кью больше не генерирует шторм из ~30 запусков в секунду от системного автоповтора Windows — повторный запуск возможен только после физического отпускания клавиши.

#### 🏠 Устранение вылета при возврате в Project Hub:
* **Защита всех асинхронных коллбэков и жизненных циклов (`SafePointer`):**
  * Все `MessageManager::callAsync` в `LogicEngine` (вспышка `GO`, входящие MIDI/OSC-триггеры, планировщик, автопереход), `WebRemoteServer` и `ProjectManager` переведены на `Component::SafePointer<MainComponent>` с проверкой `isShuttingDown`.
* **Корректная последовательность очистки при возврате в Хаб (`startReturnToHubSequence` / `HubReturnSequence`):**
  * Добавлены принудительная очистка `activeMidiFades`, сброс `stopFadeInspector.setTargetCue(nullptr)`, остановка анимационного таймера `MainComponent`, отмена `preloadManager`, отключение `SystemStatusLight` и остановка `SyncLinkManager`.
  * Реализовано отслеживание и синхронное закрытие всех открытых немодальных/асинхронных окон настроек (`MIDI Patch Manager`, `OSC Patch Manager`, `Settings`, `Audio & Matrix Setup` и др.) перед удалением `MainComponent`, а также безопасная проверка `owner` в `~SettingsDialog`.
  * Порядок в `MainWindow::showHub()` и `MainComponent::resized()` исправлен так, чтобы выход из полноэкранного режима не вызывал `resized()` на уже очищенном `MainComponent`; в `~MainComponent()` добавлена очистка вкладок `inspectorTabs.clearTabs()`.

---

## [Version 1.3.29] — 2026-11-28

**PTs v1.3.29 — Режим плавного фейда (`Fade`) для MIDI-кью с поддержкой тумблера `Toggle`, кривых фейда и устранением дублирования списка `Mode`.**

### [RU] Список изменений на русском языке

#### 🎚️ Новый режим `Fade` и `Fade + Toggle` для MIDI-кью:
* **Режим `Mode: Fade` (`MidiCueMode::Fade`):**
  * В инспекторе `Basics` список `Mode` теперь включает 3 режима (`Normal`, `Toggle`, `Fade`) и переведён на единый метод `refreshMidiModeComboBox()` с принудительной очисткой списка перед обновлением, что исключает дублирование пунктов при открытии и смене локализации.
  * При выборе режима `Fade` в инспекторе появляются тумблер **`Toggle`** (`midiFadeToggle`), регулятор длительности **`Duration`** (`0.0..600.0s`) и выбор кривой **`Curve`** (`Linear`, `Exponential`, `Logarithmic`, `S-Curve`, `Equal Power`).
  * В таблице команд в режиме `Fade` отображаются колонки `Min` / `Max` (`Min (Off)` / `Max (On)` при включённом `Toggle`).
* **Непрерывная интерполяция и плавный разворот:**
  * На частоте ~55 Гц кью плавно интерполирует параметры `0..127` для всех типов команд (`ControlChange`, `NoteOn`, `NoteOff`, `KeyPressure`, `ChannelPressure`), отправляя MIDI-сообщение только при изменении целочисленного значения и гарантируя точное достижение конечных `Min`/`Max`. Команды `ProgramChange` отправляются однократно без спама.
  * При активном тумблере **`Toggle`** 1-й запуск ведёт параметры `Min -> Max` (`ON`), повторный — `Max -> Min` (`OFF`). Если повторно нажать кью во время активного фейда, направление плавно разворачивается прямо с текущего интерполированного значения без скачка фейдера.
  * `Stop` / `Stop All (Esc)` останавливает отправку активного фейда на месте, сохраняя состояние `Toggle`.
* **Визуализация и тест:**
  * В строке кью-листа отображаются полоса прогресса фейда, длительность/обратный отсчёт в колонке `Duration`, теги `FADING / FADE`, а при включённом `Toggle` — светофор `[OFF | ON]`.
  * На области превью `Waveform` отрисовываются график кривой фейда, live-позиция фейда, статус `ON/OFF` и диапазон `Min -> Max`.
  * Кнопка **Send All** в инспекторе запускает тестовый фейд в реальном времени (включая переключение `ON/OFF`).

---

## [Version 1.3.28] — 2026-11-28

**PTs v1.3.28 — Режим переключателя (`Toggle`) для MIDI-кью с параметрами `Min (Off)` / `Max (On)` и двухпозиционным светофором `[OFF | ON]` в кью-листе.**

### [RU] Список изменений на русском языке

#### 🎛️ Расширение MIDI-кью: режимы `Normal` и `Toggle`:
* **Переключатель режимов работы MIDI-кью (`MidiCueMode::Normal` / `MidiCueMode::Toggle`):**
  * В инспекторе `Basics` рядом с выбором `MIDI Target` добавлен селектор режима (`Mode: Normal / Toggle`) с поддержкой Undo/Redo (`Ctrl+Z` / `Ctrl+Y`).
  * В режиме `Toggle` каждая команда в таблице инспектора вместо одного поля `Data 2` получает отдельные значения `Min (Off)` и `Max (On)` (`0..127` без принудительного ограничения `Min <= Max` для поддержки инверсных каналов вроде Mute). Для однобайтовых сообщений (`Program Change`, `Channel Pressure`) значения переключают основной параметр (`Data 1`).
  * Повторный запуск Toggle-кью (через `GO`/пробел, горячую клавишу, двойной клик, MIDI/OSC-триггер или `Control`-кью) чередует состояния `OFF ↔ ON` и отправляет соответствующее значение (`Max` при переходе в `ON`, `Min` при переходе в `OFF`).
  * `Stop All (Esc)` не сбрасывает состояние `Toggle` и не отправляет MIDI-команды, чтобы не нарушать синхронизацию с внешним пультом. При загрузке проекта все Toggle-кью стартуют в `OFF`.
* **Инструменты тестирования и ручной синхронизации в инспекторе:**
  * Рядом с `Mode` в режиме `Toggle` отображается текущий статус (`ON` / `OFF`) и кнопка **Reset**, сбрасывающая состояние в `OFF` без отправки MIDI.
  * Кнопка **Send All** в инспекторе тестирует переключение (меняет состояние `OFF ↔ ON` и отправляет соответствующие значения), а кнопка **Send** в строке отправляет следующее (противоположное) значение без изменения состояния кью.
* **Двухпозиционный светофор `[OFF | ON]` в кью-листе и превью Waveform:**
  * В строке кью-листа справа в колонке `Name` для Toggle MIDI-кью отображается компактный пассивный светофор `[OFF | ON]` (красный/зелёный).
  * В области превью `Waveform` также выводится текущий статус `MIDI TOGGLE [ON]` / `MIDI TOGGLE [OFF]` и диапазон переключения.
* **Сериализация и локализация:**
  * Параметры `midiMode`, `toggleMin` и `toggleMax` сохраняются в XML-проекте, буфере обмена (`Copy/Paste`) и пресетах библиотеки.
  * Добавлен полный русский перевод интерфейса и обновлена встроенная справка (`AppHelpGuide.h` / `Translations.cpp`).

---

## [Version 1.3.27] — 2026-11-27

**PTs v1.3.27 — Полное устранение дропаутов при фоновом воспроизведении Playlist Cue (кроссфейд и шаффл), фоновый конвейер пред-подготовки треков и детальная разбивка причин дропаутов.**

### [RU] Список изменений на русском языке

#### 🎵 Бесшовная работа Playlist Cue без дропаутов (Crossfade & Shuffle):
* **Асинхронный фоновый конвейер пред-подготовки следующего трека (`PlaylistPrestageWorker`):**
  * Следующий трек из пула (включая режим **Shuffle**) теперь открывается, декодируется и привязывается к резервной деке (`crossfadeTransportSource`) в отдельном фоновом потоке за ~4 секунды до точки перехода — как при включённом кроссфейде, так и при обычной смене треков без кроссфейда.
  * Полностью исключены блокирующие синхронные вызовы `createSafeReader` и `primeReadAhead(40)` на UI-потоке в момент старта кроссфейда или окончания трека.
  * Добавлено фоновое предварительное заполнение ring-буфера (`beginBackgroundPrime`) и защита от запуска пустого буфера до готовности данных (`isPrimedOrHeadReady`), а также сохранение уже предзагруженного FIFO при вызове `start()`.
* **Исправление `prepareToPlay` для кроссфейд-деки и потокобезопасный swap:**
  * Устранена критическая причина массовых `underrunCount`-дропаутов при несовпадении частоты дискретизации трека и звуковой карты: `crossfadeTransportSource` теперь всегда проходит `prepareToPlay()` под параметры активного аудиоустройства перед запуском.
  * Переключение дек при завершении кроссфейда (`completePlaylistDeckSwap`) теперь выполняется через синхронизированный обмен указателей (`CueAudioSource::setTransports`) под `transportSwapLock` с ожиданием завершения текущего аудиоблока до остановки и очистки старой деки.
  * Устранено двойное/ложное зачисление прошлых `underrun` при обмене дек за счёт синхронизации `lastKnownUnderruns` с новой активной декой.
* **Предзагрузка пула треков Playlist Cue в RAM:**
  * Проход 1 (`AudioPreloadManager`) теперь предзагружает стартовые 2.8с («головы») для **всех** треков в пуле каждого `Playlist Cue`, сохраняя их в кэше сегментов `AudioEngine`, чтобы `loadPlaylistTrack` и кроссфейд-переходы стартовали с нулевой задержкой диска.
  * Проход 2 (полная загрузка в RAM) отдаёт приоритет обычным `Audio`-кью и активному треку плейлиста, загружая остальные треки пула только при наличии свободного бюджета памяти.
  * При добавлении новых треков в инспекторе плейлиста автоматически запускается дозагрузка недостающих 2.8с сегментов.

#### 🔍 Детальная диагностика дропаутов:
* Счётчики и журнал `DROPOUT` теперь разделяют события по точным источникам: **Driver XRuns**, **Render Overruns**, **OS/Driver Stalls**, **Cue Stream Underruns** и **Crossfade Underruns**.
* Обновлено окно **Dropout Diagnostics** с выводом полной разбивки по источникам и последнего проблемного события.

---

## [Version 1.3.26] — 2026-11-22

**PTs v1.3.26 — Точное геометрическое центрирование названия проекта в шапке окна приложения.**

### [RU] Список изменений на русском языке

#### 🎯 Идеальное центрирование названия проекта в шапке главного окна:
* **Геометрическое позиционирование относительно всей ширины окна:**
  * Устранено смещение заголовка окна влево: ранее JUCE центрировал название внутри оставшейся области между левым краем и кнопками управления окном (Свернуть, Развернуть, Закрыть), из-за чего заголовок визуально съезжал влево на 80–180 пикселей от центральной оси интерфейса.
  * Теперь `FlatTabLookAndFeel::drawDocumentWindowTitleBar` вычисляет координаты текста строго относительно центра всей ширины окна (`w / 2`), с автоматическим контролем границ для предотвращения наложения на кнопки управления окном при узком размере окна или длинных названиях проектов.
  * Название проекта и спектакля теперь располагается строго по центральной оси окна, гармонично выравниваясь с волноформой и таймером панели транспорта.

---

## [Version 1.3.25] — 2026-11-22

**PTs v1.3.25 — Переработка TapeDown на потоковый FIFO-деселератор, паритет StopAll со стопом одиночной кьюшки, темная тема оформления окон и ненавязчивый водяной знак логотипа PTs в диалогах.**

### [RU] Список изменений на русском языке

#### 🎛️ Полная реставрация и идеальная работа TapeDown (Тейп-стоп):
* **Потоковый Lookahead FIFO-деселератор в аудиопотоке:**
  * Устранена причина, по которой TapeDown молчал: при нажатии Stop транспорт трека теперь продолжает бесперебойно отдавать образцы звука в специализированный FIFO-буфер процессора `TapeStopProcessor`, пока скорость и питч плавно падают до 0 по квадратичной траектории аналогового магнитофона $v(t) = (1 - t/T)^2$.
  * Внедрена 4-точечная интерполяция Эрмита (Hermite cubic) со сглаживанием микрокликов в последних 5% времени — звук замедляется сочно, натурально и без малейших артефактов.
  * По завершении времени замедления транспорт трека автоматически останавливается и сбрасывается на стартовую позицию.
  * Если включена комбинация TapeDown + Reverb/Delay, замедляющийся звук естественным образом питает резервуар реверберации/дилея и растворяется в пространстве.

#### 🔗 Паритет команды Stop All со стопом одиночной кьюшки:
* Команда **Stop All** (кнопка в шапке, горячая клавиша, OSC/MIDI стоп) теперь корректно запускает настроенные Stop Tails (TapeDown, Reverb, Delay) для всех активных аудиокьюшек вместо грубого обрыва звука.
* В плейлисте для останавливающихся с хвостом кьюшек статус воспроизведения немедленно сбрасывается (`isStoppingWithTail`), индикатор загорается статусом `STOPPING`, а трек моментально готов к новому запуску клавишей `GO`.

#### 🎨 Утонченный дизайн диалоговых окон и устранение синих шапок:
* **Мягкий полупрозрачный водяной знак логотипа PTs:**
  * В фоне диалоговых окон (`AlertWindow`) отображается едва заметный силуэт логотипа PTs (прозрачность более 90%, мягкая элегантная текстура в стиле профессионального студийного софта).
* **Сдержанные компактные бейджи предупреждений:**
  * Заменены кричащие яркие и громоздкие значки предупреждений на строгие минималистичные контурные индикаторы 24x24 px (приглушенный теплый янтарь для предупреждений, мягкий циановый контур для информации).
* **Искоренение синих заголовков JUCE:**
  * Цветовая схема `FlatTabLookAndFeel` переведена на `DarkColourScheme` с переопределением фонов виджетов и окон (`#181a1d` / `#222529`), благодаря чему все диалоговые окна (включая Scheduler Edit Event, Device Settings, OSC Manager) имеют единый темный заголовок без синих элементов оформления.

---

## [Version 1.3.24] — 2026-11-22

**PTs v1.3.24 — Внедрение спектрального процессора Signalsmith Stretch, специализированный DSP-движок ShowTailEngine (Stop Tails) и автономный жизненный цикл аудиохвостов театрального уровня.**

### [RU] Список изменений на русском языке

#### 🚀 Signalsmith Stretch: Революция в качестве таймстретчинга и питч-шифтинга
* **Полная замена SoundTouch на Signalsmith Stretch:**
  * Устаревший движок SoundTouch полностью удалён из проекта и структуры сборки.
  * Внедрена библиотека `Signalsmith Stretch` на базе спектрального фазового вокодера STFT высокого разрешения (MIT).
  * **Отсутствие треска и голодания буфера:** В отличие от циклов SoundTouch, Signalsmith Stretch обрабатывает аудио строго поблочно без истощения дискового ридера `CueTransportSource`. Звучание идеально чистое на любых форматах (MP3, WAV, FLAC, AIFF).
  * **Zero-Latency Bypass:** При скорости 1.0x и сдвиге 0 полутонов процессинг автоматически переходит в режим сквозного тракта с нулевой задержкой и побитовой точностью.
  * Устранена задержка конвейера и пересчет таблиц фильтров на лету.

#### 🎛️ Собственный DSP-движок ShowTailEngine: Профессиональные Stop Tails
* **Автономный жизненный цикл в аудиопотоке:**
  * Хвосты остановки теперь звучат в микшере (`FastMixerAudioSource`) автономно даже после остановки воспроизведения трека.
  * **Театральный стандарт готовности:** При нажатии Stop или окончании трека сухой звук мгновенно глушится (антикликовый микрофейд 30-50 мс), а полоса кьюшки в плейлисте сразу возвращается в состояние готовности к следующему запуску (`GO`). Следующая сцена или трек запускаются мгновенно без блокировки интерфейса, пока предыдущий хвост естественно затухает в фоне.
* **TapeDown (Тейп-стоп):**
  * Моделирование кинетической инерции мотора катушечного магнитофона с квадратичным спадом скорости $\alpha(t) = (1 - t/T)^2$.
  * Сверхплавная интерполяция Эрмита (Hermite 4-point cubic) без шагов, микрощелчков и ступенек.
* **Reverb Tail (Хвост реверберации):**
  * Стереофонический диффузный ревербератор высокой плотности. Резервуар непрерывно заряжается во время проигрывания, а при остановке вход глушится и хвост мягко затухает до -90 dB за установленное время `Stop Tail`.
* **Delay Tail (Хвост дилея):**
  * Теплый стереофонический пинг-понг кросс-дилей с аналоговым 6dB/oct low-pass фильтром в цепи обратной связи, предотвращающим резкость и частотные конфликты.
* **Свободная комбинация эффектов:**
  * Чекбоксы Reverb, Delay и TapeDown независимы: можно активировать TapeDown + Reverb (замедляющаяся пленка отдаёт эхо в реверберацию) или Delay + Reverb.
* **Триггеры остановки:**
  * Поддержка Stop Tail как по кнопке Стоп (`V`), так и при естественном окончании файла (`EOF`).
  * Panic Stop (`Esc`) немедленно глушит всё, включая хвосты (10 мс микрофейд).
  * Panic Fade (`F` / Fade All) подчиняет хвосты общему времени мастер-фейда.

---

## [Version 1.3.23] — 2026-11-21

**PTs v1.3.23 — Исправление DSP-движка (SoundTouch, TapeDown, Stop Tails) и комплексные улучшения интерфейса Инспектора и диалоговых окон.**

### [RU] Список изменений на русском языке

#### 🔊 Audio DSP: Полное устранение треска и артефактов
* **SoundTouch (Speed & Pitch):**
  * Устранена первопричина треска и непрерывных щелчков при изменении скорости (`Speed`) и высоты тона (`Pitch`) для MP3 и WAV файлов.
  * Буфер SoundTouch теперь предварительно заполняется, а лимит итераций в аудио-колбэке расширен до 16, что полностью исключает опустошение конвейера (underrun) и непрерывное микро-затухание в тишину. Звук воспроизводится чисто и непрерывно на любых частотах дискретизации и размерах буфера.
* **TapeDown (Tape Stop) на Catmull-Rom:**
  * Функция замедления пленки отвязана от движка SoundTouch и переведена на независимую интерполяцию Эрмита/Катмулла-Рома с переменной скоростью воспроизведения.
  * Обеспечивает теплое аналоговое замедление мотора и спуск высоты тона в суб-бас с плавным затуханием до нуля — без искажений, задержек и щелчков.
* **Stop Tail (Reverb & Delay):**
  * Исправлена подача аудиосигнала в ревербератор и кольцевой буфер дилея во время воспроизведения.
  * При активации стоп-тейла мокрый сигнал хвоста теперь корректно подмешивается в аудиотракт после сухого затухания, благодаря чему пространственные хвосты Reverb и повторы Delay естественным образом затухают в течение установленного времени `Stop Tail`.

#### 🎛️ Инспектор: Интерфейс и фокус
* **Устранение кражи фокуса на вкладке Basics:**
  * При активации вкладки **Basics** фокус больше не переходит автоматически на поле ввода номера кью (`Cue ID` / `qNumEditor`), что предотвращает случайный ввод цифр и сохраняет управление горячими клавишами пробела, стрелок и кнопки GO.
* **Cue Points & Markers: Разделение выбора строки и переименования:**
  * Одиночный клик по любой области строки в таблицах Cue Points и Markers теперь выполняет только выделение строки.
  * Режим редактирования текста активируется строго при клике непосредственно по боксу с именем либо по двойному клику. Нажатие Enter или клик вне поля завершают ввод и возвращают клавиатурный фокус таблице.
* **Automations: Редизайн под единый стандарт (TableListBox & Toolbar):**
  * Вкладка автоматизаций полностью переработана в стилистику вкладок Cue Points, Markers и MIDI.
  * Список точек заменен на структурированную таблицу `TableListBox` со столбцами:
    * `#` — номер точки с цветовым маркером огибающей.
    * `Time (s)` — точное время в секундах с редактированием по месту и сортировкой.
    * `Value` — значение (dB для громкости, % для панорамы).
    * `Tension` — интерактивный слайдер кривизны огибающей (-1.0 ... +1.0).
    * `@ Playhead` — кнопка мгновенной привязки времени точки к текущей позиции курсора.
  * Верхняя панель инструментов оснащена кнопками `+ Add Point`, `Delete`, `Copy`, `Paste`, `Clear All` и подсказкой по шорткатам (`Del`, `Ctrl+C`, `Ctrl+V`, `Ctrl+Z`, `Ctrl+Y`).
  * Левая панель огибающих оформлена в едином студийном стиле с кнопками добавления/удаления, индикацией цвета и переключателями `Active` и `Visible`.

#### 🎨 Диалоговые окна: Современные векторные бейджи и темные заголовки
* **Новый дизайн иконок сообщений (`AlertWindow`):**
  * Заменены дефолтные устаревшие срезанные круги JUCE с буквой «i» и предупреждающие знаки на аккуратные векторные бейджи студийного темного стиля (янтарный треугольник предупреждения, циановый круг информации, фиолетовый бейдж вопроса).
* **Устранение синих заголовков ОС:**
  * Во всех системных диалоговых окнах (`SchedulerEventDialog`, `MasterPatchDialog`, `AudioDeviceLostDialog`, `BakeAudioDialog`, `SyncLinkDialog` и др.) отключены стандартные синие полосы Windows TitleBar в пользу единого темного студийного заголовка `FlatTabLookAndFeel`.

---

## [Version 1.3.22] — 2026-11-21

**PTs v1.3.22 — Функциональное автовыравнивание колонок в таблице Stop & Fade Sends.**

### [RU] Список изменений на русском языке

#### 🎛 Инспектор: Автовыравнивание колонок Stop & Fade Sends
* **Полнофункциональный расчет ширины колонок (`getColumnAutoSizeWidth`):**
  * Реализован специализированный алгоритм автоматического вычисления ширины колонок под контент для таблицы `StopFadeSendsInspector`.
  * Учитываются реальные размеры заголовков и содержимого всех строк активного кью: длина имен физических MIDI-портов и сетевых OSC-устройств, типы сообщений, OSC-адреса, параметры и аргументы.
* **Поддержка стандартного контекстного меню JUCE:**
  * По правому клику мыши на шапке таблицы пункты меню «Авторазмер этой колонки» (*Auto-size this column*) и «Авторазмер всех колонок» (*Auto-size all columns*) теперь полностью работоспособны.
* **Автовыравнивание по двойному клику:**
  * Двойной клик на заголовке колонки или разделителе мгновенно подгоняет ширину выбранной колонки.
  * Двойной клик на свободной области заголовка выравнивает сразу все колонки.
* **Кнопка «Auto Size» («Авторазмер») в панели управления:**
  * В тулбар инспектора рядом с кнопкой «Test All» добавлена кнопка «Auto Size» («Авторазмер») для выравнивания колонок в один клик.
* **Расширенные диапазоны ширин (`minWidth` / `maxWidth`):**
  * Сняты жесткие ограничения ширины колонок `Device`, `Message / Addr` и `Data / Args`, предотвращающие обрезку многоточием длинных путей OSC и названий аудиоинтерфейсов.

---

## [Version 1.3.21] — 2026-11-21

**PTs v1.3.21 — Система StopSend & FadeSend сообщений для аудиокью (MIDI / OSC) и интеграция в Инспектор триггеров.**

### [RU] Список изменений на русском языке

#### 🎛️ Система StopSend & FadeSend
* **Отправка команд при остановке и фейдауте:**
  * Разработана и внедрена система исходящих команд `StopSend` и `FadeSend`, срабатывающих при остановке (`On Stop`), старте затухания (`On Fade`) или в обоих случаях (`Both / Master Link`).
  * Поддерживаются протоколы **MIDI** (Note On/Off, CC, Program Change, Key/Channel Pressure с выбором виртуального устройства, канала 1–16 и значений Data 1 / Data 2) и **OSC** (любой целевой прибор из конфигурации, адрес сообщения и аргументы).
  * **On Stop** срабатывает мгновенно при ручной остановке кью (Stop, пробел, горячая клавиша, экшен остановки), а также при **естественном окончании воспроизведения аудиофайла (End of File)**.
  * **On Fade** срабатывает мгновенно в момент старта затухания кью (Fade, автофейд, экшен фейдаута).
* **Опциональный мастер-линк со StopAll и PanicFade:**
  * Каждая строка сенда имеет чекбокс `Link Master`.
  * При нажатии глобальных кнопок `StopAll` или `PanicFade` команды отправляются синхронно **только от тех кью, которые реально воспроизводились или находились в процессе затухания**, исключая ложный флуд по шине MIDI/OSC от неиграющих треков.
* **Интерфейс в Инспекторе (`Triggers`):**
  * В правой свободной области вкладки инспектора **Triggers** (отделена аккуратным вертикальным разделителем) размещена интерактивная панель `Stop & Fade Sends`.
  * Таблица `TableListBox` с компактными строками инбокса (аналогично Cue Points и MIDI/OSC):
    * `#` — порядковый номер команды.
    * `Event` — выбор события (`Stop`, `Fade`, `Both (Master)`).
    * `Type` — протокол (`MIDI` или `OSC`).
    * `Device` — выпадающий список доступных физических MIDI-портов или сетевых OSC-приборов.
    * `Message / Addr` — тип MIDI-сообщения или поле редактирования OSC-адреса.
    * `Data / Args` — параметры MIDI (`Канал, Нота/CC, Значение`) или аргументы OSC.
    * `Link` — чекбокс привязки к `StopAll` / `PanicFade`.
    * `Test` — кнопка немедленной тестовой отправки одиночной команды.
  * Панель оснащена кнопками `+ Add Send`, `Delete` (поддерживается клавиша Del) и `Test All` для проверки всех настроенных команд выбранного кью.
* **Сериализация и безопасность:**
  * Полное сохранение/загрузка секций `<STOP_FADE_SENDS>` в XML проекта `.pts`.
  * Поддержка истории Undo/Redo и копирования/вставки кью через буфер обмена.

---

## [Version 1.3.20] — 2026-11-21

**PTs v1.3.20 — Отключение автоматического перехода в матрицу по клику на выходы в плейлисте и ступенчатое вертикальное смещение (staggering) бейджей кью-поинтов на волноформе.**

### [RU] Список изменений на русском языке

#### 🎛️ Плейлист и Инспектор
* **Устранение вызова матрицы инспектора по клику на колонку выходов:**
  * Убран принудительный перехват клика в колонке Outputs (столбец 3), автоматически переключавший инспектор на вкладку матрицы (Audio Matrix).
  * Теперь одиночный клик мыши по выходам ведёт себя предсказуемо и стандартно: выделяет строку кью (или участвует в множественном выделении строк), не сбивая текущую открытую вкладку инспектора.

#### 🌊 Волноформа и Кью-поинты
* **Ступенчатое смещение близко расположенных бейджей (Staggering):**
  * Для кью-поинтов (CuePoint) на волноформе реализован алгоритм автоматического смещения всплывающих облачков/бейджей целевого действия вниз по вертикальным слотам при их близком взаимном расположении по времени.
  * Алгоритм полностью унифицирован с поведением маркеров (WaveComment): бейджи рассчитываются в порядке слева направо с шагом слотов 22 px, а при приближении к нижней границе волноформы безопасно сбрасываются на исходный верхний уровень.
  * В методе определения элемента под курсором (indCuePointIndexAt) добавлена точная 2D-проверка попадания мыши в прямоугольник смещённого бейджа/облачка, гарантирующая удобный выбор и подсветку (hover) даже при плотном скоплении кью-поинтов.

---

## [Version 1.3.19] — 2026-11-21

**PTs v1.3.19 — Комплексная оптимизация архитектуры, энергопотребления (Zero-Cost Idle) и сокращение размера исполняемого файла на 2.19 МБ.**

### [RU] Список изменений на русском языке

#### 🚀 Энергоэффективность и отзывчивость UI (Zero-Cost Idle)
* **Спящий режим UI-таймеров анимации:**
  * Устранён непрерывный опрос на 60 Гц в MainComponent. Таймер интерполяции панелей теперь запускается исключительно при открытии/закрытии сайдбара и инспектора (	riggerPanelAnimation()), и автоматически засыпает (stopTimer()) при достижении целевых координат. В состоянии покоя — 0 холостых пробуждений потока сообщений!
  * Таймер плавной прокрутки плейлиста SmoothTableListBox переведён в спящий режим: 60 Гц включаются только при активном жесте колеса мыши или плавной центровке выбранной строки, и мгновенно отключаются при завершении скольжения.
  * Таймер секундомера StopwatchComponent переведён на on-demand запуск: в покое и при паузе/сбросе таймер полностью остановлен. Устранён безусловный вызов 
epaint() секундомера из 10-герцового таймера часов в HeaderTransport.
  * Устранены холостые 60 FPS перерисовки всплывающих уведомлений ToastNotification: в статичной фазе удержания (Phase::Hold) холостой вызов 
epaint() отключён, перерисовка происходит только на кинетических фазах появления и растворения.

#### ⚡ Оптимизация аудиотракта и высокочастотной логики
* **Active-Only опрос в аудиотракте (FastMixerAudioSource):**
  * Взамен стандартного микшера JUCE разработан специализированный высокопроизводительный FastMixerAudioSource с интерфейсом ActiveAwareAudioSource.
  * Неактивные (остановленные) кью теперь мгновенно отсекаются по O(1)-проверке без вызова getNextAudioBlock, исключая сотни холостых очисток буферов и холостое суммирование нулей через SIMD ddFrom в каждом аудиоколбэке. При полном простое шоу аудиопоток формирует тишину за 1 операцию.
* **Ликвидация фантомного потока udioReadAheadThread:**
  * Полностью удалён неиспользуемый экземпляр потока udioReadAheadThread из AudioEngine. Чтение аудиофайлов теперь централизованно и lock-free управляется встроенным пулом AudioStreamWorker.
* **Оптимизация высокочастотного таймера LogicTimer (100 Гц):**
  * Введен предикат isAudioActive || isWaitActive, благодаря которому полностью остановленные кью мгновенно пропускаются в цикле 100 Гц. Для больших шоу на 300 кью число холостых проверок в секунду снижено с 30 000 до менее 100!
* **Пакетная квантовая загрузка в AsyncLoader:**
  * Загрузка проектов переведена с поштучной (1 кью за такт) на пакетную (до 20 кью / квант времени до 8 мс за такт таймера). Скорость открытия больших спектаклей выросла более чем в 15 раз: проект на 300 кью открывается за ~150–250 мс вместо 4–5 секунд.
* **Очистка кэша волноформ при смене проекта:**
  * Добавлен вызов 	humbnailCache.clear() при выгрузке шоу, что предотвращает накопление устаревших кэшей волновых форм в оперативной памяти.

#### 📦 Снижение размера бинарного файла (-2.19 МБ)
* **Сжатие стартового звука Start.flac:**
  * Несжатый 2.3 МБ PCM WAV сконвертирован в студийный 16-bit 48kHz FLAC размером 100 КБ (сжатие на 95.6% без потери качества). Встроенный декодер AudioFormatManager декодирует его напрямую из памяти.
* **Исключение неиспользуемых ресурсов SoundTouch:**
  * Из секции бинарных ресурсов BinaryData исключены служебные файлы сборки SoundTouch (Makefile.am, .sln, .vcxproj, .h.in), которые ошибочно компилировались внутрь исполняемого файла.
* **Отключение неиспользуемых подсистем JUCE:**
  * Через флаги компилятора отключен мёртвый код: JUCE_WEB_BROWSER=0, JUCE_USE_CURL=0, JUCE_PLUGINHOST_ARA=0, JUCE_PLUGINHOST_LV2=0.
* **Результат:** размер релизного бинарника снизился с **13.35 МБ (13 997 056 байт)** до **11.15 МБ (11 695 616 байт)**.

---


## [Version 1.3.18] — 2026-11-21

**PTs v1.3.18 — Плавная анимация (60 FPS) разворота инспектора на весь экран и сворачивания обратно.**

### [RU] Список изменений на русском языке

#### ✨ Плавная анимация разворота и сворачивания инспектора
* **Адаптивная экспоненциальная интерполяция на 60 FPS:**
  * Устранен моментальный скачок высоты при переключении полноэкранного режима инспектора (`resized()` больше не сбрасывает текущую высоту во время анимации, сохраняя только целевое значение `targetInspectorHeight`).
  * Частота главного таймера UI `MainComponent` повышена до **60 Гц** (`startTimerHz(60)`) для обеспечения безупречной кинематографичной плавности интерполяции всех элементов интерфейса.
  * Улучшена логика доводки (`settling`) в `timerCallback`: плавный экспоненциальный шаг с фактором `0.20f` органично за ~300 мс раскрывает инспектор на всю высоту плейлиста или возвращает его к стандартному размеру (225px) / закрывает (0px).
  * Корректно поддерживается изменение размера окна приложения как в процессе анимации, так и в развернутом состоянии: рабочая область плавно адаптируется без графических глитчей.

---

## [Version 1.3.17] — 2026-11-21

**PTs v1.3.17 — Новый табличный инспектор плейлиста в едином студийном стиле (MIDI/OSC), полное устранение ложных дропаутов при кроссфейде, восстановление волноформы с HUD-бейджем и эквалайзером, и функция разворота инспектора на весь экран плейлиста (ПКМ по стрелке).**

### [RU] Список изменений на русском языке

#### 📋 Новый дизайн и компоновка инспектора плейлиста (`Playlist Inspector`)
* **Переход на профессиональный `TableListBox` по аналогии с инспекторами MIDI и OSC:**
  * Список треков переведен с архаичного `ListBox` на современный трехколоночный `TableListBox` с заголовками:
    * **`#`** — порядковый номер трека (`01`, `02`...) с интерактивным янтарным треугольным индикатором воспроизведения напротив текущего играющего трека.
    * **`Name`** — название композиции с автоподстройкой ширины под размер окна, янтарным выделением активного трека и красной подсветкой отсутствующих на диске файлов.
    * **`Duration`** — хронометраж трека в удобном формате `ММ:СС` с аккуратным выравниванием по правому краю.
  * **Единый верхний тулбар управления:**
    * Кнопки `[ + Add Tracks ]`, `[ Delete ]`, `[ Copy ]`, `[ Paste ]` в фирменном темном стиле `FlatTabLookAndFeel`.
    * Переключатели `Shuffle Mode` (случайный порядок) и `Crossfade` (плавный переход).
    * Интерактивный горизонтальный бар слайдера времени кроссфейда `Time:` и выпадающий список кривой затухания `Type:` (`Linear`, `Equal Power`, `S-Curve`, `Exponential`, `Logarithmic`).
    * Подсказка горячих клавиш: `Del`, `Ctrl+C`, `Ctrl+V`, `Ctrl+A`.
  * **Адаптивная верстка:** панель автоматически перестраивается в один ряд при достаточной ширине (>= 760px) или в два компактных ряда на узких экранах (< 760px). Колонка с названием трека плавно занимает всю доступную ширину.
  * **Интерактивный выбор треков:** клик или двойной клик по строке трека в режиме паузы/остановки мгновенно загружает и отображает волноформу выбранного трека.
  * **Устранение графического артефакта:** убрана ошибочная вертикальная разделительная линия на координате `x = 590` на вкладке Basics, которая визуально рассекала элементы управления плейлиста.

#### 🔇 Полное устранение аудио-дропаутов при кроссфейде плейлиста
* **Выявление и ликвидация причин накопления дропаутов:**
  * Устранено холостое чтение звуковых блоков из остановленного `crossfadeTransportSource` в `AudioCore.h` во время обычного воспроизведения, вызывавшее ложные сигналы опустошения кольцевого буфера.
  * Проверка счетчика андерранов в `LogicEngine::timerCallback` ограничена периодом, когда кроссфейд действительно активен и воспроизводится (`isCrossfading && isPlaying`). В остальное время базовый уровень дропаутов синхронизируется.
  * Добавлен вызов `markSeekGrace()` в момент инициации кроссфейда для исключения всплеска счетчика дропаутов при стартовом чтении заголовка файла с диска в фоновом потоке `AudioStreamWorker`.
  * Реализовано корректное завершение кроссфейда: транспорт старого трека безопасно останавливается и отключается от источника (`setSource(nullptr)`), а счетчики сбрасываются.

#### 🌊 Восстановление волноформы и HUD-оверлей для плейлистов
* **Возвращение полноценной визуализации волноформы:**
  * Из `WaveformComponent::renderVectorWaveform` удалена статическая заглушка, блокировавшая отрисовку растра волноформы для плейлистов.
  * Волноформа теперь наглядно отображает активный играющий трек с плавным 60 FPS плейхедом и субпиксельным следованием.
  * Добавлен аккуратный плавающий HUD-бейдж вверху волноформы:
    * Отображение номера и названия трека: например, `[01/04] Track Name`.
    * Анимированный 4-полосный эквалайзер в такт воспроизведению.
    * Индикатор кроссфейда: `[X-Fade -> Next Track Name]` бирюзовым цветом в момент перехода.
  * Ручки обрезки начала и конца (Start/End trim) скрыты для плейлистов во избежание путаницы с одиночными аудио-кью.

#### ⛶ Разворот инспектора на весь экран плейлиста (ПКМ по стрелке)
* **Удобное масштабирование рабочего пространства для больших списков команд:**
  * По нажатию **ПКМ (правой кнопки мыши)** по шеврону инспектора (`InspectorToggleArrow`) инспектор разворачивается вверх на всю область плейлиста, сохраняя видимыми верхнюю волноформу и нижнюю панель транспорта.
  * Повторное нажатие ПКМ возвращает инспектор к стандартной высоте (225px).
  * Нажатие **ЛКМ** сохраняет привычное скрытие/раскрытие инспектора.
  * Нажатие клавиши **`Escape`** моментально восстанавливает инспектор из полноэкранного режима к стандартной высоте.
  * При изменении размеров окна приложения в развернутом состоянии высота инспектора автоматически адаптируется.

---

## [Version 1.3.16] — 2026-11-21

**PTs v1.3.16 — Исправление кликабельности кнопок управления в карточках матриц (ASIO Panel, Reset Driver, Remove Slot) и изоляция дочернего селектора устройств.**

### [RU] Список изменений на русском языке

#### 🛠️ Исправление кнопок в карточках аудиоустройств матрицы (`Audio & Matrix Setup`)
* **Восстановление полной кликабельности `[ ASIO Panel ]`, `[ Reset Driver ]` и `[ Remove Slot ]`:**
  * Устранена критическая проблема, из-за которой встроенный компонент `AudioDeviceSelectorComponent` автоматически расширял свою невидимую нижнюю область и перекрывал нижнюю панель кнопок управления слотом в Z-order, перехватывая все клики мыши.
  * Внутренний селектор параметров аудиоустройства изолирован в отдельный контейнер `devSelectorHolder`, строго ограниченный по высоте областью над строкой кнопок, что исключает любое наложение и перехват событий мыши.
  * Кнопкам управления `btnAsio`, `btnRestart` и `btnRemove` назначен приоритетный Z-порядок с принудительным выносом на передний план (`toFront`), гарантируя мгновенную реакцию на наведение курсора и клики.
  * Добавлен динамический пересчет геометрии при переключении типов устройств в селекторе и безопасный асинхронный вызов (`SafePointer` + `callAsync`) для удаления вторичных слотов.
  * Добавлена полная русская локализация названий и подсказок кнопок в `Translations.cpp` («Панель ASIO», «Сброс драйвера», «Удалить слот»).

---

## [Version 1.3.15] — 2026-11-21

**PTs v1.3.15 — Упрощение настроек аудиоустройств: удаление миллисекунд и скрытие выбора буфера из карточек устройств, надежный двусторонний глобальный профиль аудиобуфера и тумблер скрытия счетчика дропаутов в транспорте (View menu).**

### [RU] Список изменений на русском языке

#### 🎧 Упрощение настроек аудиоустройств (`Audio & Matrix Setup`)
* **Очистка карточек слотов от выпадающих списков буфера и миллисекунд:**
  * Из раскрывающихся карточек аудиоустройств (`DeviceSlotCard`) скрыт выпадающий список размера буфера и его подписи, перегружавшие интерфейс миллисекундами.
  * Для ASIO-устройств управление аппаратным буфером оставлено строго за фирменной панелью управления звуковой карты через кнопку `[ ASIO Panel ]`.
  * Информационная строка статуса карточки переведена на чистый показ сэмплов: например, `48000 Hz | 1024 spls | 2 out` (без сбивающих оператора миллисекунд).
  * Устранены дублирующие внутренние кнопки JUCE (`showUIButton` / `resetDeviceButton`), карточка устройства стала на 60px компактнее и аккуратнее.

#### ⚙️ Двустороннее применение аудиобуфера в Глобальных настройках
* **Исправлена работа `Audio Buffer Profile` в `Global Settings`:**
  * Реализовано полноценное двустороннее применение выбранного профиля (2048, 1024 или 512 сэмплов) ко всем активным non-ASIO устройствам (WASAPI / DirectSound). Ранее буфер мог только увеличиваться вверх, но не уменьшался обратно.
  * ASIO-карты не затрагиваются глобальным профилем — их аппаратная буферизация остается под полным контролем родного драйвера звуковой карты.
  * Из названий профилей удалены миллисекунды (`Show Safe (2048 smp)`, `Balanced (1024 smp)`, `Low Latency (512 smp)`, `Custom / Driver Default`).

#### 🎛️ Тумблер счетчика дропаутов в меню `View`
* **Спокойный режим для оператора в панели транспорта:**
  * В меню `View` добавлен переключатель **`Show Dropout Counter in Transport`** («Показывать счетчик дропаутов в транспорте»).
  * По умолчанию счетчик дропаутов **выключен (OFF)**: оператор видит в транспорте только аккуратный, спокойный монитор загрузки CPU с полосой нагрузки без тревожных надписей `Dropouts: 0` или красных алертов.
  * В случае критического зависания драйвера (Watchdog) виджет по-прежнему надежно предупреждает оператора янтарным индикатором `[!] DRIVER STALL` и предлагает сброс драйвера в 1 клик.
  * При необходимости оператор может включить отображение счетчика в меню `View` в любой момент. Вся телеметрия и подробная диагностика дропаутов всегда фиксируются в логах и доступны через меню `Tools -> Detailed Dropout Diagnostics...`.
  * Состояние тумблера сохраняется в глобальных настройках программы.

---

## [Version 1.3.14] — 2026-11-20

**PTs v1.3.14 — Горизонтальные слайдеры во всех DSP-эффектах шин, четкое разграничение окон компрессора и лимитера, новый визуализатор лимитера со скроллингом осциллограммы и пресетами.**

### [RU] Список изменений на русском языке

#### 🎚️ Замена крутилок на эргономичные горизонтальные слайдеры (Horizontal Sliders Everywhere)
* **Параметрический эквалайзер (EQ):** крутилки заменены на аккуратные горизонтальные фейдеры с точным цифровым отображением значений справа:
  * Полосы 1–4: частота (`Freq`), усиление (`Gain`), добротность (`Q`) управляются горизонтальными слайдерами с подписями единиц измерения (`Hz`, `dB`, `Q`).
* **Шинный компрессор (Bus Compressor):**
  * Полноразмерные горизонтальные слайдеры для `Threshold` (-60..0 дБ), `Ratio` (1:1..20:1), `Attack` (1..200 мс), `Release` (10..1000 мс) и `Makeup Gain` (0..+24 дБ).
* **Пиковый лимитер (Brickwall Limiter):**
  * Горизонтальные слайдеры для `Ceiling` (порог отсечки -12..0 дБ) и `Release` (5..500 мс).

#### 🪟 Четкое разграничение окон компрессора и лимитера (Dedicated Tabbed Windows)
* **Раздельные вкладки/окна модулей:**
  * `[ 1: EQUALIZER ]` — интерактивный 4-полосный параметрический эквалайзер с перетаскиванием узлов мышью и колесом добротности.
  * `[ 2: BUS COMPRESSOR ]` — выделенное окно компрессора с динамической кривой передачи (Transfer Function), живой точкой рабочей баллистики, индикаторами IN/OUT/GR и горизонтальными слайдерами.
  * `[ 3: BRICKWALL LIMITER ]` — полностью отдельное, выделенное окно пикового лимитера.

#### 📊 Новый визуализатор пикового лимитера (`OutputLimiterVisualizer`)
* **Индикатор срабатывания (LIMIT LED):** неоновый светодиод с глубоким затемнением в покое и ярким свечением/ореолом при превышении порога отсечки с цифровым отображением Gain Reduction в реальном времени.
* **Бегущая осциллограмма (Scrolling Histogram):** динамический 150-точечный график выходного уровня волны (голубая заливка) и пиков подавления лимитера (красные импульсы вниз).
* **Горизонтальная линия Ceiling:** наглядная линия порога отсечки с цифровым бейджем прямо на графике.
* **Быстрые пресеты в один клик:**
  * Пресеты компрессора: `[ 2:1 Gentle ]`, `[ 4:1 Master Glue ]`, `[ 8:1 Dialog ]`, `[ 12:1 Punchy ]`.
  * Пресеты лимитера: `[ -0.1 dB True Peak ]`, `[ -0.5 dB Digital Safety ]`, `[ -1.0 dB Broadcast ]`, `[ -2.0 dB PA Safe ]`.

---

## [Version 1.3.13] — 2026-11-20

**PTs v1.3.13 — Произвольная группировка любого количества каналов в шины (N-канальные группы), объединенные карточки с мастер-контролями, устранение артефактов подложек и студийный инспектор DSP с интерактивным 4-полосным параметрическим EQ и динамической кривой компрессии.**

### [RU] Список изменений на русском языке

#### 🔗 Произвольная группировка выходов (N-Channel Bus Groups)
* **Сняты любые ограничения:** пользователь может объединять в группу произвольное количество физических выходов (2, 3, 4, 5.1, 7.1, 8, 16 каналов и более) без ограничений только стерео или квадро.
* **Интуитивное создание и управление группами:** в выпадающем списке `Group` на карточке выхода доступны варианты:
  * `[ Standalone (Independent) ]` — одиночный независимый канал;
  * `[ Group N: Name (K ch) ]` — добавление канала в уже существующую группу;
  * `[ + Create New Group... ]` — создание новой группы с автоматическим выделением свободного ID.
* **Объединенные карточки групп (`OutputGroupCard`):**
  * Слинкованные выходы визуально объединяются в единую монолитную консольную карточку с индивидуальным цветовым акцентом шины.
  * Каждый канал внутри карточки представлен компактным суб-стрипом с собственным индикатором уровня (VU Meter), выбором устройства и физического порта.
  * В правой части карточки размещена общая секция шины (**Bus Master Section**): единый фейдер Trim, регулятор Delay, кнопки Mute и DSP шины.

#### 🎛️ Интерактивный DSP-инспектор уровня флагманских плагинов (Output DSP Rack Overhaul)
* **Архитектура в стиле DSP-инспектора и современных плагинов:** диалоговое окно DSP разделено на удобные вкладки:
  * **1: PARAMETRIC EQUALIZER** — интерактивный 4-полосный параметрический эквалайзер;
  * **2: DYNAMICS & LIMITER** — динамический компрессор и пиковый лимитер с передаточной характеристикой и светодиодными индикаторами.
* **Интерактивный визуализатор EQ (`OutputEqVisualizer`):**
  * Полноразмерный график АЧХ (20 Гц – 20 кГц, от -18 до +18 дБ) с логарифмической сеткой частот.
  * Интерактивное перетаскивание узлов 4-х полос мышью (частота по горизонтали, гейн по вертикали).
  * Регулировка добротности (Q) вращением колеса мыши над выбранным узлом.
  * Информационный HUD в реальном времени, отображающий параметры полосы при наведении и перетаскивании.
  * Синхронные регуляторы под графиком с переключением типов фильтров (Low Cut / Low Shelf, High Cut / High Shelf).
* **Динамический визуализатор компрессора (`OutputCompVisualizer`):**
  * Визуализация передаточной характеристики (Transfer Function Curve) от -60 до 0 дБ с отображением точки перегиба (Knee).
  * Живой индикатор рабочей точки (Operating Ballistics Dot) со сглаживанием баллистики и неоновым свечением.
  * Трехполосный светодиодный измеритель реального времени: **IN** (входной уровень), **OUT** (выходной уровень), **GR** (Gain Reduction).

#### 🧹 Устранение визуальных артефактов («плашек» под карточками)
* **Очистка свернутых слотов устройств:** устранено просвечивание внутренних элементов управления селектора драйверов при свернутом состоянии слота (`devSelector` теперь скрывается и изолируется).
* **Устранение жестко прописанных бейджей:** удалены старые фоновые наложения `tagRect`, перекрывавшие заголовки и кнопки удаления каналов.

---

## [Version 1.3.12] — 2026-11-20

**PTs v1.3.12 — Стерео- и квадро-линкование выходов с DSP рэком (EQ, Компрессор, Лимитер), исправление отклика слотов устройств, автосброс плейхеда при Stop Tail и устранение зависания плейхеда у коротких файлов.**

### [RU] Список изменений на русском языке

#### 🎛️ Объединение карточек выходов в стерео-пары и квадро-группы (Link Modes)
* **Селектор связывания (Mono / Stereo Pair / Quad Group):** на каждой карточке выхода (`OutputStripCard`) добавлен селектор группировки.
* **Визуальные плашки и цветовые акценты:**
  * Стерео-пары (например, OUT 1 и OUT 2) выделяются бирюзовой рамкой и бейджами `STEREO [L]` / `STEREO [R]`.
  * Квадро-группы выделяются фиолетовым акцентом и бейджами `QUAD [1/4]..[4/4]`.
* **Связанное управление (Gang Controls):** изменение уровня Trim, Mute или Delay на любом из каналов группы автоматически и синхронно обновляет связанные каналы.

#### 🎚️ Профессиональный рэк эффектов для шин-выходов (Output Bus DSP Rack)
* **Кнопка «DSP» на карточках выходов:** открывает полнофункциональный диалог обработки шины/выхода. Если на выходе включен хотя бы один эффект, кнопка подсвечивается зеленым цветом `DSP [Active]`.
* **Стереофонический связанный процессинг:** для объединенных стерео-пар компрессия и эквализация обрабатываются как единый стереопроцесс с общей настройкой и слинкованным детектором (L+R), предотвращающим смещение стереопанорамы.
* **4-полосный параметрический эквалайзер:**
  * Интерактивный график АЧХ (20 Гц – 20 кГц, от -18 до +18 дБ) с сеткой частот и динамической отрисовкой результирующей кривой.
  * Полоса 1 (Low): переключение Low Shelf / Low Cut, Freq (20–1000 Гц), Gain (±18 дБ), Q (0.3–5.0).
  * Полоса 2 (Mid-Low): Peak, Freq (50–5000 Гц), Gain (±18 дБ), Q (0.3–10.0).
  * Полоса 3 (Mid-High): Peak, Freq (200–15000 Гц), Gain (±18 дБ), Q (0.3–10.0).
  * Полоса 4 (High): переключение High Shelf / High Cut, Freq (1000–20000 Гц), Gain (±18 дБ), Q (0.3–5.0).
  * Кнопка Bypass EQ и кнопка сброса «Reset Flat».
* **Студийный компрессор (Feed-Forward):**
  * Регуляторы: Threshold (-60..0 дБ), Ratio (1:1..20:1), Attack (1..200 мс), Release (10..1000 мс), Makeup Gain (0..24 дБ).
  * Аппаратный живой индикатор Gain Reduction (GR) со светодиодной шкалой и цифровым показателем в реальном времени.
* **Пиковый лимитер (Brickwall Peak Limiter):**
  * Порог отсечки / Ceiling (-12..0 дБ), Release (5..500 мс).
* **Полная сохранность в проекте:** все настройки группировки и параметры DSP сохраняются в проектный XML-файл (`<DSP ...>`) и восстанавливаются при загрузке.
* **100% Real-Time Safe:** обработка построена на предвыделенных IIR-фильтрах и lock-free алгоритмах без каких-либо аллокаций памяти в аудиопотоке.

#### 🎯 Устранение бага клика слотов устройств в окне аутпутов
* **Клик и Hover по всей площади шапки слота:** для текстовых меток `lblSlotTitle`, `lblStatusChip`, `lblSummaryLine1`, `lblSummaryLine2` отключен перехват кликов мыши (`setInterceptsMouseClicks(false, false)`). Ранее метки поглощали события мыши, из-за чего слот реагировал на клик и наведение только по самому краю рамки (2 px). Теперь вся 70-пиксельная шапка слота мгновенно откликается на клик в любую точку.

#### ⏱️ Исправление сброса плейхеда при Stop Tail (0.3 с) и остановке
* **Корректный возврат в начало (startTime / 0.0):** устранена ошибка, из-за которой при остановке со Stop Tail (`stopReleaseTime > 0.0`) или плавном затухании позиция трека оставалась в точке завершения затухания. Теперь сразу по окончании хвоста позиция гарантированно сбрасывается в `startTime` (или 0.0 для плейлистов), синхронизируются кью-поинты и обновляется UI.

#### 🔄 Устранение зависания плейхеда и перерисовка плейлиста у коротких файлов
* **Гарантированное обновление плейлиста:** в `LogicEngine` добавлено отслеживание перехода состояния воспроизведения (`wasActiveLastFrameUI`). При естественном завершении трека, срабатывании EOF (`hasStreamFinished()`) или остановке таблица плейлиста мгновенно принудительно перерисовывается, исключая «залипание» прогресс-бара в строке коротких звуковых эффектов.

---

## [Version 1.3.11] — 2026-11-20

**PTs v1.3.11 — UX-апгрейд окна Audio & Matrix Setup: плавная 60 FPS анимация разворота слотов как в инспекторе, поворотный векторный шеврон, тактильный Hover-отклик, увеличенный масштаб карточек и устранение артефактов кодировки.**

### [RU] Список изменений на русском языке

#### 🏹 Поворотная стрелка и плавная анимация раскрытия слотов (как в Инспекторе)
* **Векторный вращающийся шеврон (`SlotToggleArrow`):** взамен неинтуитивной кнопки с текстовым символом создана специализированная поворотная стрелка с тактильной подложкой (Grab Bar). Стрелка направлена вниз при свернутом слоте и плавно разворачивается вверх на 180° при раскрытии.
* **Плавная анимация раскрытия (60 FPS Easing):** карточки слотов аудиоустройств больше не прыгают мгновенно между состояниями. Высота плавно интерполируется с мягким замедлением (ease-out), элементы управления настройками драйвера и селекторы плавно проявляются через альфа-канал, а соседние слоты мягко сдвигаются вниз/вверх.
* **Интуитивный Hover и клик по всей шапке:** при наведении курсора на верхнюю часть карточки слота шапка мягко подсвечивается, рамка окрашивается в акцентный цвет (оранжевый для Master Clock, бирюзовый для вторичных слотов), курсор меняется на указатель руки, а клик в любое место шапки запускает разворот.

#### 🔍 Увеличенный масштаб и улучшенная читаемость (No More Cramped UI)
* **Больше воздуха в окне:** базовый размер окна увеличен до 1440×760 px, минимальный лимит расширен до 920×560 px с поддержкой растягивания вплоть до 4K.
* **Увеличенные карточки выходов (Outputs Deck):**
  * Ширина увеличена с 215 до 245 px, высота — с 310 до 360 px.
  * Размеры шрифтов заголовков и названий увеличены до 13.0 pt bold.
  * Выпадающие списки устройств и аппаратных каналов расширены до 26 px в высоту, благодаря чему длинные имена аудиоинтерфейсов отображаются без обрезки.
  * Слайдеры Trim и Delay стали выше (24 px) с увеличенными полями ввода (54×20 px) и более четкими шкалами.
* **Расширенная левая панель аудиоустройств:**
  * Ширина левой панели увеличена с 340 до 380 px.
  * Встроенный селектор `AudioDeviceSelectorComponent` получил полноценные 290 px высоты, исключая прокрутку и сжатие списков доступных буферов и частот дискретизации.
* **Четкие VU-метры:** ширина вертикального индикатора увеличена до 26 px, добавлены насечки -24 dB, -12 dB, -6 dB, 0 dB, а цифровой пиковый индикатор получил крупный шрифт 10.5 pt bold.

#### 🛡️ Векторные светящиеся LED-индикаторы и чистая кодировка
* **Устранение артефактов `â¡` и `â`:** нестандартные многобайтовые символы в строковых литералах C++ заменены на аппаратные векторные LED-индикаторы (`g.fillEllipse`) с ореолом свечения и чистые ASCII-метки статуса. Векторные индикаторы никогда не искажаются компилятором MSVC и одинаково безупречно отображаются на любых версиях Windows и локалях.

---

## [Version 1.3.10] — 2026-11-20

**PTs v1.3.10 — Полный редизайн окна Audio & Matrix Setup: единое двухзонное рабочее пространство без вкладок, встроенная inline-настройка аудиоинтерфейсов и ASIO, вертикальные концертные VU-метры с Peak-Hold и чипы статуса Online/Offline.**

### [RU] Список изменений на русском языке

#### 🎛️ Единое двухзонное пространство Audio & Matrix Setup
* **Отказ от неудобных вкладок:** окно настройки аудио и матрицы выходов больше не разделено на изолированные вкладки «Outputs & Matrix» и «Audio Devices & ASIO». Теперь вся конфигурация видна и доступна на одном экране одновременно.
* **Левая панель — Слоты аудиоустройств и драйверы:**
  * Компактные карточки для каждого слота (Слот 1 — Master Clock, Слот 2+ — Secondary).
  * Индикаторы состояния подключения в реальном времени: зеленый чип `● Online` и красный `○ Offline`.
  * Информативная сводка в свернутом виде: название устройства, тип драйвера (ASIO / Windows Audio Exclusive), текущая частота дискретизации, размер буфера, расчетная задержка в миллисекундах и число физических выходов.
  * Интерактивное раскрытие (`▼` / `▲` или клик по шапке): разворачивает встроенный компонент настройки аудиоустройства (`juce::AudioDeviceSelectorComponent`) прямо внутри панели без открытия модальных окон!
  * Быстрый доступ к панели управления ASIO (`[ ASIO Panel ]`), кнопка перезапуска драйвера (`[ Reset Driver ]`) и удаление дополнительных слотов.
* **Правая зона — Карточки выходных каналов (Outputs Deck) и PFL Audition:**
  * **Консольные вертикальные VU-метры:** на каждой карточке выхода слева расположен вертикальный многосегментный индикатор уровня с плавным цветовым градиентом (зеленый / салатовый / желтый / оранжевый / красный при перегрузке).
  * **Цифровой Peak Readout и Peak-Hold:** сверху каждого VU-метра отображается точное значение пикового уровня в dB (с фиксацией `CLIP` при 0 dB), а на шкале удерживается горизонтальная линия пикового значения для удобного мониторинга на репетициях и спектаклях.
  * **Индикаторы привязки к слотам:** на каждой карточке отображается статус устройства (например, `● Slot 1 (Online)` или `○ Slot 2 (Offline)`).
  * **Эргономика органов управления:** переименование выхода, выбор устройства и аппаратного канала, слайдеры Trim (dB) и Delay (ms с автоматическим пересчетом в метры дистанции акустических систем), фазовая инверсия (`Phase: Norm/Inv`) и заглушение (`Mute`).
  * **Выделенная секция PFL Audition (Наушники / Мониторинг):** отдельная карточка справа с собственным бирюзовым VU-метром, регулятором громкости наушников и гибкой маршрутизацией стереопар или кастомных каналов.
* **Нижняя панель пресетов:**
  * Быстрый выбор и применение пресетов матрицы (Stereo 2-Out, Quad 4-Out, 5.1/6-Ch Surround, 8-Ch Theater Deck, а также пользовательские `.ptmatrix`).
  * Кнопки сохранения, загрузки из файла и сброса к заводским настройкам по умолчанию.
  * Сводная строка статуса проекта: число активных выходов и готовность тракта PFL.

---

## [Version 1.3.9] — 2026-11-18

**PTs v1.3.9 — Умный Auto-Heal путей аудиофайлов, бронебойный и верифицированный Export Bundle, регистрация MediaFoundation в фоновых задачах и подготовка к релизу 1.4.**

### [RU] Список изменений на русском языке

#### 🔗 Интеллектуальный Auto-Heal путей проекта (Auto-Relink)
* **Бесшовный перенос между компьютерами:** при загрузке спектакля на другом компьютере (например, при переносе с монтажного ПК на рабочий ноутбук) программа больше не выдает красные плашки `MISSING` и не требует ручного запуска перелинковки, если папка со спектаклем скопирована целиком.
* **Каскадный поиск файлов:** если абсолютный путь к файлу с другого диска недоступен, PTs мгновенно и без задержек проверяет:
  1. Папку проекта (рядом с файлом `.ptsh`);
  2. Папку бандла `AudioFiles/`;
  3. Стандартные подпапки `Audio/`, `Media/`, `Tracks/`, `Sounds/`, `Files/`;
  4. Поддиректории на 1 уровень вглубь относительно расположения проекта.
* **Поддержка всех типов кью:** авто-восстановление путей работает как для стандартных звуковых кью (`CueType::Audio`), так и для плейлистов (`CueType::Playlist`) при начальной загрузке и при переключении треков на лету (`loadPlaylistTrack`).
* **Журналирование:** каждый автоматически привязанный файл фиксируется в журнале спектакля и сессионном логе (`[Auto-Heal] Auto-relinked...`).

#### 📦 Капитальный ревиз и целостность Export Bundle (Pack & Go)
* **Устранение недокопированных и битых файлов:** полностью переработан механизм записи и копирования файлов в `ExportTask`. Внедрена строгая проверка размера файлов после копирования (`destFile.getSize() == srcFile.getSize()`).
* **Безопасная конвертация форматов:** при сбое или прерывании процесса ресемплирования/конвертации недописанный файл немедленно удаляется, а задача автоматически выполняет резервное побайтовое копирование оригинального файла без потерь данных.
* **Поддержка современных форматов и MP3 в экспорте:** в `ExportTask` интегрирован кодек `MediaFoundationAudioFormat`.
* **Авто-исправление путей при экспорте из Хаба:** при создании бандла из `ProjectHubComponent` для проектов, созданных на других машинах, исходные треки автоматически находятся через `Auto-Heal`.
* **Подробный отчет:** по завершении экспорта диалог и логгер отображают точный отчет о количестве упакованных файлов, предупреждениях и найденных нестыковках.

---

## [Version 1.3.8] — 2026-11-18

**PTs v1.3.8 — Show-Safe Lock-Free Audio Engine, глубокая диагностика и телеметрия сессий, MediaFoundation асинхронное чтение MP3, устранение скрытых дропов стриминга, аудит PFL и адаптивная матрица выходов.**

### [RU] Список изменений на русском языке

#### 🛡️ Новый Show-Safe Lock-Free аудиодвижок и стриминг
* **Устранение микрофризов без счетчика сбоев:** внутренние опустошения кольцевого буфера стриминга (`st.underrunCount`) теперь мгновенно связываются с общим счётчиком сбоев, логом показа и индикатором в статус-баре с указанием точного имени виновного трека.
* **Асинхронное декодирование через MediaFoundation:** формат MP3 переведён на системный декодер Windows MediaFoundation. Размер начального предзагруженного буфера увеличен с 8k до 64k сэмплов, а рабочий чанк — до 32k.
* **Ликвидация утечки `wantFill`:** остановленные и перемотанные треки больше не создают паразитной нагрузки на дисковый поток в фоне (`AudioStreamWorker`).
* **Безопасная предзагрузка в RAM (zero-dropout mode):** оптимизирован порог безопасности памяти, внедрён двухпроходный preloader (быстрый старт первых 2.8 сек + полный трек в фоне) и наглядные плашки `[RAM Full]`, `[RAM Head]`, `[Stream]` при запуске.

#### 📊 Модернизированная система логирования и телеметрия
* **Диагностический паспорт сессии:** при запуске программа фиксирует в заголовке лога: версию и билд Windows, модель процессора, физические и логические ядра, тактовую частоту, доступную и общую память RAM, точность системного таймера (1.0 мс) и активную звуковую карту.
* **Мониторинг питания и троттлинга процессора:** логгер в реальном времени отслеживает переключение ноутбука на батарею (DC/AC), заряд аккумулятора и фиксирует предупреждения о риске троттлинга CPU.
* **Технический паспорт запуска кью:** каждое нажатие GO / запуск кью снабжается подробным техническим паспортом: источник команды (UI / Remote IP / MIDI / OSC / Follow), формат файла и кодек, границы звучания, матричная маршрутизация шин и режим кэширования.
* **Аудит Web Remote:** входящие команды мобильного пульта логируются с указанием IP-клиента без спама от периодического опроса статуса.
* **FIFO ротация 100 МБ:** автоочистка старых логов при превышении суммарного объема папки в 100 МБ, контекстное меню виджета и пункты меню Tools для быстрого открытия папки и экспорта лога на Рабочий стол в один клик.

#### 🎛️ Матрица выходов и PFL-прослушивание
* **Ремонт PFL-тракта:** восстановлена сквозная подача сигнала `pflScratchBuffer` в инспекторе и файловом менеджере, устранены конфликты маршрутизации после объединения матрицы.
* **Адаптивный скролл и компоновка матрицы:** каналы выходов больше не выпадают за границы диалога при добавлении более 3 выходов; добавлена плавная горизонтальная прокрутка и закрепленная секция PFL.
* **Очистка меню и дублирования:** устаревшие параметры PFL убраны из глобальных настроек; меню `Setup` объединено в единый логичный пункт `Audio & Matrix Setup...`.

---

## [Version 1.3] — 2026-10-22

**PTs v1.3 [Cicada] — маркеры прямо на дорожке и живая автоматизация громкости и панорамы, LTC-таймкод обычным звуком, видеофайлы как полноценные кью, новое меню `Tools` с автоматической проверкой готовности к показу, переработанная волноформа с зумом и угловыми ручками, переименование проектов, библиотеки расписаний, расширенный журнал показа и новые горячие клавиши.**
*Official Release: wave markers right on the track and live volume/pan automation, LTC timecode as ordinary audio, video files as full cues, a new `Tools` menu with automated show-readiness checks, a reworked zoomable waveform with corner handles, project renaming, scheduler libraries, an extended show log and new hotkeys.*

---

### [RU] Список изменений на русском языке

#### 📍 Маркеры на дорожке (Markers, `F6`)

* **Что это даёт:** маркер — короткая подпись с временем прямо на звуковой дорожке. В программе они называются «волновые комментарии» (Wave Comments). Через них удобно отмечать реплики актёров, подсказки режиссёру и технические отметки, а потом мгновенно перепрыгивать курсором воспроизведения к нужному месту.
* **Где найти:** вкладка `Markers` в нижней панели инспектора, клавиша `F6`. Вкладка работает с аудио-кью.
* **Как пользоваться:**
  * Поставить маркер: нажать `+ Add Marker` в той позиции, где сейчас играет звук; или на волноформе нажать `Ctrl` + левая кнопка мыши и вписать текст в окно `Wave Comment`.
  * Изменить текст: `Ctrl` + правая кнопка мыши по маркеру — откроется окно `Edit comment text:` с кнопками `OK`, `Delete`, `Cancel`. В самой вкладке текст правится в поле `Prompt / Comment:`.
  * Переместить маркер по времени: перетащить его мышью прямо на волноформе.
  * Перейти к маркеру: кликнуть по строке в списке, нажать `[-] Prev` или `[+] Next`, нажать клавиши `-` и `+`, либо отправить сетевую команду `/nextmarker` или `/prevmarker`.
  * Удалить: кнопка `Delete` в списке (можно выделить несколько маркеров) или клавиша `Del`.
  * Вид на дорожке: вертикальная линия с флажком-треугольником. Текст маркера появляется подсказкой за пару секунд до того, как курсор до него дойдёт, и гаснет через секунду после прохода. Обычный маркер фиолетовый, под курсором — бирюзовый, уже пройденный — серый.
* **ПРИМЕЧАНИЕ:** маркеры сохраняются вместе со спектаклем и переносятся при копировании кью. Изменение текста и времени прямо в инспекторе, а также перетаскивание маркера мышью, не отменяются кнопкой `Ctrl+Z` — отменяются только добавление и удаление.

#### 📈 Автоматизация громкости и панорамы (Automations, `F7`)

* **Что это даёт:** автоматизация — «живая» дорожка, которая сама меняет громкость или панораму кью в течение её звучания. Например: громкость плавно поднимается с шестой секунды, а к десятой панорама уходит влево. Раньше такой «движок» приходилось собирать вручную из десятков отложенных команд — теперь это одна полоса с несколькими точками.
* **Где найти:** вкладка `Automations` в инспекторе, клавиша `F7`. Слева — список дорожек (громкость и панорама), справа — редактор выбранной точки и список точек. Кнопки: `+ Add` (создать дорожку — варианты `Volume` и `Pan`), `Delete`, `+ Add Point`, `Delete`, `Clear All Points`. Поля: `Time (s):`, `Value:`, `Tension:`.
* **Как пользоваться:**
  1. Нажать `+ Add` и выбрать `Volume` (громкость) или `Pan` (панорама).
  2. Нажать `+ Add Point` — точка встанет в текущее место звучания.
  3. Задать время и значение точки в полях `Time (s):` и `Value:`.
  4. Ползунком `Tension:` задать характер перехода между точками: среднее положение — ровный переход; вправо — движение начинается медленно и разгоняется (мягкое нарастание); влево — движение стартует быстро и плавно затухает.
  5. Кнопка `A` на панели волноформы (`Toggle Automation`) показывает дорожки прямо на дорожке звука. Там же точку можно поставить кликом, перетащить или удалить правой кнопкой мыши.
  * Вид дорожки: кривая с точками; выключенная дорожка нарисована пунктиром. В списке точка показана как `Time`, `Value`, `Tension`. Для громкости значение показывается в децибелах, для панорамы — в процентах от центра.
* **ПРИМЕЧАНИЕ:** автоматизируются пока только громкость и панорама — скорость и высоту тона автоматизировать нельзя. При копировании кью дорожки автоматизации не переносятся (маркеры и точки Cue Point переносятся). Ошибочные действия отменяются через `Ctrl+Z`.

#### ⏱ LTC — таймкод обычным звуком

* **Что это даёт:** LTC — это «звуковой» таймкод: обычный сигнал времени, но переданный обычным звуком. Его слышно или принимает любой приёмник таймкода — световые пульты, видеосерверы, звуковые карты. Нужен там, где приём таймкода по MIDI или по сети неудобен или ненадёжен.
* **Где найти:**
  * `Setup -> LTC Audio Setup...` — окно `LTC Audio Output Setup`, где выбирается физическое устройство вывода именно для таймкода. Это может быть отдельный выход звуковой карты.
  * `Setup -> Global Settings...`, вкладка `Timecode`: `LTC Output Device:` и кнопка `Setup LTC Device...`, `LTC Channel:` (`Left (Ch 1)`, `Right (Ch 2)`, `Both (Stereo)`), `LTC Gain:` (от −36 до 0 dB), кнопка `TEST TONE` (и `STOP TEST TONE`), `Frame Rate (FPS):` (`24 FPS (Film)`, `25 FPS (PAL/EBU)`, `29.97 FPS (Drop-Frame)`, `30 FPS (SMPTE)`).
  * Вкладка `Triggers` инспектора, у каждой кью: `Timecode Output:` — варианты `OFF`, `MTC`, `LTC (Audio)`, `MTC + LTC`; рядом `Timecode FPS:` и `Generate Timecode (Start At):` с полями часов, минут, секунд и кадров.
* **Как пользоваться:**
  1. Выбрать устройство вывода таймкода в `Setup -> LTC Audio Setup...`.
  2. В глобальных настройках выбрать канал, уровень и частоту кадров.
  3. Кнопкой `TEST TONE` убедиться, что сигнал идёт на нужный выход — после проверки сигнал выключится сам.
  4. В кью выбрать режим в `Timecode Output:` и при необходимости задать начальное время счётчика. При запуске кью таймкод пойдёт сам и остановится вместе со звуком.
* **ПРИМЕЧАНИЕ (важно):** передача таймкода по OSC в версии 1.3 отключена: в списке `Timecode Output:` больше нет вариантов `OSC` и `BOTH`, а спектакли, созданные в 1.2, при открытии переводятся в режим `OFF`. Остальная работа с OSC (приём команд, запуск кью из сети, отправка команд на пульты) не изменилась. Таймкод LTC монофонический: в режиме `Both (Stereo)` в оба канала идёт один и тот же сигнал.

#### 🎬 Видео-аудио

* **Что это даёт:** теперь в спектакль можно положить не только звуковой файл, но и видео: программа сама возьмёт из него звуковую дорожку, построит по ней волноформу и даст управлять ею как обычной кью. Удобно, когда актёру или звукорежиссёру нужен видеоряд из постановки, а монтировать отдельный звук под него не хочется.
* **Где найти:** как обычно — `File -> Add Audio Cue...` или перетащить файл в плейлист.
* **Как пользоваться:** перетащить видеофайл в плейлист, дождаться построения волноформы и настроить кью как обычную: `Start At`, `End At`, выход, фейды, триггеры. Поддерживаются `.mp4`, `.mov`, `.avi`, `.mkv`, `.m4a`, `.m4v` (а также `.wma`, `.wmv`).
* **ПРИМЕЧАНИЕ:** берётся только первая звуковая дорожка видео. Программа ничего не пишет в эти файлы — только читает. Поддержка работает в Windows.

#### 🧰 Меню `Tools` и проверка готовности к показу

* **Что это даёт:** в версии 1.3 появилось отдельное меню `Tools` с инструментами, которые помогают убедиться, что пульт не подведёт на показе.
* **Где найти:** главное меню `Tools`. Пункты: `Automated Stress Test (Fuzz)...`, `Reset Audio Dropout Counter`, `Detailed Dropout Diagnostics...`, `Live Show Log`.
* **Как пользоваться:**
  * `Tools -> Automated Stress Test (Fuzz)...` — автоматическая проверка «на живой» шоу. Программа сама начинает и останавливает кью, двигает фейдеры, меняет пресеты эффектов, прокручивает звук и переключает Undo/Redo, пока идёт тест.
  * В окне `Automated Stress Test (Fuzz Test)` выберите `Test Duration:` — `1 Minute (Smoke Test)`, `3 Minutes (Focused Fuzz)`, `5 Minutes (Standard Premiere Certification)`, `10 Minutes (Deep Endurance Soak)`, `Continuous (Until Stopped)`.
  * Задайте `Triggering Intensity:` — `Rapid Triggering (35 ms / ~28 ops/s)`, `Extreme Flood (15 ms / ~65 ops/s)`, `Moderate Pace (75 ms / ~13 ops/s)`.
  * Отметьте, что именно проверять: транспортные команды, прямые действия с кью, фейдеры и ползунки, пресеты эффектов, произвольная перемотка звука, циклы Undo/Redo и восстановление уровня 0 dB по окончании.
  * Кнопка `+ Generate 6 Test Cues` создаёт шесть тестовых сигналов (220, 330, 440, 550, 660 и 880 Гц) и добавляет их в плейлист.
  * На экране теста видно `ELAPSED / TARGET`, `ACTIONS DISPATCHED`, `AUDIO STABILITY` и `THREAD WATCHDOG`. Последний покажет `DEADLOCK DETECTED!`, если программа перестала отвечать. Успешный итог: `PASSED: N actions in X.Xs. Dropouts: D, Deadlocks: K` и `>>> SHOW SYNCHRONIZATION CERTIFIED FOR PREMIERE! <<<`.
  * `Tools -> Reset Audio Dropout Counter` обнуляет счётчик сбоев звука.
  * `Tools -> Detailed Dropout Diagnostics...` открывает окно `Audio Engine Diagnostics`: загрузка процессора, число сбоев, время последнего сбоя и по каждому выходу — частота, сбои драйвера, запас буфера.
* **ПРИМЕЧАНИЕ:** стресс-тест громко работает со звуком, сетью и интерфейсом — запускайте его до публичного показа, в репетиционном зале или на отдельной звуковой карте. Кнопка `TEST TONE` в настройках таймкода, наоборот, короткая: она нужна, чтобы проверить канал LTC, и по завершении сигнал выключается сам.

#### 🚦 Индикаторы состояния

* **Что это даёт:** оператор видит состояние системы прямо на панели, не открывая дополнительных окон.
* **Где найти:** индикатор звукового движка — на панели транспорта; «светофор» системы — маленький кружок над волноформой.
* **Как пользоваться:**
  * Индикатор звукового движка показывает загрузку процессора в процентах и число сбоев звука: `Dropouts: 0` — всё в порядке, `[!] Dropouts: N` — были сбои. Нажатие открывает меню: сбросить счётчик, открыть журнал показа, открыть настройки звуковых выходов, запустить стресс-тест, открыть подробную диагностику.
  * «Светофор» зелёный, когда всё в порядке, красный и мигающий — когда есть проблема. При наведении показывает список проблем: не подключено устройство вывода, у виртуальной шины нет назначения, не найден звуковой файл, не подключён выход для LTC-таймкода.
* **ПРИМЕЧАНИЕ:** «светофор» проверяет то, что можно проверить мгновенно: устройства, шины и файлы. Проверку звука на срыв и зависание интерфейса делайте стресс-тестом.

#### 🎨 Новая волноформа

* **Что это даёт:** дорожка стала такой же наглядной, как в программах записи: видно левый и правый каналы, есть зум, есть ручки для нарастания, затухания, начала, конца и громкости.
* **Где найти:** центральная панель волноформы над плейлистом.
* **Как пользоваться:**
  * Верхняя половина дорожки — левый канал, нижняя — правый.
  * Колесо мыши приближает и отдаляет дорожку (от 1× до 50×). Горизонтальная прокрутка сдвигает по времени, при playing виде сама следует за курсором.
  * Четыре угловые ручки: сверху — нарастание (`Fade In`) и затухание (`Fade Out`), снизу — начало (`Start At`) и конец (`End At`). Ручку тянут мышью, курсор при этом превращается в стрелку изменения размера.
  * Ручка громкости — квадратик в середине дорожки: тяните вверх, чтобы прибавить громкости, вниз — чтобы убавить.
  * Индикатор пиков по двум каналам с красной лампой перегрузки.
  * Линейка времени сверху: прошедшее время, оставшееся и подсказка `Next:` — что запустится дальше.
* **ПРИМЕЧАНИЕ (изменение поведения):** в версии 1.2 точка Cue Point ставилась обычным правым кликом по дорожке. Теперь так не работает: **ставьте точку через `Alt` + левая кнопка мыши**, а удалить точку под курсором — через `Alt` + правая кнопка. Обычный правый клик больше ничего не создаёт. Остальное управление прежнее: `Shift` + левая кнопка — начало, `Shift` + правая — конец.

#### 🏷 Переименование проекта в Хабе

* **Что это даёт:** проект можно переименовать прямо в списке — без переименования файла вручную и без потери записей.
* **Где найти:** Хаб проектов, пункт `Rename Project...` в контекстном меню строки проекта, клавиша `F2`.
* **Как пользоваться:** выделить проект → `Rename Project...` или `F2` → ввести новое имя → подтвердить. Файл переименовывается на диске, а записи, теги, закрепление и заметки сменщика переезжают вместе с ним.
* **ПРИМЕЧАНИЕ:** если проект с таким именем уже есть, записи объединяются — ничего не теряется.

#### 📚 Библиотеки планировщика

* **Что это даёт:** планировщик умеет сохранять и загружать списки событий целиком — отдельными файлами с расширением `.ptsev`. Удобно, если одно и то же расписание используется на разных площадках.
* **Где найти:** вкладка `Scheduler` в выезжающей панели файлов, кнопки `Save Library` и `Load Library`.
* **Как пользоваться:**
  * `Save Library` — сохранить текущий список событий в файл `.ptsev`.
  * `Load Library` — загрузить список. Программа спросит: `Replace` (заменить текущий список), `Append` (добавить к текущему) или `Cancel`.
  * На самой странице: переключатель `Enable Scheduler` включает расписание целиком, кнопки `+ Add`, `Duplicate`, `- Del`, а у каждой строки есть свой переключатель `ON` / `OFF`, время, дни недели и целевая кью.
* **ПРИМЕЧАНИЕ:** события всегда приведены в порядке времени суток — независимо от того, в каком порядке вы их добавляли.

#### 📜 Журнал показа (`Live Show Log`)

* **Что это даёт:** окно журнала показывает все события показа в реальном времени: что запускалось, что пришло по сети, что пришло с MIDI-пульта, что записал планировщик, где произошла ошибка.
* **Где найти:** `Tools -> Live Show Log`.
* **Как пользоваться:**
  * Фильтры по типам событий: `CUE`, `OSC`, `MIDI`, `SCHED`, `SYS`, `ERR!`, а также `ALL` и `CLR`.
  * Поиск по тексту — поле фильтрации журнала; автопрокрутка (список можно «заморозить», чтобы спокойно дочитать).
  * `COPY VISIBLE` — копирование видимого в буфер обмена, `EXPORT .LOG` — выгрузка журнала в файл.
* **ПРИМЕЧАНИЕ:** журнал помогает разобрать, что произошло на сцене, уже после показа — сохраните или скопируйте его перед следующим спектаклем.

#### ⌨️ Новые горячие клавиши и сетевые команды

* **Что это даёт:** маркеры и автоматизация получили собственные клавиши, а управление кью с пульта стало быстрее.
* **Где найти:** клавиши работают в окне показа, сетевые команды — в списке входящих OSC-команд.
* **Как пользоваться:**

  | Клавиша | Действие |
  |---|---|
  | `F6` | вкладка инспектора `Markers` |
  | `F7` | вкладка инспектора `Automations` |
  | `H` | свернуть или развернуть выбранную группу кью |
  | `N` | запустить следующую кью от текущей выделенной |
  | `B` | запустить предыдущую кью от текущей выделенной |
  | `-` | перейти к предыдущему маркеру |
  | `+` | перейти к следующему маркеру |
  | `F2` (в Хабе) | переименовать проект |

  * Сетевые команды: `/playnext` — следующая кью от выделенной, `/playprev` — предыдущая, `/nextmarker` и `/marker/next` — следующий маркер, `/prevmarker` и `/marker/prev` — предыдущий, `/cue/{X}/fade` — плавно заглушить одну кью.
  * Кнопки транспорта теперь коротко вспыхивают оранжевым, когда ими управляют — с клавиатуры, по сети, с MIDI-пульта или из другой кью. Так всегда видно, какая команда сработала.
  * Команда остановки отдельной кью теперь учитывает её настройку «перейти к следующей при остановке», а возобновление после паузы начинается без щелчка.
* **ПРИМЕЧАНИЕ:** в команде `/cue/{X}/fade` подставьте номер кью вместо `X`.

#### 🛡 Стабильность показа и готовность к сцене

* **Что это даёт:** в 1.3 собраны вместе инструменты, по которым видно, что система готова к показу, и то, что облегчает разбор инцидентов после спектакля.
* **Где найти:** меню `Tools`, журнал показа `Live Show Log`, индикаторы на панели транспорта и над волноформой.
* **Как пользоваться:**
  1. До показа откройте `Tools -> Detailed Dropout Diagnostics...` и убедитесь, что выходы активны, а счётчик сбоев показывает `Dropouts: 0`.
  2. Прогоните `Tools -> Automated Stress Test (Fuzz)...` на нужной длительности — короткая проверка в минуту покажет, если что-то настроено неверно.
  3. Перед началом спектакля посмотрите на «светофор» над волноформой: он должен быть зелёным.
  4. После показа откройте `Tools -> Live Show Log`, отфильтруйте `ERR!` и сохраните журнал (`EXPORT .LOG`) — это ваш отчёт о смене.
* **ПРИМЕЧАНИЕ:** все существующие спектакли `.ptsh` и `.xml` открываются без изменений — переделывать показы не нужно. Передача таймкода по OSC отключена: если таймкод раньше шёл по сети, переключите кью на `MTC`, `LTC (Audio)` или `MTC + LTC`.

---

## [Version 1.1 "Bat"] — 2026-09-16

**PTs v1.1 — Major Update: Studio DSP, Focus Management & Core Architecture**  
*Официальный список изменений*

---

### 🎛️ Эволюция аудиоядра и модульный FX-рэк

* **Полный переход на модульную DSP-архитектуру:** Жестко зашитые эффекты полностью удалены из кода аудио-кьюшек. Теперь каждый трек имеет собственный динамический стек эффектов (`fxRack`), куда можно добавлять любое количество плагинов в любом порядке.
* **Новые DSP-плагины:** В арсенал добавлены **Limiter** для жесткого контроля пиков, **Delay** с регулировкой времени/фидбэка и пространственный **Chorus**.
* **Time-Stretching (SoundTouch):** В ядро встроен индустриальный стандарт передискретизации `SoundTouch`. Появилась возможность растягивать и сжимать время (от `0.5x` до `4.0x`) без изменения высоты тона. Параметр глубоко интегрирован в сериализацию проекта и фоновые плейлисты.
* **Bypass-оптимизация и интерливинг:** Написан специальный алгоритм смешивания каналов для бесшовной передачи сэмплов. При нормальной скорости (`1.0`) алгоритмы обходятся стороной для гарантии нулевой задержки и экономии ресурсов процессора.
* **Экстремальная стабильность памяти:** Устранено критическое зависание и утечки оперативной памяти при копировании кьюшек с эффектами. Аудиотракт теперь получает безопасные стартовые параметры до подключения к физическому микшеру.
* **Бесшовное обновление параметров (Glitch-free):** Написан механизм точечного обновления параметров плагинов — вращение ручек EQ или компрессора больше не вызывает микротресков и дропаутов в аудиопотоке.
* **Безопасность буферов:** Добавлена динамическая аллокация временных массивов памяти, предотвращающая краш программы при аномально больших запросах от аудиокарты. Исправлен баг обнуления фильтров EQ при инициализации.
* **Централизованная система пресетов DSP (`DspPresetManager`):**
  * Централизованное хранилище пресетов в профиле приложения (`PTs/Presets`).
  * Пресеты доступны глобально во всех проектах.
  * Встроены 4 базовых заводских пресета для эквалайзера и эффектов обработки.
  * Возможность сохранения собственных пресетов (`Save As...`) и удаления пользовательских пресетов.

---

### 🎨 Студийные визуализаторы эффектов (FX Visualizers)

Создан с нуля компонент `FxRackUI` — визуальный интерфейс рэковой стойки, превращающий скучные ползунки в профессиональные студийные приборы:

* **Parametric EQ & FFT:** 6-полосный параметрический эквалайзер с интерактивным графическим редактором (Visual EQ). Поддерживает перетаскивание точек, регулировку добротности (Q) колесом мыши и контекстное меню. За кривой EQ в реальном времени отображается плавный спектральный анализ сигнала (FFT).
* **Compressor:** Динамический график передаточной кривой (Transfer Curve) и классические студийные LED-индикаторы уровней IN, OUT и Gain Reduction (вычисляется математически по пикам до и после сжатия).
* **Limiter:** Интегрирована бегущая гистограмма (Scrolling Histogram), рисующая историю подавления (GR) и выходного сигнала, а также красная LED-лампа "LIMIT" для среза пиков.
* **Delay:** Визуализация задержки в виде заполняющегося кругового радара, пульсирующая лампа Tap Tempo, затухающая светодиодная лента "Echo Tail" и график фильтров (Low/High Cut).
* **Reverb:** Графическая симуляция комнаты (размер меняется от Room Size и Damping), расчет времени затухания (Estimated Decay RT60) и вертикальный LED-столбец Wet Mix.
* **Chorus / Flanger:** LFO-радар (в стиле Eventide H3000) с вращающейся точкой, меняющей цвет от фазы. Дополнен осциллографом бегущей синусоиды и винтажными LED-кнопками (в стиле Roland Dimension D).
* **Оптимизированная компоновка вкладки DSP:**
  * Панель пресетов расширена до динамического диапазона **360–480px** для комфортного чтения названий.
  * Окно редактора эффекта сделано более компактным и аккуратным.
  * Кнопки `[ Apply to Cue ]`, `[ + Save As... ]` и `[ Delete ]` перекомпонованы в один эргономичный ряд высотой 28px.

---

### 🎭 Театральный Workflow: FX Throw, Склейки, Фокус и Инструменты

* **Bake FX & Fades (Оффлайн-баунс):** Уникальная функция экспорта индивидуальной аудио-кью в чистый WAV-файл (`24-bit PCM`) со всеми примененными инсертами (EQ, компрессор), панорамой, стартовыми точками и автоматическими фейдами. Доступна по ПКМ в плейлисте.
* **FX Throw & Stop Tail:** Независимая обработка эффектов после остановки. Добавлены триггеры `Reverb`, `Delay` и `Tape Down`. Сухой трек обрубается, а хвосты эффектов дозвучивают в тишине на протяжении заданного времени.
* **Tape Stop Effect:** При остановке трека скорость и питч плавно падают до нуля, имитируя выключение мотора магнитофона.
* **Smart Memory Clear:** Хвосты эффектов сбрасываются мгновенно (очистка буфера) при повторном нажатии STOP или глобальной команде Panic (Stop All).
* **Умное управление фокусом:** Плавная анимация прозрачности (затенение до 60%) плейлиста и обесцвечивание цветных бейджей при потере фокуса (работа в Инспекторе).
* **Навигация без залипаний:** Глобальный перехват клавиш `M` и `Esc` для жесткого возврата фокуса в плейлист. Переключение вкладок Инспектора (`F1`-`F5`) и выход из редактора Пьесы (`Esc`) больше не оставляют фокус в текстовых полях.
* **Авто-центрирование кьюшек:** Плейлист автоматически прокручивается, удерживая активную кьюшку по центру экрана. Функция синхронизирована с кнопкой `Scroll: ON/OFF` (`J`).
* **Auto-Trim Silence (Триммер Start & End по анализу волноформы):**
  * Инструмент автоматического поиска тишины в аудиофайлах на вкладке **Audio** инспектора.
  * Кнопка **`[ Auto Trim ]`**:
    * **Левый клик**: мгновенный расчёт точек `Start At:` и `End At:` с оптимальным порогом тишины **-48 dB**.
    * **Безопасный пред-отступ (Pre-roll 20 мс)**: защищает фронт атаки и транзиенты (щипок струны, вдох, атака ударных).
    * **Безопасный пост-отступ (Post-roll 50 мс)**: предотвращает обрезание естественного затухания звука.
    * **Правый клик (контекстное меню)**: режимы *Trim Start Only*, *Trim End Only* и чувствительность (-42 dB, -48 dB, -54 dB).
  * Кнопка **`[ Reset In/Out ]`**: сброс точек в один клик к исходной длине файла.
  * Фоновый анализатор `AutoTrimTask`: обработка блоками по 4096 сэмплов без фризов интерфейса.
  * Пакетный тримминг нескольких выделенных кью и полная поддержка **Undo / Redo**.
* **Возврат в Project Hub по сочетанию `Ctrl+H`**:
  * Быстрый возврат на экран проектов по `Ctrl+H` с проверкой несохранённых данных и защитой FedorWall.
  * Подсказка на кнопке `HOME`: *"Return to Project Hub (Ctrl+H)"*.
* **Настройка хоткеев для глобальных действий (Global Action Hotkeys):**
  * Вкладка **Hotkeys** в настройках разделена на 2 колонки: *Playback Actions* (воспроизведение) и *Global Actions* (Хаб, FedorWall/Lock, Скрипт, Файлы, Заметки, Инспектор).
  * Поддержка `Ctrl + <Key>` и прямой вызов клавишами `F1`–`F12`.
  * Экстренный перехват даже при активном фокусе в редакторах заметок.
* **Индикатор точки вставки при Drag-and-Drop кью:**
  * Контрастная 3px оранжевая полоска с маркером-засечкой, точно показывающая позицию дропа между строками плейлиста.
* **Импорт плейлистов M3U / M3U8:**
  * Чтение списков воспроизведения `.m3u` и `.m3u8` (UTF-8) с фильтрацией директив Extended M3U.
  * Умное разрешение относительных и абсолютных путей, очистка префиксов `file:///`.
  * Поддержка Drag-and-Drop файлов плейлистов прямо в таблицу программы и пункт меню **File → Import M3U Playlist...**.
* **Выравнивание часов и секундомера строго по центру:**
  * Динамический расчёт положения часов и секундомера строго по центру рабочей области плейлиста под стрелочкой инспектора.

---

### 🌐 Web Remote & Интеграция

* **Интерактивный веб-пульт (API):** Переработанный адаптивный дизайн для смартфонов и планшетов. Двусторонняя телеметрия транслирует текущий/следующий треки, прогресс-бар и текстовые заметки (Script Notes) каждые 200 мс.
* **Offline Overlay:** Защитный "красный экран" мгновенно блокирует интерфейс веб-пульта при потере Wi-Fi соединения с хост-машиной.
* **Безопасный контроль:** Эндпоинты API (`/go`, `/stopall`, `/pauseall`, `/fadeall`, `/volume`) и двусторонняя синхронизация выбора кьюшек в плейлисте.
* **Экспорт и импорт глобальных настроек программы (`.ptsettings`):**
  * Перенос конфигурации в XML-формате: общие настройки, умолчания для новых кью, горячие клавиши, MIDI Learn, OSC Input, генератор таймкода.
  * Кнопки **[ Export Settings... ]** и **[ Import Settings... ]** в окне настроек и пункты в меню **Setup**. Живое применение без перезапуска программы.
* **MIDI Learn для действия Pause All:**
  * Назначение физической кнопки MIDI-контроллера на команду глобальной паузы.
* **Продвинутый Drag & Drop плагинов:**
  * Свободное перетаскивание эффектов мышью внутри рэка для изменения порядка цепи (включая мульти-перетаскивание).
  * Внутренний буфер обмена поддерживает `Cut/Copy/Paste/Duplicate` плагинов как внутри одного трека, так и между разными кьюшками.

---

### 🛠 Внутренняя архитектура, Оптимизация и Фиксы

* **Критическая оптимизация сборки Release x64:**
  * Исправлена ошибка в файлах проектов, из-за которой конфигурация Release компилировалась с отладочными флагами Debug.
  * Включены максимальная оптимизация скорости `/O2`, инлайнинг `/Ob2`, объединение строк `/GF`, интринсики `/Oi`, статический рантайм `/MT`, макрос `NDEBUG`, а также `/OPT:REF` и `/OPT:ICF` в линкере.
  * **Результат:** Размер бинарника уменьшился с **32.6 МБ** до **9.36 МБ** (более чем в 3 раза), интерфейс работает с идеально плавными 60 FPS без фризов при отрисовке спектрограмм и измерителей.
* **Абсолютное покрытие Undo/Redo:** Любое действие в FX-рэке, включая перетаскивание плагинов и изменение галочек хвостов эффектов, записывается в `UndoManager`. Движение ползунков объединяется в умные транзакции (`onDragStart` -> `onDragEnd`).
* **Защита от случайного удаления (Safe Delete):** Эффекты больше нельзя удалить клавишей `Backspace` (предотвращает конфликты при редактировании текста). Только `Delete` или кнопки UI.
* **Рефакторинг LogicTimer (100Hz):** Полностью переписан гигантский цикл диспетчера кьюшек, устранены ошибки синтаксиса и выпадения функций.
* **Стилизация вкладок настроек:**
  * Восстановлена фирменная оранжевая плашка на активной вкладке в окне Global Preferences с кастомным `FlatTabLookAndFeel`.
* **Изоляция UI и багфиксы:**
  * Исправлен Z-Index баг наложения визуализатора Delay поверх других плагинов.
  * Решена проблема циклической зависимости (Circular Dependency) при компиляции `FxModuleState`.
  * Исправлены краши при работе асинхронного фонового потока (Relink Task) за счет внедрения безопасных указателей (`safeThis`).
  * Улучшена изоляция фантомной кьюшки предпрослушки в файловом менеджере.
  * Адаптирован импортер `.mpp` файлов для корректной генерации пустого DSP-рэка.

# 🚀 PTShowSS 1.0 Release  — Full Changelog

A massive update transforming the application from an advanced audio player into a serious show control automation station, ready for live theatrical environments.

### ✨ New Features

* **OSC Timecode Generation (Timecode TX):** Added full support for outgoing timecode. The program can now act as the master clock for external lighting consoles and media servers.
* **Native ETC Eos Support:** Timecode OSC packets are automatically formatted to the ETC Eos lighting console family standard (`/eos/out/timecode`), allowing the use of the Learn function on the console without additional macros.
* **Scheduler Module:** Added a fully functional task scheduler tab (in the FILES panel) for programming the automatic launch of cues with second-level precision. Implemented day-of-the-week filtering (convenient for repertory theaters) and automatic chronological sorting of events.
* **Extended Automation (Control Cues):** Introduced new targeted commands (`Target Go`, `Target Stop`, `Target Pause`, `Target Resume`) and a customizable `Target Fade`. Added the `Exit Loop` command for a smooth fade-out of looped ambient tracks, as well as global `Fade All` and `Stop All` macros.
* **Timecode Inspector:** Added timecode generator controls to the **Triggers** tab (activation toggle and start time sliders: hours, minutes, seconds, frames).

### 🛠 Core Stability & Audio

* **Eliminated Audio Dropouts:** Fixed a critical bug where copied (Paste) or replaced (Replace Media) audio files were read directly from the disk. They now correctly connect to the background caching thread (`audioReadAheadThread`), completely eliminating audio stuttering.
* **Safe Audio Patch Removal:** Fixed the "muting" bug when deleting a physical audio output. The program now safely disconnects tracks from the mixer before deletion, shifts routing indices, and reconnects them to the remaining outputs.
* **Crash Protection (Access Violation) in OSC/MIDI:** Completely rewrote the OSC and MIDI message dispatch logic. Eliminated the generation of redundant micro-threads (up to 30 per second with active timecode), which reduced CPU load and prevented program crashes during "hot" removal of devices from the patcher.
* **Network Flood Protection:** Implemented a duplicate filter for timecode OSC packets. The program's logic engine now sends data to the network strictly at the exact moment of a frame change.
* **File Recovery (Relink):** Fixed a critical bug where the audio engine would freeze when searching for missing files. Recovered media are now instantly routed to the sound card, preserving all DSP settings (EQ, compressor, pan, volume).

### 🎨 UI & UX Improvements

* **Unified Control Panel (Flat Design):** The bottom bar buttons have been standardized to a strict design (in the style of lighting consoles and DaVinci Resolve). "Glass" highlights have been removed, and the navigation buttons are vertically aligned with the transport block, freeing up the central area of the interface.
* **Asynchronous Project Loading:** The interface no longer "freezes" when opening heavy shows. Added a semi-transparent overlay with a smooth progress bar and a processed cues counter.
* **Safe Exit to HUB:** Added a micro-delay with a `Closing Project...` animation to safely unload heavy audio buffers from memory. The `HOME` button is now strictly locked when **FedorWall** mode is active, preventing accidental exits during a show.
* **Fast Inspector Navigation:** Added **F1 – F5** hotkeys for instant switching between inspector tabs, complete with a smart expand function for the collapsed panel.
* **Safe Editing (Undo/Redo):** All timecode sliders and toggles are now linked to the global `UndoManager` (`Ctrl+Z`).
* **Dummy Target Routing:** Added a **"--- None ---"** option to the global timecode routing settings. This allows you to disable transmission to a specific port without having to delete the OSC device from the patcher.

### 🐛 Bug Fixes

* **Target Offset (Off-by-one Error):** Fixed the logic for populating `Target Cue` lists in dropdown menus. Empty elements (Memo, Wait, etc.) are now correctly ignored when passing IDs, preventing target selection misses.
* **FPS Conflict:** Fixed a frame rate saving error in Global Settings, where the **29.97 FPS** and **30 FPS** values conflicted with each other.
* **Port Indexing:** Fixed index shifting when saving the target OSC port for timecode.
* **Lambda Function Stability:** Fixed internal reference capture compilation errors, ensuring stable rendering of timecode sliders during mass cue selection.
