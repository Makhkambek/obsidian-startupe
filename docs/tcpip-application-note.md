---
type: research
title: Quectel EC2x&EG2x&EG9x&EM05 Series TCP/IP Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, tcpip, tcp, udp, socket, at-commands, networking]
source: quectel_ec2xeg2xeg9xem05_series_tcpip_application_note_v1-6.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Quectel EC2x/EG2x/EG9x/EM05 — TCP/IP Application Note

Версия документа: v1.6, дата: 2026-03-10. Применимые модули: EC20-CE, EC21, EC25, EG21-G, EG25-G, EG21-GL, EG25-GL, EG91, EG95, EM05.

Встроенный TCP/IP стек поддерживает до 12 одновременных сокетов (connectID 0–11) и до 16 PDP-контекстов (contextID 1–16, одновременно активных максимум 3).

---

## Режимы доступа к данным

| Режим | access_mode | Описание |
|---|---|---|
| Buffer access mode | 0 | Данные буферизуются в модуле. URC уведомляет о приёме. Данные читаются через AT+QIRD. |
| Direct push mode | 1 | Входящие данные сразу выводятся на COM-порт через URC. |
| Transparent transmission mode | 2 | Модуль работает как прозрачный канал. Все данные с COM-порта отправляются напрямую. Выход: +++ |

---

## Общий порядок работы

```
Включение → Проверка SIM → Регистрация в сети → Настройка PDP → Активация PDP
→ Открытие сокета → Обмен данными → Закрытие сокета → Деактивация PDP
```

```
AT+QICSGP   → настройка PDP-контекста (APN, тип)
AT+QIACT    → активация PDP-контекста
AT+QIACT?   → проверка состояния
AT+QIOPEN   → открытие сокета
AT+QISEND   → отправка данных
AT+QIRD     → чтение данных (buffer mode)
AT+QICLOSE  → закрытие сокета
AT+QIDEACT  → деактивация PDP-контекста
```

---

## AT+QICSGP — Настройка TCP/IP контекста

Конфигурирует APN и параметры PDP-контекста.

```
AT+QICSGP=<contextID>[,<context_type>[,<APN>[,<username>[,<password>[,<authentication>[,<cdma_pwd>]]]]]]
```

| Параметр | Описание |
|---|---|
| `<contextID>` | 1–16 |
| `<context_type>` | 1 = IPv4 (по умолчанию); 2 = IPv6; 3 = IPv4v6 |
| `<APN>` | Имя точки доступа оператора, строка |
| `<username>` | Имя пользователя PPP |
| `<password>` | Пароль PPP |
| `<authentication>` | 0 = нет; 1 = PAP; 2 = CHAP; 3 = PAP или CHAP |
| `<cdma_pwd>` | 0 = не использовать; 1 = использовать (только для CDMA) |

**Пример:**
```
AT+QICSGP=1,1,"internet","","",1
OK
```

**Запрос текущей конфигурации:**
```
AT+QICSGP?
+QICSGP: 1,1,"internet","","",1
OK
```

---

## AT+QIACT — Активация PDP-контекста

```
AT+QIACT=<contextID>
```
- Максимальное время ответа: 150 с.
- Максимум 3 одновременно активных контекста.

**Запрос состояния:**
```
AT+QIACT?
+QIACT: <contextID>,<context_state>,<context_type>,"<IP_address>"
```
- `<context_state>`: 0 = деактивирован; 1 = активирован

**Пример:**
```
AT+QIACT=1
OK
AT+QIACT?
+QIACT: 1,1,1,"10.7.157.1"
OK
```

---

## AT+QIACTEX — Асинхронная активация PDP

```
AT+QIACTEX=<contextID>
```

Возвращает OK немедленно. Результат приходит через URC:
```
+QIACTEX: <contextID>,<result>
```
- `<result>`: 0 = успех; иначе — код ошибки

---

## AT+QIDEACT — Деактивация PDP-контекста

```
AT+QIDEACT=<contextID>
```
- Максимальное время ответа: 40 с.

---

## AT+QIDEACTEX — Асинхронная деактивация PDP

```
AT+QIDEACTEX=<contextID>
```

Результат через URC:
```
+QIDEACTEX: <contextID>,<result>
```

---

## AT+QIOPEN — Открыть сокет

```
AT+QIOPEN=<contextID>,<connectID>,<service_type>,<IP_address>/<domain_name>,<remote_port>[,<local_port>[,<access_mode>]]
```

| Параметр | Описание |
|---|---|
| `<contextID>` | 1–16 |
| `<connectID>` | ID сокета: 0–11 |
| `<service_type>` | "TCP", "UDP", "TCP LISTENER", "UDP SERVICE", "UDP LISTENER" |
| `<IP_address>` | IP удалённого сервера (для TCP/UDP) |
| `<domain_name>` | Доменное имя удалённого сервера |
| `<remote_port>` | Порт сервера: 0–65535 (только для TCP/UDP) |
| `<local_port>` | Локальный порт: 0–65535. 0 = автоматически. Обязателен для TCP LISTENER/UDP SERVICE/UDP LISTENER |
| `<access_mode>` | 0 = Buffer mode; 1 = Direct push mode; 2 = Transparent mode |

**Типы сервиса:**
- "TCP" — TCP-клиент
- "UDP" — UDP-клиент
- "TCP LISTENER" — TCP-сервер (слушает входящие соединения)
- "UDP SERVICE" — UDP-сервис (отправка/получение от произвольных адресов)
- "UDP LISTENER" — UDP-сервер (только EG95/EG91)

**Для TCP LISTENER/UDP SERVICE/UDP LISTENER**: IP = "127.0.0.1", remote_port не используется, local_port обязателен.

**Ответ (Buffer mode / Direct push mode):**
```
OK
+QIOPEN: <connectID>,<result>
```
- `<result>`: 0 = успех; иначе — ошибка

**Ответ (Transparent mode):**
```
CONNECT
```

Максимальное время ответа: 150 с.

---

## AT+QICLOSE — Закрыть сокет

```
AT+QICLOSE=<connectID>[,<timeout>]
```

| Параметр | Описание |
|---|---|
| `<connectID>` | 0–11 |
| `<timeout>` | Таймаут ожидания FIN ACK: 0–65535 с. По умолчанию: 0 |

- Максимальное время ответа: 10 с (определяется timeout).

---

## AT+QISTATE — Запрос состояния сокетов

```
// Запрос всех соединений
AT+QISTATE

// Запрос всех соединений в контексте
AT+QISTATE=0,<contextID>

// Запрос конкретного соединения
AT+QISTATE=1,<connectID>
```

**Ответ:**
```
+QISTATE: <connectID>,<service_type>,<IP_address>,<remote_port>,<local_port>,<socket_state>,<contextID>,<serverID>,<access_mode>,<AT_port>
```

| `<socket_state>` | Значение |
|---|---|
| 0 | Initial |
| 1 | Opening |
| 2 | Connected |
| 3 | Listening |
| 4 | Closing |

| `<service_type>` (в ответе) | Значение |
|---|---|
| "TCP" | TCP-клиент |
| "UDP" | UDP-клиент |
| "TCP LISTENER" | TCP-сервер (слушает) |
| "TCP INCOMING" | Принятое входящее TCP-соединение |
| "UDP SERVICE" | UDP-сервис |
| "UDP LISTENER" | UDP-сервер (EG95/EG91) |
| "UDP INCOMING" | Принятое входящее UDP-соединение |

| `<AT_port>` | Значение |
|---|---|
| "usbmodem" | USB modem порт |
| "usbat" | USB AT порт |
| "uart1" | UART порт 1 |
| "cmux1"–"cmux4" | MUX порты 1–4 |

---

## AT+QISEND — Отправить данные

Используется в Buffer access mode или Direct push mode.

### Отправка данных переменной длины (TCP/UDP/TCP INCOMING/UDP INCOMING)

```
AT+QISEND=<connectID>
```
После ответа `>` вводятся данные, Ctrl+Z — отправить, Esc — отменить.

### Отправка данных фиксированной длины (TCP/UDP/TCP INCOMING/UDP INCOMING)

```
AT+QISEND=<connectID>,<send_length>
```
После ответа `>` вводится ровно `<send_length>` байт.

### Отправка данных на конкретный адрес (UDP SERVICE)

```
AT+QISEND=<connectID>,<send_length>,<remoteIP>,<remote_port>
```
- `<remoteIP>`: IP-адрес в десятичном формате с точками
- Максимальная длина: 1460 байт

### Запрос статистики отправки

```
AT+QISEND=<connectID>,0
```

**Ответ для TCP:**
```
+QISEND: <total_send_length>,<ackedbytes>,<unackedbytes>
OK
```

**Ответ для UDP:**
```
+QISEND: <total_send_length>,<sentbytes>,<unsentbytes>
OK
```

| Параметр | Описание |
|---|---|
| `<total_send_length>` | Всего байт отправлено |
| `<ackedbytes>` | Байт подтверждено сервером (TCP) |
| `<unackedbytes>` | Байт ещё не подтверждено (TCP) |
| `<sentbytes>` | Байт отправлено модулем (UDP) |
| `<unsentbytes>` | Байт ещё не отправлено (UDP) |

**Коды ответа отправки:**
- `SEND OK` — данные приняты модулем (не гарантирует доставку серверу!)
- `SEND FAIL` — буфер отправки полон, повторить позже
- `ERROR` — ошибка соединения

---

## AT+QIRD — Прочитать входящие данные

Используется в Buffer access mode.

### Чтение данных (TCP/UDP/TCP INCOMING/UDP INCOMING)

```
AT+QIRD=<connectID>[,<read_length>]
```
- `<read_length>`: 0–1500 байт. По умолчанию: весь буфер.

**Ответ (если есть данные):**
```
+QIRD: <read_actual_length><CR><LF><data>
OK
```

**Ответ (нет данных):**
```
+QIRD: 0
OK
```

### Чтение данных (UDP SERVICE)

```
AT+QIRD=<connectID>
```

**Ответ:**
```
+QIRD: <read_actual_length>,<remoteIP>,<remote_port><CR><LF><data>
OK
```

### Запрос статистики буфера

```
AT+QIRD=<connectID>,0
```

**Ответ:**
```
+QIRD: <total_receive_length>,<have_read_length>,<unread_length>
OK
```

| Параметр | Описание |
|---|---|
| `<read_actual_length>` | Фактически прочитано байт |
| `<total_receive_length>` | Всего байт получено |
| `<have_read_length>` | Уже прочитано байт |
| `<unread_length>` | Непрочитанных байт в буфере |

> Важно: если буфер не пуст и приходят новые данные, новый URC +QIURC:"recv" не генерируется, пока весь буфер не будет прочитан.

---

## AT+QISENDEX — Отправить hex-строку

Не работает с UDP SERVICE и TCP LISTENER.

```
AT+QISENDEX=<connectID>,<hex_string>
```

- `<hex_string>`: hex-строка до 512 байт. Модуль автоматически конвертирует 2 hex-символа в 1 ASCII.

**Ответ:**
- `SEND OK` — успех
- `SEND FAIL` — буфер полон
- `ERROR` — ошибка

---

## AT+QIACCEPT — Принять входящее TCP-соединение вручную

Используется когда AT+QICFG="tcp/accept",0 (ручной режим приёма).

```
AT+QIACCEPT=<TCP_listener_connectID>,<accept>,<incoming_connectID>
```

| Параметр | Описание |
|---|---|
| `<TCP_listener_connectID>` | ID TCP LISTENER сокета: 0–11 |
| `<accept>` | 0 = отклонить; 1 = принять |
| `<incoming_connectID>` | ID для нового входящего соединения: 0–11 |

**Ответ при accept=1:**
```
OK
+QIACCEPT: <incoming_connectID>,<remote_addr>,<remote_port>
```

---

## AT+QISWTMD — Переключить режим доступа к данным

Позволяет изменить режим для уже открытого сокета.

```
AT+QISWTMD=<connectID>,<access_mode>
```
- `<access_mode>`: 0 = Buffer; 1 = Direct push; 2 = Transparent

При переключении в режим 2 модуль отвечает `CONNECT`.

---

## AT+QPING — Ping удалённого сервера

Перед использованием нужно активировать PDP через AT+QIACT.

```
AT+QPING=<contextID>,<host>[,<timeout>[,<pingnum>]]
```

| Параметр | Описание |
|---|---|
| `<contextID>` | 1–16 |
| `<host>` | IP или доменное имя |
| `<timeout>` | Таймаут ожидания ответа: 1–255 с. По умолчанию: 4 |
| `<pingnum>` | Количество запросов: 1–10. По умолчанию: 4 |

**Ответ (URC для каждого запроса):**
```
+QPING: <ping_result>[,<IP_address>,<bytes>,<time>,<ttl>]
```

**Итоговый URC:**
```
+QPING: <finresult>[,<sent>,<rcvd>,<lost>,<min>,<max>,<avg>]
```

| Параметр | Описание |
|---|---|
| `<ping_result>` | 0 = ответ получен; иначе — код ошибки |
| `<bytes>` | Размер ping-запроса |
| `<time>` | Время ответа (мс) |
| `<ttl>` | Time-to-live |
| `<sent>` | Отправлено запросов |
| `<rcvd>` | Получено ответов |
| `<lost>` | Потеряно |
| `<min>/<max>/<avg>` | Мин/макс/средн. время (мс) |

**Пример:**
```
AT+QPING=1,"www.example.com"
OK
+QPING: 0,"192.0.2.2",32,192,255
+QPING: 0,"192.0.2.2",32,240,255
+QPING: 0,"192.0.2.2",32,241,255
+QPING: 0,"192.0.2.2",32,479,255
+QPING: 0,4,4,0,192,479,287
```

---

## AT+QNTP — Синхронизация времени через NTP

```
AT+QNTP=<contextID>,<server>[,<port>[,<autosettime>]]
```

| Параметр | Описание |
|---|---|
| `<contextID>` | 1–16 |
| `<server>` | Адрес NTP-сервера |
| `<port>` | Порт NTP: 1–65535 |
| `<autosettime>` | 0 = не устанавливать системное время; 1 = установить |

**Ответ:**
```
OK
+QNTP: <result>,"<time>"
```
- `<time>` в формате "YYYY/MM/DD,hh:mm:ss±zz" (zz = timezone -48 до +56)
- Максимальное время ответа: 125 с.

**Пример:**
```
AT+QNTP=1,"192.0.2.2",123
OK
+QNTP: 0,"2019/07/21,06:10:59+00"
AT+CCLK?
+CCLK: "19/07/21,06:11:05+00"
OK
```

---

## AT+QIDNSCFG — Настройка DNS-серверов

```
AT+QIDNSCFG=<contextID>[,<pridnsaddr>[,<secdnsaddr>]]
```

| Параметр | Описание |
|---|---|
| `<contextID>` | 1–16 |
| `<pridnsaddr>` | Адрес основного DNS-сервера |
| `<secdnsaddr>` | Адрес резервного DNS-сервера |

Если параметры не указаны — запрос текущих настроек.

---

## AT+QIDNSGIP — Получить IP по доменному имени

```
AT+QIDNSGIP=<contextID>,<hostname>
```

**Ответ (результат через URC):**
```
OK
+QIURC: "dnsgip",<result>,<IP_count>,<DNS_ttl>
+QIURC: "dnsgip",<hostIPaddr>
[...]
```

| Параметр | Описание |
|---|---|
| `<result>` | Код результата (0 = успех) |
| `<IP_count>` | Количество найденных IP-адресов |
| `<DNS_ttl>` | Время жизни DNS-записи |
| `<hostIPaddr>` | Найденный IP-адрес |

Максимальное время ответа: 60 с.

---

## AT+QICFG — Настройка опциональных параметров TCP/IP

```
AT+QICFG=<cfg_param>[,<param_value>]
```

### Параметры конфигурации

| Подкоманда | Синтаксис | Описание |
|---|---|---|
| "transpktsize" | `AT+QICFG="transpktsize"[,<transpktsize>]` | Размер пакета в transparent mode: 1–1460. По умолч.: 1024 |
| "transwaittm" | `AT+QICFG="transwaittm"[,<transwaittm>]` | Таймаут ожидания данных в transparent mode: 0–20 (×100 мс). По умолч.: 2 |
| "dataformat" | `AT+QICFG="dataformat"[,<send>,<recv>]` | Формат данных: 0=Text, 1=Hex |
| "viewmode" | `AT+QICFG="viewmode"[,<view_mode>]` | Формат вывода: 0 = заголовок+CRLF+данные; 1 = заголовок+данные |
| "tcp/retranscfg" | `AT+QICFG="tcp/retranscfg"[,<max_backoffs>,<max_rto>]` | TCP-ретрансмиссия: backoffs 3–20 (по умолч. 12); rto 5–1000 (×100 мс, по умолч. 600) |
| "dns/cache" | `AT+QICFG="dns/cache"[,<dns_cache>]` | DNS-кэш: 0=выкл; 1=вкл |
| "qisend/timeout" | `AT+QICFG="qisend/timeout"[,<time>]` | Таймаут ввода данных для AT+QISEND: 0–3600 с |
| "passiveclosed" | `AT+QICFG="passiveclosed"[,<closed>]` | Пассивное закрытие TCP при закрытии сервера: 0=выкл; 1=вкл |
| "udp/readmode" | `AT+QICFG="udp/readmode"[,<mode>]` | Режим чтения UDP: 0=без блокировки; 1=потоковый |
| "udp/sendmode" | `AT+QICFG="udp/sendmode"[,<mode>]` | Режим отправки UDP |
| "tcp/accept" | `AT+QICFG="tcp/accept"[,<state>]` | Автоприём TCP-соединений: 0=выкл (вручную); 1=авто |
| "tcp/keepalive" | `AT+QICFG="tcp/keepalive"[,<enable>[,<idle_time>,<interval_time>,<probe_cnt>]]` | TCP keepalive: idle 1–120 мин; interval 25–100 с; probe_cnt 3–10 |
| "recv/buffersize" | `AT+QICFG="recv/buffersize"[,<recv_buffersize>]` | Размер буфера приёма: 10240–524288. По умолч.: 10240 |
| "window/scale" | `AT+QICFG="window/scale"[,<enable>]` | TCP window scaling: 0=выкл; 1=вкл |
| "sendpktsize" | `AT+QICFG="sendpktsize"[,<sendpktsize>]` | Макс. размер одного пакета: 1–1960. По умолч.: 1424 |
| "send/auto" | `AT+QICFG="send/auto",<connectID>[,<cycle_time>[,<msg_auto>]]` | Автоотправка heartbeat: cycle_time 20–86400 с; msg_auto — содержимое |
| "recv/ignore" | `AT+QICFG="recv/ignore",<connectID>[,<msg_ignore>]` | Фильтрация входящих данных |
| "wakeup/data" | `AT+QICFG="wakeup/data",<connectID>[,<wakeup_data>]` | Данные wake-up пакета |
| "recvind" | `AT+QICFG="recvind"[,<enable>]` | URC формат буферного режима: 0=без длины; 1=с длиной |
| "dcdmode" | `AT+QICFG="dcdmode"[,<dcd_mode>]` | De-assertion carrier detect в transparent mode: 0=выкл; 1=вкл |

> Примечание: `AT+QICFG="tcp/retranscfg"` применяется ко всем TCP-сокетам и не сохраняется в NV.

---

## AT+QISDE — Эхо данных AT+QISEND

```
AT+QISDE=<echo>
```
- `<echo>`: 0 = не эхировать; 1 = эхировать (отображать введённые данные)

---

## AT+QIGETERROR — Получить последний код ошибки

```
AT+QIGETERROR
```

**Ответ:**
```
+QIGETERROR: <result>,<errcode_description>
OK
```

---

## URC — Уведомления TCP/IP

Все URC TCP/IP начинаются с `+QIURC:`.

### +QIURC: "closed" — соединение закрыто

```
+QIURC: "closed",<connectID>
```
Генерируется при закрытии TCP-сокета удалённой стороной или из-за сетевой ошибки. `<socket_state>` становится "Closing". Для сброса в Initial: AT+QICLOSE.

### +QIURC: "recv" — входящие данные (Buffer mode)

```
+QIURC: "recv",<connectID>
```
Данные читаются через AT+QIRD.

### +QIURC: "recv" — входящие данные (Direct push mode, TCP/UDP/TCP INCOMING)

```
+QIURC: "recv",<connectID>,<currentrecvlength><CR><LF><data>
```

### +QIURC: "recv" — входящие данные (Direct push mode, UDP SERVICE)

```
+QIURC: "recv",<connectID>,<currentrecvlength>,<remoteIP>,<remote_port><CR><LF><data>
```

### +QIURC: "incoming full" — входящий лимит достигнут

```
+QIURC: "incoming full"
```
Входящее соединение отклонено — нет ресурсов.

### +QIURC: "incoming" — новое входящее соединение

```
+QIURC: "incoming",<connectID>,<serverID>,<remoteIP>,<remote_port>
```
Генерируется когда клиент подключается к TCP LISTENER или UDP LISTENER. `<connectID>` — автоматически назначенный ID нового соединения. `<serverID>` = connectID слушающего сервера.

### +QIURC: "pdpdeact" — деактивация PDP

```
+QIURC: "pdpdeact",<contextID>
```
PDP-контекст деактивирован сетью. Нужно выполнить AT+QIDEACT для сброса всех соединений.

### +QIURC: "wakeup/data" — получены wake-up данные

```
+QIURC: "wakeup/data",<connectID>
```

### +QIURC: "dnsgip" — результат DNS-запроса

```
+QIURC: "dnsgip",<result>,<IP_count>,<DNS_ttl>
+QIURC: "dnsgip",<hostIPaddr>
```

---

## Коды результата

| `<result>` | Значение |
|---|---|
| 0 | Успех |
| 550 | Unknown error |
| 551 | Operation blocked |
| 552 | Invalid parameters |
| 553 | Memory allocation failed |
| 554 | Create socket failed |
| 555 | Operation not supported |
| 556 | Socket bind failed |
| 557 | Socket listen failed |
| 558 | Socket write failed |
| 559 | Socket read failed |
| 560 | Socket accept failed |
| 561 | Activate PDP context failed |
| 562 | Deactivate PDP context failed |
| 563 | Socket identity already in use |
| 564 | DNS busy |
| 565 | DNS failed |
| 566 | Socket connect failed |
| 567 | Connection reset |
| 568 | System busy |
| 569 | Operation timeout |
| 570 | PDP context deactivated |
| 571 | User cancelled send |
| 572 | Operation not allowed |
| 573 | Port busy |

---

## Примеры

### Пример 1: Настройка и активация контекста

```
AT+QICSGP=1,1,"UNINET","","",1     // APN = UNINET (China Unicom)
OK
AT+QIACT=1
OK
AT+QIACT?
+QIACT: 1,1,1,"10.7.157.1"
OK
AT+QIDEACT=1
OK
```

### Пример 2: TCP-клиент в Buffer Access Mode

```
// Открыть TCP-соединение
AT+QIOPEN=1,0,"TCP","192.0.2.2",8009,0,0
OK
+QIOPEN: 0,0

// Проверить состояние
AT+QISTATE=1,0
+QISTATE: 0,"TCP","192.0.2.2",8009,65514,2,1,0,0,"usbmodem"
OK

// Отправить данные (переменная длина)
AT+QISEND=0
> test1<Ctrl+Z>
SEND OK

// Отправить данные (фиксированная длина)
AT+QISEND=0,4
> test
SEND OK

// Проверить статистику отправки
AT+QISEND=0,0
+QISEND: 9,9,0
OK

// Отправить hex-строку
AT+QISENDEX=0,"3132333435"
SEND OK

// Получить данные (URC и чтение)
+QIURC: "recv",0
AT+QIRD=0,1500
+QIRD: 5
test1
OK

// Запрос статистики буфера
AT+QIRD=0,0
+QIRD: 10,10,0
OK

// Закрыть соединение
AT+QICLOSE=0
OK
```

### Пример 3: TCP-клиент в Transparent Transmission Mode

```
AT+QIOPEN=1,0,"TCP","192.0.2.2",8009,0,2
CONNECT

<все данные с COM-порта отправляются напрямую>
<все данные от сервера выводятся на COM-порт>

// Выход из прозрачного режима
+++
// Закрыть соединение
AT+QICLOSE=0
OK
```

### Пример 4: TCP-клиент в Direct Push Mode

```
AT+QIOPEN=1,0,"TCP","192.0.2.2",8009,0,1
OK
+QIOPEN: 0,0

AT+QISTATE=1,0
+QISTATE: 0,"TCP","192.0.2.2",8009,65344,2,1,0,1,"usbmodem"
OK

// Отправить данные
AT+QISEND=0
> test1<Ctrl+Z>
SEND OK

// Данные приходят автоматически через URC
+QIURC: "recv",0,4
test

AT+QICLOSE=0
OK
```

### Пример 5: TCP-сервер (Buffer Access Mode)

```
// Открыть TCP LISTENER на порту 2020
AT+QIOPEN=1,1,"TCP LISTENER","127.0.0.1",0,2020,0
OK
+QIOPEN: 1,0

AT+QISTATE=0,1
+QISTATE: 1,"TCP LISTENER","10.7.157.1",0,2020,3,1,1,0,"usbmodem"
OK

// Входящее подключение
+QIURC: "incoming",11,1,"172.31.242.222",54091

// Получить данные от клиента
+QIURC: "recv",11
AT+QIRD=11,1500
+QIRD: 4
test
OK

// Закрыть входящее соединение, затем сервер
AT+QICLOSE=11
OK
AT+QICLOSE=1
OK
```

### Пример 6: UDP SERVICE

```
// Открыть UDP SERVICE на порту 3030
AT+QIOPEN=1,2,"UDP SERVICE","127.0.0.1",0,3030,0
OK
+QIOPEN: 2,0

// Отправить данные на конкретный IP
AT+QISEND=2,10,"10.7.89.10",6969
> 1234567890
SEND OK

// Получить данные с адресом источника
+QIURC: "recv",2
AT+QIRD=2
+QIRD: 4,"10.7.76.34",7687
AAAA
OK

AT+QICLOSE=2
OK
```

### Пример 7: Ping

```
AT+QPING=1,"www.example.com"
OK
+QPING: 0,"192.0.2.2",32,192,255
+QPING: 0,"192.0.2.2",32,240,255
+QPING: 0,"192.0.2.2",32,241,255
+QPING: 0,"192.0.2.2",32,479,255
+QPING: 0,4,4,0,192,479,287
```

### Пример 8: Получить последний код ошибки

```
AT+QIOPEN=1,"TCP","192.0.2.2",8009,0,1    // ошибка: нет connectID
ERROR
AT+QIGETERROR
+QIGETERROR: 552, invalid parameters
OK
```

---

## Сводная таблица команд

| Команда | Назначение |
|---|---|
| `AT+QICSGP` | Настройка PDP-контекста (APN, тип) |
| `AT+QIACT` | Активировать PDP-контекст |
| `AT+QIACTEX` | Асинхронная активация PDP |
| `AT+QIDEACT` | Деактивировать PDP-контекст |
| `AT+QIDEACTEX` | Асинхронная деактивация PDP |
| `AT+QIOPEN` | Открыть сокет (TCP/UDP/LISTENER/SERVICE) |
| `AT+QICLOSE` | Закрыть сокет |
| `AT+QISTATE` | Запрос состояния сокетов |
| `AT+QISEND` | Отправить данные |
| `AT+QIRD` | Прочитать входящие данные (buffer mode) |
| `AT+QISENDEX` | Отправить данные в hex-формате |
| `AT+QIACCEPT` | Вручную принять входящее TCP-соединение |
| `AT+QISWTMD` | Переключить режим доступа к данным |
| `AT+QPING` | Ping удалённого сервера |
| `AT+QNTP` | Синхронизация времени через NTP |
| `AT+QIDNSCFG` | Настройка DNS-серверов |
| `AT+QIDNSGIP` | Получить IP по доменному имени |
| `AT+QICFG` | Настройка дополнительных параметров |
| `AT+QISDE` | Управление эхом данных AT+QISEND |
| `AT+QIGETERROR` | Получить последний код ошибки |
