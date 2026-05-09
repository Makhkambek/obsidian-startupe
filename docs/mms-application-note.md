---
type: research
title: EC2x&EG9x&EG2x-G&EM05 Series MMS Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, mms, multimedia, messaging, at-commands]
source: quectel_ec2xeg9xeg2x-gem05_series_mms_application_note_v1-2.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG9x&EG2x-G&EM05 Series MMS Application Note

Версия 1.2, дата: 2025-02-18. Документ описывает AT-команды для отправки MMS-сообщений (изображения, аудио, текст и др.).

## 1. Применимые модули

| Семейство | Модули |
|-----------|--------|
| EC2x | EC20-CE, EC21 Series, EC25 Series |
| EG2x | EG21-G, EG25-G |
| EG9x | EG91 Series, EG95 Series |
| — | EM05 Series |

---

## 2. Процесс отправки MMS

### Шаг 1: Настройка и активация PDP-контекста

```
AT+QICSGP=1,1,"UNIWAP","","",1    // Настроить APN
AT+QIACT=1                         // Активировать PDP контекст 1
AT+QIACT?                          // Проверить активацию
AT+QMMSCFG="contextid",1           // Указать PDP контекст для MMS
```

### Шаг 2: Настройка URL и прокси MMSC

```
AT+QMMSCFG="mmsc","<URL>"                      // URL MMSC-сервера
AT+QMMSCFG="proxy","<gateway>","<port>"        // Прокси (если нужен)
AT+QMMSCFG="sendparam",<valid>,<pri>,<sendrep>,<readrep>,<visible>,<class>
```

### Шаг 3: Редактирование MMS-сообщения

```
AT+QMMSEDIT=1,1,"<TO адрес>"       // Добавить получателя
AT+QMMSEDIT=2,1,"<CC адрес>"       // Добавить CC
AT+QMMSEDIT=3,1,"<BCC адрес>"      // Добавить BCC
AT+QMMSEDIT=4,1,"<заголовок>"      // Установить заголовок
AT+QMMSEDIT=5,1,"<файл>"           // Добавить вложение
```

### Шаг 4: Отправка MMS

```
AT+QMMSEND=<timeout>
// Ответ: +QMMSEND: <err>,<httprsp>[,<mmsrsp>]
```

### Шаг 5: Очистка после отправки

```
AT+QMMSEDIT=0                       // Очистить содержимое MMS
AT+QFDEL="RAM:filename"             // Удалить файлы-вложения
```

---

## 3. AT-команды MMS

### 3.1 AT+QMMSCFG — Настройка параметров MMS

Команда для настройки PDP-контекста, MMSC, прокси, символьного набора и параметров отправки.

```
AT+QMMSCFG=<param>[,<value>]
```

**Если значение опущено — возвращается текущая настройка.**

#### Параметры конфигурации:

**`"contextid"` — PDP контекст:**
```
AT+QMMSCFG="contextid"[,<contextID>]
```
- `<contextID>`: 1–16, по умолчанию 1

**`"mmsc"` — URL MMSC-сервера:**
```
AT+QMMSCFG="mmsc"[,<URL>]
```
- `<URL>`: строка, максимум 100 байт

**`"proxy"` — Прокси MMSC:**
```
AT+QMMSCFG="proxy"[,<gateway>,<port>]
```
- `<gateway>`: IP-адрес прокси, максимум 50 байт
- `<port>`: порт прокси, диапазон 1–65535, по умолчанию 80

**`"character"` — Символьный набор:**
```
AT+QMMSCFG="character"[,<charset>]
```

| `<charset>` | Описание |
|-------------|----------|
| "ASCII" | US-ASCII |
| "UTF8" | UTF-8 |
| "UCS2" | ISO-10646-UCS-2 (big-endian) |
| "GBK" | GBK |

**`"sendparam"` — Параметры отправки:**
```
AT+QMMSCFG="sendparam"[,<valid>,<pri>,<sendrep>,<readrep>,<visible>,<class>]
```

| Параметр | Значения |
|----------|----------|
| `<valid>` | Срок действия: 0=1 час, 1=12 часов, 2=24 часа, 3=2 дня, 4=1 неделя, 5=Maximum, **6**=по сети |
| `<pri>` | Приоритет: 0=Low, 1=Normal, **2**=High, 3=по сети |
| `<sendrep>` | Отчёт о доставке: **0**=нет, 1=да |
| `<readrep>` | Отчёт о прочтении: **0**=нет, 1=да |
| `<visible>` | Видимость адреса: 0=скрыть, 1=показать, **2**=по сети |
| `<class>` | Класс: 0=Personal, 1=Advertisement, 2=Informational, 3=Automatical, **4**=по сети |

**`"supportfield"` — X-UP-Calling-ID заголовок:**
```
AT+QMMSCFG="supportfield"[,<mode>]
```
- 0 = Не добавлять заголовок
- 1 = Добавить заголовок

**`"connecttimeout"` — Тайм-аут TCP handshake:**
```
AT+QMMSCFG="connecttimeout"[,<connect_timeout>]
```
- Диапазон: 1–125 секунд, по умолчанию 125

**Характеристики:** вступает в силу немедленно; конфигурация **не сохраняется**.

---

### 3.2 AT+QMMSEDIT — Редактирование MMS-сообщения

Добавляет/удаляет получателей, заголовок и вложения.

```
AT+QMMSEDIT=<function>[,<function_configure>[,<optstring>]]
```

**Параметр `<function>`:**

| Значение | Действие |
|----------|----------|
| 0 | Удалить всё содержимое MMS |
| 1 | Адрес TO (получатель) |
| 2 | Адрес CC (копия) |
| 3 | Адрес BCC (скрытая копия) |
| 4 | Заголовок MMS |
| 5 | Вложение (файл) |

**Параметр `<function_configure>`:**
- `0` = Удалить настройки для данного function
- `1` = Установить настройки для данного function

**Параметр `<optstring>`:**
- Для function=1,2,3: адрес получателя. Максимум 6 получателей, максимальная длина адреса 50 байт
- Для function=4: заголовок. Максимальная длина 200 байт
- Для function=5: имя файла вложения. Префикс "RAM:", "UFS" или "SD" указывает источник. Максимум **12 вложений**, максимальная длина имени 80 байт. **Рекомендуется использовать RAM-файлы.**

**Примеры:**

```
// Добавить получателя (телефон)
AT+QMMSEDIT=1,1,"13856122546"
OK

// Добавить получателя (email)
AT+QMMSEDIT=1,1,"recipient@example.com"
OK

// Запросить список получателей
AT+QMMSEDIT=1
+QMMSEDIT: 1,"13856122546"
+QMMSEDIT: 1,"recipient@example.com"
OK

// Удалить получателей
AT+QMMSEDIT=1,0
OK

// Добавить CC
AT+QMMSEDIT=2,1,"copy@example.com"
OK

// Добавить BCC
AT+QMMSEDIT=3,1,"secret@example.com"
OK

// Установить заголовок (ASCII)
AT+QMMSCFG="character","ASCII"
OK
AT+QMMSEDIT=4,1,"test EM05 mms"
OK

// Добавить текстовое вложение из RAM
AT+QMMSCFG="character","ASCII"
OK
AT+QMMSEDIT=5,1,"RAM:test_mms.txt"
OK

// Добавить изображение из RAM (charset не нужен для бинарных файлов)
AT+QMMSEDIT=5,1,"RAM:test_pic.jpg"
OK

// Удалить все вложения
AT+QMMSEDIT=5,0
OK

// Очистить всё содержимое MMS
AT+QMMSEDIT=0
OK
```

---

### 3.3 AT+QMMSEND — Отправка MMS

Отправляет скомпонованное MMS-сообщение. Не повторять команду до получения финального ответа.

```
AT+QMMSEND=<timeout>
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<timeout>` | Максимальное время отправки, 1–65535 секунд |
| `<err>` | 0 = успех; иначе код ошибки (см. раздел 5) |
| `<httprsp>` | HTTP-код ответа MMSC (200=OK); только для справки |
| `<mmsrsp>` | Строка ответа MMSC при ошибке; только для справки |

**Ответ:**
```
OK
+QMMSEND: <err>,<httprsp>[,<mmsrsp>]
```

**Пример:**
```
AT+QMMSEND=100
OK
+QMMSEND: 0,200     // Успешно отправлено
```

При ошибке: деактивировать PDP через `AT+QIDEACT`, активировать повторно `AT+QIACT`, отправить снова.

---

## 4. Полный пример отправки MMS (China Unicom)

```
// Шаг 1: Настроить PDP
AT+QICSGP=1,1,"UNIWAP","","",1
OK
AT+QIACT=1
OK
AT+QIACT?
+QIACT: 1,1,1,"10.7.157.1"
OK
AT+QMMSCFG="contextid",1
OK

// Шаг 2: Настроить MMSC
AT+QMMSCFG="mmsc","mmsc.example.com"
OK
AT+QMMSCFG="proxy","10.0.0.172",80
OK

// Шаг 3: Параметры отправки
AT+QMMSCFG="sendparam",6,2,0,0,2,4
OK

// Шаг 4: Составить MMS
AT+QMMSEDIT=1,1,"13856122546"     // Получатель
OK
AT+QMMSEDIT=2,1,"copy@example.com" // CC
OK
AT+QMMSEDIT=3,1,"secret@example.com" // BCC
OK

// Установить заголовок
AT+QMMSCFG="character","ASCII"
OK
AT+QMMSEDIT=4,1,"test EM05 mms"
OK

// Загрузить и прикрепить текстовый файл
AT+QFUPL="RAM:test_ram.txt",100,300,1
CONNECT
<Input 100 bytes>
+QFUPL: 100,0
OK
AT+QMMSCFG="character","ASCII"
OK
AT+QMMSEDIT=5,1,"RAM:test_ram.txt"
OK

// Загрузить и прикрепить изображение
AT+QFUPL="RAM:test_pic.jpg",200,300,1
CONNECT
<Input 200 bytes>
+QFUPL: 200,0
OK
AT+QMMSEDIT=5,1,"RAM:test_pic.jpg"
OK

// Шаг 5: Отправить MMS
AT+QMMSEND=100
OK
+QMMSEND: 0,200    // Успешно

// Шаг 6: Очистить
AT+QMMSEDIT=0
OK
AT+QFDEL="RAM:test_ram.txt"
OK
AT+QFDEL="RAM:test_pic.jpg"
OK
```

---

## 5. Коды ошибок MMS

| `<err>` | Описание |
|---------|----------|
| 751 | Unknown error — неизвестная ошибка |
| 752 | URL length error — ошибка длины URL |
| 753 | URL error — ошибка URL |
| 754 | Invalid proxy type — неверный тип прокси |
| 755 | Proxy address error — ошибка адреса прокси |
| 756 | Invalid parameter — неверный параметр |
| 757 | Recipient address full — список получателей заполнен |
| 758 | CC recipient address full — список CC заполнен |
| 759 | BCC recipient address full — список BCC заполнен |
| 760 | Attachments full — максимум вложений достигнут |
| 761 | File error — ошибка файла |
| 762 | No recipient — нет получателей |
| 763 | File not found — файл не найден |
| 764 | MMS busy — MMS занят |
| 765 | Server response failed — нет ответа от сервера |
| 766 | Error response of HTTP(S) post — HTTP-ошибка |
| 767 | Invalid report of HTTP(S) post — неверный HTTP-ответ |
| 768 | PDP activation failed — не удалось активировать PDP |
| 769 | PDP deactivated — PDP деактивирован |
| 770 | Socket creation failed — ошибка создания сокета |
| 771 | Socket connection failed — ошибка подключения |
| 772 | Socket read failed — ошибка чтения сокета |
| 773 | Socket write failed — ошибка записи сокета |
| 774 | Socket closed — сокет закрыт |
| 775 | Timeout — превышено время ожидания |
| 776 | Encode data error — ошибка кодирования данных |
| 777 | HTTP(S) decode data error — ошибка декодирования HTTP |

---

## 6. HTTP коды ответа MMSC

| `<httprsp>` | Описание |
|-------------|----------|
| 200 | OK — успешно |
| 400 | Bad request — неверный запрос |
| 403 | Forbidden — доступ запрещён |
| 404 | Not found — не найдено |
| 409 | Conflict — конфликт |
| 411 | Length required — требуется длина |
| 500 | Internal server error — внутренняя ошибка сервера |
| 502 | Bad gateway — ошибка шлюза |

---

## 7. Устранение неполадок

### 7.1 AT-команды возвращают ERROR

- Проверить, вставлена ли SIM-карта
- Выполнить `AT+CPIN?` — должен вернуть `+CPIN: READY`

### 7.2 PDP не активируется

1. `AT+CGATT?` — убедиться, что PS-домен прикреплён; если нет: `AT+CGATT=1`
2. `AT+CGREG?` — проверить регистрацию PS
3. `AT+QICSGP?` — проверить APN
4. Убедиться, что PDP не используется PPP и не активирован через `AT+CGACT`
5. Модуль поддерживает максимум **3 одновременно активированных PDP-контекста**

### 7.3 MMS отправлен с ошибкой (err≠0)

1. Повторить отправку `AT+QMMSEND=<timeout>`
2. Если не помогло: `AT+QIDEACT=1` → `AT+QIACT=1` → повторить отправку
