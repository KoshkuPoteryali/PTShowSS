# Changelog — PTs (Pro Theatre Show)

All notable changes to the PTs (Pro Theatre Show) project are documented in this file.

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
