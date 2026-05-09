---
type: hardware-doc
title: "Quectel EC2x & EG2x-G & UC200T Series Compatible Design"
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, hardware, pcb, design]
source: quectel_ec2xeg2x-guc200t_series_compatible_design_v1-2.pdf
links:
  - "[[quectel-ec25-gateway]]"
---

# Quectel EC2x & EG2x-G & UC200T Series Compatible Design

**Версия документа:** v1.2 (2020-05-27)  
**Применимые модули:** EC25/EC21/EC20-CE R2.1, EG25-G/EG21-G/EG25-GL/EG21-GL, UC200T

Документ описывает совместимость аппаратного дизайна при миграции с UC200T (UMTS/HSPA+) на EC2x/EG2x-G (LTE). Описывает различия в корпусе, распиновке, функциях и тайминге.

---

## 1. Общие характеристики модулей

| Характеристика | EC25 | EC21 | EC20-CE | EG25-G / EG25-GL | EG21-G / EG21-GL | UC200T |
|---|---|---|---|---|---|---|
| Стандарт | LTE Cat 4 | LTE Cat 1 | LTE Cat 1 | LTE Cat 4 (Global) | LTE Cat 1 (Global) | UMTS/HSPA+ |
| Размер | 29×32×2.4 mm | 29×32×2.4 mm | 29×32×2.4 mm | 29×32×2.4 mm | 29×32×2.4 mm | 29×32×2.4 mm |
| Корпус EC2x/UC200T | 80 LCC + 64 LGA | 80 LCC + 64 LGA | 80 LCC + 64 LGA | **144 LGA** | **144 LGA** | 80 LCC + 64 LGA |
| Wi-Fi / BT | SDIO 3.0 + BT | SDIO 3.0 + BT | SDIO 3.0 + BT | SDIO 3.0 + BT | SDIO 3.0 + BT | **Нет** |
| SGMII | Да | Да | Да | Да | Да | **Нет** |
| GNSS | Да | Да | Да | Да | Да | **Нет** |
| ANT_DIV | Да (EC25) | Нет | Нет | Да | Нет | **Нет** |
| UART скорость | до 921600 bps | до 921600 bps | до 921600 bps | до 921600 bps | до 921600 bps | **до 1 Mbps** |

> **КРИТИЧНО:** EG2x-G модули имеют 144 LGA пада (vs 80 LCC + 64 LGA у EC2x и UC200T). Корпусы несовместимы с EC2x/UC200T, но совместимы друг с другом.

---

## 2. Ключевые различия в пинах (EC2x/EG2x-G vs UC200T)

### PWRKEY

| Модуль | Домен PWRKEY |
|---|---|
| UC200T | VBAT (PWRKEY in VBAT domain) |
| EC25 / EC21 / EC20-CE / EG2x-G | 0.8 V (когда модуль включён) |

### SD Card

| Пин | EC2x/EG2x-G | Voltage | UC200T | Voltage |
|---|---|---|---|---|
| SD_INS_DET | SD_INS_DET | 1.8 V | SD_DET | **1.8/2.8 V** |

### ADC

| Пин | EC2x | Voltage | UC200T | Voltage |
|---|---|---|---|---|
| 44 (ADC1) | 0.3–VBAT_BB | EC2x | 0 V–VBAT_BB | UC200T |
| 45 (ADC0) | 0.3–VBAT_BB | EC2x | 0 V–VBAT_BB | UC200T |

### Таблица совместимости пинов (UC200T vs EC2x/EG2x-G)

#### Пины 29–47 (SDIO / BT / ADC / Antenna)

| Pin | EC2x/EG2x-G | Type | Voltage | UC200T | Type | Voltage |
|---|---|---|---|---|---|---|
| 29 | SDC2_DATA2 | IO | 1.8/2.85 V | SD_SDIO_DATA2 | IO | 1.8/2.8 V |
| 30 | SDC2_DATA1 | IO | 1.8/2.85 V | SD_SDIO_DATA1 | IO | 1.8/2.8 V |
| 31 | SDC2_DATA0 | IO | 1.8/2.85 V | SD_SDIO_DATA0 | IO | 1.8/2.8 V |
| 32 | SDC2_CLK | DO | 1.8/2.85 V | SD_SDIO_CLK | DO | 1.8/2.8 V |
| 33 | SDC2_CMD | IO | 1.8/2.85 V | SD_SDIO_CMD | IO | 1.8/2.8 V |
| 34 | VDD_SDIO | PO | 1.8/2.85 V | SD_SDIO_VDD | PO | 1.8/2.8 V |
| **35** | **ANT_DIV** | AI | / | **RESERVED** | / | / |
| 36 | GND | — | GND | GND | — | GND |
| **37** | **BT_RTS** | DI | 1.8 V | **RESERVED** | — | — |
| **38** | **BT_TXD** | DO | 1.8 V | **RESERVED** | — | — |
| **39** | **BT_RXD** | DI | 1.8 V | **RESERVED** | — | — |
| **40** | **BT_CTS** | DO | 1.8 V | **RESERVED** | — | — |
| 41 | I2C_SCL | OD | 1.8 V ext pull-up | I2C_SCL | OD | 1.8 V ext pull-up |
| 42 | I2C_SDA | OD | 1.8 V ext pull-up | I2C_SDA | OD | 1.8 V ext pull-up |
| 44 | ADC1 | AI | **0.3–VBAT_BB** | ADC1 | AI | **0 V–VBAT_BB** |
| 45 | ADC0 | AI | **0.3–VBAT_BB** | ADC0 | AI | **0 V–VBAT_BB** |
| **47** | **ANT_GNSS** | AI | / | **RESERVED** | / | / |
| 49 | ANT_MAIN | IO | / | ANT_MAIN | IO | / |

#### Пины 57–72 (Power / UART / USB)

| Pin | EC2x/EG2x-G | Type | Voltage | UC200T | Type | Voltage |
|---|---|---|---|---|---|---|
| 57 | VBAT_RF | PI | **3.3–4.3 V** | VBAT_RF | PI | **3.4–4.5 V** |
| 58 | VBAT_RF | PI | **3.3–4.3 V** | VBAT_RF | PI | **3.4–4.5 V** |
| 59 | VBAT_BB | PI | **3.3–4.3 V** | VBAT_BB | PI | **3.4–4.5 V** |
| 60 | VBAT_BB | PI | **3.3–4.3 V** | VBAT_BB | PI | **3.4–4.5 V** |
| 61 | STATUS | OD | / | STATUS | OD | / |
| 62 | RI | DO | 1.8 V | MAIN_RI | DO | 1.8 V |
| 63 | DCD | DO | 1.8 V | MAIN_DCD | DO | 1.8 V |
| 64 | CTS | DO | 1.8 V | MAIN_CTS | DO | 1.8 V |
| 65 | RTS | DI | 1.8 V | MAIN_RTS | DI | 1.8 V |
| 66 | DTR | DI | 1.8 V | MAIN_DTR | DI | 1.8 V |
| 67 | TXD | DO | 1.8 V | MAIN_TXD | DO | 1.8 V |
| 68 | RXD | DI | 1.8 V | MAIN_RXD | DI | 1.8 V |
| 69 | USB_DP | IO | / | USB_DP | IO | / |
| 70 | USB_DM | IO | / | USB_DM | IO | / |
| 71 | USB_VBUS | AI | 3.0–5.25 V | USB_VBUS | AI | 3.0–5.25 V |

#### Пины 115–139 (Boot / WLAN / SGMII / Wi-Fi / BT)

| Pin | EC2x/EG2x-G | Type | Voltage | UC200T | Type | Voltage |
|---|---|---|---|---|---|---|
| 115 | USB_BOOT | DI | 1.8 V | FORCE_USB_BOOT | DI | 1.8 V |
| **118** | **WLAN_SLP_CLK** | DO | / | **RESERVED** | — | — |
| **119** | **EPHY_RST_N** | DO | 1.8/2.85 V | **RESERVED** | — | — |
| **120** | **EPHY_INT_N** | DI | 1.8 V | **RESERVED** | — | — |
| **121** | **SGMII_MDATA** | IO | 1.8/2.85 V | **RESERVED** | — | — |
| **122** | **SGMII_MCLK** | DO | 1.8/2.85 V | **RESERVED** | — | — |
| **123** | **SGMII_TX_M** | AO | / | **RESERVED** | — | — |
| **124** | **SGMII_TX_P** | AO | / | **RESERVED** | — | — |
| **125** | **SGMII_RX_P** | AI | / | **RESERVED** | — | — |
| **126** | **SGMII_RX_M** | AI | / | **RESERVED** | — | — |
| **127** | **PM_ENABLE** | DO | 1.8 V | **RESERVED** | — | — |
| **128** | **USIM2_VDD** | PO | 1.8/2.85 V | **RESERVED** | — | — |
| **129–134** | SDC1_DATA3..0, SDC1_CLK, SDC1_CMD | IO/DO | 1.8 V | **RESERVED** | — | — |
| **135** | **WAKE_ON_WIRELESS** | DI | 1.8 V | **RESERVED** | — | — |
| **136** | **WLAN_EN** | DO | 1.8 V | **RESERVED** | — | — |
| **137** | **COEX_UART_RX** | DI | 1.8 V | **RESERVED** | — | — |
| **138** | **COEX_UART_TX** | DO | 1.8 V | **RESERVED** | — | — |
| **139** | **BT_EN** | DO | 1.8 V | **RESERVED** | — | — |

> RESERVED pins (3, 18, 43, 55, 73–84, 113, 114, 116, 117, 140–144): оставлять неподключёнными у обоих модулей.

---

## 3. Ключевые отличия UC200T от EC2x

| Функция | UC200T | EC2x/EG2x-G |
|---|---|---|
| Стандарт | UMTS/HSPA+ | LTE |
| Wi-Fi / BT | Нет | Есть |
| SGMII / Ethernet | Нет | Есть |
| GNSS | Нет | Есть |
| ANT_DIV | Нет | EC25/EG25: есть |
| PWRKEY уровень | VBAT | 0.8 V |
| SD_DET домен | 1.8/2.8 V | SD_INS_DET: 1.8 V |
| UART скорость | до 1 Mbps | до 921600 bps |
| ADC0 нижний порог | 0 V | 0.3 V |

---

## 4. Примечания по совместимости

1. **RESERVED пины** — оставлять неподключёнными
2. **GND пины** — все подключать к земле
3. **Красные пины** (в оригинале) — совместимый футпринт, но разные функции или домен напряжения
4. EG2x-G пины 117–140 для Wi-Fi и SGMII: подробное описание в документе [4]

---

## 5. Аппаратный Reference Design

### 5.1 Питание

**Star routing:**
```
VBAT → D1 (5.1V zener) → C1 (100 µF) + C2 (100 nF) + C3 (33 pF) + C4 (10 pF) → VBAT_RF
                        → C5 (100 µF) + C6 (100 nF) + C7 (33 pF) + C8 (10 pF) → VBAT_BB
```

- Мощность питания для EC2x, EG2x-G и UC200T: до 2.0 A
- Reference: MIC29302WU; Vin = +5.0 V → Vout ≈ 3.8 V, Imax = 3.0 A
- TVS: низкий V_RWM, низкий V_C, высокий I_PP (peak pulse current)

### 5.2 Включение/выключение (PWRKEY)

**Схема:** NPN transistor + 4.7 kΩ + 47 kΩ → PWRKEY

**Таблица тайминга включения:**

| Модуль | T1 | T2 | T3 | T4 (RESET_N) | T5 (STATUS) | T6 (UART) | T7 (USB) |
|---|---|---|---|---|---|---|---|
| EC25/EC21/EC20 R2.1/EG2x-G | ≥ 500 ms | 100 ms (Typ) | ≥ 200 ms | — | ≥ 2.5 s | ≥ 12 s | ≥ 13 s |
| UC200T Series | ≥ 500 ms | 5 ms (Typ) | ≥ 100 ms | 22 ms (Typ) | ≥ 10 s | ≥ 10 s | ≥ 10 s |

> NOTE: VBAT stable минимум 30 ms до PWRKEY low.  
> AT+QPOWD — безопасное программное выключение.  
> EC2x VH (PWRKEY high) = 0.8 V; UC200T VH = VBAT.

**Таблица тайминга выключения:**

| Модуль | T1 (PWRKEY hold) | T2 (shutdown) |
|---|---|---|
| EC25/EC21/EC20-CE/EG2x-G | ≥ 650 ms | ≥ 29.5 s |
| UC200T | ≥ 650 ms | ≥ 2 s |

> **Не отключать VBAT** пока модуль не завершил power-down процедуру!  
> При AT+QPOWD: держать PWRKEY высоким после команды.

### 5.3 Reset (RESET_N)

- Использовать только при отказе AT+QPOWD и PWRKEY
- V_IL ≤ 0.5 V
- V_IH ≥ 1.3 V (для EC2x)

**Тайминг сброса:**

| Модуль | T1 (RESET_N low) |
|---|---|
| EC25/EC21/EC20-CE/EG2x-G | 150 ms ≤ T1 ≤ 460 ms |
| UC200T | ≥ 300 ms |

### 5.4 (U)SIM Interface

- Поддерживаются 1.8 V и 3.0 V SIM-карты
- Фильтр: 33 pF на USIM_RST, USIM_CLK, USIM_DATA
- Буфер USIM_VDD: 100 nF

### 5.5 Recommended Footprint

**Совместимый футпринт EC2x & UC200T:** 32 × 29 mm (80 LCC + 64 LGA)

Ключевые размеры:
- Ширина: 32 mm, Высота: 29 mm
- LCC pin pitch: 1.3 mm
- Keepout area (центральная): для LGA пад

**EG2x-G:** 144 LGA пада — отдельный, несовместимый футпринт!

---

## 6. Сравнение частотных диапазонов

| Стандарт | UC200T | EC21 | EC25 | EG21-G | EG25-G |
|---|---|---|---|---|---|
| GSM | 850/900/1800/1900 | — | — | — | — |
| WCDMA | B1/B2/B5/B8 | — | — | — | — |
| LTE FDD | — | B1/B3/B5/B7/B8/B20 | B1–B5/B7/B8/B20/B28/B38–B41 | B1/B3/B7/B8/B20/B28 | B1/B3/B5/B7/B8/B20/B28 |
| LTE TDD | — | — | B38/B39/B40/B41 | B38/B40/B41 | B38/B40/B41 |

---

## 7. Связанные документы

- [[pcb-design-guideline]]
- [[compatible-design-ec200a-ec2x]]
- [[compatible-design-ec200x-ec2x]]
- [[quectel-ec25-gateway]]
