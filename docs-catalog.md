---
type: research
title: EC25-EUX — Полный каталог документации Quectel
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, documentation, catalog, pdf, at-commands, hardware]
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
  - "[[07_Projects/quectel-ec25-gateway/documentation]]"
---

# Каталог документации — Quectel EC25 Series

← [[quectel-ec25-gateway]]

**Источник:** https://www.quectel.com/product/lte-ec25-series/  
**Дата сохранения:** 2026-05-10

Ниже — полный список всех документов доступных на официальной странице EC25. Это самый надёжный источник — официальная документация Quectel.

---

## Как пользоваться этим каталогом

Когда нужен конкретный документ — зайди на https://www.quectel.com/product/lte-ec25-series/ → вкладка "Documents" → найди по названию → скачай.

---

## Применимость документов к EC25-EUX

Большинство документов написаны для серии **EC2x** (EC25/EC21/EC20). EC25-EUX входит в эту серию — все эти документы применимы напрямую.

Маркировка в названиях:
- `EC2x` → применимо к EC25-EUX ✓
- `EC25` → применимо к EC25-EUX ✓
- `EG2x` → EG25-G (тот же чип MDM9207, многое переносимо)
- `EG9x` → другая серия (EG91/EG95)

---

## AT Commands Manual ⭐ (самое важное)

| Документ | Размер | Зачем нужен |
|---------|--------|------------|
| **EC2x&EG2x&EG9x&EM05 AT Commands Manual V2.2** | 1.64 MB | **Главный справочник** — все AT-команды с параметрами и примерами |
| EC2x&EG2x&EG9x&EM05 QCFG AT Commands Manual V1.6 | 747 KB | Расширенная конфигурация модуля (QCFG) |
| EC2x&EG2x&EG9x&EM05 QSIMCFG AT Commands Manual V1.0 | 243 KB | Управление SIM картой |

**Ключевые AT-команды (из этих документов):**

```
=== Диагностика ===
ATI                    → модель (EC25-EUX)
AT+QGMR               → версия прошивки
AT+CIMI               → IMSI (SIM)
AT+CSQ                → сигнал (0-31)
AT+CPSI?              → оператор + частота
AT+QTEMP              → температура чипа

=== Сеть ===
AT+COPS?              → текущий оператор
AT+QNWINFO            → технология сети (LTE/WCDMA/GSM)
AT+CGDCONT=1,"IP","apn.name"   → настроить APN
AT+CGACT=1,1          → активировать PDP контекст
AT+QIOPEN=...         → открыть TCP/UDP сокет

=== MQTT ===
AT+QMTCFG="ssl",1,1,1         → включить TLS
AT+QMTOPEN=1,"host",port      → подключиться к MQTT broker
AT+QMTCONN=1,"clientID"       → MQTT connect
AT+QMTSUB=1,1,"topic",qos     → подписаться на topic
AT+QMTPUBEX=1,1,0,0,"t","msg" → опубликовать сообщение
AT+QMTDISC=1          → отключиться

=== Файловая система (UFS) ===
AT+QFUPL="file.pem",<size>    → загрузить файл на EC25
AT+QFLST="UFS:*"     → список файлов
AT+QFDEL="UFS:file.pem"       → удалить файл

=== SSL/TLS ===
AT+QSSLCFG="cacert",1,"UFS:ca.pem"
AT+QSSLCFG="clientcert",1,"UFS:cc.pem"
AT+QSSLCFG="clientkey",1,"UFS:ck.pem"
AT+QSSLCFG="seclevel",1,2      → взаимная аутентификация
AT+QSSLCFG="sslversion",1,4   → TLS 1.2

=== GNSS / GPS ===
AT+QGPS=1             → включить GPS
AT+QGPSLOC=2          → текущие координаты
AT+QGPSEND            → выключить GPS

=== QuecOpen / ADB ===
AT+QADBKEY?           → challenge для разблокировки ADB
AT+QADBKEY="<passcode>"        → разблокировать ADB
AT+QFASTBOOT          → войти в fastboot режим
AT+QDAI               → конфигурация аудио

=== Прошивка (OTA) ===
AT+QFOTADL="http://..."        → скачать и установить прошивку
AT+QCFG="usbnet",0    → режим USB сети (ECM/RNDIS/MBIM)

=== Power management ===
AT+QSCLK=1            → включить sleep mode
AT+QPSMTIMER=...      → PSM таймеры (power saving mode)
AT+CEDRXS=2,4,"1000"  → eDRX настройки

=== RS485 / GPIO ===
AT+QCFG="gpio",<...>  → управление GPIO пинами
AT+QIOEXP=...         → IO expander команды
```

---

## Application Notes (гайды по конкретным задачам)

| Документ | Размер | Суть |
|---------|--------|-----|
| **MQTT Application Note V1.4** | 315 KB | MQTT publish/subscribe, примеры кода |
| **TCP(IP) Application Note V1.6** | 450 KB | TCP/UDP сокеты, примеры |
| **HTTP(S) Application Note V1.2** | 465 KB | HTTP GET/POST, HTTPS |
| **SSL Application Note V1.3** | 278 KB | TLS настройка, сертификаты |
| **GNSS Application Note V1.6** | 526 KB | GPS/GLONASS, NMEA, примеры |
| **FTP(S) Application Note V1.3** | 365 KB | FTP загрузка/выгрузка файлов |
| **FILE Application Note V1.3** | 313 KB | Работа с UFS файловой системой |
| **Data Call Application Note V1.0** | 3.43 MB | Настройка интернета (dial-up/ECM) |
| **PPP Application Note V1.2** | 1.29 MB | PPP соединение |
| **Low Power Mode Application Note V1.1** | 268 KB | PSM, eDRX, sleep modes |
| **LwM2M Application Note V1.1** | 247 KB | Lightweight M2M протокол (CoAP) |
| **DFOTA Upgrade Guide V1.4** | 234 KB | OTA обновление прошивки |
| **Secure DFOTA Mechanism V1.0** | 276 KB | Безопасное OTA |
| **Network Application Note V1.0** | 414 KB | Настройка сети, APN, роуминг |
| **USB Descriptor Introduction V1.2** | 276 KB | USB порты, VID/PID, интерфейсы |
| **Power Back-off Application Note V1.0** | 273 KB | Управление мощностью передатчика |
| **Secure Boot Application Note V1.0** | 590 KB | Верификация прошивки при загрузке |
| **Security Feature Application Note V1.1** | 188 KB | Безопасность: TrustZone, Secure Boot |
| **IMS Application Note V1.0** | 531 KB | VoLTE, IMS |
| **MMS Application Note V1.2** | 256 KB | MMS сообщения |
| **SMTP Application Note V1.2** | 240 KB | Email через модем |
| **QuecCell Application Note V1.2** | 261 KB | Сотовые функции |
| **RF FTM Application Note V1.0** | 347 KB | Тестирование RF (factory test) |
| **Bluetooth Application Note V1.2** | 339 KB | BT функции (EG25-G + EC2x) |
| **Wi-Fi Application Note V1.5** | 416 KB | Wi-Fi через EC2x |
| **Socket Forwarding Application Note V1.1** | 300 KB | Прозрачный режим (serial → TCP) |
| **TTS Application Note V1.0** | 285 KB | Text-to-Speech |
| **Terminal Device Development Notes V1.0** | 152 KB | Разработка под EC25 |
| **Software Configuration for AT&T V1.0** | 205 KB | AT&T настройки |
| **UAC Application Note V1.0** | 324 KB | USB audio class |

---

## Hardware Development Resources ⭐

| Документ | Размер | Зачем нужен |
|---------|--------|------------|
| **EC25 Series Hardware Design V2.8** | 2.25 MB | **Полная схемотехника** — пины, питание, интерфейсы, рекомендуемая разводка PCB |
| EC2x&EG2x Series PCB Design Guide V1.3 | 5.45 MB | Правила трассировки PCB, антенная линия |
| EC200x&EC2x Compatible Design V1.0 | 769 KB | Совместимость EC25 с EC200x (замена) |
| EC200A&EC2x Compatible Design V1.0 | 890 KB | Совместимость EC25 с EC200A |
| EC2x&EG2x-G&UC200T Compatible Design V1.2 | 1.19 MB | Совместимость между сериями |
| Antenna Design Guide V3.4 | 1.14 MB | Дизайн антенн для LTE/GNSS |

**Из Hardware Design V2.8 — ключевые данные для EC25-EUX:**

```
Питание:
- VCC: 3.0–3.6V (типичное 3.3V)
- Ток в idle: 18.51 mA
- Ток в sleep: 1.69 mA
- Ток в передаче (LTE): до 750 mA пиковый

LGA пины (68 контактов):
- Pin 1-4: GND
- Pin 5-8: VCC (4 пина питания)
- Pin 9: USB_VBUS
- Pin 10: USB_DM
- Pin 11: USB_DP
- Pin 12: DBG_RXD (debug UART)  ← 1.8V
- Pin 13: DBG_TXD (debug UART)  ← 1.8V
- Pin 14: UART_TXD (AT commands)
- Pin 15: UART_RXD
- Pin 16: UART_CTS
- Pin 17: UART_RTS
- Pin 22-24: I2C (SDA/SCL)
- Pin 25: SPI_MISO
- Pin 26: SPI_MOSI
- Pin 27: SPI_CLK
- Pin 28: SPI_CS
- Pin 37: RESET_N (active low)
- Pin 38: PWRKEY
- Pin 46: W_DISABLE
- Pin 55-57: GPIO (3 штуки)
- Pin 58: ADC (0-1.8V аналоговый вход)
- Pin 61: SIM_CLK
- Pin 62: SIM_DATA
- Pin 63: SIM_RST
- Pin 64: SIM_VDD
- Pin 65: SIM_PRESENCE
- Pin 67: ANT_MAIN (основная антенна, 50Ω)
- Pin 68: ANT_DIV (дайверсити антенна)
- Pin 69: ANT_GNSS (GPS антенна)

Boot mode пины:
- USB_BOOT (замкнуть на GND при старте → EDL mode)
```

---

## AWS IoT Guidelines

| Документ | Размер | Зачем нужен |
|---------|--------|------------|
| EC2x&EG9x AWS IoT Platform Access Guide | 1.20 MB | Подключение к AWS IoT Core (уже проанализирован — см. [[aws-iot-guide]]) |

---

## ToolKit (инструменты прошивки) ⭐

| Документ/Инструмент | Размер | Зачем нужен |
|---------|--------|------------|
| **QFlash V8.0** | 326 MB | GUI утилита для прошивки (Windows) |
| EC25&EC21&EC20 R2.0 QFlash Linux&Android User Guide V1.0 | 793 KB | Инструкция по QFlash на Linux |

**QFlash V8.0** — самая новая версия. Предыдущие упоминания в документах ссылались на V4.x/V5.x — теперь актуальна **V8.0**.

---

## Drivers (драйверы)

| Документ | Размер | Зачем нужен |
|---------|--------|------------|
| Windows USB Driver (Q) NDIS V2.8 | 9.92 MB | **Драйвер для Windows** — чтобы EC25 появился как /dev/ttyUSB* |
| Windows USB Drivers Installation Guide V1.2 | 2.11 MB | Инструкция по установке на Windows |
| Linux Android QMI WWAN Driver V1.3 | 1.26 MB | Драйвер Linux (qmi_wwan) |
| Android RIL Driver aidl1 V4.2 | 1.96 MB | Android RIL v1 |
| Android RIL Driver aidl2 V4.3 | 1.99 MB | Android RIL v2 |
| Android RIL Driver aidl3 V4.4 | 2.01 MB | Android RIL v3 |
| Android GNSS Driver User Guide V1.3 | 446 KB | GPS драйвер для Android |

---

## User Guides

| Документ | Размер | Зачем нужен |
|---------|--------|------------|
| Software Thermal Management Guide V2.0 | 213 KB | Управление температурой, throttling |
| Antenna Design Guide V3.4 | 1.14 MB | Рекомендации по антеннам |

---

## Наиболее важные документы для нашей задачи

### Приоритет 1 — прочитать сразу

1. **EC25 Series Hardware Design V2.8** — полный пинаут LGA, питание, интерфейсы. Нужен для поиска BOOT пина и debug UART на плате
2. **AT Commands Manual V2.2** — полный справочник. Открывать при работе с AT консолью
3. **FILE Application Note V1.3** — работа с UFS файловой системой (загрузка сертификатов, файлы OEM)
4. **QFlash Linux User Guide V1.0** — прошивка на macOS/Linux

### Приоритет 2 — если нужна специфическая функция

5. **MQTT Application Note V1.4** — если OEM использует MQTT (скорее всего да)
6. **SSL Application Note V1.3** — если нужно настроить TLS соединение
7. **Low Power Mode Application Note V1.1** — если плата должна экономить батарею
8. **Secure Boot Application Note V1.0** — если прошивка подписана и не хочет запускать чужой код

### Приоритет 3 — для разработки своего решения

9. **TCP(IP) Application Note V1.6** — прямые TCP/UDP сокеты
10. **HTTP(S) Application Note V1.2** — REST API вызовы
11. **GNSS Application Note V1.6** — если нужно GPS

---

## Структура USB портов (из USB Descriptor doc)

```
При подключении EC25-EUX к компьютеру:

VID: 0x2C7C  PID: 0x0125

Интерфейсы:
Interface 0: DM (Diagnostic)     → /dev/ttyUSB0  ← для QFlash/QFIL
Interface 1: NMEA / GNSS         → /dev/ttyUSB1  ← GPS данные
Interface 2: AT commands         → /dev/ttyUSB2  ← AT консоль
Interface 3: PPP / данные        → /dev/ttyUSB3  ← интернет
Interface 4: (резерв)
Interface 5: ADB (QuecOpen)      → adb shell     ← доступ к Linux

В EDL режиме (восстановление):
VID: 0x05C6  PID: 0x9008
```

---

## Product Specs Summary (с сайта)

| Параметр | Значение |
|----------|---------|
| Стандарт | LTE Cat 4, 3GPP Rel-11 |
| LTE DL/UL | 150/50 Mbps |
| Форм-фактор | LCC 32×29×2.4 мм |
| Температура | -40°C до +85°C |
| GNSS | GPS + ГЛОНАСС + BeiDou + Galileo + QZSS |
| Дополнительно | DFOTA, DTMF, MIMO, VoLTE |

**EC25-EUX конкретно (EMEA extended):**
- LTE-FDD: B1/B3/B7/B8/B20/B28A
- LTE-TDD: B38/B40/B41
- WCDMA: B1/B8
- GSM: B3/B8
- Уникальность: B28A (700 MHz APT) — критично для сельской EU/MENA покрытия

---

## Связанное оборудование (EVB для разработки)

Если нужен evaluation board для тестирования без OEM платы:
- **LTE OPEN EVB kit** — официальный отладочный стенд Quectel
- **UMTS & LTE EVB kit** — старший вариант

Продаются напрямую у Quectel или через дистрибьюторов.

---

## White Papers (технические статьи)

- **EV charging white paper** (2022) — как модули Quectel используются в зарядных станциях для EV. Релевантно для нашей battery swap станции.
- **Remote tank monitoring** (2023) — мониторинг удалённых резервуаров (похожая IoT архитектура)
- **FWA white paper 2024** — Fixed Wireless Access

---

## Версии документов — что актуально (2026)

| Документ | Версия на сайте | В наших заметках | Примечание |
|---------|----------------|----------------|-----------|
| AT Commands Manual | V2.2 | V1.3 (старая) | Скачать V2.2 — новая |
| Hardware Design | V2.8 | V2.4 (старая) | Скачать V2.8 — новая |
| QFlash | V8.0 | V5.x упоминалась | V8.0 актуальная |
| MQTT App Note | V1.4 | — | Скачать |
| AWS IoT Guide | V1.0 | ✓ уже проанализирован | [[aws-iot-guide]] |

---

## Связанные файлы в проекте

- [[quectel-ec25-gateway]] — главный индекс
- [[hardware]] — детали MDM9207, пины
- [[software]] — AT команды (расширенная версия)
- [[aws-iot-guide]] — анализ AWS IoT PDF
- [[flashing]] — прошивка
- [[documentation]] — все внешние ссылки

