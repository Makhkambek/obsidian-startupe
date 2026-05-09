---
type: research
title: EC2x Series & EG25-G Wi-Fi Application Note
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, wifi, ap, sta, at-commands, fc20, fc21]
source: quectel_ec2x_serieseg25-g_wi-fi_application_note_v1-5.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x Series & EG25-G Wi-Fi Application Note

**Версия:** v1.5  
**Применимые модули:** EC20-CE, EC21 Series, EC25 Series, EG25-G (с Wi-Fi чипом FC20/FC21)  
**Источник:** `quectel_ec2x_serieseg25-g_wi-fi_application_note_v1-5.pdf`

---

## Обзор

Документ описывает Wi-Fi функционал модулей EC2x/EG25-G. Для работы Wi-Fi требуется дополнительный чип-компаньон **FC20** или **FC21** от Quectel. Модуль поддерживает три рабочих режима:

| Режим | Описание |
|-------|----------|
| **AP (Access Point)** | Модуль работает как точка доступа, к которой подключаются клиенты |
| **STA (Station)** | Модуль подключается к внешней точке доступа |
| **AP + STA** | Одновременная работа в обоих режимах |

Поддерживается до двух точек доступа одновременно: **AP0** (2.4 GHz) и **AP1** (5 GHz, только FC21).

---

## Глава 1. Обзор рабочих режимов

| Режим | `<workmode>` | Описание |
|-------|-------------|----------|
| Single AP0 | 0 | Только одна точка доступа AP0 |
| Single STA | 1 | Только режим станции |
| AP0 + STA | 2 | AP0 и STA одновременно |
| AP0 + AP1 | 3 | Две точки доступа (FC21 only) |
| AP0 + AP1 + STA | 4 | Все режимы (FC21 only) |

---

## Глава 2. AT-команды Wi-Fi

### 2.1. AT+QWIFICFG="workmode" — Режим работы Wi-Fi

```
AT+QWIFICFG="workmode"[,<workmode>]
```

| Параметр | Описание |
|----------|----------|
| `<workmode>` | 0=Single AP0, 1=Single STA, 2=AP0+STA, 3=AP0+AP1, 4=AP0+AP1+STA |

**Характеристики:** Конфигурация сохраняется; вступает в силу после перезагрузки.

**Пример:**
```
AT+QWIFICFG="workmode"          // Запросить текущий режим
+QWIFICFG: "workmode",0
OK
AT+QWIFICFG="workmode",2        // Установить режим AP0+STA
OK
```

---

### 2.2. AT+QWIFICFG="ssid" — SSID сети

```
AT+QWIFICFG="ssid",<index>[,<SSID>]
```

| Параметр | Описание |
|----------|----------|
| `<index>` | 0=AP0, 1=AP1, 2=STA |
| `<SSID>` | Строка. Максимум 32 байта |

**Примеры:**
```
AT+QWIFICFG="ssid",0,AP-MODE-TEST    // Установить SSID AP0
OK
AT+QWIFICFG="ssid",2,QSoftAP         // Установить SSID для подключения STA
OK
```

---

### 2.3. AT+QWIFICFG="channel" — Канал Wi-Fi

```
AT+QWIFICFG="channel",<index>[,<channel>]
```

| Параметр | Описание |
|----------|----------|
| `<index>` | 0=AP0, 1=AP1 |
| `<channel>` | 0=авто, 1-13=2.4 GHz каналы, 36/40/44/48/...=5 GHz каналы |

**Пример:**
```
AT+QWIFICFG="channel",0,5    // Установить канал AP0 = 5
OK
```

---

### 2.4. AT+QWIFICFG="mode" — Режим частоты (802.11 standard)

```
AT+QWIFICFG="mode",<index>[,<mode>]
```

| `<mode>` | Стандарт |
|---------|---------|
| 1 | 802.11b |
| 2 | 802.11g |
| 3 | 802.11b/g |
| 4 | 802.11b/g/n (рекомендуется) |
| 5 | 802.11a |
| 6 | 802.11a/n |
| ... | ... |

**Пример:**
```
AT+QWIFICFG="mode",0,4    // Установить AP0 в режим 802.11b/g/n
OK
```

---

### 2.5. AT+QWIFICFG="auth" — Аутентификация

```
AT+QWIFICFG="auth",<index>[,<auth>[,<encrypt>,<password>]]
```

| Параметр | Значения |
|----------|---------|
| `<index>` | 0=AP0, 1=AP1, 2=STA |
| `<auth>` | 0=Open, 2=WPA Personal, 3=WPA2 Personal, 4=WPA/WPA2 Personal |
| `<encrypt>` | 0=TKIP, 1=AES, 2=TKIP-AES |
| `<password>` | Пароль Wi-Fi (строка) |

**Примеры:**
```
AT+QWIFICFG="auth",0,3,2,"1234567890"   // AP0: WPA2, TKIP-AES, пароль 1234567890
OK
AT+QWIFICFG="auth",2,0                  // STA: открытая сеть
OK
AT+QWIFICFG="auth",2,4,2,"1234567890"  // STA: WPA/WPA2, TKIP-AES, пароль
OK
```

---

### 2.6. AT+QWIFICFG="macacl" — Фильтр MAC-адресов

```
AT+QWIFICFG="macacl",<index>,<command>[,<rule>[,<MAC>]]
```

| Параметр | Значения |
|----------|---------|
| `<index>` | 0=AP0, 1=AP1 |
| `<command>` | 0=установить правило, 1=добавить MAC, 2=удалить MAC, 3=просмотреть список |
| `<rule>` | 0=отключён, 1=чёрный список, 2=белый список |

**Примеры:**
```
AT+QWIFICFG="macacl",0,0,2             // AP0: установить режим белого списка
OK
AT+QWIFICFG="macacl",0,1,2,"AA:BB:CC:DD:EE:FF"  // Добавить MAC в белый список
OK
AT+QWIFICFG="macacl",0,3               // Просмотреть список MAC
+QWIFICFG: "macacl",0,2,"AA:BB:CC:DD:EE:FF"
OK
```

---

### 2.7. AT+QWIFICFG="cc" — Код страны

```
AT+QWIFICFG="cc"[,<country_code>]
```

| Параметр | Описание |
|----------|----------|
| `<country_code>` | Строка из 2 символов. По умолчанию: "CN" |

**Пример:**
```
AT+QWIFICFG="cc","US"    // Установить США как страну
OK
```

---

### 2.8. AT+QWIFICFG="stainfo" — Информация о подключённых клиентах AP

```
AT+QWIFICFG="stainfo"[,<index>]
```

**Ответ:** `+QWIFICFG: "stainfo",<cnt>,<MAC>,<IPv4>,<IPv6>,<hostname>`

| `<cnt>` | Количество подключённых клиентов |

**Пример:**
```
AT+QWIFICFG="stainfo"
+QWIFICFG: "stainfo",1,"AA:BB:CC:DD:EE:FF","192.168.225.58","","DESKTOP-TEST"
OK
```

---

### 2.9. AT+QWIFICFG="scan" — Сканирование точек доступа

```
AT+QWIFICFG="scan"[,<async>]
```

| Параметр | Значения |
|----------|---------|
| `<async>` | 0=синхронный режим (результат сразу), 1=асинхронный (URC по завершении) |

**Ответ (синхронный):** `+QWIFICFG: "scan",<MAC>,<SSID>,<signal>,<auth>`

- `<signal>` — уровень сигнала от -95 до -1 dBm
- `<auth>` — тип аутентификации: 0=Open, 2=WPA, 3=WPA2, 4=WPA/WPA2

**Пример:**
```
AT+QWIFICFG="scan",0    // Синхронное сканирование
+QWIFICFG: "scan","01:02:03:04:05:06","Quectel_WiFi_Test",-34,4
....
OK

AT+QWIFICFG="scan",1    // Асинхронное сканирование
OK
+QWIFICFG: "scandone",1    // URC: сканирование завершено
```

---

### 2.10. AT+QWIFICFG="scanresult" — Получить результаты сканирования

```
AT+QWIFICFG="scanresult"
```

Возвращает кэшированные результаты последнего сканирования.

**Пример:**
```
AT+QWIFICFG="scanresult"
+QWIFICFG: "scan","01:02:03:04:05:06","Quectel_WiFi_Test",-34,4
....
OK
```

---

### 2.11. AT+QWIFICFG="stastatus" — Состояние подключения STA

```
AT+QWIFICFG="stastatus"
```

**Ответ:** `+QWIFICFG: "stastatus",<state>,<SSID>,<MAC>,<channel>,<signal>`

| `<state>` | 0=отключён, 1=подключён |

**Пример:**
```
AT+QWIFICFG="stastatus"
+QWIFICFG: "stastatus",1,"MyAP","AA:BB:CC:DD:EE:FF",6,-55
OK
```

---

### 2.12. AT+QWIFICFG="sta_ip" — IP-адрес STA

```
AT+QWIFICFG="sta_ip"
```

**Ответ:** `+QWIFICFG: "sta_ip",<MAC>,<NETMASK>,<GATEWAY>,<pri_dns>,<sec_dns>,<IPv4>,<IPv6>`

**Пример:**
```
AT+QWIFICFG="sta_ip"
+QWIFICFG: "sta_ip","AA:BB:CC:DD:EE:FF","255.255.255.0","192.168.1.1","8.8.8.8","","192.168.1.100",""
OK
```

---

### 2.13. AT+QWIFICFG="speedlimit" — Ограничение скорости

```
AT+QWIFICFG="speedlimit"[,<speed_value>]
```

| Параметр | Описание |
|----------|----------|
| `<speed_value>` | 0-100 Мбит/с. 0=без ограничения. **Не сохраняется после перезапуска.** |

---

### 2.14. AT+QWIFICFG="datarate" — Проверка скорости передачи

```
AT+QWIFICFG="datarate","<mode>"[,<index>]
```

| `<mode>` | "AP" или "STA" |

---

### 2.15. AT+QWIFICFG="traffictransf" — Статистика трафика

```
AT+QWIFICFG="traffictransf","<mode>"[,<index>]
```

**Ответ:** содержит Rx/Tx байт.

---

### 2.16. AT+QWIFICFG="ap_isolate" — Изоляция AP-клиентов

```
AT+QWIFICFG="ap_isolate",<index>[,<ap_isolate>]
```

| Параметр | Значения |
|----------|---------|
| `<index>` | 0=AP0, 1=AP1 |
| `<ap_isolate>` | 0=отключить изоляцию, 1=включить изоляцию |

---

### 2.17. AT+QWIFICFG="access_profile" — Профиль доступа гостевого AP

```
AT+QWIFICFG="access_profile"[,<access_profile>]
```

| `<access_profile>` | 0=полный доступ (LAN+Internet), 1=только Internet |

---

### 2.18. AT+QWIFICFG="enablecfg" — Автозапуск Wi-Fi при загрузке

```
AT+QWIFICFG="enablecfg"[,<value>]
```

| `<value>` | 0=не запускать автоматически, 1=запускать автоматически |

**Характеристики:** Конфигурация сохраняется.

---

### 2.19. AT+QWIFICFG="bandcapability" — Диапазон частот

```
AT+QWIFICFG="bandcapability",<BandCapability>
```

| `<BandCapability>` | Значения |
|-------------------|---------|
| 0 | 2.4 GHz и 5 GHz (по умолчанию) |
| 1 | Только 2.4 GHz |
| 2 | Только 5 GHz |

**Примечание:** Только для FC21.

---

### 2.20. AT+QWIFICFG="mac_address" — MAC-адреса WLAN

```
AT+QWIFICFG="mac_address"
```

**Ответ:** `+QWIFICFG: "mac_address",<WLAN0_MAC>,<WLAN1_MAC>`

---

### 2.21. AT+QWIFICFG="fc20_21" — Выбор чипа FC20/FC21

```
AT+QWIFICFG="fc20_21",<num>
```

| `<num>` | 0=FC20, 1=FC21 |

---

### 2.22. AT+QWIFI — Включение/выключение Wi-Fi

```
AT+QWIFI=<value>
```

| `<value>` | 0=выключить Wi-Fi, 1=включить Wi-Fi |

**Важно:** Состояние **не сохраняется** по умолчанию после перезагрузки (для автостарта используйте `AT+QWIFICFG="enablecfg",1`).

**Пример:**
```
AT+QWIFI=1    // Включить Wi-Fi
OK
AT+QWIFI=0    // Выключить Wi-Fi
OK
```

---

### 2.23. AT+QWSSID — SSID Wi-Fi (legacy)

```
AT+QWSSID=<SSID>
```

| Параметр | Описание |
|----------|----------|
| `<SSID>` | Строка. По умолчанию: "QSoftAP" |

---

### 2.24. AT+QWSSIDHEX — Кодировка SSID

```
AT+QWSSIDHEX=<encode>
```

| `<encode>` | 0=строка (ASCII), 1=HEX |

---

### 2.25. AT+QWBCAST — Широковещательная передача SSID

```
AT+QWBCAST=<broadcast>
```

| `<broadcast>` | 0=скрыть SSID, 1=транслировать SSID |

---

### 2.26. AT+QWAUTH — Аутентификация (legacy)

```
AT+QWAUTH=<auth>,<encrypt>[,<password>]
```

| Параметр | Значения |
|----------|---------|
| `<auth>` | 1=Open, 3=WPA Personal, 4=WPA2 Personal, 5=WPA/WPA2 Personal |
| `<encrypt>` | 0=нет, 2=TKIP, 3=AES, 4=TKIP-AES |
| `<password>` | Пароль (по умолчанию: "1234567890") |

---

### 2.27. AT+QWMOCH — Режим частоты и канал (legacy)

```
AT+QWMOCH=<mode>,<channel>
```

| Параметр | Описание |
|----------|----------|
| `<mode>` | 1-15 — различные режимы 802.11 |
| `<channel>` | 0=авто, 1-13=2.4 GHz, 5 GHz каналы |

---

### 2.28. AT+QWISO — Изоляция AP-клиентов (legacy)

```
AT+QWISO=<isolation>
```

| `<isolation>` | 0=отключить, 1=включить |

---

### 2.29. AT+QWCLICNT — Число подключённых Wi-Fi клиентов

```
AT+QWCLICNT?
```

**Ответ:** `+QWCLICNT: <count>`

| `<count>` | Количество клиентов. Диапазон: 1-16. По умолчанию: 16. |

**Пример:**
```
AT+QWCLICNT?
+QWCLICNT: 16    // 16 клиентов подключено
OK
```

---

### 2.30. AT+QWRSTD — Восстановление настроек по умолчанию

```
AT+QWRSTD
```

Сбрасывает все Wi-Fi настройки на заводские значения. Принимает эффект немедленно. Конфигурация сохраняется.

**Пример:**
```
AT+QWRSTD    // Восстановить настройки по умолчанию
OK
```

---

### 2.31. AT+QWIFICON — Проверка интернет-подключения в AP-режиме

```
AT+QWIFICON
```

**Ответ:** `+QWIFICON: "status",<status>`

| `<status>` | 0=отключён, 1=подключён, 2=сигнал недоступен |

**Примечание:** Работает только когда Wi-Fi в AP-режиме.

**Пример:**
```
AT+QWIFICON
+QWIFICON: "status",0    // Нет подключения
OK
```

---

### 2.32. AT+QCFG="sdio_clk" — Частота WLAN SDIO

```
AT+QCFG="sdio_clk"[,<encode>]
```

| `<encode>` | Частота |
|-----------|--------|
| 0 | 50 МГц (по умолчанию) |
| 1 | 100 МГц |
| 2 | 200 МГц |
| 3 | 20 МГц |
| 4 | 25 МГц |
| 5 | 160 МГц |

**Характеристики:** Вступает в силу после перезагрузки.

**Пример:**
```
AT+QCFG="sdio_clk"
+QCFG: "sdio_clk",0    // Текущая частота 50 МГц
OK
AT+QCFG="sdio_clk",2   // Установить 200 МГц
OK
```

---

## Глава 3. URCs (Unsolicited Result Codes)

### 3.1. +QWIFIND — Статус подключения клиента к AP

После включения Wi-Fi (`AT+QWIFI=1`) автоматически приходит при подключении/отключении клиента.

```
+QWIFIND: <connect>,<MAC>
```

| Параметр | Значения |
|----------|---------|
| `<connect>` | 0=клиент отключился, 1=клиент подключился |
| `<MAC>` | MAC-адрес клиента. Формат: "0A:0B:0C:0D:0E:0F" |

**Примеры:**
```
+QWIFIND: 1,"0A:0B:0C:0D:0E:0F"    // Клиент подключился
+QWIFIND: 0,"0A:0B:0C:0D:0E:0F"    // Клиент отключился
```

---

### 3.2. +QWIFICFG="stastatus" — Статус подключения STA

Автоматически приходит при изменении состояния подключения в STA-режиме.

```
+QWIFICFG: "stastatus",<state>[,<SSID>]
```

| Параметр | Значения |
|----------|---------|
| `<state>` | 0=отключён, 1=подключён |
| `<SSID>` | SSID точки доступа (только при state=1) |

---

### 3.3. +QWIFICFG="scandone" — Завершение сканирования STA

После выполнения `AT+QWIFICFG="scan",1` (асинхронный режим).

```
+QWIFICFG: "scandone",<state>
```

| `<state>` | 1=сканирование завершено |

---

## Глава 4. Примеры конфигурации

### 4.1. Single AP Mode

```
AT+QWIFICFG="workmode",0           // Режим одиночной AP0
OK
AT+QWIFICFG="ssid",0,AP-MODE-TEST  // SSID AP0 = AP-MODE-TEST
OK
AT+QWIFICFG="channel",0,5          // Канал AP0 = 5
OK
AT+QWIFICFG="mode",0,4             // Стандарт 802.11b/g/n
OK
AT+QWIFICFG="auth",0,3,2,"1234567890"  // WPA2, TKIP-AES, пароль 1234567890
OK
AT+QWIFI=1                         // Включить Wi-Fi
OK
```

---

### 4.2. Single STA Mode

```
AT+QWIFICFG="workmode",1           // Режим одиночного STA
OK
AT+QWIFICFG="ssid",2,QSoftAP       // SSID точки доступа для подключения
OK
AT+QWIFICFG="auth",2,0             // Открытая аутентификация
OK
AT+QWIFI=1                         // Включить Wi-Fi
OK
```

---

### 4.3. AP0 + AP1 Mode (FC21)

```
AT+QWIFICFG="workmode",3           // Режим AP0 + AP1
OK
AT+QWIFICFG="ssid",0,QSoftAP-2.4G // SSID AP0 (2.4 GHz)
OK
AT+QWIFICFG="ssid",1,QSoftAP-5G   // SSID AP1 (5 GHz)
OK
AT+QWIFI=1                         // Включить Wi-Fi
OK
```

---

### 4.4. AP + STA Mode

```
AT+QWIFICFG="workmode",2           // Режим AP0 + STA
OK
AT+QWIFICFG="ssid",0,AP-MODE-TEST  // SSID AP0
OK
AT+QWIFICFG="ssid",2,QSoftAP       // SSID для подключения STA
OK
AT+QWIFICFG="auth",2,4,2,"1234567890"  // STA: WPA/WPA2, TKIP-AES
OK
AT+QWIFI=1                         // Включить Wi-Fi
OK
```

---

### 4.5. Сканирование точек доступа поблизости

```
AT+QWIFICFG="workmode",1           // STA-режим
OK
AT+QWIFI=1                         // Включить Wi-Fi
OK
// Синхронное сканирование:
AT+QWIFICFG="scan",0
+QWIFICFG: "scan","01:02:03:04:05:06","Quectel_WiFi_Test",-34,4
....
OK

// Асинхронное сканирование:
AT+QWIFICFG="scan",1
OK
+QWIFICFG: "scandone",1            // URC: сканирование завершено
AT+QWIFICFG="scanresult"           // Получить результаты
+QWIFICFG: "scan","01:02:03:04:05:06","Quectel_WiFi_Test",-34,4
....
OK
```

---

## Сокращения

| Аббревиатура | Расшифровка |
|-------------|-------------|
| AP | Access Point |
| STA | Station |
| SSID | Service Set Identifier |
| AES | Advanced Encryption Standard |
| TKIP | Temporal Key Integrity Protocol |
| WPA | Wi-Fi Protected Access |
| MAC | Media Access Control |
| SDIO | Secure Digital Input Output |
| ECM | Ethernet Control Model |
| DNS | Domain Name Server |
| URC | Unsolicited Result Code |

## Справочные документы

- [1] Quectel_FC20_Series_Hardware_Design
- [2] Quectel_FC21_Hardware_Design
