---
type: research
title: EC2x&EG9x&EG2x&EM05 Series QSIMCFG AT Commands Manual
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, sim, esim, m2m, qsimcfg, at-commands]
source: quectel_ec2xeg2xeg9xem05_series_qsimcfg_at_commands_manual_v1-0.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG9x&EG2x&EM05 Series QSIMCFG AT Commands Manual

Версия 1.0. Документ описывает AT-команды AT+QSIMCFG для управления SIM-картой, eSIM и слотами SIM.

## 1. Применимые модули

Требуется прошивка **R07 или R08**:

| Модуль |
|--------|
| EC20-CE |
| EC21 Series |
| EC25 Series |
| EG21-G |
| EG25-G |
| EG21-GL |
| EG25-GL |
| EG91 Series |
| EG95 Series |
| EM05 Series |

---

## 2. AT-команды QSIMCFG

### 2.1 AT+QSIMCFG="disable_physim" — Включение/отключение физического SIM

Управляет активностью физических SIM-слотов. После изменения требуется перезагрузка.

```
AT+QSIMCFG="disable_physim"[,<SIM1_enable>,<SIM2_enable>]
```

**Параметры:**

| Значение | Описание |
|----------|----------|
| 0 | Enable — слот активен (SIM работает) |
| 1 | Disable — слот отключён |

**Характеристики:** вступает в силу после перезагрузки; сохраняется автоматически.

**Примеры:**

```
// Запрос текущего состояния
AT+QSIMCFG="disable_physim"
+QSIMCFG: "disable_physim",0,0
OK
// SIM1 = Enable, SIM2 = Enable

// Отключить SIM1, оставить SIM2 активным
AT+QSIMCFG="disable_physim",1,0
OK
// Требуется перезагрузка
```

---

### 2.2 AT+QSIMCFG="app_type" — Тип SIM-приложения

Запрашивает тип приложения, работающего на SIM.

```
AT+QSIMCFG="app_type"
```

**Ответ:**
```
+QSIMCFG: "app_type",<type>
```

**Значения `<type>`:**

| Значение | Описание |
|----------|----------|
| 0 | None — нет приложения |
| 1 | SIM — стандартная SIM (2G) |
| 2 | RUIM — CDMA SIM |
| 3 | USIM — универсальная SIM (3G/4G) |
| 4 | CSIM — CDMA USIM |
| 5 | Unknown — неизвестный тип |

**Пример:**
```
AT+QSIMCFG="app_type"
+QSIMCFG: "app_type",3
OK
// USIM-карта
```

---

### 2.3 AT+QSIMCFG="atr" — ATR (Answer To Reset) SIM-карты

Возвращает ATR-строку SIM-карты в шестнадцатеричном формате.

```
AT+QSIMCFG="atr"
```

**Ответ:**
```
+QSIMCFG: "atr",<ATR>
```

**Параметр:** `<ATR>` — hex-строка (Answer To Reset, ответ SIM при сбросе).

**Пример:**
```
AT+QSIMCFG="atr"
+QSIMCFG: "atr","3B9F96801FC78031A073BE2100F60015808ED4"
OK
```

---

### 2.4 AT+QSIMCFG="eid" — EID eSIM (M2M)

Возвращает EID (Embedded ID) M2M eSIM в шестнадцатеричном формате.

```
AT+QSIMCFG="eid"
```

**Ответ:**
```
+QSIMCFG: "eid",<eid>
```

**Параметр:** `<eid>` — hex-строка уникального идентификатора eSIM.

**Пример:**
```
AT+QSIMCFG="eid"
+QSIMCFG: "eid","89049032004008882600000087654321"
OK
```

---

### 2.5 AT+QSIMCFG="disable_profile" — URC при отключении профиля eSIM

Управляет URC-уведомлением при отключении профиля eSIM.

```
AT+QSIMCFG="disable_profile"[,<value>]
```

**Параметры `<value>`:**

| Значение | Описание |
|----------|----------|
| 0 | Отключить URC |
| 1 | Включить URC |

**URC при отключении профиля:**
```
+CPIN: DISABLE PROFILE
```

**Примечание:** конфигурация **не сохраняется** после перезагрузки.

**Пример:**
```
AT+QSIMCFG="disable_profile",1   // Включить URC
OK

// При отключении профиля eSIM:
+CPIN: DISABLE PROFILE
```

---

### 2.6 AT+QSIMCFG="slot_status" — Состояние SIM-слотов

Запрашивает состояние SIM-слотов (активен/не активен, карта вставлена/нет).

```
AT+QSIMCFG="slot_status",<mode>
```

**Параметр `<mode>`:** только `1` — запрос состояния.

**Ответ:**
```
+QSIMCFG: "slot_status",<slot1_state>,<slot1_card_status>,<slot2_state>,<slot2_card_status>
```

**Значения `<slotN_state>`:**

| Значение | Описание |
|----------|----------|
| 0 | Inactive — слот неактивен |
| 1 | Active — слот активен |

**Значения `<slotN_card_status>`:**

| Значение | Описание |
|----------|----------|
| 0 | Unknown — состояние неизвестно |
| 1 | Absent — карта отсутствует |
| 2 | Present — карта вставлена |

**Пример:**
```
AT+QSIMCFG="slot_status",1
+QSIMCFG: "slot_status",1,2,0,1
OK
// Слот 1: Active, карта вставлена
// Слот 2: Inactive, карта отсутствует
```

---

### 2.7 AT+QSIMCFG="esim_svn" — Версия SGP (eSIM)

Возвращает версию SGP (GSMA eSIM спецификации) для M2M eSIM. Требует предварительного открытия логического канала через `AT+CCHO`.

```
// Сначала открыть логический канал
AT+CCHO=<AID>
// Затем запросить версию
AT+QSIMCFG="esim_svn"
```

**Ответ:**
```
+QSIMCFG: "esim_svn",<SGP_version_string>
```

**Пример:**
```
AT+CCHO="A0000005591010FFFFFFFF8900000100"
+CCHO: 1
OK

AT+QSIMCFG="esim_svn"
+QSIMCFG: "esim_svn","2.2.0"
OK
```

---

## 3. Типичные сценарии использования

### 3.1 Диагностика SIM-карты

```
// Проверить состояние слотов
AT+QSIMCFG="slot_status",1
+QSIMCFG: "slot_status",1,2,1,1
OK

// Проверить тип SIM
AT+QSIMCFG="app_type"
+QSIMCFG: "app_type",3
OK   // USIM

// Получить ATR
AT+QSIMCFG="atr"
+QSIMCFG: "atr","3B9F96801FC78031A073BE21..."
OK
```

### 3.2 Работа с M2M eSIM

```
// Получить EID eSIM
AT+QSIMCFG="eid"
+QSIMCFG: "eid","89049032004008882600000087654321"
OK

// Включить URC для отключения профиля
AT+QSIMCFG="disable_profile",1
OK

// При отключении профиля SM-SR:
+CPIN: DISABLE PROFILE
```

### 3.3 Отключение физического SIM (для использования только eSIM)

```
// Отключить физический SIM1
AT+QSIMCFG="disable_physim",1,0
OK
// Перезагрузить модуль
AT+CFUN=1,1
OK
RDY
// После перезагрузки физический SIM1 отключён
```

---

## 4. Примечания

- Изменения `disable_physim` вступают в силу только после перезагрузки
- `disable_profile` не сохраняется после перезагрузки — нужно переустанавливать каждый раз
- Для `esim_svn` необходим предварительный `AT+CCHO` для открытия логического канала
- Прошивка R07 или R08 обязательна для всех команд QSIMCFG
