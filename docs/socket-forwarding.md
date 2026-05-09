---
type: research
title: EC2x Series & EG25-G Socket Forwarding Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, socket, tcp, udp, forwarding, at-commands]
source: quectel_ec2x_serieseg25-g_socket_forwarding_application_note_v1-1.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x Series & EG25-G Socket Forwarding Application Note

**Версия:** v1.1  
**Дата:** 2024-08-23  
**Применимые модули:** EC20-CE, EC21 Series, EC25 Series, EG25-G (только 512MB+256MB RAM+ROM, **НЕ** 128MB варианты)  
**Источник:** `quectel_ec2x_serieseg25-g_socket_forwarding_application_note_v1-1.pdf`

---

## Обзор

Socket Forwarding позволяет модулю EC2x/EG25-G выступать в роли TCP/UDP сервера или клиента на стороне Wi-Fi AP. Данные, получаемые от Wi-Fi клиентов, перенаправляются через LTE-соединение модуля.

**Архитектура:**
- AP-сторона: Wi-Fi клиенты подключаются к точке доступа модуля
- Модуль: принимает соединения на стороне AP и устанавливает/принимает соединения со стороны LTE
- Используется AT-команды группы `QFWD`

---

## Глава 1. Обзор команд

| Команда | Описание |
|---------|----------|
| `AT+QFWDSERVER` | Создать TCP/UDP сервер на AP-стороне |
| `AT+QFWDCLIENT` | Создать TCP/UDP клиент на AP-стороне |
| `AT+QFWDSEND` | Отправить данные через socket |
| `AT+QFWDRECV` | Получить данные из socket |
| `AT+QFWDSSTATE` | Запросить состояние сервер-сокета |
| `AT+QFWDCLOSE` | Закрыть socket |
| `AT+QFWDCFG` | Настройка параметров (URC порт, формат) |

---

## Глава 2. AT-команды

### 2.1. AT+QFWDSERVER — Создание TCP/UDP сервера

Создаёт TCP или UDP сервер, к которому могут подключаться Wi-Fi клиенты на стороне AP.

```
AT+QFWDSERVER=<pdp_cid>,<socketID>,<ip_vsn>,<protocol_type>,<listen_port>[,<listen_backlog>[,<idle_timeout>[,<urc_port>]]]
```

**Параметры:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| `<pdp_cid>` | Integer | PDP Context ID. Диапазон: 1-16 |
| `<socketID>` | Integer | Уникальный ID сокета. Диапазон: 1-65535. Задаётся пользователем |
| `<ip_vsn>` | String | Версия IP: "IP" (IPv4) или "IPV6" |
| `<protocol_type>` | String | Протокол: "TCP" или "UDP" |
| `<listen_port>` | Integer | Порт прослушивания. Диапазон: 1-65535 |
| `<listen_backlog>` | Integer | Размер очереди входящих соединений. По умолчанию: 3 |
| `<idle_timeout>` | Integer | Таймаут неактивности (секунды). По умолчанию: 60 |
| `<urc_port>` | String | Порт вывода URC: "uart1", "usbat", "usbmodem" |

**Чтение состояния:**
```
AT+QFWDSERVER?
→ +QFWDSERVER: <socketID>,<protocol_type>,<listen_port>,<state>
```

| `<state>` | 0=закрыт, 1=прослушивание |

**Пример:**
```
AT+QFWDSERVER=1,5,"IP","TCP",2020    // Создать TCP сервер socketID=5, порт 2020
OK
+QFWDURC: "server/open",5,0          // URC: сервер запущен успешно
```

---

### 2.2. AT+QFWDCLIENT — Создание TCP/UDP клиента

Создаёт TCP или UDP клиент, подключающийся к удалённому серверу.

```
AT+QFWDCLIENT=<pdp_cid>,<socketID>,<ip_vsn>,<protocol_type>,<remote_addr>,<remote_port>[,<urc_port>]
```

**Параметры:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| `<pdp_cid>` | Integer | PDP Context ID. Диапазон: 1-16 |
| `<socketID>` | Integer | Уникальный ID сокета. Диапазон: 1-65535 |
| `<ip_vsn>` | String | "IP" или "IPV6" |
| `<protocol_type>` | String | "TCP" или "UDP" |
| `<remote_addr>` | String | IP-адрес удалённого сервера |
| `<remote_port>` | Integer | Порт удалённого сервера |
| `<urc_port>` | String | Порт вывода URC |

**Чтение состояния:**
```
AT+QFWDCLIENT?
→ +QFWDCLIENT: <socketID>,<direction>,<protocol_type>,<remote_addr>,<remote_port>,<local_addr>,<local_port>,<state>,<urc_port>
```

**Пример:**
```
AT+QFWDCLIENT=1,3,"IP","TCP","220.173.137.202",65236    // Подключиться к серверу
OK
+QFWDURC: "client/open",3,0    // URC: подключение успешно
```

---

### 2.3. AT+QFWDSEND — Отправка данных

Отправляет данные через указанный сокет.

```
AT+QFWDSEND=<socketID>,<data_format>[,<send_len>]
```

**Параметры:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| `<socketID>` | Integer | ID сокета |
| `<data_format>` | Integer | 0=текстовый, 1=HEX |
| `<send_len>` | Integer | (опционально) Фиксированная длина данных. Макс.: 1024 байт |

**Режимы ввода данных:**
- **Переменная длина** (без `<send_len>`): после промпта `>` вводите данные, завершите `CTRL+Z`
- **Фиксированная длина** (с `<send_len>`): введите ровно `<send_len>` байт, отправка автоматическая

**Ответ:** `+QFWDSEND: <socketID>,<sent_len>`

**Примеры:**
```
// Переменная длина:
AT+QFWDSEND=2,0
> hello<CTRL+Z>
+QFWDSEND: 2,5
OK

// Фиксированная длина:
AT+QFWDSEND=2,0,10
> 1234567890
+QFWDSEND: 2,10
OK
```

---

### 2.4. AT+QFWDRECV — Получение данных

Читает данные из буфера указанного сокета.

```
AT+QFWDRECV=<socketID>,<read_len>
```

**Параметры:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| `<socketID>` | Integer | ID сокета |
| `<read_len>` | Integer | Максимальное число байт для чтения. Макс.: 1024 |

**Ответ:**
```
+QFWDRECV: <socketID>,<actual_read_len>
<read_data>
OK
```

**Пример:**
```
AT+QFWDRECV=2,1024
+QFWDRECV: 2,9
123123123
OK
```

---

### 2.5. AT+QFWDSSTATE — Состояние сервер-сокета

Запрашивает список активных клиентских соединений для указанного сервер-сокета.

```
AT+QFWDSSTATE=<socketID>
```

**Ответ (для каждого клиента):**
```
+QFWDSSTATE: <index>,<accept_socketid>,<remote_addr>,<remote_port>,<local_addr>,<local_port>
```

| Параметр | Описание |
|----------|----------|
| `<index>` | Порядковый номер клиента. Диапазон: 1-32 |
| `<accept_socketid>` | ID сокета принятого клиентского соединения |
| `<remote_addr>` | IP-адрес клиента |
| `<remote_port>` | Порт клиента |
| `<local_addr>` | Локальный IP-адрес |
| `<local_port>` | Локальный порт |

**Пример:**
```
AT+QFWDSSTATE=5
+QFWDSSTATE: 1,1,"192.168.225.58",56784,"0.0.0.0",2020
+QFWDSSTATE: 2,2,"192.168.225.58",56794,"0.0.0.0",2020
OK
```

---

### 2.6. AT+QFWDCLOSE — Закрытие сокета

```
AT+QFWDCLOSE=<socketID>
```

**Важно:** Закрытие сервер-сокета автоматически закрывает все клиентские соединения.

**Пример:**
```
AT+QFWDCLOSE=2    // Закрыть клиентский сокет ID=2
OK
AT+QFWDCLOSE=5    // Закрыть сервер-сокет ID=5 (и все его клиенты)
OK
```

---

### 2.7. AT+QFWDCFG — Настройка конфигурации

#### 2.7.1. Настройка URC-порта

```
AT+QFWDCFG="urc",<socketID>[,<urc_port>]
```

| `<urc_port>` | "uart1", "usbat", "usbmodem" |

**Пример:**
```
AT+QFWDCFG="urc",5,"usbat"    // URC для сокета 5 → через USB AT-порт
OK
```

---

#### 2.7.2. Включение длины данных в URC

```
AT+QFWDCFG="urc_with_len",<type>
```

| `<type>` | 0=URC без длины данных, 1=URC включает длину |

При `type=1` URC `"client/read"` будет содержать длину ожидающих данных:
```
+QFWDURC: "client/read",<socketID>,<data_len>
```

---

## Глава 3. URCs (Unsolicited Result Codes)

| URC | Когда приходит |
|-----|----------------|
| `+QFWDURC: "server/open",<socketID>,<result>` | Сервер запущен (result=0: успешно) |
| `+QFWDURC: "client/open",<socketID>,<result>` | Клиент подключился к серверу (result=0: успешно) |
| `+QFWDURC: "client/incoming",<socketID>,<accept_socketid>,<remote_addr>,<remote_port>,<local_ip>,<local_port>` | Новый клиент подключился к серверу |
| `+QFWDURC: "client/read",<socketID>` | Доступны данные для чтения |
| `+QFWDURC: "client/close",<socketID>` | Клиент отключился |

---

## Глава 4. Примеры

### 4.1. AP-сторона как TCP-сервер

```
// Создать TCP сервер socketID=5, порт 2020
AT+QFWDSERVER=1,5,"IP","TCP",2020
OK
+QFWDURC: "server/open",5,0

// Два клиента подключились:
+QFWDURC: "client/incoming",5,1,"192.168.225.58",56784,"0.0.0.0",2020
+QFWDURC: "client/incoming",5,2,"192.168.225.58",56794,"0.0.0.0",2020

// Запросить список клиентов:
AT+QFWDSSTATE=5
+QFWDSSTATE: 1,1,"192.168.225.58",56784,"0.0.0.0",2020
+QFWDSSTATE: 2,2,"192.168.225.58",56794,"0.0.0.0",2020
OK

// Отправить переменную длину данных клиенту socketID=2:
AT+QFWDSEND=2,0
> 3131<CTRL+Z>
+QFWDSEND: 2,2
OK

// Отправить 10 байт фиксированной длины клиенту socketID=2:
AT+QFWDSEND=2,0,10
> 1234567890
+QFWDSEND: 2,10
OK

// Получить данные от клиента:
+QFWDURC: "client/read",2
AT+QFWDRECV=2,1024
+QFWDRECV: 2,9
123123123
OK

// Клиент отключился:
+QFWDURC: "client/close",1

// Запросить оставшихся клиентов:
AT+QFWDSSTATE=5
+QFWDSSTATE: 1,2,"192.168.225.58",56794,"0.0.0.0",2020
OK

// Закрыть клиентское соединение:
AT+QFWDCLOSE=2
OK

// Закрыть сервер:
AT+QFWDCLOSE=5
OK
AT+QFWDSSTATE=1
OK
```

---

### 4.2. AP-сторона как TCP-клиент

```
// Подключиться к удалённому TCP серверу 220.173.137.202:65236, socketID=3
AT+QFWDCLIENT=1,3,"IP","TCP","220.173.137.202",65236
OK
+QFWDURC: "client/open",3,0    // Подключение успешно

// Отправить 5 байт:
AT+QFWDSEND=3,0,5
> 12345
+QFWDSEND: 3,5
OK

// Получить ответ:
+QFWDURC: "client/read",3
AT+QFWDRECV=3,1024
+QFWDRECV: 3,6
123456
OK

// Закрыть соединение:
AT+QFWDCLOSE=3
OK
```

---

### 4.3. AP-сторона как UDP-сервер

```
// Создать UDP сервер socketID=5, порт 2020, таймаут по умолчанию 60с
AT+QFWDSERVER=1,5,"IP","UDP",2020
OK
+QFWDURC: "server/open",5,0

// Клиент подключился:
+QFWDURC: "client/incoming",5,1,"192.168.225.30",38016,"0.0.0.0",2020

// Получить данные:
+QFWDURC: "client/read",1
AT+QFWDRECV=1,10
+QFWDRECV: 1,7
1231234
OK

// Клиент отключился по таймауту (60 секунд):
+QFWDURC: "client/close",1

// Закрыть сервер:
AT+QFWDCLOSE=5
OK

// Создать UDP сервер с таймаутом 600 секунд, URC → usbat:
AT+QFWDSERVER=1,5,"IP","UDP",2020,3,600,"usbat"
OK
+QFWDURC: "server/open",5,0

// Клиент подключился и прислал данные:
+QFWDURC: "client/incoming",5,1,"192.168.225.30",52274,"0.0.0.0",2020
+QFWDURC: "client/read",1
AT+QFWDRECV=1,10
+QFWDRECV: 1,4
1234
OK

// Отправить данные клиенту:
AT+QFWDSEND=1,0,10
> 1234567890
+QFWDSEND: 1,10
OK

// Закрыть сервер проактивно:
AT+QFWDCLOSE=5
OK
+QFWDURC: "client/close",1    // Клиент отключился после закрытия сервера
```

---

### 4.4. AP-сторона как UDP-клиент

```
// Подключиться к удалённому UDP серверу 220.173.137.202:65236, socketID=4
AT+QFWDCLIENT=1,4,"IP","UDP","220.173.137.202",65236
OK
+QFWDURC: "client/open",4,0    // Подключение успешно

// Отправить 10 байт:
AT+QFWDSEND=4,0,10
> 1234567890
+QFWDSEND: 4,10
OK

// Получить ответ:
+QFWDURC: "client/read",4
AT+QFWDRECV=4,1024
+QFWDRECV: 4,9
123123123
OK

// Закрыть соединение:
AT+QFWDCLOSE=4
OK
```

---

## Ограничения и особенности

- Функционал **НЕ** поддерживается на модулях с 128MB RAM+ROM
- Максимальный размер данных за одну операцию отправки/приёма: **1024 байт**
- Таймаут неактивности UDP по умолчанию: **60 секунд**
- Максимальное число одновременных клиентских соединений на сервер: **32**
- Закрытие сервер-сокета автоматически разрывает все клиентские соединения

## Сокращения

| Аббревиатура | Расшифровка |
|-------------|-------------|
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| AP | Access Point |
| URC | Unsolicited Result Code |
| PDP | Packet Data Protocol |
| LTE | Long Term Evolution |
