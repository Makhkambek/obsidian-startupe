---
type: research
title: EC2x&EG9x&EG2x-G&EM05 Series IMS Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, ims, volte, mbn, sip, srvcc, dtmf, emergency-call]
source: quectel_ec2xeg9xeg2x-gem05_series_ims_application_note_v1-0.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG9x&EG2x-G&EM05 Series IMS Application Note

Версия 1.0, дата: 2021-09-23. Применимые модули: EC21, EC25, EC20-CE, EG91, EG95, EG21-G, EG25-G, EM05 Series.

## 1. Введение в IMS и MBN

### 1.1 MBN (Modem Configuration Binary)

MBN-файл — это бинарный файл конфигурации модема, содержащий:
- NV Items (Non-Volatile параметры)
- EFS file lists (списки файлов встроенной файловой системы)
- Trailer Record (трейлер записи)

MBN читается при инициализации модуля. Делится на 3 области. Поддерживается максимум **25 MBN-файлов**.

**Типы MBN:**
- **ROW MBN** (general) — общий, без привязки к оператору, APN = null
- **Operator MBN** — для VoLTE/сертификации конкретного оператора

**Автоматический выбор MBN:** на основе IMSI SIM-карты; при отсутствии подходящего — используется ROW MBN.

### 1.2 IMS (IP Multimedia Subsystem)

IMS — подсистема для передачи аудио, видео, текста через PS-домен (LTE). VoLTE использует IMS как транспорт голоса. IMS также поддерживает:
- SMS over IMS
- Emergency Call (экстренный вызов)
- DTMF
- SRVCC (переход голоса с IMS на CS-домен)

### 1.3 Процесс регистрации IMS (3 фазы)

```
Фаза 1: LTE Attach
  → QCI=9 (интернет)
  → IMSVoPS=1 (оператор поддерживает голос через IMS)

Фаза 2: IMS PDN Connectivity
  → QCI=5 (SIP-сигналинг)

Фаза 3: IMS AKA (аутентификация)
  → SIP REGISTER →
  ← 401 UNAUTHORIZED (с challenge) ←
  → SIP REGISTER (с AKA-ответом) →
  ← 200 OK ←
```

### 1.4 VoLTE (голосовой вызов)

```
UE → SIP INVITE →
← 100 TRYING ←
← 183 SESSION_PROGRESS (с SDP) ←
→ PRACK →
← 200 OK (PRACK) ←
→ UPDATE →
← 200 OK (UPDATE) ←
← 180 RINGING ←
← 200 OK (принято) ←
→ ACK →
[медиапоток RTP]
→ BYE →
← 200 OK ←
```

### 1.5 SMS over IMS

```
SIP REGISTER с тегом "+g.3gpp.smsip"
→ SIP MESSAGE (Content-Type: application/vnd.3gpp.sms)
```

### 1.6 Emergency Call (экстренный вызов)

```
ATD911; (или другой экстренный номер)
→ RRC Connection
→ PDN Connectivity (APN=sos)
→ IMS SIP REGISTER (emergency)
→ SIP INVITE (Request-URI: urn:service:sos, SDP)
```

### 1.7 DTMF

- Поддерживается только **RFC 2833** (RTP event)
- Out-of-band SIP INFO и In-band PCM — не поддерживаются
- RFC 2833 передаёт DTMF-тоны как специальные RTP-пакеты с event payload

### 1.8 SRVCC (Single Radio Voice Call Continuity)

Перенос голосового вызова с IMS/LTE на CS-домен (UTRAN/GERAN). 7 шагов:
1. Согласование возможностей SRVCC в SIP-сессии
2. Измерение сигнала соседних ячеек
3. eNB инициирует handover
4. MME направляет SRVCC запрос в MSC
5. UE переходит в UTRAN/GERAN
6. SIP-сессия переносится на CS-звонок
7. Завершение переноса, RTP-поток прекращается

---

## 2. AT-команды

### 2.1 AT+QCFG="ims" — Конфигурация IMS

Управляет режимом IMS и возможностью VoLTE.

```
AT+QCFG="ims"[,<IMS_conf>[,<VoLTE_cap>]]
```

**Параметры:**

| Параметр | Значения |
|----------|----------|
| `<IMS_conf>` | 0 = Определяется MBN-файлом (по умолчанию) |
| | 1 = Принудительно включить IMS |
| | 2 = Принудительно отключить IMS |
| `<VoLTE_cap>` | 0 = VoLTE отключен |
| | 1 = VoLTE включен |

**Характеристики:** вступает в силу после перезагрузки; конфигурация сохраняется автоматически.

**Пример:**
```
AT+QCFG="ims"          // Запрос текущих настроек
+QCFG: "ims",0,1
OK

AT+QCFG="ims",1,1      // Принудительно включить IMS и VoLTE
OK
// Требуется перезагрузка
```

---

### 2.2 AT+QMBNCFG="List" — Список MBN-файлов

```
AT+QMBNCFG="List"
```

**Ответ:**
```
+QMBNCFG: "List",<index>,<selected>,<activated>,<MBN_name>,<version>,<release_date>
[...]
OK
```

**Параметры ответа:**

| Параметр | Описание |
|----------|----------|
| `<index>` | Порядковый номер MBN |
| `<selected>` | 0 = не выбран, 1 = выбран |
| `<activated>` | 0 = не активирован, 1 = активирован |
| `<MBN_name>` | Имя MBN-файла |
| `<version>` | Версия MBN |
| `<release_date>` | Дата релиза MBN |

**Максимальное время ответа:** 30 секунд.

**Пример:**
```
AT+QMBNCFG="List"
+QMBNCFG: "List",0,1,1,"ROW_Commercial",0x05010800,201801051
OK
```

---

### 2.3 AT+QMBNCFG="Select" — Выбор MBN-файла

```
AT+QMBNCFG="Select",<MBN_name>
```

**Параметр:** `<MBN_name>` — строка, имя MBN-файла.

**Характеристики:** вступает в силу после перезагрузки; сохраняется автоматически.

**Пример:**
```
AT+QMBNCFG="Select","ROW_Commercial"
OK
// Требуется перезагрузка
```

---

### 2.4 AT+QMBNCFG="Deactivate" — Деактивация MBN

Деактивирует текущий активный MBN-файл.

```
AT+QMBNCFG="Deactivate"
```

**Максимальное время ответа:** 300 мс. Вступает в силу после перезагрузки.

**Пример:**
```
AT+QMBNCFG="List"
+QMBNCFG: "List",0,1,1,"ROW_Commercial",0x05010800,201801051
OK
AT+QMBNCFG="Deactivate"
OK
AT+QMBNCFG="List"
+QMBNCFG: "List",0,0,0,"ROW_Commercial",0x05010800,201801051
OK
```

---

### 2.5 AT+QMBNCFG="AutoSel" — Автоматический выбор MBN

```
AT+QMBNCFG="AutoSel"[,<enable>]
```

**Параметр `<enable>`:**
- `0` = Отключить автовыбор
- `1` = Включить автовыбор

**Примечания:**
1. При включении — MBN выбирается автоматически по IMSI (U)SIM-карты
2. Если включено, но нет подходящего MBN — модуль перезагрузится автоматически для выбора и активации

**Характеристики:** вступает в силу после перезагрузки; сохраняется автоматически.

---

### 2.6 AT+QMBNCFG="Delete" — Удаление MBN-файла

Удаляет указанный MBN-файл из EFS.

```
AT+QMBNCFG="Delete",<MBN_name>
```

Пример: `AT+QMBNCFG="Delete","ROW_Commercial"`

---

### 2.7 AT+QMBNCFG="Add" — Добавление MBN-файла

Файл должен быть предварительно загружен в UFS через AT+QFUPL.

```
AT+QMBNCFG="Add","<filename>"
```

**Параметр:** `<filename>` — строка, максимум 63 символа (например, "test.mbn").

**Пример (загрузка и добавление MBN):**
```
AT+QFUPL="test.mbn",9436
CONNECT
//Ввод MBN-файла размером 9436 байт
+QFUPL: 9436,657c
OK

AT+QMBNCFG="Add","test.mbn"
OK
```

---

### 2.8 AT+QMBNCFG="List_all" — Список PLMN в MBN

Запрашивает список PLMN, содержащихся в каждом MBN.

```
AT+QMBNCFG="List_all"
```

**Ответ:**
```
+QMBNCFG: "List_all",<index>,<selected>,<activated>,<MBN_name>,<version>,<release_date>,<PLMN_list>
```

**Пример:**
```
AT+QMBNCFG="List_all"
+QMBNCFG: "List_all",0,0,0,"ROW_Generic_3GPP",0x05010824,201806201,""
+QMBNCFG: "List_all",1,1,1,"OpenMkt-Commercial-CU",0x05011510,201911151,"460-01"
+QMBNCFG: "List_all",2,0,0,"OpenMkt-Commercial-CT",0x0501131C,201911141,"455-07"
+QMBNCFG: "List_all",3,0,0,"VoIte_OpenMkt-Commercial-CMCC",0x05012011,201904261,"460-00"
OK
```

---

## 3. Примеры сценариев

### 3.1 Ручная загрузка MBN-файла

```
AT+QMBNCFG="List"
OK                          // Нет MBN-файлов

AT+QFLST="*"
OK                          // Нет файлов в UFS

AT+QFUPL="test.mbn",9436
CONNECT
//Ввод файла размером 9436 байт
+QFUPL: 9436,657c
OK

AT+QFLST="*"
+QFLST: "test.mbn",9436
OK

AT+QMBNCFG="Add","test.mbn"
OK

AT+QMBNCFG="List"
+QMBNCFG: "List",0,0,0,"ROW_Commercial",0x05010800,201801051
// Файл добавлен, но не выбран и не активирован
OK

AT+QMBNCFG="Select","ROW_Commercial"
OK

AT+QMBNCFG="List"
+QMBNCFG: "List",0,1,0,"ROW_Commercial",0x05010800,201801051
// Выбран, но не активирован (нужна перезагрузка)
OK

// Перезагрузка модуля...

AT+QMBNCFG="List"
+QMBNCFG: "List",0,1,1,"ROW_Commercial",0x05010800,201801051
// Выбран и активирован
OK
```

### 3.2 Автоматический выбор MBN

```
AT+QMBNCFG="List"
+QMBNCFG: "List",0,0,0,"ROW_Commercial",0x05010800,201801051
OK

AT+QMBNCFG="Autosel"
+QMBNCFG: "Autosel",0        // Автовыбор отключен
OK

AT+QMBNCFG="Autosel",1       // Включить автовыбор
OK

// Ручная перезагрузка...
RDY
POWERED DOWN                 // Модуль перезагружается для активации MBN
RDY
+CPIN: READY
+QUSIM: 1
+QIND: SMS DONE

AT+QMBNCFG="List"
+QMBNCFG: "List",0,1,1,"ROW_Commercial",0x05010800,201801051
// Автоматически выбран и активирован
OK
```

---

## 4. Аббревиатуры

| Аббревиатура | Расшифровка |
|-------------|-------------|
| AKA | Authentication and Key Agreement |
| CS | Circuit Switched |
| DTMF | Dual Tone Multi Frequency |
| EFS | Embedded File System |
| EPS | Evolved Packet System |
| EUTRAN | Evolved Universal Terrestrial Radio Access Network |
| GERAN | GSM EDGE Radio Access Network |
| IMS | IP Multimedia Subsystem |
| IMSI | International Mobile Subscriber Identification Number |
| LTE | Long-Term Evolution |
| MBN | Modem Configuration Binary |
| MME | Mobility Management Entity |
| NAS | Non-Access-Stratum |
| NV | Non-Volatile |
| PCSCF | Proxy-Call Session Control Function |
| PDN | Public Data Networks |
| PLMN | Public Land Mobile Network |
| PS | Packet Switch |
| QCI | QoS Class Identifier |
| RRC | Radio Resource Control |
| RTP | Real-time Transport Protocol |
| SDP | Session Description Protocol |
| SIP | Session Initiation Protocol |
| SRVCC | Single Radio Voice Call Continuity |
| UE | User Equipment |
