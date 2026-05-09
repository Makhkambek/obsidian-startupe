---
type: research
title: EC25-EUX — Hardware
created: 2026-05-09
updated: 2026-05-09
status: active
tags: [hardware, quectel, ec25, qualcomm, mdm9607, specs, pinout]
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Hardware — Quectel EC25-EUX

← [[quectel-ec25-gateway]]

---

## Quectel vs Qualcomm — важно понять разницу

Это частая точка путаницы:

```
Quectel EC25-EUX  ← это модуль (бренд, корпус, антенный разъём, SIM-слот)
└── внутри: Qualcomm MDM9607  ← это чипсет (процессор, радио)
```

- **Quectel** — компания которая проектирует и продаёт **модуль**
- **Qualcomm** — компания которая делает **чип внутри** модуля

Аналогия: iPhone (Apple) — снаружи Apple, внутри чип на архитектуре ARM.

Именно поэтому все инструменты для Qualcomm (EDL, bkerler/edl, QFlash, firehose) **работают с EC25** — они общаются с Qualcomm MDM9607 внутри. Quectel сам указывает это в документации:
> *"EC25 is built on Qualcomm MDM9207/MDM9607 SoC"*

---

## Чипсет

| Параметр | Значение |
|----------|---------|
| SoC | **Qualcomm MDM9207** (не MDM9607 — частая ошибка) |
| CPU | ARM Cortex-A7 @ ~1.2 GHz |
| RAM | ~100–256 MB (зависит от партии) |
| Flash | 256–512 MB NAND (Toshiba KSLCMBL2VA2M2A @ 512 MB) |
| OS | Linux kernel 3.18 LTS (через QuecOpen) |
| GNSS | Qualcomm IZat Gen8C Lite |

**Источники подтверждающие MDM9207:**
- https://osmocom.org/projects/quectel-modems/wiki/EC25
- https://m2msupport.net/m2msupport/product/quectel-ec25-a-4g-lte-hspa-umts-lcc-module-for-att-rogers-t-mobile-telus/
- https://m2msupport.net/m2msupport/product/quectel-wireless-eg25-g-4g-lte-lcc-module/

**EC25-EUX и EG25-G — один и тот же чип MDM9207.** Sixfab продаёт их как один товар. Это значит: всё что работает с EG25-G (в т.ч. Biktorgj firmware, PineModems wiki) — применимо к EC25-EUX.

---

## Полные спецификации EC25-EUX

| Параметр | Значение |
|----------|---------|
| Стандарт | LTE Cat 4, 3GPP Rel-11 |
| LTE-FDD | B1 (2100) / B3 (1800) / B7 (2600) / B8 (900) / B20 (800) / B28A (700) |
| LTE-TDD | B38 (2600) / B40 (2300) / B41 (2500) |
| WCDMA | B1 / B8 |
| GSM/EDGE | B3 / B8 |
| LTE-FDD скорость | 150 Mbps DL / 50 Mbps UL |
| LTE-TDD скорость | 130 Mbps DL / 30 Mbps UL |
| DC-HSPA+ | 42 Mbps DL / 5.76 Mbps UL |
| GNSS | GPS / ГЛОНАСС / BeiDou / Galileo / QZSS |
| Питание | 3.0–3.6V (типичное 3.3V) |
| Ток сна | 1.69 mA |
| Ток idle | 18.51 mA |
| Температура работы | -35°C до +75°C |
| Температура хранения | -40°C до +80°C |
| Сертификаты | GCF, CE, NCC, RCM, RoHS, WHQL |

---

## Форм-факторы

| Вариант | Размер | Применение |
|---------|--------|-----------|
| **Mini PCIe** | 51 × 30 × 4.9 мм | Вставляется в слот Mini PCIe |
| **LCC** (Land Grid Array) | 32 × 29 × 2.4 мм | Припаивается напрямую к плате |

На фото — скорее всего **LCC**, припаян к OEM-плате.

---

## Интерфейсы модуля

| Интерфейс | Назначение |
|-----------|-----------|
| USB 2.0 | Основной канал данных к хосту + прошивка |
| UART | AT-команды, альтернатива USB |
| I2C | Для периферии |
| SPI | Для периферии |
| PCM | Аудио |
| GPIO | Общего назначения |
| ADC | Аналоговый вход |
| LED_WWAN | Индикатор сети |
| W_DISABLE | Программное отключение |
| PERST | Сброс |

---

## USB-порты (при подключении к компьютеру)

| Порт | Функция | Для чего |
|------|---------|---------|
| `/dev/ttyUSB0` | DM (Diagnostic Monitor) | Прошивка через QFlash/QFIL |
| `/dev/ttyUSB1` | GNSS / NMEA | GPS данные |
| `/dev/ttyUSB2` | AT-команды | Управление модемом |
| `/dev/ttyUSB3` | PPP / вторичный AT | Данные / альтернативный AT |
| (QuecOpen) interface 5 | ADB | Доступ к Linux внутри |

USB VID/PID: `0x2C7C` / `0x0125`

---

## Debug UART (аппаратная консоль)

На LGA-падах EC25 есть debug UART — это прямой Linux console (boot log + shell):

| Пин | Сигнал | Направление |
|-----|--------|-------------|
| Pin 11 | DBG_RXD | Вход в модуль |
| Pin 12 | DBG_TXD | Выход из модуля |

**Логика: 1.8V** — нужен UART-адаптер с 1.8V I/O (FTDI с переключением или делитель).  
**Baud rate:** 115200, 8N1.

На OEM-платах эти пады часто есть как тест-поинты. Осциллографом на TXD при включении сразу видно boot log.

---

## Все варианты EC25 (семья, 14 штук)

| Вариант | Регион |
|---------|--------|
| EC25-A | США/Канада |
| EC25-ADL | США Data-only |
| EC25-AF | AT&T/FirstNet |
| EC25-AFDL | AT&T Data-only |
| EC25-AFX | США extended |
| EC25-AFXD | США extended Data-only |
| EC25-AU | Австралия/NZ |
| EC25-AUX | Австралия extended |
| EC25-E | Европа/EMEA |
| EC25-EM | Европа M2M |
| EC25-EU | Европа широкий |
| **EC25-EUX** | **EMEA extended — наш вариант ✓** |
| EC25-J | Япония |
| EC25-V | Verizon США |

EC25-EUX vs EC25-E: добавляет B28A (700 MHz APT) — критично для сельской зоны EU/MENA.

---

## Разделы Flash (внутри EC25)

| Раздел | Содержимое |
|--------|-----------|
| SBL | Secondary Bootloader |
| TZ | TrustZone firmware |
| RPM | RPM firmware |
| ABOOT | Application bootloader (fastboot) |
| BOOT | Linux kernel (`mdm9607-perf-boot.img`) |
| MODEM (0x05DC0000) | `NON-HLOS.ubi` — сотовый стек |
| SYSTEM (0x12D00000) | `mdm9607-perf-sysfs.ubi` — root filesystem |
| USERDATA | `/usrdata` — пользовательские данные / OEM-приложение |

---

## Что на плате (снаружи EC25)

По фото определено:
- SMA разъём — внешняя антенна
- SIM-слот — nano/micro SIM
- JST/Molex коннекторы — питание, RS485, I/O
- Красный LED — индикатор питания/статуса
- QR-код — серийный номер / заводская привязка
- Tест-поинты — debug UART, программирование хоста
