---
type: research
title: EC25-EUX — AWS IoT Platform Access Guide (анализ PDF)
created: 2026-05-09
updated: 2026-05-09
status: active
tags: [aws, iot, mqtt, tls, certificates, quectel, ec25, cloud, at-commands]
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
  - "[[07_Projects/quectel-ec25-gateway/software]]"
  - "[[07_Projects/quectel-ec25-gateway/saas-cloud]]"
---

# AWS IoT Platform Access Guide — Quectel EC25-EUX

← [[quectel-ec25-gateway]]

---

## Документ

| Поле | Значение |
|------|---------|
| Название | EC2x&EG9x Series AWS IoT Platform Access Guide |
| Версия | V1.0 |
| Дата | 2020-08-24 |
| Автор | Domingo DENG |
| Компания | Quectel Wireless Solutions |
| Стр. | ~25 страниц |

**Применимость к нашей плате:** EC25-EUX входит в серию EC2x (EC25/EC21/EC20) — документ напрямую применим.

---

## Зачем это нужно (контекст)

Battery swap станция управляется через 4G облако. Если OEM использует AWS IoT Core — именно такая схема:
- Плата (EC25-EUX) → 4G → AWS IoT Core → Backend
- Каждый отсек батареи публикует статус через MQTT topic
- Device Shadow хранит последнее известное состояние батарей
- Облако отправляет команды (открыть замок, зарядить, etc.)

Понимание этого протокола = понимание как китайское OEM-приложение общается с сервером.

---

## Архитектура AWS IoT

```
[EC25-EUX]
  │
  │── 4G LTE (SIM карта)
  │
  ▼
[AWS IoT Core]
  ├── Message Broker (MQTT)
  │     ├── Port 8883 (MQTTS = MQTT over TLS)
  │     ├── Port 8443 (HTTPS / MQTT over WebSocket)
  │     └── Port 443  (WebSocket + TLS)
  │
  ├── Device Shadow Service
  │     └── JSON документ: reported (факт) + desired (что хотим)
  │
  └── Rules Engine → Lambda / DynamoDB / S3 / SNS
```

**Аутентификация:** X.509 сертификаты (взаимная TLS — mutual TLS / mTLS). Нет паролей. Только сертификаты.

---

## Три сертификата (обязательно понять)

| Файл | Что это | Откуда взять |
|------|---------|-------------|
| `ca.pem` | Amazon Root CA — удостоверяет сервер AWS | Скачать с Amazon: Amazon Root CA 1 (RSA 2048) или Root CA 3 (ECC 256) |
| `cc.pem` | Device Certificate — удостоверяет наш EC25 перед AWS | Создать в AWS IoT Console при регистрации устройства (Thing) |
| `ck.pem` | Private Key — приватный ключ устройства | Генерируется AWS при создании сертификата (скачать и хранить!) |

⚠️ Приватный ключ `ck.pem` AWS показывает **только один раз** при создании. Потерял — нужно создавать новый сертификат.

---

## Полная последовательность AT-команд (пошагово)

### Шаг 1 — Загрузить сертификаты на EC25

Файлы хранятся в UFS (User File System) внутри EC25:

```at
# Загрузить Amazon Root CA (ca.pem)
# <size> = размер файла в байтах
AT+QFUPL="ca.pem",<size>
# ← модем ответит CONNECT, вводим содержимое файла, ждём подтверждения

# Загрузить Device Certificate (cc.pem)
AT+QFUPL="cc.pem",<size>

# Загрузить Private Key (ck.pem)
AT+QFUPL="ck.pem",<size>
```

Проверить что файлы загружены:
```at
AT+QFLST="UFS:*"
# → +QFLST: "UFS:ca.pem",<bytes>
# → +QFLST: "UFS:cc.pem",<bytes>
# → +QFLST: "UFS:ck.pem",<bytes>
```

### Шаг 2 — Настроить SSL/TLS

```at
# Указать приватный ключ (ssl_ctx_id = 1)
AT+QSSLCFG="clientkey",1,"UFS:ck.pem"

# Указать сертификат устройства
AT+QSSLCFG="clientcert",1,"UFS:cc.pem"

# Указать корневой CA
AT+QSSLCFG="cacert",1,"UFS:ca.pem"

# Шифрование: все поддерживаемые cipher suites
AT+QSSLCFG="ciphersuite",1,0XFFFF

# Уровень проверки: 2 = взаимная аутентификация (server + client)
AT+QSSLCFG="seclevel",1,2

# TLS версия (рекомендую явно указать TLS 1.2)
AT+QSSLCFG="sslversion",1,4
```

### Шаг 3 — Настроить MQTT для использования SSL

```at
# Привязать MQTT клиент 1 к SSL контексту 1
AT+QMTCFG="ssl",1,1,1
```

### Шаг 4 — Подключиться к AWS IoT endpoint

```at
# Открыть TCP соединение с AWS IoT
# <endpoint> = <your-account-id>-ats.iot.<region>.amazonaws.com
# <port> = 8883
AT+QMTOPEN=1,"a1b2c3d4e5f6g7-ats.iot.us-east-1.amazonaws.com",8883

# Ответ: +QMTOPEN: 1,0  (0 = OK)
```

### Шаг 5 — MQTT Connect

```at
# Подключиться как MQTT клиент
# <clientID> = уникальный ID устройства (обычно Thing Name из AWS)
AT+QMTCONN=1,"MyIotThing"

# Ответ: +QMTCONN: 1,0,0  (0,0 = Accepted)
```

### Шаг 6 — Публикация сообщений

```at
# Опубликовать в topic
# <msgID>=1, <qos>=1, <retain>=0
AT+QMTPUBEX=1,1,1,0,"my/topic","Hello AWS"

# Ответ: +QMTPUBEX: 1,1,0  (OK)
```

### Шаг 7 — Подписаться на topic

```at
AT+QMTSUB=1,1,"my/topic",1

# Ответ: +QMTSUB: 1,1,0,1  (OK, QoS=1)
```

---

## Device Shadow Service (главная фича AWS IoT)

Device Shadow = JSON документ в AWS, который хранит последнее известное состояние устройства. Работает даже когда устройство offline.

### Структура Shadow документа

```json
{
  "state": {
    "desired": {
      "lock_slot_3": "open"
    },
    "reported": {
      "slot_1": {"battery": 85, "temp": 32.1, "locked": true},
      "slot_2": {"battery": 12, "temp": 29.5, "locked": false},
      "slot_3": {"battery": 100, "temp": 28.0, "locked": true}
    }
  },
  "metadata": {...},
  "timestamp": 1609459200,
  "version": 42
}
```

- **`reported`** — то что устройство сообщает о себе (факт)
- **`desired`** — то что облако хочет изменить (команда)
- Когда EC25 видит расхождение → выполняет команду → обновляет `reported`

### MQTT Topics для Shadow

| Topic | Действие | Направление |
|-------|---------|------------|
| `$aws/things/MyIotThing/shadow/update` | Обновить shadow | EC25 → AWS |
| `$aws/things/MyIotThing/shadow/update/accepted` | Обновление принято | AWS → EC25 |
| `$aws/things/MyIotThing/shadow/update/rejected` | Обновление отклонено | AWS → EC25 |
| `$aws/things/MyIotThing/shadow/update/documents` | Полный документ shadow | AWS → EC25 |
| `$aws/things/MyIotThing/shadow/update/delta` | Только изменения | AWS → EC25 |
| `$aws/things/MyIotThing/shadow/get` | Запросить shadow | EC25 → AWS |
| `$aws/things/MyIotThing/shadow/get/accepted` | Ответ с shadow | AWS → EC25 |
| `$aws/things/MyIotThing/shadow/delete` | Удалить shadow | EC25 → AWS |

### Как EC25 обновляет Shadow

```at
# Подписаться на ответы
AT+QMTSUB=1,1,"$aws/things/MyIotThing/shadow/update/accepted",1
AT+QMTSUB=1,2,"$aws/things/MyIotThing/shadow/update/rejected",1

# Опубликовать состояние
AT+QMTPUBEX=1,3,1,0,"$aws/things/MyIotThing/shadow/update","{\"state\":{\"reported\":{\"slot_1\":85}}}"

# Ответ +QMTRECV: если accepted — shadow обновлён
```

---

## Регистрация Thing в AWS IoT Console (разовая настройка)

1. AWS Console → IoT Core → Things → Create Things → Single Thing
2. Указать Thing Name (например: `battery_swap_station_001`)
3. Auto-generate certificate → Download:
   - `xxx-certificate.pem.crt` → переименовать в `cc.pem`
   - `xxx-private.pem.key` → переименовать в `ck.pem`
   - `AmazonRootCA1.pem` → переименовать в `ca.pem`
4. Attach policy с правами на нужные topics
5. Скопировать endpoint: Настройки → Custom endpoint (`<id>-ats.iot.<region>.amazonaws.com`)

---

## Порты и протоколы

| Протокол | Порт | Когда использовать |
|---------|------|-------------------|
| MQTT + TLS (MQTTS) | **8883** | Основной для EC25 (AT+QMTOPEN) |
| HTTPS / REST | **8443** | HTTP запросы к IoT REST API |
| MQTT + WebSocket + TLS | **443** | Если firewall блокирует 8883 |

EC25-EUX → используем **порт 8883** (MQTTS). Именно он в команде `AT+QMTOPEN`.

---

## Что это значит для реверс-инжиниринга OEM-кода

Если китайское OEM-приложение использует AWS IoT:
1. В `/usrdata` будут файлы сертификатов (`*.pem`, `*.crt`, `*.key`)
2. В коде будет эндпоинт вида `<id>-ats.iot.<region>.amazonaws.com`
3. Topics будут раскрывать структуру данных (slots, locks, BMS статусы)
4. Через `adb pull /usrdata/` можно забрать сертификаты → подключиться к тому же AWS аккаунту

⚠️ Если OEM использует другое облако (Aliyun, ThingsBoard, собственный MQTT) — сертификаты другие, но принцип тот же.

---

## Что делать с этим знанием

### Вариант A — Использовать AWS IoT для своего решения
Зарегистрировать своё Thing, загрузить свои сертификаты в EC25, писать в свои topics. Полностью независимо от китайского OEM.

### Вариант B — Реверс существующего OEM кода
```bash
# После ADB unlock
adb shell find /usrdata -name "*.pem" -o -name "*.crt" -o -name "*.key" 2>/dev/null
adb shell grep -r "amazonaws.com" /usrdata/ 2>/dev/null
adb shell grep -r "mqtt" /usrdata/ 2>/dev/null
```

### Вариант C — Написать полную замену
QuecOpen SDK + AWS IoT C SDK → нативное приложение внутри EC25

---

## Связанные файлы

- [[software]] — AT-команды для MQTT, GPS, HTTP
- [[saas-cloud]] — другие облачные платформы (ThingsBoard, Aliyun, OCPP)
- [[flashing]] — как получить доступ к /usrdata
- [[security]] — CVE и риски при работе с сертификатами

---

## Источник

Оригинальный PDF: `~/Downloads/ec2xeg9x_aws_iot_platform_access_guide.pdf`  
Официальная документация Quectel: https://www.quectel.com/download-zone/  
AWS IoT Core документация: https://docs.aws.amazon.com/iot/latest/developerguide/
