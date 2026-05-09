---
type: research
title: Quectel EC2x&EG2x&EG9x&EM05 Series SSL Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, ssl, tls, dtls, security, at-commands]
source: quectel_ec2xeg2xeg9xem05_series_ssl_application_note_v1-3.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Quectel EC2x/EG2x/EG9x/EM05 — SSL Application Note

Версия документа: v1.3. Применимые модули: EC20-CE, EC21, EC25, EG21-G, EG25-G, EG21-GL, EG25-GL, EG91, EG95, EM05.

Модуль поддерживает SSL/TLS для защищённых соединений. Доступны 6 независимых SSL-контекстов (SSL_ctxID 0–5). Поддерживаются режимы: Buffer access mode, Direct push mode, Transparent transmission mode.

---

## Общий порядок работы

```
1. Загрузить сертификаты через AT+QFUPL (File Application Note)
2. AT+QSSLCFG    → настройка SSL-контекста (сертификаты, версия, шифры)
3. AT+QIACT       → активировать PDP-контекст
4. AT+QSSLOPEN   → открыть SSL-соединение
5. AT+QSSLSEND   → отправить данные
6. AT+QSSLRECV   → получить данные (в буферном режиме)
7. AT+QSSLCLOSE  → закрыть соединение
```

---

## AT+QSSLCFG — Настройка SSL-контекста

Конфигурирует параметры SSL/TLS для заданного контекста.

```
AT+QSSLCFG=<ssl_param>,<SSL_ctxID>[,<param_value>]
```

- `<SSL_ctxID>`: 0–5 (индекс SSL-контекста)

### sslversion — версия протокола

```
AT+QSSLCFG="sslversion",<SSL_ctxID>[,<sslversion>]
```

| `<sslversion>` | Значение |
|---|---|
| 0 | SSL 3.0 |
| 1 | TLS 1.0 |
| 2 | TLS 1.1 |
| 3 | TLS 1.2 |
| 4 | All (по умолчанию) |

### ciphersuite — набор шифров

```
AT+QSSLCFG="ciphersuite",<SSL_ctxID>[,<ciphersuites>]
```

- `<ciphersuites>`: hex-значение. По умолчанию 0xFFFF (все поддерживаемые).

Поддерживаемые наборы шифров:
| Код | Шифр |
|---|---|
| 0x0035 | TLS_RSA_WITH_AES_256_CBC_SHA |
| 0x002F | TLS_RSA_WITH_AES_128_CBC_SHA |
| 0x0005 | TLS_RSA_WITH_RC4_128_SHA |
| 0x0004 | TLS_RSA_WITH_RC4_128_MD5 |
| 0x000A | TLS_RSA_WITH_3DES_EDE_CBC_SHA |
| 0x003D | TLS_RSA_WITH_AES_256_CBC_SHA256 |
| 0xC011 | TLS_ECDHE_RSA_WITH_RC4_128_SHA |
| 0xC012 | TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA |
| 0xC013 | TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA |
| 0xC014 | TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA |
| 0xC027 | TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256 |
| 0xC028 | TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384 |
| 0xC02B | TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256 |
| 0xC02F | TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256 |
| 0x009C | TLS_RSA_WITH_AES_128_GCM_SHA256 |
| 0xFFFF | Все поддерживаемые (по умолчанию) |

### cacert — доверенный CA-сертификат

```
AT+QSSLCFG="cacert",<SSL_ctxID>[,<cacertpath>]
```
- `<cacertpath>`: путь к файлу CA-сертификата (загружается в UFS через AT+QFUPL)

### cacertex — расширенная цепочка CA-сертификатов

```
AT+QSSLCFG="cacertex",<SSL_ctxID>[,<cacertpath>[,<clientcertpath>]]
```

### clientcert — сертификат клиента

```
AT+QSSLCFG="clientcert",<SSL_ctxID>[,<clientcertpath>]
```

### clientkey — приватный ключ клиента

```
AT+QSSLCFG="clientkey",<SSL_ctxID>[,<clientkeypath>]
```

### seclevel — уровень аутентификации

```
AT+QSSLCFG="seclevel",<SSL_ctxID>[,<seclevel>]
```

| `<seclevel>` | Значение |
|---|---|
| 0 | Без аутентификации (по умолчанию) |
| 1 | Проверка сертификата сервера (нужен cacert) |
| 2 | Взаимная аутентификация: сервер + клиент (нужны cacert, clientcert, clientkey) |

### ignorelocaltime — игнорировать время действия сертификата

```
AT+QSSLCFG="ignorelocaltime",<SSL_ctxID>[,<ignorelocaltime>]
```
- 0 = проверять время действия; 1 = игнорировать (полезно если RTC не настроен)

### negotiatetime — таймаут TLS-хэндшейка

```
AT+QSSLCFG="negotiatetime",<SSL_ctxID>[,<negotiatetime>]
```
- Диапазон: 10–300 с. По умолчанию: 300 с.

### sni — Server Name Indication

```
AT+QSSLCFG="sni",<SSL_ctxID>[,<sni>]
```
- 0 = отключить; 1 = включить SNI (нужен для серверов с виртуальным хостингом)

### closetimemode — единицы таймаута закрытия

```
AT+QSSLCFG="closetimemode",<SSL_ctxID>[,<closetimemode>]
```
- 0 = секунды; 1 = миллисекунды

### ignoremulticertchainverify

```
AT+QSSLCFG="ignoremulticertchainverify",<SSL_ctxID>[,<ignore>]
```
- 0 = не игнорировать; 1 = игнорировать проверку цепочки нескольких сертификатов

### ignoreinvalidcertsign

```
AT+QSSLCFG="ignoreinvalidcertsign",<SSL_ctxID>[,<ignore>]
```
- 0 = не игнорировать; 1 = игнорировать неверную подпись сертификата

### psk — Pre-Shared Key

```
AT+QSSLCFG="psk",<SSL_ctxID>[,<psk_identity>[,<psk>]]
```
- `<psk_identity>`: строка идентификатора PSK (0–255 символов)
- `<psk>`: строка ключа PSK (0–255 символов)

### dtls — DTLS (Datagram TLS)

```
AT+QSSLCFG="dtls",<SSL_ctxID>[,<dtls_enable>]
```
- 0 = отключить DTLS; 1 = включить DTLS

### dtlsversion — версия DTLS

```
AT+QSSLCFG="dtlsversion",<SSL_ctxID>[,<dtlsversion>]
```
- 0 = DTLSv1.0; 1 = DTLSv1.2

### session_cache — кэш SSL-сессий (session resumption)

```
AT+QSSLCFG="session_cache",<SSL_ctxID>[,<enable>]
```
- 0 = отключить; 1 = включить (ускоряет повторное подключение)

### alpn — Application Layer Protocol Negotiation

```
AT+QSSLCFG="alpn",<SSL_ctxID>[,<alpn_name>]
```

### renegotiation — повторное согласование TLS

```
AT+QSSLCFG="renegotiation",<SSL_ctxID>[,<enable>]
```
- 0 = отключить; 1 = включить TLS renegotiation

### ignorecertitem — игнорирование элементов проверки сертификата

```
AT+QSSLCFG="ignorecertitem",<SSL_ctxID>[,<ignorecertitem>]
```

Это битовая маска. Значение 0 = проверять всё (по умолчанию):

| Бит (значение) | Что игнорируется |
|---|---|
| 0 | Ничего не игнорировать |
| 1 (0x1) | Срок действия сертификата |
| 4 (0x4) | Несовпадение CN (Common Name) |
| 8 (0x8) | Не подписан доверенным CA |
| 256 (0x100) | Другие ошибки |
| 2048 (0x800) | keyUsage |
| 4096 (0x1000) | extendedKeyUsage |
| 8192 (0x2000) | nsCertType |
| 32768 (0x8000) | Неприемлемый публичный ключ |
| 65536 (0x10000) | Неприемлемый секретный ключ |
| 1048575 (0xFFFFF) | Игнорировать всё |

---

## AT+QSSLOPEN — Открыть SSL-соединение

```
AT+QSSLOPEN=<PDP_ctxID>,<SSL_ctxID>,<clientID>,<serveraddr>,<server_port>[,<access_mode>]
```

| Параметр | Описание |
|---|---|
| `<PDP_ctxID>` | ID PDP-контекста: 1–16 |
| `<SSL_ctxID>` | ID SSL-контекста: 0–5 |
| `<clientID>` | ID клиента: 0–11 |
| `<serveraddr>` | IP-адрес или доменное имя сервера |
| `<server_port>` | Порт сервера |
| `<access_mode>` | 0 = Buffer mode; 1 = Direct push mode; 2 = Transparent mode |

**Ответ (Buffer mode / Direct push mode):**
```
OK
+QSSLOPEN: <clientID>,<result>
```
- `<result>`: 0 = успех; иначе — код ошибки

**Ответ (Transparent mode):**
```
CONNECT
```

Максимальное время ответа: 150 с.

---

## AT+QSSLSEND — Отправить данные через SSL

Используется в Buffer access mode или Direct push mode.

```
AT+QSSLSEND=<clientID>[,<sendlen>]
```

| Параметр | Описание |
|---|---|
| `<clientID>` | 0–11 |
| `<sendlen>` | Длина данных: 1–1460 байт |

После ответа `>` вводятся данные. Ctrl+Z — отправить, Esc — отменить.

**Ответ:**
```
SEND OK    // данные приняты модулем
SEND FAIL  // буфер отправки полон
ERROR      // ошибка
```

---

## AT+QSSLRECV — Получить данные через SSL

Используется в Buffer access mode для чтения данных из буфера.

```
AT+QSSLRECV=<clientID>[,<readlen>]
```

| Параметр | Описание |
|---|---|
| `<clientID>` | 0–11 |
| `<readlen>` | Максимальная длина для чтения: 1–1500 байт |

**Ответ:**
```
+QSSLRECV: <read_actual_length>
<data>
OK
```

Если данных нет:
```
+QSSLRECV: 0
OK
```

---

## AT+QSSLCLOSE — Закрыть SSL-соединение

```
AT+QSSLCLOSE=<clientID>[,<close_timeout>]
```

| Параметр | Описание |
|---|---|
| `<clientID>` | 0–11 |
| `<close_timeout>` | Таймаут: 0–65535 (с или мс, в зависимости от closetimemode) |

---

## AT+QSSLSTATE — Запрос состояния SSL-соединений

```
AT+QSSLSTATE[=<clientID>]
```

**Ответ:**
```
+QSSLSTATE: <clientID>,<SSL_ctxID>,<serveraddr>,<server_port>,<socket_state>,<PDP_ctxID>,<access_mode>,<AT_port>
OK
```

| `<socket_state>` | Значение |
|---|---|
| 0 | Initial |
| 1 | Opening |
| 2 | Connected |
| 3 | Listening |
| 4 | Closing |

---

## URC — Уведомления SSL

### +QSSLURC: "recv" — данные получены (Buffer mode)

```
+QSSLURC: "recv",<clientID>
```
Модуль уведомляет, что в буфере есть данные. Читать через AT+QSSLRECV.

### +QSSLURC: "closed" — соединение закрыто аварийно

```
+QSSLURC: "closed",<clientID>
```

---

## Коды ошибок SSL (AT+QIGETERROR)

| Код | Описание |
|---|---|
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
| 561 | Open PDP context failed |
| 562 | Close PDP context failed |
| 563 | Socket identity has been used |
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
| 574 | SSL handshake failed |

---

## Примеры

### Пример 1: Buffer Access Mode

```
// 1. Загрузить CA-сертификат
AT+QFUPL="cacert.pem",1234,60
CONNECT
<содержимое cacert.pem>
+QFUPL: 1234,A1B2
OK

// 2. Настроить SSL-контекст
AT+QSSLCFG="sslversion",1,4        // все версии TLS
AT+QSSLCFG="ciphersuite",1,0xFFFF  // все шифры
AT+QSSLCFG="cacert",1,"cacert.pem"
AT+QSSLCFG="seclevel",1,1          // проверка сервера
AT+QSSLCFG="ignorelocaltime",1,1

// 3. Активировать PDP
AT+QIACT=1
OK

// 4. Открыть SSL-соединение
AT+QSSLOPEN=1,1,0,"secure.example.com",8883,0
OK
+QSSLOPEN: 0,0

// 5. Отправить данные
AT+QSSLSEND=0,5
> Hello
SEND OK

// 6. Получить уведомление и прочитать данные
+QSSLURC: "recv",0
AT+QSSLRECV=0,1500
+QSSLRECV: 5
World
OK

// 7. Закрыть
AT+QSSLCLOSE=0,10
OK
```

### Пример 2: Transparent Transmission Mode

```
// Настроить SSL-контекст (аналогично выше)
AT+QSSLCFG="seclevel",0,0           // без аутентификации

// Открыть в прозрачном режиме
AT+QSSLOPEN=1,0,0,"example.com",443,2
CONNECT

// Все данные с COM-порта отправляются через SSL
// Для выхода: +++  (без CR/LF, с паузой до и после)
```

### Пример 3: Взаимная аутентификация (seclevel=2)

```
// Загрузить все три файла
AT+QFUPL="cacert.pem",<size>,60
AT+QFUPL="client.crt",<size>,60
AT+QFUPL="client.key",<size>,60

// Настроить контекст
AT+QSSLCFG="cacert",0,"cacert.pem"
AT+QSSLCFG="clientcert",0,"client.crt"
AT+QSSLCFG="clientkey",0,"client.key"
AT+QSSLCFG="seclevel",0,2
AT+QSSLCFG="sslversion",0,3          // TLS 1.2

// Подключиться
AT+QSSLOPEN=1,0,0,"mtls-server.com",8883,0
OK
+QSSLOPEN: 0,0
```

---

## Сводная таблица команд

| Команда | Назначение |
|---|---|
| `AT+QSSLCFG` | Настройка SSL-контекста (сертификаты, версия, шифры, уровень) |
| `AT+QSSLOPEN` | Открыть SSL-соединение |
| `AT+QSSLSEND` | Отправить данные через SSL |
| `AT+QSSLRECV` | Прочитать данные из SSL-буфера |
| `AT+QSSLCLOSE` | Закрыть SSL-соединение |
| `AT+QSSLSTATE` | Запросить состояние SSL-соединений |
