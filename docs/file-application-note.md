---
type: research
title: Quectel EC2x&EG2x&EG9x&EM05 Series FILE Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, file, filesystem, ufs, ram, efs, at-commands]
source: quectel_ec2xeg2xeg9xem05_series_file_application_note_v1-3.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Quectel EC2x/EG2x/EG9x/EM05 — FILE Application Note

Версия документа: v1.3, дата: 2026-03-27. Применимые модули: EC20-CE, EC21, EC25, EG21-G, EG25-G, EG21-GL, EG25-GL, EG91, EG95, EM05.

Модуль поддерживает файловую систему для хранения сертификатов, конфигурационных файлов и других данных. SD-карта не поддерживается на модулях EG9x.

---

## Типы хранилищ

| Хранилище | Префикс | Описание |
|---|---|---|
| UFS (User File Storage) | `"<filename>"` или `"UFS:<filename>"` | Flash-память модуля. Сохраняется при перезагрузке. |
| RAM | `"RAM:<filename>"` | Оперативная память. Данные теряются при выключении питания. |
| SD-карта | `"SD:<filename>"` | Карта памяти (не поддерживается на EG9x). |
| EFS (Encrypted File Storage) | `"EFS:<filename>"` | Зашифрованное хранилище. |

---

## Общий порядок работы

### Загрузка файла (upload — хост → модуль):
```
AT+QFUPL=<filename>,<file_size>[,<timeout>[,<ackmode>]]
CONNECT
<бинарные данные>
+QFUPL: <upload_size>,<checksum>
OK
```

### Скачивание файла (download — модуль → хост):
```
AT+QFDWL=<filename>
CONNECT
<бинарные данные>
+QFDWL: <download_size>,<checksum>
OK
```

### Работа с файлом через filehandle:
```
AT+QFOPEN   → открыть файл, получить filehandle
AT+QFWRITE  → записать данные
AT+QFSEEK   → переместить указатель
AT+QFREAD   → прочитать данные
AT+QFCLOSE  → закрыть файл
```

---

## AT+QFLDS — Получить информацию о свободном месте

```
AT+QFLDS[=<storage>]
```

| `<storage>` | Описание |
|---|---|
| "UFS" (по умолчанию) | Flash-хранилище |
| "RAM" | Оперативная память |
| "SD" | SD-карта |
| "EFS" | Зашифрованное хранилище |

**Ответ:**
```
+QFLDS: <freesize>,<totalsize>
OK
```

**Пример:**
```
AT+QFLDS="RAM"
+QFLDS: 2606080,2621440
OK
```

---

## AT+QFLST — Список файлов

```
AT+QFLST[=<name_pattern>]
```

- `<name_pattern>`: шаблон имени файла, поддерживаются wildcards `*` (любая последовательность) и `?` (один символ).
- Без параметра — список всех файлов в UFS.

**Ответ:**
```
+QFLST: "<filename>",<file_size>
[+QFLST: ...]
OK
```

**Примеры:**
```
AT+QFLST
AT+QFLST="*.pem"          // все .pem файлы в UFS
AT+QFLST="RAM:*"          // все файлы в RAM
AT+QFLST="SD:cert*"       // файлы с именем начинающимся на cert в SD
```

---

## AT+QFDEL — Удалить файл

Поддерживает удаление по шаблону (batch delete).

```
AT+QFDEL=<filename>
```

**Примеры:**
```
AT+QFDEL="test.txt"       // удалить конкретный файл из UFS
AT+QFDEL="RAM:*"          // удалить все файлы из RAM
AT+QFDEL="*.pem"          // удалить все .pem файлы из UFS
```

---

## AT+QFUPL — Загрузить файл (хост → модуль)

```
AT+QFUPL=<filename>,<file_size>[,<timeout>[,<ackmode>]]
```

| Параметр | Описание |
|---|---|
| `<filename>` | Путь к файлу (с префиксом хранилища) |
| `<file_size>` | Размер файла в байтах |
| `<timeout>` | Таймаут ввода данных: 1–65535 с. По умолчанию: 5 |
| `<ackmode>` | 0 = без ACK (по умолчанию); 1 = ACK mode |

**Ответ:**
```
CONNECT
<введите бинарные данные размером file_size байт>
+QFUPL: <upload_size>,<checksum>
OK
```

- `<upload_size>`: фактический размер загруженных данных
- `<checksum>`: 16-битный XOR контрольной суммы

**ACK mode**: при `ackmode=1` модуль отправляет `A` после каждых 1024 байт. Используется для надёжной передачи больших файлов без аппаратного контроля потока.

**Примеры:**

Non-ACK mode:
```
AT+QFUPL="test1.txt",10
CONNECT
<Input file bin data>
+QFUPL: 10,3938
OK

AT+QFUPL="RAM:test1.txt",10
CONNECT
<Input file bin data>
+QFUPL: 10,6466
OK
```

ACK mode:
```
AT+QFUPL="RAM:test.txt",3000,5,1
CONNECT
<input file bin data of 1024bytes>
A
<input file bin data of 1024bytes>
A
<input the rest file bin data>
+QFUPL: 3000,B34A
OK
```

---

## AT+QFDWL — Скачать файл (модуль → хост)

```
AT+QFDWL=<filename>
```

**Ответ:**
```
CONNECT
<Output Data>
+QFDWL: <download_size>,<checksum>
OK
```

**Пример:**
```
AT+QFDWL="RAM:test.txt"
CONNECT
<Output Data>
+QFDWL: 10,613e
OK
```

---

## AT+QFOPEN — Открыть файл

Открывает файл и возвращает filehandle для дальнейших операций.

```
AT+QFOPEN=<filename>,<mode>
```

| Параметр | Описание |
|---|---|
| `<filename>` | Имя файла. Максимум 80 символов. С префиксом: "RAM:<name>", "SD:<name>", "EFS:<name>" |
| `<mode>` | Режим открытия |

| `<mode>` | Поведение |
|---|---|
| 0 | Если файл не существует — создать. Если существует — открыть. Чтение и запись. |
| 1 | Если файл не существует — создать. Если существует — перезаписать (очистить). Чтение и запись. |
| 2 | Если файл существует — открыть только для чтения. Иначе — ошибка. |

**Ответ:**
```
+QFOPEN: <filehandle>
OK
```

- `<filehandle>`: 4-байтное целое число — дескриптор файла.

**Пример:**
```
AT+QFOPEN="1.txt",0
+QFOPEN: 0
OK
```

---

## AT+QFREAD — Прочитать данные из файла

Читает данные начиная с текущей позиции указателя файла.

```
AT+QFREAD=<filehandle>[,<length>]
```

| Параметр | Описание |
|---|---|
| `<filehandle>` | Дескриптор файла |
| `<length>` | Количество байт для чтения. По умолчанию: весь файл |

**Ответ:**
```
CONNECT <read_length>
<data>
OK
```

При ошибке:
```
+CME ERROR: <err>
```

---

## AT+QFWRITE — Записать данные в файл

Записывает данные начиная с текущей позиции указателя.

```
AT+QFWRITE=<filehandle>[,<length>[,<timeout>]]
```

| Параметр | Описание |
|---|---|
| `<filehandle>` | Дескриптор файла |
| `<length>` | Количество байт для записи. По умолчанию: 10 КБ. Максимум определяется AT+QFUPL (freesize) |
| `<timeout>` | Таймаут ввода данных через USB/UART. По умолчанию: 5 с |

**Ответ:**
```
CONNECT
<введите данные>
+QFWRITE: <written_length>,<total_length>
OK
```

- `<written_length>`: фактически записано байт
- `<total_length>`: общий размер файла

---

## AT+QFSEEK — Переместить указатель файла

```
AT+QFSEEK=<filehandle>,<offset>[,<position>]
```

| Параметр | Описание |
|---|---|
| `<filehandle>` | Дескриптор файла |
| `<offset>` | Количество байт смещения |
| `<position>` | Точка отсчёта |

| `<position>` | Значение |
|---|---|
| 0 | От начала файла |
| 1 | От текущей позиции указателя |
| 2 | От конца файла (указатель перемещается вперёд) |

**Примечания:**
- Если position=0 и offset превышает размер файла → ERROR
- Если position=1 и offset+текущая позиция превышает размер → ERROR
- Если position=2, указатель перемещается вперёд от конца файла

---

## AT+QFPOSITION — Получить текущую позицию указателя

```
AT+QFPOSITION=<filehandle>
```

**Ответ:**
```
+QFPOSITION: <offset>
OK
```

- `<offset>`: смещение в байтах от начала файла

---

## AT+QFTUCAT — Усечь файл от текущей позиции

Удаляет данные от текущей позиции указателя до конца файла.

```
AT+QFTUCAT=<filehandle>
```

---

## AT+QFCLOSE — Закрыть файл

Закрывает файл и освобождает filehandle. После закрытия filehandle нельзя использовать без повторного открытия.

```
AT+QFCLOSE=<filehandle>
```

---

## AT+QFMOV — Переместить/скопировать файл

Перемещает или копирует файл между хранилищами. Поддерживается только: UFS/SD → RAM (не RAM → UFS/SD).

```
AT+QFMOV=<srcfilename>,<destfilename>,<copy>,<overwrite>
```

| Параметр | Описание |
|---|---|
| `<srcfilename>` | Исходный файл. Макс. 80 байт. Формат: "filename" (UFS) или "SD:filename" (SD) |
| `<destfilename>` | Целевой файл. Формат: "RAM:filename" |
| `<copy>` | 0 = вырезать (удалить источник); 1 = копировать (оставить источник) |
| `<overwrite>` | 0 = не перезаписывать, если существует; 1 = перезаписать |

**Пример:**
```
AT+QFMOV="1.txt","RAM:2.txt",1,1    // копировать 1.txt из UFS в RAM как 2.txt
OK
```

---

## AT+QFFLUSH — Принудительно сохранить буфер в файл

Сбрасывает содержимое буфера записи на диск.

```
AT+QFFLUSH=<filehandle>
```

**Пример:**
```
AT+QFOPEN="1.txt",0
+QFOPEN: 4
OK
AT+QFFLUSH=4
OK
AT+QFCLOSE=4
OK
```

---

## AT+QUSBWAITTIME — Установить время ожидания USB

Задаёт время ожидания данных от USB-порта.

```
AT+QUSBWAITTIME=[<waittimes>]
AT+QUSBWAITTIME          // запрос текущего значения
```

| Параметр | Описание |
|---|---|
| `<waittimes>` | Время ожидания: 4–100 мс. По умолчанию: 10 мс |

**Пример:**
```
AT+QUSBWAITTIME
+QUSBWAITTIME: 10
OK
AT+QUSBWAITTIME=6
OK
AT+QUSBWAITTIME=2
ERROR       // вне диапазона 4-100
```

---

## AT+QFCWD — Установить текущую рабочую директорию

Работает только в UFS. RAM, SD, EFS не поддерживаются.

```
AT+QFCWD=<DIR name>
```

**Пример:**
```
AT+QFCWD="certs"      // перейти в папку certs
OK
```

---

## AT+QFMKD — Создать папку или директорию

Работает только в UFS. Ошибка +CME ERROR: 405 если директория уже существует.

```
AT+QFMKD=<DIR name>
```

**Пример:**
```
AT+QFMKD="EG91"
OK
AT+QFLST
+QFLST: "EG91",160
OK
```

---

## AT+QFPWD — Отобразить путь текущей директории

Работает только в UFS.

```
AT+QFPWD=<DIR name>
```

**Ответ:**
```
+QFPWD: "<DIR path>"
OK
```

**Пример:**
```
AT+QFMKD="EG91"
OK
AT+QFCWD="EG91"
OK
AT+QFPWD="UFS"
+QFPWD: "UFS: \EG91"
OK

AT+QFMKD="EG92"         // создать EG92 внутри EG91
OK
AT+QFCWD="EG92"
OK
AT+QFPWD="UFS"
+QFPWD: "UFS: \EG91\EG92"
OK
```

---

## Коды ошибок файловой системы

Ошибки возвращаются в виде `+CME ERROR: <err>`.

| `<err>` | Значение |
|---|---|
| 400 | Invalid input value |
| 401 | Larger than the size of the file |
| 402 | Read zero byte |
| 403 | Drive full |
| 404 | Not supported |
| 405 | File not found (или директория уже существует для QFMKD) |
| 406 | Invalid file name |
| 407 | File already exists |
| 409 | Fail to write the file |
| 410 | Fail to open the file |
| 411 | Fail to read the file |
| 413 | Reached max number of files allowed to be opened |
| 414 | The file is read-only |
| 416 | Invalid file descriptor |
| 417 | Fail to list the file |
| 418 | Fail to delete the file |
| 419 | Fail to get disk info |
| 420 | No space |
| 421 | Time out |
| 423 | File too large |
| 425 | Invalid parameter |
| 426 | File already opened |

---

## Примеры

### Пример 1: Upload и Download файла

```
// Загрузить файл в UFS
AT+QFUPL="test1.txt",10
CONNECT
<Input file bin data>
+QFUPL: 10,3938
OK

// Загрузить файл в RAM
AT+QFUPL="RAM:test1.txt",10
CONNECT
<Input file bin data>
+QFUPL: 10,6466
OK

// Скачать файл из RAM
AT+QFDWL="RAM:test.txt"
CONNECT
<Output Data>
+QFDWL: 10,613e
OK
```

### Пример 2: Запись и чтение файла UFS

```
// Открыть файл
AT+QFOPEN="test",0
+QFOPEN: 0
OK

// Записать 10 байт
AT+QFWRITE=0,10
CONNECT
<Write Data>
+QFWRITE: 10,10
OK

// Перейти в начало
AT+QFSEEK=0,0,0
OK

// Прочитать 10 байт
AT+QFREAD=0,10
CONNECT 10
<Read Data>
OK

// Закрыть
AT+QFCLOSE=0
OK
```

### Пример 3: Запись и чтение файла RAM

```
// Проверить место
AT+QFLDS="RAM"
+QFLDS: 2606080,2621440
OK

// Открыть файл в RAM
AT+QFOPEN="RAM:1",0
+QFOPEN: 3000
OK

// Записать
AT+QFWRITE=3000,10
CONNECT
<Write Data>
+QFWRITE: 10,10
OK

// Перейти в начало
AT+QFSEEK=3000,0,0
OK

// Прочитать
AT+QFREAD=3000,10
CONNECT
<Read Data>
OK

// Закрыть
AT+QFCLOSE=3000
OK
```

### Пример 4: Запись и чтение файла EFS

```
AT+QFOPEN="EFS:TEST",0
+QFOPEN: 3
OK
AT+QFWRITE=3,9
CONNECT
<Write Data>
+QFWRITE: 9,9
OK
AT+QFSEEK=3,0,0
OK
AT+QFREAD=3,9
CONNECT 9
<Read Data>
OK
AT+QFCLOSE=3
OK
```

### Пример 5: Работа с директориями

```
AT+QFMKD="EG91"             // создать директорию
OK
AT+QFCWD="EG91"              // перейти в неё
OK
AT+QFPWD="UFS"               // проверить путь
+QFPWD: "UFS: \EG91"
OK

AT+QFMKD="EG92"              // создать поддиректорию
OK
AT+QFCWD="EG92"
OK
AT+QFPWD="UFS"
+QFPWD: "UFS: \EG91\EG92"
OK
```

### Пример 6: Загрузка SSL-сертификата

```
// Типичный workflow для загрузки CA-сертификата (используется с MQTT/SSL)
AT+QFUPL="cacert.pem",1234,60
CONNECT
<содержимое PEM-файла>
+QFUPL: 1234,A1B2
OK

// Проверить что файл появился
AT+QFLST="cacert.pem"
+QFLST: "cacert.pem",1234
OK
```

---

## Сводная таблица команд

| Команда | Назначение |
|---|---|
| `AT+QFLDS` | Информация о свободном месте в хранилище |
| `AT+QFLST` | Список файлов (поддерживает wildcards) |
| `AT+QFDEL` | Удалить файл (поддерживает wildcards) |
| `AT+QFUPL` | Загрузить файл с хоста в модуль (upload) |
| `AT+QFDWL` | Скачать файл из модуля на хост (download) |
| `AT+QFOPEN` | Открыть файл, получить filehandle |
| `AT+QFREAD` | Прочитать данные из файла |
| `AT+QFWRITE` | Записать данные в файл |
| `AT+QFSEEK` | Переместить указатель файла |
| `AT+QFPOSITION` | Получить текущую позицию указателя |
| `AT+QFTUCAT` | Усечь файл от текущей позиции до конца |
| `AT+QFCLOSE` | Закрыть файл |
| `AT+QFMOV` | Переместить/скопировать файл (UFS/SD → RAM) |
| `AT+QFFLUSH` | Принудительно сохранить буфер на диск |
| `AT+QUSBWAITTIME` | Установить время ожидания USB (4–100 мс) |
| `AT+QFCWD` | Установить текущую рабочую директорию (только UFS) |
| `AT+QFMKD` | Создать директорию (только UFS) |
| `AT+QFPWD` | Показать путь текущей директории (только UFS) |
