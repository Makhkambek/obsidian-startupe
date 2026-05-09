---
type: research
title: EC2x&EG9x&EG2x-G Series Software Configuration for AT&T Data-Only Guide
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, att, data-only, certification, firstnet, ims, apn]
source: quectel_ec2xeg9xeg2x-g_series_software_configuration_for_att_data-only_guide_v1-0.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG9x&EG2x-G Series Software Configuration for AT&T Data-Only Guide

Версия 1.0. Руководство по программной настройке модулей Quectel для сертификации AT&T 13340 V21.1 (режим "только данные", без голоса).

## 1. Введение

### 1.1 Назначение

Данная конфигурация необходима для получения сертификации AT&T на устройства IoT/M2M, работающие только с данными (без голоса и SMS через IMS). Требования AT&T:

| CDR | Требование |
|-----|-----------|
| CDR-IOT-180 | CS/PS mode 2 (только PS-домен) |
| CDR-LTE-1112 | SMS Only indication |
| CDR-CDS-042 | APN "broadband" для AT&T SIM |
| CDR-CDS-045 | APN "firstnet-broadband" для FirstNet SIM |

### 1.2 Применимые модули

| Оригинальный модуль | Сертифицированный вариант |
|--------------------|-----------------------------|
| EC25-AF | EC25-AF(D) |
| EC25-AFX | EC25-AFXD |
| EG25-G | EG25-G(D) |
| EG91-NAX | EG91-NAXD |
| EG95-NAX | EG95-NAXD |

**Примечание:** конфигурацию необходимо повторять каждый раз при смене SIM-карты между разными AT&T-операторами.

---

## 2. Порядок настройки

### Шаг 1 — Отключить голос и ECC (Emergency Call Control)

```
AT+QNVW=5280,0,"0102000000000000"
OK
```

**Верификация:**
```
AT+QNVR=5280,0
+QNVR: "0102000000000000"
OK
```

**Назначение:** отключает поддержку CS-голоса и экстренных звонков, переводит устройство в режим только PS-данных.

---

### Шаг 2 — Настроить Ue_Usage_Setting (Data-Centric)

```
AT+QNVFW="/nv/item_files/modem/mmode/ue_usage_setting",01
OK
```

**Верификация:**
```
AT+QNVFR="/nv/item_files/modem/mmode/ue_usage_setting"
+QNVFR: "01"
OK
```

**Назначение:** устанавливает UE Usage Setting = Data-Centric (только данные, соответствует 3GPP TS 24.301).

---

### Шаг 3 — Отключить IMS

```
AT+QNVFW="/nv/item_files/ims/IMS_enable",00
OK
```

**Верификация:**
```
AT+QNVFR="/nv/item_files/ims/IMS_enable"
+QNVFR: "00"
OK
```

**Назначение:** отключает IMS (IP Multimedia Subsystem), исключая VoLTE и SMS over IMS.

---

### Шаг 4 — Настроить UE как "SMS Only"

```
AT+QNVFW="/nv/item_files/modem/mmode/sms_only",01
OK
```

**Верификация:**
```
AT+QNVFR="/nv/item_files/modem/mmode/sms_only"
+QNVFR: "01"
OK
```

**Назначение:** указывает сети AT&T, что устройство поддерживает только SMS (не голос), соответствует CDR-LTE-1112.

---

### Шаг 5a — Настроить APN для AT&T SIM

```
AT+CGDCONT=1,"IPV4V6","broadband"
OK
```

**Верификация:**
```
AT+CGDCONT?
+CGDCONT: 1,"IPV4V6","broadband","",0,0
OK
```

**Назначение:** устанавливает APN "broadband" для стандартных AT&T SIM-карт (CDR-CDS-042).

---

### Шаг 5b — Настроить APN для FirstNet SIM

```
AT+CGDCONT=1,"IPV4V6","firstnet-broadband"
OK
```

**Верификация:**
```
AT+CGDCONT?
+CGDCONT: 1,"IPV4V6","firstnet-broadband","",0,0
OK
```

**Назначение:** устанавливает APN "firstnet-broadband" для FirstNet SIM-карт (CDR-CDS-045).

---

### Шаг 6 — Перезагрузить модуль

```
AT+CFUN=1,1
OK
```

или физическая перезагрузка. **Все изменения вступают в силу только после перезагрузки.**

---

## 3. Полная последовательность команд (AT&T SIM)

```
// Шаг 1: Отключить голос и ECC
AT+QNVW=5280,0,"0102000000000000"
OK

// Шаг 2: Data-Centric mode
AT+QNVFW="/nv/item_files/modem/mmode/ue_usage_setting",01
OK

// Шаг 3: Отключить IMS
AT+QNVFW="/nv/item_files/ims/IMS_enable",00
OK

// Шаг 4: SMS Only
AT+QNVFW="/nv/item_files/modem/mmode/sms_only",01
OK

// Шаг 5a: APN для AT&T
AT+CGDCONT=1,"IPV4V6","broadband"
OK

// Шаг 6: Перезагрузка
AT+CFUN=1,1
OK
```

---

## 4. Полная последовательность команд (FirstNet SIM)

```
AT+QNVW=5280,0,"0102000000000000"
OK
AT+QNVFW="/nv/item_files/modem/mmode/ue_usage_setting",01
OK
AT+QNVFW="/nv/item_files/ims/IMS_enable",00
OK
AT+QNVFW="/nv/item_files/modem/mmode/sms_only",01
OK
AT+CGDCONT=1,"IPV4V6","firstnet-broadband"
OK
AT+CFUN=1,1
OK
```

---

## 5. Верификация всех настроек

```
// Проверить NV 5280 (голос/ECC)
AT+QNVR=5280,0
+QNVR: "0102000000000000"
OK

// Проверить UE usage setting
AT+QNVFR="/nv/item_files/modem/mmode/ue_usage_setting"
+QNVFR: "01"
OK

// Проверить IMS
AT+QNVFR="/nv/item_files/ims/IMS_enable"
+QNVFR: "00"
OK

// Проверить SMS Only
AT+QNVFR="/nv/item_files/modem/mmode/sms_only"
+QNVFR: "01"
OK

// Проверить APN
AT+CGDCONT?
+CGDCONT: 1,"IPV4V6","broadband","",0,0
OK
```

---

## 6. Важные примечания

- Конфигурацию нужно **повторять каждый раз** при замене SIM-карты между AT&T и FirstNet
- Все NV-настройки (шаги 1-4) сохраняются после перезагрузки — их нужно менять только при смене SIM
- APN (шаг 5) необходимо перенастраивать при смене SIM-карты
- Конфигурация подходит для устройств IoT/M2M без необходимости голосовых звонков
- После применения конфигурации устройство зарегистрируется в сети только по LTE (PS-домен)
