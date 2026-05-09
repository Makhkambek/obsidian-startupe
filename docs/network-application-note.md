---
type: research
title: EC2x&EG2x&EG9x&EM05 Series Network Application Note v1.0
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, network, plmn, sim, lte, registration, roaming, cell-selection]
source: quectel_ec2xeg2xeg9xem05_series_network_application_note_v1-0.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG2x&EG9x&EM05 Network Application Note

Описание процесса регистрации в сети LTE, выбора PLMN, механизмов сканирования частот, выбора ячейки и подключения к сети (network attachment). Включает FAQ по работе с SIM-файлами.

---

## 1. Обзор процесса регистрации в сети

Регистрация в сети проходит через три уровня:

### Физический уровень (Physical Layer)
1. Сканирование частот (frequency scan)
2. Синхронизация с сотой (synchronization)
3. Декодирование системной информации (MIB, SIB)
4. RACH (Random Access Channel) — первичный доступ

### RRC уровень (Radio Resource Control)
1. Выбор ячейки (cell selection)
2. Установка RRC-соединения

### NAS уровень (Non-Access Stratum)
1. Выбор PLMN (PLMN selection)
2. Регистрация в сети (Network Registration / Attach)

---

## 2. SIM-файлы, используемые при инициализации

При включении модуль считывает следующие Elementary Files (EF) из SIM-карты:

| SIM-файл | File ID | Назначение |
|----------|---------|-----------|
| EFHPLMNwAcT | 6F62 | HPLMN с технологиями доступа (домашняя сеть) |
| EFOPLMNwAcT | — | Operator-controlled PLMN list |
| EFLPLMNwAcT | — | User-controlled PLMN list |
| EFFPLMN | — | Forbidden PLMN list (запрещённые сети) |
| EFEHPLMN | — | Equivalent HPLMN list |
| EFLRPLMNSI | 6FDC | Last RPLMN Selection Indication |
| EFPSLOCI | — | Packet Switched Location Information |
| EFEPSLOCI | — | EPS Location Information |
| EFLOCI | — | Location Information |

---

## 3. Выбор PLMN (PLMN Selection)

### Автоматический выбор (по умолчанию)

Приоритет выбора PLMN в автоматическом режиме:
1. **LRPLMN** (Last Registered PLMN) — последняя зарегистрированная сеть из EFLRPLMNSI
2. **HPLMN** (Home PLMN) — домашняя сеть оператора
3. **User-controlled PLMN list** (EFLPLMNwAcT) — список пользователя
4. **Operator-controlled PLMN list** (EFOPLMNwAcT) — список оператора
5. **Другие сети** — по уровню RSSI

### Ручной выбор

```
AT+COPS=1,2,"46000"    // Ручной выбор по MCC+MNC (numeric format)
AT+COPS=0              // Вернуться к автоматическому выбору
AT+COPS=?              // Показать все видимые сети (включая запрещённые)
```

> **Примечание:** `AT+COPS=1` выводит все PLMN, включая запрещённые (из FPLMN-листа).

---

## 4. Роуминг и таймер HPLMN

### Поведение в роуминге

При регистрации в VPLMN (visited/roaming network):
- Запускается таймер поиска HPLMN (по умолчанию 2 минуты при первом включении)
- По истечении таймера: отключение от VPLMN → попытка подключиться к HPLMN
- Если HPLMN недоступен — снова регистрируется в VPLMN

**URCs при регистрации:**
```
+CEREG: 0,1    // Зарегистрирован в домашней сети (LTE)
+CREG: 0,1     // Зарегистрирован в домашней сети (2G/3G)
+CEREG: 0,5   // Зарегистрирован в роуминге (LTE)
+CREG: 0,5    // Зарегистрирован в роуминге (2G/3G)
```

### Управление поиском HPLMN

Команды для принудительного поиска HPLMN:
```
AT+QCFG="nwscanmode",<mode>    // Установить режим сканирования (LTE/2G/3G/auto)
AT+QCFG="band",<gsm>,<lte>,0  // Ограничить диапазоны
AT+COPS=0                      // Запустить авто-выбор PLMN
```

### Отключение таймера HPLMN

Taimer HPLMN автоматически отключается при:
1. **SIM MCC Mismatch:** MCC SIM-карты не совпадает с локальным MCC и не присутствует ни в EFPLMNwAcT, ни в EFOPLMNwAcT
2. **Manual Network Selection:** ручной режим выбора сети

---

## 5. Сканирование системы

### Использование ACQDB (Acquisition Database)

При включении модуль сначала проверяет **ACQDB** — базу данных исторических ARFCN/EARFCN:
- Если в ACQDB есть данные → начинает с них (быстрый старт)
- Если ACQDB пуст → запускает полное сканирование диапазонов

### Полное сканирование диапазонов (Band Scan)

- Начинается с **Band 1**, сканирует до **30 частот** по уровню RSSI
- Настройка приоритета диапазонов:

```
AT+QCFG="lte/bandprior"    // Настроить приоритет LTE-диапазонов
```

---

## 6. Сканирование в режиме OOS (Out of Service)

Когда сеть недоступна, модуль выполняет сканирование в три фазы:

| Фаза | Таймер | Кол-во попыток | AT-команда настройки |
|------|--------|---------------|---------------------|
| Phase 1a | 30 сек | 10 раз | `AT+QCFG="oostimer",<timer1>` |
| Phase 1b | 45 сек | 10 раз | `AT+QCFG="oostimer",,<timer2>` |
| Phase 2 | 60 сек | непрерывно | `AT+QCFG="oostimer",,,<timer3>` |

**Пример настройки таймеров OOS:**
```
AT+QCFG="oostimer",30,45,60    // Установить timer1=30, timer2=45, timer3=60 сек
```

---

## 7. Поиск и выбор ячейки (Cell Search & Selection)

### Физический поиск ячеек

Модуль ищет ячейки через:
1. **PSS/SSS** (Primary/Secondary Synchronization Signal) — каждые 5 мс
2. Определение **PCI** (Physical Cell ID)
3. Декодирование **MIB** (Master Information Block):
   - SFN (System Frame Number)
   - Полоса пропускания (bandwidth)
   - PHICH конфигурация
4. Декодирование **SIB** (System Information Blocks):
   - Список PLMN
   - PCI
   - Q-RxlevMin (минимальный уровень сигнала)

### Критерий выбора ячейки S

Ячейка считается подходящей, если выполнены **оба** условия:

**S criterion:**
```
Srxlev = Qrxlevmeas - (Qrxlevmin + Qrxlevminoffset) - Pcompensation > 0
Squal  = Qqualmeas  - (Qqualmin  + Qqualminoffset)  > 0
```

| Параметр | Описание |
|----------|----------|
| Qrxlevmeas | Измеренный уровень RSRP (dBm) |
| Qrxlevmin | Минимальный требуемый RSRP (из SIB1) |
| Qrxlevminoffset | Смещение (обычно 0) |
| Pcompensation | Компенсация мощности (TX power) |
| Qqualmeas | Измеренный RSRQ (dB) |
| Qqualmin | Минимальный требуемый RSRQ (из SIB1) |

### Cell Camping (прикрепление к ячейке)

После нахождения подходящей ячейки (S criterion > 0):
- UE (модуль) прикрепляется (camp) к ячейке
- Устанавливает RRC-соединение
- Выполняет RACH
- Если S criterion не выполнен → переходит к следующей ячейке

---

## 8. Подключение к сети (Network Attachment)

После успешного прикрепления к ячейке UE выполняет Attach через NAS:

### Последовательность Attach (Figure 12)

```
UE                    eNB                    MME
|--- 1. MIB/SIB Other SI ---|                |
|--- 2. ATTACH REQUEST ----->|                |
|--- 3. RRCSetupRequest ---->|                |
|<-- 4. RRCSetup ------------|                |
|--- 5. RRCSetupComplete --->|                |
|                            |-- 5a. Initial UE Message -->|
|<-- 6. Identity Request ----|                |
|--- 7. Identity Response -->|                |
|<-- 8. Authentication Request                |
|--- 9. Authentication Response               |
|<-- 10. Security mode Command                |
|--- 11. Security mode Complete               |
|<-- 12. ATTACH ACCEPT ------|                |
|<-- 13. Activate default EPS bearer Request  |
|--- 14. Activate default EPS bearer Accept   |
|--- 15. ATTACH COMPLETE --->|                |
```

**URC при успешном attach:**
```
+CEREG: 0,1    // Зарегистрирован (LTE, домашняя сеть)
+CREG: 0,1     // Зарегистрирован (2G/3G)
```

**URC при роуминге:**
```
+CEREG: 0,5   // Зарегистрирован в роуминге (LTE)
+CREG: 0,5    // Зарегистрирован в роуминге (2G/3G)
```

---

## 9. FAQ

### 9.1. Как очистить RPLMN/FPLMN?

**Очистка LOCI (включая RPLMN):**
```
AT+CRSM=214,28542,0,0,11,"FFFFFFFFFFFFFFFFFFFFFFFF"
```

**Очистка PSLOCI (включая RPLMN):**
```
AT+CRSM=214,28531,0,0,14,"FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF"
```

**Очистка EPSLOCI (включая RPLMN):**
```
AT+CRSM=214,28643,0,0,18,"FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF"
```

**Очистка FPLMN:**
```
AT+CRSM=214,28539,0,0,12,"FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF"
```

> Числа в команде: `AT+CRSM=<command>,<fileid>,<P1>,<P2>,<P3>,"<data>"`  
> command=214 = UPDATE BINARY

---

## 10. Ключевые AT-команды

| Команда | Описание |
|---------|----------|
| `AT+COPS=0` | Автоматический выбор PLMN |
| `AT+COPS=1,2,"MCC MNC"` | Ручной выбор PLMN по номеру |
| `AT+COPS=?` | Список всех видимых сетей |
| `AT+CREG=1` | Включить URC регистрации 2G/3G |
| `AT+CREG=2` | Включить URC с LAC/CID |
| `AT+CEREG=1` | Включить URC регистрации LTE |
| `AT+CEREG=2` | Включить URC с TAC/Cell ID |
| `AT+QCFG="nwscanmode"` | Режим сканирования сети |
| `AT+QCFG="band"` | Настройка диапазонов |
| `AT+QCFG="lte/bandprior"` | Приоритет LTE-диапазонов |
| `AT+QCFG="oostimer"` | Таймеры OOS сканирования |
| `AT+CRSM` | Доступ к SIM-файлам |

---

## 11. Сокращения и термины

| Аббревиатура | Расшифровка |
|-------------|-------------|
| ARFCN | Absolute Radio Frequency Channel Number |
| EARFCN | Evolved ARFCN (LTE) |
| EHPLMN | Equivalent Home PLMN |
| eNB | Evolved Node B (LTE base station) |
| EPS | Evolved Packet System |
| FPLMN | Forbidden PLMN |
| HPLMN | Home Public Land Mobile Network |
| LAC | Location Area Code |
| LRPLMN | Last Registered PLMN |
| MIB | Master Information Block |
| MME | Mobility Management Entity |
| MCC | Mobile Country Code |
| MNC | Mobile Network Code |
| NAS | Non-Access Stratum |
| OOS | Out of Service |
| PCI | Physical Cell ID |
| PLMN | Public Land Mobile Network |
| PSS | Primary Synchronization Signal |
| RACH | Random Access Channel |
| RRC | Radio Resource Control |
| RSRP | Reference Signal Received Power |
| RSRQ | Reference Signal Received Quality |
| RSSI | Received Signal Strength Indicator |
| SFN | System Frame Number |
| SIB | System Information Block |
| SSS | Secondary Synchronization Signal |
| UE | User Equipment |
| VPLMN | Visited PLMN (роуминг) |

---

## 12. Связанные документы

- Quectel_EC2x&EG9x&EG2x-G&EM05_Series_AT_Commands_Manual
- Quectel_EC2x&EG2x&EG9x&EM05_Series_QCFG_AT_Commands_Manual
