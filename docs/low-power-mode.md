---
type: research
title: EC2x&EG2x&EG9x&EM05 Series Low Power Mode Application Note v1.1
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, power, sleep, uart, usb, dtr, ri, ap-ready, urc]
source: quectel_ec2xeg2xeg9xem05_series_low_power_mode_application_note_v1-1.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG2x&EG9x&EM05 Low Power Mode Application Note

Руководство по реализации режима энергосбережения (sleep mode) на модулях Quectel EC2x/EG2x/EG9x/EM05. Описывает аппаратные пины управления сном, механизм URC, пять сценариев энергосбережения и программный механизм сна.

---

## 1. Аппаратные пины управления сном

Три ключевых GPIO пина для управления режимом сна:

| Пин | Направление | Pull-up/down | Описание |
|-----|-------------|--------------|----------|
| DTR | DI (вход) | Внутренний pull-up | Управление разрешением сна через UART |
| RI | DO (выход) | — | Сигнал пробуждения хоста при URC |
| AP_READY | DI (вход) | Конфигурируемый | Индикация состояния сна хоста |

### DTR (Data Terminal Ready)
- **HIGH** → модуль может войти в режим сна (если `AT+QSCLK=1`)
- **LOW** → модуль НЕ входит в режим сна; потянуть LOW = разбудить модуль
- Используется в UART-based power saving

### RI (Ring Indicator)
- Генерирует импульс LOW длительностью **120 мс** (по умолчанию) при получении URC
- Конфигурация длительности: `AT+QCFG="urc/ri/ring"`
- Используется для пробуждения хоста при наличии URC

### AP_READY
- Хост устанавливает AP_READY в активный уровень = "я активен, можно слать данные"
- Хост устанавливает AP_READY в неактивный уровень = "я сплю, кешируй URCи"
- Модуль кэширует до **15 URC** пока AP_READY неактивен
- Конфигурация: `AT+QCFG="apready",<enable>[,<level>[,<interval>]]`

---

## 2. Ключевые AT-команды

### AT+QSCLK — Включение режима сна

```
AT+QSCLK=<n>
```

| `<n>` | Описание |
|-------|----------|
| 0 | Режим сна отключён |
| 1 | Режим сна включён (управляется DTR или программно) |

**Пример:**
```
AT+QSCLK=1
OK
```

---

### AT+QURCCFG — Настройка порта URC

```
AT+QURCCFG="urcport",<urc_port>
```

| `<urc_port>` | Описание |
|-------------|----------|
| `"uart1"` | URC выводится через UART1 |
| `"usbat"` | URC выводится через USB AT-порт (по умолчанию) |

**Пример:**
```
AT+QURCCFG="urcport","uart1"
OK
```

---

### AT+QCFG="apready" — Настройка AP_READY

```
AT+QCFG="apready"[,<enable>[,<level>[,<interval>]]]
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `<enable>` | Integer | 0=отключить, 1=включить |
| `<level>` | Integer | 0=активный LOW, 1=активный HIGH |
| `<interval>` | Integer | Интервал опроса, мс |

**Пример включения с активным HIGH:**
```
AT+QCFG="apready",1,1,1000
OK
```

---

### AT+QCFG="risignaltype" — Тип сигнала RI

```
AT+QCFG="risignaltype","physical"
```

Устанавливает RI в режим физического сигнала (всегда генерирует импульс при URC, независимо от порта URC).

---

### AT+QINDCFG — Управление отдельными URC

```
AT+QINDCFG="<urc_type>",<enable>
```

| `<urc_type>` | AT-команда регистрации | Описание |
|-------------|----------------------|----------|
| `"csq"` | — | Изменение уровня сигнала |
| `"ring"` | — | Входящий вызов |
| `"smsincoming"` | — | Входящее SMS |
| Регистрация сети | `AT+CREG=1/2/0` | CREG URC |
| GPRS | `AT+CGREG=1/2/0` | CGREG URC |

**Пример отключения URC уровня сигнала:**
```
AT+QINDCFG="csq",0
OK
```

**Пример включения URC входящих SMS:**
```
AT+QINDCFG="smsincoming",1
OK
```

---

## 3. Сценарии энергосбережения

### Сценарий 1: Power Saving на основе UART (DTR)

**Требования:**
- Хост подключён к модулю через UART
- Хост управляет DTR и может быть разбужен через RI

**Аппаратная схема:**
```
Module          Host
DTR   <----  GPIO (управление)
RI    ---->  EINT (пробуждение)
GND  ------  GND
```

**Инициализация (порядок команд):**
```
AT+QSCLK=1                          // Включить sleep mode
AT+QURCCFG="urcport","uart1"        // URC через UART1
AT+QCFG="apready",1,1,1000         // Включить AP_READY
AT+QINDCFG="csq",0                  // Отключить ненужные URC
AT+QINDCFG="ring",1                 // Включить URC входящих вызовов
AT+QINDCFG="smsincoming",1         // Включить URC входящих SMS
AT+QCFG="risignaltype","physical"   // RI = физический сигнал
```

**Работа:**
1. Хост входит в сон: поднимает DTR HIGH, устанавливает AP_READY=inactive
2. Модуль входит в sleep (DRX режим)
3. При URC: RI генерирует LOW-импульс 120 мс → хост просыпается
4. Хост устанавливает AP_READY=active → модуль отправляет URC
5. Хост опускает DTR LOW → быстро будит модуль для обмена

---

### Сценарий 2: USB Remote Wakeup

**Требования:**
- Хост подключён через USB
- USB-контроллер хоста поддерживает remote wakeup
- Хост может войти в sleep при активном USB

**Инициализация:**
```
AT+QSCLK=1                          // Включить sleep mode
AT+QURCCFG="urcport","usbat"        // URC через USB AT-порт
AT+QCFG="apready",1,1,1000         // Включить AP_READY
AT+QINDCFG="csq",0                  // Настроить нужные URC
```

**Работа:**
1. Хост уходит в сон: USB переходит в suspend
2. Хост должен включить "remote wakeup" через `SET_FEATURE` USB запрос
3. При URC: модуль посылает remote wakeup сигнал (длительность > 3 мс)
4. Хост resumает USB, устанавливает AP_READY=active
5. Модуль отправляет URC

**Важно:** USB-контроллер должен поддерживать remote wakeup. Хост должен послать SOF-пакет в течение 3 с после resume, иначе модуль снова войдёт в suspend.

---

### Сценарий 3: USB_VBUS Disconnection + RI

**Требования:**
- Хост отключает USB_VBUS при входе в сон
- RI используется для пробуждения хоста

**Аппаратная схема:**
```
Module          Host
USB_VBUS <---- VDD (управляемое питание)
USB_DP   <---> USB_DP
USB_DM   <---> USB_DM
AP_READY <---- GPIO
RI       ----> EINT
GND      ----- GND
```

**Инициализация:**
```
AT+QSCLK=1
AT+QURCCFG="urcport","usbat"
AT+QCFG="apready",1,1,1000
AT+QINDCFG="csq",0
AT+QCFG="risignaltype","physical"   // RI активен на UART1 при URC
```

**Работа при входе хоста в сон:**
1. Хост останавливает передачу данных и закрывает USB-порт
2. Хост отключает USB_VBUS, устанавливает AP_READY=inactive
3. Модуль обнаруживает отсутствие USB, входит в sleep

**Работа при пробуждении модулем:**
1. Модуль получил URC → RI генерирует LOW-импульс 120 мс
2. Хост просыпается → подключает USB_VBUS → устанавливает AP_READY=active
3. Модуль отправляет URC через USB

> **ВНИМАНИЕ:** При отключении USB_VBUS USB-порт на хосте исчезает. Приложение должно закрыть порт до отключения питания.

---

### Сценарий 4: USB Suspend/Resume + RI

**Требования:**
- Хост поддерживает USB suspend/resume, но НЕ поддерживает remote wakeup
- RI пин используется для пробуждения хоста

**Аппаратная схема:**
```
Module          Host
USB_VBUS <---- VDD
USB_DP   <---> USB_DP
USB_DM   <---> USB_DM
AP_READY <---- GPIO
RI       ----> EINT
GND      ----- GND
```

**Инициализация:**
```
AT+QSCLK=1
AT+QURCCFG="urcport","usbat"
AT+QCFG="apready",1,1,1000
AT+QINDCFG=...                      // настроить нужные URC
AT+QCFG="risignaltype","physical"
```

**Работа при входе хоста в сон:**
1. Хост устанавливает AP_READY=inactive, suspends USB
2. USB на модуле переходит в suspend → модуль входит в sleep

**Работа при пробуждении:**
- Хост просыпается активно: резюмирует USB, устанавливает AP_READY=active
- Модуль будит хоста: RI генерирует импульс → хост просыпается, резюмирует USB, устанавливает AP_READY=active

---

### Сценарий 5: Power Saving в несон-режиме

Когда модуль работает (не спит), хост может снизить потребление:

1. **Использовать только один интерфейс:** если используется USB, поднять DTR и отправить `AT+QSCLK=1` — UART1 будет отключён, снизив потребление
2. **Снизить скорость передачи данных:** чем медленнее передача, тем меньше ток

---

## 4. Программный механизм сна

### Механизм голосования (Sleep Process)

Модуль содержит низкоприоритетную "sleep mission". Все сервисные задачи (RF, USB, UART и др.) и переменные управления сном **голосуют** за или против перехода в sleep.

```
Все сервисы → Голосование (vote) → sleep mission → "согласны все?" → Да → Модуль спит (DRX)
                                                                    → Нет → Продолжает работу
```

Когда модуль спит, он работает в **DRX режиме** (Discontinuous Reception).

### USB Sleep Mechanism

- При нормальной работе: root hub периодически посылает SOF-пакет (1 мс для Full Speed, 125 мкс для High Speed)
- USB голосует ПРОТИВ сна, пока активен
- При USB Suspend: hub перестаёт посылать SOF → USB на модуле входит в suspend → голосует ЗА сон

### USB Remote Wakeup (детали)

Ключевые требования:
- USB-контроллер хоста должен поддерживать remote wakeup
- Хост должен включить remote wakeup через `SET_FEATURE` перед сном и отключить через `CLEAR_FEATURE`
- При remote wakeup сигнале: хост должен resume в течение 20 мс
- После resume: USB-контроллер должен послать SOF в течение 3 с, иначе модуль снова уйдёт в suspend

### Host Wakeup Event (URC)

Хост конфигурирует порт URC через `AT+QURCCFG`:
- `"uart1"` — UART порт
- `"usbat"` — USB AT порт (по умолчанию)

Для минимизации пробуждений хоста — настроить только необходимые URC через `AT+QINDCFG`.

---

## 5. Сводка конфигурации по сценариям

| Сценарий | AT+QSCLK | AT+QURCCFG порт | AP_READY | RI signal |
|----------|----------|-----------------|----------|-----------|
| UART DTR | 1 | uart1 | Нужен | physical |
| USB Remote Wakeup | 1 | usbat | Нужен | — |
| USB_VBUS Disconnect | 1 | usbat | Нужен | physical |
| USB Suspend + RI | 1 | usbat | Нужен | physical |

---

## 6. Сокращения и термины

| Аббревиатура | Расшифровка |
|-------------|-------------|
| AP | Application (хост-процессор) |
| DRX | Discontinuous Reception |
| FIFO | First-in, First-out |
| I/O | Input/Output |
| SOF | Start of Frame (USB) |
| URC | Unsolicited Result Code |
| USB | Universal Serial Bus |

---

## 7. Связанные документы

- Quectel_EC2x&EG9x&EG2x-G&EM05_Series_AT_Commands_Manual
