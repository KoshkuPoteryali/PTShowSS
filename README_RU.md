# PTs — Pro Theatre Show

> **Театральный пульт живого звука и управления шоу нового поколения под Windows**  
> **Актуальный релиз:** `v1.5.0 [Lyrebird]` • **Платформа:** Windows 10/11 (x64) + Android Remote • **Лицензия:** [`LICENSE`](LICENSE)

[🇬🇧 English](README.md) | 🇷🇺 **Русский**

[![Latest Release](https://img.shields.io/github/v/release/KoshkuPoteryali/PTShowSS?color=ff8c00&label=Release&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/KoshkuPoteryali/PTShowSS/total?color=00d2ff&label=Downloads&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/releases)
[![Online Manual](https://img.shields.io/badge/Docs-Интерактивное%20руководство%20v1.5-2ea44f?style=flat-square)](https://koshkupoteryali.github.io/PTShowSS/)
[![Telegram](https://img.shields.io/badge/Telegram-@PTSHOWSS-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/PTSHOWSS)
[![Boosty](https://img.shields.io/badge/Поддержать-Boosty-f15f2c?style=flat-square)](https://boosty.to/ptshowss)
[![Lava.top](https://img.shields.io/badge/Поддержать-Lava.top-ff8c00?style=flat-square)](https://app.lava.top/protheatreshow)

---

**PTs (Pro Theatre Show)** — специализированная, лёгкая и надёжная программа для воспроизведения живого звука и комплексного управления театральным шоу под Windows. Спроектирована практикующими звукорежиссёрами для максимальной скорости работы на репетициях и **нулевых дропаутов** на живом спектакле. На данный момент распространяется бесплатно.

![Главное окно PTs 1.5](docs/screenshots/main.png)

---

## 🎯 Почему PTs на Windows?

| Возможность | Что это даёт на спектакле |
|---|---|
| **Нативный движок C++ / JUCE** | Мгновенный отклик, компактный вес (~14 МБ portable), без подписок и привязки к macOS. |
| **Show-Safe Lock-Free звук** | Active-Only маршрутизация, двухпроходная предзагрузка в RAM (`[RAM Full]` / `[RAM Head]` / `[Stream]`), MediaFoundation и Anti-Idle Keep-Alive. |
| **Sidechain Ducking и DSP** | Встроенный **`Sidechain TO`** автодакинг, **EQ / Compressor / Peak Limiter** на каждую шину, **FX Rack** на кью, `Signalsmith Stretch` и бесшовные хвосты **`Stop Tail`** (`Reverb`, `Delay`, `Tape Down`). |
| **Карт-машина и версии кью** | Докируемая **Карт-машина до `8×10` пэдов** (`Ctrl+T`) + неразрушающие **версии кью** с автоподхватом из **REAPER (`.rpp`)** и **Audacity / Wave Editor**. |
| **Полная автоматизация рубки** | **Yamaha RCP (`QL5 / CL / TF5`)**, **MIDI (`Normal / Toggle / Fade`)**, **OSC / X32**, **Macros Cue**, «золотой набор» **Cue Points**, **MTC / LTC** и горячий резерв **SyncLink 2.0**. |
| **WebRemote 2.0 и Android-приложение** | Удобный мобильный пульт оператора + безопасный Read-Only Монитор для светаря/помрежа + нативное приложение **`PTs_Remote.apk`** с Wi-Fi автообнаружением. |
| **Защита от ошибок и диагностика** | **FedorWall (`Ctrl+G`)**, контроль фокуса окна, восстановление при обрыве аудиокарты, встроенная **Debug Console (`Ctrl+\`` / `--console`)** и журнал смен. |

---

## ✨ Ключевые возможности v1.5.0 [Lyrebird]

### 🦆 Sidechain Ducking и студийный аудиодвижок
* **Автоматический дакинг (`Sidechain TO`):** любой аудио- или плейлист-кью мягко приглушает выбранные кью или целые группы на заданное число дБ с настройкой `Attack` / `Release` и кривой — больше не нужно вручную «ловить» фейдеры на репликах поверх музыки.
* **Lock-Free стриминг и RAM Preload:** ровный старт без микрозаиканий даже с медленного HDD, ноль нагрузки на CPU от простаивающих кью, раздельный **`Manual Fade`** для ручного фейда, авто-импорт файлов в `AudioFiles/` и бейджи **`[IP]` (In Project)** в файловом менеджере.
* **Signalsmith Stretch и `ShowTailEngine`:** чистое изменение темпа/тона и бесшовные хвосты остановки (`Reverb`, `Delay`, `Tape Down`) с 12-мс AC-кроссфейдом без щелчков.

### 🎛️ Карт-машина и неразрушающие версии кью
* **Карт-машина (`Ctrl+T`):** боковая панель с сеткой от `1×1` до `8×10` пэдов, цветами, горячими клавишами, повтором и Drag & Drop — для мгновенного запуска фанфар, фонов и экстренных отбивок, не сбивая основной плейлист.
* **Версии кью (`versions/`) + REAPER и Audacity:** оригинал изолируется как `_v1`, правки открываются в проекте `.rpp` или свежей копии `_v{N+1}`, а после экспорта PTs безопасно подхватывает новую версию с полной поддержкой `Ctrl+Z`.

### 🎚️ Yamaha RCP, Macros Cue и расширенный Show Control
* **Yamaha RCP (`QL5 / CL / TF5`):** встроенные каталоги команд для консолей Yamaha, inline-редактор в таблице инспектора, режимы `Normal`, `Toggle` и `Fade`, неблокирующий TCP-клиент (`49280` / `50003`).
* **Macros Cue:** отправка хоткеев и макросов в фоновые окна сторонних программ Windows без потери фокуса PTs, включая режим `Toggle`.
* **«Золотой набор» Cue Points и `Set Toggle State`:** 10 действий на временных точках (`Play / Stop / Fade / Pause / Resume / Select Target Cue`, `Pause Self`, `Fade All`, `Stop All`, `Stage Prompt HUD`) и переключение Toggle-кью (с выполнением или тихо) через `Control Cue`.
* **Умный UX плейлиста:** 2-режимный индикатор перетаскивания групп (`Корень` vs `↳ Группа`), связывание `Alt+Drag`, кнопка `Clear All Tags` и бережная автонумерация с сохранением кастомных ID.

### 📱 WebRemote 2.0, `PTs_Remote.apk` и SyncLink 2.0
* **WebRemote 2.0:** объединённый экран `Show + Playlist` у оператора, мгновенные кнопки транспорта, плавный слайдер громкости без рывков, вкладка `Cart` и Read-Only `Monitor` для светаря и помрежа.
* **`PTs_Remote.apk` (Android):** Хаб сохранённых компьютеров с живым статусом `ONLINE/OFFLINE`, QR-сканер, автообнаружение PTs в Wi-Fi (`UDP 48080`), переключение машин в 1 тап и адаптация под Android 15.
* **SyncLink 2.0 и Debug Console (`Ctrl+\`` / `--console`):** горячий резерв с проверкой хэша проекта и инженерный терминал (`status`, `cue info`, `diag dump`) с защитой `FedorWall`.

---

## 📸 Интерфейс программы (v1.5 Lyrebird)

| Project Hub | Sidechain Ducking (`Sidechain TO`) |
| :---: | :---: |
| ![Project Hub](docs/screenshots/hub.png) | ![Sidechain Ducking](docs/screenshots/sidechain.png) |
| **Карт-машина (Cart Machine)** | **Yamaha RCP и Macros Cue** |
| ![Карт-машина](docs/screenshots/cartmachine.png) | ![Yamaha RCP и Macros](docs/screenshots/rcp-macros.png) |
| **WebRemote 2.0 и Android-клиент** | **Встроенная Debug Console** |
| ![WebRemote и Android](docs/screenshots/webremote-android.png) | ![Debug Console](docs/screenshots/debug-console.png) |
| **Матрица аудиовыходов** | **DSP-стойка и эффекты** |
| ![Матрица аудиовыходов](docs/screenshots/tab-audio.png) | ![DSP Rack](docs/screenshots/tab-dsp.png) |

---

## ⚡ Системные требования и быстрый старт

* **ОС:** Windows 10 / 11 (64-bit) • **Мобильный клиент:** Android 8.0+
* **Аудиодрайверы:** `WASAPI`, `ASIO`, `DirectSound`
* **Форматы:** `WAV`, `AIFF`, `FLAC`, `OGG`, `MP3`, `M4A`, `WMA` + извлечение звука из `MP4`, `MOV`, `AVI`, `MKV`, `WMV`
* **Протоколы управления:** `MIDI`, `OSC`, `Yamaha RCP (TCP)`, `MTC`, `LTC`, `WebRemote (HTTP)`, `SyncLink (UDP)`

**Быстрый старт в 3 шага:**
1. Скачайте **`PTs_Setup_1.5.0_Lyrebird.exe`** (установщик + офлайн-руководство v1.5 + VC++ Redist) или **`PTs_1.5.0_Lyrebird.exe`** (портативная версия) из [**последнего релиза**](https://github.com/KoshkuPoteryali/PTShowSS/releases/latest) — а при желании и **`PTs_Remote_1.0.1.apk`** для Android.
2. Настройте аудиокарту и выходные шины в **Setup → Audio & Matrix Setup**.
3. Перетащите аудиофайлы в таблицу кью, перед началом спектакля включите **FedorWall (`Ctrl+G`)** и нажимайте **`Enter` / `Space`** (`GO`)!

> [!NOTE]
> Поскольку исполняемые файлы не имеют коммерческой цифровой подписи, при первом запуске Windows SmartScreen может показать предупреждение («Подробнее» → «Выполнить в любом случае»).

---

## 📖 Документация, сообщество и поддержка

* 🌐 [**Интерактивное руководство оператора v1.5 (RU / EN)**](https://koshkupoteryali.github.io/PTShowSS/) — 24 главы + справочник форматов, сетевых портов и пределов.
* 💻 [**Справочник Debug Console и CLI (RU)**](docs/Debug_Console_Guide_RU.md) — команды терминала, флаги запуска и удалённая диагностика.
* 🎚️ [**Справочник команд Yamaha QL5 / CL RCP (RU)**](docs/Yamaha_QL5_RCP_Commands_ru.md) — шпаргалка по протоколу консолей Yamaha.
* 📋 [**Полный список изменений (CHANGELOG)**](CHANGELOG.md) — вся история развития от `v1.0.0` до `v1.5.0 [Lyrebird]`.
* 💬 [**Telegram-канал (@PTSHOWSS)**](https://t.me/PTSHOWSS) и [**GitHub Discussions**](https://github.com/KoshkuPoteryali/PTShowSS/discussions)
* ❤️ **Поддержать разработку:** [**Boosty**](https://boosty.to/ptshowss) • [**Lava.top**](https://app.lava.top/protheatreshow)
* 🐛 [**Сообщить об ошибке / предложить функцию**](https://github.com/KoshkuPoteryali/PTShowSS/issues/new/choose)
