---
type: reference
title: "EC2x&EG2x&EG9x&EM05 Series QuecCell Application Note"
created: 2026-05-10
updated: 2026-05-10
status: active
tags:
  - quectel
  - ec25
  - queccell
  - cell-info
  - band-scan
  - at-commands
  - rsrp
  - rsrq
source: "quectel_ec2xeg2xeg9xem05_series_queccell_application_note_v1-2.pdf"
links: []
---

# EC2x&EG2x&EG9x&EM05 Series QuecCell Application Note

**Версия:** 1.2  
**Дата:** 2026-03-30  
**Применимые модули:** EC20, EC21, EC25, EG21-G, EG25-G, EG91, EG95, EM05

---

## 1. Обзор QuecCell

**QuecCell** — проприетарная функция Quectel для получения детальной информации о базовых станциях (ячейках сети). Позволяет:

- Получать информацию об обслуживающей ячейке (`AT+QENG="servingcell"`)
- Получать информацию о соседних ячейках (`AT+QENG="neighbourcell"`)
- Выполнять сканирование диапазонов (`AT+QOPS`)
- Настраивать параметры сканирования (`AT+QOPSCFG`)

Поддерживаемые стандарты: **GSM, WCDMA, LTE, TD-SCDMA, CDMA, SRLTE**

---

## 2. AT-команды QuecCell

### 2.1 AT+QENG — Информация об обслуживающей ячейке и соседних ячейках

**Максимальное время ответа:** 300 мс  
**Эффект:** немедленный

#### Синтаксис

```
AT+QENG="servingcell"       // Обслуживающая ячейка
AT+QENG="neighbourcell"     // Соседние ячейки
AT+QENG="3gcomm"            // 3G-общие данные (только WCDMA)
```

---

#### 2.1.1 Обслуживающая ячейка: AT+QENG="servingcell"

**Формат ответа зависит от стандарта и состояния:**

**В состоянии SEARCH/LIMSRV (нет подключения к сети):**
```
+QENG: "servingcell","<state>"
```

**GSM (NOCONN/CONNECT):**
```
+QENG: "servingcell","<state>","GSM",<mcc>,<mnc>,<lac>,<cellid>,<bsic>,<arfcn>,<band>,<rxlev>,<txpwr>,<rla>,<drx>,<c1>,<c2>,<gprs>,<tch>,<ts>,<ta>,<maio>,<hsn>,<rxlevsub>,<rxlevfull>,<rxqualsub>,<rxqualfull>,<voicecodec>
```

**WCDMA (NOCONN):**
```
+QENG: "servingcell","NOCONN","WCDMA",<mcc>,<mnc>,<lac>,<cellid>,<uarfcn>,<psc>,<rac>,<rscp>,<ecio>,<phych>,<sf>,<slot>,<speech_code>,<comMode>
```

**WCDMA (CONNECT):**
```
+QENG: "servingcell","CONNECT","WCDMA",<mcc>,<mnc>,<lac>,<cellid>,<uarfcn>,<psc>,<rac>,<rscp>,<ecio>,<phych>,<sf>,<slot>,<speech_code>,<comMode>
```

**LTE (NOCONN):**
```
+QENG: "servingcell","NOCONN","LTE",<is_tdd>,<mcc>,<mnc>,<cellid>,<pcid>,<earfcn>,<freq_band_ind>,<ul_bandwidth>,<dl_bandwidth>,<tac>,<rsrp>,<rsrq>,<rssi>,<sinr>,<srxlev>
```

**LTE (CONNECT):**
```
+QENG: "servingcell","CONNECT","LTE",<is_tdd>,<mcc>,<mnc>,<cellid>,<pcid>,<earfcn>,<freq_band_ind>,<ul_bandwidth>,<dl_bandwidth>,<tac>,<rsrp>,<rsrq>,<rssi>,<sinr>,<srxlev>,<txpwr>
```

---

#### Параметры AT+QENG="servingcell"

| Параметр | Тип | Описание |
|----------|-----|----------|
| `<state>` | string | Состояние: "SEARCH" / "LIMSRV" / "NOCONN" / "CONNECT" |
| `<rat>` | string | Стандарт радиодоступа: "GSM" / "WCDMA" / "LTE" / "TDS" / "CDMA" / "SRLTE" |
| `<mcc>` | int | Mobile Country Code (код страны, DEC) |
| `<mnc>` | int | Mobile Network Code (код сети, DEC) |
| `<lac>` | hex | Location Area Code (GSM/WCDMA) |
| `<tac>` | hex | Tracking Area Code (LTE) |
| `<cellid>` | hex | Cell ID |
| `<bsic>` | int | Base Station Identity Code (только GSM) |
| `<arfcn>` | int | Absolute Radio Frequency Channel Number (GSM) |
| `<uarfcn>` | int | UTRA Absolute RF Channel Number (WCDMA) |
| `<earfcn>` | int | E-UTRA Absolute RF Channel Number (LTE) |
| `<band>` | string | Рабочий диапазон (GSM: "GSM850"/"GSM900"/etc.) |
| `<psc>` | int | Primary Scrambling Code (WCDMA) |
| `<pcid>` | int | Physical Cell ID (LTE) |
| `<rscp>` | int | Received Signal Code Power (WCDMA), дБм |
| `<rsrp>` | int | Reference Signal Received Power (LTE), дБм (3GPP TS 36.214) |
| `<rsrq>` | int | Reference Signal Received Quality (LTE), дБ |
| `<rssi>` | int | Received Signal Strength Indicator, дБм |
| `<sinr>` | int | Signal to Interference+Noise Ratio (LTE) |
| `<ecio>` | int | Ec/Io (WCDMA) |
| `<srxlev>` | int | Cell selection criterion (LTE) |
| `<is_tdd>` | string | Дуплекс: "TDD" / "FDD" |
| `<freq_band_ind>` | int | Индекс частотного диапазона LTE |
| `<ul_bandwidth>` | int | UL полоса: 0=1.4M/1=3M/2=5M/3=10M/4=15M/5=20M |
| `<dl_bandwidth>` | int | DL полоса: 0=1.4M/1=3M/2=5M/3=10M/4=15M/5=20M |
| `<txpwr>` | int | Мощность передатчика, дБм |
| `<rxlev>` | int | Уровень принятого сигнала (GSM) |
| `<rac>` | hex | Routing Area Code (WCDMA) |

---

#### 2.1.2 Соседние ячейки: AT+QENG="neighbourcell"

**Формат ответа:**

**Intra-LTE (та же частота):**
```
+QENG: "neighbourcell intra","LTE",<earfcn>,<pcid>,<rsrq>,<rsrp>,<rssi>,<sinr>,<srxlev>,<cell_resel_priority>,<s_non_intra_search>,<thresh_serving_low>,<s_intra_search>
```

**Inter-LTE (другие частоты LTE):**
```
+QENG: "neighbourcell inter","LTE",<earfcn>,<pcid>,<rsrq>,<rsrp>,<rssi>,<sinr>,<srxlev>,<cell_resel_priority>,<threshX_low>,<threshX_high>
```

**GSM-соседи:**
```
+QENG: "neighbourcell","GSM",<arfcn>,<bsic>,<rssi>,<c1>,<c2>,<cell_resel_priority>,<thresh_gsm_low>,<thresh_gsm_high>,<ncc_permitted>
```

**WCDMA-соседи:**
```
+QENG: "neighbourcell","WCDMA",<uarfcn>,<psc>,<rscp>,<ecno>,<cell_resel_priority>,<thresh_Xhigh>,<thresh_Xlow>
```

---

#### 2.1.3 3G Common Info: AT+QENG="3gcomm"

Доступно только в WCDMA-режиме.

```
+QENG: "3gcomm",<RRCState>,<UL_DPCH_Pwr>,<DL_DPCH_Pwr>,<DL_DPCH_Qual>,<UE_Tx_Pwr>,<UE_Rx_Pwr1>,<UE_Rx_Pwr2>
```

---

#### Примеры AT+QENG="servingcell"

**Режим SEARCH (нет сети):**
```
AT+QENG="servingcell"
+QENG: "servingcell","SEARCH"
OK
```

**GSM NOCONN:**
```
AT+QENG="servingcell"
+QENG: "servingcell","NOCONN","GSM",460,01,3531,C955,33,519,"DCS1800",27,,,,3,5,1,7,0,0,0,0,27,27,1,1,0
OK
```

**LTE CONNECT:**
```
AT+QENG="servingcell"
+QENG: "servingcell","CONNECT","LTE","FDD",460,01,1A2D003,275,100,1,3,3,B8A,-88,-9,-63,21,45,24
OK
```

**Пример AT+QENG="neighbourcell" (LTE):**
```
AT+QENG="neighbourcell"
+QENG: "neighbourcell intra","LTE",100,275,-9,-88,-63,21,45,2,10,4,10
+QENG: "neighbourcell inter","LTE",1300,209,-11,-95,-68,14,-22,2,4,6
+QENG: "neighbourcell","GSM",519,33,-69,,,1,0,2,255
+QENG: "neighbourcell","WCDMA",10688,387,-80,-7,1,6,4
OK
```

---

### 2.2 AT+QOPSCFG — Настройка ручного сканирования диапазонов

**Максимальное время ответа:** 300 мс

#### 2.2.1 AT+QOPSCFG="scancontrol" — Настройка диапазонов для сканирования

```
AT+QOPSCFG="scancontrol"[,<RAT>[,<GW_band>,<LTE_band>,<TDS_band>]]
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<RAT>` | 0=2G / 1=3G / 2=4G / 3=2G+3G+4G |
| `<GW_band>` | Hex-маска диапазонов GSM+WCDMA (0=без изменений, default: 0xFFFFFFFFBFFFFFFF) |
| `<LTE_band>` | Hex-маска диапазонов LTE (0=без изменений, default: 0x7FF5BDF3FFF) |
| `<TDS_band>` | Hex-маска диапазонов TD-SCDMA, диапазон 0x00–0x3F |

**Характеристики:** Немедленный эффект, конфигурация **не сохраняется**.

#### 2.2.2 AT+QOPSCFG="displayrssi" — Отображение RSSI в LTE

```
AT+QOPSCFG="displayrssi",<enable>
```

- `<enable>`: 1=включить / 0=отключить отображение RSSI в результатах LTE-сканирования
- Не сохраняется

#### 2.2.3 AT+QOPSCFG="displaybw" — Отображение полосы пропускания в LTE

```
AT+QOPSCFG="displaybw",<enable>
```

- `<enable>`: 1=включить / 0=отключить отображение BW в результатах LTE-сканирования
- Не сохраняется

#### 2.2.4 AT+QOPSCFG="guard_timer" — Максимальная длительность сканирования

```
AT+QOPSCFG="guard_timer"[,<time>]
```

**Параметры:**

| Параметр | Описание |
|----------|----------|
| `<time>` | Максимальная длительность сканирования, сек. Диапазон: 0–500. По умолчанию: 180 |

**Характеристики:**
- Максимальное время ответа: 300 мс
- **Конфигурация сохраняется автоматически**
- Эффект после перезагрузки модуля

---

### 2.3 AT+QOPS — Сканирование диапазонов

**Тип команды:** Execution command

```
AT+QOPS
```

Запускает сканирование диапазонов. Перечисляет доступные сети для всех соседних ячеек.

**Ответ для 2G:**
```
+QOPS: <oper_in_string>,<oper_in_short_string>,<oper_in_number>
<index>,<RAT>,<freq>,<lac>,<ci>,<bsic>,<rxlev>,<c1>,<cba>,<is_gprs_support>
[...]
OK
```

**Ответ для 3G:**
```
+QOPS: <oper_in_string>,<oper_in_short_string>,<oper_in_number>
<index>,<RAT>,<freq>,<psc>,<lac>,<ci>,<rscp>,<ecno>,<cba>
[...]
OK
```

**Ответ для 4G:**
```
+QOPS: <oper_in_string>,<oper_in_short_string>,<oper_in_number>
<index>,<RAT>,<freq>,<pci>,<tac>,<ci>,<rsrp>,<rsrq>,<cba>
[...]
OK
```

**Параметры AT+QOPS:**

| Параметр | Описание |
|----------|----------|
| `<oper_in_string>` | Имя оператора (полное) |
| `<oper_in_short_string>` | Краткое имя оператора |
| `<oper_in_number>` | Номер оператора (MCC+MNC) |
| `<index>` | Порядковый номер ячейки в результатах |
| `<RAT>` | "2G" / "3G" / "4G" |
| `<freq>` | ARFCN или UARFCN ячейки (DEC) |
| `<lac>` | Location Area Code (HEX) |
| `<ci>` | Cell ID (HEX) |
| `<bsic>` | Base Station Identity Code (DEC, только GSM) |
| `<rxlev>` | Уровень RX (DEC, только GSM) |
| `<c1>` | Критерий выбора ячейки (DEC, только GSM) |
| `<cba>` | Cell Bar Access: 0=незаблокирована / 1=заблокирована |
| `<is_gprs_support>` | 0=GPRS не поддерживается / 1=GPRS поддерживается (только GSM) |
| `<psc>` | Primary Scrambling Code (DEC, только WCDMA) |
| `<rscp>` | Received Signal Code Power (DEC, только WCDMA) |
| `<ecno>` | Индикатор качества сети (DEC, только WCDMA) |
| `<pci>` | Physical Cell ID (DEC, только LTE) |
| `<tac>` | Tracking Area Code (DEC, только LTE) |
| `<rsrp>` | Reference Signal Received Power (только LTE) |
| `<rsrq>` | Reference Signal Received Quality (только LTE) |

**Важные примечания:**
1. AT+QOPS работает **только в режиме RRC Idle**. Трафик данных, SMS или голосовые вызовы приостановят процесс до освобождения RRC-состояния или таймаута.
2. Перед сканированием настроить режим сети и конкретные диапазоны через `AT+QOPSCFG="scancontrol"`.
3. Фоновые сервисы Linux могут непрерывно взаимодействовать с сетью, что может помешать AT+QOPS и вызвать ожидание таймаута (обычно 3–4 минуты).
4. CS/PS-сервисы имеют более высокий приоритет, чем AT+QOPS — они не будут прерваны.

---

## 3. Примеры сканирования

### Пример 1: Сканирование всех диапазонов 2G

```
AT+QOPSCFG="scancontrol",0      // Настроить сканирование всех диапазонов 2G
OK
AT+QOPS                          // Запустить сканирование
+QOPS: "CHINA MOBILE","CMCC","46000"
1,"2G",16,550B,D89,16,35,27,0,1
2,"2G",124,550B,3A40,20,80,1,0,1
...
+QOPS: "CHN-UNICOM","UNICOM","46001"
1,"2G",234,5504,56E3,27,44,12,0,1
2,"2G",536,6254,7F62,13,70,1,0,1
...
OK
```

### Пример 2: Сканирование всех диапазонов 3G

```
AT+QOPSCFG="scancontrol",1
OK
AT+QOPS
+QOPS: "CHN-UNICOM","UNICOM","46001"
1,"3G",10688,5,D5D6,8055189,-109,27,0
OK
```

### Пример 3: Сканирование всех диапазонов 4G

```
AT+QOPSCFG="scancontrol",2
OK
AT+QOPS
+QOPS: "CHINA MOBILE","CMCC","46000"
1,"4G",38950,206,550B,F2D4A42,-72,-11,0
2,"4G",39148,206,550B,F2D4A44,-73,-12,0
3,"4G",1300,121,550B,5C4EF2D,-99,-17,0
4,"4G",38400,121,550B,5C4EF01,-99,-16,0
5,"4G",3683,121,550B,5C4EF29,-99,-11,0
6,"4G",38098,428,550B,F48330E,-112,-20,0
7,"4G",1425,116,550B,80A61AA,-118,-25,0
+QOPS: "CHN-CT","CT","46011"
1,"4G",100,466,691D,DD8A30B,-75,-11,0
2,"4G",1850,314,691D,690843E,-88,-12,0
+QOPS: "CHN-UNICOM","UNICOM","46001"
1,"4G",1650,465,550C,5A29C0B,-78,-10,0
OK
```

### Пример 4: Сканирование конкретного LTE Band1

```
AT+QOPSCFG="scancontrol",2,0,1,0    // Только LTE Band1 (маска 1)
OK
AT+QOPS
+QOPS: "CHN-CT","CT","46011"
1,"4G",100,466,691D,DD8A30B,-74,-12,0
OK
```

### Пример 5: Сканирование с отображением RSSI

```
AT+QOPSCFG="displayrssi",1          // Включить отображение RSSI
OK
AT+QOPSCFG="scancontrol",2,0,1,0    // LTE Band1
OK
AT+QOPS
+QOPS: "CHN-CT","CT","46011"
1,"4G",100,466,691D,DD8A30B,-71,-11,-40,0   // RSSI = -40 дБм
OK
```

---

## 4. FAQ

**Q: В чём разница между `AT+QENG="neighbourcell"` и `AT+QOPS`? Почему `neighbourcell` возвращает результат немедленно, а `AT+QOPS` — дольше?**

A: `AT+QENG="neighbourcell"` сообщает информацию о соседних ячейках, которые периодически измеряются модулем в режиме RRC Idle. Дополнительное сканирование не требуется. `AT+QOPS` выполняет частотное сканирование по всем включённым диапазонам и RAT — это занимает время.

**Q: Почему все ячейки в `AT+QENG="neighbourcell"` принадлежат одному оператору?**

A: Частотная информация о соседних ячейках передаётся через SIB-сообщения (SIB3, SIB4, SIB5, SIB6, SIB7). Сеть транслирует только информацию о своих ячейках. Для получения ячеек других операторов — использовать `AT+QOPS`.

**Q: Можно ли получить Cell ID через `AT+QENG="neighbourcell"`?**

A: Нет. Для этого необходимо декодирование SIB1, что `neighbourcell` не делает. Используйте `AT+QOPS`.

**Q: Влияет ли PPP/WWAN соединение на `AT+QOPS`?**

A: Да. При наличии IP-трафика RRC перейдёт в состояние CONNECTED. AT+QOPS будет ждать завершения передачи или таймаута.

**Q: Прервёт ли AT+QOPS передачу данных, SMS или вызовы?**

A: Нет. CS/PS-сервисы имеют более высокий приоритет.

---

## 5. Сокращения

| Аббревиатура | Расшифровка |
|-------------|-------------|
| ARFCN | Absolute Radio Frequency Channel Number |
| BSIC | Base Station Identity Code |
| CDMA | Code Division Multiple Access |
| DL | Downlink |
| EARFCN | E-UTRA Absolute Radio Frequency Channel Number |
| E-UTRA | Evolved Universal Terrestrial Radio Access |
| GPRS | General Packet Radio Service |
| GSM | Global System for Mobile Communication |
| HEX | Hexadecimal |
| IP | Internet Protocol |
| LTE | Long-Term Evolution |
| MCC | Mobile Country Code |
| MNC | Mobile Network Code |
| PSC | Primary Scrambling Code |
| RAT | Radio Access Technology |
| RSCP | Received Signal Code Power |
| RSRP | Reference Signal Received Power |
| RSRQ | Reference Signal Received Quality |
| RSSI | Received Signal Strength Indicator |
| SINR | Signal to Interference+Noise Ratio |
| SIB | System Information Block |
| TAC | Tracking Area Code |
| WCDMA | Wideband Code Division Multiple Access |
