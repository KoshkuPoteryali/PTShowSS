# Руководство по отладочной консоли и терминалу PTs (Pro Theater Show)

> **Актуальная версия:** PTs `1.4.35+ [Owl]`  
> **Модули реализации:** `Source/Services/DebugConsoleService.{h,cpp}`, `Source/Services/NativeConsoleBridge.{h,cpp}`, `Source/Services/DebugConsoleCommands.{h,cpp}`, `Source/LogViewer.h`

---

## 1. Зачем нужен терминал и какие возможности он открывает

В PTs встроен единый инженерный терминал, работающий в двух синхронизированных точках входа: прямо в окне **Live Show Log** и в системной консоли Windows (**`--console`**). Все команды исполняются строго на UI Message Thread и **никогда не блокируют real-time аудиопоток**.

### Возможности для диагностики на площадке и в репетиции
- **Мгновенный «рентген» состояния шоу:** одной командой `status` или `audio status` видно текущее аудиоустройство, частоту дискретизации, размер буфера, задержки, число дропаутов (`xrun`), статус `FedorWall`, `SyncLink`, `WebRemote` и состояние всех подключённых протоколов — без обхода 5–6 окон настроек.
- **Поиск причин щелчков и провалов звука:** команда `audio xrun` раскладывает общие дропауты на 6 точных источников (`Driver XRuns`, `Render Overruns`, `Driver Stalls`, `Stream Underruns`, `Crossfade Underruns`), а `audio cache` и `sysinfo` сразу показывают объём RAM-кэша предзагрузки, работу от батареи и разрешение системного таймера Windows.
- **Пусконаладка внешнего оборудования без создания лишних кью:** из консоли можно напрямую отправить тестовый пакет в световой пульт по **OSC** (`osc send`), в **Yamaha QL5 / CL / TF5** по TCP **RCP** (`rcp send`) или на **MIDI**-порт (`midi send`) и сразу увидеть ответ пульта в том же окне.
- **Безопасная инспекция прямо во время спектакля:** все `Read-Only` команды работают даже при включённой защите **FedorWall** — можно проверить нагрузку, кэш, активные кью и ошибки, не снимая блокировку и не рискуя остановить шоу.
- **Диагностика раннего старта и сбоев UI:** запуск с флагом `--console` подключает синхронный вывод `AppLogger` ещё до появления главного окна, благодаря чему события инициализации аудио/MIDI и ошибки до остановки UI не теряются.

### Возможности для удалённой работы и техподдержки
- **Один диагностический отчёт вместо десятков скриншотов:** оператор на площадке нажимает `Ctrl + \``, вводит `diag dump desktop` (или `diag dump clipboard`) — и через секунду отправляет инженеру/разработчику один текстовый файл `PTs_Diag_YYYYMMDD_HHMMSS.txt` со снимком системы, аудио-интерфейсов, матрицы выходов, RAM-кэша, активных кью, всех слотов OSC/MIDI/RCP, статуса SyncLink/WebRemote и последних 60 ошибок.
- **Быстрая удалённая поддержка через AnyDesk / RustDesk / RDP / TeamViewer:** при плохом интернете или маленьком экране проще и надёжнее ввести 2–3 текстовые команды в консоли (которые копируются и воспроизводятся однозначно), чем перебирать меню мышью с задержкой.
- **Работа на втором мониторе или в отдельном терминальном сеансе:** окно `Live Show Log` выносится на сервисный монитор инженера, а вывод в нативном терминале (`--console`) синхронизирован с UI в обе стороны (`[UI] > ...` и `[TTY] > ...`).
- **Интеграция с автоматизацией и скриптами запуска:** CLI-флаги `--console`, `--open-log`, `--project "<путь>"` позволяют создавать готовые диагностические ярлыки и батники для площадки (например, запуск шоу сразу с открытой консолью диагностики).

---

## 2. Способы запуска и управление консолью

### Вариант А: Встроенная консоль в окне `Live Show Log`
- **Быстрый хоткей:** нажмите **`Ctrl + \``** (в русской раскладке — **`Ctrl + Ё`**; клавишу можно переназначить в `Setup -> Global Settings -> Hotkeys -> Debug Console`) в главном окне PTs. Окно `Live Show Log` мгновенно откроется в режиме **`CONSOLE`** с фокусом в командной строке.
- **Переключатель режимов в верхней панели:**
  - **`EVENTS TABLE`** — классическая таблица событий по колонкам (`TIME`, `CAT`, `EVENT`, `MESSAGE`).
  - **`CONSOLE`** — моноширинный терминал (`Consolas`) с живым цветным потоком логов, многострочными ответами команд и свободным выделением/копированием текста мышью (`Ctrl+C`).
- **Фильтр `CMD`:** включает/отключает отображение записей командной консоли наравне с `CUE`, `AUD`, `OSC`, `RCP`, `MIDI`, `WEB`, `SCHED`, `SYS`, `ERR!`.
- **Постоянная строка ввода внизу окна** работает в обоих режимах (при отправке команды из `EVENTS TABLE` окно автоматически переключится в `CONSOLE`, чтобы ответ сразу был виден).

### Горячие клавиши командной строки (UI)
| Клавиша | Действие |
|---|---|
| `Enter` | Выполнить команду |
| `Tab` | Контекстное автодополнение (имена команд, подкоманды, номера кью, индексы слотов); при нескольких вариантах печатает список совпадений |
| `↑` / `↓` | Навигация по истории введённых команд (хранятся последние 200 команд) |
| `Esc` | Очистить текущую строку ввода |

### Вариант Б: Нативный REPL-терминал Windows (`--console`)
При обычном запуске `PTs_1.4.exe` двойным кликом системное чёрное окно **не открывается**.  
Для запуска с системной консолью передайте флаг `--console` (или `-c`):

```powershell
# Запуск из PowerShell / CMD с подключением к текущему терминалу (UTF-8 + ANSI-цвета)
.\PTs_1.4.exe --console

# Запуск с открытием конкретного проекта и нативным терминалом
.\PTs_1.4.exe --console --project "D:\Shows\Hamlet\Hamlet.ptsh"

# Запуск с автоматическим открытием окна Live Show Log в режиме Console
.\PTs_1.4.exe --open-log "D:\Shows\Hamlet\Hamlet.ptsh"
```

- Если `PTs_1.4.exe --console` запущен из PowerShell/CMD/Windows Terminal, он подключается к этому окну (`AttachConsole`).
- Если запущен из ярлыка с параметром `--console`, автоматически создаётся отдельное консольное окно `PTs Debug Console` (`AllocConsole`).
- Команды можно вводить прямо в системном терминале — ответы появляются и в нём, и в окне `Live Show Log`. При закрытии главного окна PTs поток `stdin` прерывается мгновенно без зависаний.

---

## 3. Защита спектакля (FedorWall) и флаг `--force`

Каждая команда (и подкоманда) в консоли имеет уровень доступа:
- **`ReadOnly`** — только чтение состояния, логов и диагностических снимков. **Работает всегда**, даже при включённом `FedorWall` (`isPlaylistLocked = true`).
- **`Active`** — меняет состояние воспроизведения/аудио или отправляет пакеты во внешнее оборудование (`go`, `stop`, `fade`, `audio restart`, `osc send`, `midi send`, `rcp send`).

Когда включён **FedorWall**:
1. Слева от строки ввода появляется оранжевый индикатор **`LOCKED >`**.
2. Любая `Active`-команда **блокируется** с предупреждением и записью `CMD | BLOCKED` в лог.
3. Если инженер осознанно хочет выполнить активную команду без снятия `FedorWall`, можно добавить флаг **`--force`** (или **`-f`**) в любом месте строки:

```text
> stop all
  [BLOCKED by FedorWall] Active command 'stop' is blocked while Show Lock is enabled.
  Unlock FedorWall or re-run with '--force' if you are certain.

> stop all --force
  Triggered STOP ALL.
```

> Каждое выполнение с `--force` обязательно записывается в `ShowLog_*.txt` с меткой **`CMD | FORCE_EXEC`** и источником (`UI` или `TTY`) для прозрачного разбора инцидентов.

---

## 4. Полный справочник команд

Аргументы с пробелами берутся в двойные или одинарные кавычки (`"..."` / `'...'`).

### 4.1. Диагностика и логи (`Diagnostics`)

| Команда | Доступ | Описание и примеры |
|---|---|---|
| `help [cmd]` (алиасы: `?`, `h`) | `ReadOnly` | Список всех команд по категориям или подробная справка по команде.<br>Пример: `help`, `help osc`, `help audio` |
| `status` | `ReadOnly` | Единая сводка здоровья: версия PTs, текущий проект/Hub, статус FedorWall, число кью и играющих кью, основной аудио-слот, дропауты, SyncLink, WebRemote, сводка протоколов. |
| `sysinfo` | `ReadOnly` | Снимок системы: ОС, модель CPU и число ядер, общая/свободная RAM, питание (сеть AC / батарея + предупреждение о троттлинге), разрешение таймера ОС. |
| `diag dump [clipboard\|desktop]` | `ReadOnly` | Полный диагностический отчёт (система + аудио + xrun + матрица + RAM-кэш + протоколы + активные кью + последние 60 ошибок/аудио-логов).<br>Примеры:<br>• `diag dump` — вывести прямо в консоль<br>• `diag dump clipboard` — скопировать в буфер обмена<br>• `diag dump desktop` — сохранить `PTs_Diag_YYYYMMDD_HHMMSS.txt` на Рабочий стол |
| `log tail [N] [cat]` | `ReadOnly` | Показать последние `N` записей лога (по умолчанию `25`, максимум `500`), опционально отфильтровав по категории (`AUDIO`, `CUE`, `OSC`, `MIDI`, `RCP`, `WEB`, `SYS`, `ERR`, `CMD`).<br>Примеры: `log tail 50`, `log tail 30 AUDIO`, `log tail ERR` |
| `log clear` | `ReadOnly` | Очистить кольцевой буфер `AppLogger` в памяти (файл `ShowLog_*.txt` на диске не затрагивается). |
| `clear` (алиас: `cls`) | `ReadOnly` | Очистить экран консоли (буфер и файл логов на диске сохраняются). |

### 4.2. Аудио-движок (`Audio`)

| Команда | Доступ | Описание и примеры |
|---|---|---|
| `audio status` (или `audio devices`) | `ReadOnly` | Master Gain (дБ), статус Mute/Standby, статус PFL, предупреждения watchdog и подробный список всех `PhysicalAudioDeviceSlot` (драйвер ASIO/WASAPI, sample rate, размер буфера в сэмплах и мс, выходная задержка, число каналов, статус `[DEVICE LOST]`). |
| `audio xrun` (или `audio dropouts`) | `ReadOnly` | Детальная разбивка всех 6 атомарных счётчиков дропаутов (`Total`, `Driver XRuns`, `Render Overruns`, `Driver Stalls`, `Stream Underruns`, `Crossfade Underruns`) и `Last Dropout Source`. |
| `audio matrix` (или `audio outputs`) | `ReadOnly` | Полный список выходных полос `MasterOutputPatchSnapshot`: имя, слот устройства, аппаратный канал, Trim (дБ), задержка (мс), `[MUTE]`, `[INV]`, а также параметры стереопары `PFL`. |
| `audio cache` (или `audio preload`) | `ReadOnly` | Состояние двухпроходного RAM-кэша предзагрузки: поколение кэша (`preloadGeneration`), число закэшированных голов (`~2.8s`), число полностью загруженных треков и суммарный объём в МБ. |
| `audio reset-xrun` | `Active` | Сбросить все счётчики дропаутов и базовые значения xrun в `0`. |
| `audio restart` | `Active` | Мягкий перезапуск аудио-слотов (`softRestartAudioDevices`) с сохранением и возобновлением активного воспроизведения. |
| `audio pfl [stop \| <cue>]` | `Active` | Запустить PFL-прослушку указанного кью или остановить текущую прослушку.<br>Примеры: `audio pfl 5`, `audio pfl Q12`, `audio pfl stop` |

### 4.3. Плейлист и кью (`Cues`)

Идентификатор `<id>` принимает:
- номер `Q#` из плейлиста (`10`, `10.5`, `Q10`);
- или 1-based номер строки (`5` или явно `#5`).

| Команда | Доступ | Описание и примеры |
|---|---|---|
| `cue list [filter]` | `ReadOnly` | Таблица плейлиста (индекс, `Q#`, тип, состояние `PLAYING`/`PAUSED`/`FADING`/`IDLE`/`MISSING`, позиция/длина, имя). Фильтр ищет по имени, номеру `Q#` или типу (`audio`, `rcp`, `osc`, `midi`).<br>Примеры: `cue list`, `cue list rcp`, `cue list гром` |
| `cue active` | `ReadOnly` | Показать только играющие, поставленные на паузу или затухающие кью с текущей позицией, громкостью и аудио-слотом. |
| `cue info <id>` | `ReadOnly` | Подробная карточка кью: тип, состояние, путь к файлу и наличие на диске (`[EXISTS]`/`[MISSING]`), режим кэша (`FULL RAM`/`HEAD RAM`/`STREAM`), тайминги (`Start`/`End`/`Len`), громкость/панорама/фейды/петли, список всех `CuePoints` (тайминг, действие, целевое `Q#`, `RELOAD`, статус `ARMED`/`FIRED`), число команд OSC/MIDI/RCP. |
| `cue go <id>` / `go [id]` | `Active` | Запустить указанное кью; команда `go` без аргументов запускает следующее кью (`playNextCue`).<br>Примеры: `go`, `go Q15`, `cue go #3` |
| `cue stop <id>` / `stop [all \| id]` | `Active` | Остановить конкретное кью или все кью (`stop` / `stop all`).<br>Примеры: `stop all`, `stop Q15` |
| `cue fade <id> [sec]` / `fade [all \| id] [sec]` | `Active` | Запустить плавный фейд-аут конкретного кью на `sec` секунд (или штатное время фейда) либо `Fade All`.<br>Примеры: `fade all`, `fade Q4 2.5` |
| `cue select <id>` | `Active` | Выделить кью в плейлисте и прокрутить таблицу к нему. |
| `pause` | `Active` | Переключить паузу активного воспроизведения (`pauseCue`). |
| `toggle list` | `ReadOnly` | Показать все Toggle-кью в шоу (**OSC**, **MIDI**, **RCP**, **Macros**): номер `Q#`, тип и режим (`TOGGLE` / `FADE+TOG` / `SAME-KEY` / `2-KEYS` / `HOLD`), текущее состояние (`ON` / `OFF`, а также прогресс активного фейда) и сводку. |
| `toggle set <q#\|all> <on\|off\|flip> [--silent]` | `Active` | Перевести конкретное Toggle-кью или все Toggle-кью (`all`) в `on`, `off` или `flip`. По умолчанию работает в режиме `Set & Execute` (идемпотентно, с отправкой/фейдом, без чужих `On Start`/`On End`); флаг `--silent` (`-s`) меняет только внутреннее состояние без отправки команд. Защищено `FedorWall`.<br>Примеры:<br>• `toggle list`<br>• `toggle set all off --silent`<br>• `toggle set Q14 on`<br>• `toggle set all off --force` |

### 4.4. Внешние протоколы (`Protocols`)

| Команда | Доступ | Описание и примеры |
|---|---|---|
| `osc status` | `ReadOnly` | Статус мастера OSC-входа (`ON`/`MUTED`), сводка и подробный список всех именованных входящих OSC-слотов (`[idx] Имя @ IP:порт [BOUND/FAILED/MUTED/DISABLED]`), а также список всех исходящих OSC-слотов (`[idx] Имя -> IP:порт`). |
| `osc send <slot\|ip:port> <addr> [args...]` | `Active` | Отправить тестовый OSC-пакет через настроенный слот или напрямую на `IP:порт`. Аргументы определяются автоматически (`int`/`float`/`string`), либо задаются явно префиксами `i:`, `f:`, `s:`.<br>Примеры:<br>• `osc send 0 /eos/go`<br>• `osc send 0 /ch/01/mix/fader 0.75`<br>• `osc send 192.168.1.50:8000 /cue/label "Act 2" i:1` |
| `midi list` | `ReadOnly` | Список сконфигурированных MIDI-выходов (`midiDevices`, статус подключения и `[ON]`/`[OFF]`), MIDI-входов (`midiInputSlots`) и всех доступных системных MIDI-портов Windows. |
| `midi send <slot> cc <ch> <cc> <val>` | `Active` | Отправить MIDI Control Change (`ch`: 1–16, `cc`: 0–127, `val`: 0–127).<br>Пример: `midi send 0 cc 1 7 100` |
| `midi send <slot> note <ch> <note> <vel> [ms]` | `Active` | Отправить MIDI Note On с автоматическим Note Off через `ms` мс (по умолчанию `150` мс; при `vel=0` отправляется Note Off).<br>Пример: `midi send 0 note 1 60 127 200` |
| `midi send <slot> pc <ch> <prog>` | `Active` | Отправить MIDI Program Change (`prog`: 0–127).<br>Пример: `midi send 0 pc 1 12` |
| `rcp status` | `ReadOnly` | Список настроенных пультов Yamaha RCP (имя, семейство QL5/TF5, IP:порт, статус TCP `CONNECTED`/`OFFLINE`, `[ON]`/`[OFF]`). |
| `rcp send <slot> <raw_command...>` | `Active` | Отправить сырую текстовую команду Yamaha RCP в TCP-слот.<br>Примеры:<br>• `rcp send 0 devstatus runmode`<br>• `rcp send 0 set MIXER:Current/InCh/Fader/On 0 0 1`<br>• `rcp send 0 get MIXER:Current/InCh/Fader/Level 0 0` |
| `dmx status` | `ReadOnly` | Диагностика uDMX (условный хук `#if PTS_ENABLE_DMX`; пока модуль света отключён в сборке, честно сообщает об этом). |

### 4.5. Резервирование PTs SyncLink 2.0 (`Protocols`)

| Команда | Доступ | Описание и примеры |
|---|---|---|
| `sync status` | `ReadOnly` | Подробный статус SyncLink 2.0: роль (`Master`/`Standby`/`Off`), режим (`Takeover`/`Double`), порты (`Data :port` / `Control :port+1` / локальный порт прослушивания), здоровье UDP-сокета, `Instance ID`, эпоха (`Epoch`), статус `Audio Mute` и `ReadOnly Lock`, а также обратная связь от пира (`ONLINE`/`OFFLINE`, `RTT`, `Match`, `PeerMuted`, `PeerActiveCues`). |
| `sync stats` | `ReadOnly` | Счётчики пакетов и телеметрия: `Heartbeats (TX/RX)`, `Commands (TX/RX)`, `Cue XML (TX/RX)`, `ChunkDrops`, `ACKs (TX/RX)`, `LastRTT`, `DriftFixes`, `Takeovers`, `Demotions`. |
| `sync hash` | `ReadOnly` | Сравнение структурного хеша проекта и 4 подхешей подсистем (`struct`, `params`, `cart`, `sched`) между локальной и удалённой машинами — позволяет сразу увидеть причину `PROJECT MISMATCH`. |
| `sync ping` / `sync test` | `ReadOnly` | Отправить немедленный проверочный зонд `/pts/sync/ping` (с Master) или `/pts/sync/ack` (со Standby) для замера RTT и проверки прохождения UDP. |
| `sync role <off\|master\|standby>` | `Active` | Переключить роль SyncLink на лету с немедленным применением мьюта/блокировки. На Standby (где включён `SYNC: RO`) требует `--force`.<br>Пример: `sync role master` или `sync role off --force` |
| `sync mode <takeover\|double>` | `Active` | Переключить режим работы резерва (`Takeover` — горячий резерв со звуком в mute и подавлением внешних посылов; `Double` — «близнец» с живыми выходами). |
| `sync target <ip> [port]` | `Active` | Задать IP и базовый UDP-порт второй машины (обратный канал автоматически использует `port + 1`). Поддерживается формат `ip:port`.<br>Примеры: `sync target 192.168.1.20 7007`, `sync target 127.0.0.1:7017` |
| `sync failover <manual\|auto> [timeoutMs]` | `Active` | Выбрать ручной или автоматический перехват и (опционально) задать таймаут потери связи в мс (`150–10000`). |
| `sync resync` | `Active` | Принудительно переотправить с Master на Standby XML всех кью, глобальные параметры, логический микс шин `MasterPatch` и сетку `Cart Machine`. |
| `sync takeover` | `Active` | Выполнить ручной перехват управления на Standby (перевод в Master с повышением `Epoch` и отправкой анти-split-brain `/pts/sync/demote` старому Master). На Standby вызывается с `--force`: `sync takeover --force`. |
| `sync reset-stats` | `Active` | Обнулить счётчики телеметрии SyncLink (`TX/RX`, `DriftFixes`, `ChunkDrops`). |

### 4.6. Macros Cue и таргетинг окон Windows (v1.4.42)
| Команда | Доступ | Описание |
|---|---|---|
| `macro status [q#]` | `ReadOnly` | Показать все (или конкретное) Macro Cue в плейлисте: клавишу ON/OFF, состояние Toggle (`ON`/`OFF`), режим и метод доставки (`BG/KEY`, `BG/CHAR`, `BG/KEY+CHAR`, `FOCUS`), целевой процесс и дочернее окно, живой статус (`READY` / `CHILD MISSING` / `NOT RUNNING` / `ADMIN REQ`) и адреса `OSC ON` / `OSC OFF`. |
| `macro windows` | `ReadOnly` | Вывести список всех видимых целевых окон Windows (процесс, класс окна, заголовок, флаги `[ACTIVE]`, `[MIN]`, `[ADMIN]`). |
| `macro tree <process> [filter]` | `ReadOnly` | Распарсить и вывести дерево дочерних окон (контролов) указанного процесса с отступами по глубине, классом, `#индексом`, `Control ID`, размерами `WxH` и заголовком (до 120 строк; используйте `[filter]` для поиска по классу/имени/ID). |
| `macro test <q#> [on\|off]` | `Active` | Тестово запустить Macro Cue (или принудительно отправить `on` / `off` для Toggle-кью). |
| `macro reset <q#\|all>` | `Active` | Сбросить состояние Macro Toggle в `OFF` внутри PTs без отправки нажатия клавиши (для ручной ресинхронизации при расхождении с целевым софтом). |

### 4.7. DSP-эффекты (Cue FX Rack и Master Output DSP) (v1.4.45)
Алиас: `fx`.

| Команда | Доступ | Описание |
|---|---|---|
| `dsp status` | `ReadOnly` | Сводка по всем DSP-рэкам кью в плейлисте (число кью с эффектами, активных/выключенных модулей, кью в режиме Global A/B Bypass, число подготовленных каналов) и активным стадиям `Master Output DSP` (EQ / Comp / Limiter). |
| `dsp cue <q#>` | `ReadOnly` | Подробный разбор DSP-цепочки конкретного кью: статус `Global Bypass`, частота дискретизации и число подготовленных каналов (`1..32`), список всех модулей по индексам, их параметры (Soft Knee, Lookahead/Zero-Latency, Ping-Pong/Stereo и т.д.) и живая телеметрия `GR` / `Out` для Compressor и Limiter. |
| `dsp out [index]` | `ReadOnly` | Состояние `Master Output DSP` по всем активным физическим выходам (или конкретному выходу по 1-based индексу): группа шины, статус `EQ` / `Comp` / `Limiter`, пороги и живой `GR` (дБ). |
| `dsp bypass <q#> <on\|off\|toggle> [modIndex]` | `Active` | Бесшовное (`click-free`, 7 мс кроссфейд) переключение `Global Rack Bypass` для кью `q#` (если `modIndex` не указан) или обхода конкретного модуля `[modIndex]` в цепи. Защищено `FedorWall` (во время спектакля требует `--force`). |

**Примеры использования:**
```text
dsp status                 # проверить активные DSP-цепи и Output DSP
dsp cue 12                 # посмотреть модули, канальность и GR у Q#12
dsp out                    # проверить компрессоры/лимитеры на всех выходах
dsp bypass 12 toggle       # A/B сравнение без щелчка (вся цепь Q#12)
dsp bypass 12 on 1         # бесшовно выключить модуль #1 в цепи Q#12
```

### 4.8. Сайдчейн-дакинг (`Sidechain TO`) (v1.4.52)
Алиас: `sc`.

| Команда | Доступ | Описание |
|---|---|---|
| `sidechain status` | `ReadOnly` | Сводка по всем кью с включённым сайдчейн-дакингом: слот, режим цели (`AllOther` / `Cues/Groups` / `Outputs`), параметры дакера (`Thresh`, `Depth`, `A/H/R`), живой исходящий `GR` (дБ), а также список кью, которые приглушаются прямо сейчас (`DUCKED`). |
| `sidechain cue <q#>` | `ReadOnly` | Подробная инспекция сайдчейна для конкретного кью: статус (`ENABLED`/`OFF`), назначенный слот, режим и список целей (кью, группы или выходы), все 5 параметров дакера и живая телеметрия `Outgoing GR` / `Incoming Duck`. |
| `sidechain set <q#> <on\|off\|toggle>` | `Active` | Включить, выключить или переключить сайдчейн-дакинг на аудио- или плейлист-кью `q#` с мгновенной пересборкой lock-free таблицы маршрутизации. Защищено `FedorWall` (требует `--force`). |
| `sidechain preset <q#> <voiceover\|softbg\|hardduck\|always>` | `Active` | Применить быстрый театральный пресет дакера (`voiceover`, `softbg`, `hardduck`, `always`) к кью `q#` и включить сайдчейн. Защищено `FedorWall`. |
| `sidechain reset` | `Active` | Принудительно пересобрать таблицу маршрутизации сайдчейна и сбросить все слоты подавления в `0.0 дБ` (аварийный возврат громкости). Защищено `FedorWall`. |

**Примеры использования:**
```text
sidechain status                 # посмотреть все активные источники сайдчейна и приглушаемые кью
sc cue A3                        # проверить порог, глубину, цели и живой GR на кью A3
sc preset A3 voiceover           # применить пресет диктора (-24 дБ / -12 дБ) к A3
sc set A3 off --force            # экстренно выключить сайдчейн на A3 под FedorWall
sc reset --force                 # мгновенно сбросить все слоты подавления в 0 дБ
```

---

## 5. Практические сценарии (Playbooks)

### Сценарий 1: Щелчки или xrun на репетиции
```text
audio status          # проверить драйвер (ASIO/WASAPI), sample rate и размер буфера
audio xrun            # узнать тип дропаута (Driver XRun, Render Overrun или Stream Underrun)
audio cache           # проверить, загружены ли треки в RAM-кэш
sysinfo               # проверить, не перешёл ли ноутбук на батарею и какой таймер ОС
audio reset-xrun      # обнулить счётчики перед повторным прогоном
```
Если звук «отвалился» из-за USB-карты, можно выполнить `audio restart` без перезапуска программы.

### Сценарий 2: Проверка связи с Yamaha QL5 / TF5 и световым пультом до начала репетиции
```text
rcp status
rcp send 0 devstatus runmode
osc status
osc send 0 /eos/ping
midi list
midi send 0 cc 1 1 64
```
Все ответы пульта (`RCP_IN`) и исходящие посылки сразу видны в том же окне `CONSOLE`.

### Сценарий 3: Инспекция во время спектакля (FedorWall включён)
```text
status                # общее состояние (безопасно под FedorWall)
cue active            # какие треки/кью сейчас играют и на какой секунде
cue info Q24          # проверить, существует ли файл на диске и в RAM ли он
log tail 20 ERR       # проверить, были ли ошибки за последние минуты
```

### Сценарий 4: Сбор отчёта для удалённой поддержки
```text
diag dump desktop     # сохранит PTs_Diag_YYYYMMDD_HHMMSS.txt на Рабочий стол
```
или
```text
diag dump clipboard   # сразу вставить Ctrl+V в чат поддержки / мессенджер
```

### Сценарий 5: Проверка PTs SyncLink 2.0 (два компьютера или локальный тест в двух окнах)
На Master:
```text
sync target 192.168.1.21 7007
sync role master
sync status           # убедиться, что Peer [ONLINE], Match=OK и показан RTT
sync hash             # проверить совпадение struct / params / cart / sched
sync resync           # при необходимости принудительно дослать все параметры
```
На Standby (так как на резерве активен `SYNC: RO`, активные команды подтверждаются через `--force`):
```text
sync status           # убедиться: STANDBY: linked (muted), Audio Mute: MUTED
sync stats            # проверить RX Heartbeats/Commands/XML и ChunkDrops=0
sync takeover --force # тестовый перехват -> Standby станет Master (Epoch+1), старый Master уйдёт в Standby
```

### Сценарий 6: Управление и диагностика WebRemote 2.0 (`web`)
| Команда | Доступ | Назначение |
|---|---|---|
| `web status` | `ReadOnly` | Состояние HTTP-сервера (`RUNNING`/`STOPPED`), порт, статус **UDP Discovery (`:48080`)** для Android-приложения `PTs Remote`, PIN, ReadOnly-блок, число активных клиентов и последняя ошибка bind. |
| `web clients` | `ReadOnly` | Список подключённых устройств (IP, роль `operator`/`monitor`, статус `ACTIVE`/`IDLE`, User-Agent). |
| `web start [port]` | `Active` | Включить и запустить WebRemote (опционально на другом TCP-порту) с сохранением в `settings.xml`. |
| `web stop` | `Active` | Остановить WebRemote и отключить его в настройках. |
| `web pin <code\|off>` | `Active` | Задать или отключить PIN-код для роли Оператора (`/`). Режим Монитора (`/monitor`) всегда остаётся Read-Only без PIN. |

Примеры:
```text
web status            # проверить, слушает ли порт и включён ли PIN
web clients           # увидеть, какие телефоны/планшеты подключены как operator / monitor
web pin 1234          # защитить пульт Оператора PIN-кодом 1234
web pin off           # снять PIN-код
web start 8090        # перенести WebRemote на порт 8090
```

---

## 6. Правило развития консоли (для разработчиков и агентов)

При добавлении нового функционала в PTs (нового протокола, движка, сетевого сервиса, режима воспроизведения или системной службы), если функционал совместим с диагностикой или управлением:
1. Подключать к `DebugConsoleService` (в `Source/Services/DebugConsoleCommands.cpp`) как минимум `ReadOnly`-команду инспекции состояния (и при необходимости `Active`-команду тестирования под защитой `FedorWall`).
2. Добавлять краткую строку состояния новой подсистемы в `status` и `diag dump`.
3. Обновлять настоящий справочник `docs/Debug_Console_Guide_RU.md` и его копию `G:\Мой диск\PTs\PTs_Debug_Console_RU.md`.
