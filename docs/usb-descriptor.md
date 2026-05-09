---
type: research
title: EC2x&EG2x&EG9x&EM05 Series USB Descriptor Introduction v1.2
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, usb, descriptor, interface, endpoint]
source: quectel_ec2xeg2xeg9xem05_series_usb_descriptor_introduction_v1-2.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG2x&EG9x&EM05 Series USB Descriptor Introduction

Описание USB-дескрипторов для серии модулей Quectel LTE: EC2x (EC20-CE, EC21, EC25), EG2x (EG21-G, EG25-G, EG21-GL, EG25-GL), EG9x (EG91, EG95) и EM05. Документ охватывает Device Descriptor, Configuration Descriptor и все Interface/Endpoint Descriptors.

---

## 1. Поддерживаемые модули

| Модуль | USB Product ID |
|--------|---------------|
| EC20-CE | 0x0120 |
| EC21 | 0x0121 |
| EC25 | 0x0125 |
| EG21-G | 0x0121 |
| EG25-G | 0x0125 |
| EG91 | 0x0191 |
| EG95 | 0x0195 |
| EM05 | 0x030E |

**USB Vendor ID (idVendor):** `0x2C7C` (Quectel)

---

## 2. Device Descriptor (Дескриптор устройства)

Описывает USB-устройство в целом. Размер: 18 байт.

| Параметр | Знач. (Dec) | Знач. (Hex) | Описание |
|----------|-------------|-------------|----------|
| bLength | 18 | 0x12 | 18 байт |
| bDescriptorType | 1 | 0x01 | Device descriptor |
| bcdUSB | 512 | 0x0200 | USB 2.0 |
| bDeviceClass | 239 | 0xEF | Hybrid (многофункц.) |
| bDeviceSubClass | 2 | 0x02 | — |
| bDeviceProtocol | 1 | 0x01 | — |
| bMaxPacketSize0 | 64 | 0x40 | 64 байта (EP0) |
| idVendor | — | 0x2C7C | Quectel |
| idProduct | — | модель-зависимо | см. таблицу выше |
| bcdDevice | — | — | версия прошивки |
| iManufacturer | — | — | строка производителя |
| iProduct | — | — | строка продукта |
| iSerialNumber | — | — | серийный номер |
| bNumConfigurations | 1 | 0x01 | 1 конфигурация |

---

## 3. Configuration Descriptor (Дескриптор конфигурации)

Описывает одну конфигурацию устройства.

| Параметр | Знач. (Dec) | Знач. (Hex) | Описание |
|----------|-------------|-------------|----------|
| bLength | 9 | 0x09 | 9 байт |
| bDescriptorType | 2 | 0x02 | Configuration descriptor |
| wTotalLength | 428 | 0x01AC | 428 байт (все дескрипторы) |
| bNumInterfaces | 10 | 0x0A | 10 интерфейсов (0–8 + IAD) |
| bConfigurationValue | 1 | 0x01 | ID конфигурации |
| iConfiguration | 0 | 0x00 | — |
| bmAttributes | 160 | 0xA0 | Bus-powered + Remote Wakeup |
| bMaxPower | 250 | 0xFA | 500 мА (250 × 2 мА) |

---

## 4. Interface Descriptors (Дескрипторы интерфейсов)

Устройство имеет **10 интерфейсов** (0–8, плюс IAD для аудио). Каждый интерфейс выполняет отдельную функцию.

### Interface 0 — DM (Diagnostic/Modem)

Используется для диагностики (Qualcomm DM protocol).

| Параметр | Dec | Hex | Описание |
|----------|-----|-----|----------|
| bInterfaceNumber | 0 | 0x00 | — |
| bNumEndpoints | 2 | 0x02 | 2 эндпоинта |
| bInterfaceClass | 2 | 0x02 | CDC |
| bInterfaceSubClass | 6 | 0x06 | — |
| bInterfaceProtocol | 0 | 0x00 | — |

**Endpoint 0 (IN, Bulk):** bEndpointAddress=0x81, wMaxPacketSize=512 B  
**Endpoint 1 (OUT, Bulk):** bEndpointAddress=0x01, wMaxPacketSize=512 B

---

### Interface 1 — NMEA (GPS Output)

Вывод NMEA-данных от GPS-модуля.

| Параметр | Dec | Hex | Описание |
|----------|-----|-----|----------|
| bInterfaceNumber | 1 | 0x01 | — |
| bNumEndpoints | 3 | 0x03 | 3 эндпоинта |
| bInterfaceClass | 255 | 0xFF | Vendor-specific |
| bInterfaceSubClass | 0 | 0x00 | — |

**Endpoint 0 (IN, Interrupt):** bEndpointAddress=0x83, wMaxPacketSize=10 B, bInterval=9 мс  
**Endpoint 1 (IN, Bulk):** wMaxPacketSize=512 B  
**Endpoint 2 (OUT, Bulk):** wMaxPacketSize=512 B

---

### Interface 2 — AT Commands

Стандартный интерфейс для отправки AT-команд.

| Параметр | Dec | Hex | Описание |
|----------|-----|-----|----------|
| bInterfaceNumber | 2 | 0x02 | — |
| bNumEndpoints | 3 | 0x03 | 3 эндпоинта |
| bInterfaceClass | 255 | 0xFF | Vendor-specific |

**Endpoint 0 (IN, Interrupt):** bEndpointAddress=0x84, wMaxPacketSize=10 B, bInterval=9 мс  
**Endpoint 1 (IN, Bulk):** bEndpointAddress=0x82, wMaxPacketSize=512 B  
**Endpoint 2 (OUT, Bulk):** bEndpointAddress=0x02, wMaxPacketSize=512 B

---

### Interface 3 — Modem (PPP)

Используется для PPP-соединения (dial-up модем).

| Параметр | Dec | Hex | Описание |
|----------|-----|-----|----------|
| bInterfaceNumber | 3 | 0x03 | — |
| bNumEndpoints | 3 | 0x03 | 3 эндпоинта |
| bInterfaceClass | 255 | 0xFF | Vendor-specific |

**Endpoint 0 (IN, Interrupt):** bEndpointAddress=0x87, wMaxPacketSize=10 B, bInterval=9 мс  
**Endpoint 1 (IN, Bulk):** bEndpointAddress=0x86, wMaxPacketSize=512 B, Direction=IN, EndpointID=134  
**Endpoint 2 (OUT, Bulk):** bEndpointAddress=0x04, wMaxPacketSize=512 B, Direction=OUT, EndpointID=4

---

### Interface 4 — USB Net (Network Driver)

Сетевой интерфейс (ECM/RNDIS) для передачи данных.

| Параметр | Dec | Hex | Описание |
|----------|-----|-----|----------|
| bInterfaceNumber | 4 | 0x04 | — |
| bNumEndpoints | 3 | 0x03 | 3 эндпоинта |
| bInterfaceClass | 255 | 0xFF | Vendor-specific |
| bInterfaceSubClass | 255 | 0xFF | — |
| bInterfaceProtocol | 255 | 0xFF | — |

**Endpoint 0 (IN, Interrupt):** bEndpointAddress=0x89 (EP 137), wMaxPacketSize=8 B, bInterval=9 мс  
**Endpoint 1 (IN, Bulk):** bEndpointAddress=0x88 (EP 136), wMaxPacketSize=512 B  
**Endpoint 2 (OUT, Bulk):** bEndpointAddress=0x02 (EP 2), wMaxPacketSize=512 B

---

### Interface 5 — ADB (Android Debug Bridge)

Интерфейс для отладки через ADB (Android Debug Bridge).

| Параметр | Dec | Hex | Описание |
|----------|-----|-----|----------|
| bInterfaceNumber | 5 | 0x05 | — |
| bNumEndpoints | 2 | 0x02 | 2 эндпоинта |
| bInterfaceClass | 255 | 0xFF | Vendor-specific |
| bInterfaceSubClass | 66 | 0x42 | — |
| bInterfaceProtocol | 1 | 0x01 | — |
| iInterface | 7 | 0x07 | строковый дескриптор |

**Endpoint 0 (IN, Bulk):** bEndpointAddress=0x06 (EP 6), wMaxPacketSize=512 B  
**Endpoint 1 (IN, Bulk):** bEndpointAddress=0x8A (EP 138), wMaxPacketSize=512 B

---

### Interface 6 — Audio Control

Управляющий интерфейс для аудио (USB Audio Class).

| Параметр | Dec | Hex | Описание |
|----------|-----|-----|----------|
| bInterfaceNumber | 6 | 0x06 | — |
| bNumEndpoints | 0 | 0x00 | нет эндпоинтов |
| bInterfaceClass | 1 | 0x01 | Audio |
| bInterfaceSubClass | 1 | 0x01 | Audio Control |
| bInterfaceProtocol | 0 | 0x00 | — |
| iInterface | 8 | 0x08 | — |

---

### Interface 7 — Microphone (Audio Streaming IN)

Интерфейс микрофона (аудиопоток от устройства к хосту).

| Параметр | Dec | Hex | Описание |
|----------|-----|-----|----------|
| bInterfaceNumber | 7 | 0x07 | — |
| bNumEndpoints | 1 | 0x01 | 1 эндпоинт |
| bInterfaceClass | 1 | 0x01 | Audio |
| bInterfaceSubClass | 2 | 0x02 | Audio Streaming |

**Endpoint 0 (IN, Isochronous):** bEndpointAddress=0x8B (EP 139), wMaxPacketSize=2047 B

---

### Interface 8 — Loudspeaker (Audio Streaming OUT)

Интерфейс динамика/наушников (аудиопоток от хоста к устройству).

| Параметр | Dec | Hex | Описание |
|----------|-----|-----|----------|
| bInterfaceNumber | 8 | 0x08 | — |
| bNumEndpoints | 0 | 0x00 | нет эндпоинтов (alt setting 0) |
| bInterfaceClass | 1 | 0x01 | Audio |
| bInterfaceSubClass | 2 | 0x02 | Audio Streaming |
| iInterface | 13 | 0x0D | — |

---

## 5. Сводная таблица интерфейсов

| № | Название | Class | Функция | Эндпоинты |
|---|----------|-------|---------|-----------|
| 0 | DM | 0x02 (CDC) | Диагностика Qualcomm | IN Bulk 512B, OUT Bulk 512B |
| 1 | NMEA | 0xFF | GPS NMEA вывод | IN Int 10B/9ms, IN Bulk 512B, OUT Bulk 512B |
| 2 | AT | 0xFF | AT-команды | IN Int 10B/9ms, IN Bulk 512B, OUT Bulk 512B |
| 3 | Modem | 0xFF | PPP dial-up | IN Int 10B/9ms, IN Bulk 512B, OUT Bulk 512B |
| 4 | USB Net | 0xFF | Сетевой адаптер ECM/RNDIS | IN Int 8B/9ms, IN Bulk 512B, OUT Bulk 512B |
| 5 | ADB | 0xFF | Android Debug Bridge | IN Bulk 512B x2 |
| 6 | Audio Control | 0x01 | Управление аудио | нет |
| 7 | Microphone | 0x01 | Аудиовход (ISO IN) | IN Iso 2047B |
| 8 | Loudspeaker | 0x01 | Аудиовыход | нет (alt 0) |

---

## 6. Сокращения и термины

| Аббревиатура | Расшифровка |
|-------------|-------------|
| ADB | Android Debug Bridge |
| CDC | Communications Device Class |
| ECM | Ethernet Networking Control Model |
| GPS | Global Positioning System |
| IAD | Interface Association Descriptor |
| LTE | Long-Term Evolution |
| NMEA | National Marine Electronics Association 0183 |
| PPP | Point to Point Protocol |
| RNDIS | Remote Network Driver Interface Specification |
| USB | Universal Serial Bus |

---

## 7. Связанные документы

- Quectel_EC2x&EG2x&EG9x&EM05_Series_QCFG_AT_Commands_Manual
