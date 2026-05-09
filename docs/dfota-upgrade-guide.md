---
type: reference
title: "Quectel EC2x/EG2x/EG9x/EM05 — DFOTA Upgrade Guide"
created: 2026-05-10
updated: 2026-05-10
status: complete
tags:
  - quectel
  - ec25
  - dfota
  - fota
  - firmware
  - at-commands
source: "quectel_ec2xeg2xeg9xem05_series_dfota_upgrade_guide_v1-4.pdf"
---

# DFOTA Upgrade Guide — EC2x/EG2x/EG9x/EM05

[[quectel-ec25-gateway]]

## Обзор

**DFOTA (Delta Firmware Over-The-Air)** — технология обновления прошивки модуля по воздуху с использованием разностного (delta) пакета. Вместо загрузки полного образа прошивки передаётся только разница между текущей и новой версиями, что значительно сокращает объём передаваемых данных.

Поддерживаемые методы загрузки delta-пакета:
- **FTP** — загрузка с FTP-сервера
- **HTTP/HTTPS** — загрузка по HTTP или HTTPS
- **Локальная файловая система** — из заранее загруженного файла в памяти модуля

Применимые модули: EC20-CE, EC21, EC25, EG21-G, EG21-GL, EG25-G, EG25-GL, EG91, EG95, EM05.

---

## AT+QFOTADL — Команда запуска DFOTA

### Синтаксис

#### Вариант 1 — Загрузка по FTP
```
AT+QFOTADL="ftp://<user>:<password>@<serverURL>:<port>/<file_path>"
```

#### Вариант 2 — Загрузка по HTTP
```
AT+QFOTADL="http://<http_server_URL>:<http_port>/<http_file_path>"
```

#### Вариант 3 — Загрузка из локальной файловой системы
```
AT+QFOTADL="/data/ufs/<filename>.zip"
AT+QFOTADL="/usrdata/ufs/<filename>.zip"
```

### Ответ на команду

```
OK
```

После `OK` модуль начинает процесс загрузки и передаёт URC (Unsolicited Result Code) о ходе выполнения.

---

## URC-последовательности (ход выполнения)

### FTP-загрузка

```
+QIND: "FOTA","FTPSTART"
+QIND: "FOTA","FTPEND",<ftp_err>
+QIND: "FOTA","START"
+QIND: "FOTA","UPDATING",<percent>
+QIND: "FOTA","UPDATING",<percent>
...
+QIND: "FOTA","END",<err>
```

- `FTPSTART` — начало FTP-сессии
- `FTPEND,<ftp_err>` — завершение FTP-загрузки (0 = успешно)
- `START` — начало процесса обновления (после перезагрузки в recovery)
- `UPDATING,<percent>` — прогресс обновления в процентах (0–100), URC приходит несколько раз
- `END,<err>` — завершение (0 = успешно, иначе код ошибки)

### HTTP-загрузка

```
+QIND: "FOTA","HTTPSTART"
+QIND: "FOTA","HTTPEND",<http_err>
+QIND: "FOTA","START"
+QIND: "FOTA","UPDATING",<percent>
...
+QIND: "FOTA","END",<err>
```

- `HTTPSTART` — начало HTTP-сессии
- `HTTPEND,<http_err>` — завершение HTTP-загрузки (0 = успешно)
- Далее — аналогично FTP

### Загрузка из локальной файловой системы

```
+QIND: "FOTA","START"
+QIND: "FOTA","UPDATING",<percent>
...
+QIND: "FOTA","END",<err>
```

- Этапы FTP/HTTP отсутствуют — файл уже на устройстве
- `START` — сразу начинается обновление

---

## Таблица кодов ошибок

### Коды ошибок обновления (`END,<err>`)

| Код | Описание |
|-----|----------|
| 0 | Успешно |
| 502 | Непредвиденная ошибка |
| 504 | Неверный файл пакета |
| 510 | Несоответствие пакета прошивке или ошибка проверки подписи |
| 511 | Недостаточно места на диске |
| 520 | Ошибка обновления прошивки (общая) |
| 521–530 | Ошибки обновления прошивки (различные этапы) |
| 540–546 | Дополнительные ошибки обновления прошивки |

### Коды ошибок FTP (`FTPEND,<ftp_err>`)

| Код | Описание |
|-----|----------|
| 0 | Успешно |
| 601 | Неизвестная ошибка FTP |

### Коды ошибок HTTP (`HTTPEND,<http_err>`)

| Код | Описание |
|-----|----------|
| 0 | Успешно |
| 701 | Неизвестная ошибка HTTP |

---

## Примеры использования

### Пример 1 — Обновление по FTP

```
AT+QFOTADL="ftp://user:password@192.168.1.100:21/update.zip"

OK

+QIND: "FOTA","FTPSTART"
+QIND: "FOTA","FTPEND",0
+QIND: "FOTA","START"
+QIND: "FOTA","UPDATING",10
+QIND: "FOTA","UPDATING",30
+QIND: "FOTA","UPDATING",60
+QIND: "FOTA","UPDATING",90
+QIND: "FOTA","UPDATING",100
+QIND: "FOTA","END",0
```

### Пример 2 — Обновление по HTTP

```
AT+QFOTADL="http://192.168.1.100:8080/firmware/update.zip"

OK

+QIND: "FOTA","HTTPSTART"
+QIND: "FOTA","HTTPEND",0
+QIND: "FOTA","START"
+QIND: "FOTA","UPDATING",10
+QIND: "FOTA","UPDATING",50
+QIND: "FOTA","UPDATING",100
+QIND: "FOTA","END",0
```

### Пример 3 — Обновление из локального файла

```
AT+QFOTADL="/data/ufs/EC25EFAR06A12M4G_01.002.01.002.zip"

OK

+QIND: "FOTA","START"
+QIND: "FOTA","UPDATING",20
+QIND: "FOTA","UPDATING",50
+QIND: "FOTA","UPDATING",80
+QIND: "FOTA","UPDATING",100
+QIND: "FOTA","END",0
```

---

## Важные замечания

1. **Не отключайте питание** во время выполнения обновления (между `START` и `END`). Прерывание процесса может привести к неработоспособности модуля.

2. **Автоматические повторные попытки**: при ошибке проверки пакета или ошибке обновления прошивки модуль автоматически повторяет попытку **до 5 раз** перед тем, как сообщить об окончательной ошибке.

3. **Перезагрузка в recovery**: после загрузки delta-пакета модуль автоматически перезагружается в режим recovery для применения обновления. В этот период модуль недоступен для AT-команд.

4. **Совместимость пакета**: delta-пакет привязан к конкретной версии прошивки. Если текущая прошивка не совпадает с исходной версией для пакета, обновление завершится ошибкой 510.

5. **Secure DFOTA**: если на модуле используется Secure DFOTA, пакет должен быть подписан Quectel. Непоподписанный или неправильно подписанный пакет вызовет ошибку 510.

6. **Путь к файлу**: для локального обновления используйте пути `/data/ufs/` или `/usrdata/ufs/`. Файл должен быть предварительно загружен на устройство через QFTP или другими средствами.

---

## Процесс обновления (схема)

```
TE → AT+QFOTADL="<url или путь>"
            ↓
        Модуль: OK
            ↓
    [FTP/HTTP] Загрузка пакета → URC: FTPSTART/FTPEND или HTTPSTART/HTTPEND
            ↓
    Проверка пакета (до 5 попыток при ошибке)
            ↓
    Перезагрузка в recovery mode
            ↓
        URC: START
            ↓
    Применение delta-пакета
            ↓
        URC: UPDATING,X%  (несколько раз)
            ↓
    Перезагрузка в нормальный режим
            ↓
        URC: END,0 (успех) или END,<err> (ошибка)
```

---

## Связанные документы

- [[secure-dfota]] — Механизм Secure DFOTA, подпись пакетов
- Quectel_QCOM_User_Guide — инструмент для отправки AT-команд через COM-порт
- Quectel_EC2x&EG2x&EG9x&EM05_Series_FILE_AT_Commands_Manual — команды работы с файловой системой (для загрузки пакета локально)
