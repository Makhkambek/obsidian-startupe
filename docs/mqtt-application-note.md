---
type: research
title: Quectel EC2x&EG2x&EG9x&EM05 Series MQTT Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, mqtt, at-commands, iot, protocol]
source: quectel_ec2xeg2xeg9xem05_series_mqtt_application_note_v1-4.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Quectel EC2x/EG2x/EG9x/EM05 — MQTT Application Note

Версия документа: v1.4. Применимые модули: EC20-CE, EC21, EC25, EG21-G, EG25-G, EG21-GL, EG25-GL, EG91, EG95, EM05.

MQTT (Message Queuing Telemetry Transport) — лёгкий протокол обмена сообщениями на основе модели публикации/подписки. Поддерживает до 6 одновременных клиентских соединений (client_idx 0–5).

---

## Общий порядок работы

```
AT+QMTCFG    → настройка параметров клиента (опционально)
AT+QMTOPEN   → открытие TCP-соединения с брокером
AT+QMTCONN   → подключение к MQTT-серверу (CONNECT пакет)
AT+QMTSUB    → подписка на топики
AT+QMTPUBEX  → публикация сообщений
AT+QMTDISC   → отключение от сервера
AT+QMTCLOSE  → закрытие сетевого соединения
```

---

## AT+QMTCFG — Настройка параметров MQTT-клиента

Конфигурирует опциональные параметры MQTT-клиента перед открытием соединения.

```
AT+QMTCFG=<op_code>[,<client_idx>[,...]]
```

### Подкоманды

#### recv/mode — режим получения данных
```
AT+QMTCFG="recv/mode",<client_idx>[,<msg_recv_mode>[,<msg_len_enable>]]
```
| Параметр | Значения |
|---|---|
| `<msg_recv_mode>` | 0 = MQTT-сообщение выводится через URC (по умолчанию); 1 = сообщение сохраняется в буфер, читается через AT+QMTRECV |
| `<msg_len_enable>` | 0 = длина не отображается; 1 = длина добавляется к URC |

#### keepalive — интервал поддержания соединения
```
AT+QMTCFG="keepalive",<client_idx>[,<keep_alive_time>]
```
- `<keep_alive_time>`: 0–3600 с. По умолчанию 120 с. 0 = отключить keepalive.

#### session — тип сессии
```
AT+QMTCFG="session",<client_idx>[,<clean_session>]
```
- `<clean_session>`: 0 = persistent session (брокер хранит подписки); 1 = clean session (по умолчанию)

#### timeout — таймауты операций
```
AT+QMTCFG="timeout",<client_idx>[,<pkt_timeout>[,<retry_times>[,<timeout_notice>]]]
```
| Параметр | Диапазон | По умолчанию |
|---|---|---|
| `<pkt_timeout>` | 1–60 с | 5 с |
| `<retry_times>` | 0–10 | 3 |
| `<timeout_notice>` | 0=не уведомлять; 1=уведомлять через URC | 0 |

#### will — последнее желание (last will)
```
AT+QMTCFG="will",<client_idx>[,<will_flag>[,<will_qos>[,<will_retain>[,<will_topic>[,<will_msg>]]]]]
```
| Параметр | Значения |
|---|---|
| `<will_flag>` | 0 = отключить; 1 = включить |
| `<will_qos>` | 0, 1, 2 |
| `<will_retain>` | 0 = не сохранять; 1 = сохранять |
| `<will_topic>` | строка, топик last will |
| `<will_msg>` | строка, сообщение last will |

#### ssl — включить SSL/TLS
```
AT+QMTCFG="ssl",<client_idx>[,<ssl_enable>[,<ssl_ctx_index>]]
```
- `<ssl_enable>`: 0 = без SSL; 1 = с SSL
- `<ssl_ctx_index>`: 0–5, индекс SSL-контекста (настраивается через AT+QSSLCFG)

#### version — версия протокола MQTT
```
AT+QMTCFG="version",<client_idx>[,<mqtt_version>]
```
- `<mqtt_version>`: 3 = MQTT 3.1; 4 = MQTT 3.1.1 (по умолчанию)

#### aliauth — аутентификация Alibaba Cloud
```
AT+QMTCFG="aliauth",<client_idx>[,<product_key>[,<device_name>[,<device_secret>]]]
```

---

## AT+QMTOPEN — Открыть сетевое MQTT-соединение

Устанавливает TCP/SSL-соединение с брокером MQTT.

```
AT+QMTOPEN=<client_idx>,<host_name>,<port>
```

| Параметр | Описание |
|---|---|
| `<client_idx>` | Индекс клиента: 0–5 |
| `<host_name>` | IP-адрес или доменное имя брокера (макс. 100 символов) |
| `<port>` | Порт: 1–65535 (обычно 1883 без SSL, 8883 с SSL) |

**Ответ:**
```
OK
+QMTOPEN: <client_idx>,<result>
```
- `<result>`: 0 = успех; 1 = неверные параметры; 2 = занят MQTT ID; 3 = ошибка создания сокета; 4 = ошибка DNS; 5 = ошибка подключения

Максимальное время ответа: 75 с.

---

## AT+QMTCLOSE — Закрыть сетевое MQTT-соединение

```
AT+QMTCLOSE=<client_idx>
```

**Ответ:**
```
OK
+QMTCLOSE: <client_idx>,<result>
```
- `<result>`: 0 = успех; -1 = ошибка

---

## AT+QMTCONN — Подключиться к MQTT-серверу

Отправляет CONNECT пакет серверу (после AT+QMTOPEN).

```
AT+QMTCONN=<client_idx>,<clientid>[,<username>[,<password>]]
```

| Параметр | Описание |
|---|---|
| `<client_idx>` | 0–5 |
| `<clientid>` | Идентификатор клиента (строка, до 23 символов рекомендуется) |
| `<username>` | Имя пользователя (опционально) |
| `<password>` | Пароль (опционально) |

**Ответ:**
```
OK
+QMTCONN: <client_idx>,<result>[,<ret_code>]
```

| `<result>` | Значение |
|---|---|
| 0 | Пакет CONNECT отправлен успешно |
| 1 | Неверные параметры |
| 2 | MQTT ID занят |
| 3 | Ошибка активации PDP |
| 4 | Ошибка DNS |
| 5 | Ошибка подключения |

| `<ret_code>` (CONNACK от сервера) | Значение |
|---|---|
| 0 | Соединение принято |
| 1 | Неприемлемая версия протокола |
| 2 | Идентификатор отклонён |
| 3 | Сервер недоступен |
| 4 | Неверное имя пользователя или пароль |
| 5 | Не авторизован |

Максимальное время ответа: 75 с.

---

## AT+QMTDISC — Отключиться от MQTT-сервера

Отправляет пакет DISCONNECT и закрывает соединение.

```
AT+QMTDISC=<client_idx>
```

**Ответ:**
```
OK
+QMTDISC: <client_idx>,<result>
```
- `<result>`: 0 = пакет отправлен успешно; 2 = ошибка отправки

---

## AT+QMTSUB — Подписаться на топик

```
AT+QMTSUB=<client_idx>,<msgid>,<topic>,<qos>[,<topic2>,<qos2>,...]
```

| Параметр | Описание |
|---|---|
| `<client_idx>` | 0–5 |
| `<msgid>` | ID сообщения: 1–65535 |
| `<topic>` | Строка топика (поддерживаются wildcards # и +) |
| `<qos>` | 0, 1 или 2 |

**Ответ:**
```
OK
+QMTSUB: <client_idx>,<msgid>,<result>[,<value>]
```

| `<result>` | Значение |
|---|---|
| 0 | Пакет SUBSCRIBE отправлен, ожидание SUBACK |
| 1 | Переполнение буфера |
| 2 | Ошибка отправки |

- `<value>` при result=0: принятый QoS-уровень от сервера (0, 1 или 2)

Максимальное время ответа: 75 с (ожидание SUBACK).

---

## AT+QMTUNS — Отписаться от топика

```
AT+QMTUNS=<client_idx>,<msgid>,<topic>[,<topic2>,...]
```

**Ответ:**
```
OK
+QMTUNS: <client_idx>,<msgid>,<result>
```
- `<result>`: 0 = успех; 1 = переполнение буфера; 2 = ошибка

---

## AT+QMTPUBEX — Публикация сообщения (data mode)

Предпочтительный способ публикации. Поддерживает бинарные данные и данные с нулевыми байтами.

```
AT+QMTPUBEX=<client_idx>,<msgid>,<qos>,<retain>,<topic>,<msg_length>
```

После ответа `>` вводится сообщение длиной `<msg_length>` байт, затем нажимается Ctrl+Z для отправки или Esc для отмены.

| Параметр | Описание |
|---|---|
| `<client_idx>` | 0–5 |
| `<msgid>` | 0–65535 (0 = только для QoS 0) |
| `<qos>` | 0 = at most once; 1 = at least once; 2 = exactly once |
| `<retain>` | 0 = не удерживать; 1 = удерживать |
| `<topic>` | Строка топика |
| `<msg_length>` | Длина сообщения: 1–1500 байт |

**Ответ при успехе (QoS 0):**
```
SEND OK
+QMTPUBEX: <client_idx>,<msgid>,<result>
```

**Ответ при успехе (QoS 1/2):**
```
SEND OK
+QMTPUBEX: <client_idx>,<msgid>,<result>[,<value>]
```

| `<result>` | Значение |
|---|---|
| 0 | Пакет отправлен, ожидание PUBACK/PUBCOMP |
| 1 | Переполнение буфера |
| 2 | Ошибка отправки |

Максимальное время ответа: зависит от времени ввода данных.

---

## AT+QMTPUB — Публикация сообщения (command mode)

Альтернативный вариант, сообщение указывается в самой команде.

```
AT+QMTPUB=<client_idx>,<msgid>,<qos>,<retain>,<topic>[,<msg>]
```

Если `<msg>` не указан, модуль ожидает ввод данных после `>`.

---

## AT+QMTRECV — Чтение сообщения из буфера

Используется когда `recv/mode` = 1 (буферный режим). Читает сохранённые сообщения.

```
AT+QMTRECV=<client_idx>,<recv_id>
```

| Параметр | Описание |
|---|---|
| `<client_idx>` | 0–5 |
| `<recv_id>` | ID буфера: 0–4 |

**Ответ:**
```
+QMTRECV: <client_idx>,<recv_id>,<store_status>,<msgid>,<topic>,<payload_len>,<payload>
OK
```

| `<store_status>` | Значение |
|---|---|
| 0 | Нет сохранённых сообщений |
| 1 | Есть ещё сохранённые сообщения |

---

## URC — Unsolicited Result Codes (уведомления модуля)

### +QMTSTAT — Изменение состояния соединения

Генерируется при аварийном разрыве соединения.

```
+QMTSTAT: <client_idx>,<err_code>
```

| `<err_code>` | Причина |
|---|---|
| 1 | Соединение сброшено удалённой стороной |
| 2 | Таймаут PINGREQ (keepalive не получен) |
| 3 | Таймаут отправки CONNECT |
| 4 | Таймаут получения CONNACK |
| 5 | Нормальное отключение клиентом |
| 6 | Ошибка повторных отправок |
| 7 | Соединение не поддерживается живым |
| 8 | Клиент сам закрыл соединение |

### +QMTRECV — Уведомление о входящем сообщении

В режиме recv/mode=0 (по умолчанию):
```
+QMTRECV: <client_idx>,<msgid>,<topic>,<payload_len>,<payload>
```

В режиме recv/mode=1 (буферный):
```
+QMTRECV: <client_idx>,<recv_id>
```

### +QMTPING — Состояние keepalive

```
+QMTPING: <client_idx>,<result>
```
- `<result>`: 0 = PINGRESP получен; 1 = таймаут PINGRESP

---

## Примеры

### Пример 1: MQTT без SSL

```
// 1. Настроить PDP-контекст и активировать
AT+QICSGP=1,1,"internet","","",1
AT+QIACT=1

// 2. Открыть соединение с брокером (порт 1883)
AT+QMTOPEN=0,"broker.example.com",1883
OK
+QMTOPEN: 0,0

// 3. Подключиться к серверу
AT+QMTCONN=0,"clientID","user","password"
OK
+QMTCONN: 0,0,0

// 4. Подписаться на топик
AT+QMTSUB=0,1,"test/topic",1
OK
+QMTSUB: 0,1,0,1

// 5. Опубликовать сообщение (QoS 1, 5 байт)
AT+QMTPUBEX=0,1,1,0,"test/topic",5
> Hello
SEND OK
+QMTPUBEX: 0,1,0

// 6. Получение входящего сообщения (URC)
+QMTRECV: 0,1,"test/topic",5,Hello

// 7. Отключиться
AT+QMTDISC=0
OK
+QMTDISC: 0,0
AT+QMTCLOSE=0
OK
+QMTCLOSE: 0,0
```

### Пример 2: MQTT с SSL/TLS

```
// 1. Загрузить сертификаты (см. File Application Note)
AT+QFUPL="cacert.pem",1234,60
CONNECT
<данные сертификата>
+QFUPL: 1234,ABCD
OK

// 2. Настроить SSL-контекст
AT+QSSLCFG="cacert",2,"cacert.pem"
AT+QSSLCFG="seclevel",2,1
AT+QSSLCFG="sslversion",2,4
AT+QSSLCFG="ciphersuite",2,0xFFFF
AT+QSSLCFG="ignorelocaltime",2,1

// 3. Привязать SSL к MQTT-клиенту
AT+QMTCFG="ssl",0,1,2

// 4. Открыть соединение на порт 8883
AT+QMTOPEN=0,"secure-broker.example.com",8883
OK
+QMTOPEN: 0,0

// 5. Продолжить как в примере без SSL
AT+QMTCONN=0,"clientID"
OK
+QMTCONN: 0,0,0
```

### Пример 3: Публикация с QoS 2

```
AT+QMTPUBEX=0,2,2,0,"commands/device",7
> command
SEND OK
+QMTPUBEX: 0,2,0
```

---

## Сводная таблица команд

| Команда | Назначение |
|---|---|
| `AT+QMTCFG` | Настройка параметров MQTT-клиента |
| `AT+QMTOPEN` | Открыть сетевое соединение с брокером |
| `AT+QMTCLOSE` | Закрыть сетевое соединение |
| `AT+QMTCONN` | Подключиться к MQTT-серверу (CONNECT) |
| `AT+QMTDISC` | Отключиться от MQTT-сервера (DISCONNECT) |
| `AT+QMTSUB` | Подписаться на топики |
| `AT+QMTUNS` | Отписаться от топиков |
| `AT+QMTPUBEX` | Опубликовать сообщение (data mode, до 1500 байт) |
| `AT+QMTPUB` | Опубликовать сообщение (command mode) |
| `AT+QMTRECV` | Прочитать сообщение из буфера |
