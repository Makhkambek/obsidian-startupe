---
type: hardware-doc
title: "Quectel EC200x & EC2x Series Compatible Design"
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, hardware, pcb, design]
source: quectel_ec200xec2x_series_compatible_design_v1-0.pdf
links:
  - "[[quectel-ec25-gateway]]"
---

# Quectel EC200x & EC2x Series Compatible Design

**Версия документа:** v1.0 (2021-11-23)  
**Применимые модули:** EC200U, EC200T, EC200S, EC25 Series, EC21 Series, EC20-CE R2.1

Документ описывает совместимость аппаратного дизайна между модулями EC200x (EC200U/T/S) и EC2x (EC25/EC21/EC20-CE). Описывает различия в распиновке, функциях и характеристиках.

---

## 1. Общие характеристики модулей

| Характеристика | EC200U | EC200T | EC200S | EC25 | EC21 | EC20-CE |
|---|---|---|---|---|---|---|
| Категория LTE | Cat 1 | Cat 4 | Cat 1 | Cat 4 | Cat 1 | Cat 1 |
| GSM | Опционально | Да | Опционально | Нет | Нет | Нет |
| Размер | **28 × 31 × 2.4 mm** | 29 × 32 × 2.4 mm | 29 × 32 × 2.4 mm | 29 × 32 × 2.4 mm | 29 × 32 × 2.4 mm | 29 × 32 × 2.4 mm |
| Корпус | 80 LCC + 64 LGA | 80 LCC + 64 LGA | 80 LCC + 64 LGA | 80 LCC + 64 LGA | 80 LCC + 64 LGA | 80 LCC + 64 LGA |
| Пинов | 144 | 144 | 144 | 144 | 144 | 144 |
| Wi-Fi / BT | SDIO 2.0 + BT shared antenna | SDIO 3.0 (WLAN only) | SDIO 3.0 (WLAN only) | SDIO 3.0 + BT UART | SDIO 3.0 + BT UART | SDIO 3.0 + BT UART |
| GNSS | EC200U: да | Нет | EC200S-CN: да | Да | Да | Да |
| SGMII | Нет | Нет | Нет | Да | Да | Да |
| ANT_DIV | Нет | Да | Нет | Да | Нет | Нет |

> **КРИТИЧНО:** EC200U имеет другой размер (28×31 мм вместо 29×32 мм)! Футпринт несовместим с остальными модулями в этой группе.

---

## 2. Ключевые различия в пинах

### PWRKEY

| Модуль | Домен PWRKEY |
|---|---|
| EC200U / EC200T / EC200S | VBAT (высокий уровень = VBAT) |
| EC25 / EC21 / EC20-CE | 0.8 V (когда модуль включён) |

> **Это критическое отличие!** При миграции с EC200x на EC2x необходимо пересмотреть схему управления питанием.

### STATUS pin

| Модуль | Тип |
|---|---|
| EC200U | DO (digital output) — выход высокого уровня после T5 |
| EC200T / EC200S / EC25 / EC21 | OD (open drain) |

### SD Card detection

| Модуль | Имя пина | Домен |
|---|---|---|
| EC200T / EC200S | SD_DET | 1.8/3.0 V |
| EC25 / EC21 / EC20-CE | SD_INS_DET | 1.8 V |

### Уникальные пины EC200U

| Pin | EC200U | Остальные EC200x/EC2x |
|---|---|---|
| 3 | SLEEP_IND | RESERVED |
| 43 | ADC2 | RESERVED |
| Аудио | LOUDSPK, MIC, KEYIN, KEYOUT, LCD | Отсутствуют |

### WLAN/BT

| Модуль | BT интерфейс | SDIO версия |
|---|---|---|
| EC200U | Shared BT+WiFi antenna; SDIO 2.0 | 2.0 |
| EC200T | WLAN только | 3.0 |
| EC200S | WLAN только | 3.0 |
| EC25 / EC21 / EC20-CE | BT UART (BT_RTS/TXD/RXD/CTS) + SDIO 3.0 | 3.0 |

### Пины 133–144 (Wi-Fi / SDIO / BT)

| Pin | EC200U | EC200T | EC200S | EC25/EC21/EC20-CE |
|---|---|---|---|---|
| 133 | SDIO2_CLK* | RESERVED | WLAN_SDIO_CLK* | SDC1_CLK |
| 134 | SDIO2_CMD* | RESERVED | WLAN_SDIO_CMD* | SDC1_CMD |
| 135 | WLAN_WAKE* | RESERVED | WLAN_WAKE* | WAKE_ON_WIRELESS |
| 136 | WLAN_EN* | RESERVED | WLAN_EN* | WLAN_EN |
| 137 | AUX_RXD | RESERVED | RESERVED | COEX_UART_RX |
| 138 | AUX_TXD | RESERVED | RESERVED | COEX_UART_TX |
| 139 | BT_EN | RESERVED | RESERVED | BT_EN |
| 140 | ISINK | RESERVED | MICBIAS | RESERVED |
| 141 | I2C_SCL | RESERVED | RESERVED | RESERVED |
| 142 | I2C_SDA | RESERVED | RESERVED | RESERVED |
| 143 | GRFC1 | ANTCTL2 | RESERVED | RESERVED |
| 144 | GRFC2 | ANTCTL1 | RESERVED | RESERVED |

### Пины 29–40 (SDIO / WLAN / BT)

| Pin | EC200x | Type | Voltage | UC200T | Type | Voltage |
|---|---|---|---|---|---|---|
| 29 | SDC2_DATA2 | IO | 1.8/2.85 V | SD_SDIO_DATA2 | IO | 1.8/2.8 V |
| 30 | SDC2_DATA1 | IO | 1.8/2.85 V | SD_SDIO_DATA1 | IO | 1.8/2.8 V |
| 31 | SDC2_DATA0 | IO | 1.8/2.85 V | SD_SDIO_DATA0 | IO | 1.8/2.8 V |
| 32 | SDC2_CLK | DO | 1.8/2.85 V | SD_SDIO_CLK | DO | 1.8/2.8 V |
| 33 | SDC2_CMD | IO | 1.8/2.85 V | SD_SDIO_CMD | IO | 1.8/2.8 V |
| 34 | VDD_SDIO | PO | 1.8/2.85 V | SD_SDIO_VDD | PO | 1.8/2.8 V |
| 35 | ANT_DIV (EC200T) / — | AI | / | RESERVED | / | / |
| 37 | BT_RTS | DI | 1.8 V | RESERVED | — | — |
| 38 | BT_TXD | DO | 1.8 V | RESERVED | — | — |
| 39 | BT_RXD | DI | 1.8 V | RESERVED | — | — |
| 40 | BT_CTS | DO | 1.8 V | RESERVED | — | — |

### Питание (пины 57–60)

| Pin | EC200x | Voltage | EC2x | Voltage |
|---|---|---|---|---|
| 57 | VBAT_RF | **3.3–4.3 V** | VBAT_RF | **3.4–4.5 V** |
| 58 | VBAT_RF | **3.3–4.3 V** | VBAT_RF | **3.4–4.5 V** |
| 59 | VBAT_BB | **3.3–4.3 V** | VBAT_BB | **3.4–4.5 V** |
| 60 | VBAT_BB | **3.3–4.3 V** | VBAT_BB | **3.4–4.5 V** |

> EC200x: 3.3–4.3 V; EC2x: 3.4–4.5 V — при замене модуля проверить источник питания!

### SGMII (пины 118–126)

| Pin | EC200x (все) | EC25/EC21/EC20-CE |
|---|---|---|
| 118 | WLAN_SLP_CLK | RESERVED |
| 119–126 | RESERVED | SGMII_*, EPHY_* |
| 127 | PM_ENABLE | RESERVED |
| 128 | USIM2_VDD | RESERVED |

---

## 3. Примечания по совместимости

1. **RESERVED пины** — оставлять неподключёнными
2. **GND пины** — все подключать к земле
3. **Синие пины** (в оригинале) — совместимый футпринт, но разные функции или домен напряжения
4. Для деталей по Wi-Fi/BT/SGMII функциям на пинах 118–139 — см. документы [1]–[6]

---

## 4. Аппаратный Reference Design

### 4.1 Питание

**Star routing (звёздная топология):**
```
VBAT → D1 (WS4.5D3HV TVS) → C1 (100 µF) + C2 (100 nF) + C3 (33 pF) + C4 (10 pF) → VBAT_RF
                            → C5 (100 µF) + C6 (100 nF) + C7 (33 pF) + C8 (10 pF) → VBAT_BB
```

- EC200x и EC2x: ток питания до 2.0 A
- EC200U-CN и EC200S-CN (GSM вариант): до 3.0 A
- Reference: MIC29302WU; Vin = +5.0 V → Vout ≈ 3.8 V, Imax = 3.0 A

### 4.2 Включение/выключение (PWRKEY)

**Схема:** NPN transistor + 4.7 kΩ + 47 kΩ → PWRKEY

**Pull-down резисторы (для автовключения без кнопки):**
- EC200T / EC200S: 4.7 kΩ
- EC25 / EC21: 10 kΩ
- EC200U: 1 kΩ

**Таблица тайминга включения (Power-up):**

| Модуль | T1 | T2 | T3 | T4 | T5 | T6 | T7 |
|---|---|---|---|---|---|---|---|
| EC200U | ≥ 2 s | ~1.15 s | — | — | ≥ 5.05 s | ≥ 4 s | ≥ 2.23 s |
| EC200T | ≥ 500 ms | ~5 ms | ≥ 100 ms | ~22 ms | ≥ 10 s | ≥ 10 s | ≥ 10 s |
| EC200S | ≥ 500 ms | ~5 ms | ≥ 100 ms | ~22 ms | ≥ 10 s | ≥ 10 s | ≥ 10 s |
| EC25/EC21/EC20-CE | ≥ 500 ms | ~100 ms | ≥ 200 ms | — | ≥ 2.5 s | ≥ 12 s | ≥ 13 s |

> NOTE: Стабилизация VBAT минимум 30 ms до PWRKEY low.  
> EC200T/EC200S RESET_N — поднимать после PWRKEY down.  
> EC200U и EC2x RESET_N — поднимать после VBAT powered on.

**Таблица тайминга выключения:**

| Модуль | T1 (PWRKEY hold) | T2 (shutdown) |
|---|---|---|
| EC200U | ≥ 3 s | ≥ 30 s |
| EC200T | ≥ 650 ms | ≥ 2 s |
| EC200S | ≥ 650 ms | ≥ 2 s |
| EC25/EC21/EC20-CE | ≥ 650 ms | ≥ 29.5 s |

### 4.3 Reset (RESET_N)

**Тайминг сброса:**

| Модуль | T1 (RESET_N low) |
|---|---|
| EC200U | ≥ 100 ms |
| EC200T | ≥ 300 ms |
| EC200S | ≥ 300 ms |
| EC25/EC21/EC20-CE | 150 ms ≤ T1 ≤ 460 ms |

> EC200x RESET_N сбрасывает только baseband chip.  
> EC20-CE RESET_N сбрасывает также PMU.  
> Нагрузочная ёмкость: ≤ 10 nF.

### 4.4 (U)SIM Interface

- 1.8 V и 3.0 V карты (ETSI и IMT-2000)
- Фильтр: 33 pF на USIM_RST, USIM_CLK, USIM_DATA
- USIM_DET/USIM_PRESENCE: если не нужно — NC

### 4.5 USB Interface

- USB 2.0: 480 Mbps + 12 Mbps; slave only
- EC200x USB: не поддерживает GNSS NMEA output
- CMC + ESD Array; 0 Ω резисторы (R3, R4) — только для отладки

### 4.6 PCM и I2C

- EC200T, EC200S, EC2x: I2C master devices
- EC200U: I2C master only (не slave)
- EC200U специфично: поддерживает внешний 26 MHz кристалл
- Pull-up I2C: 4.7 kΩ к 1.8 V

### 4.7 UART Interfaces

- 1× Main UART + 1× Debug UART
- EC200U: дополнительно Auxiliary UART (AUX_RXD/AUX_TXD)
- EC200T/EC200S debug UART: 115200 bps
- **EC200U debug UART: 921600 bps (только!)**
- EC2x debug UART: Linux console + log output
- Level translator TXS0108EPWR для 3.3 V MCU

### 4.8 Антенные интерфейсы

#### RF Antenna
- Импеданс 50 Ω, π-type matching circuit

**EC200U:** ANT_MAIN + ANT_BT/WIFI_SCAN (shared antenna — нельзя одновременно)
- Wi-Fi scan только Reception mode
- Capacitors (C1–C4) — не монтируются по умолчанию

**EC200T и EC2x:** ANT_MAIN + ANT_DIV (Rx diversity)

**EC200S:** ANT_MAIN (shared с Wi-Fi scan, кроме EC200S-EN)

#### GNSS Antenna (ANT_GNSS)
- EC200U, EC25, EC21, EC20-CE: поддерживают GNSS
- EC200T: нет GNSS
- EC200S-CN: GNSS есть; EC200S-EN: нет
- Active antenna: VDD через 10 R + 47 nH + 100 pF
- Passive antenna: VDD цепь не нужна
- EC200S: junction capacitance ESD device < 0.05 pF
- Impedance: ~50 Ω, трасса как можно короче

---

## 5. Recommended Footprint

### EC200T & EC200S & EC2x (совместимый футпринт)

**Размер:** 32.0 × 29.0 mm (допуск ±0.15 mm)

Ключевые размеры:
- Общий: 32 mm × 29 mm
- Pin pitch: 1.3 mm
- Keepout area: центральная зона + зона для pins 117–140 (если нет SGMII/Wi-Fi)
- Оставить ≥ 3 mm между модулем и компонентами

### EC200U (отдельный футпринт — несовместим!)

**Размер:** 34.30 × 31.30 mm (наружный габарит)
- Модуль: 28.00 × 22.00 mm (внутри)
- Высота: 31.30 ± 0.15 mm
- ВАЖНО: **EC200U несовместим по размеру** с EC200T/EC200S/EC2x!

> При SGMII или Wi-Fi без надобности: очистить keepout для pins 117–140 и не проектировать keepout для внутренних LGA пад.

---

## 6. Связанные документы

- [[pcb-design-guideline]]
- [[compatible-design-ec200a-ec2x]]
- [[compatible-design-ec2x-uc200t]]
- [[quectel-ec25-gateway]]
