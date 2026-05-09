---
type: research
title: EC2x&EG2x&EG9x&EM05 Series SMTP Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, smtp, email, ssl, tls, starttls, at-commands]
source: quectel_ec2xeg2xeg9xem05_series_smtp_application_note_v1-2.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG2x&EG9x&EM05 Series SMTP Application Note

Версия 1.2, дата: 2025-03-07. Документ описывает AT-команды для отправки email по протоколу SMTP.

## 1. Применимые модули

| Семейство | Модули |
|-----------|--------|
| EC2x | EC20-CE, EC21 Series, EC25 Series |
| EG2x | EG21-G, EG25-G, EG21-GL, EG25-GL |
| EG9x | EG91 Series, EG95 Series |
| — | EM05 Series |

---

## 2. Введение

### 2.1 Типы SSL-соединений

| `<SSL_type>` | Режим | Порт | Описание |
|-------------|-------|------|----------|
| 0 | Without SSL | 25 | Незашифрованное соединение |
| 1 | SSL/TLS | 465 или 587 | Полностью зашифрованное соединение |
| 2 | STARTTLS | 25, 465 или 587 | Начало без шифрования, затем upgrade до TLS |

### 2.2 Data Mode (режим данных)

При выполнении `AT+QSMTPBODY` порт переходит в data mode. Все данные через COM-порт считаются телом письма. Выход из data mode:
- Автоматически: когда введено `<body_length>` байт
- Автоматически: при истечении `<input_time>`
- Вручную: ввести `+++` (соблюдая паузы по 1 секунде до и после)
- Вручную: переключить DTR (если AT&D1 настроен)

### 2.3 Процесс отправки email

```
Шаг 1: Настроить и активировать PDP-контекст
  AT+QICSGP, AT+QIACT
  AT+QSMTPCFG="contextid",<ID>

Шаг 2: Настроить SMTP-сервер и аккаунт
  AT+QSMTPCFG="ssltype",<type>
  AT+QSMTPCFG="sslctxid",<SSL_ctxID>    // если SSL/STARTTLS
  AT+QSSLCFG="ciphersuite",<ctxID>,<suite>
  AT+QSMTPCFG="smtpserver",<addr>,<port>
  AT+QSMTPCFG="account",<user>,<pass>
  AT+QSMTPCFG="sender",<name>,<email>

Шаг 3: Составить email
  AT+QSMTPDST=1,<type>,<email>    // Получатели
  AT+QSMTPSUB=<charset>,<subject>  // Тема
  AT+QSMTPBODY=<charset>,<length>,<timeout>  // Тело

Шаг 4: Отправить
  AT+QSMTPPUT=<timeout>

Шаг 5: Очистить
  AT+QSMTPCLR
  AT+QFDEL="RAM:file"
  AT+QIDEACT=<contextID>   // Деактивировать PDP (если долго не используется)
```

---

## 3. AT-команды SMTP

### 3.1 AT+QSMTPCFG — Настройка SMTP-сервера

Настраивает SMTP-сервер, аккаунт и SSL.

```
AT+QSMTPCFG=<param>[,<value1>[,<value2>]]
```

**Конфигурации:**

#### Аккаунт пользователя:
```
AT+QSMTPCFG="account"[,<username>,<password>]
```
- `<username>`: строка, максимум 50 байт
- `<password>`: строка, максимум 50 байт

#### Отправитель:
```
AT+QSMTPCFG="sender"[,<sender_name>,<sender_email>]
```
- `<sender_name>`: имя отправителя, максимум 50 байт
- `<sender_email>`: email отправителя, максимум 50 байт

#### SMTP-сервер:
```
AT+QSMTPCFG="smtpserver"[,<srvaddr>,<srvport>]
```
- `<srvaddr>`: IP или домен, максимум 50 байт
- `<srvport>`: порт, по умолчанию 25

#### PDP контекст:
```
AT+QSMTPCFG="contextid"[,<contextID>]
```
- Диапазон: 1–16, по умолчанию 1

#### SSL контекст:
```
AT+QSMTPCFG="sslctxid"[,<SSL_ctxID>]
```
- Диапазон: 0–5, по умолчанию 1

#### Тип SSL:
```
AT+QSMTPCFG="ssltype"[,<SSL_type>]
```
- 0 = Without SSL (по умолчанию)
- 1 = SSL
- 2 = STARTTLS

#### Body original (без charset):
```
AT+QSMTPCFG="bodyoriginal"[,<body_switch>]
```
- 0 = Отключить (по умолчанию)
- 1 = Включить: отправлять тело без charset-заголовка (оригинальный SMTP body)

**Характеристики:** вступает в силу немедленно; конфигурация **не сохраняется**.

---

### 3.2 AT+QSMTPDST — Управление получателями

Добавляет или удаляет получателей email. Максимум 20 получателей (включая CC и BCC).

```
AT+QSMTPDST=<mode>[,<type>[,<emailaddr>]]
```

**Параметры:**

| Параметр | Значения |
|----------|----------|
| `<mode>` | 0 = Удалить всех получателей |
| | 1 = Добавить получателя (тогда нужен `<type>` и `<emailaddr>`) |
| `<type>` | 1 = All recipients (обычный TO) |
| | 2 = CC recipients |
| | 3 = BCC recipients |
| `<emailaddr>` | Адрес email, максимум 50 байт |

**Read Command:** `AT+QSMTPDST?` — возвращает список всех получателей.

**Пример:**
```
AT+QSMTPDST=1,1,"quectel_test@example.com"   // Добавить TO
OK
AT+QSMTPDST=1,2,"quectel_test@test.com"      // Добавить CC
OK
AT+QSMTPDST?
+QSMTPDST: 1,"quectel_test@example.com"
+QSMTPDST: 2,"quectel_test@test.com"
OK
AT+QSMTPDST=0     // Удалить всех
OK
```

---

### 3.3 AT+QSMTPSUB — Тема письма

Устанавливает тему email. Если charset не ASCII — `<subject>` должен быть hex-строкой.

```
AT+QSMTPSUB=<charset>,<subject>
```

**Параметры `<charset>`:**

| Значение | Описание |
|----------|----------|
| 0 | ASCII |
| 1 | UTF-8 |
| 2 | GB2312 |
| 3 | BIG5 |

**Параметр `<subject>`:**
- Для ASCII: обычная строка, длина 0–100 байт
- Для других charset: hex-строка, длина 0–200 байт (чётная)

**Read Command:** `AT+QSMTPSUB?` — возвращает текущую тему.

**Примеры:**
```
// ASCII тема
AT+QSMTPSUB=0,"TEST SMTP"
OK
AT+QSMTPSUB?
+QSMTPSUB: 0,"TEST SMTP"
OK

// UTF-8 тема (hex-строка для "TEST SMTP")
AT+QSMTPSUB=1,"7465737420534D5450"
OK
```

---

### 3.4 AT+QSMTPBODY — Тело письма

Открывает data mode для ввода тела письма. Максимальный размер тела: **10 КБайт**.

```
AT+QSMTPBODY=<charset>,<body_length>[,<input_time>]
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<charset>` | 0=ASCII, 1=UTF-8, 2=GB2312, 3=BIG5 |
| `<body_length>` | Длина тела, 1–10240 байт |
| `<input_time>` | Таймаут ввода, 1–65535 с, по умолчанию 90 |

**Ответ при входе в data mode:**
```
CONNECT
<ввод тела письма>
+QSMTPBODY: <input_length>
OK
```

**Выход из data mode раньше времени:** ввести `+++` (пауза 1с до и после).

**Примеры:**
```
// Тело 100 байт ASCII, таймаут 120 с
AT+QSMTPBODY=0,100,120
CONNECT
<Ввести 100 байт текста>
+QSMTPBODY: 100
OK

// Ввести меньше байт и завершить через +++
AT+QSMTPBODY=0,100,120
CONNECT
Hello, this is a test email.
+++                          // (пауза 1с до и после +++!)
+QSMTPBODY: 29
OK
```

---

### 3.5 AT+QSMTPATT — Вложения письма

Добавляет или удаляет вложения. Максимум **10 вложений**. Файлы из RAM строго рекомендуются.

```
AT+QSMTPATT=<mode>[,<file_index>[,<file_name>]]
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<mode>` | 0 = Удалить все вложения |
| | 1 = Добавить вложение |
| `<file_index>` | Индекс вложения: 1–10 |
| `<file_name>` | Имя файла, максимум 50 байт |

**Read Command:** `AT+QSMTPATT?` — список вложений с размерами.

**Пример:**
```
// Загрузить файл в RAM
AT+QFUPL="RAM:test.txt",200,300,1
CONNECT
<Input 200 bytes>
+QFUPL: 200,707
OK

// Добавить как вложение (индекс 1)
AT+QSMTPATT=1,1,"RAM:test.txt"
OK

// Проверить вложения
AT+QSMTPATT?
+QSMTPATT: 1,"RAM:test.txt",200
OK

// Удалить все вложения
AT+QSMTPATT=0
OK
```

---

### 3.6 AT+QSMTPCLR — Очистка содержимого письма

Очищает всё содержимое: получателей, тему, тело и вложения (конфигурация AT+QSMTPDST, AT+QSMTPSUB, AT+QSMTPBODY, AT+QSMTPATT).

```
AT+QSMTPCLR
```

Ответ: `OK` или `+CME ERROR: <err>`.

---

### 3.7 AT+QSMTPPUT — Отправка письма

Отправляет скомпонованное письмо. Не повторять до получения финального ответа.

```
AT+QSMTPPUT=<timeout>
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<timeout>` | Максимальное время отправки: 60–65535 секунд |
| `<err>` | 0 = успех; иначе код ошибки (раздел 5) |
| `<protocol_error>` | Код ошибки протокола SMTP (раздел 6); 0 = нет ошибки/невалидный |

**Ответ:**
```
OK
+QSMTPPUT: <err>,<protocol_error>
```

**Пример:**
```
AT+QSMTPPUT=300
OK
+QSMTPPUT: 0,0    // Успешно отправлено
```

---

## 4. Полные примеры

### 4.1 Отправка без SSL

```
// Шаг 1: PDP
AT+QICSGP=1,1,"UNINET","","",1
OK
AT+QIACT=1
OK
AT+QSMTPCFG="contextid",1
OK

// Шаг 2: SMTP сервер (без SSL)
AT+QSMTPCFG="ssltype",0
OK
AT+QSMTPCFG="smtpserver","smtp.example.com",25
OK
AT+QSMTPCFG="account","sishen664551","wq664551"
OK
AT+QSMTPCFG="sender","sishen664551","sishen664551@example.com"
OK

// Шаг 3: Содержимое
AT+QSMTPDST=1,1,"quectel_test@example.com"
OK
AT+QSMTPDST=1,2,"quectel_test@test.com"
OK
AT+QSMTPSUB=0,"TEST SMTP"
OK
AT+QSMTPBODY=0,100,120
CONNECT
<Ввести 100 байт текста>
+QSMTPBODY: 100
OK

// Загрузить и прикрепить файл
AT+QFUPL="RAM:smtp1.txt",100,200,1
CONNECT
<Input 100 bytes>
+QFUPL: 100,707
OK
AT+QSMTPATT=1,1,"RAM:smtp1.txt"
OK

// Шаг 4: Отправить
AT+QSMTPPUT=300
OK
+QSMTPPUT: 0,0    // Успешно

// Шаг 5: Очистить
AT+QSMTPCLR
OK
AT+QFDEL="RAM:smtp1.txt"
OK
AT+QIDEACT=1
OK
```

### 4.2 Отправка с SSL

```
// Настроить SSL
AT+QSMTPCFG="ssltype",1
OK
AT+QSMTPCFG="sslctxid",1
OK
AT+QSSLCFG="ciphersuite",1,0xffff    // Все шифры
OK
AT+QSSLCFG="seclevel",1,0            // Без CA-сертификата
OK
AT+QSSLCFG="sslversion",1,1          // TLS 1.0
OK
AT+QSMTPCFG="smtpserver","smtp.example.com",25
OK
AT+QSMTPCFG="account","sishen664551","wq664551"
OK
AT+QSMTPCFG="sender","sishen664551","sishen664551@example.com"
OK
// Далее шаги 3-5 аналогично примеру без SSL
```

### 4.3 Отправка с STARTTLS

```
// Настроить STARTTLS
AT+QSMTPCFG="ssltype",2
OK
AT+QSMTPCFG="sslctxid",1
OK
AT+QSSLCFG="ciphersuite",1,0xffff
OK
AT+QSSLCFG="seclevel",1,0
OK
AT+QSSLCFG="sslversion",1,1
OK
AT+QSMTPCFG="smtpserver","smtp.example.com",25
OK
// Далее шаги 3-5 аналогично
```

---

## 5. Коды ошибок SMTP

| `<err>` | Описание |
|---------|----------|
| 651 | Unknown error — неизвестная ошибка |
| 652 | SMTP server busy — сервер занят |
| 653 | Failed to get IP by domain name — DNS не разрешил имя |
| 654 | Network error — ошибка сети (GPRS/TCP) |
| 655 | Unsupported authentication type — неподдерживаемый тип аутентификации |
| 656 | Connection closed by peer — соединение закрыто сервером |
| 657 | GPRS/CSD context deactivated — контекст деактивирован |
| 658 | Timeout — превышено время ожидания |
| 659 | No recipient for SMTP server — нет получателей |
| 660 | Failed to send email — ошибка отправки |
| 661 | Failed to open a file — ошибка открытия файла |
| 662 | No enough memory for attachment — недостаточно памяти |
| 663 | Failed to save attachment — ошибка сохранения вложения |
| 664 | Wrong input parameter — неверный параметр |
| 665 | SSL authentication failed — ошибка SSL аутентификации |
| 666 | Service not available, closing channel — сервис недоступен |
| 667 | Mailbox unavailable — почтовый ящик недоступен |
| 668 | Local error in processing — локальная ошибка обработки |
| 669 | Insufficient system storage — недостаточно памяти сервера |
| 670 | Syntax error, command unrecognized — синтаксическая ошибка |
| 671 | Syntax error in parameters — ошибка в параметрах |
| 672 | Command not implemented — команда не реализована |
| 673 | Bad sequence of commands — неверная последовательность |
| 674 | Command parameter not implemented — параметр не реализован |
| 675 | Domain does not accept mail — домен не принимает почту |
| 676 | Access denied — доступ запрещён |
| 677 | Authentication failed — аутентификация не прошла |
| 678 | Mailbox unavailable (action) — ящик недоступен |
| 679 | User not local — пользователь не локальный |
| 680 | Exceeded storage allocation — превышена квота |
| 681 | Mailbox name not allowed — имя ящика не разрешено |
| 682 | Transaction failed — транзакция не удалась |

---

## 6. Коды ошибок протокола SMTP (protocol_error)

Коды ошибок, возвращаемых непосредственно SMTP-сервером (RFC2821):

| `<protocol_error>` | Описание |
|--------------------|----------|
| 421 | Service not available, closing channel |
| 450 | Requested mail action not taken: mailbox unavailable |
| 451 | Requested action aborted: local error in processing |
| 452 | Requested action not taken: insufficient system storage |
| 500 | Syntax error, command unrecognized |
| 501 | Syntax error in parameters or arguments |
| 502 | Command not implemented |
| 503 | Bad sequence of commands |
| 504 | Command parameter not implemented |
| 521 | Domain does not accept mail (RFC1846) |
| 530 | Access denied |
| 535 | Authentication failed |
| 550 | Requested action not taken: mailbox unavailable |
| 551 | User not local; please try forward-path |
| 552 | Requested mail action aborted: exceeded storage allocation |
| 553 | Requested action not taken: mailbox name not allowed |
| 554 | Transaction failed |

---

## 7. Устранение неполадок

### 7.1 SMTP команды возвращают ERROR

- Проверить SIM-карту: `AT+CPIN?` должен вернуть `+CPIN: READY`

### 7.2 PDP не активируется

1. `AT+CGATT?` — прикрепить PS: `AT+CGATT=1`
2. `AT+CGREG?` — проверить регистрацию
3. `AT+QICSGP?` — проверить APN
4. Не более 3 одновременно активных PDP-контекстов

### 7.3 DNS не разрешает имя (err=653)

При `+QSMTPPUT: 653,0`:
1. Проверить правильность домена SMTP-сервера
2. `AT+QIACT?` — убедиться, что PDP активирован

### 7.4 Ошибка аутентификации (err=677, protocol_error=535)

- Проверить username/password: `AT+QSMTPCFG="account"`
- Убедиться, что SMTP-сервер поддерживает выбранный тип SSL

### 7.5 Слишком частая отправка (protocol_error=530)

- SMTP-сервер отклоняет письма из-за превышения лимита
- Увеличить интервал между отправками

### 7.6 Долгое бездействие

Если email не отправлялись более 30 минут: деактивировать PDP и активировать снова перед следующей отправкой.
