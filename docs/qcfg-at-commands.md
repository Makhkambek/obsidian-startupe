---
type: reference
title: EC2x&EG2x&EG9x&EM05 Series QCFG AT Commands Manual v1.6
created: 2026-05-10
updated: 2026-05-10
status: complete
tags: [quectel, ec25, at-commands, qcfg, lte]
source: quectel_ec2xeg2xeg9xem05_series_qcfg_at_commands_manual_v1-6.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG2x&EG9x&EM05 Series QCFG AT Commands Manual v1.6

Производитель-специфичные конфигурационные AT-команды для серии модемов Quectel EC25/EC21/EG25/EG21/EG9x/EM05. Все команды используют синтаксис `AT+QCFG="<subcommand>"[,<params>]`.

## Общие принципы

- Запрос текущего значения: `AT+QCFG="<subcmd>"` (без параметров)
- Установка значения: `AT+QCFG="<subcmd>",<param>[,<param2>...]`
- Список всех поддерживаемых субкоманд: `AT+QCFG=?`
- Ошибки возвращаются как `ERROR` или `+CME ERROR: <err>`

---

## Глава 3. Serial Interface Commands (Интерфейс UART)

### 3.1. AT+QCFG="sleepind/level" — Sleep Indication GPIO Level

Настраивает активный уровень пина SLEEP_IND (индикация режима сна).

```
AT+QCFG="sleepind/level"[,<level>]
```

**Параметры:**
- `<level>`: 0 — активный низкий (по умолчанию); 1 — активный высокий

**Характеристики:** Вступает в силу немедленно. Конфигурация сохраняется автоматически.

---

### 3.2. AT+QCFG="wakeupin/level" — Wakeup Input GPIO Level

Настраивает активный уровень пина WAKEUP_IN для пробуждения модуля.

```
AT+QCFG="wakeupin/level"[,<level>]
```

**Параметры:**
- `<level>`: 0 — активный низкий; 1 — активный высокий (по умолчанию)

**Характеристики:** Вступает в силу немедленно. Конфигурация сохраняется автоматически.

---

### 3.3. AT+QCFG="urc/ri/ring" — RI Behavior When RING URC Is Reported

Настраивает поведение сигнала RI при поступлении входящего звонка.

```
AT+QCFG="urc/ri/ring"[,<ri_type>[,<pulse_duration>[,<pulse_count>]]]
```

**Параметры:**
- `<ri_type>`: `"off"` — нет сигнала RI; `"pulse"` — пульсирующий; `"always"` — постоянный низкий
- `<pulse_duration>`: 1–2000 мс (длительность импульса), по умолчанию 120 мс
- `<pulse_count>`: 1–5 (количество импульсов), по умолчанию 1

**Характеристики:** Вступает в силу немедленно. Конфигурация сохраняется автоматически.

---

### 3.4. AT+QCFG="urc/ri/smsincoming" — RI Behavior When Incoming SMS URC Is Reported

Настраивает поведение RI при получении SMS.

```
AT+QCFG="urc/ri/smsincoming"[,<ri_type>[,<pulse_duration>]]
```

**Параметры:**
- `<ri_type>`: `"off"` — нет сигнала RI; `"pulse"` — пульсирующий (по умолчанию); `"always"` — постоянный низкий
- `<pulse_duration>`: 1–2000 мс, по умолчанию 120 мс

---

### 3.5. AT+QCFG="urc/ri/other" — RI Behavior When Other URCs Are Reported

Настраивает поведение RI для всех прочих URC.

```
AT+QCFG="urc/ri/other"[,<ri_type>[,<pulse_duration>]]
```

**Параметры:** аналогично 3.4.

---

### 3.6. AT+QCFG="risignaltype" — RI Signal Output Carrier

Выбирает физический носитель сигнала RI (UART или USB).

```
AT+QCFG="risignaltype"[,<ri_signal_type>]
```

**Параметры:**
- `<ri_signal_type>`: `"respective"` — RI выводится на соответствующий порт; `"physical"` — RI выводится на физический RI-пин UART

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 3.7. AT+QCFG="urc/delay" — Delay URC Indication

Задаёт задержку перед выдачей URC после завершения AT-команды.

```
AT+QCFG="urc/delay"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить (по умолчанию); 1 — включить (задержка 100 мс)

---

### 3.8. AT+QCFG="urc/cache" — Enable/Disable URC Cache

Управляет кэшированием URC в режиме сна.

```
AT+QCFG="urc/cache"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить

---

### 3.9. AT+QCFG="urc/poweron" — Output URC When Powering On

Управляет выдачей URC при включении питания.

```
AT+QCFG="urc/poweron"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — не выдавать URC при включении; 1 — выдавать

---

### 3.10. AT+QCFG="divctl" — Enable/Disable Diversity Antenna

Включает/выключает антенну приёмного разнообразия.

```
AT+QCFG="divctl"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить (по умолчанию)

**Характеристики:** Вступает в силу немедленно. Конфигурация сохраняется автоматически.

---

### 3.11. AT+QCFG="bootup" — Set Bootup Mode

Задаёт режим загрузки модуля.

```
AT+QCFG="bootup"[,<mode>]
```

**Параметры:**
- `<mode>`: 0 — нормальная загрузка; 1 — загрузка в режиме обновления прошивки

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 3.12. AT+QCFG="ppp/sleep_ri" — Configure RI When Entering PPP Sleep Mode

Настраивает сигнал RI при переходе в режим сна PPP.

```
AT+QCFG="ppp/sleep_ri"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить

---

### 3.13. AT+QCFG="urc/ri/pin" — Select URC RI Pin

Выбирает пин для вывода сигнала RI при URC.

```
AT+QCFG="urc/ri/pin"[,<ri_pin>]
```

**Параметры:**
- `<ri_pin>`: `"uart1_ri"` — UART1 RI; `"dtr"` — DTR pin

---

### 3.14. AT+QCFG="icf" — Configure UART Character Framing

Настраивает параметры кадрирования символов UART.

```
AT+QCFG="icf"[,<format>[,<parity>]]
```

**Параметры:**
- `<format>`: 1 — 8 data, 2 stop, no parity; 2 — 8 data, 1 stop, 1 parity; 3 — 8 data, 1 stop, no parity (по умолчанию); 4 — 7 data, 2 stop, no parity; 5 — 7 data, 1 stop, 1 parity; 6 — 7 data, 1 stop, no parity
- `<parity>`: 0 — Odd; 1 — Even; 2 — Mark; 3 — Space

**Характеристики:** Вступает в силу после перезагрузки.

---

### 3.15. AT+QCFG="urcdelay" — Configure Delay Time of URC Output

Задаёт задержку вывода URC относительно окончания ответа AT.

```
AT+QCFG="urcdelay"[,<urcdelay>]
```

**Параметры:**
- `<urcdelay>`: 0–1000 мс

---

### 3.16. AT+QCFG="fast/poweroff" — Enable/Disable Fast Power Off

Управляет функцией быстрого отключения питания.

```
AT+QCFG="fast/poweroff"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 3.17. AT+QCFG="sleep/datactrl" — Configure Control Method for Entering Sleep Mode via Data Transfer

Задаёт метод управления входом в режим сна через передачу данных.

```
AT+QCFG="sleep/datactrl"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — не входить в сон при передаче данных; 1 — входить в сон

---

### 3.18. AT+QCFG="rf/tuner_cfg" — Configure RF Tuner

Конфигурирует ВЧ-тюнер модуля.

```
AT+QCFG="rf/tuner_cfg"[,<tuner_id>[,<tuner_state>[,<tuner_cfg_str>]]]
```

---

### 3.19. AT+QCFG="mms_rec_control" — Enable/Disable Automatic MMS Reception

Управляет автоматическим получением MMS.

```
AT+QCFG="mms_rec_control"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить (по умолчанию)

---

### 3.20. AT+QCFG="urc_cause_support" — Enable/Disable Release Cause URC

Управляет URC с причиной отключения.

```
AT+QCFG="urc_cause_support"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить

---

## Глава 4. Audio Commands (Аудио)

### 4.1. AT+QCFG="tone/incoming" — Configure Tone of Incoming Call

Настраивает тон входящего звонка.

```
AT+QCFG="tone/incoming"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить генерацию тона; 1 — включить

---

### 4.2. AT+QCFG="pcmclk" — Configure PCM Clock

Настраивает частоту тактирования PCM интерфейса.

```
AT+QCFG="pcmclk"[,<clk>]
```

**Параметры:**
- `<clk>`: 0 — 256 kHz; 1 — 512 kHz; 2 — 1024 kHz; 3 — 2048 kHz

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 4.3. AT+QCFG="codec/powsave" — Configure Codec Power Save

Настраивает режим энергосбережения аудиокодека.

```
AT+QCFG="codec/powsave"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить

---

## Глава 5. Network Commands (Сеть)

### 5.1. AT+QCFG="gprsattach" — GPRS Attach Mode

Настраивает режим подключения GPRS при регистрации в сети.

```
AT+QCFG="gprsattach"[,<attachmode>]
```

**Параметры:**
- `<attachmode>`: 0 — подключение вручную; 1 — автоматическое подключение (по умолчанию)

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 5.2. AT+QCFG="nwscanmode" — Network Search Mode

Задаёт режим поиска сети.

```
AT+QCFG="nwscanmode"[,<scanmode>[,<effect>]]
```

**Параметры:**
- `<scanmode>`: 0 — автоматически (GSM+WCDMA+LTE); 1 — только GSM; 2 — только WCDMA; 3 — только LTE; 9 — только CDMA; 10 — только HDR; 13 — только CDMA+HDR
- `<effect>`: 0 — вступает в силу после перезагрузки; 1 — вступает в силу немедленно

---

### 5.3. AT+QCFG="servicedomain" — Service Domain

Задаёт домен обслуживания.

```
AT+QCFG="servicedomain"[,<service>[,<effect>]]
```

**Параметры:**
- `<service>`: 0 — только CS; 1 — только PS; 2 — CS+PS (по умолчанию)
- `<effect>`: 0 — после перезагрузки; 1 — немедленно

---

### 5.4. AT+QCFG="band" — Configure Band

Настраивает допустимые диапазоны частот для GSM/WCDMA/LTE.

```
AT+QCFG="band"[,<gsmbandval>,<wcdmabandval>,<ltebandval>[,<effect>]]
```

**Параметры (битовые маски):**
- `<gsmbandval>`: 0x1=GSM900, 0x2=GSM1800, 0x4=GSM850, 0x8=GSM1900, 0xF=все (по умолчанию)
- `<wcdmabandval>`: 0x1=B1, 0x2=B2, 0x4=B5, 0x10=B8, 0x40=B4, 0x80=B19, ... 0x7FFFFFFFFFFFFFFF=все
- `<ltebandval>`: бит-маска LTE диапазонов (B1–B66), 0x7FFFFFFFFFFFFFFF=все
- `<effect>`: 0 — после перезагрузки; 1 — немедленно

---

### 5.5. AT+QCFG="rrc" — RRC Release Version

Задаёт версию RRC-протокола.

```
AT+QCFG="rrc"[,<rrcver>]
```

**Параметры:**
- `<rrcver>`: 0 — Release 7; 1 — Release 8; 2 — Release 9

---

### 5.6. AT+QCFG="msc" — Configure MSC Revision

Настраивает ревизию MSC (Mobile Station Classmark).

```
AT+QCFG="msc"[,<mscver>]
```

**Параметры:**
- `<mscver>`: 0 — Phase 1; 1 — Phase 2; 2 — Phase 2+ (по умолчанию)

---

### 5.7. AT+QCFG="sgsn" — Configure SGSN Revision

Настраивает ревизию SGSN.

```
AT+QCFG="sgsn"[,<sgsnver>]
```

**Параметры:**
- `<sgsnver>`: 0 — Release 98; 1 — Release 99 (по умолчанию); 2 — Release 4+

---

### 5.8. AT+QCFG="hsdpacat" — Configure HSDPA Category

Задаёт категорию HSDPA.

```
AT+QCFG="hsdpacat"[,<hsdpacat>]
```

**Параметры:**
- `<hsdpacat>`: 6 — Cat 6 (3.6 Mbps); 8 — Cat 8 (7.2 Mbps); 10 — Cat 10 (14.4 Mbps, по умолчанию); 24 — Cat 24 (42 Mbps)

---

### 5.9. AT+QCFG="hsupacat" — Configure HSUPA Category

Задаёт категорию HSUPA.

```
AT+QCFG="hsupacat"[,<hsupacat>]
```

**Параметры:**
- `<hsupacat>`: 5 — Cat 5 (2 Mbps); 6 — Cat 6 (5.76 Mbps, по умолчанию)

---

### 5.10. AT+QCFG="pdp/duplicatechk" — Enable/Disable Duplicate PDP Context Check

Управляет проверкой дублирования PDP-контекстов.

```
AT+QCFG="pdp/duplicatechk"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — разрешить дубликаты; 1 — запретить дубликаты (по умолчанию)

---

### 5.11. AT+QCFG="disable_backoff_lte" — Disable LTE Backoff

Отключает механизм backoff в сети LTE.

```
AT+QCFG="disable_backoff_lte"[,<disable>]
```

**Параметры:**
- `<disable>`: 0 — backoff включён (по умолчанию); 1 — backoff выключен

---

### 5.12. AT+QCFG="airplanecontrol" — Enable/Disable AT+CFUN Control

Управляет возможностью использования AT+CFUN для переключения режима полёта.

```
AT+QCFG="airplanecontrol"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — запретить AT+CFUN; 1 — разрешить AT+CFUN (по умолчанию)

---

### 5.13. AT+QCFG="epcflag" — Enable/Disable EPC Flag

Управляет флагом EPC (Evolved Packet Core).

```
AT+QCFG="epcflag"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить (по умолчанию)

---

### 5.14. AT+QCFG="lte/bandprior" — Configure LTE Band Priority

Настраивает приоритеты LTE диапазонов.

```
AT+QCFG="lte/bandprior"[,<ltebandprior>]
```

**Параметры:**
- `<ltebandprior>`: строка с упорядоченным списком диапазонов, например `"03,01,02"` — B3 приоритетнее B1 приоритетнее B2

---

### 5.15. AT+QCFG="cops_control" — Enable/Disable AT+COPS Control

Управляет возможностью ручного выбора оператора через AT+COPS.

```
AT+QCFG="cops_control"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — запретить; 1 — разрешить (по умолчанию)

---

### 5.16. AT+QCFG="map_rej_cause7_to_cause14" — Map Reject Cause

Отображает причину отказа 7 на причину 14.

```
AT+QCFG="map_rej_cause7_to_cause14"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить

---

### 5.17. AT+QCFG="netmaskset" — Configure Subnet Mask

Настраивает маску подсети для PPP-соединений.

```
AT+QCFG="netmaskset"[,<netmask>]
```

**Параметры:**
- `<netmask>`: 0 — использовать маску от сети; 1 — использовать маску 255.255.255.255

---

### 5.18. AT+QCFG="pingdiscard" — Enable/Disable Ping Discard

Управляет отбрасыванием ICMP ping-запросов.

```
AT+QCFG="pingdiscard"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — отвечать на ping (по умолчанию); 1 — отбрасывать ping

---

### 5.19. AT+QCFG="urc/ri/restart" — RI Signal When Restarting

Настраивает сигнал RI при перезагрузке модуля.

```
AT+QCFG="urc/ri/restart"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — нет сигнала; 1 — подать импульс RI при перезагрузке

---

### 5.20. AT+QCFG="ping/ri" — RI Signal When Ping Returns

Настраивает сигнал RI при получении ответа на ping.

```
AT+QCFG="ping/ri"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить

---

### 5.21. AT+QCFG="defaultdns" — Configure Default DNS

Настраивает DNS-серверы по умолчанию.

```
AT+QCFG="defaultdns"[,<enable>[,<pridns>[,<secdns>]]]
```

**Параметры:**
- `<enable>`: 0 — использовать DNS от сети; 1 — использовать заданные DNS
- `<pridns>`: строка, IP первичного DNS (например `"8.8.8.8"`)
- `<secdns>`: строка, IP вторичного DNS (например `"8.8.4.4"`)

---

### 5.22. AT+QCFG="lpm/dataind" — Low Power Mode Data Indication

Настраивает индикацию данных в режиме низкого потребления.

```
AT+QCFG="lpm/dataind"[,<enable>]
```

---

### 5.23. AT+QCFG="roamserviceex" — Extended Roaming Service

Расширенные настройки роуминга.

```
AT+QCFG="roamserviceex"[,<roamservice>]
```

**Параметры:**
- `<roamservice>`: 0 — нет роуминга; 1 — роуминг разрешён; 2 — нет изменений

---

### 5.24. AT+QCFG="nwscanseq" — Network Search Sequence

Задаёт порядок поиска технологий доступа.

```
AT+QCFG="nwscanseq"[,<scanseq>[,<effect>]]
```

**Параметры:**
- `<scanseq>`: строка порядка поиска: `00`=автоматически, `01`=GSM, `02`=WCDMA, `03`=LTE; например `"030201"` = LTE→WCDMA→GSM
- `<effect>`: 0 — после перезагрузки; 1 — немедленно

---

### 5.25. AT+QCFG="eps_only_creg_real" — EPS-Only CREG

Настраивает поведение +CREG в режиме только EPS.

```
AT+QCFG="eps_only_creg_real"[,<enable>]
```

---

## Глава 6. PS Commands (Packet Switching)

### 6.1. AT+QCFG="ntp" — Configure NTP

Настраивает синхронизацию времени через NTP.

```
AT+QCFG="ntp"[,<enable>[,<server>[,<port>[,<timeout>]]]]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить
- `<server>`: строка, адрес NTP-сервера (по умолчанию `"time.google.com"`)
- `<port>`: порт UDP, по умолчанию 123
- `<timeout>`: таймаут в секундах, 1–100, по умолчанию 10

---

### 6.2. AT+QCFG="TCP/SendMode" — TCP Send Mode

Задаёт режим отправки данных TCP.

```
AT+QCFG="TCP/SendMode"[,<sendmode>]
```

**Параметры:**
- `<sendmode>`: 0 — не ждать ACK перед следующей отправкой; 1 — ждать ACK

---

### 6.3. AT+QCFG="tcp/windowsize" — TCP Window Size

Задаёт размер окна TCP.

```
AT+QCFG="tcp/windowsize"[,<size>]
```

**Параметры:**
- `<size>`: 1–65535 байт, по умолчанию 65535

---

## Глава 7. CS Commands (Circuit Switching)

### 7.1. AT+QCFG="amrcodec" — Configure AMR Codec

Настраивает поддерживаемые AMR-кодеки. Значение является битовой маской (OR нескольких битов).

```
AT+QCFG="amrcodec"[,<amrcodec>]
```

**Параметры (битовая маска):**
- Бит 0 (0x01): AMR_CODEC_NB_4_75
- Бит 1 (0x02): AMR_CODEC_NB_5_15
- Бит 2 (0x04): AMR_CODEC_NB_5_90
- Бит 3 (0x08): AMR_CODEC_NB_6_70
- Бит 4 (0x10): AMR_CODEC_NB_7_40
- Бит 5 (0x20): AMR_CODEC_NB_7_95
- Бит 6 (0x40): AMR_CODEC_NB_10_20
- Бит 7 (0x80): AMR_CODEC_NB_12_20
- Биты 8–15: AMR-WB кодеки (6.6–23.85 kbps)
- По умолчанию: 0xFF (все NB AMR кодеки)

**Пример:**
```
AT+QCFG="amrcodec",0xFF    // все NB AMR кодеки
AT+QCFG="amrcodec",0x80    // только AMR 12.2 kbps
```

---

### 7.2. AT+QCFG="frhrcodec" — Configure FR/HR Codec

Настраивает поддерживаемые FR/HR кодеки.

```
AT+QCFG="frhrcodec"[,<frhrcodec>]
```

**Параметры (битовая маска):**
- Бит 0: FR (Full Rate)
- Бит 1: HR (Half Rate)
- Бит 2: EFR (Enhanced Full Rate)

---

### 7.3. AT+QCFG="bip/auth" — BIP Authentication

Настраивает аутентификацию BIP (Bearer Independent Protocol).

```
AT+QCFG="bip/auth"[,<auth>]
```

**Параметры:**
- `<auth>`: 0 — нет аутентификации; 1 — PAP; 2 — CHAP; 3 — PAP или CHAP

---

### 7.4. AT+QCFG="SMS/ListMsgMap" — SMS List Message Map

Настраивает маппинг статусов SMS для AT+CMGL.

```
AT+QCFG="SMS/ListMsgMap"[,<enable>]
```

---

### 7.5. AT+QCFG="ims/ut" — IMS UT Interface

Управляет интерфейсом UT для IMS (supplementary services).

```
AT+QCFG="ims/ut"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить (по умолчанию)

---

### 7.6. AT+QCFG="ims" — IMS Function Enable/Disable

Управляет функцией IMS (IP Multimedia Subsystem).

```
AT+QCFG="ims"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить IMS; 1 — включить IMS (по умолчанию)

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 7.7. AT+QCFG="ltesms/format" — LTE SMS Format

Задаёт формат SMS в LTE.

```
AT+QCFG="ltesms/format"[,<format>]
```

**Параметры:**
- `<format>`: 0 — IMS-формат; 1 — NAS-формат; 2 — автоматически (по умолчанию)

---

### 7.8. AT+QCFG="volte_disable" — Disable VoLTE

Отключает VoLTE.

```
AT+QCFG="volte_disable"[,<disable>]
```

**Параметры:**
- `<disable>`: 0 — VoLTE включён (по умолчанию); 1 — VoLTE выключен

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 7.9. AT+QCFG="sms/omadm" — SMS OMA-DM

Управляет SMS OMA-DM (Open Mobile Alliance Device Management).

```
AT+QCFG="sms/omadm"[,<enable>]
```

---

### 7.10. AT+QCFG="imsreg/iptype" — IMS Registration IP Type

Задаёт тип IP для регистрации IMS.

```
AT+QCFG="imsreg/iptype"[,<iptype>]
```

**Параметры:**
- `<iptype>`: 0 — IPv4; 1 — IPv6; 2 — IPv4v6 (по умолчанию)

---

### 7.11. AT+QCFG="sim/recovery" — SIM Recovery

Управляет восстановлением при сбое SIM.

```
AT+QCFG="sim/recovery"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить (по умолчанию)

---

### 7.12. AT+QCFG="siminvalirecovery" — SIM Invalid Recovery

Управляет восстановлением при невалидном состоянии SIM.

```
AT+QCFG="siminvalirecovery"[,<enable>]
```

---

### 7.13. AT+QCFG="roaming/voicecall" — Roaming Voice Call

Управляет голосовыми звонками в роуминге.

```
AT+QCFG="roaming/voicecall"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — запретить; 1 — разрешить (по умолчанию)

---

### 7.14. AT+QCFG="voice_busytone" — Voice Busy Tone

Управляет генерацией тона занятости.

```
AT+QCFG="voice_busytone"[,<enable>]
```

---

### 7.15. AT+QCFG="call_control" — Call Control

Управляет функциями контроля вызовов.

```
AT+QCFG="call_control"[,<enable>]
```

---

## Глава 8. PPP Commands

### 8.1. AT+QCFG="ppp/termframe" — PPP Termination Frame

Управляет отправкой PPP TERM-фреймов при разрыве соединения.

```
AT+QCFG="ppp/termframe"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — не отправлять TERM-фрейм; 1 — отправлять TERM-фрейм (по умолчанию)

**Характеристики:** Вступает в силу немедленно. Конфигурация не сохраняется.

---

## Глава 9. USB Commands

### 9.1. AT+QCFG="usbnet" — USB Network Card Type

Задаёт тип USB сетевого адаптера.

```
AT+QCFG="usbnet"[,<n>]
```

**Параметры:**
- `<n>`: 0 — QMI (по умолчанию); 1 — ECM; 2 — MBIM; 3 — RNDIS

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

**Пример:**
```
AT+QCFG="usbnet",1    // ECM режим
AT+QCFG="usbnet"      // запрос текущего значения
+QCFG: "usbnet",1
```

---

### 9.2. AT+QCFG="usbcfg" — USB Configuration

Настраивает параметры USB-интерфейса (VID/PID и порты).

```
AT+QCFG="usbcfg"[,<vid>,<pid>,<diag>,<nmea>,<at1>,<at2>,<at3>,<modem>,<reserve>]
```

**Параметры:**
- `<vid>`: USB Vendor ID (по умолчанию 0x2C7C)
- `<pid>`: USB Product ID
- Порты `<diag>`, `<nmea>`, `<at1>`, `<at2>`, `<at3>`, `<modem>`, `<reserve>`: 0 — выключить, 1 — включить

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 9.3. AT+QCFG="usbee" — USB Early Enumeration

Управляет ранней USB-энумерацией.

```
AT+QCFG="usbee"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить; 1 — включить

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 9.4. AT+QCFG="usbmode" — USB Mode

Задаёт режим USB-интерфейса.

```
AT+QCFG="usbmode"[,<mode>]
```

**Параметры:**
- `<mode>`: 0 — USB 2.0 (по умолчанию); 1 — USB 3.0

---

### 9.5. AT+QCFG="spi/set" — SPI Interface Configuration

Настраивает параметры SPI-интерфейса.

```
AT+QCFG="spi/set"[,<mode>[,<speed>]]
```

**Параметры:**
- `<mode>`: 0–3 (режим SPI: CPOL/CPHA)
- `<speed>`: скорость передачи в кГц

---

### 9.6. AT+QCFG="usbenum/seoctl" — USB Enumeration Failure Optimization

Оптимизирует обработку ошибок USB-энумерации.

```
AT+QCFG="usbenum/seoctl"[,<enable>]
```

**Параметры:**
- `<enable>`: 0 — выключить (по умолчанию); 1 — включить

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

## Глава 10. CDMA Commands

### 10.1. AT+QCFG="cdma/pppauth" — PPP Authentication Optimization under CDMA

Включает/выключает оптимизацию PPP-аутентификации под CDMA.

```
AT+QCFG="cdma/pppauth"[,<n>]
```

**Параметры:**
- `<n>`: 0 — выключить (по умолчанию); 1 — включить

**Характеристики:** Вступает в силу немедленно. Конфигурация не сохраняется.

---

### 10.2. AT+QCFG="ehrpd" — Configure CDMA Mode

Настраивает режим сети CDMA (HDRSCP протоколы).

```
AT+QCFG="ehrpd"[,<mode>]
```

**Параметры:**
- `<mode>`: 0 — HDRSCP_REV0_PROTOCOLS_ONLY; 1 — HDRSCP_REVA_PROTOCOLS_WITH_MFPA; 2 — HDRSCP_REVA_PROTOCOLS_WITH_MFPA_AND_EMPA (по умолчанию); 3 — HDRSCP_REVB_PROTOCOLS_WITH_MMPA; 4 — HDRSCP_REVA_PROTOCOLS_WITH_EHRPD; 5 — HDRSCP_REVB_PROTOCOLS_WITH_EHRPD; 6 — HDRSCP_REVA_PROTOCOLS_WITH_EHRPD_AND_IRAT; 7 — HDRSCP_REVB_PROTOCOLS_WITH_EHRPD_AND_IRAT

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

### 10.3. AT+QCFG="cdmasms/cmtformat" — Set CMT Format of CDMA SMS PDU

Задаёт формат CMT для CDMA SMS PDU.

```
AT+QCFG="cdmasms/cmtformat"[,<n>]
```

**Параметры:**
- `<n>`: 0 — CDMA формат; 1 — GSM формат

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

---

## Глава 11. SMS Commands

### 11.1. AT+QCFG="urcport/sms" — URC Output Port for Short Message

Задаёт порт вывода URC для SMS.

```
AT+QCFG="urcport/sms"[,<n>]
```

**Параметры:**
- `<n>`: 0 — стандартный порт URC (по умолчанию); 1 — порт "uart2"

> **Примечание:** Используйте `AT+QDIAGPORT=1` для настройки debug UART как AT-порта.

**Характеристики:** Вступает в силу немедленно. Конфигурация сохраняется автоматически.

---

### 11.2. AT+QCFG="sms_retry" — Configure SMS Retry Period and Interval

Настраивает период и интервал повторных попыток отправки SMS.

```
AT+QCFG="sms_retry"[,<interval>[,<period>]]
```

**Параметры:**
- `<interval>`: 0–255 секунд, интервал между попытками
- `<period>`: 0–255 секунд, период повторных попыток (0 = не повторять)

**Характеристики:** Вступает в силу после перезагрузки. Конфигурация сохраняется автоматически.

**Пример:**
```
AT+QCFG="sms_retry",5,30    // интервал 5 с, период 30 с
AT+QCFG="sms_retry"
+QCFG: "sms_retry",5,30
```

---

### 11.3. AT+QCFG="sms_control" — Enable/Disable Delivering or Submitting SMS

Управляет отправкой и получением SMS.

```
AT+QCFG="sms_control"[,<submit>,<deliver>]
```

**Параметры:**
- `<submit>`: 0 — запретить отправку SMS; 1 — разрешить (по умолчанию)
- `<deliver>`: 0 — запретить получение SMS; 1 — разрешить (по умолчанию)

> **Примечания:**
> - При `<submit>=0` команды AT+CMGS/AT+CMSS вернут ошибку
> - Команда применяется к 3GPP и 3GPP2 сообщениям

**Характеристики:** Вступает в силу немедленно. Конфигурация сохраняется автоматически.

---

## Приложение A. Коды ошибок +CME ERROR

| Код | Описание |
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
| 40–47 | Network personalization errors |
| 901 | Audio unknown error |
| 902 | Audio invalid parameters |
| 903 | Audio operation not supported |
| 904 | Audio device busy |

---

## Приложение B. Список причин ESM (Appendix 14)

Используется с `AT+QCFG="urc_cause_support"`.

### ESM Cause (Таблица 6)

| causeID | Описание |
|---------|----------|
| 8 | Operator determined barring |
| 26 | Insufficient resources |
| 27 | Missing or unknown APN |
| 28 | Unknown PDP address or PDP type |
| 29 | User authentication failed |
| 30 | Activation rejected by Servicing GW or PDN GW |
| 31 | Activation rejected, unspecified |
| 32 | Service option not supported |
| 38 | Network failure |
| 50 | PDN type IPV4 only allowed |
| 51 | PDN type IPV6 only allowed |

### EMM Cause (Таблица 7)

| causeID | Описание |
|---------|----------|
| 2 | IMSI unknown in HSS |
| 3 | Illegal UE |
| 7 | EPS services not allowed |
| 11 | PLMN not allowed |
| 12 | Tracking area not allowed |
| 13 | Roaming not allowed in this tracking area |
| 17 | Network failure |

### GMM Cause (Таблица 9)

| causeID | Описание |
|---------|----------|
| 2 | IMSI unknown in HLR |
| 7 | GPRS services not allowed |
| 11 | PLMN not allowed |
| 17 | Network failure |
| 22 | Congestion |

---

## Связанные документы

1. Quectel_EC2x&EG2x&EG9x&EM05_Series_AT_Commands_Manual
2. Quectel_EC2x&EG2x&EG9x_Series_Power_Back-off_Application_Note
3. Quectel_EC2x&EG2x&EG9x&EM05_Series_Software_Thermal_Management_Guide

---

*Источник: EC2x&EG2x&EG9x&EM05 Series QCFG AT Commands Manual v1.6 (145 стр.)*
