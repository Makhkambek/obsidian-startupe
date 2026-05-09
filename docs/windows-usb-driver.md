---
type: research
title: Quectel Windows USB Driver (Q) NDIS V2.8
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, driver, windows, usb, ndis]
source: quectel_windows_usb_driverq_ndis_v2-8_en.zip
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Quectel Windows USB Driver (Q) NDIS V2.8

## Описание

Драйвер USB для Windows, обеспечивающий работу модемов Quectel через интерфейс NDIS (Network Driver Interface Specification). Версия Q (Quectel) — расширенный вариант с поддержкой специфических возможностей модемов Quectel. Пакет поставляется в виде установщика `setup.exe` с графическим интерфейсом. Текстовых исходных файлов (.inf, .c, .h) в архиве нет — только бинарный установщик.

## Структура пакета (полный список файлов)

```
windows_ndis/
├── setup.exe                                          # Установщик драйвера (GUI)
└── Quectel_Windows_USB_Driver(Q)_NDIS_Installation_Guide_V2.5.pdf
```

> **Примечание:** Архив содержит только два файла. Файлы `.inf`, `.cat`, `.sys` и прочие компоненты драйвера упакованы внутри `setup.exe` и извлекаются им в процессе установки. Исходный код недоступен.

## Установка

Подробная инструкция содержится в PDF `Quectel_Windows_USB_Driver(Q)_NDIS_Installation_Guide_V2.5.pdf`.

### Общая процедура

1. Подключить модем Quectel к компьютеру по USB
2. Запустить `setup.exe` от имени администратора
3. Следовать инструкциям мастера установки
4. После установки в диспетчере устройств появятся COM-порты и сетевой адаптер NDIS

### Требования к системе

- ОС: Windows 7 / 8 / 8.1 / 10 / 11 (x86 и x64)
- Права администратора для установки
- Подключённый USB-модем Quectel

### Проверка установки

После успешной установки в диспетчере устройств (`devmgmt.msc`) должны появиться:
- **Ports (COM & LPT):** несколько COM-портов (AT-команды, диагностика, NMEA)
- **Network adapters:** Quectel USB NDIS Ethernet Adapter

## Поддерживаемые устройства

Согласно линейке Quectel, драйвер NDIS V2.8 поддерживает:
- EC21 / EC25 (LTE Cat 1/4)
- EG06 / EG12 / EG18 (LTE Cat 6/12/18)
- EP06 / EP12 (LTE Cat 6/12 для ПК)
- EM06 / EM12 (встраиваемые LTE Cat 6/12)
- BG96 (LTE Cat M1/NB1 + GNSS)
- AG35 (автомобильный LTE)
- RM500Q / RM502Q (5G Sub-6)
- RG500Q / RG502Q (5G)

## Режим NDIS

NDIS-драйвер создаёт виртуальный сетевой адаптер Ethernet. В отличие от PPP-режима:
- Более высокая производительность
- Поддержка множественных PDP-контекстов
- Нет необходимости в дополнительном dial-up соединении
- Совместим с Windows Connection Manager

## Примечания

- `setup.exe` — самораспаковывающийся пакет; `.inf`-файлы внутри него не доступны без распаковки
- Для получения `.inf`-файлов можно использовать: `setup.exe /extract` или архиватор типа 7-zip
- Версия драйвера: V2.8; Версия руководства по установке: V2.5

## Связанные документы

- `Quectel_Windows_USB_Driver(Q)_NDIS_Installation_Guide_V2.5.pdf` — основное руководство
- [[linux-qmi-wwan-driver]] — аналогичный драйвер для Linux
- [[android-ril-driver-aidl1]] — Android RIL Driver
