# PTs — Pro Theater Show

> **Театральный пульт живого звука и управления шоу нового поколения под Windows**  
> **Актуальный релиз:** `v1.4 [Owl]` • **Платформа:** Windows 10/11 (x64) • **Лицензия:** [`LICENSE`](LICENSE)

[🇬🇧 English](README.md) | 🇷🇺 **Русский**

[![Latest Release](https://img.shields.io/github/v/release/KoshkuPoteryali/PTShowSS?color=ff8c00&label=Release&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/KoshkuPoteryali/PTShowSS/total?color=00d2ff&label=Downloads&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/releases)
[![Online Manual](https://img.shields.io/badge/Docs-Интерактивное%20руководство%20v1.4-2ea44f?style=flat-square)](https://koshkupoteryali.github.io/PTShowSS/)
[![Discussions](https://img.shields.io/github/discussions/KoshkuPoteryali/PTShowSS?color=8957e5&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/discussions)

---

**PTs (Pro Theater Show)** — специализированная, лёгкая и надёжная программа для воспроизведения живого звука и управления театральным шоу под Windows. Спроектирована практикующими звукорежиссёрами для максимальной скорости работы на репетициях и **нулевых дропаутов** на спектакле.

![Главное окно PTs](docs/screenshots/main.png)

---

## 🎯 Почему PTs на Windows?

| Возможность | Что это даёт на спектакле |
|---|---|
| **Нативный движок C++ / JUCE** | Мгновенный отклик, компактный вес (~11 МБ portable), бесплатно и без привязки к macOS. |
| **Show-Safe Lock-Free звук** | Простаивающие кью не тратят CPU; двухпроходная предзагрузка в RAM + MediaFoundation убирают микрофризы. |
| **Встроенный DSP шин и кью** | На каждую выходную шину: **EQ, Compressor, Peak Limiter** + модульный **FX Rack** и `Signalsmith Stretch`. |
| **Художественные хвосты `Stop Tail`** | Бесшовные **Reverb**, **Delay** и реальное замедление **Tape Down** при остановке кью без щелчков. |
| **Защита от ошибок оператора** | **FedorWall (`Ctrl+G`)** блокирует правки и закрытие окна; **контроль фокуса** предупреждает, если окно потеряло фокус. |
| **Сценарий и управление с планшета** | Встроенный **редактор пьесы** с автоскроллом (`[Q#ID]`), **Web Remote**, **MIDI/OSC** и **MTC/LTC**. |

---

## ✨ Ключевые возможности v1.4 [Owl]

### 🛡️ Show-Safe Lock-Free аудиодвижок
* **Active-Only маршрутизация:** простаивающие кью полностью исключены из цикла микширования на аудиопотоке — никакой лишней нагрузки даже в проектах на 300+ кью.
* **Стриминг без микрофризов и двухпроходная предзагрузка в RAM:** мгновенный старт (`[RAM Head]`), фоновая дозагрузка в память (`[RAM Full]`) и потоковое чтение (`[Stream]`).
* **Быстрая загрузка проектов (~200 мс на 300 кью)** и режим **Zero-Cost Idle** для UI-таймеров.
* **Защита от отключения аудиокарты:** при обрыве устройства во время показа появляется `AudioDeviceLostDialog` с безопасным переподключением без падения шоу.

### 🚀 Signalsmith Stretch и движок хвостов `ShowTailEngine`
* **Студийный Time Stretch и Pitch Shift:** переход на `Signalsmith Stretch` — чистое звучание вокала и музыки без фазовых артефактов и треска.
* **Бесшовные хвосты `Stop Tail` (`Reverb`, `Delay`, `Tape Down`):** потокобезопасный движок с **12-мс AC-кроссфейдом по кольцевому буферу**, полностью убирающий щелчки при остановке и перемотке по волноформе.

### 🎧 Матрица выходов и DSP-стойка шин
* **Гибкий `Audio & Matrix Setup`:** произвольная N-канальная группировка выходов (`Mono`, `Stereo`, `Quad`, пользовательские шины) и независимый тракт прослушки **PFL**.
* **Bus DSP Rack на каждую шину:** встроенные **EQ, Compressor и Peak Limiter** с визуализацией, а также модульный `fxRack` для каждого кью с глобальными пресетами.

### 🎵 Плейлист-кью нового поколения
* Многотрековые фоновые списки внутри одного кью с режимами **Shuffle**, **Crossfade** и фоновой предзагрузкой следующего трека без дропаутов.
* Отображение активного трека (`Cue > [Track]`), предпросмотр волноформы и HUD-индикатор прогресса.

### 🎹 MIDI, OSC и матрица `StopSend` / `FadeSend`
* **MIDI-кью (`Normal`, `Toggle`, `Fade`):** выделенный асинхронный `SenderThread` с коалесценцией и 2 мс интервальным шейпингом для защиты USB-MIDI адаптеров от переполнения буфера.
* **OSC и Web Remote:** встроенный веб-пульт для управления со смартфона/планшета и полная поддержка OSC.
* **Таймкод:** синхронизация по **MTC** и **LTC (Audio)** для резервирования шоу.
* **Матрица `StopSend` / `FadeSend`:** точная настройка поведения внешних MIDI/OSC-команд при `Stop All` и `Panic Fade`.

### 🔒 Рабочее место оператора и надёжность
* **Встроенный редактор сценария и заметки:** перетаскивание кью в текст пьесы (`[Q#ID]`), автоскролл при запуске и 6-цветный маркер.
* **Умный `Auto-Heal` и `Export Bundle`:** автоматический поиск перемещённых аудиофайлов и верифицированная упаковка шоу для переноса на другую машину.
* **Связывание `Alt+Drag`:** быстрая привязка `Control Cue` перетаскиванием с зажатым `Alt` и наглядная колонка `Targets`.

---

## 📸 Интерфейс программы

| Project Hub | Инспектор кью |
| :---: | :---: |
| ![Project Hub](docs/screenshots/hub.png) | ![Инспектор кью](docs/screenshots/inspector.png) |
| **Матрица аудиовыходов** | **DSP-стойка и эффекты** |
| ![Audio Matrix](docs/screenshots/tab-audio.png) | ![DSP Rack](docs/screenshots/tab-dsp.png) |
| **Триггеры, MIDI и OSC** | **Маркеры и автоматизация** |
| ![Triggers](docs/screenshots/tab-triggers.png) | ![Маркеры и автоматизация](docs/screenshots/tab-markers.png) |
| **Сценарий и заметки** | **Файловый менеджер и Auto-Heal** |
| ![Script Editor](docs/screenshots/script.png) | ![Файловый менеджер](docs/screenshots/files.png) |

---

## ⚡ Системные требования и быстрый старт

* **ОС:** Windows 10 / 11 (64-bit)
* **Аудиодрайверы:** `WASAPI`, `ASIO`, `DirectSound`
* **Аудиоформаты:** `WAV`, `FLAC`, `OGG`, `MP3`, `AAC`, `WMA` (через Windows MediaFoundation)
* **Протоколы управления:** `MIDI`, `OSC`, `MTC`, `LTC (Audio)`, `Web Remote (HTTP)`

**Быстрый старт в 3 шага:**
1. Скачайте **`PTs_Setup_v1.4.exe`** (установщик + офлайн-мануал + VC++ Redist) или **`PTs_1.4.0.exe`** (портативная версия) из [**последнего релиза**](https://github.com/KoshkuPoteryali/PTShowSS/releases/latest).
2. Настройте аудиокарту и выходные шины в **Setup → Audio & Matrix Setup**.
3. Перетащите аудиофайлы в таблицу кью, настройте фейды/хвосты/выходы в инспекторе и нажмите **`Enter` / `Space`** (`GO`) для запуска!

> [!NOTE]
> Поскольку исполняемые файлы не имеют коммерческой цифровой подписи, при первом запуске Windows SmartScreen может показать предупреждение («Подробнее» → «Выполнить в любом случае»).

---

## 📖 Документация и сообщество

* 🌐 [**Интерактивное руководство оператора v1.4 (RU / EN)**](https://koshkupoteryali.github.io/PTShowSS/) — 21 глава: быстрый старт, матрица выходов, DSP, MIDI/OSC, таймкод, веб-пульт, горячие клавиши и диагностика.
* 📋 [**Полный список изменений (CHANGELOG)**](CHANGELOG.md) — подробная история версий от `v1.0.0` до `v1.4 [Owl]`.
* 💬 [**GitHub Discussions**](https://github.com/KoshkuPoteryali/PTShowSS/discussions) — вопросы, обмен опытом и идеи.
* 🐛 [**Сообщить об ошибке / предложить функцию**](https://github.com/KoshkuPoteryali/PTShowSS/issues/new/choose)