---
type: hardware-doc
title: "Quectel EC200A & EC2x Series Compatible Design"
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, hardware, pcb, design]
source: quectel_ec200aec2x_series_compatible_design_v1-0.pdf
links:
  - "[[quectel-ec25-gateway]]"
---

# Quectel EC200A & EC2x Series Compatible Design

**Версия документа:** v1.0 (2022-09-28)  
**Применимые модули:** EC200A-CN, EC25 Series, EC21 Series, EC20-CE R2.1

Документ описывает совместимость аппаратного дизайна между модулями EC200A и EC2x (EC25/EC21/EC20-CE). Описывает различия в распиновке и функциях при переходе между платформами.

---

## 1. Общие характеристики модулей

| Характеристика | EC200A-CN | EC25 / EC21 / EC20-CE |
|---|---|---|
| Стандарт | LTE Cat 4 (GSM/WCDMA/LTE) | LTE Cat 4 / Cat 1 / Cat 1 |
| Размер | 29 × 32 × 2.4 mm | 29 × 32 × 2.4 mm |
| Корпус | 80 LCC + 64 LGA | 80 LCC + 64 LGA |
| Количество пинов | 144 | 144 |
| Ethernet | RGMII / RMII (пины 73–84) | RESERVED (пины 73–84) |
| SGMII | Нет | EC25: да (пины 119–126) |
| GNSS | Нет | EC25/EC21/EC20-CE: да (pin 47) |
| Wi-Fi / BT | Нет | EC25: SDIO + BT UART |
| Аналоговое аудио | SPK/MIC (пины 123–126) | Нет (SGMII на этих пинах у EC25) |
| SPI | Пины 37–40 | RESERVED (BT UART у EC25) |

---

## 2. Таблица совместимости пинов (EC200A vs EC2x)

> Красным/синим в оригинале выделены пины с отличающимися функциями или доменами напряжения при совместимом футпринте.

### Пины 1–20

| Pin | EC200A-CN | Type | Voltage | EC25/EC21/EC20-CE | Type | Voltage |
|---|---|---|---|---|---|---|
| 1 | VBAT_BB | PI | 3.3–4.3 V | VBAT_BB | PI | 3.4–4.5 V |
| 2 | VBAT_BB | PI | 3.3–4.3 V | VBAT_BB | PI | 3.4–4.5 V |
| 3 | RESERVED | — | — | RESERVED | — | — |
| 4 | PWRKEY | DI | VBAT | PWRKEY | DI | 0.8 V (когда вкл) |
| 5 | RESET_N | DI | 1.8/2.8 V | RESET_N | DI | 1.8 V |
| 6 | VDD_EXT | PO | 1.8 V | VDD_EXT | PO | 1.8 V |
| 7 | USIM_VDD | PO | 1.8/3.0 V | USIM_VDD | PO | 1.8/3.0 V |
| 8 | USIM_DATA | IO | 1.8/3.0 V | USIM_DATA | IO | 1.8/3.0 V |
| 9 | USIM_CLK | DO | 1.8/3.0 V | USIM_CLK | DO | 1.8/3.0 V |
| 10 | USIM_RST | DO | 1.8/3.0 V | USIM_RST | DO | 1.8/3.0 V |
| 11 | USIM_DET | DI | 1.8/3.0 V | USIM_DET | DI | 1.8/3.0 V |
| 12 | USIM2_VDD | PO | 1.8/3.0 V | USIM2_VDD | PO | 1.8/3.0 V |
| 13 | USIM2_DATA | IO | 1.8/3.0 V | USIM2_DATA | IO | 1.8/3.0 V |
| 14 | USIM2_CLK | DO | 1.8/3.0 V | USIM2_CLK | DO | 1.8/3.0 V |
| 15 | USIM2_RST | DO | 1.8/3.0 V | USIM2_RST | DO | 1.8/3.0 V |
| 16 | USIM2_DET | DI | 1.8/3.0 V | USIM2_DET | DI | 1.8/3.0 V |
| 17 | GND | — | GND | GND | — | GND |
| 19 | PCM_CLK | DO | 1.8 V | PCM_CLK | DO | 1.8 V |
| 20 | PCM_SYNC | DO | 1.8 V | PCM_SYNC | DO | 1.8 V |
| 21 | PCM_IN | DI | 1.8 V | PCM_IN | DI | 1.8 V |
| 22 | PCM_OUT | DO | 1.8 V | PCM_OUT | DO | 1.8 V |

### Ключевые различия пинов (выделены в оригинале)

| Pin | EC200A-CN | EC25/EC21/EC20-CE | Примечание |
|---|---|---|---|
| 4 | PWRKEY (VBAT domain) | PWRKEY (0.8 V при включении) | **КРИТИЧНО: разные уровни** |
| 35 | ANT_DIV | RESERVED | EC200A имеет diversity antenna |
| 37 | SPI_MISO | BT_RTS | BT UART у EC2x |
| 38 | SPI_MOSI | BT_TXD | — |
| 39 | SPI_CLK | BT_RXD | — |
| 40 | SPI_CS | BT_CTS | — |
| 47 | RESERVED | ANT_GNSS | GNSS только у EC2x |
| 73–84 | RGMII/RMII | RESERVED | Ethernet только у EC200A |
| 119 | EPHY_RST_N | RESERVED | — |
| 120 | EPHY_INT_N | RESERVED | — |
| 121 | SGMII_MDATA | RESERVED | SGMII только у EC2x |
| 122 | SGMII_MCLK | RESERVED | — |
| 123 | SGMII_TX_M | RESERVED | EC200A: SPK_M (аналоговый аудио) |
| 124 | SGMII_TX_P | RESERVED | EC200A: SPK_P |
| 125 | SGMII_RX_P | RESERVED | EC200A: MIC_P |
| 126 | SGMII_RX_M | RESERVED | EC200A: MIC_N |
| 128 | RESERVED | USIM2_VDD | — |
| 143 | GRFC1 | RESERVED | — |
| 144 | GRFC2 | RESERVED | — |

### Питание (пины 57–60)

| Pin | EC200A | Voltage | EC2x | Voltage |
|---|---|---|---|---|
| 57 | VBAT_RF | **3.3–4.3 V** | VBAT_RF | **3.4–4.5 V** |
| 58 | VBAT_RF | **3.3–4.3 V** | VBAT_RF | **3.4–4.5 V** |
| 59 | VBAT_BB | **3.3–4.3 V** | VBAT_BB | **3.4–4.5 V** |
| 60 | VBAT_BB | **3.3–4.3 V** | VBAT_BB | **3.4–4.5 V** |

> **ВНИМАНИЕ:** EC200A работает от 3.3–4.3 V, EC2x от 3.4–4.5 V — при смене модуля проверить источник питания!

### ADC (пины 44–45)

| Pin | EC200A | Voltage | EC2x | Voltage |
|---|---|---|---|---|
| 44 | ADC1 | 0.3–VBAT_BB | ADC1 | **0 V–VBAT_BB** |
| 45 | ADC0 | 0.3–VBAT_BB | ADC0 | **0 V–VBAT_BB** |

---

## 3. Примечания по совместимости

1. **RESERVED пины** — оставлять неподключёнными
2. **GND пины** — все подключать к земле
3. **Пины в синем** (в оригинале) — совместимый футпринт, но разные функции или домен напряжения
4. Для деталей по Wi-Fi, BT, SGMII и RGMII/RMII функциям — см. документы [1]–[4]

---

## 4. Аппаратный Reference Design

### 4.1 Питание

**Star routing (звёздная топология):**
```
VBAT → D1 (WS4.5D3HV TVS) → C1 (100 µF) + C2 (100 nF) + C3 (33 pF) + C4 (10 pF) → VBAT_RF к модулю
                            → C5 (100 µF) + C6 (100 nF) + C7 (33 pF) + C8 (10 pF) → VBAT_BB к модулю
```

- EC2x: ток питания до 2.0 A
- EC200A: ток питания до 3.0 A (поддерживает GSM)
- Reference: MIC29302WU LDO; Vin = +5.0 V → Vout ≈ 3.8 V, Imax = 3.0 A

### 4.2 Включение/выключение (PWRKEY)

**Схема включения:** NPN transistor + 4.7 kΩ (base) + 47 kΩ (pull-down to GND) → PWRKEY

**PWRKEY pull-down резисторы (для автовключения):**
- EC200A: 4.7 kΩ
- EC25/EC21/EC20-CE: 10 kΩ

**Таблица тайминга включения (Power-up):**

| Модуль | T1 (VBAT stable) | T2 (VDD_EXT) | T3 (USB_BOOT) | T4 (RESET_N) | T5 (STATUS) | T6 (UART) | T7 (USB) |
|---|---|---|---|---|---|---|---|
| EC200A | ≥ 500 ms | ~5 ms | ≥ 100 ms | ~22 ms | ≥ 10 s | ≥ 10 s | ≥ 10 s |
| EC25/EC21/EC20-CE | ≥ 500 ms | ~100 ms | ≥ 200 ms | — | ≥ 2.5 s | ≥ 12 s | ≥ 13 s |

> NOTE: VBAT должен стабилизироваться минимум за 30 ms до нажатия PWRKEY.  
> Программное выключение: AT+QPOWD (аналог нажатия PWRKEY).

**Таблица тайминга выключения (Power-off через PWRKEY):**

| Модуль | T1 (PWRKEY hold) | T2 (shutdown) |
|---|---|---|
| EC200A | ≥ 650 ms | 4–12 s |
| EC25/EC21/EC20-CE | ≥ 650 ms | ≥ 29.5 s |

> **Не отключать питание принудительно** — только после штатного выключения!

### 4.3 Reset (RESET_N)

- Использовать только при отказе AT+QPOWD и PWRKEY
- Схема: NPN + 4.7 kΩ + 47 kΩ → RESET_N
- Альтернатива: кнопка S2 + TVS рядом с кнопкой → RESET_N

**Тайминг сброса:**

| Модуль | T1 (RESET_N low) |
|---|---|
| EC200A | ≥ 300 ms |
| EC25/EC21/EC20-CE | 150 ms ≤ T1 ≤ 460 ms |

> EC200A RESET_N сбрасывает только baseband chip (не PMU).  
> Нагрузочная ёмкость на PWRKEY и RESET_N: ≤ 10 nF.

### 4.4 (U)SIM Interface

- Поддерживаются 1.8 V и 3.0 V SIM-карты (ETSI и IMT-2000)
- Фильтр: 33 pF на USIM_RST, USIM_CLK, USIM_DATA
- Для детектирования карты: USIM_DET/USIM_PRESENCE (если не нужно — оставить NC)
- Буферный конденсатор USIM_VDD: 100 nF
- Pull-up резистор USIM_VDD: 15 kΩ к VDD_EXT

### 4.5 USB Interface

- USB 2.0: High-speed (480 Mbps) + Full-speed (12 Mbps)
- Slave only — AT команды, передача данных, прошивка
- EC200A: USB не поддерживает GNSS NMEA output
- CMC (L1) + 0 Ω резисторы (R3, R4 не монтируются по умолчанию)
- ESD Array рядом с MCU

### 4.6 PCM и I2C

- PCM_CLK, PCM_SYNC, PCM_OUT/PCM_DOUT, PCM_IN/PCM_DIN
- I2C_SCL, I2C_SDA (внешний pull-up 4.7 kΩ к 1.8 V)
- EC200A и EC2x — I2C master devices
- Reserve RC (22 Ω + 22 pF) на PCM трассах, особенно PCM_CLK

### 4.7 UART Interfaces

- 1× Main UART + 1× Debug UART
- EC200A debug UART: 115200 bps (частичный лог)
- EC2x debug UART: Linux console + log output
- Уровни: 1.8 V — для 3.3 V MCU нужен level translator
- Рекомендуемый translator: TXS0108EPWR (Texas Instruments)
- Transistor circuit: не подходит для baud rate > 460 kbps

### 4.8 Антенные интерфейсы

#### RF Antenna (ANT_MAIN / ANT_DIV)
- Импеданс 50 Ω
- π-type matching circuit (R1+C1+C2, R2+C3+C4) близко к антенне
- EC200A и EC2x: Rx-diversity через ANT_DIV/ANT_DRX

#### GNSS Antenna (ANT_GNSS) — только EC2x
- EC25, EC21, EC20-CE имеют ANT_GNSS (pin 47)
- EC200A: GNSS не поддерживается
- Active GNSS: внешний LDO для питания активной антенны
- Passive GNSS: VDD цепь не нужна
- Impedance RF trace: ~50 Ω, trace as short as possible
- Reserve C5, R3, C6 для настройки импеданса
- R3 монтируется как 0 Ω по умолчанию

---

## 5. Recommended Footprint

**Стандартный футпринт (EC200A & EC2x совместимый):** 32 × 29 mm

Ключевые размеры:
- Общий: 32 mm (ширина) × 29 mm (высота)
- Pin pitch по периметру: 1.3 mm
- LGA пады в центре: 3 × 1.6 = 4.8 mm матрица
- Keepout area: пины 73–84 и 117–140

> Если SGMII, RGMII/RMII, audio или Wi-Fi не используются — очистить keepout-зону для пинов 117–140 и не проектировать keepout для пинов 73–84.  
> Оставить ≥ 3 mm между модулем и другими компонентами.

---

## 6. Связанные документы

- [[pcb-design-guideline]]
- [[compatible-design-ec200x-ec2x]]
- [[compatible-design-ec2x-uc200t]]
- [[quectel-ec25-gateway]]
