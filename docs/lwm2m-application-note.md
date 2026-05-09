---
type: reference
title: "EC2x&EG2x&EG9x&EM05 Series LwM2M Application Note"
created: 2026-05-10
updated: 2026-05-10
status: active
tags:
  - quectel
  - ec25
  - lwm2m
  - coap
  - dtls
  - iot
  - device-management
  - at-commands
source: "quectel_ec2xeg2xeg9xem05_series_lwm2m_application_note_v1-1.pdf"
links: []
---

# EC2x&EG2x&EG9x&EM05 Series LwM2M Application Note

**Версия:** 1.1  
**Дата:** 2024-05-22  
**Применимые модули:** EC20-CE, EC21, EC25, EG21-G, EG25-G, EG21-GL, EG25-GL, EG91, EG95, EM05

---

## 1. Обзор OMA LwM2M

**LwM2M** (OMA Lightweight Machine-to-Machine) — лёгкий протокол управления устройствами для M2M/IoT-сетей. Разработан OMA (Open Mobile Alliance).

**Ключевые характеристики:**
- Основан на REST-архитектуре
- Транспортный протокол: **CoAP** (Constrained Application Protocol), UDP
- Безопасность: **DTLS** (Datagram TLS)
- Предназначен для управления ресурсоограниченными устройствами
- Поддерживает: регистрацию, обновление регистрации, дерегистрацию, Bootstrap

**Роли в протоколе:**
- **LwM2M Client** — модуль Quectel
- **LwM2M Server** — сервер управления устройствами оператора (например, Verizon, AT&T)
- **Bootstrap Server** — сервер первоначальной конфигурации

**Типы серверов (`<serverID>` для не-Verizon):**

| `<serverID>` | Тип |
|-------------|-----|
| 0 | Bootstrap Server |
| 1 | DM (Device Management) Server |
| 2 | Diagnostics Server |
| 3 | Repository Server |

**Типы серверов (`<serverID>` для Verizon):**

| `<serverID>` | Тип |
|-------------|-----|
| 100 | Bootstrap Server |
| 101 | Diagnostics Server |
| 102 | DM Server |
| 1000 | Repository Server |

---

## 2. AT-команды LwM2M

### 2.1 AT+QLWCFG — Настройка параметров LwM2M

**Максимальное время ответа:** 150 мс  
**Конфигурации сохраняются автоматически** (кроме `nettype`)

#### 2.1.1 Конфигурация безопасности

```
AT+QLWCFG="security"[,<serverID>[,<SSID>,<server_addr>,<bootstrap>,<security_mode>[,<pskID>,<psk_key>]]]
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<serverID>` | ID сервера (0–3 / Verizon: 100,101,102,1000) |
| `<SSID>` | ID записи безопасности, диапазон 1–65535 |
| `<server_addr>` | Адрес сервера, строка, макс. 150 байт (например, `"coaps://boot.lwm2m.vzwdm.com:5684"`) |
| `<bootstrap>` | 0 = нет Bootstrap / 1 = Bootstrap |
| `<security_mode>` | 0 = PSK / 3 = без безопасности |
| `<pskID>` | PSK Identity, строка (при `security_mode=0`) |
| `<psk_key>` | Pre-Shared Key, hex-строка (при `security_mode=0`) |

**Примеры:**
```
// Запрос текущей конфигурации безопасности
AT+QLWCFG="security"
+QLWCFG: "security",0,100,"coaps://boot.lwm2m.vzwdm.com:5684",1,0

// Установка Bootstrap-сервера с PSK
AT+QLWCFG="security",0,100,"coaps://InteropBootstrap.dm.iot.att.com:5694",1,0,"urn:imei:864430010001095","313233343536"
OK

// Удаление записи Bootstrap-сервера
AT+QLWCFG="security",0
OK
```

#### 2.1.2 Конфигурация сервера

```
AT+QLWCFG="server"[,<serverID>,<life_time>[,<pmin>[,<pmax>[,<disable_timeout>[,<storing>[,<binding_mode>]]]]]]
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<serverID>` | ID сервера |
| `<life_time>` | Время жизни регистрации в секундах, диапазон 1–86400 |
| `<pmin>` | Минимальный период уведомлений, сек, диапазон 1–86400 |
| `<pmax>` | Максимальный период уведомлений, сек, диапазон 1–86400 |
| `<disable_timeout>` | Таймаут отключения, сек, диапазон 1–86400 |
| `<storing>` | 0 = не хранить уведомления / 1 = хранить |
| `<binding_mode>` | Режим привязки: "U"=UDP / "UQ" / "S" / "SQ" / "US" / "UQS" |

#### 2.1.3 Режим имени конечной точки

```
AT+QLWCFG="epname/mode"[,<mode>]
```

**Значения `<mode>`:**

| `<mode>` | Формат имени |
|---------|-------------|
| 3 | `urn:imei:<IMEI>` |
| 6 | `urn:imei-msisdn:<IMEI>-<MSISDN>` |
| 7 | `urn:imei-imsi:<IMEI>-<IMSI>` |
| 8 | Формат China Mobile DM |

#### 2.1.4 Управление URC

```
AT+QLWCFG="urc"[,<URC_onoff>]
```

- `<URC_onoff>`: 0 = URC выключены / 1 = URC включены

#### 2.1.5 Включение LwM2M для оператора

```
AT+QLWCFG="lwm2m_enable"[,<operatorID>[,<auto_startup>]]
```

**Значения `<operatorID>`:**

| `<operatorID>` | Оператор |
|--------------|---------|
| 0 | Все операторы |
| 1 | Другие |
| 2 | Verizon |
| 3 | AT&T |

- `<auto_startup>`: 0 = не запускать автоматически / 1 = автозапуск LwM2M при регистрации в сети

#### 2.1.6 Конфигурация Host Device

**Для не-Verizon сетей:**
```
AT+QLWCFG="hostdevice"[,<hostID>[,<deviceID>,<manufacturer>,<model>,<sw_version>,<fw_version>,<hw_version>]]
```

**Для Verizon:**
```
AT+QLWCFG="hostdevice"[,<hostID>[,<deviceID>,<manufacturer>,<model>,<sw_version>,<fw_version>,<hw_version>,<upgrade_time>]]
```

#### 2.1.7 Сброс записей LwM2M

```
AT+QLWCFG="reset"
```

Удаляет все текущие записи LwM2M клиента.

#### 2.1.8 Тип сети

```
AT+QLWCFG="nettype"[,<net_type>]
```

**Значения `<net_type>`:**

| `<net_type>` | Сеть |
|-------------|------|
| 0 | Others |
| 1 | Verizon |
| 2 | AT&T |

**Примечание:** Параметр не сохраняется после перезагрузки.

#### 2.1.9 Тестовый режим (Bootstrap URL)

```
AT+QLWCFG="testmode"[,<bootstrap_serverURL>]
```

- Установить `"0"` для очистки существующих URL
- Задать URL Bootstrap-сервера для тестирования

---

### 2.2 AT+QLWREG — Отправка запроса регистрации

```
AT+QLWREG
```

**Тип команды:** Execution command (без параметров)  
**Максимальное время ответа:** 150 мс

Инициирует процесс регистрации клиента LwM2M на всех настроенных серверах.

---

### 2.3 AT+QLWUPDATE — Отправка запроса обновления регистрации

```
AT+QLWUPDATE=<SSID>
```

**Параметры:**

| `<SSID>` | Описание |
|---------|----------|
| 0 | Обновить регистрацию на всех серверах |
| Other | Обновить регистрацию на указанном сервере |

**Максимальное время ответа:** 150 мс

---

### 2.4 AT+QLWDEREG — Отправка запроса дерегистрации

```
AT+QLWDEREG
```

**Тип команды:** Execution command  
**Максимальное время ответа:** 150 мс

---

## 3. URC (Unsolicited Result Codes)

Все URC имеют формат `+QLWURC: "<event>",...`

| URC | Описание |
|-----|----------|
| `+QLWURC: "pdp active",<result>,<APN>` | Результат активации PDP-контекста |
| `+QLWURC: "initial",<result>,<SSID>` | Результат инициализации соединения |
| `+QLWURC: "dtls",<result>,<SSID>` | Результат DTLS-хендшейка (при использовании шифрования) |
| `+QLWURC: "dns",<result>,<SSID>` | Результат DNS-разрешения |
| `+QLWURC: "bootstraping"` | Bootstrap в процессе |
| `+QLWURC: "bootstrap",<result>,<SSID>` | Результат Bootstrap |
| `+QLWURC: "registering"` | Идёт регистрация клиента |
| `+QLWURC: "ready",<result>,<SSID>` | Результат регистрации |
| `+QLWURC: "update",<result>,<SSID>` | Результат обновления регистрации |
| `+QLWURC: "deregister",<SSID>` | Дерегистрация выполнена |

**Значения `<result>`:** `"successfully"` или `"failed"`  
**Значения `<SSID>`:** 0 = все серверы; другое = указанный SSID

---

## 4. Примеры

### 4.1 Вход на LwM2M-сервер (не-Verizon)

```
// Запрос параметров команды
AT+QLWCFG=?
+QLWCFG: "security",(0-3),(1-65535),<server_addr>,(0,1),(0,3),<pskID>,<psk_key>
+QLWCFG: "server",(0-3),(1-86400),(1-86400),(1-86400),(1-86400),(0,1),("U","UQ","S","SQ","US","UQS")
...
OK

// Настройка Bootstrap-сервера AT&T
AT+QLWCFG="security",0,100,"coaps://InteropBootstrap.dm.iot.att.com:5694",1,0,"urn:imei:864430010001095","313233343536"
OK

// Проверка
AT+QLWCFG="security"
+QLWCFG: "security",0,100,"coaps://InteropBootstrap.dm.iot.att.com:5694",1,0

// Установка режима имени (urn:imei)
AT+QLWCFG="epname/mode",3
OK

// Включение URC
AT+QLWCFG="urc",1
OK

// Настройка host device (пример)
AT+QLWCFG="hostdevice",0,"HUID0","HMAN0","HMOD0","HSW0"
OK

// Сброс записей
AT+QLWCFG="reset"
OK

// Установка типа сети (AT&T)
AT+QLWCFG="nettype",2
OK

// Запуск регистрации
AT+QLWREG
OK

// URC последовательности:
+QLWURC: "pdp active","successfully","attm2mglobal"
+QLWURC: "initial","successfully",100
+QLWURC: "dns","successfully",100
+QLWURC: "dtls","successfully",100
+QLWURC: "bootstraping"
+QLWURC: "bootstrap","successfully",100
+QLWURC: "initial","successfully",1
+QLWURC: "dtls","successfully",1
+QLWURC: "registering"
+QLWURC: "ready","successfully",1

// Обновление регистрации
AT+QLWUPDATE=0
OK
+QLWURC: "update","successfully",1

// Дерегистрация
AT+QLWDEREG
OK
+QLWURC: "deregister",0
```

---

### 4.2 Вход на тестовый сервер Verizon LwM2M

```
// Дерегистрация
AT+QLWDEREG
OK

// Сброс записей
AT+QLWCFG="reset"
OK

// Запрос текущей конфигурации безопасности
AT+QLWCFG="security"
+QLWCFG: "security",0,100,"coaps://boot.lwm2m.vzwdm.com:5684",1,0
+QLWCFG: "security",2,101,"coaps://diag.lwm2m.vzwdm.com:5684",0,0

// Удаление Bootstrap-сервера
AT+QLWCFG="security",0
OK

// Получить IMEI
AT+GSN
865814040000216
OK

// Получить MSISDN
AT+CNUM
+CNUM: "Line 1","+15404498889",145
OK

// Настройка Bootstrap-сервера Verizon с PSK (IMEI-MSISDN формат)
AT+QLWCFG="security",0,100,"coaps://xvzwcdpii.xdev.motive.com:5684",1,0,"urn:imei-msisdn:865814040000216-5404498889","d6160c2e7c90399ee7d207a22611e3d3a87241b0462976b935341d000a91e747"
OK

// Запрос текущей конфигурации
AT+QLWCFG="security"
+QLWCFG: "security",0,100,"coaps://xvzwcdpii.xdev.motive.com:5684",1,0
+QLWCFG: "security",2,101,"coaps://diag.lwm2m.vzwdm.com:5684",0,0

// Полный сброс и регистрация
AT+CFUN=1,1
OK

// URC при регистрации на Verizon:
+QLWURC: "pdp active","successfully","VZWADMIN"
+QLWURC: "dns","successfully",100
+QLWURC: "dtls","successfully",100
+QLWURC: "bootstraping"
+QLWURC: "bootstrap","successfully",100
+QLWURC: "dns","successfully",102
+QLWURC: "dns","successfully",101
+QLWURC: "dtls","successfully",102
+QLWURC: "ready","successfully",102
+QLWURC: "pdp active","successfully","VZWINTERNET"
+QLWURC: "dns","successfully",1000
+QLWURC: "update","successfully",102
+QLWURC: "dtls","successfully",101
+QLWURC: "dtls","successfully",1000
+QLWURC: "ready","successfully",101
+QLWURC: "ready","successfully",1000
OK
```

---

### 4.3 Вход на тестовый сервер Verizon в тестовом режиме

```
AT+QLWDEREG
OK

// Очистка существующих URL тестового режима
AT+QLWCFG="testmode","0"
OK

// Установка Bootstrap URL для тестового режима
AT+QLWCFG="testmode","coaps://xvzwcdpii.xdev.motive.com:5684"
OK

// Полный сброс и старт
AT+CFUN=1,1
OK
```

> **Примечание:** `AT+QLWCFG="lwm2m_enable"` поддерживает `<operatorID>` от 0 до 18 в ответе на тест-команду, но в записи поддерживаются только значения 0–3.

---

## 5. Архитектура протокола

```
[LwM2M Client (Quectel)] <--CoAP/UDP--> [LwM2M Server]
                         <--DTLS-------> [Bootstrap Server]
```

**Последовательность работы:**
1. Активация PDP-контекста
2. DNS-разрешение адреса Bootstrap/DM сервера
3. DTLS-хендшейк (если security_mode=0/PSK)
4. Bootstrap (получение конфигурации DM сервера)
5. Регистрация на DM сервере
6. Периодическое обновление регистрации (`life_time`)
7. Дерегистрация при отключении
