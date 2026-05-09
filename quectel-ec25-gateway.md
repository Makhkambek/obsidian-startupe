---
type: project
title: Quectel EC25-EUX Gateway — Research & Reflash
created: 2026-05-09
updated: 2026-05-09
status: active
tags: [hardware, iot, 4g, lte, quectel, ec25, qualcomm, mdm9207, reverse-engineering, battery-swap]
links:
  - "[[07_Projects/Projects]]"
---

# Quectel EC25-EUX Gateway

← [[07_Projects/Projects]]

---

## Контекст — откуда это взялось (читать первым)

Пользователь получил плату от стартапа и хочет понять: можно ли забрать существующий OEM-код с платы и/или перепрошить её. Это нужно для оценки — сможет ли он помочь стартапу с этим.

**Что за плата физически:**
- Зелёная PCB, установлена внутри оранжевого промышленного шкафа
- На шкафу видна цифра «6» — нумерованные отсеки
- Внутри шкафа: сама плата, блок питания с сотовой вентиляцией, автоматы DELIXI, клеммные колодки, датчик дыма
- Фотографии: `IMG_0405.jpg` — `IMG_0408.jpg` в папке Downloads

**Что за устройство целиком:**
С высокой вероятностью — **станция замены аккумуляторов для электровелосипедов** (battery swap cabinet). Каждый отсек — одна съёмная батарея. Клиент сканирует QR, открывает отсек, меняет батарею. Производители таких систем: TYCORUN, BITEAN, Yunku (Китай).

---

## Ключевое открытие — важно понять

На плате **только один главный чип** — Quectel EC25-EUX. Отдельного хост-процессора не видно. Это означает:

> OEM-код китайцев работает **внутри EC25** в режиме **QuecOpen** (встроенный Linux). Код живёт в разделе `/usrdata`. Его можно сдампить.

Это хорошая новость — не нужно бороться с read protection на STM32 или других MCU.

---

## Что такое Quectel и при чём тут Qualcomm

Это самая частая точка путаницы — зафиксировать раз и навсегда:

```
Quectel EC25-EUX
└── внутри стоит чип: Qualcomm MDM9207
```

- **Quectel** — тайваньская компания, делает **модуль** (корпус, антенный разъём, SIM-слот, разводка). Это «бренд коробки».
- **Qualcomm** — американская компания, делает **чипсет внутри** модуля (MDM9207 — процессор, радио, память).
- Аналогия: как MacBook (Apple) — снаружи Apple, внутри чип Intel/M-series.

**Почему это важно:** Все инструменты для дампа/прошивки (bkerler/edl, QFlash, QFirehose) работают с чипом Qualcomm MDM9207 внутри EC25. Говоришь «Quectel» — подразумеваешь Qualcomm внутри.

**Источники подтверждающие что EC25 и EG25-G — один чип (MDM9207):**
- Osmocom wiki EC25: https://osmocom.org/projects/quectel-modems/wiki/EC25
- M2MSupport EC25-A specs: https://m2msupport.net/m2msupport/product/quectel-ec25-a-4g-lte-hspa-umts-lcc-module-for-att-rogers-t-mobile-telus/
- M2MSupport EG25-G specs: https://m2msupport.net/m2msupport/product/quectel-wireless-eg25-g-4g-lte-lcc-module/
- Sixfab продаёт их как один товар «EG25/EC25»: https://sixfab.com/product/quectel-ec25-mini-pcie-4g-lte-module/

**Исправление:** ранее в заметках встречается MDM9607 — это ошибка. Правильно: **MDM9207**. MDM9207 и MDM9607 — родственные чипы одного семейства Qualcomm MDM9x07, EDL-процесс для обоих идентичен.

---

## Плата на фото из PineModems Wiki — другая или нет?

Пользователь нашёл фото синей платы с надписью `USB_BOOT` и модулем EG25-G (из документации PinePhone).

**Это другая плата:**
| | Плата пользователя | Плата с фото |
|--|--|--|
| Цвет PCB | Зелёная | Синяя |
| Модуль | EC25-EUX | EG25-G |
| Устройство | IoT gateway / battery swap | PinePhone (смартфон) |
| Маркировка | — | AL_QZ01_MB_V11 |

**Но чип внутри одинаковый — Qualcomm MDM9207.** Поэтому процесс дампа идентичен. Пины `USB_BOOT` (показанные красным на фото PinePhone) — тот же принцип и на плате пользователя.

---

## Можно ли забрать код — итоговый ответ

**ДА, возможно на 100%.** Причины:
1. EC25-EUX = Qualcomm MDM9207 = открытый EDL протокол
2. Инструмент `bkerler/edl` работает с этим чипом
3. Прецедент: Biktorgj сделал это с EG25-G (тот же чип) — написал кастомную прошивку для PinePhone
4. Одна команда дампит всё: `edl rl ./backup/ --genxml`

---

## Быстрая навигация по файлам

| Раздел | Файл | Что внутри |
|--------|------|-----------|
| Железо | [[hardware]] | Чип MDM9207, варианты EC25, USB порты, debug UART, разделы flash |
| Прошивка и AT | [[software]] | AT-команды (сеть/MQTT/GPS/HTTP), QuecOpen SDK, OpenWrt |
| Документация | [[documentation]] | PDF даташиты, GitHub репо, форумы, YouTube, XDA гайды |
| Компании | [[companies]] | OEM производители плат, battery swap компании, конкуренты |
| SaaS / Cloud | [[saas-cloud]] | Quectel DMP, ThingsBoard, EMQX, AWS, Aliyun, OCPP |
| Безопасность | [[security]] | CVE-2021-31698, FOTA backdoor, ADB root механизм |
| Прошивка (гайд) | [[flashing]] | Пошагово: QFlash / QFirehose / bkerler/edl / recovery |
| AWS IoT гайд | [[aws-iot-guide]] | X.509 сертификаты, MQTTS, AT-команды, Device Shadow |
| Каталог документации | [[docs-catalog]] | Все 50+ PDF с сайта Quectel, AT-команды, пины, версии |
| **Все PDF (30 файлов)** | [[docs/mqtt-application-note\|docs/]] | Полное содержимое всех скачанных PDF документов |

---

## Быстрые факты (скорректированные)

| Параметр | Значение |
|----------|---------|
| Модуль | Quectel EC25-EUX |
| Чипсет | **Qualcomm MDM9207** (ARM Cortex-A7 ~1.2 GHz) |
| OS внутри | Linux 3.18 LTS (через QuecOpen) |
| Вариант | EMEA — полосы LTE B1/B3/B7/B8/B20/B28A |
| USB ID | `0x2C7C` / `0x0125` |
| EDL USB ID | `0x05C6` / `0x9008` (режим восстановления) |
| Форм-фактор | LCC (припаян к плате) |
| Скорость | 150 Mbps DL / 50 Mbps UL |
| Flash | 256–512 MB NAND |
| RAM | ~100–256 MB |

---

## Архитектура системы (battery swap cabinet)

```
[Оранжевый шкаф / battery swap station]
│
├── [Quectel EC25-EUX] ← ЕДИНСТВЕННЫЙ главный процессор
│     ├── Qualcomm MDM9207 внутри
│     ├── Linux 3.18 + OEM-приложение в /usrdata
│     ├── RS485 шина → каждый отсек (замок, BMS, температура)
│     ├── SMA антенна → 4G → облако (MQTT/HTTP)
│     └── USB → диагностика / прошивка
│
├── [Блок питания] → 48/60/72V для зарядки батарей в отсеках
├── [DELIXI автоматы] → защита цепей
└── [Датчик дыма] → пожарная безопасность (Li-Ion горит)
```

---

## Первые шаги при следующем сеансе работы с платой

```bash
# Шаг 1 — подключить USB, найти порты
ls /dev/ttyUSB*           # Linux
ls /dev/cu.*              # macOS

# Шаг 2 — открыть AT консоль (обычно ttyUSB2)
screen /dev/ttyUSB2 115200

# Шаг 3 — узнать версию прошивки
ATI        # → Quectel EC25-EUX
AT+QGMR    # → EC25EUXGAR08A09M1G (например)
           # Если в ответе есть QUECOPEN → код внутри EC25

# Шаг 4 — СРАЗУ сделать дамп (до любых изменений!)
pip3 install edl
edl rl ./backup_$(date +%Y%m%d)/ --genxml

# Шаг 5 — посмотреть OEM-код
adb shell ls -la /usrdata/
adb pull /usrdata/ ./oem_code/
```

---

## Связи

- [[07_Projects/Projects]] — все hardware проекты
- [[07_Projects/quectel-ec25-gateway/hardware]] — железо
- [[07_Projects/quectel-ec25-gateway/flashing]] — как дампить
- [[07_Projects/quectel-ec25-gateway/documentation]] — все ссылки
