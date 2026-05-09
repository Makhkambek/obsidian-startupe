---
type: research
title: EG25-G & EC2x Series Bluetooth Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, bluetooth, ble, spp, hfp, gatt, at-commands]
source: quectel_eg25-gec2x_series_bluetooth_application_note_v1-2.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EG25-G & EC2x Series Bluetooth Application Note

**Версия:** v1.2  
**Применимые модули:** EC20-CE, EC21 Series, EC25 Series, EG25-G  
**Источник:** `quectel_eg25-gec2x_series_bluetooth_application_note_v1-2.pdf`

---

## Обзор

Документ описывает Bluetooth-функционал модулей серии EC2x и EG25-G. Модули поддерживают три Bluetooth-профиля:

- **BLE GATT** — Bluetooth Low Energy, GATT-сервер/клиент для IoT-приложений
- **SPP** — Serial Port Profile, прозрачная передача данных через Bluetooth
- **HFP-AG** — Hands-Free Profile Audio Gateway, голосовые вызовы через Bluetooth-гарнитуру

---

## Глава 1. Типы AT-команд

| Тип | Синтаксис | Описание |
|-----|-----------|----------|
| Test Command | `AT+<CMD>=?` | Возвращает список поддерживаемых параметров |
| Read Command | `AT+<CMD>?` | Читает текущее значение параметра |
| Write Command | `AT+<CMD>=<param>` | Устанавливает значение параметра |
| Execution Command | `AT+<CMD>` | Выполняет команду без параметров |

---

## Глава 2. AT-команды Bluetooth

### 2.1. AT+QBTPWR — Управление питанием Bluetooth

Включает/выключает Bluetooth модуль.

```
AT+QBTPWR=<op>
```

| Параметр | Значения |
|----------|----------|
| `<op>` | 0 — выключить BT; 1 — включить BT (только BLE+SPP); 2 — включить BT с HFP-AG |

**Примеры:**
```
AT+QBTPWR=1    // Включить Bluetooth (BLE/SPP режим)
OK

AT+QBTPWR=2    // Включить Bluetooth с поддержкой HFP-AG
OK
```

---

### 2.2. AT+QBTSCAN — Поиск Bluetooth-устройств

Включает/выключает сканирование видимых BT-устройств.

```
AT+QBTSCAN=<op>
```

| Параметр | Значения |
|----------|----------|
| `<op>` | 0 — остановить сканирование; 1 — начать сканирование |

**URC при обнаружении устройства:**
```
+QBTSEARCHDEVICES: <address>,<name>,<class>,<rssi>
```

**Пример:**
```
AT+QBTSCAN=1          // Начать сканирование
OK
+QBTSEARCHDEVICES: "2000:00:00893c","HeadsetDevice",0x240404,-45
AT+QBTSCAN=0          // Остановить сканирование
OK
```

---

### 2.3. BLE GATT — команды сервера

#### AT+QBTGATREG — Регистрация в GATT-сервисе

```
AT+QBTGATREG=<op>
```

| Параметр | Значения |
|----------|----------|
| `<op>` | 1 — зарегистрироваться; 0 — отменить регистрацию |

**Ответ:** `+QBTGATREG: <op>,<appID>`

**Пример:**
```
AT+QBTGATREG=1
+QBTGATREG: 1,131106
OK
```

---

#### AT+QBTGATDBALC — Выделение базы данных GATT

```
AT+QBTGATDBALC=<appID>,<size>,<type>
```

| Параметр | Описание |
|----------|----------|
| `<appID>` | ID приложения из AT+QBTGATREG |
| `<size>` | Размер базы данных (байт) |
| `<type>` | 0 — тип по умолчанию |

**Пример:**
```
AT+QBTGATDBALC=131106,200,0
OK
```

---

#### AT+QBTGATSS — Добавление GATT-сервиса

```
AT+QBTGATSS=<op>,<appID>,<serviceID>,<UUID>,<isPrimary>
```

| Параметр | Описание |
|----------|----------|
| `<op>` | 1 — добавить сервис |
| `<appID>` | ID приложения |
| `<serviceID>` | ID сервиса (задаётся пользователем) |
| `<UUID>` | UUID сервиса |
| `<isPrimary>` | 1 — первичный сервис |

**Пример:**
```
AT+QBTGATSS=1,131106,1,6154,1
OK
```

---

#### AT+QBTGATSC — Добавление характеристики GATT

```
AT+QBTGATSC=<op>,<appID>,<serviceID>,<charID>,<UUID>,<permission>,<property>,<maxLen>,<value>
```

| Параметр | Описание |
|----------|----------|
| `<op>` | 1 — добавить характеристику |
| `<charID>` | ID характеристики |
| `<UUID>` | UUID характеристики |
| `<permission>` | Права доступа (7 = Read+Write+Notify) |
| `<property>` | Свойства (18 = Read+Write; 16 = Notify; 6 = Read+Write; 32 = Indicate) |
| `<maxLen>` | Максимальная длина значения (байт) |
| `<value>` | Начальное значение (строка) |

**Примеры:**
```
AT+QBTGATSC=1,131106,1,1,10793,7,18,16,"quectel"   // Характеристика с Read+Write
AT+QBTGATSC=1,131106,1,2,10777,7,6,32,"quectel"    // Характеристика с Indicate
```

---

#### AT+QBTGATSD — Добавление дескриптора GATT

```
AT+QBTGATSD=<op>,<appID>,<serviceID>,<charID>,<descID>,<UUID>,<permission>,<maxLen>,<type>,<value>
```

**Пример:**
```
AT+QBTGATSD=1,131106,1,1,1,10498,7,2,0,"quectel"
OK
```

---

#### AT+QBTGATSA — Активация базы данных сервиса

```
AT+QBTGATSA=<appID>,<serviceID>,<op>
```

| `<op>` | 1 — активировать |

**Пример:**
```
AT+QBTGATSA=131106,1,1
OK
```

---

#### AT+QBTGATDA — Добавление базы данных

```
AT+QBTGATDA=<appID>
```

**Пример:**
```
AT+QBTGATDA=131106
OK
```

---

#### AT+QBTGATPER — Запуск режима Peripheral

```
AT+QBTGATPER=<appID>
```

**Пример:**
```
AT+QBTGATPER=131106
OK
```

---

#### AT+QBTGATSNTFY — Отправка Notification клиенту

```
AT+QBTGATSNTFY=<connID>,<appID>,<serviceID>,<charID>,<len>,<data>
```

---

#### AT+QBTGATSINDC — Отправка Indication клиенту

```
AT+QBTGATSINDC=<connID>,<appID>,<serviceID>,<charID>,<len>,<data>
```

---

### 2.4. BLE GATT — команды клиента

#### AT+QBTGATCCON — Подключение к GATT-серверу

```
AT+QBTGATCCON=<op>,<appID>,<address>
```

| `<op>` | 1 — подключиться; 0 — отключиться |

---

#### AT+QBTGATCDISC — Обнаружение сервисов на сервере

```
AT+QBTGATCDISC=<connID>,<appID>,<type>
```

---

#### AT+QBTGATCRD — Чтение характеристики

```
AT+QBTGATCRD=<connID>,<appID>,<serviceID>,<charID>
```

---

#### AT+QBTGATCWR — Запись в характеристику

```
AT+QBTGATCWR=<connID>,<appID>,<serviceID>,<charID>,<len>,<data>
```

---

### 2.5. SPP — Serial Port Profile

#### AT+QBTSPPACT — Активация SPP

```
AT+QBTSPPACT=<op>
```

| `<op>` | 1 — активировать; 0 — деактивировать |

**Пример:**
```
AT+QBTPWR=1        // Включить Bluetooth
OK
AT+QBTSPPACT=1     // Активировать SPP
OK
```

---

#### AT+QBTSPPCON — Подключение SPP

```
AT+QBTSPPCON=<op>[,<address>]
```

| `<op>` | 1 — подключиться; 0 — отключиться |

---

#### AT+QBTSPPSEND — Отправка данных через SPP

```
AT+QBTSPPSEND=<connID>,<len>
```

Затем вводятся данные, оканчиваемые CTRL+Z.

---

### 2.6. HFP-AG — Hands-Free Profile Audio Gateway

#### AT+QBTAVREG — Регистрация AV-функции

```
AT+QBTAVREG=<op>
```

| `<op>` | 1 — зарегистрироваться |

**Пример:**
```
AT+QBTAVREG=1
OK
```

---

#### AT+QBTAVACT — Активация AV-функции

```
AT+QBTAVACT=<op>
```

| `<op>` | 1 — активировать; 0 — деактивировать |

**Пример:**
```
AT+QBTAVACT=1
OK
```

---

#### AT+QBTAVCON — Подключение AV-функции

```
AT+QBTAVCON=<op>[,<address>][,<conn_ID>]
```

| Параметр | Значения |
|----------|----------|
| `<op>` | 0 — отключиться; 1 — подключиться; 2 — отменить подключение |
| `<address>` | MAC-адрес BT-устройства (строка) |

**Пример:**
```
AT+QBTAVCON=1,"2000:00:00893c"
+QBTAVCON: 1,83245    // conn_ID = 83245
OK
```

---

#### AT+QBTHFGCON — Подключение HFP-AG

```
AT+QBTHFGCON=<op>,<address>
```

| `<op>` | 1 — подключиться; 0 — отключиться |

**Пример:**
```
AT+QBTHFGCON=1,"2000:00:00893c"
+QBTHFGCONNECT: 83245,"2000:00:00893c"
OK
```

---

## Глава 3. URCs (Unsolicited Result Codes)

### BLE GATT URCs

| URC | Описание |
|-----|----------|
| `+QBTGATSCON: <connID>,<address>` | Клиент подключился к GATT-серверу |
| `+QBTGATSDCON: <connID>,<address>` | Клиент отключился от GATT-сервера |
| `+QBTGATSRRSP: <connID>,<appID>,<serviceID>,<charID>,<offset>,<len>,<data>` | Запрос на чтение характеристики |
| `+QBTGATSWRSP: <connID>,<appID>,<serviceID>,<charID>,<len>,<data>` | Запрос на запись характеристики |

### SPP URCs

| URC | Описание |
|-----|----------|
| `+QBTSPPCONNECT: <connID>,<address>` | SPP-подключение установлено |
| `+QBTSPPDISCONNECT: <connID>` | SPP-подключение разорвано |
| `+QBTSPPDATAIND: <connID>,<len>` | Получены данные через SPP |

### HFP-AG URCs

| URC | Описание |
|-----|----------|
| `+QBTAVCONNECT: <connID>,<address>` | AV-подключение установлено |
| `+QBTAVDISCONNECT: <connID>` | AV-подключение разорвано |
| `+QBTHFGCONNECT: <connID>,<address>` | HFP-AG подключение установлено |
| `+QBTHFGDISCONNECT: <connID>` | HFP-AG подключение разорвано |
| `+QBTHFGANSWER: <connID>` | Вызов отвечен |
| `+QBTHFGREJECT: <connID>` | Вызов отклонён |
| `+QBTSEARCHDEVICES: <address>,<name>,<class>,<rssi>` | Обнаружено BT-устройство при сканировании |

---

## Глава 4. Примеры

### 4.1. BLE GATT — Пример коммуникации

Полный пример настройки GATT-сервера и запуска режима peripheral:

```
AT+QBTPWR=1
OK
AT+QBTGATREG=1                              // Зарегистрироваться в GATT → appID = 131106
+QBTGATREG: 1,131106
OK
AT+QBTGATDBALC=131106,200,0                 // Выделить 200 байт для базы данных
OK
AT+QBTGATSS=1,131106,1,6154,1              // Добавить первичный сервис UUID=6154
OK
AT+QBTGATSC=1,131106,1,1,10793,7,18,16,"quectel"  // Добавить характеристику UUID=10793
OK
AT+QBTGATSD=1,131106,1,1,1,10498,7,2,0,"quectel"  // Добавить дескриптор UUID=10498
OK
AT+QBTGATSC=1,131106,1,2,10777,7,6,32,"quectel"   // Добавить характеристику UUID=10777
OK
AT+QBTGATSA=131106,1,1                     // Активировать сервис
OK
AT+QBTGATDA=131106                          // Добавить базу данных
OK
AT+QBTGATPER=131106                         // Запустить peripheral-режим
OK
// Теперь модуль виден как BLE-устройство для центральных устройств
// При подключении клиента придёт URC:
+QBTGATSCON: 1,"AA:BB:CC:DD:EE:FF"
// При запросе чтения клиентом:
+QBTGATSRRSP: 1,131106,1,1,0,7,"quectel"
// При записи клиентом:
+QBTGATSWRSP: 1,131106,1,2,7,"newdata"
```

---

### 4.2. SPP — Активация и использование

```
AT+QBTPWR=1        // Включить Bluetooth
OK
AT+QBTSPPACT=1     // Активировать SPP-профиль
OK
// После подключения SPP-клиента:
+QBTSPPCONNECT: 1,"AA:BB:CC:DD:EE:FF"
// Получение данных:
+QBTSPPDATAIND: 1,12
AT+QBTSPPSEND=1,5  // Отправить 5 байт клиенту
> hello
OK
```

---

### 4.3. HFP-AG — Подключение и вызов

```
AT+QBTPWR=2                             // Включить BT с поддержкой HFP-AG
OK
AT+QBTSCAN=1                            // Начать сканирование устройств
OK
+QBTSEARCHDEVICES: "2000:00:00893c","Headset",0x240404,-45
AT+QBTSCAN=0                            // Остановить сканирование
OK
AT+QBTAVREG=1                           // Зарегистрировать AV-функцию
OK
AT+QBTAVACT=1                           // Активировать AV
OK
AT+QBTAVCON=1,"2000:00:00893c"          // Подключить AV
+QBTAVCON: 1,83245
OK
+QBTAVCONNECT: 83245,"2000:00:00893c"
AT+QBTHFGCON=1,"2000:00:00893c"         // Подключить HFP-AG
OK
+QBTHFGCONNECT: 83245,"2000:00:00893c"
// При входящем вызове через гарнитуру:
+QBTHFGANSWER: 83245
// При завершении вызова:
+QBTHFGDISCONNECT: 83245
```

---

## Сокращения

| Аббревиатура | Расшифровка |
|-------------|-------------|
| BLE | Bluetooth Low Energy |
| GATT | Generic Attribute Profile |
| SPP | Serial Port Profile |
| HFP | Hands-Free Profile |
| AG | Audio Gateway |
| AV | Audio Video |
| URC | Unsolicited Result Code |
| UUID | Universally Unique Identifier |
