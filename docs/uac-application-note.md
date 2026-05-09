---
type: research
title: LTE Standard UAC Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, uac, usb-audio, pcm, voice, at-commands]
source: quectel_lte_standard_uac_application_note_v1-0.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# LTE Standard UAC Application Note

**Версия:** v1.0  
**Дата:** 2019-10-24  
**Применимые модули:** EC25, EC21, EC20 R2.0/R2.1, EG25-G, EG21-G, EG91, EG95  
**Источник:** `quectel_lte_standard_uac_application_note_v1-0.pdf`

---

## Обзор

**UAC (USB Audio Class)** — стандартный класс USB-устройств, который позволяет модулю Quectel работать как USB-звуковая карта ("AC Interface") на хост-компьютере. Это обеспечивает передачу голоса через USB в формате PCM во время голосовых вызовов.

### Характеристики аудио-потока

| Параметр | Значение |
|---------|---------|
| Формат | PCM (линейный) |
| Частота дискретизации | 8 кГц |
| Разрядность | 16 бит |
| Каналы | Моно (1 канал) |

### Путь голосового сигнала

```
LTE антенна → RF → DSP/BB → USB Slave → USB шина → USB Host →
→ Звуковая карта (USB Audio Driver) → Аудио приложение → SPK/MIC
```

---

## Глава 1. AT-команды UAC

### 1.1. AT+QPCMV — Управление UAC

Включает/выключает передачу PCM голоса через USB.

```
AT+QPCMV=<enable>[,<option>]
```

**Параметры:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| `<enable>` | Integer | 1=Включить, 0=Выключить |
| `<option>` | Integer | Режим работы PCM |

**Значения `<option>`:**

| Значение | Описание |
|---------|---------|
| 0 | USB NMEA (не поддерживается) |
| 1 | Debug UART 230400 bps (не поддерживается) |
| 2 | **UAC режим** — USB звуковая карта (это нужный режим) |

**Test Command:**
```
AT+QPCMV=?
+QPCMV: (0,1),(0-2)
OK
```

**Read Command:**
```
AT+QPCMV?
+QPCMV: <enable>[,<option>]
OK
```

**Write Command:**
```
AT+QPCMV=1,2    // Включить UAC режим
OK

AT+QPCMV=0      // Выключить UAC
OK
```

**URC (Unsolicited Result Code):**

| URC | Описание |
|-----|----------|
| `+QPCMV: 0` | Модем занят — прекратить отправку данных |
| `+QPCMV: 1` | Модем готов принимать данные |

> **Важно:** Настройки **не сохраняются** после перезагрузки модуля. Необходимо повторно выполнять `AT+QPCMV=1,2` после каждого включения.

---

### 1.2. AT+QCFG="USBCFG" — Предварительная настройка USB

Перед использованием UAC необходимо включить UAC-устройство в конфигурации USB.

```
AT+QCFG="USBCFG",0x2C7C,0x0125,x,x,x,x,x,1
```

| Позиция параметра | Значение | Описание |
|-------------------|---------|----------|
| 1 | `0x2C7C` | USB Vendor ID (Quectel) |
| 2 | `0x0125` | USB Product ID (EC25/EG25-G) |
| 3-7 | x | Другие параметры конфигурации |
| 8 | **1** | Включить UAC device (**обязательно = 1**) |

> **Важно:** 8-й параметр должен быть равен **1**. Эта настройка **сохраняется** и применяется однократно (не нужно повторять при каждой загрузке).

---

## Глава 2. Процедура работы с UAC

### 2.1. Последовательность операций

```
1. Включить модуль (автоматически подключается к LTE)
2. (Однократно) AT+QCFG="USBCFG",0x2C7C,0x0125,x,x,x,x,x,1
   → Включить UAC в конфигурации USB; перезагрузить модуль
3. AT+QPCMV=1,2
   → Включить UAC голос (нужно при каждой загрузке)
4. ATD<номер>   или   ATA
   → Набрать номер или ответить на вызов
5. Голосовой обмен через USB:
   - Модуль → Хост: 640 байт PCM каждые 40 мс
   - Хост → Модуль: 1600 байт PCM каждые 100 мс
6. ATH
   → Завершить вызов
7. AT+QPCMV=0
   → Выключить UAC (при необходимости)
```

### 2.2. Параметры PCM-потока

| Направление | Размер пакета | Интервал |
|------------|--------------|---------|
| Модуль → Хост (воспроизведение) | 640 байт | 40 мс |
| Хост → Модуль (запись MIC) | 1600 байт | 100 мс |

---

## Глава 3. Настройка на Windows

На Windows USB Audio Class Driver встроен в операционную систему. После подключения модуля с включённым UAC (AT+QPCMV=1,2) в Диспетчере устройств появится:

- **Sound, video and game controllers → AC Interface**

Специальных действий не требуется — Windows автоматически определяет USB звуковую карту.

---

## Глава 4. Настройка на Linux

### 4.1. Добавление VID/PID в драйвер

Добавьте идентификаторы устройств Quectel в файл драйвера:

**Файл:** `/[KERNEL]/drivers/usb/serial/option.c`

```c
static const struct usb_device_id option_ids[] = {
#if 1 //Added by Quectel
    { USB_DEVICE(0x2C7C, 0x0121) }, /* Quectel EC21 */
    { USB_DEVICE(0x2C7C, 0x0125) }, /* Quectel EC25/EC20 R2.0/R2.1/EG25G/EG21G */
    { USB_DEVICE(0x2C7C, 0x0191) }, /* Quectel EG91 */
    { USB_DEVICE(0x2C7C, 0x0195) }, /* Quectel EG95 */
#endif
```

---

### 4.2. Изменение option_probe() (ядро >= 2.6.30)

Для ядра версии 2.6.30 и новее добавьте в функцию `option_probe()`:

```c
if (serial->dev->descriptor.idVendor == cpu_to_le16(0x2C7C)
    && serial->interface->cur_altsetting->desc.bInterfaceNumber >= 4)
    return -ENODEV;
```

Это необходимо для предотвращения конфликта с UAC интерфейсом.

---

### 4.3. Включение USB Audio в menuconfig

```
Device Drivers
  → Sound card support
    → Advanced Linux Sound Architecture
      → USB sound devices
```

Включить (установить `[*]`), затем пересобрать ядро.

---

### 4.4. Использование tinyalsa для воспроизведения/записи

После настройки используйте `tinyalsa` для работы с аудио:

```bash
# Воспроизведение голоса (замените x на номер карты)
tinyplay music.wav -D x -d 0 -c 1 -r 8000

# Запись голоса с микрофона
tinycap rec.wav -D x -d 0 -c 1 -r 8000
```

**Параметры:**
| Ключ | Значение | Описание |
|------|---------|----------|
| `-D x` | номер карты | Номер звуковой карты (найти командой `aplay -l`) |
| `-d 0` | устройство | Номер устройства |
| `-c 1` | каналы | 1 = моно |
| `-r 8000` | частота | 8000 Гц = 8 кГц |

---

## Глава 5. VID/PID таблица модулей

| Модуль | VID | PID |
|--------|-----|-----|
| EC21 | 0x2C7C | 0x0121 |
| EC25 / EC20 R2.0 / EG25-G / EG21-G | 0x2C7C | 0x0125 |
| EG91 | 0x2C7C | 0x0191 |
| EG95 | 0x2C7C | 0x0195 |

---

## Быстрый старт (Quick Reference)

```bash
# 1. Однократная настройка USB (после этого перезагрузить модуль):
AT+QCFG="USBCFG",0x2C7C,0x0125,x,x,x,x,x,1

# 2. При каждой загрузке — включить UAC:
AT+QPCMV=1,2

# 3. Позвонить:
ATD+79001234567;

# 4. Ответить на вызов:
ATA

# 5. Завершить вызов:
ATH

# 6. Выключить UAC:
AT+QPCMV=0
```

---

## Сокращения

| Аббревиатура | Расшифровка |
|-------------|-------------|
| UAC | USB Audio Class |
| PCM | Pulse-Code Modulation |
| DSP | Digital Signal Processor |
| BB | Baseband |
| RF | Radio Frequency |
| VID | Vendor ID |
| PID | Product ID |
| LTE | Long Term Evolution |
| MIC | Microphone |
| SPK | Speaker |
