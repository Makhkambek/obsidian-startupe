---
type: reference
title: "EC2x&EG2x&EG9x&EM05 Series FTP(S) Application Note"
created: 2026-05-10
updated: 2026-05-10
status: active
tags:
  - quectel
  - ec25
  - ftp
  - ftps
  - ssl
  - tls
  - file-transfer
  - at-commands
source: "quectel_ec2xeg2xeg9xem05_series_ftps_application_note_v1-3.pdf"
links: []
---

# EC2x&EG2x&EG9x&EM05 Series FTP(S) Application Note

**Версия:** 1.3  
**Применимые модули:** EC20, EC21, EC25, EG21-G, EG25-G, EG21-GL, EG25-GL, EG91, EG95, EM05

Данный документ описывает работу с FTP и FTPS (FTP over SSL/TLS) через AT-команды модуля Quectel. FTPS поддерживает только пассивный режим передачи данных.

---

## 1. Обзор FTP/FTPS

**FTP** (File Transfer Protocol) — протокол передачи файлов (RFC959).  
**FTPS** — FTP с поддержкой SSL/TLS:
- **Implicit FTPS** — SSL применяется сразу (порт 990)
- **Explicit FTPS (STARTTLS)** — SSL применяется после команды STARTTLS (порт 21)

**Важно:** FTPS поддерживает **только пассивный режим** (`transmode=1`).

### Порядок работы

1. Активировать PDP-контекст (`AT+QIACT`)
2. Настроить параметры FTP(S) (`AT+QFTPCFG`)
3. Подключиться к серверу (`AT+QFTPOPEN`)
4. Выполнить операции (CWD, GET, PUT, LIST и т.д.)
5. Отключиться (`AT+QFTPCLOSE`)
6. Деактивировать PDP-контекст (`AT+QIDEACT`)

---

## 2. AT-команды FTP(S)

### 2.1 AT+QFTPCFG — Конфигурация FTP(S) клиента

```
AT+QFTPCFG=<param>[,<value1>[,<value2>]]
```

**Субкоманды и параметры:**

#### "contextid" — ID PDP-контекста

```
AT+QFTPCFG="contextid",<contextID>
```

- `<contextID>`: 1–16, по умолчанию 1
- PDP-контекст должен быть активирован до открытия FTP

#### "account" — Учётные данные

```
AT+QFTPCFG="account",<username>,<password>
```

- `<username>`: строка, макс. 255 байт
- `<password>`: строка, макс. 255 байт

#### "filetype" — Тип файла

```
AT+QFTPCFG="filetype",<file_type>
```

- `<file_type>`: 0 = Binary (двоичный), 1 = ASCII

#### "transmode" — Режим передачи данных

```
AT+QFTPCFG="transmode",<transmode>
```

- `<transmode>`: 0 = Active (активный), 1 = Passive (пассивный)
- **Для FTPS только пассивный режим (1)**

#### "rsptimeout" — Таймаут ответа

```
AT+QFTPCFG="rsptimeout",<timeout>
```

- `<timeout>`: 20–180 секунд, по умолчанию 90

#### "ssltype" — Тип SSL/TLS

```
AT+QFTPCFG="ssltype",<SSL_type>
```

- `<SSL_type>`: 0 = FTP (без SSL), 1 = FTPS Implicit, 2 = FTPS Explicit (STARTTLS)

#### "sslctxid" — ID SSL-контекста

```
AT+QFTPCFG="sslctxid",<sslctxid>
```

- `<sslctxid>`: 0–5, по умолчанию 0
- Соответствует контексту, настроенному через `AT+QSSLCFG`

#### "data_address" — Адрес данных

```
AT+QFTPCFG="data_address",<data_address>[,<data_timeout>]
```

- `<data_address>`: 0 = адрес от сервера / 1 = использовать управляющее соединение / 2 = приоритет управляющего соединения
- `<data_timeout>`: 15–50 секунд, по умолчанию 25

#### "restenable" — Обработка ошибок REST

```
AT+QFTPCFG="restenable",<rest_enable>
```

- `<rest_enable>`: 0 = игнорировать ошибки REST / 1 = обрабатывать ошибки REST

---

### 2.2 AT+QFTPOPEN — Подключение к FTP(S) серверу

```
AT+QFTPOPEN=<hostname>[,<port>]
```

**Ответ:**
```
OK
+QFTPOPEN: <err>,<protocol_error>
```

- `<hostname>`: строка — доменное имя или IP сервера
- `<port>`: порт сервера (по умолчанию 21; для Implicit FTPS — 990)
- Максимальное время ответа: 125 с

**Пример:**
```
AT+QFTPOPEN="example.org",21
OK
+QFTPOPEN: 0,0      // Успешно
```

---

### 2.3 AT+QFTPCWD — Смена рабочей директории

```
AT+QFTPCWD=<path_name>
```

**Ответ:**
```
OK
+QFTPCWD: <err>,<protocol_error>
```

- `<path_name>`: строка, макс. 255 байт (корень = "/")

**Пример:**
```
AT+QFTPCWD="/"
OK
+QFTPCWD: 0,0
```

---

### 2.4 AT+QFTPPWD — Получение текущей директории

```
AT+QFTPPWD
```

**Ответ:**
```
OK
+QFTPPWD: 0,<path_name>
```

**Пример:**
```
AT+QFTPPWD
OK
+QFTPPWD: 0,"/"
```

---

### 2.5 AT+QFTPPUT — Загрузка файла на FTP(S) сервер

```
AT+QFTPPUT=<file_name>,<local_name>[,<startpos>[,<uploadlen>,<beof>]]
```

**Если `<local_name>` = "COM:"** (режим ввода данных через COM-порт):
```
Response: CONNECT
<Input file data>
<+++>
OK

+QFTPPUT: 0,<transferlen>    // Успех
+QFTPPUT: <err>,<protocol_error>  // Ошибка
```

**Если `<local_name>` не "COM:"** (загрузка из RAM/UFS/SD):
```
Response: OK
+QFTPPUT: 0,<transferlen>    // Успех
+QFTPPUT: <err>,<protocol_error>  // Ошибка
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<file_name>` | Имя файла на FTP(S) сервере, строка, макс. 255 байт |
| `<local_name>` | Локальное имя файла: "COM:" (COM-порт), "RAM:имя", "UFS:имя", "SD:имя". Макс. 60 байт |
| `<startpos>` | Начальная позиция в файле для загрузки (по умолчанию 0) |
| `<uploadlen>` | Длина данных для загрузки (только при `local_name="COM:"`) |
| `<beof>` | 0 = не последний пакет / 1 = последний пакет (только при `local_name="COM:"`) |
| `<transferlen>` | Длина успешно переданных данных, байт |

**Примечание:** Если `<uploadlen>` и `<beof>` не заданы — загружаются все данные.

**Максимальное время ответа:** определяется `<timeout>` из `AT+QFTPCFG`

**Примеры:**

```
// Загрузка через COM-порт (все данные за один раз)
AT+QFTPPUT="test.txt","COM:",0
CONNECT
<Input file data>
<+++>
OK
+QFTPPUT: 0,1000

// Загрузка через COM-порт в два пакета по 1024 байт
AT+QFTPPUT="test.txt","COM:",0,1024,0    // Первый пакет (не последний)
CONNECT
<Input file data>
OK
+QFTPPUT: 0,1024

AT+QFTPPUT="test.txt","COM:",1024,1024,1  // Последний пакет
CONNECT
<Input file data>
OK
+QFTPPUT: 0,1024

// Загрузка файла из RAM
AT+QFUPL="RAM:test1.txt",1000,300,1     // Сначала записать в RAM
CONNECT
<Input 1000 bytes data>
+QFUPL: 1000,707
OK

AT+QFLST="RAM:*"
+QFLST: "RAM:test1.txt",1000
OK

AT+QFTPPUT="test.txt","RAM:test1.txt",0   // Загрузить из RAM на FTP
OK
+QFTPPUT: 0,1000

// Загрузка из UFS
AT+QFTPPUT="test.txt","UFS:test_ufs.txt",0
OK
+QFTPPUT: 0,1000

// Загрузка из SD
AT+QFTPPUT="test.txt","SD:test_sd.txt",0
OK
+QFTPPUT: 0,1000
```

---

### 2.6 AT+QFTPGET — Скачивание файла с FTP(S) сервера

```
AT+QFTPGET=<file_name>,<local_name>[,<startpos>[,<downloadlen>]]
```

**Если `<local_name>` = "COM:":**
```
Response: CONNECT
<Output file data>
OK
+QFTPGET: 0,<transferlen>
```

**Если `<local_name>` не "COM:":**
```
Response: OK
+QFTPGET: 0,<transferlen>
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<file_name>` | Имя файла на FTP(S) сервере, макс. 255 байт |
| `<local_name>` | Локальное хранилище: "COM:" / "RAM:имя" / "UFS:имя" / "SD:имя". Макс. 60 байт. По умолчанию "COM:" |
| `<startpos>` | Начальная позиция скачивания в файле (по умолчанию 0) |
| `<downloadlen>` | Длина данных для скачивания — только при `local_name="COM:"` |
| `<transferlen>` | Фактическая длина переданных данных; если меньше `downloadlen` — весь файл передан |

**Примечания:**
- При `local_name="COM:"` и не заданных `startpos`/`downloadlen` — скачивается весь файл
- Рекомендуется сохранять в RAM/UFS/SD, затем читать через `AT+QFREAD`
- `<timeout>` из `AT+QFTPCFG` — максимальный интервал между пакетами данных

**Примеры:**

```
// Скачать весь файл через COM-порт
AT+QFTPGET="test.txt","COM:",0
CONNECT
<Output file data>
OK
+QFTPGET: 0,1000

// Скачать частями по 500 байт
AT+QFTPGET="test.txt","COM:",0,500     // Первые 500 байт
CONNECT
<Output file data>
OK
+QFTPGET: 0,500

AT+QFTPGET="test.txt","COM:",500,500   // Следующие 500 байт
CONNECT
<Output file data>
OK
+QFTPGET: 0,500

// Скачать и сохранить в RAM
AT+QFTPGET="test.txt","RAM:test2.txt",0
OK
+QFTPGET: 0,1000

AT+QFLST="RAM:*"
+QFLST: "RAM:test2.txt",1000
OK

// Скачать и сохранить в UFS (с позиции 450)
AT+QFTPGET="test_my1.txt","UFS:test1.txt",450
OK
+QFTPGET: 0,550
```

---

### 2.7 AT+QFTPSIZE — Получение размера файла на FTP(S) сервере

```
AT+QFTPSIZE=<file_name>
```

**Ответ:**
```
OK
+QFTPSIZE: 0,<file_size>     // Успех
+QFTPSIZE: <err>,<protocol_error>  // Ошибка
```

- `<file_name>`: строка, макс. 255 байт
- `<file_size>`: размер файла в байтах

---

### 2.8 AT+QFTPDEL — Удаление файла на FTP(S) сервере

```
AT+QFTPDEL=<file_name>
```

**Ответ:**
```
OK
+QFTPDEL: <err>,<protocol_error>
```

---

### 2.9 AT+QFTPMKDIR — Создание папки на FTP(S) сервере

```
AT+QFTPMKDIR=<folder_name>
```

**Ответ:**
```
OK
+QFTPMKDIR: <err>,<protocol_error>
```

- `<folder_name>`: строка, макс. 255 байт

---

### 2.10 AT+QFTPRMDIR — Удаление папки на FTP(S) сервере

```
AT+QFTPRMDIR=<folder_name>
```

**Ответ:**
```
OK
+QFTPRMDIR: <err>,<protocol_error>
```

---

### 2.11 AT+QFTPLIST — Список содержимого директории

```
AT+QFTPLIST=<dirname>[,<local_name>]
```

**Если `<local_name>` = "COM:":**
```
Response: CONNECT
<Output content data>
OK
+QFTPLIST: 0,<transfer_size>
```

**Если `<local_name>` не "COM:":**
```
Response: OK
+QFTPLIST: 0,<transfer_size>
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<dirname>` | Имя папки (макс. 255 байт); "." = текущая директория по `AT+QFTPCWD` |
| `<local_name>` | Локальное хранилище данных (макс. 60 байт); по умолчанию "COM:" |
| `<transfer_size>` | Размер переданных данных, байт |

**Пример:**
```
// Список текущей директории через COM
AT+QFTPLIST="."
CONNECT
<Output content data>
OK
+QFTPLIST: 0,1000

// Список и сохранить в RAM
AT+QFTPLIST="TESTDIR","RAM:test2.txt"
OK
+QFTPLIST: 0,1000
```

---

### 2.12 AT+QFTPNLST — Список имён файлов директории

```
AT+QFTPNLST=<dirname>[,<local_name>]
```

Аналогично `AT+QFTPLIST`, но возвращает только имена файлов (без деталей).

**Ответ:**
```
+QFTPNLST: 0,<transfer_size>
```

**Пример:**
```
AT+QFTPNLST="."
CONNECT
<Output content data>
OK
+QFTPNLST: 0,1000

AT+QFTPNLST="TESTDIR","RAM:nlst.txt"
OK
+QFTPNLST: 0,1000
```

---

### 2.13 AT+QFTPMLSD — Список файлов и директорий (стандартизированный формат)

```
AT+QFTPMLSD=<dirname>[,<local_name>]
```

Возвращает стандартизированную информацию о файлах и директориях (MLSD-формат FTP).

**Ответ:**
```
+QFTPMLSD: 0,<transfer_size>
```

---

### 2.14 AT+QFTPMDTM — Время последней модификации файла

```
AT+QFTPMDTM=<file_name>
```

**Ответ:**
```
OK
+QFTPMDTM: 0,<modify_time>     // Успех
+QFTPMDTM: <err>,<protocol_error>  // Ошибка
```

- `<modify_time>`: строка в формате "YYYYMMDDHHMMSS" или "YYYYMMDDHHMMSS.NNN"

---

### 2.15 AT+QFTPRENAME — Переименование файла или папки

```
AT+QFTPRENAME=<old_name>,<new_name>
```

**Ответ:**
```
OK
+QFTPRENAME: <err>,<protocol_error>
```

- `<old_name>`: старое имя файла/папки на сервере, макс. 255 байт
- `<new_name>`: новое имя файла/папки на сервере, макс. 255 байт

---

### 2.16 AT+QFTPLEN — Длина переданных данных

```
AT+QFTPLEN
```

**Ответ:**
```
OK
+QFTPLEN: 0,<transferlen>
```

Возвращает длину данных, переданных последней командой `AT+QFTPPUT`, `AT+QFTPGET`, `AT+QFTPNLST` или `AT+QFTPLIST`.

---

### 2.17 AT+QFTPSTAT — Статус FTP(S) сервера

```
AT+QFTPSTAT
```

**Ответ:**
```
OK
+QFTPSTAT: 0,<ftpstat>
```

**Значения `<ftpstat>`:**

| `<ftpstat>` | Описание |
|------------|----------|
| 0 | Открытие FTP(S) сервера |
| 1 | FTP(S) открыт и ожидает команд |
| 2 | Передача данных с FTP(S) сервером |
| 3 | Закрытие FTP(S) сервера |
| 4 | FTP(S) сервер закрыт |

---

### 2.18 AT+QFTPCLOSE — Отключение от FTP(S) сервера

```
AT+QFTPCLOSE
```

**Ответ:**
```
OK
+QFTPCLOSE: <err>,<protocol_error>
```

---

## 3. Полные примеры

### 3.1 Подключение к FTP-серверу

```
// Шаг 1: Настройка и активация PDP-контекста
AT+QICSGP=1,1,"UNINET","","",1    // APN = UNINET (China Unicom)
OK
AT+QIACT=1                         // Активировать PDP контекст 1
OK
AT+QIACT?
+QIACT: 1,1,1,"10.7.157.1"
OK

AT+QFTPCFG="contextid",1           // Использовать PDP контекст 1
OK

// Шаг 2: Настройка параметров
AT+QFTPCFG="account","test","test" // Логин и пароль
OK
AT+QFTPCFG="filetype",1            // ASCII-режим
OK
AT+QFTPCFG="transmode",1           // Пассивный режим
OK
AT+QFTPCFG="rsptimeout",90         // Таймаут ответа 90 с
OK

// Шаг 3: Подключение
AT+QFTPOPEN="example.org",21
OK
+QFTPOPEN: 0,0                      // Успешно подключены
```

### 3.2 Подключение к FTPS-серверу

```
// Шаг 1: Настройка PDP (аналогично FTP выше)

// Шаг 2: Базовые параметры
AT+QFTPCFG="account","test","test"
OK
AT+QFTPCFG="filetype",1
OK
AT+QFTPCFG="transmode",1            // FTPS — только пассивный
OK
AT+QFTPCFG="rsptimeout",90
OK

// Шаг 3: Настройка SSL
AT+QFTPCFG="ssltype",1              // Implicit FTPS
OK
AT+QFTPCFG="sslctxid",1            // Использовать SSL контекст 1
OK
AT+QSSLCFG="ciphersuite",1,0xffff  // Все шифронаборы
OK
AT+QSSLCFG="seclevel",1,0          // Без проверки CA-сертификата
OK
AT+QSSLCFG="sslversion",1,1        // TLS 1.0
OK

// Шаг 4: Подключение к FTPS серверу (порт 990 для Implicit)
AT+QFTPOPEN="example.org",990
OK
+QFTPOPEN: 0,0
```

### 3.3 Операции с папками

```
AT+QFTPCWD="/"       // Перейти в корневую директорию
OK
+QFTPCWD: 0,0

AT+QFTPPWD           // Узнать текущую директорию
OK
+QFTPPWD: 0,"/"

AT+QFTPMKDIR="TEST"  // Создать папку TEST
OK
+QFTPMKDIR: 0,0

AT+QFTPRENAME="TEST","TEST_NEW"   // Переименовать
OK
+QFTPRENAME: 0,0

AT+QFTPRMDIR="TEST_NEW"          // Удалить папку
OK
+QFTPRMDIR: 0,0
```

### 3.4 Операции с файлами

```
AT+QFTPCWD="/"
OK
+QFTPCWD: 0,0

AT+QFTPPWD
OK
+QFTPPWD: 0,"/"

AT+QFTPSIZE="test_my1.txt"       // Размер файла
OK
+QFTPSIZE:0, 1000

AT+QFTPRENAME="test_my1.txt","test_new.txt"   // Переименовать
OK
+QFTPRENAME: 0,0

AT+QFTPMDTM="test_new.txt"       // Время модификации
OK
+QFTPMDTM: 0,"20140708110039"

AT+QFTPDEL="test_new.txt"        // Удалить файл
OK
+QFTPDEL: 0,0
```

### 3.5 Список файлов и директорий

```
AT+QFTPCWD="/"
OK
+QFTPCWD: 0,0

AT+QFTPLIST="."                  // Список текущей директории (вывод в COM)
CONNECT
<Output content data>
OK
+QFTPLIST: 0,1000

AT+QFTPLIST=".","RAM:list.txt"   // Список и сохранить в RAM
OK
+QFTPLIST: 0,1000

AT+QFTPLIST="TEST_2","COM:"     // Список директории TEST_2
CONNECT
<Output content data>
OK
+QFTPLIST: 0,1000

AT+QFTPNLST="."                 // Только имена файлов
CONNECT
<Output content data>
OK
+QFTPNLST: 0,1000

AT+QFTPMLSD="."                 // Стандартизированный формат MLSD
CONNECT
<Output content data>
OK
+QFTPMLSD: 0,1000
```

### 3.6 Загрузка файла на FTP(S) сервер

```
AT+QFTPCWD="/"
OK
+QFTPCWD: 0,0

AT+QFTPSTAT
+QFTPSTAT: 0,1                   // FTP открыт и в ожидании

// Загрузка через COM-порт
AT+QFTPPUT="test_my1.txt","COM:",0
CONNECT
<Input file data>
<+++>
OK
+QFTPPUT: 0,1000

AT+QFTPLEN
OK
+QFTPLEN: 0,1000

AT+QFTPSIZE="test_my1.txt"
OK
+QFTPSIZE: 0,1000

// Загрузка с позиции 1000 (дозапись)
AT+QFTPPUT="test_my1.txt","COM:",1000
CONNECT
<Input file data>
<+++>
OK
+QFTPPUT: 0,500

AT+QFTPSIZE="test_my1.txt"
OK
+QFTPSIZE: 0,1500
```

### 3.7 Скачивание файла с FTP(S) сервера

```
AT+QFTPCWD="/"
OK
+QFTPCWD: 0,0

// Скачать напрямую через COM
AT+QFTPGET="test_my.txt","COM:"
CONNECT
<Output file data>
OK
+QFTPGET: 0,1000

// Скачать в RAM
AT+QFTPGET="test_my1.txt","RAM:test.txt"
OK
+QFTPGET: 0,1000

AT+QFLST="RAM:*"
+QFLST: RAM:test.txt,1000

// Скачать в UFS (с позиции 450)
AT+QFTPGET="test_my1.txt","UFS:test1.txt",450
OK
+QFTPGET: 0,550

// Скачать в SD (с позиции 450)
AT+QFTPGET="test_my1.txt","SD:test1.txt",450
OK
+QFTPGET: 0,550

AT+QFTPLEN
OK
+QFTPLEN: 0,550
```

### 3.8 Отключение от FTP(S) сервера

```
AT+QFTPCLOSE
OK
+QFTPCLOSE: 0,0

AT+QIDEACT=1          // Деактивировать PDP-контекст
OK
```

---

## 4. Обработка ошибок

### 4.1 AT-команда FTP(S) не выполняется

Если модуль возвращает ERROR — проверить:
- Вставлена ли SIM-карта (`AT+CPIN?` должна вернуть `+CPIN: READY`)

### 4.2 Ошибка активации PDP

Если `AT+QIACT` не активирует PDP — проверить:
1. Подключение к PS-домену: `AT+CGATT?` (если нет — `AT+CGATT=1`)
2. Статус PS-регистрации: `AT+CGREG?`
3. Параметры PDP-контекста: `AT+QICSGP` (проверить APN)
4. PDP-контекст не должен использоваться PPP или `AT+CGACT`
5. Не более 3 одновременных PDP-контекстов (3GPP)

### 4.3 Ошибка DNS

При `+QFTPOPEN: 604,0` — ошибка DNS-разрешения:
1. Проверить корректность доменного имени сервера
2. Проверить статус PDP: `AT+QIACT?`

### 4.4 Ошибка протокола FTP

Если `<protocol_error>` не равен 0 — это код ошибки от FTP(S)-сервера:
- `530` — не авторизован (неверный логин/пароль)
- `550` — файл недоступен (нет файла или директории)
- Подробнее — см. RFC959

---

## 5. Коды ошибок (Chapter 5)

| `<err>` | Описание |
|---------|----------|
| 0 | Операция успешна |
| 601 | Неизвестная ошибка |
| 602 | FTP(S) сервер заблокирован |
| 603 | FTP(S) сервер занят |
| 604 | Ошибка DNS-разрешения |
| 605 | Сетевая ошибка |
| 606 | Управляющее соединение закрыто |
| 607 | Соединение данных закрыто |
| 608 | Сокет закрыт удалённой стороной |
| 609 | Ошибка таймаута |
| 610 | Неверный параметр |
| 611 | Не удалось открыть файл |
| 612 | Неверная позиция в файле |
| 613 | Ошибка файла |
| 614 | Сервис недоступен, управляющее соединение закрыто |
| 615 | Не удалось открыть соединение данных |
| 616 | Соединение закрыто, передача прервана |
| 617 | Запрошенное действие с файлом не выполнено |
| 618 | Действие прервано: локальная ошибка обработки |
| 619 | Действие не выполнено: недостаточно системного хранилища |
| 620 | Синтаксическая ошибка, команда не распознана |
| 621 | Синтаксическая ошибка в параметрах |
| 622 | Команда не реализована |
| 623 | Неверная последовательность команд |
| 624 | Параметр команды не реализован |
| 625 | Не авторизован |
| 626 | Необходим аккаунт для хранения файлов |
| 627 | Запрошенное действие не выполнено |
| 628 | Действие прервано: неизвестный тип страницы |
| 629 | Запрошенное действие с файлом прервано |
| 630 | Неверное имя файла |
| 631 | Ошибка SSL-аутентификации |

---

## 6. Коды ошибок протокола FTP(S) (Chapter 6)

Соответствуют стандарту RFC959:

| `<protocol_error>` | Значение |
|-------------------|---------|
| 421 | Сервис недоступен, закрытие управляющего соединения |
| 425 | Не удалось открыть соединение данных |
| 426 | Соединение закрыто, передача прервана |
| 450 | Запрошенное действие с файлом не выполнено |
| 451 | Действие прервано: локальная ошибка |
| 452 | Действие не выполнено: недостаточно системного хранилища |
| 500 | Синтаксическая ошибка, команда не распознана |
| 501 | Синтаксическая ошибка в параметрах |
| 502 | Команда не реализована |
| 503 | Неверная последовательность команд |
| 504 | Параметр команды не реализован |
| 530 | Не авторизован |
| 532 | Необходим аккаунт для хранения файлов |
| 550 | Действие не выполнено: файл недоступен |
| 551 | Действие прервано: неизвестный тип страницы |
| 552 | Действие прервано: превышено выделенное хранилище |
| 553 | Действие не выполнено: имя файла не разрешено |

---

## 7. Сокращения

| Аббревиатура | Расшифровка |
|-------------|-------------|
| ACK | Acknowledgement |
| APN | Access Point Name |
| ASCII | American Standard Code for Information Interchange |
| DNS | Domain Name Server |
| FTP | File Transfer Protocol |
| FTPS | FTP over SSL |
| PDP | Packet Data Protocol |
| PPP | Point-to-Point Protocol |
| PS | Packet Switching |
| QoS | Quality of Service |
| SSL | Secure Sockets Layer |
| TLS | Transport Layer Security |
