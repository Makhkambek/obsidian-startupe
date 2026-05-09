---
type: research
title: EC2x&EG2x&EG9x&EM05 Series AT Commands Manual V2.2
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, at-commands, manual, reference]
source: quectel_ec2xeg2xeg9xem05_series_at_commands_manual_v2-2.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG2x&EG9x&EM05 Series AT Commands Manual V2.2

Полное справочное руководство по AT-командам для модулей Quectel EC2x, EG2x, EG9x, EM05 (включая EC25, EC21, EC20, EG25-G, EG21-G и др.).

---

## Содержание

1. [[#Глава 1 Общая информация]]
2. [[#Глава 2 Основные AT-команды (V.25ter)]]
3. [[#Глава 3 Команды управления модулем]]
4. [[#Глава 4 Серийный интерфейс и управление потоком]]
5. [[#Глава 5 Команды телефонии]]
6. [[#Глава 6 Команды SIM-карты]]
7. [[#Глава 7 Команды телефонной книги]]
8. [[#Глава 8 Команды SMS]]
9. [[#Глава 9 Команды пакетной передачи данных (GPRS/LTE)]]
10. [[#Глава 10 Команды сетевых служб]]
11. [[#Глава 11 Дополнительные сервисы (Supplementary Services)]]
12. [[#Глава 12 Аудио команды]]
13. [[#Глава 13 Команды аппаратного обеспечения]]
14. [[#Глава 14 Приложения]]

---

## Глава 1. Общая информация

### 1.1 Обзор AT-команд

AT-команды используются для управления модулем через последовательный интерфейс (UART). Каждая команда начинается с префикса `AT`.

### 1.2 Форматы команд

| Тип | Синтаксис | Описание |
|-----|-----------|----------|
| Test Command | `AT+CMD=?` | Запрос допустимых диапазонов параметров |
| Read Command | `AT+CMD?` | Чтение текущего значения |
| Write Command | `AT+CMD=<p1>[,<p2>...]` | Запись параметров |
| Execution Command | `AT+CMD` | Выполнение действия |

### 1.3 Коды результата

| Код | Значение |
|-----|----------|
| `OK` | Команда выполнена успешно |
| `ERROR` | Команда завершилась ошибкой |
| `+CME ERROR: <err>` | Ошибка оборудования или сети |
| `+CMS ERROR: <err>` | Ошибка SMS-сервиса |
| `CONNECT` | Установлено соединение |
| `NO CARRIER` | Соединение разорвано |
| `RING` | Входящий звонок |
| `NO DIALTONE` | Нет тонового набора |
| `BUSY` | Занято |
| `NO ANSWER` | Нет ответа |

### 1.4 URC (Unsolicited Result Code)

URC — это сообщения, которые модуль отправляет самостоятельно без запроса. Например:
- `+CREG: <stat>` — изменение статуса регистрации в сети
- `+CMT: ...` — входящее SMS
- `RING` — входящий звонок
- `RDY` — модуль готов к работе

---

## Глава 2. Основные AT-команды (V.25ter)

### AT — Проверка связи

```
AT
```
Ответ: `OK`

---

### ATE — Управление эхом

```
ATE[<value>]
ATE0    // Выключить эхо
ATE1    // Включить эхо (по умолчанию)
```

---

### ATQ — Подавление кодов результата

```
ATQ0    // Коды результата включены (по умолчанию)
ATQ1    // Коды результата подавляются
```

---

### ATV — Формат кодов результата

```
ATV0    // Числовые коды результата
ATV1    // Словесные коды результата (по умолчанию)
```

---

### ATX — Управление результатами CONNECT

```
ATX0    // CONNECT
ATX1    // CONNECT <speed>
ATX2    // CONNECT <speed> + NO DIALTONE
ATX3    // CONNECT <speed> + BUSY
ATX4    // CONNECT <speed> + NO DIALTONE + BUSY (по умолчанию)
```

---

### ATZ — Сброс к сохранённым настройкам

```
ATZ     // Сброс с загрузкой сохранённых настроек
```

---

### AT&F — Сброс к заводским настройкам

```
AT&F    // Сброс к заводским настройкам
```

---

### AT&W — Сохранение профиля

```
AT&W    // Сохранить текущие настройки в NVRAM
```

---

### AT&V — Просмотр текущих настроек

```
AT&V    // Показать активный профиль и сохранённые профили
```

---

### AT&C — Управление сигналом DCD

```
AT&C0   // DCD всегда включён
AT&C1   // DCD следует состоянию соединения (по умолчанию)
```

---

### AT&D — Управление сигналом DTR

```
AT&D0   // DTR игнорируется
AT&D1   // Переход в командный режим при падении DTR
AT&D2   // Разрыв соединения при падении DTR (по умолчанию)
```

---

### ATS0 — Количество звонков до автоответа

```
ATS0=<n>    // 0 = автоответ выключен (по умолчанию)
ATS0?       // Чтение текущего значения
```

**Параметры:**
- `<n>`: Integer. 0–255. По умолчанию: 0.

---

### ATS3, ATS4, ATS5 — Управляющие символы

| Команда | Символ | По умолчанию |
|---------|--------|--------------|
| `ATS3=<n>` | CR (возврат каретки) | 13 |
| `ATS4=<n>` | LF (перевод строки) | 10 |
| `ATS5=<n>` | Backspace | 8 |

---

### AT+IPR — Скорость последовательного порта

```
AT+IPR=?
AT+IPR?
AT+IPR=<rate>
```

**Параметры `<rate>`:** 0 (авто), 1200, 2400, 4800, 9600, 14400, 19200, 38400, 57600, 115200, 230400, 460800, 921600.

По умолчанию: 115200.

---

### AT+IFC — Управление потоком данных

```
AT+IFC=?
AT+IFC?
AT+IFC=<dce_by_dte>,<dte_by_dce>
```

**Параметры:**
- `<dce_by_dte>`: 0 = нет, 2 = RTS/CTS
- `<dte_by_dce>`: 0 = нет, 2 = RTS/CTS

По умолчанию: `AT+IFC=2,2`

---

### AT+ICF — Формат последовательного порта

```
AT+ICF=<format>[,<parity>]
```

**Параметры:**
- `<format>`: 1=8 data/2 stop, 2=8 data/1 parity/1 stop, 3=8 data/1 stop (default), 4=7 data/2 stop, 5=7 data/1 parity/1 stop, 6=7 data/1 stop
- `<parity>`: 0=Odd, 1=Even, 2=Mark, 3=Space

---

## Глава 3. Команды управления модулем

### AT+CGMI — Производитель

```
AT+CGMI
```
Ответ: `Quectel`

---

### AT+CGMM — Модель

```
AT+CGMM
```
Ответ: например, `EC25`

---

### AT+CGMR — Версия прошивки

```
AT+CGMR
```
Ответ: например, `EC25EFAR06A01M4G`

---

### AT+CGSN — IMEI

```
AT+CGSN
AT+CGSN=<snt>
```

**Параметры `<snt>`:**
- 0 = IMEI (по умолчанию)
- 1 = IMEISV (IMEI + версия ПО)
- 2 = SVN
- 3 = IMEI и IMEISV

---

### AT+CSCS — Набор символов

```
AT+CSCS=?
AT+CSCS?
AT+CSCS=<chset>
```

**Параметры `<chset>`:**
- `"GSM"` — GSM 7-bit алфавит (по умолчанию)
- `"UCS2"` — Unicode (hex-строка)
- `"IRA"` — International Reference Alphabet (ASCII)
- `"HEX"` — HEX кодировка

---

### AT+CIMI — IMSI

```
AT+CIMI
```
Ответ: `460011234567890` (IMSI SIM-карты)

---

### AT+CMEE — Режим ошибок

```
AT+CMEE=<n>
```

| n | Описание |
|---|----------|
| 0 | ERROR (без кода) |
| 1 | +CME ERROR: <числовой код> (по умолчанию) |
| 2 | +CME ERROR: <текстовый код> |

---

### AT+CFUN — Функциональность модуля

```
AT+CFUN=?
AT+CFUN?
AT+CFUN=<fun>[,<rst>]
```

**Параметры `<fun>`:**
- 0 = минимальная функциональность
- 1 = полная функциональность (по умолчанию)
- 4 = отключить RF (авиарежим)

**Параметры `<rst>`:**
- 0 = без перезагрузки
- 1 = перезагрузить перед сменой режима

**Пример:**
```
AT+CFUN=4     // Включить авиарежим
OK
AT+CFUN=1     // Выключить авиарежим
OK
```

---

### AT+QPOWD — Выключение модуля

```
AT+QPOWD[=<n>]
```

**Параметры `<n>`:**
- 0 = немедленное выключение
- 1 = нормальное выключение (по умолчанию)

Ответ: `OK` → `POWERED DOWN`

---

### AT+QCFG — Конфигурирование модуля (расширенное)

Команда `AT+QCFG` имеет множество субкоманд для настройки различных аспектов модуля. Полный список — в Quectel_EC2x&EG2x&EG9x&EM05_Series_QCFG_AT_Commands_Manual.

Примеры часто используемых субкоманд:
```
AT+QCFG="nwscanmode"        // Режим сканирования сети
AT+QCFG="nwscanseq"         // Последовательность поиска сети
AT+QCFG="iotopmode"         // Режим IoT (CAT-M1/NB-IoT)
AT+QCFG="band"              // Полосы частот
AT+QCFG="usbnet"            // Тип USB-сети
AT+QCFG="usbcfg"            // Конфигурация USB
```

---

## Глава 4. Серийный интерфейс и управление потоком

### AT+QURCCFG — Настройка порта URC

```
AT+QURCCFG="urcport"[,<urc_port>]
```

**Параметры `<urc_port>`:**
- `"usbat"` — AT-порт USB (по умолчанию)
- `"usbmodem"` — Modem-порт USB
- `"uart1"` — UART1

---

## Глава 5. Команды телефонии

### ATD — Исходящий вызов

```
ATD<dial_string>[;]
ATD<number>;    // Голосовой вызов (с точкой с запятой)
ATD<number>     // Дата-вызов (без точки с запятой)
```

**Пример:**
```
ATD+79991234567;    // Голосовой вызов
OK
```

---

### ATA — Ответ на вызов

```
ATA
```

---

### ATH — Завершение вызова

```
ATH[<n>]
ATH0    // Завершить вызов
```

---

### AT+CHUP — Завершение вызова (расширенное)

```
AT+CHUP
```

---

### AT+CLCC — Список текущих вызовов

```
AT+CLCC
```

Ответ:
```
+CLCC: <idx>,<dir>,<stat>,<mode>,<mpty>[,<number>,<type>[,<alpha>]]
```

**Параметры:**
| Параметр | Значения |
|----------|----------|
| `<idx>` | 1–7, индекс вызова |
| `<dir>` | 0=исходящий, 1=входящий |
| `<stat>` | 0=активный, 1=удержан, 2=исходящий набор, 3=исходящий звонок, 4=входящий звонок, 5=ожидающий |
| `<mode>` | 0=голос, 1=данные, 2=факс |
| `<mpty>` | 0=обычный, 1=мультипартийный |

---

### AT+CVHU — Режим завершения голосового вызова

```
AT+CVHU=<mode>
```

**Параметры:**
- 0 = ATH и ATD завершают вызов (по умолчанию)
- 1 = ATH завершает вызов, ATD игнорируется
- 2 = ATH не завершает вызов

---

### AT+CSTA — Тип адреса

```
AT+CSTA=<type>
```

**Параметры `<type>`:**
- 129 = национальный номер (по умолчанию)
- 145 = международный (с кодом страны)

---

### AT+CR — Промежуточный результат сервиса

```
AT+CR=<mode>
```

**Параметры:**
- 0 = выключено (по умолчанию)
- 1 = включено (выводит `+CR: <serv>` перед CONNECT)

---

### AT+CRC — Расширенный формат сигнала вызова

```
AT+CRC=<mode>
```

**Параметры:**
- 0 = выключено (RING)
- 1 = включено (+CRING: <type>)

**URC форматы `+CRING`:**
- `+CRING: VOICE` — голосовой вызов
- `+CRING: SYNC` — синхронный дата-вызов
- `+CRING: REL ASYNC` — асинхронный дата-вызов

---

### AT+CEER — Расширенный отчёт об ошибке

```
AT+CEER
```

Ответ:
```
+CEER: <report>
```

---

### AT+CBST — Параметры Bearer Service

```
AT+CBST=<speed>,<name>,<ce>
```

По умолчанию: `AT+CBST=0,0,1`

---

### AT+CMOD — Режим вызова

```
AT+CMOD=<mode>
```

- 0 = одиночный режим (по умолчанию)
- 1 = чередующийся голос/данные

---

### AT+CVIB — Вибрация

```
AT+CVIB=<mode>
```

- 0 = выключена
- 1 = включена

---

### AT+QINDCFG — Настройка индикации

```
AT+QINDCFG="all"[,<enable>[,<save_flag>]]
AT+QINDCFG="smsfull"[,<enable>[,<save_flag>]]
AT+QINDCFG="ring"[,<enable>[,<save_flag>]]
AT+QINDCFG="smsincoming"[,<enable>[,<save_flag>]]
```

---

## Глава 6. Команды SIM-карты

### AT+CPIN — Ввод PIN-кода

```
AT+CPIN=?
AT+CPIN?
AT+CPIN=<pin>[,<newpin>]
```

**Состояния `+CPIN: <code>`:**
| Код | Значение |
|-----|----------|
| `READY` | SIM не требует PIN |
| `SIM PIN` | Требуется PIN1 |
| `SIM PUK` | Требуется PUK1 |
| `SIM PIN2` | Требуется PIN2 |
| `SIM PUK2` | Требуется PUK2 |
| `PH-SIM PIN` | Требуется PIN телефона |
| `PH-FSIM PIN` | Требуется PIN первой SIM |
| `PH-FSIM PUK` | Требуется PUK первой SIM |

**Пример:**
```
AT+CPIN?
+CPIN: SIM PIN
OK
AT+CPIN=1234
OK
```

---

### AT+CPWD — Изменение пароля

```
AT+CPWD=<fac>,<oldpwd>,<newpwd>
```

**Параметры `<fac>`:**
- `"SC"` — SIM PIN
- `"P2"` — SIM PIN2
- `"AB"` — все запреты звонков
- `"AO"` — запрет исходящих
- `"OI"` — запрет исходящих за рубежом
- `"OX"` — запрет исходящих за рубежом (кроме домашней страны)
- `"AI"` — запрет входящих
- `"IR"` — запрет входящих за рубежом

---

### AT+CLCK — Блокировки

```
AT+CLCK=<fac>,<mode>[,<passwd>[,<class>]]
```

**Параметры `<mode>`:**
- 0 = разблокировать
- 1 = заблокировать
- 2 = проверить статус

**Ответ при `<mode>=2`:** `+CLCK: <status>,<class>`

---

### AT+CRSM — Ограниченный доступ к SIM

```
AT+CRSM=<command>[,<fileid>[,<P1>,<P2>,<P3>[,<data>[,<pathid>]]]]
```

**Коды команд:**
| Код | Команда |
|-----|---------|
| 176 | READ BINARY |
| 178 | READ RECORD |
| 192 | GET RESPONSE |
| 214 | UPDATE BINARY |
| 220 | UPDATE RECORD |
| 242 | STATUS |

---

### AT+CSIM — Прямой доступ к SIM

```
AT+CSIM=<length>,<command>
```

---

### AT+CIMI — IMSI

```
AT+CIMI
```

---

### AT+QSIMSTAT — Статус SIM-карты

```
AT+QSIMSTAT=?
AT+QSIMSTAT?
AT+QSIMSTAT=<enable>
```

**URC:** `+QSIMSTAT: <enable>,<inserted_status>`

- `<inserted_status>`: 0 = SIM удалена, 1 = SIM вставлена

---

### AT+QINISTAT — Статус инициализации SIM

```
AT+QINISTAT
```

Ответ: `+QINISTAT: <stat>`

**Биты статуса (OR):**
- 0 = не инициализирована
- 1 = базовая инициализация
- 2 = SMS инициализация
- 4 = телефонная книга инициализирована

---

## Глава 7. Команды телефонной книги

### AT+CPBS — Выбор хранилища телефонной книги

```
AT+CPBS=?
AT+CPBS?
AT+CPBS=<storage>
```

**Параметры `<storage>`:**
| Значение | Описание |
|----------|----------|
| `"SM"` | SIM-карта (по умолчанию) |
| `"ME"` | Память устройства |
| `"MT"` | ME + SIM |
| `"DC"` | Набранные номера |
| `"RC"` | Принятые вызовы |
| `"MC"` | Непринятые вызовы |
| `"FD"` | Фиксированный набор |
| `"LD"` | Последние набранные |
| `"EN"` | Номера экстренных служб |

---

### AT+CPBR — Чтение записей телефонной книги

```
AT+CPBR=<index1>[,<index2>]
```

Ответ: `+CPBR: <index>,<number>,<type>,<text>`

---

### AT+CPBW — Запись в телефонную книгу

```
AT+CPBW=[<index>][,<number>[,<type>[,<text>]]]
```

---

### AT+CPBF — Поиск в телефонной книге

```
AT+CPBF=<findtext>
```

---

## Глава 8. Команды SMS

### AT+CMGF — Формат SMS

```
AT+CMGF=<mode>
```

- 0 = PDU режим (по умолчанию)
- 1 = Text режим

---

### AT+CMGS — Отправка SMS

**Text режим (AT+CMGF=1):**
```
AT+CMGS=<da>[,<toda>]
> <text><Ctrl-Z>
```

**PDU режим (AT+CMGF=0):**
```
AT+CMGS=<length>
> <pdu><Ctrl-Z>
```

Ответ: `+CMGS: <mr>` — Message Reference

**Пример (Text режим):**
```
AT+CMGF=1
OK
AT+CMGS="+79991234567"
> Hello World!<Ctrl-Z>
+CMGS: 1
OK
```

---

### AT+CMGR — Чтение SMS

```
AT+CMGR=<index>
```

**Text режим ответ:**
```
+CMGR: <stat>,<oa>,[<alpha>],<scts>[,<tooa>,<fo>,<pid>,<dcs>,<sca>,<tosca>,<length>]
<data>
```

**PDU режим ответ:**
```
+CMGR: <stat>,[<alpha>],<length>
<pdu>
```

---

### AT+CMGL — Список SMS

```
AT+CMGL[=<stat>]
```

**Параметры `<stat>` (Text режим):**
| Значение | Описание |
|----------|----------|
| `"REC UNREAD"` | Входящие непрочитанные |
| `"REC READ"` | Входящие прочитанные |
| `"STO UNSENT"` | Исходящие неотправленные |
| `"STO SENT"` | Исходящие отправленные |
| `"ALL"` | Все |

---

### AT+CMGD — Удаление SMS

```
AT+CMGD=<index>[,<delflag>]
```

**Параметры `<delflag>`:**
- 0 = удалить по индексу (по умолчанию)
- 1 = удалить все прочитанные
- 2 = удалить все прочитанные + исходящие
- 3 = удалить все прочитанные + исходящие + неотправленные
- 4 = удалить все

---

### AT+CNMI — Новые SMS-уведомления

```
AT+CNMI=<mode>,<mt>[,<bm>,<ds>,<bfr>]
```

**Параметры:**
- `<mode>`: 0=буфер, 1=URC прямо (без CONNECT), 2=URC всегда (по умолчанию: 2,1,0,0,0)
- `<mt>`: 0=нет URC, 1=+CMTI, 2=+CMT напрямую, 3=+CMT напрямую (класс3)
- `<bm>`: 0=без CB, 2=+CBM напрямую
- `<ds>`: 0=нет, 1=+CDS в буфер, 2=+CDS напрямую

---

### AT+CMSS — Отправка из хранилища

```
AT+CMSS=<index>[,<da>[,<toda>]]
```

---

### AT+CMGW — Запись SMS в хранилище

```
AT+CMGW[=<da>[,<toda>]][,<stat>]
> <data><Ctrl-Z>
```

---

### AT+CPMS — Выбор хранилища SMS

```
AT+CPMS=<mem1>[,<mem2>[,<mem3>]]
```

**Хранилища:**
- `"SM"` — SIM-карта
- `"ME"` — память модуля
- `"MT"` — ME + SM

По умолчанию: `"ME","ME","ME"`

---

### AT+CSMP — Параметры SMS в Text режиме

```
AT+CSMP=[<fo>[,<vp>[,<pid>[,<dcs>]]]]
```

По умолчанию: `AT+CSMP=17,167,0,0`

**Параметр `<fo>` — первый октет:** настройка типа сообщения, флагов доставки и т.д.
**Параметр `<vp>` — срок действия:** 167 = 24 часа.
**Параметр `<dcs>` — Data Coding Scheme:** 0=GSM 7-bit, 4=8-bit data, 8=UCS2.

---

### AT+CSDH — Отображение заголовков SMS

```
AT+CSDH=<show>
```

- 0 = краткий вывод (по умолчанию)
- 1 = полный вывод заголовков

---

### AT+CSCA — SMSC-адрес

```
AT+CSCA?
AT+CSCA=<sca>[,<tosca>]
```

---

### AT+CSCB — Cell Broadcast

```
AT+CSCB=<mode>[,<mids>[,<dcss>]]
```

- `<mode>`: 0 = принимать, 1 = не принимать

---

### AT+CMMS — Режим More Messages to Send

```
AT+CMMS=<n>
```

- 0 = выключено
- 1 = включить (сохранять соединение между SMS)
- 2 = всегда держать соединение

---

### AT+QCMGS — Конкатенированная SMS (отправка)

```
AT+QCMGS=<da>[,<toda>[,<msgref>[,<maxmsg>[,<seqnum>]]]]
> <text><Ctrl-Z>
```

---

### AT+QCMGR — Конкатенированная SMS (чтение)

```
AT+QCMGR=<index>
```

---

## Глава 9. Команды пакетной передачи данных (GPRS/LTE)

### AT+CGATT — Прикрепление к GPRS

```
AT+CGATT=?
AT+CGATT?
AT+CGATT=<state>
```

**Параметры:**
- 0 = отсоединиться
- 1 = присоединиться

---

### AT+CGDCONT — Определение PDP-контекста

```
AT+CGDCONT=?
AT+CGDCONT?
AT+CGDCONT=[<cid>[,<PDP_type>[,<APN>[,<PDP_addr>[,<d_comp>[,<h_comp>]]]]]]
```

**Параметры:**
- `<cid>`: 1–15, идентификатор контекста
- `<PDP_type>`: `"IP"`, `"IPV6"`, `"IPV4V6"`, `"PPP"`
- `<APN>`: точка доступа
- `<PDP_addr>`: IP-адрес (пусто = динамический)

**Пример:**
```
AT+CGDCONT=1,"IP","internet"
OK
```

---

### AT+CGACT — Активация PDP-контекста

```
AT+CGACT=<state>[,<cid>]
```

- 0 = деактивировать
- 1 = активировать

---

### AT+CGPADDR — IP-адрес PDP-контекста

```
AT+CGPADDR[=<cid>]
```

Ответ: `+CGPADDR: <cid>,<PDP_addr>`

---

### AT+CGREG — GPRS регистрация в сети

```
AT+CGREG=<n>
```

| n | Режим |
|---|-------|
| 0 | Нет URC (по умолчанию) |
| 1 | +CGREG: <stat> |
| 2 | +CGREG: <stat>,<lac>,<ci>,<act> |

**Значения `<stat>`:**
| Значение | Описание |
|----------|----------|
| 0 | Не зарегистрирован, не ищет |
| 1 | Зарегистрирован, домашняя сеть |
| 2 | Не зарегистрирован, поиск |
| 3 | Отказано в регистрации |
| 4 | Неизвестно |
| 5 | Зарегистрирован, роуминг |

---

### AT+CEREG — LTE регистрация в сети

```
AT+CEREG=<n>
```

Аналогично AT+CGREG, но для EPS/LTE.

**URC:** `+CEREG: <stat>[,<tac>,<ci>,<AcT>]`

---

### AT+CGEREP — GPRS события (URC)

```
AT+CGEREP=<mode>[,<bfr>]
```

- 0 = нет URC
- 1 = буферизовать URC
- 2 = URC сразу

**URC события:**
- `+CGEV: NW DEACT <PDP_type>, <PDP_addr>` — деактивация контекста сетью
- `+CGEV: ME DEACT <PDP_type>, <PDP_addr>` — деактивация контекста модулем
- `+CGEV: NW DETACH` — отсоединение сетью
- `+CGEV: ME DETACH` — отсоединение модулем

---

### AT+CGCONTRDP — Динамические параметры PDP

```
AT+CGCONTRDP[=<cid>]
```

Ответ: `+CGCONTRDP: <cid>,<bearer_id>,<apn>,<local_addr and subnet_mask>,<gw_addr>,<DNS_prim_addr>,<DNS_sec_addr>`

---

### AT+CGQREQ — QoS профиль (запрошенный)

```
AT+CGQREQ=<cid>[,<precedence>[,<delay>[,<reliability>[,<peak>[,<mean>]]]]]
```

---

### AT+CGQMIN — QoS профиль (минимальный)

```
AT+CGQMIN=<cid>[,<precedence>[,<delay>[,<reliability>[,<peak>[,<mean>]]]]]
```

---

### AT+CGEQREQ — 3G QoS профиль (запрошенный)

```
AT+CGEQREQ=<cid>[,<Traffic class>[,<Max bitrate UL>[,<Max bitrate DL>[,...]]]]
```

---

### AT+CGEQMIN — 3G QoS профиль (минимальный)

```
AT+CGEQMIN=<cid>[,<Traffic class>[,<Max bitrate UL>[,<Max bitrate DL>[,...]]]]
```

---

### AT$QCRMCALL — RmNet вызов

```
AT$QCRMCALL=<act>[,<cid>[,<apn>[,<username>[,<password>[,<auth_type>]]]]]
```

- `<act>`: 1 = активировать, 0 = деактивировать

---

### AT+QNETDEVSTATUS — Статус сетевого устройства

```
AT+QNETDEVSTATUS=<cid>
```

Ответ: `+QNETDEVSTATUS: <cid>,<status>`

---

### AT+QGDCNT — Счётчик пакетных данных

```
AT+QGDCNT=?
AT+QGDCNT?
AT+QGDCNT=<reset>
```

Ответ: `+QGDCNT: <txbytes>,<rxbytes>`

- `<reset>`: 0 = не сбрасывать, 1 = сбросить счётчик

---

### AT+QAUGDCNT — Автосохранение счётчика данных

```
AT+QAUGDCNT=<mode>
```

- 0 = выключено
- `<n>` = сохранять каждые n секунд (1–65535)

---

## Глава 10. Команды сетевых служб

### AT+CREG — Регистрация в сети (CS)

```
AT+CREG=<n>
```

| n | Режим |
|---|-------|
| 0 | Нет URC (по умолчанию) |
| 1 | +CREG: <stat> |
| 2 | +CREG: <stat>,<lac>,<ci>,<AcT> |

**Значения `<AcT>`:**
| Значение | Технология |
|----------|------------|
| 0 | GSM |
| 1 | GSM Compact |
| 2 | UTRAN |
| 3 | GSM w/EGPRS |
| 4 | UTRAN w/HSDPA |
| 5 | UTRAN w/HSUPA |
| 6 | UTRAN w/HSDPA+HSUPA |
| 7 | E-UTRAN (LTE) |

---

### AT+COPS — Выбор оператора

```
AT+COPS=?
AT+COPS?
AT+COPS=<mode>[,<format>[,<oper>[,<AcT>]]]
```

**Параметры `<mode>`:**
- 0 = автоматический выбор
- 1 = ручной выбор
- 2 = отсоединиться от сети
- 3 = установить формат
- 4 = ручной/автоматический

**Параметры `<format>`:**
- 0 = длинное имя
- 1 = короткое имя
- 2 = числовой MCC+MNC

**Пример:**
```
AT+COPS=?
+COPS: (2,"MegaFon","MFN","25002",7),(1,"MTS","MTS","25001",7)
OK
AT+COPS=1,2,"25002"    // Выбрать MegaFon вручную
OK
```

---

### AT+CSQ — Уровень сигнала

```
AT+CSQ
```

Ответ: `+CSQ: <rssi>,<ber>`

**Параметры `<rssi>`:**
| Значение | RSSI (dBm) |
|----------|------------|
| 0 | -113 или ниже |
| 1 | -111 |
| 2–30 | -109 до -53 |
| 31 | -51 или выше |
| 99 | Неизвестно |

**Параметры `<ber>`:**
| Значение | BER (%) |
|----------|---------|
| 0 | < 0.2% |
| 1 | 0.2%–0.4% |
| 2 | 0.4%–0.8% |
| 3 | 0.8%–1.6% |
| 4 | 1.6%–3.2% |
| 5 | 3.2%–6.4% |
| 6 | 6.4%–12.8% |
| 7 | > 12.8% |
| 99 | Неизвестно |

---

### AT+QCSQ — Расширенный уровень сигнала

```
AT+QCSQ
```

Ответ: `+QCSQ: <sysmode>,<value1>[,<value2>[,<value3>[,<value4>]]]`

**Параметры `<sysmode>`:**
- `"NOSERVICE"` — нет сигнала
- `"GSM"` — GSM
- `"WCDMA"` — 3G
- `"LTE"` — 4G LTE

При LTE ответ: `+QCSQ: "LTE",<rssi>,<rsrp>,<sinr>,<rsrq>`

---

### AT+QNWINFO — Информация о сети

```
AT+QNWINFO
```

Ответ: `+QNWINFO: <Act>,<oper>,<band>,<channel>`

---

### AT+QENG — Engineering Mode

```
AT+QENG=<mode>
AT+QENG="servingcell"     // Обслуживающая соты
AT+QENG="neighbourcell"   // Соседние соты
AT+QENG="psinfo"          // PS информация
```

---

### AT+QBAND — Управление диапазонами

```
AT+QBAND=?
AT+QBAND?
AT+QBAND=<n>,<band1>[,<band2>...]
```

---

### AT+CTZR — Автоматическое обновление часового пояса

```
AT+CTZR=<reporting>
```

- 0 = выключено (по умолчанию)
- 1 = +CTZV: <tz> при смене
- 2 = +CTZE: <tz>,<dst>,<time> при смене

---

### AT+CTZU — Автоматическое обновление времени

```
AT+CTZU=<onoff>
```

- 0 = выключено
- 1 = включено (автообновление времени от сети)

---

### AT+QLTS — Запрос локального времени

```
AT+QLTS[=<mode>]
```

- 0 = локальное время от RTC
- 1 = сетевое время (NITZ)
- 2 = GMT время

---

### AT+QICSGP — Настройка APN

```
AT+QICSGP=<contextID>[,<context_type>,<APN>[,<username>,<password>[,<authentication>]]]
```

**Параметры:**
- `<contextID>`: 1–16
- `<context_type>`: 1=IPv4, 2=IPv6, 3=IPv4v6
- `<authentication>`: 0=нет, 1=PAP, 2=CHAP, 3=PAP или CHAP

---

## Глава 11. Дополнительные сервисы (Supplementary Services)

### AT+CCFC — Переадресация вызовов

```
AT+CCFC=<reason>,<mode>[,<number>[,<type>[,<class>[,<subaddr>[,<satype>[,<time>]]]]]]
```

**Параметры `<reason>`:**
| Значение | Тип |
|----------|-----|
| 0 | Безусловная переадресация (CFU) |
| 1 | Занято |
| 2 | Нет ответа |
| 3 | Недоступен |
| 4 | Все |
| 5 | Все условные |

**Параметры `<mode>`:**
| Значение | Действие |
|----------|----------|
| 0 | Деактивировать |
| 1 | Активировать |
| 2 | Запросить статус |
| 3 | Зарегистрировать |
| 4 | Удалить |

---

### AT+CCWA — Ожидание вызова

```
AT+CCWA=<n>[,<mode>[,<class>]]
```

**Параметры `<n>`:**
- 0 = выключить URC
- 1 = включить URC

**URC:** `+CCWA: <number>,<type>,<class>,[<alpha>],[<CLI validity>]`

---

### AT+CHLD — Удержание и мультиконференция

```
AT+CHLD=<n>
```

| n | Действие |
|---|----------|
| 0 | Завершить все удержанные / отклонить ожидающий |
| 1 | Завершить активный, принять ожидающий/удержанный |
| 1X | Завершить вызов X |
| 2 | Удержать активный, принять ожидающий |
| 2X | Перейти к вызову X |
| 3 | Добавить удержанный к активному (конференция) |
| 4 | Явная передача вызова |

---

### AT+CLIP — Определение номера звонящего (CLIP)

```
AT+CLIP=<n>
```

- 0 = выключить URC
- 1 = включить URC (по умолчанию: 0)

**URC:** `+CLIP: <number>,<type>[,<subaddr>,<satype>[,[<alpha>][,<CLI validity>]]]`

---

### AT+CLIR — Ограничение представления номера (CLIR)

```
AT+CLIR=<n>
```

- 0 = согласно подписке (по умолчанию)
- 1 = запретить (показывать номер)
- 2 = разрешить (скрыть номер)

---

### AT+COLP — Определение номера вызываемого

```
AT+COLP=<n>
```

- 0 = выключить (по умолчанию)
- 1 = включить

---

### AT+CSSN — Уведомления дополнительных служб

```
AT+CSSN=<n>,<m>
```

- `<n>`: 0/1 — CSSI уведомления
- `<m>`: 0/1 — CSSU уведомления

---

### AT+CUSD — USSD

```
AT+CUSD=<n>[,<str>[,<dcs>]]
```

**Параметры `<n>`:**
- 0 = отключить URC
- 1 = включить URC
- 2 = отменить сессию

**URC:** `+CUSD: <m>[,<str>,<dcs>]`

**Пример:**
```
AT+CUSD=1,"*100#",15
OK
+CUSD: 0,"Ваш баланс: 150.00 руб.",15
```

---

## Глава 12. Аудио команды

### AT+CLVL — Уровень громкости

```
AT+CLVL=?
AT+CLVL?
AT+CLVL=<level>
```

**Параметры `<level>`:** 0–5. По умолчанию: 3.

---

### AT+CMUT — Отключение микрофона

```
AT+CMUT=?
AT+CMUT?
AT+CMUT=<mute>
```

- 0 = микрофон включён (по умолчанию)
- 1 = микрофон отключён

---

### AT+QAUDLOOP — Аудио тест (loopback)

```
AT+QAUDLOOP=<enable>
```

- 0 = выключить (по умолчанию)
- 1 = включить loopback

---

### AT+VTS — Генерация DTMF-тонов

```
AT+VTS=<DTMF>[,<duration>]
```

**Параметры:**
- `<DTMF>`: одиночный символ (0-9,*,#,A-D) или строка до 31 символа
- `<duration>`: 0–255, в 1/10 секунды. По умолчанию: 3

---

### AT+VTD — Длительность DTMF-тона

```
AT+VTD=<n>
```

По умолчанию: 3 (300 мс)

---

### AT+QAUDMOD — Аудио режим

```
AT+QAUDMOD=?
AT+QAUDMOD?
AT+QAUDMOD=<mode>
```

**Параметры `<mode>`:**
| Значение | Режим |
|----------|-------|
| 0 | Handset (трубка) |
| 1 | Headset (наушники) |
| 2 | Loudspeaker (динамик) |
| 3 | Выключен |
| 4 | Bluetooth |
| 5 | General |

---

### AT+QDAI — Цифровой аудио интерфейс (DAI/PCM)

```
AT+QDAI=<io>[,<mode>,<fsync>,<clock>[,<format>[,<sample>[,<num_slots>[,<slot_mapping>]]]]]]
```

**Параметры `<io>`:**
| Значение | Описание |
|----------|----------|
| 1 | Digital PCM output (кастомный) |
| 2 | Analog output (NAU8814) |
| 3 | Analog output (ALC5616) — по умолчанию |
| 4 | Analog output (MAX9860) |
| 5 | Analog output (TLV320AIC3104) |
| 6 | Analog output (NAU8810) |

**Параметры `<mode>`:**
- 0 = Master (по умолчанию)
- 1 = Slave

**Параметры `<fsync>`:**
- 0 = Primary mode (short-sync)
- 1 = Auxiliary mode (long-sync)

**Параметры `<clock>`:**
| Значение | Частота |
|----------|---------|
| 0 | 128 kHz |
| 1 | 256 kHz |
| 2 | 512 kHz |
| 3 | 1024 kHz |
| 4 | 2048 kHz (по умолчанию) |
| 5 | 4096 kHz (только для 16kHz) |

**Параметры `<format>`:**
- 0 = 16-bit linear (по умолчанию)

**Параметры `<sample>`:**
- 0 = 8 kHz (по умолчанию)
- 1 = 16 kHz

**Примечания:**
- Настройки вступают в силу после перезагрузки
- ALC5616 — единственный кодек с поддержкой 16 kHz: `AT+QDAI=3,0,0,5,0,1,1,1`

**Пример:**
```
AT+QDAI=1,1,0,4,0,0,1,1    // Slave, short-sync, 8kHz, 2048kHz BCLK
OK
```

---

### AT+QEEC — Эхоподавление

```
AT+QEEC=<index>,<value>
AT+QEEC?
```

**Параметры:**
- `<index>`: 0–50, индекс параметра
- `<value>`: 0–65535, значение параметра

---

### AT+QSIDET — Боковой тон (Side Tone)

```
AT+QSIDET=<st_gain>
```

**Параметры `<st_gain>`:** 0–65535. По умолчанию: 0.

Настройка вступает в силу при следующей звуковой активности.

---

### AT+QMIC — Усиление микрофона

```
AT+QMIC=<txgain>[,<txdgain>]
AT+QMIC?
```

**Параметры:**
- `<txgain>`: 0–65535, аналоговое усиление
- `<txdgain>`: 0–65535, цифровое усиление

---

### AT+QRXGAIN — Усиление приёмника

```
AT+QRXGAIN=<rxgain>
AT+QRXGAIN?
```

**Параметры `<rxgain>`:** 0–65535. По умолчанию: 20577.

**Пример:**
```
AT+QRXGAIN=8192
OK
```

---

### AT+QIIC — Чтение/запись кодека через IIC

```
AT+QIIC=<rw>,<device>,<addr>,<bytes>[,<value>]
```

**Параметры:**
- `<rw>`: 0=запись, 1=чтение
- `<device>`: 0x00–0xFF (7-bit адрес устройства)
- `<addr>`: 0x00–0xFF (адрес регистра)
- `<bytes>`: 1–2 (количество байт)
- `<value>`: 0x0000–0xFFFF (данные при записи)

**Пример:**
```
AT+QIIC=1,0x1B,0x00,2       // Чтение 2 байт с адреса 0x00
+QIIC: 0x0021
OK
```

---

### AT+QTONEDET — Детектирование DTMF

```
AT+QTONEDET=<enable>
AT+QTONEDET?
```

- 0 = выключить (по умолчанию)
- 1 = включить

**DTMF ASCII-коды:**
| DTMF | ASCII |
|------|-------|
| 0 | 48 |
| 1 | 49 |
| 2 | 50 |
| 3 | 51 |
| 4 | 52 |
| 5 | 53 |
| 6 | 54 |
| 7 | 55 |
| 8 | 56 |
| 9 | 57 |
| A | 65 |
| B | 66 |
| C | 67 |
| D | 68 |
| * | 42 |
| # | 35 |

---

### AT+QLDTMF — Воспроизведение локального DTMF

```
AT+QLDTMF=<n>,<DTMF_string>[,<y>]
AT+QLDTMF    // Остановить воспроизведение
```

**Параметры:**
- `<n>`: 1–1000, время воспроизведения и паузы
- `<DTMF_string>`: до 20 символов (0-9,*,#,A-D)
- `<y>`: если не задан — единица `<n>` = 1/10 с; если `<y>=1` — единица `<n>` = 1/100 с

После окончания: `+QLDTMF: 5`

**Пример:**
```
AT+QLDTMF=2,"A,B,1,2,#"    // 200 мс на каждый тон
OK
```

---

### AT+QWDTMF — DTMF к удалённому абоненту

```
AT+QWDTMF=<ulmute>,<dlmute>,<DTMF_string>,<duration>,<pause>
AT+QWDTMF?
```

**Параметры:**
- `<ulmute>`: 0=без звука, 1=со звуком (uplink)
- `<dlmute>`: 0=без звука, 1=со звуком (downlink)
- `<DTMF_string>`: до 16 символов (0-9,*,#,A-G,E=1400Hz,F=2300Hz,G=1000Hz)
- `<duration>`: 55–1000 мс
- `<pause>`: 55–1000 мс

После окончания: `+QWDTMF: 6`

---

### AT+QLTONE — Воспроизведение пользовательского тона

```
AT+QLTONE=<mode>[,<frequency>,<period_on>,<period_off>,<duration>]
AT+QLTONE    // Остановить
```

**Параметры:**
- `<mode>`: 0=стоп, 1=старт
- `<frequency>`: 100–4000 Гц
- `<period_on>`: 0–1000 мс (время воспроизведения)
- `<period_off>`: 0–1000 мс (пауза)
- `<duration>`: 0–15300000 мс (общее время)

**Пример:**
```
AT+QLTONE=1,1000,200,300,3000    // 1kHz, 200мс вкл, 300мс пауза, 3сек итого
OK
+QLTONE: 0    // Воспроизведение завершено
```

---

### AT+QAUDRD — Запись звука в файл

```
AT+QAUDRD=<control>[,<filename>[,<format>[,<dlink>]]]
AT+QAUDRD?
```

**Параметры:**
- `<control>`: 0=стоп, 1=старт
- `<filename>`: путь и имя файла (по умолчанию: /data/ufs/)
- `<format>`: 3=FORMAT_AMR, 13=WAV_PCM16
- `<dlink>`: 0=запись uplink, 1=запись downlink

**URC `+QAUDRIND: 0,<code>`:**
| Код | Значение |
|-----|----------|
| 0 | Зарезервировано |
| 1 | Неизвестная ошибка |
| 3 | Нет места для записи |
| 6 | Прервана другой аудиозадачей |

**Пример:**
```
AT+QAUDRD=1,"A.wav",13,0    // Запись uplink в wav
OK
AT+QAUDRD=0                 // Остановить запись
OK
```

---

### AT+QPSND — Воспроизведение WAV файла

```
AT+QPSND=<control>,<filename>,<repeat>[,<ulmute>[,<dlmute>]]
AT+QPSND?
```

**Параметры:**
- `<control>`: 0=стоп, 1=старт
- `<repeat>`: 0=один раз, 1=повтор
- `<ulmute>`: 0=без звука, 1=со звуком
- `<dlmute>`: 0=без звука, 1=со звуком

Поддерживаемые форматы: wav, amr, mp3 (8 и 16 кГц, моно, 16-bit).

После окончания: `+QPSND: 0`

---

### AT+QTTS — TTS (Text-to-Speech) воспроизведение

```
AT+QTTS=<mode>[,<text>]
AT+QTTS?
```

**Параметры `<mode>`:**
- 0 = стоп
- 1 = старт (UCS2 кодировка)
- 2 = старт (ASCII, GBK в китайском)

**Параметры `<text>`:** до 548 байт.

**Статус:** 0=ожидание, 1=занят.

После окончания: `+QTTS: 0`

**Примечания:**
- TTS работает только вне разговора
- TTS прекращается при входящем звонке
- Не поддерживает одновременное воспроизведение аудио и TTS

---

### AT+QTTSETUP — Настройка TTS

```
AT+QTTSETUP=<mode>,<ID>[,<value>]
```

**Параметры:**
- `<mode>`: 1=запись, 2=чтение
- `<ID>`: 1=скорость, 2=громкость
- `<value>`: -32768–32767

---

### AT+QWTTS — TTS к удалённому абоненту

```
AT+QWTTS=<ulmute>,<dlmute>,<mode>,<text>
AT+QWTTS?
```

После окончания: `+QWTTS: 0`

Ошибки: `+QWTTS: 4111` = прервано звонком.

---

### AT+QAUDCFG — Конфигурация аудио настройки

Многофункциональная команда с субкомандами:

```
AT+QAUDCFG="alc5616/dlgain"[,<level>]    // Gain ALC5616 downlink (0-100, default 79)
AT+QAUDCFG="alc5616/ulgain"[,<level>]    // Gain ALC5616 uplink (0-100, default 73)
AT+QAUDCFG="tonevolume"[,<tone_volume>]  // Громкость тона (0-100, default 10)
AT+QAUDCFG="alc5616/pwrctr"[,<enable>]  // Power reset ALC5616
AT+QAUDCFG="nau8814/dlgain"[,<level>]   // Gain NAU8814 downlink (0-100, default 79)
AT+QAUDCFG="nau8814/aoutput"[,<level>]  // Analog output NAU8814 (0=speaker, 1=mono)
AT+QAUDCFG="encgain"[,<control>,<gain>] // ENC uplink gains (gain: 0-65535, default 8192)
AT+QAUDCFG="voltedtmfcfg"[,<duration>,<volume>]  // VoLTE DTMF (duration 1-1000x2.5ms, volume 0-65535)
AT+QAUDCFG="decgain"[,<gain>]           // Downlink DEC gains (0-65535)
AT+QAUDCFG="fns"[,<fns>,<enable>]      // Шумоподавление (fns=0, enable: 0/1)
AT+QAUDCFG="nau8810/config"[,<addr>,<value>[,...]]  // Регистры NAU8810
AT+QAUDCFG="uac_fs"[,<value>]          // UAC sampling rate (0=8kHz, 1=16kHz)
AT+QAUDCFG="uac_music"[,<enable>]      // UAC Music enable
AT+QAUDCFG="alc5616e/dlgain"[,<value>] // Downlink gain ALC5616E (hex)
```

---

### AT+QAUDPLAY — Воспроизведение медиафайла

```
AT+QAUDPLAY=<filename>,<repeat>
AT+QAUDPLAY?
```

**Параметры:**
- `<filename>`: путь в UFS
- `<repeat>`: 0=один раз, 1=повтор

Поддерживаемые форматы: wav, amr, mp3 (8/16 кГц, моно, 16-bit).

После окончания: `+QAUDPLAY: 0`

---

### AT+QAUDPLAYGAIN — Усиление воспроизведения

```
AT+QAUDPLAYGAIN=<audplay_gain>
AT+QAUDPLAYGAIN?
```

**Параметры `<audplay_gain>`:** 0–65535.

---

### AT+QAUDRDGAIN — Усиление записи

```
AT+QAUDRDGAIN=<audrd_gain>
AT+QAUDRDGAIN?
```

**Параметры `<audrd_gain>`:** 0–65535.

---

### AT+QACDBLOAD — Запись ACDB файла

```
AT+QACDBLOAD=<filename>,<file_length>
CONNECT
<input data>
OK
+QACDBLOAD: <written_length>
```

**Параметры:**
- `<filename>`: имя ACDB файла
- `<file_length>`: размер файла в байтах

**Чтение:** `AT+QACDBLOAD?` → `+QACDBLOAD: "modem","<name>",<len>,<version>` и `+QACDBLOAD: "ap","<name>",<len>,<version>`

---

### AT+QACDBREAD — Чтение ACDB файла

```
AT+QACDBREAD="<filename>",<location>
```

**Параметры `<location>`:** 0=modem, 1=AP сторона

---

### AT+QACDBDEL — Удаление ACDB файла

```
AT+QACDBDEL="<filename>",<location>
```

---

## Глава 13. Команды аппаратного обеспечения

### AT+QPOWD — Выключение питания

```
AT+QPOWD[=<n>]
```

- 0 = немедленное выключение
- 1 = нормальное выключение (по умолчанию)

Максимальное время разрегистрации: 60 секунд.
Ответ: `OK` → (до 60 сек) → `POWERED DOWN`

**Важно:** не отключать питание до получения `POWERED DOWN` или пока STATUS pin не стал низким.

---

### AT+CCLK — Часы реального времени (RTC)

```
AT+CCLK=?
AT+CCLK?
AT+CCLK=<time>
```

**Формат `<time>`:** `"yy/MM/dd,hh:mm:ss±zz"`
- `yy` — год (последние 2 цифры)
- `MM` — месяц
- `dd` — день
- `hh:mm:ss` — время
- `±zz` — часовой пояс в четвертях часа (-48 до +56)

**Пример:**
```
AT+CCLK?
+CCLK: "08/01/04,00:19:43+00"
OK
```

---

### AT+CBC — Заряд аккумулятора

```
AT+CBC
```

Ответ: `+CBC: <bcs>,<bcl>,<voltage>`

**Параметры:**
- `<bcs>`: 0=не заряжается, 1=заряжается, 2=заряд завершён
- `<bcl>`: 0–100 (уровень заряда в %)
- `<voltage>`: напряжение в мВ

---

### AT+QADC — Чтение ADC значения

```
AT+QADC=<port>
```

**Параметры `<port>`:**
- 0 = ADC Channel 0
- 1 = ADC Channel 1

Ответ: `+QADC: <status>,<value>`
- `<status>`: 0=ошибка, 1=успех
- `<value>`: напряжение в мВ

---

### AT+QSCLK — Режим пониженного потребления

```
AT+QSCLK=<n>
AT+QSCLK?
```

**Параметры `<n>`:**
- 0 = выключен (по умолчанию)
- 1 = включён (управляется DTR и WAKEUP_IN)

При включённом режиме: когда DTR и WAKEUP_IN подтянуты вверх (high), модуль переходит в сон.

---

## Глава 14. Приложения

### 14.1 Заводские настройки (AT&F)

| Команда | Параметры | Заводское значение |
|---------|-----------|-------------------|
| ATE | `<value>` | 1 |
| ATQ | `<n>` | 0 |
| ATS0 | `<n>` | 0 |
| ATS3 | `<n>` | 13 |
| ATS4 | `<n>` | 10 |
| ATS5 | `<n>` | 8 |
| ATS6 | `<n>` | 2 |
| ATS7 | `<n>` | 0 |
| ATS8 | `<n>` | 2 |
| ATS10 | `<n>` | 15 |
| ATS12 | `<value>` | 50 |
| ATV | `<value>` | 1 |
| ATX | `<value>` | 4 |
| AT&C | `<value>` | 1 |
| AT&D | `<value>` | 2 |
| AT+CREG | `<n>` | 0 |
| AT+CGREG | `<n>` | 0 |
| AT+CEREG | `<n>` | 0 |
| AT+CBST | `<speed>,<name>,<ce>` | 0,0,1 |
| AT+CMEE | `<n>` | 1 |
| AT+CSCS | `<chset>` | "GSM" |
| AT+CSTA | `<type>` | 129 |
| AT+CMGF | `<mode>` | 0 |
| AT+CSMP | `<fo>,<vp>,<pid>,<dcs>` | 17,167,0,0 |
| AT+CPMS | `<mem1>,<mem2>,<mem3>` | "ME","ME","ME" |
| AT+CNMI | `<mode>,<mt>,<bm>,<ds>,<bfr>` | 2,1,0,0,0 |

### 14.2 Настройки, сохраняемые AT&W

Сохраняются: ATE, ATQ, ATS0, ATS7, ATS10, ATS12, ATV, ATX, AT&C, AT&D.
Не сохраняются: AT+IPR, AT+CREG, AT+CGREG, AT+CEREG.

### 14.3 Настройки, восстанавливаемые ATZ

Аналогичны AT&W — восстанавливают последний сохранённый AT&W профиль.

---

### 14.4 Коды ошибок CME ERROR

`+CME ERROR: <err>` — ошибка оборудования или сети.

| Код | Значение |
|-----|----------|
| 0 | Phone failure |
| 1 | No connection to phone |
| 2 | Phone-adaptor link reserved |
| 3 | Operation not allowed |
| 4 | Operation not supported |
| 5 | PH-SIM PIN required |
| 6 | PH-FSIM PIN required |
| 7 | PH-FSIM PUK required |
| 10 | SIM not inserted |
| 11 | SIM PIN required |
| 12 | SIM PUK required |
| 13 | SIM failure |
| 14 | SIM busy |
| 15 | SIM wrong |
| 16 | Incorrect password |
| 17 | SIM PIN2 required |
| 18 | SIM PUK2 required |
| 20 | Memory full |
| 21 | Invalid index |
| 22 | Not found |
| 23 | Memory failure |
| 24 | Text string too long |
| 25 | Invalid characters in text string |
| 26 | Dial string too long |
| 27 | Invalid characters in dial string |
| 30 | No network service |
| 31 | Network timeout |
| 32 | Network not allowed - emergency calls only |
| 40 | Network personalization PIN required |
| 41 | Network personalization PUK required |
| 42 | Network subset personalization PIN required |
| 43 | Network subset personalization PUK required |
| 44 | Service provider personalization PIN required |
| 45 | Service provider personalization PUK required |
| 46 | Corporate personalization PIN required |
| 47 | Corporate personalization PUK required |
| 901 | Audio unknown error |
| 902 | Audio invalid parameters |
| 903 | Audio operation not supported |
| 904 | Audio device busy |

---

### 14.5 Коды ошибок CMS ERROR

`+CMS ERROR: <err>` — ошибка SMS.

| Код | Значение |
|-----|----------|
| 107 | Other General problems |
| 300 | ME failure |
| 301 | SMS ME reserved |
| 302 | Operation not allowed |
| 303 | Operation not supported |
| 304 | Invalid PDU mode |
| 305 | Invalid text mode |
| 310 | SIM not inserted |
| 311 | SIM pin necessary |
| 312 | PH SIM pin necessary |
| 313 | SIM failure |
| 314 | SIM busy |
| 315 | SIM wrong |
| 316 | SIM PUK required |
| 317 | SIM PIN2 required |
| 318 | SIM PUK2 required |
| 320 | Memory failure |
| 321 | Invalid memory index |
| 322 | Memory full |
| 330 | SMSC address unknown |
| 331 | No network |
| 332 | Network timeout |
| 340 | No +CNMA acknowledgement expected |
| 350 | Unknown |
| 500 | Unknown |
| 510 | Message blocked |

---

### 14.6 Сводная таблица URC

| Индекс | URC | Описание | Условие |
|--------|-----|----------|---------|
| 1 | `+CREG: <stat>` | Статус регистрации | AT+CREG=1 |
| 2 | `+CREG: <stat>[,<lac>,<ci>[,<Act>]]` | Регистрация + LAC/CI | AT+CREG=2 |
| 3 | `+CGREG: <stat>` | GPRS статус | AT+CGREG=1 |
| 4 | `+CGREG: <stat>[,<lac>,<ci>[,<Act>]]` | GPRS + LAC/CI | AT+CGREG=2 |
| 5 | `+CTZV: <tz>` | Часовой пояс | AT+CTZR=1 |
| 6 | `+CTZE: <tz>,<dst>,<time>` | Время + часовой пояс | AT+CTZR=2 |
| 7 | `+CMTI: <mem>,<index>` | Новое SMS в памяти | AT+CNMI |
| 8 | `+CMT: [<alpha>],<length><CR><LF><pdu>` | Новое SMS (PDU) | AT+CNMI |
| 9 | `+CMT: <oa>,...<data>` | Новое SMS (Text) | AT+CNMI |
| 18 | `+CLIP: <number>,...` | АОН входящего | AT+CLIP=1 |
| 19 | `+CRING: <type>` | Тип входящего | AT+CRC=1 |
| 20 | `+CCWA: <number>,...` | Ожидание вызова | AT+CCWA=1,1 |
| 23 | `+CUSD: <status>[,<str>,<dcs>]` | USSD ответ | AT+CUSD=1 |
| 24 | `RDY` | Инициализация ME завершена | N/A |
| 25 | `+CFUN: 1` | Все функции ME доступны | N/A |
| 26 | `+CPIN: <state>` | Состояние PIN SIM | N/A |
| 27 | `+QIND: SMS DONE` | SMS инициализация | N/A |
| 28 | `+QIND: PB DONE` | Телефонная книга инициализирована | N/A |
| 29 | `POWERED DOWN` | Модуль выключается | AT+QPOWD |
| 30–37 | `+CGEV: ...` | PDP события | AT+CGEREP=2,1 |
| 38 | `+USIM: 0` | Используется SIM | N/A |
| 39 | `+USIM: 1` | Используется USIM | N/A |

---

### 14.7 Кодировки SMS

SMS поддерживает три кодировки (3GPP TS 23.038):
- **GSM 7-bit** — основной алфавит (до 160 символов)
- **8-bit data** — бинарные данные (до 140 байт)
- **UCS2 (16-bit)** — Unicode (до 70 символов)

Кодировка определяется DCS (Data Coding Scheme) в AT+CSMP.

При `AT+CMGF=1` (Text режим) + `AT+CSCS` определяет метод ввода/вывода:
- `AT+CSCS="GSM"` + DCS GSM 7-bit → ввод/вывод GSM символов
- `AT+CSCS="IRA"` + DCS GSM 7-bit → конвертация IRA↔GSM
- `AT+CSCS="UCS2"` + DCS GSM 7-bit → hex-строка UCS2

---

### 14.8 Коды завершения вызова (AT+CEER)

**Location ID:**
| ID | Значение |
|----|----------|
| 0 | CS internal cause |
| 1 | CS network cause |
| 2 | CS network reject |
| 3 | PS internal cause |
| 4 | PS network cause |
| 5 | PS LTE cause |
| 6 | PS LTE local cause |

**CS Internal Cause (примеры):**
| Код | Значение |
|-----|----------|
| -1 | No cause information (default) |
| 0 | Phone is offline |
| 21 | No service available |
| 25 | Network release, no reason given |
| 29 | Client ended call |
| 34 | UIM not present |

**CS Network Cause (примеры):**
| Код | Значение |
|-----|----------|
| 1 | Unassigned number |
| 17 | User busy |
| 19 | User alerting, no answer |
| 21 | Call rejected |
| 38 | Network out of order |

**PS LTE Cause (примеры):**
| Код | Значение |
|-----|----------|
| 27 | Missing or unknown APN |
| 29 | User authentication failed |
| 30 | Activation rejected by Servicing GW |

---

## Быстрый справочник — Основные команды

### Инициализация модуля

```
AT                          // Проверка связи
AT+CMEE=1                   // Включить числовые коды ошибок
AT+CREG=2                   // Регистрация сети с LAC/CI
AT+CGREG=2                  // GPRS регистрация с LAC/CI
AT+CEREG=2                  // LTE регистрация с LAC/CI
AT+CSQ                      // Уровень сигнала
AT+CIMI                     // IMSI
AT+CGSN                     // IMEI
AT+CGMR                     // Версия прошивки
```

### Управление SIM и PIN

```
AT+CPIN?                    // Статус PIN
AT+CPIN=1234                // Ввод PIN
AT+CIMI                     // IMSI
AT+QSIMSTAT=1               // URC для состояния SIM
```

### Сеть и оператор

```
AT+COPS?                    // Текущий оператор
AT+COPS=?                   // Список доступных сетей
AT+CSQ                      // RSSI
AT+QCSQ                     // Расширенный RSSI
AT+QNWINFO                  // Технология + канал
```

### PDP и передача данных

```
AT+CGDCONT=1,"IP","internet"    // Настройка APN
AT+CGACT=1,1                    // Активация PDP
AT+CGPADDR=1                    // Получить IP адрес
AT+CGACT=0,1                    // Деактивация PDP
```

### SMS

```
AT+CMGF=1                   // Text режим
AT+CMGS="+79991234567"      // Отправка SMS
> Текст сообщения<Ctrl-Z>
AT+CNMI=2,1                 // URC при входящем SMS
AT+CMGL="ALL"               // Список всех SMS
AT+CMGR=1                   // Чтение SMS #1
AT+CMGD=1,4                 // Удалить все SMS
```

### Голосовые вызовы

```
ATD+79991234567;            // Исходящий голосовой
ATA                         // Ответить на вызов
ATH                         // Завершить вызов
AT+CLCC                     // Список активных вызовов
AT+CLIP=1                   // Включить АОН
AT+CRC=1                    // Расширенный RING
```

### Аудио

```
AT+CLVL=3                   // Громкость 3 (из 5)
AT+CMUT=1                   // Отключить микрофон
AT+QAUDMOD=0                // Режим handset
AT+VTS=5                    // Отправить DTMF "5"
```

### Аппаратное управление

```
AT+CCLK?                    // Текущее время RTC
AT+QADC=0                   // Прочитать ADC0
AT+CBC                      // Заряд батареи
AT+QSCLK=1                  // Включить sleep mode
AT+QPOWD=1                  // Нормальное выключение
```

---

## Аббревиатуры

| Аббревиатура | Расшифровка |
|--------------|-------------|
| 3GPP | 3rd Generation Partnership Project |
| ACDB | Audio Calibration Database |
| ADC | Analog-to-Digital Converter |
| APN | Access Point Name |
| DCS | Data Coding Scheme |
| DTMF | Dual Tone Multi Frequency |
| EPS | Evolved Packet System |
| GPRS | General Packet Radio Service |
| GPIO | General-Purpose Input/Output |
| IMEI | International Mobile Equipment Identity |
| IMSI | International Mobile Subscriber Identity |
| LTE | Long Term Evolution |
| MCC | Mobile Country Code |
| MNC | Mobile Network Code |
| NITZ | Network Identity and Time Zone |
| PCM | Pulse Code Modulation |
| PDP | Packet Data Protocol |
| PIN | Personal Identification Number |
| PLMN | Public Land Mobile Network |
| PPP | Point to Point Protocol |
| PUK | Personal Identification Number Unlock Key |
| QoS | Quality of Service |
| RTC | Real Time Clock |
| SMS | Short Message Service |
| TTS | Text To Speech |
| UAC | USB Audio Class |
| UCS2 | Unicode |
| UFS | User File System |
| UMTS | Universal Mobile Telecommunications System |
| URC | Unsolicited Result Code |
| USSD | Unstructured Supplementary Service Data |
| VoLTE | Voice over LTE |
| WCDMA | Wideband Code Division Multiple Access |
