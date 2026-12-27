# Yamaha QL5 — управление по протоколу RCP

## Полный справочник команд и параметров (русская редакция)

**Версия документа:** 1.0  
**Дата:** 4 декабря 2026 г.  
**Объект:** цифровой микшер Yamaha QL5, прошивка V5.x (справочник применим и к QL1 — с учётом меньшего числа каналов)  
**Транспорт:** TCP, порт 49280, текстовые команды, разделитель — LF (`0x0A`)

> **Важно.** Это не официальная документация Yamaha. Таблица параметров восстановлена из ответа консоли на служебный запрос `prminfo` (реестр CL/QL, 267 записей), сверена с официальным «List of available commands» Yamaha и руководством QL5/QL1 Reference Manual. Перед использованием на живом концерте проверьте нужные команды на конкретной консоли и прошивке.

---

## Содержание

| № | Раздел | О чём |
|---|---|---|
| 1 | [Что такое RCP](#1-что-такое-rcp-и-что-он-умеет) | возможности протокола и что он не покрывает |
| 2 | [Подключение и запуск сессии](#2-подключение-и-запуск-сессии) | сеть, порт 49280, рукопожатие, keepalive, пример на Python |
| 3 | [Формат команд и ответов](#3-формат-команд-и-ответов) | `get`/`set`, ответы `OK`/`OKm`/`NOTIFY`/`ERROR`, коды ошибок |
| 4 | [Типы данных](#4-типы-данных-и-масштабирование) | дБ x100, панорама, логические значения, специальные шкалы |
| 5 | [Адресация каналов](#5-адресация-каналов-ql5) | индексы `x`/`y`, каналы и шины QL5, половины ST IN |
| 6 | [Справочник параметров](#6-справочник-параметров) | 128 адресов QL5 по категориям, с диапазонами и описаниями |
| 7 | [Типовые сценарии](#7-типовые-сценарии) | готовые примеры команд для частых задач |
| 8 | [Чего RCP не умеет](#8-чего-rcp-не-умеет) | EQ, insert, delay, surround и другие функции вне RCP |
| A | [Цвета каналов](#a-цвета-каналов) | допустимые значения `Label/Color` |
| B | [Иконки каналов](#b-иконки-каналов) | 40 значений `Label/Icon` |
| C | [Патчи и порты](#c-патчи-и-порты) | входные и выходные источники для `*/Patch` |
| D | [Банки фейдеров](#d-значения-для-банков-фейдеров) | значения `CustomFaderBank/SourceCh` |
| E | [Источники и ограничения](#e-источники-и-ограничения) | литература, проверка на консоли, версия |

---

## 1. Что такое RCP и что он умеет

**RCP (Remote Control Protocol)** — простой текстовый протокол Yamaha для удалённого управления микшером по TCP. На CL/QL он же исторически называется **SCP**; в документации QLab и сторонних модулях встречаются оба названия. Консоль принимает команды на порту **49280** и отвечает построчно.

RCP — это не протокол редактора. QL Editor, StageMix и QL MonitorMix используют другой канал (TCP 50000, SysEx-команды Yamaha) и умеют гораздо больше. RCP специально сделан компактным: он покрывает «пультовые» функции, которые нужны автоматике, шоу-контроллерам, Stream Deck, QLab и системе управления сценами.

### Что доступно через RCP

| Группа | Что можно делать |
|---|---|
| Входные каналы CH1–CH64 | уровень и ON/OFF, панорама в STEREO, посылы в MIX и MATRIX (уровень, ON, панорама, Pre/Post), DCA, имя, цвет, иконка, HA Gain, пороги динамики, surround divergence |
| Стерео-входы ST IN 1–8 | то же, что для CH, плюс баланс выхода; адресация по половинам L/R |
| Шины MIX1–16 | уровень, ON/OFF, панорама в STEREO, баланс, посылы в MATRIX, DCA, имя, цвет, иконка, порог динамики |
| Шины MATRIX1–8 | уровень, ON/OFF, баланс, DCA, имя, цвет, иконка, порог динамики |
| STEREO L/R и MONO | уровень, ON/OFF, баланс (L/R), посылы в MATRIX, DCA, имя, цвет, иконка, порог динамики |
| DCA1–16 | уровень, ON/OFF, имя, цвет |
| MUTE1–8 | ON/OFF и имя mute-группы |
| MONITOR | ON, Dimmer, CUE Interruption, уровень монитора |
| CUE | выход, режим, уровень, снятие при движении фейдера, CUE по каналам/шинам/DCA |
| PATCH | чтение входных патчей; запись выходных патчей (Dante, OMNI, MY-слоты, AES/EBU, рекордер) |
| FADER BANK | пользовательские банки QL: назначение каналов, выбор и переключение банков |
| SCENE | recall, store, current, info, next/previous, 300 сцен |
| METER | уровни MIX и MATRIX (поток `mtr`) |
| SYSTEM | `devinfo`, `devstatus`, `prminfo`, `mtrinfo`, `scninfo` |

### Чего в RCP нет

В реестре CL/QL, который консоль отдаёт по `prminfo`, **отсутствуют** параметры EQ/PEQ, HPF, ATT, Digital Gain, Insert, Direct Out, Delay, типа динамики (доступен только порог), параметров surround-панорамы (кроме Divergence), Monitor Source, Downmix, Cue Point (PFL/AFL/Pre/Post Pan), Fade Time сцен, GEQ/FX/Premium Rack, User Defined Keys/Knobs, осциллятора и talkback. Это не ошибка документа: так устроен именно RCP у CL/QL. Перечисленные функции настраиваются через протокол редактора (TCP 50000) или на самой консоли. Подробнее — в разделе 8.

---

## 2. Подключение и запуск сессии

### 2.1. Сеть

- Подключитесь к сети консоли (обычно это отдельный порт NETWORK или VLAN/Dante-сеть).
- Адрес консоли задаётся в `SETUP → NETWORK`; порт RCP — **49280/tcp**.
- RCP не использует аутентификацию и шифрование. Не публикуйте порт 49280 в интернет; используйте изолированный сегмент сети.
- Один и тот же порт может обслуживать несколько клиентов; изменения, сделанные другим клиентом или с панели, приходят как `NOTIFY`.

### 2.2. Рукопожатие

После установки TCP-соединения отправьте запрос состояния и дождитесь ответа:

```text
devstatus runmode
```

Ответ:

```text
OK devstatus runmode "normal"
```

Возможные режимы: `"normal"`, `"emergency"`, `"update"`. В режиме `emergency` часть команд (например, recall сцены) может быть отклонена с `ERROR ... AccessDenied`.

### 2.3. Keepalive

Консоль может закрыть простаивающее соединение. Практика: отправлять `devstatus runmode` каждые 1–5 секунд. Дополнительно можно включить штатный keepalive:

```text
scpmode keepalive 5000
```

где `5000` — интервал в миллисекундах. Если прошивка не поддерживает `scpmode`, она вернёт `ERROR scpmode UnknownCommand`; это не мешает работе — просто продолжайте отправлять `devstatus runmode`.

### 2.4. Минимальный пример на Python

```python
import socket

HOST, PORT = "192.168.0.10", 49280
s = socket.create_connection((HOST, PORT), timeout=5)
f = s.makefile("rwb", buffering=0)

def cmd(line: str) -> str:
    f.write((line + "\n").encode("ascii"))
    return f.readline().decode("ascii", "replace").rstrip("\r\n")

print(cmd("devstatus runmode"))
print(cmd("get MIXER:Current/InCh/Fader/Level 0 0"))
print(cmd("set MIXER:Current/InCh/Fader/Level 0 0 -100"))
```

> В реальном клиенте одного `readline()` недостаточно: консоль присылает `NOTIFY` и метры асинхронно. Читайте поток построчно в отдельном потоке и разбирайте каждую строку по первому слову (`OK`, `OKm`, `NOTIFY`, `ERROR`, `mtr`).

### 2.5. Проверка через netcat

```bash
printf 'get MIXER:Current/InCh/Fader/Level 0 0\n' | nc 192.168.0.10 49280
```

---

## 3. Формат команд и ответов

### 3.1. Общий синтаксис

Каждая команда — одна строка, заканчивающаяся `LF` (`0x0A`). Поля разделяются одним или несколькими пробелами. Регистр адреса важен.

| Команда | Синтаксис | Назначение |
|---|---|---|
| `get` | `get <адрес> <x> <y>` | прочитать значение |
| `set` | `set <адрес> <x> <y> <значение>` | записать значение |
| `ssrecall_ex` | `ssrecall_ex MIXER:Lib/Scene <n>` | вспомнить сцену `n` |
| `sscurrent_ex` | `sscurrent_ex MIXER:Lib/Scene` | узнать текущую сцену |
| `ssupdate_ex` | `ssupdate_ex MIXER:Lib/Scene <n>` | сохранить сцену `n` |
| `ssinfo_ex` | `ssinfo_ex MIXER:Lib/Scene <n>` | имя/комментарий/тип сцены |
| `event` | `event MIXER:Lib/Scene/RecallInc` | следующая сцена |
| `event` | `event MIXER:Lib/Scene/RecallDec` | предыдущая сцена |
| `devinfo` | `devinfo productname` | информация об устройстве |
| `devstatus` | `devstatus runmode` | режим работы / keepalive |
| `prminfo` | `prminfo` | таблица параметров |
| `mtrinfo` | `mtrinfo` | таблица метров |
| `scninfo` | `scninfo` | таблица сцен |
| `mtrstart` | `mtrstart <адрес> <интервал>` | запустить поток метров |

`x` и `y` — **индексы с нуля**. Для параметров с одним измерением `y` всё равно указывается (`0`).

### 3.2. Примеры get/set

```text
# Уровень фейдера CH1 (-6.00 дБ)
get MIXER:Current/InCh/Fader/Level 0 0
OK get MIXER:Current/InCh/Fader/Level 0 0 -600

set MIXER:Current/InCh/Fader/Level 0 0 -600
OK set MIXER:Current/InCh/Fader/Level 0 0 -600

# Включить CH1
set MIXER:Current/InCh/Fader/On 0 0 1

# Имя и цвет CH1
set MIXER:Current/InCh/Label/Name 0 0 "Vocal"
set MIXER:Current/InCh/Label/Color 0 0 "Red"

# CH1 -> MIX1, -10 дБ, POST
set MIXER:Current/InCh/ToMix/Level 0 0 -1000
set MIXER:Current/InCh/ToMix/On 0 0 1
set MIXER:Current/InCh/ToMix/PrePost 0 0 1
```

### 3.3. Ответы

| Ответ | Значение |
|---|---|
| `OK <команда> …` | команда выполнена, значение принято |
| `OKm <команда> …` | значение было вне диапазона и **скорректировано** консолью; в ответе возвращено фактическое значение |
| `NOTIFY <команда> …` | значение изменилось (панель, другой клиент, автоматика) |
| `ERROR <команда> <код>` | команда отклонена; см. коды ниже |
| `mtr …` | данные метра (поток после `mtrstart`) |

Пример `OKm`:

```text
set MIXER:Current/InCh/Fader/Level 0 0 5000
OKm set MIXER:Current/InCh/Fader/Level 0 0 1000
```

Пример `NOTIFY`:

```text
NOTIFY set MIXER:Current/InCh/Fader/Level 0 0 -100
```

### 3.4. Коды ошибок

Коды общие для RCP-семейства Yamaha; на QL5 возможны не все из них.

| Код | Причина |
|---|---|
| `UnknownCommand` | неизвестная команда |
| `WrongFormat` | неверное число/формат параметров |
| `InvalidArgument` | значение или индекс вне диапазона, неверный синтаксис |
| `UnknownAddress` | такого адреса параметра нет |
| `UnknownEventID` | неизвестный идентификатор события |
| `TooLongCommand` | слишком длинная строка команды |
| `AccessDenied` | команда запрещена в текущем режиме (например, recall в `emergency`) |
| `Busy` | устройство занято |
| `ReadOnly` | попытка записи в read-only адрес |
| `NoPermission` | нет прав |
| `InternalError` | внутренняя ошибка |

### 3.5. Строки и экранирование

- Строковые значения заключаются в двойные кавычки: `"Vocal"`, `"Red"`, `"Mix Cue"`, `"ST L"`.
- Внутри строки `\"` означает кавычку, `\\` — обратную косую черту.
- Команды и строки — ASCII. Кириллица в именах каналов через RCP не гарантируется; для русских названий используйте QL Editor.
- Имена каналов — до 8 символов; более длинные консоль обрежет (и, вероятно, ответит `OKm`).

---

## 4. Типы данных и масштабирование

RCP у CL/QL работает с **сырыми целыми значениями**. Нормализованных команд `setn`/`getn`, как у MTX, здесь нет.

### 4.1. Уровни (дБ)

Уровень передаётся целым числом, равным значению в дБ, умноженному на 100:

| Значение RCP | Отображение |
|---:|---:|
| `-32768` | −∞ (минус бесконечность) |
| `-13800` | −138,00 дБ (нижняя граница фейдера) |
| `-6000` | −60,00 дБ |
| `-1000` | −10,00 дБ |
| `-600` | −6,00 дБ |
| `0` | 0,00 дБ |
| `1000` | +10,00 дБ (максимум) |

Для `set` можно передавать любое целое в диапазоне `-32768…1000`; шаг 1 = 0,01 дБ. Значения ниже `-13800`, кроме `-32768`, консоль обычно приводит к нижней границе и отвечает `OKm`.

### 4.2. Панорама и баланс

| Значение | Позиция |
|---:|---|
| `-63` | L63 (крайне лево) |
| `-1` | L1 |
| `0` | Center |
| `1` | R1 |
| `63` | R63 (крайне право) |

Баланс (`Out/Balance`) использует ту же шкалу.

### 4.3. Логические значения

`0` — выключено (OFF / mute / Pre), `1` — включено (ON / Post).

### 4.4. Специальные шкалы

| Параметр | Шкала | Пример |
|---|---|---|
| `HA/Gain` | дБ × 100 | `-600` = −6,00 дБ; `6600` = +66,00 дБ |
| `Dyna1/Threshold` (InCh, StInCh) | дБ × 10 | `-260` = −26,0 дБ |
| `Dyna2/Threshold`, выходные Dyna1 | дБ × 10 | `-80` = −8,0 дБ |
| `Surr/Div` | проценты | `100` = 100 % |
| `Cue/OutputLevel`, `Monitor/Fader/Level` | дБ × 100 | `-1000` = −10,00 дБ |
| `Meter/*` | 0…127 (код уровня) | `0` = минимум |

---

## 5. Адресация каналов QL5

Все индексы `x`/`y` — с нуля. `x = 0` соответствует первому каналу/шине.

| Семейство | Префикс адреса | `x` | Кол-во на QL5 | Примечание |
|---|---|---|---:|---|
| Входные моно-каналы | `MIXER:Current/InCh/…` | `0…63` | 64 | CH1–CH64 |
| Стерео-входы (половины) | `MIXER:Current/StInCh/…` | `0…15` | 16 | ST IN 1L, 1R, …, 8L, 8R |
| Шины MIX | `MIXER:Current/Mix/…` | `0…15` | 16 | MIX1–MIX16 |
| Шины MATRIX | `MIXER:Current/Mtrx/…` | `0…7` | 8 | MATRIX1–MATRIX8 |
| STEREO / MONO | `MIXER:Current/St/…` | `0…2` | 3 | 0 = ST L, 1 = ST R, 2 = MONO |
| Группы DCA | `MIXER:Current/DCA/…` | `0…15` | 16 | DCA1–DCA16 |
| Mute-группы | `MIXER:Current/MuteMaster/…` | `0…7` | 8 | MUTE1–MUTE8 |
| Выходы Dante | `MIXER:Current/DanteOutPort/…` | `0…63` | 64 | DANTE OUT1–64 |
| Аналоговые выходы | `MIXER:Current/OmniOutPort/…` | `0…15` | 16 | OMNI OUT1–16 |
| Слот MY1/MY2 | `MIXER:Current/SlotOut1Port/…`, `SlotOut2Port` | `y = 0…15` | 16+16 | выходы слотов |
| AES/EBU | `MIXER:Current/DigitalOutPort/…` | `0…1` | 2 | L/R |
| USB-рекордер | `MIXER:Current/Recorder/…` | `y = 0…1` | 2 | дорожки 1–2 |
| Пользовательские банки | `QL:Current/CustomFaderBank/…` | `0…3`, `y = 0…31` | 4×32 | банки A–D, 16 фейдеров × 2 канала |

### 5.1. Половины стерео-входов

| `x` | Канал | `x` | Канал |
|---:|---|---:|---|
| 0 | ST IN 1L | 8 | ST IN 5L |
| 1 | ST IN 1R | 9 | ST IN 5R |
| 2 | ST IN 2L | 10 | ST IN 6L |
| 3 | ST IN 2R | 11 | ST IN 6R |
| 4 | ST IN 3L | 12 | ST IN 7L |
| 5 | ST IN 3R | 13 | ST IN 7R |
| 6 | ST IN 4L | 14 | ST IN 8L |
| 7 | ST IN 4R | 15 | ST IN 8R |

> L/R стерео-входа всегда слинкованы по аудио, но RCP адресует половины отдельно. Для парных настроек (имя, цвет, посыл) обычно нужно записать обе половины.

### 5.2. Индексы `y` для посылов

| Параметр | `y` |
|---|---|
| `…/ToMix/…` | `0…15` = MIX1–MIX16 |
| `…/ToMtrx/…` | `0…7` = MATRIX1–MATRIX8 |
| `…/DCA/Assign` | `0…15` = DCA1–DCA16 |

> QL5 отвечает `ERROR … InvalidArgument` (или `UnknownAddress`) на каналы вне своего диапазона. Например, `InCh 64…71` и `Mix 16…23` существуют в реестре CL, но для QL5 недействительны.

---

## 6. Справочник параметров

Как читать таблицы:

- **Путь** — адрес в командах `get`/`set`; регистр важен.
- **X**, **Y** — допустимые индексы (с нуля).
- **Значения** — формат и диапазон; для уровней — «сырое» целое (дБ × 100).
- **R/W** — `rw` доступно на чтение и запись, `r` — только чтение.
- **Описание** — русское пояснение.

Для каждой строки с `rw` команда чтения и записи выглядит одинаково:

```text
get  <путь> <x> <y>
set  <путь> <x> <y> <значение>
```

### 6.1. Входные моно-каналы (InCh, CH1–CH64)

Моно-каналы CH1–CH64. `x = 0` — CH1, `x = 63` — CH64.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/InCh/Fader/Level` | 0–63 (CH1–64) | — | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень фейдера входного моно-канала CH |
| `MIXER:Current/InCh/Fader/On` | 0–63 (CH1–64) | — | 0 / 1 | rw | Включение входного моно-канала CH (ON); 0 — выкл. (mute), 1 — вкл. |
| `MIXER:Current/InCh/ToSt/Pan` | 0–63 (CH1–64) | — | −63…63 (L63…R63) | rw | Панорама входного моно-канала CH в шину STEREO |
| `MIXER:Current/InCh/ToMix/Level` | 0–63 (CH1–64) | 0–15 (MIX1–16) | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень посыла входного моно-канала CH в шину MIX (Y) |
| `MIXER:Current/InCh/ToMix/On` | 0–63 (CH1–64) | 0–15 (MIX1–16) | 0 / 1 | rw | Включение посыла входного моно-канала CH в шину MIX (Y) |
| `MIXER:Current/InCh/ToMix/Pan` | 0–63 (CH1–64) | 0–15 (MIX1–16) | −63…63 (L63…R63) | rw | Панорама посыла входного моно-канала CH в шину MIX (Y) |
| `MIXER:Current/InCh/ToMix/PrePost` | 0–63 (CH1–64) | 0–15 (MIX1–16) | 0 = Pre, 1 = Post | rw | Точка съёма посыла входного моно-канала CH в MIX (Y): 0 = Pre, 1 = Post |
| `MIXER:Current/InCh/ToMtrx/Level` | 0–63 (CH1–64) | 0–7 (MATRIX1–8) | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень посыла входного моно-канала CH в шину MATRIX (Y) |
| `MIXER:Current/InCh/ToMtrx/On` | 0–63 (CH1–64) | 0–7 (MATRIX1–8) | 0 / 1 | rw | Включение посыла входного моно-канала CH в шину MATRIX (Y) |
| `MIXER:Current/InCh/ToMtrx/Pan` | 0–63 (CH1–64) | 0–7 (MATRIX1–8) | −63…63 (L63…R63) | rw | Панорама посыла входного моно-канала CH в шину MATRIX (Y) |
| `MIXER:Current/InCh/ToMtrx/PrePost` | 0–63 (CH1–64) | 0–7 (MATRIX1–8) | 0 = Pre, 1 = Post | rw | Точка съёма посыла входного моно-канала CH в MATRIX (Y): 0 = Pre, 1 = Post |
| `MIXER:Current/InCh/DCA/Assign` | 0–63 (CH1–64) | 0–15 (DCA1–16) | 0 / 1 | rw | Принадлежность входного моно-канала CH к группе DCA (Y) |
| `MIXER:Current/InCh/Label/Name` | 0–63 (CH1–64) | — | строка, до 8 символов | rw | Имя входного моно-канала CH (до 8 символов) |
| `MIXER:Current/InCh/Label/Color` | 0–63 (CH1–64) | — | «Blue»…«Off» (прил. A) | rw | Цвет входного моно-канала CH |
| `MIXER:Current/InCh/Label/Icon` | 0–63 (CH1–64) | — | имя иконки (прил. B) | rw | Иконка входного моно-канала CH |
| `MIXER:Current/InCh/Patch` | 0–63 (CH1–64) | — | имя порта (прил. C) | r | Патч входа канала CH (только чтение): DANTE1…, OMNI1…, SLOT1 1… |
| `MIXER:Current/InCh/Port/HA/Gain` | 0–63 (CH1–64) | — | −600…6600 (−6,00…+66,00 дБ) | rw | Усиление входного усилителя (HA) входного моно-канала CH |
| `MIXER:Current/InCh/Dyna1/Threshold` | 0–63 (CH1–64) | — | −720…0 (−72,0…0,0 дБ) | rw | Порог динамики 1 (гейт/дакинг) входного моно-канала CH |
| `MIXER:Current/InCh/Dyna2/Threshold` | 0–63 (CH1–64) | — | −540…0 (−54,0…0,0 дБ) | rw | Порог динамики 2 (компрессор) входного моно-канала CH |
| `MIXER:Current/InCh/Surr/Div` | 0–63 (CH1–64) | — | 0…100 (%) | rw | Divergence surround-панорамы входного моно-канала CH (0–100 %) |

### 6.2. Стерео-входы (StInCh, ST IN 1L–8R)

Стерео-входы ST IN 1–8, каждая половина L/R — отдельный индекс `x`. `x = 0` — ST IN 1L, `x = 15` — ST IN 8R.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/StInCh/Fader/Level` | 0–15 (ST IN 1L…8R) | — | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень фейдера стерео-входа ST IN |
| `MIXER:Current/StInCh/Fader/On` | 0–15 (ST IN 1L…8R) | — | 0 / 1 | rw | Включение стерео-входа ST IN (ON); 0 — выкл. (mute), 1 — вкл. |
| `MIXER:Current/StInCh/ToSt/Pan` | 0–15 (ST IN 1L…8R) | — | −63…63 (L63…R63) | rw | Панорама стерео-входа ST IN в шину STEREO |
| `MIXER:Current/StInCh/Out/Balance` | 0–15 (ST IN 1L…8R) | — | −63…63 (L63…R63) | rw | Баланс выхода стерео-входа ST IN |
| `MIXER:Current/StInCh/ToMix/Level` | 0–15 (ST IN 1L…8R) | 0–15 (MIX1–16) | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень посыла стерео-входа ST IN в шину MIX (Y) |
| `MIXER:Current/StInCh/ToMix/On` | 0–15 (ST IN 1L…8R) | 0–15 (MIX1–16) | 0 / 1 | rw | Включение посыла стерео-входа ST IN в шину MIX (Y) |
| `MIXER:Current/StInCh/ToMix/Pan` | 0–15 (ST IN 1L…8R) | 0–15 (MIX1–16) | −63…63 (L63…R63) | rw | Панорама посыла стерео-входа ST IN в шину MIX (Y) |
| `MIXER:Current/StInCh/ToMix/PrePost` | 0–15 (ST IN 1L…8R) | 0–15 (MIX1–16) | 0 = Pre, 1 = Post | rw | Точка съёма посыла стерео-входа ST IN в MIX (Y): 0 = Pre, 1 = Post |
| `MIXER:Current/StInCh/ToMtrx/Level` | 0–15 (ST IN 1L…8R) | 0–7 (MATRIX1–8) | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень посыла стерео-входа ST IN в шину MATRIX (Y) |
| `MIXER:Current/StInCh/ToMtrx/On` | 0–15 (ST IN 1L…8R) | 0–7 (MATRIX1–8) | 0 / 1 | rw | Включение посыла стерео-входа ST IN в шину MATRIX (Y) |
| `MIXER:Current/StInCh/ToMtrx/Pan` | 0–15 (ST IN 1L…8R) | 0–7 (MATRIX1–8) | −63…63 (L63…R63) | rw | Панорама посыла стерео-входа ST IN в шину MATRIX (Y) |
| `MIXER:Current/StInCh/ToMtrx/PrePost` | 0–15 (ST IN 1L…8R) | 0–7 (MATRIX1–8) | 0 = Pre, 1 = Post | rw | Точка съёма посыла стерео-входа ST IN в MATRIX (Y): 0 = Pre, 1 = Post |
| `MIXER:Current/StInCh/DCA/Assign` | 0–15 (ST IN 1L…8R) | 0–15 (DCA1–16) | 0 / 1 | rw | Принадлежность стерео-входа ST IN к группе DCA (Y) |
| `MIXER:Current/StInCh/Label/Name` | 0–15 (ST IN 1L…8R) | — | строка, до 8 символов | rw | Имя стерео-входа ST IN (до 8 символов) |
| `MIXER:Current/StInCh/Label/Color` | 0–15 (ST IN 1L…8R) | — | «Blue»…«Off» (прил. A) | rw | Цвет стерео-входа ST IN |
| `MIXER:Current/StInCh/Label/Icon` | 0–15 (ST IN 1L…8R) | — | имя иконки (прил. B) | rw | Иконка стерео-входа ST IN |
| `MIXER:Current/StInCh/Patch` | 0–15 (ST IN 1L…8R) | — | имя порта (прил. C) | r | Патч входа стерео-канала ST IN (только чтение), например FX5 L(A) |
| `MIXER:Current/StInCh/Port/HA/Gain` | 0–15 (ST IN 1L…8R) | — | −600…6600 (−6,00…+66,00 дБ) | rw | Усиление входного усилителя (HA) стерео-входа ST IN |
| `MIXER:Current/StInCh/Dyna1/Threshold` | 0–15 (ST IN 1L…8R) | — | −720…0 (−72,0…0,0 дБ) | rw | Порог динамики 1 (гейт/дакинг) стерео-входа ST IN |
| `MIXER:Current/StInCh/Dyna2/Threshold` | 0–15 (ST IN 1L…8R) | — | −540…0 (−54,0…0,0 дБ) | rw | Порог динамики 2 (компрессор) стерео-входа ST IN |
| `MIXER:Current/StInCh/Surr/Div` | 0–15 (ST IN 1L…8R) | — | 0…100 (%) | rw | Divergence surround-панорамы стерео-входа ST IN (0–100 %) |

### 6.2.1. Стерео-входы: дублирующие адреса StIn (только чтение)

Эти адреса повторяют параметры `StInCh`, но доступны **только для чтения**. Используйте их, если нужно прочитать состояние, и `StInCh` — для записи.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/StIn/Fader/Level` | 0–15 (ST IN 1L…8R) | — | −32768…1000 (−∞…+10,00 дБ) | r | Уровень фейдера стерео-входа ST IN — только чтение |
| `MIXER:Current/StIn/Fader/On` | 0–15 (ST IN 1L…8R) | — | 0 / 1 | r | Включение стерео-входа ST IN (ON); 0 — выкл. (mute), 1 — вкл. — только чтение |
| `MIXER:Current/StIn/ToSt/Pan` | 0–15 (ST IN 1L…8R) | — | −63…63 (L63…R63) | r | Панорама стерео-входа ST IN в шину STEREO — только чтение |
| `MIXER:Current/StIn/Out/Balance` | 0–15 (ST IN 1L…8R) | — | −63…63 (L63…R63) | r | Баланс выхода стерео-входа ST IN — только чтение |
| `MIXER:Current/StIn/ToMix/Level` | 0–15 (ST IN 1L…8R) | 0–15 (MIX1–16) | −32768…1000 (−∞…+10,00 дБ) | r | Уровень посыла стерео-входа ST IN в шину MIX (Y) — только чтение |
| `MIXER:Current/StIn/ToMix/On` | 0–15 (ST IN 1L…8R) | 0–15 (MIX1–16) | 0 / 1 | r | Включение посыла стерео-входа ST IN в шину MIX (Y) — только чтение |
| `MIXER:Current/StIn/ToMtrx/Level` | 0–15 (ST IN 1L…8R) | 0–7 (MATRIX1–8) | −32768…1000 (−∞…+10,00 дБ) | r | Уровень посыла стерео-входа ST IN в шину MATRIX (Y) — только чтение |
| `MIXER:Current/StIn/ToMtrx/On` | 0–15 (ST IN 1L…8R) | 0–7 (MATRIX1–8) | 0 / 1 | r | Включение посыла стерео-входа ST IN в шину MATRIX (Y) — только чтение |
| `MIXER:Current/StIn/DCA/Assign` | 0–15 (ST IN 1L…8R) | 0–15 (DCA1–16) | 0 / 1 | r | Принадлежность стерео-входа ST IN к группе DCA (Y) — только чтение |
| `MIXER:Current/StIn/Label/Name` | 0–15 (ST IN 1L…8R) | — | строка, до 8 символов | r | Имя стерео-входа ST IN (до 8 символов) — только чтение |
| `MIXER:Current/StIn/Label/Color` | 0–15 (ST IN 1L…8R) | — | «Blue»…«Off» (прил. A) | r | Цвет стерео-входа ST IN — только чтение |
| `MIXER:Current/StIn/Patch` | 0–15 (ST IN 1L…8R) | — | имя порта (прил. C) | r | Патч входа стерео-канала ST IN (только чтение), дубль StInCh — только чтение |
| `MIXER:Current/StIn/Surr/Div` | 0–15 (ST IN 1L…8R) | — | 0…100 (%) | r | Divergence surround-панорамы стерео-входа ST IN (0–100 %) — только чтение |

### 6.3. Шины MIX (MIX1–MIX16)

Шины MIX1–MIX16. `x = 0` — MIX1.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/Mix/Fader/Level` | 0–15 (MIX1–16) | — | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень фейдера шины MIX |
| `MIXER:Current/Mix/Fader/On` | 0–15 (MIX1–16) | — | 0 / 1 | rw | Включение шины MIX (ON); 0 — выкл. (mute), 1 — вкл. |
| `MIXER:Current/Mix/ToSt/Pan` | 0–15 (MIX1–16) | — | −63…63 (L63…R63) | rw | Панорама шины MIX в шину STEREO |
| `MIXER:Current/Mix/Out/Balance` | 0–15 (MIX1–16) | — | −63…63 (L63…R63) | rw | Баланс выхода шины MIX |
| `MIXER:Current/Mix/ToMtrx/Level` | 0–15 (MIX1–16) | 0–7 (MATRIX1–8) | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень посыла шины MIX в шину MATRIX (Y) |
| `MIXER:Current/Mix/ToMtrx/On` | 0–15 (MIX1–16) | 0–7 (MATRIX1–8) | 0 / 1 | rw | Включение посыла шины MIX в шину MATRIX (Y) |
| `MIXER:Current/Mix/ToMtrx/Pan` | 0–15 (MIX1–16) | 0–7 (MATRIX1–8) | −63…63 (L63…R63) | rw | Панорама посыла шины MIX в шину MATRIX (Y) |
| `MIXER:Current/Mix/ToMtrx/PrePost` | 0–15 (MIX1–16) | 0–7 (MATRIX1–8) | 0 = Pre, 1 = Post | rw | Точка съёма посыла шины MIX в MATRIX (Y): 0 = Pre, 1 = Post |
| `MIXER:Current/Mix/DCA/Assign` | 0–15 (MIX1–16) | 0–15 (DCA1–16) | 0 / 1 | rw | Принадлежность шины MIX к группе DCA (Y) |
| `MIXER:Current/Mix/Label/Name` | 0–15 (MIX1–16) | — | строка, до 8 символов | rw | Имя шины MIX (до 8 символов) |
| `MIXER:Current/Mix/Label/Color` | 0–15 (MIX1–16) | — | «Blue»…«Off» (прил. A) | rw | Цвет шины MIX |
| `MIXER:Current/Mix/Label/Icon` | 0–15 (MIX1–16) | — | имя иконки (прил. B) | rw | Иконка шины MIX |
| `MIXER:Current/Mix/Dyna1/Threshold` | 0–15 (MIX1–16) | — | −540…0 (−54,0…0,0 дБ) | rw | Порог динамики 1 (гейт/дакинг) шины MIX |

### 6.4. Шины MATRIX (MATRIX1–MATRIX8)

Шины MATRIX1–MATRIX8. `x = 0` — MATRIX1.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/Mtrx/Fader/Level` | 0–7 (MATRIX1–8) | — | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень фейдера шины MATRIX |
| `MIXER:Current/Mtrx/Fader/On` | 0–7 (MATRIX1–8) | — | 0 / 1 | rw | Включение шины MATRIX (ON); 0 — выкл. (mute), 1 — вкл. |
| `MIXER:Current/Mtrx/Out/Balance` | 0–7 (MATRIX1–8) | — | −63…63 (L63…R63) | rw | Баланс выхода шины MATRIX |
| `MIXER:Current/Mtrx/DCA/Assign` | 0–7 (MATRIX1–8) | 0–15 (DCA1–16) | 0 / 1 | rw | Принадлежность шины MATRIX к группе DCA (Y) |
| `MIXER:Current/Mtrx/Label/Name` | 0–7 (MATRIX1–8) | — | строка, до 8 символов | rw | Имя шины MATRIX (до 8 символов) |
| `MIXER:Current/Mtrx/Label/Color` | 0–7 (MATRIX1–8) | — | «Blue»…«Off» (прил. A) | rw | Цвет шины MATRIX |
| `MIXER:Current/Mtrx/Label/Icon` | 0–7 (MATRIX1–8) | — | имя иконки (прил. B) | rw | Иконка шины MATRIX |
| `MIXER:Current/Mtrx/Dyna1/Threshold` | 0–7 (MATRIX1–8) | — | −540…0 (−54,0…0,0 дБ) | rw | Порог динамики 1 (гейт/дакинг) шины MATRIX |

### 6.5. Шины STEREO и MONO

`x = 0` — STEREO L, `x = 1` — STEREO R, `x = 2` — MONO. У `Out/Balance` доступны только L/R (`x = 0…1`).

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/St/Fader/Level` | 0–2 (ST L, ST R, MONO) | — | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень фейдера шины STEREO/MONO |
| `MIXER:Current/St/Fader/On` | 0–2 (ST L, ST R, MONO) | — | 0 / 1 | rw | Включение шины STEREO/MONO (ON); 0 — выкл. (mute), 1 — вкл. |
| `MIXER:Current/St/Out/Balance` | 0–1 (ST L, ST R) | — | −63…63 (L63…R63) | rw | Баланс выхода шины STEREO/MONO |
| `MIXER:Current/St/ToMtrx/Level` | 0–2 (ST L, ST R, MONO) | 0–7 (MATRIX1–8) | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень посыла шины STEREO/MONO в шину MATRIX (Y) |
| `MIXER:Current/St/ToMtrx/On` | 0–2 (ST L, ST R, MONO) | 0–7 (MATRIX1–8) | 0 / 1 | rw | Включение посыла шины STEREO/MONO в шину MATRIX (Y) |
| `MIXER:Current/St/ToMtrx/Pan` | 0–2 (ST L, ST R, MONO) | 0–7 (MATRIX1–8) | −63…63 (L63…R63) | rw | Панорама посыла шины STEREO/MONO в шину MATRIX (Y) |
| `MIXER:Current/St/ToMtrx/PrePost` | 0–2 (ST L, ST R, MONO) | 0–7 (MATRIX1–8) | 0 = Pre, 1 = Post | rw | Точка съёма посыла шины STEREO/MONO в MATRIX (Y): 0 = Pre, 1 = Post |
| `MIXER:Current/St/DCA/Assign` | 0–2 (ST L, ST R, MONO) | 0–15 (DCA1–16) | 0 / 1 | rw | Принадлежность шины STEREO/MONO к группе DCA (Y) |
| `MIXER:Current/St/Label/Name` | 0–2 (ST L, ST R, MONO) | — | строка, до 8 символов | rw | Имя шины STEREO/MONO (до 8 символов) |
| `MIXER:Current/St/Label/Color` | 0–2 (ST L, ST R, MONO) | — | «Blue»…«Off» (прил. A) | rw | Цвет шины STEREO/MONO |
| `MIXER:Current/St/Label/Icon` | 0–2 (ST L, ST R, MONO) | — | имя иконки (прил. B) | rw | Иконка шины STEREO/MONO |
| `MIXER:Current/St/Dyna1/Threshold` | 0–2 (ST L, ST R, MONO) | — | −540…0 (−54,0…0,0 дБ) | rw | Порог динамики 1 (гейт/дакинг) шины STEREO/MONO |

### 6.6. Группы DCA (DCA1–DCA16)

Группы DCA1–DCA16. `x = 0` — DCA1.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/DCA/Fader/Level` | 0–15 (DCA1–16) | — | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень фейдера группы DCA |
| `MIXER:Current/DCA/Fader/On` | 0–15 (DCA1–16) | — | 0 / 1 | rw | Включение группы DCA (ON); 0 — выкл. (mute), 1 — вкл. |
| `MIXER:Current/DCA/Label/Name` | 0–15 (DCA1–16) | — | строка, до 8 символов | rw | Имя группы DCA (до 8 символов) |
| `MIXER:Current/DCA/Label/Color` | 0–15 (DCA1–16) | — | «Blue»…«Off» (прил. A) | rw | Цвет группы DCA |

### 6.7. Mute-группы (MUTE1–MUTE8)

Mute-группы MUTE1–MUTE8. `x = 0` — MUTE1.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/MuteMaster/Label/Name` | 0–7 (MUTE1–8) | — | строка, до 8 символов | rw | Имя mute-группы (до 8 символов) |
| `MIXER:Current/MuteMaster/On` | 0–7 (MUTE1–8) | — | 0 / 1 | rw | Включение mute-группы (мастер-мьют группы) |

### 6.8. Монитор (MONITOR)

Мониторный раздел. Все параметры имеют `x = 0`, `y = 0`.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/Monitor/Fader/Level` | 0 | — | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень монитора (MONITOR LEVEL) |
| `MIXER:Current/Monitor/DimmerOn` | 0 | — | 0 / 1 | rw | Dimmer: временное приглушение монитора |
| `MIXER:Current/Monitor/On` | 0 | — | 0 / 1 | rw | Включение монитора (MONITOR ON) |
| `MIXER:Current/Monitor/CueInterruption` | 0 | — | 0 / 1 | rw | Прерывание монитора сигналом CUE (CUE INTERRUPTION) |

### 6.9. CUE

CUE. Для канальных CUE `x` — номер канала/шины, `y = 0`.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/Cue/DCA/On` | 0-15 | — | 0 / 1 | rw | Включение CUE на группе DCA (X) |
| `MIXER:Current/Cue/InCh/On` | 0-63 (CH1-64) | — | 0 / 1 | rw | Включение CUE на входном канале CH (X) |
| `MIXER:Current/Cue/Mix/On` | 0-15 (MIX1-16) | — | 0 / 1 | rw | Включение CUE на шине MIX (X) |
| `MIXER:Current/Cue/Mtrx/On` | 0-7 (MATRIX1-8) | — | 0 / 1 | rw | Включение CUE на шине MATRIX (X) |
| `MIXER:Current/Cue/St/On` | 0-2 (ST L, ST R, MONO) | — | 0 / 1 | rw | Включение CUE на шине STEREO/MONO (X) |
| `MIXER:Current/Cue/StIn/On` | 0-15 (ST IN 1L-8R) | — | 0 / 1 | r | Включение CUE на стерео-входе ST IN (X, половина) |
| `MIXER:Current/Cue/StInCh/On` | 0-15 (ST IN 1L-8R) | — | 0 / 1 | rw | Включение CUE на стерео-входе ST IN (X, половина) |
| `MIXER:Current/Cue/Output` | 0 | — | 0 / 1 | rw | Включение выхода CUE (CUE OUTPUT) |
| `MIXER:Current/Cue/CueMode` | 0 | — | «Mix Cue» / «Last Cue» | rw | Режим CUE: «Mix Cue» (смешивать) или «Last Cue» (только последний) |
| `MIXER:Current/Cue/Surr/CueMode` | 0 | — | «Mix Cue» / «Last Cue» | rw | Режим CUE для surround-мониторинга |
| `MIXER:Current/Cue/FaderCueRelease` | 0 | — | 0 / 1 | rw | Снятие CUE при движении фейдера (FADER CUE RELEASE) |
| `MIXER:Current/Cue/OutputLevel` | 0 | — | −32768…1000 (−∞…+10,00 дБ) | rw | Уровень выхода CUE (CUE LEVEL) |
| `MIXER:Current/Cue/ActiveCue` | 0 | — | строка (только чтение) | r | Текущая активная группа CUE (только чтение) |

### 6.10. Патчи входов и выходов (PATCH)

Входные патчи доступны только для чтения; выходные — для чтения и записи. Список допустимых строк — в приложении C.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/DanteOutPort/Patch` | 0–63 (DANTE OUT1–64) | — | имя порта (прил. C) | r | Источник сигнала для выхода Dante (до 64 каналов) |
| `MIXER:Current/DigitalOutPort/Patch` | 0–1 (L/R) | — | имя порта (прил. C) | r | Источник сигнала для DIGITAL OUT (AES/EBU), L/R |
| `MIXER:Current/OmniOutPort/Patch` | 0–15 (OMNI OUT1–16) | — | имя порта (прил. C) | r | Источник сигнала для аналогового выхода OMNI OUT (QL5: 16 выходов) |
| `MIXER:Current/Recorder/Patch` | 0 | 0–1 (дорожка 1–2) | имя порта (прил. C) | r | Источник сигнала для USB-рекордера (2 дорожки) |
| `MIXER:Current/SlotOut1Port/Patch` | 0 | 0–15 (выход 1–16) | имя порта (прил. C) | r | Источник сигнала для выходов слота MY1 (16 каналов) |
| `MIXER:Current/SlotOut2Port/Patch` | 0 | 0–15 (выход 1–16) | имя порта (прил. C) | r | Источник сигнала для выходов слота MY2 (16 каналов) |

### 6.11. Банки фейдеров QL (QL FADER BANK)

Пользовательские банки фейдеров QL5. `x` — банк A–D, `y` — ячейка банка (0–31: 16 фейдеров QL5 по два канала).

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `QL:Current/CustomFaderBank/SourceCh` | 0–3 (банк A–D) | 0–31 (ячейка банка) | имя канала (прил. D) | rw | Назначение канала на фейдер пользовательского банка (X = банк A–D, Y = ячейка 0–31; на QL5 16 фейдеров по 2 канала) |
| `QL:Current/CustomFaderBank/Master/SourceCh` | 0–3 (банк A–D) | 0–1 (MASTER 1–2) | имя канала (прил. D) | rw | Назначение канала на мастер-фейдер пользовательского банка (X = банк A–D, Y = 1–2) |
| `QL:Current/FaderBank/Select` | 0 | — | 0 / 1 | rw | Переключение между обычными и пользовательскими банками фейдеров |
| `QL:Current/FaderBank/Bank/Recall` | 0 | 0–2 (банк 1–3) | 0…8 | rw | Выбор банка фейдеров (Y = секция, значение = номер банка 0–8) |
| `QL:Current/FaderBank/Bank/Toggle` | 0 | — | 0…8 | rw | Переход к следующему банку фейдеров |

### 6.12. Сцены (SCENE)

Сцены. Для recall/store используйте не `set`, а команды `ssrecall_ex` / `ssupdate_ex` (см. раздел 6.12.1).

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Lib/Scene/Recall` | 0 | — | 0…300 (номер сцены) | w | Вспомнить сцену (ssrecall_ex) |
| `MIXER:Lib/Scene/Store` | 0 | — | 0…300 (номер сцены) | w | Сохранить сцену (ssupdate_ex) |
| `MIXER:Lib/Scene/RecallInc` | 0 | — | 0…300 (номер сцены) | w | Следующая сцена (event … RecallInc) |
| `MIXER:Lib/Scene/RecallDec` | 0 | — | 0…300 (номер сцены) | w | Предыдущая сцена (event … RecallDec) |

#### 6.12.1. Команды сцен

| Команда | Ответ | Описание |
|---|---|---|
| `ssrecall_ex MIXER:Lib/Scene 0` | `OK ssrecall_ex MIXER:Lib/Scene 0` | вспомнить сцену #000 |
| `ssrecall_ex MIXER:Lib/Scene 12` | `OK ssrecall_ex MIXER:Lib/Scene 12` | вспомнить сцену #012 |
| `sscurrent_ex MIXER:Lib/Scene` | `OK sscurrent_ex MIXER:Lib/Scene 12` | текущая сцена |
| `ssupdate_ex MIXER:Lib/Scene 12` | `OK ssupdate_ex MIXER:Lib/Scene 12` | сохранить в сцену #012 |
| `ssinfo_ex MIXER:Lib/Scene 12` | `OK ssinfo_ex … "Name" "Comment" "Type"` | информация о сцене |
| `event MIXER:Lib/Scene/RecallInc` | `OK event …` | следующая сцена |
| `event MIXER:Lib/Scene/RecallDec` | `OK event …` | предыдущая сцена |

Диапазон номеров — `0…300` (`#000… #300`). Консоль также рассылает `NOTIFY ssrecall_ex MIXER:Lib/Scene <n>` при смене сцены любым источником.

> **Важно:** `ssrecall_ex` не принимает время фейда. Время берётся из настроек сцены (FADE TIME), заданных на консоли. В RCP нет команд изменения fade time, recall safe и focus recall.

### 6.13. Метры (METER)

Метры. Значения приходят в потоке `mtr` после `mtrstart`.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/Meter/Mix/PostOn` | 0–15 | — | 0…127 | r | Метр уровня MIX после ON (X = MIX1…MIX16) |
| `MIXER:Current/Meter/Mtrx/PostOn` | 0–7 | — | 0…127 | r | Метр уровня MATRIX после ON (X = MATRIX1…MATRIX8) |

#### 6.13.1. Запуск потока метров

1. Запросите таблицу метров: `mtrinfo` (ответ — строки `OK mtrinfo …`).
2. Запустите поток: `mtrstart <адрес> <интервал_мс>`. По данным клиентов Companion для CL/QL используется адрес без сегмента `/Meter`, например `mtrstart MIXER:Current/Mix/PostOn 100`.
3. Консоль присылает строки `NOTIFY mtr …` или `mtr …` с кодами уровней; поток останавливается командой `mtrstop`.

> Синтаксис `mtrstart` у CL/QL менее документирован, чем остальные команды. Если ваша прошивка отвечает `ERROR`, запросите `mtrinfo` и проверьте точный адрес/формат в ответе. Для индикации уровней в автоматике часто проще периодически читать `get` нужных параметров, чем держать поток метров.

### 6.14. Связь выходных каналов (OUTPUT CH LINK)

Служебный read-only параметр связи выходных каналов.

| Путь | X | Y | Значения | R/W | Описание |
|---|---|---|---|---|---|
| `MIXER:Current/OutputChLink/Mix/Assign` | 0–15 | — | 0…17 (только чтение) | r | Принадлежность шины MIX к группе связи выходных каналов (только чтение, 0–17) |

---

## 7. Типовые сценарии

### 7.1. Установить уровень и включить канал

```text
# CH1 = -6.00 dB, ON
set MIXER:Current/InCh/Fader/Level 0 0 -600
set MIXER:Current/InCh/Fader/On 0 0 1

# CH1 mute
set MIXER:Current/InCh/Fader/On 0 0 0
```

### 7.2. Посыл CH1 в MIX1

```text
set MIXER:Current/InCh/ToMix/Level 0 0 -1000   # -10 dB
set MIXER:Current/InCh/ToMix/On 0 0 1
set MIXER:Current/InCh/ToMix/Pan 0 0 0         # center
set MIXER:Current/InCh/ToMix/PrePost 0 0 1     # post-fader
```

### 7.3. Панорама в STEREO

```text
set MIXER:Current/InCh/ToSt/Pan 0 0 -30   # L30
set MIXER:Current/InCh/ToSt/Pan 1 0 30    # CH2 -> R30
```

### 7.4. Назначить канал в DCA

```text
# CH1 -> DCA1 (y = 0)
set MIXER:Current/InCh/DCA/Assign 0 0 1

# CH1 -> DCA2 (y = 1)
set MIXER:Current/InCh/DCA/Assign 0 1 1
```

### 7.5. Имя, цвет и иконка

```text
set MIXER:Current/InCh/Label/Name 0 0 "Kick"
set MIXER:Current/InCh/Label/Color 0 0 "Red"
set MIXER:Current/InCh/Label/Icon 0 0 "Kick"
```

### 7.6. HA Gain

```text
# +10 dB
set MIXER:Current/InCh/Port/HA/Gain 0 0 1000

# -6 dB
set MIXER:Current/InCh/Port/HA/Gain 0 0 -600
```

### 7.7. Порог динамики

```text
# Gate threshold CH1 = -26.0 dB
set MIXER:Current/InCh/Dyna1/Threshold 0 0 -260

# Compressor threshold CH1 = -8.0 dB
set MIXER:Current/InCh/Dyna2/Threshold 0 0 -80
```

### 7.8. Сцена

```text
ssrecall_ex MIXER:Lib/Scene 12
sscurrent_ex MIXER:Lib/Scene
event MIXER:Lib/Scene/RecallInc
```

### 7.9. CUE

```text
set MIXER:Current/Cue/InCh/On 0 0 1      # CUE on CH1
set MIXER:Current/Cue/Output 0 0 1       # CUE OUT on
set MIXER:Current/Cue/CueMode 0 0 "Mix Cue"
set MIXER:Current/Cue/OutputLevel 0 0 -1000
```

### 7.10. Монитор

```text
set MIXER:Current/Monitor/On 0 0 1
set MIXER:Current/Monitor/DimmerOn 0 0 1
set MIXER:Current/Monitor/Fader/Level 0 0 -1200
```

### 7.11. Выходной патч

```text
# DANTE OUT1 <- MIX1
set MIXER:Current/DanteOutPort/Patch 0 0 "MIX1"

# OMNI OUT1 <- ST L
set MIXER:Current/OmniOutPort/Patch 0 0 "ST L"
```

### 7.12. Пользовательский банк фейдеров

```text
# Банк A, фейдер 1 <- CH1
set QL:Current/CustomFaderBank/SourceCh 0 0 "CH1"

# Банк A, фейдер 2 <- MIX1
set QL:Current/CustomFaderBank/SourceCh 0 1 "MIX1"
```

### 7.13. Шпаргалка: частые команды

`x` - индекс канала/шины с нуля (CH1 = 0, MIX1 = 0), `y` - индекс посыла/группы. Уровни - в дБ x100.

| Задача | Команда |
|---|---|
| Уровень CH1 -6 дБ | `set MIXER:Current/InCh/Fader/Level 0 0 -600` |
| Включить/замьютить CH1 | `set MIXER:Current/InCh/Fader/On 0 0 1` (0 - mute) |
| Панорама CH1 в STEREO | `set MIXER:Current/InCh/ToSt/Pan 0 0 -30` (L30) |
| Посыл CH1 в MIX1 -10 дБ | `set MIXER:Current/InCh/ToMix/Level 0 0 -1000` |
| Включить посыл CH1 в MIX1 | `set MIXER:Current/InCh/ToMix/On 0 0 1` |
| Посыл POST | `set MIXER:Current/InCh/ToMix/PrePost 0 0 1` (0 = Pre) |
| CH1 в DCA1 | `set MIXER:Current/InCh/DCA/Assign 0 0 1` |
| Имя/цвет/иконка CH1 | `set MIXER:Current/InCh/Label/Name 0 0 "Kick"` и т. д. |
| HA Gain CH1 +10 дБ | `set MIXER:Current/InCh/Port/HA/Gain 0 0 1000` |
| Порог гейта CH1 | `set MIXER:Current/InCh/Dyna1/Threshold 0 0 -260` |
| CUE на CH1 | `set MIXER:Current/Cue/InCh/On 0 0 1` |
| Уровень CUE | `set MIXER:Current/Cue/OutputLevel 0 0 -1000` |
| Монитор вкл. | `set MIXER:Current/Monitor/On 0 0 1` |
| Сцена 12 | `ssrecall_ex MIXER:Lib/Scene 12` |
| Сохранить сцену 12 | `ssupdate_ex MIXER:Lib/Scene 12` |
| Следующая сцена | `event MIXER:Lib/Scene/RecallInc` |
| Выход Dante 1 ← MIX1 | `set MIXER:Current/DanteOutPort/Patch 0 0 "MIX1"` |
| Банк A, фейдер 1 ← CH1 | `set QL:Current/CustomFaderBank/SourceCh 0 0 "CH1"` |

---

## 8. Чего RCP не умеет

В таблице ниже — функции, которые **есть у QL5**, но отсутствуют в RCP-реестре CL/QL. Для них используйте панель консоли, QL Editor (TCP 50000, Yamaha SysEx) или MIDI.

| Функция | Где настраивается |
|---|---|
| PEQ (4 полосы), HPF, ATT, Digital Gain | панель / QL Editor |
| Insert, Insert Patch, Direct Out | панель / QL Editor |
| Input Delay, Output Port Delay | панель / QL Editor |
| Тип динамики (Gate/Comp/Ducking/De-esser), все параметры кроме Threshold | панель / QL Editor |
| Surround-панорама (L/R, FR, LFE, Ls/Rs), кроме Divergence | панель / QL Editor |
| Pan Mode (Center Nominal / LR Nominal), Role канала, Bus Type, Pan Link | панель / QL Editor |
| Monitor Source, Downmix, Monitor Delay, Phones Level Link | панель / QL Editor |
| Cue Point (PFL/AFL/Pre Pan/Post Pan), DCA Unity | панель / QL Editor |
| Scene Fade Time, Recall Safe, Focus Recall, имя/комментарий сцены (запись) | панель / QL Editor |
| GEQ, Flex15GEQ, эффекты, Premium Rack | панель / QL Editor |
| User Defined Keys/Knobs, Custom Fader Bank (полное назначение) | панель / QL Editor |
| Oscillator, Talkback, Monitor Mix (персональные миксы) | панель / приложение MonitorMix |
| Dante-патч на уровне устройства, Word Clock, HA Remote Assign | панель / Dante Controller |
| Mute Group Dimmer Level, Mute Safe | панель / QL Editor |
| Channel Link (настройка), Channel Copy/Move | панель / QL Editor |

> Для глубокого управления по протоколу редактора (порт 50000) используется другой формат: SysEx `F0 43 … 3E 19 … F7`. Он несовместим с текстовым RCP и требует отдельной реализации. В рамках этого справочника он не рассматривается.

---

## A. Цвета каналов

Значение `Label/Color` — строка (не число). Допустимые значения для CL/QL:

| Значение | Комментарий |
|---|---|
| `"Blue"` | синий |
| `"Orange"` | оранжевый |
| `"Yellow"` | жёлтый |
| `"Purple"` | фиолетовый |
| `"Cyan"` | голубой |
| `"Magenta"` | пурпурный |
| `"Red"` | красный |
| `"Green"` | зелёный |
| `"Off"` | выключен |

Пример: `set MIXER:Current/InCh/Label/Color 0 0 "Red"`.

## B. Иконки каналов

Значение `Label/Icon` — строка. Допустимые значения (40):

| Иконки |
|---|
| `Kick` · `Snare` · `Hi-Hat` · `FloorTom` |
| `Drumkit` · `Perc.` · `A.Bass` · `E.Bass` |
| `BassAmp` · `A.Guitar` · `E.Guitar` · `GuitarAmp` |
| `Trumpet` · `Trombone` · `Saxophone` · `Strings` |
| `Piano` · `Organ` · `Keyboard` · `Male` |
| `Female` · `Choir` · `DynamicMic` · `CondenserMic` |
| `WirelessMic` · `SpeechMic` · `Speaker` · `Wedge` |
| `In-Ear` · `Effect` · `Processor` · `Media1` |
| `Media2` · `Video` · `Mixer` · `PC` |
| `Audience` · `Star1` · `Star2` · `Blank` |

Пример: `set MIXER:Current/InCh/Label/Icon 0 0 "CondenserMic"`.

## C. Патчи и порты

Значения патчей — строки. Точный список зависит от установленных карт и устройства Dante; ниже — основные категории для QL5.

### C.1. Входные источники (`InCh/Patch`, `StInCh/Patch`, только чтение)

| Категория | Примеры строк |
|---|---|
| Dante | `DANTE1` … `DANTE64` |
| Аналоговые входы | `OMNI1` … `OMNI16` |
| Слот MY1 | `SLOT1 1` … `SLOT1 16` |
| Слот MY2 | `SLOT2 1` … `SLOT2 16` |
| Выходы эффектов (для ST IN) | `FX1 L(A)`, `FX1 R(B)`, …, `FX8 R(B)` |

Пример ответа: `OK get MIXER:Current/StInCh/Patch 0 0 "FX5 L(A)"`.

### C.2. Выходные источники (`DanteOutPort/Patch`, `OmniOutPort/Patch`, `SlotOut*/Patch`)

| Категория | Примеры строк |
|---|---|
| Шины | `MIX1` … `MIX16`, `MTRX1` … `MTRX8` |
| Стерео/моно | `ST L`, `ST R`, `MONO(C)` |
| Монитор/CUE | `MONI L`, `MONI R`, `MONI C`, `CUE L`, `CUE R` |
| Прямые выходы каналов | `DIR CH1` … `DIR CH64` |
| Выходы после insert | `INS CH1` … `INS CH64`, `INS1 MIX1` … |
| Surround-монитор | `S MON L`, `S MON R`, `S MON C`, `S MON LFE`, `S MON Ls`, `S MON Rs` |
| Matrix-монитор | `M MTX L`, `M MTX R`, `M MTX C`, `M MTX LFE`, `M MTX Ls`, `M MTX Rs` |
| Cascade | `CAS MIX1` … `CAS MIX16`, `CAS MTRX1` … `CAS MTRX8`, `CAS ST L`, `CAS ST R`, `CAS MONO(C)`, `CAS CUE L`, `CAS CUE R` |
| Нет сигнала | `NONE` |

> Для QL5 используйте `MIX1…MIX16` и `MTRX1…MTRX8`; строки `MIX17…MIX24` относятся к CL5. Слот `SlotOut3` у QL5 отсутствует.

## D. Значения для банков фейдеров

Параметры `QL:Current/CustomFaderBank/.../SourceCh` принимают строку — имя источника. Основные значения:

| Категория | Значения |
|---|---|
| Нет назначения | `NO ASSIGN` |
| Входные каналы | `CH1` … `CH64` (QL5) |
| Стерео-входы (половины) | `ST IN 1L` … `ST IN 8R` |
| Стерео-входы (целиком) | `ST IN 1` … `ST IN 8` |
| Шины MIX | `MIX1` … `MIX16` |
| Шины MATRIX | `MTRX1` … `MTRX8` |
| Стерео/моно | `ST L`, `ST R`, `MONO`, `ST`, `MONI`, `CUE` |
| DCA | `DCA1` … `DCA16` |
| Служебные | `SEL CH`, `SEND MASTER` |

Пример: `set QL:Current/CustomFaderBank/SourceCh 0 0 "CH1"` — банк A, фейдер 1.

---

## E. Источники и ограничения

### E.1. Источники

1. **Yamaha QL5/QL1 Reference Manual** (русское издание, `ql5_1_ru_rm_b0.pdf`) — структура каналов, названия функций, терминология.
2. **Yamaha «List of available commands»** (в составе Python Script Template V1.00) — официальный минимальный список команд `ssrecall_ex`, `set …/Fader/Level`, `set …/Fader/On`, `set …/ToSt/Pan`.
3. **Реестр параметров CL/QL** — ответ консоли на `prminfo` (267 записей, индексы 0–266), опубликованный в схеме модуля Companion `companion-module-yamaha-rcp` (файл `CLQL Parameters-1.txt`).
4. **Yamaha MTX/MRX/XMV RCP Specifications V4.0.0** — общие принципы RCP: LF-терминация, `OK`/`OKm`/`NOTIFY`/`ERROR`, коды ошибок, keepalive, формат `devinfo`.
5. **Наблюдения сообщества** (Remora, 2026; обсуждения QLab/Companion) — порт 49280, поведение `devstatus runmode`, отсутствие параметра выбранного канала, ответы QL на несуществующие каналы.

### E.2. Ограничения и предупреждения

- Это **не официальный** документ Yamaha. Полный RCP Data List для CL/QL Yamaha публично не выкладывает; таблица восстановлена из `prminfo` и может отличаться на другой прошивке.
- Проверяйте команды на конкретной консоли. Особенно это касается `mtrstart`, `scpmode`, `ssinfo_ex` и строковых значений (`CueMode`, патчи, иконки).
- Не отправляйте `set` в read-only адреса: получите `ERROR … ReadOnly`.
- Соблюдайте диапазоны: QL5 — 64 моно-канала, 16 MIX, 8 MATRIX, 16 DCA, 8 mute, 8 стерео-входов (16 половин).
- RCP не аутентифицирован. Изолируйте сеть управления от общей сети и интернета.
- При интенсивной автоматизации (много `set` подряд) делайте паузу 5–20 мс между командами и читайте ответы, чтобы не переполнить буфер консоли.

### E.3. Версия

| Версия | Дата | Изменения |
|---|---|---|
| 1.0 | 2026-12-04 | Первая редакция: 128 адресов QL5, категории, примеры, приложения |

---

*Документ подготовлен для работы с Yamaha QL5 по протоколу RCP. Проверяйте критичные команды на репетиции, а не на концерте.*