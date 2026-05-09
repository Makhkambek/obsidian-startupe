---
type: research
title: EC2x&EG2x&EG9x&EM05 Series GNSS Application Note v1.6
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, gnss, gps, glonass, bds, galileo, nmea, xtra, agps, supl]
source: quectel_ec2xeg2xeg9xem05_series_gnss_application_note_v1-6.pdf
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# EC2x&EG2x&EG9x&EM05 GNSS Application Note

Полное руководство по использованию GNSS (GPS, GLONASS, BeiDou, Galileo) на модулях Quectel EC2x/EG2x/EG9x/EM05. Описывает все AT-команды GNSS, форматы NMEA-сообщений, технологию gpsOneXTRA (assisted GNSS) и AGPS/SUPL.

---

## 1. Поддерживаемые системы навигации

| Система | Описание | NMEA-префикс |
|---------|----------|-------------|
| GPS | Global Positioning System (США) | GP |
| GLONASS | Global Navigation Satellite System (Россия) | GL / GN |
| BDS (BeiDou) | BeiDou Navigation Satellite System (Китай) | PQ |
| Galileo | Galileo Satellite Navigation System (ЕС) | GA |

**Поддержка gpsOneXTRA** — Qualcomm-технология для снижения TTFF до 18–30 секунд.

---

## 2. Процедура работы с GNSS

```
Шаг 1: Настройка → AT+QGPSCFG (до включения GNSS)
Шаг 2: Включение → AT+QGPS=1
Шаг 3: Чтение данных:
        - NMEA через порт usbnmea (автоматически)
        - AT+QGPSLOC=<mode> (разовый запрос позиции)
        - AT+QGPSGNMEA="GGA" и др. (чтение конкретных NMEA-предложений)
Шаг 4: Выключение → AT+QGPSEND
```

---

## 3. NMEA-сообщения

### GPS

| Тип | Описание |
|-----|----------|
| GPGGA | Fix Data (координаты, высота, кол-во спутников) |
| GPRMC | Recommended Minimum Specific GPS Data |
| GPGSV | GPS Satellites in View |
| GPGSA | GPS DOP and Active Satellites |
| GPVTG | Course Over Ground (курс и скорость) |

### GLONASS

| Тип | Описание |
|-----|----------|
| GLGSV | GLONASS Satellites in View |
| GNGSA | GNSS DOP and Active Satellites |
| GNGNS | GNSS Fix Data (комбинированная) |

### Galileo

| Тип | Описание |
|-----|----------|
| GAGSV | Galileo Satellites in View |

### BDS (BeiDou)

| Тип | Описание |
|-----|----------|
| PQGSV | BeiDou Satellites in View |
| PQGSA | BeiDou DOP and Active Satellites |

---

## 4. Команды AT+QGPSCFG

Конфигурация GNSS параметров. Все настройки сохраняются в NVRAM. Большинство требуют перезагрузки.

---

### 4.1. AT+QGPSCFG="outport" — Порт вывода NMEA

```
AT+QGPSCFG="outport"[,<out_port>]
```

| `<out_port>` | Описание |
|-------------|----------|
| `"none"` | Автовывод NMEA отключён |
| `"usbnmea"` | Вывод через USB NMEA порт (по умолчанию) |
| `"uartdebug"` | Вывод через UART debug порт |

- Время ответа: 300 мс
- Сохраняется в NVRAM

**Пример:**
```
AT+QGPSCFG="outport","usbnmea"
OK
```

---

### 4.2. AT+QGPSCFG="nmeasrc" — Источник NMEA для AT+QGPSGNMEA

```
AT+QGPSCFG="nmeasrc"[,<NMEA_src>]
```

| `<NMEA_src>` | Описание |
|-------------|----------|
| 0 | Отключить (нельзя использовать AT+QGPSGNMEA) |
| 1 | Включить (получать NMEA через AT+QGPSGNMEA) |

- Время ответа: 300 мс
- Сохраняется в NVRAM

**Пример:**
```
AT+QGPSCFG="nmeasrc",1
OK
```

---

### 4.3. AT+QGPSCFG="gpsnmeatype" — Типы GPS NMEA

```
AT+QGPSCFG="gpsnmeatype"[,<GPS_NMEA_type>]
```

XOR-битовая маска:

| Значение | Тип NMEA |
|----------|----------|
| 0 | Все отключены |
| 1 | GPGGA |
| 2 | GPRMC |
| 4 | GPGSV |
| 8 | GPGSA |
| 16 | GPVTG |
| 31 | Все включены (1+2+4+8+16) |

- Требует перезагрузки
- Сохраняется в NVRAM

**Пример (включить GGA + RMC):**
```
AT+QGPSCFG="gpsnmeatype",3
OK
```

---

### 4.4. AT+QGPSCFG="glonassnmeatype" — Типы GLONASS NMEA

```
AT+QGPSCFG="glonassnmeatype"[,<GLONASS_NMEA_type>]
```

| Значение | Тип NMEA |
|----------|----------|
| 0 | Все отключены |
| 1 | GLGSV |
| 2 | GNGSA |
| 4 | GNGNS |

- Требует перезагрузки, сохраняется в NVRAM

---

### 4.5. AT+QGPSCFG="galileonmeatype" — Типы Galileo NMEA

```
AT+QGPSCFG="galileonmeatype"[,<Galileo_NMEA_type>]
```

| Значение | Тип NMEA |
|----------|----------|
| 0 | Отключить |
| 1 | GAGSV |

- Требует перезагрузки, сохраняется в NVRAM

---

### 4.6. AT+QGPSCFG="beidounmeatype" — Типы BeiDou NMEA

```
AT+QGPSCFG="beidounmeatype"[,<BeiDou_NMEA_type>]
```

| Значение | Тип NMEA |
|----------|----------|
| 0 | Все отключены |
| 1 | PQGSA |
| 2 | PQGSV |

- Требует перезагрузки, сохраняется в NVRAM

---

### 4.7. AT+QGPSCFG="gnssconfig" — Конфигурация созвездий GNSS

```
AT+QGPSCFG="gnssconfig"[,<GNSS_config>]
```

| Значение | Активные системы |
|----------|-----------------|
| 0 | GPS only |
| 1 | GPS + GLONASS + BDS + Galileo |
| 2 | GPS + GLONASS + BDS |
| 3 | GPS + GLONASS + Galileo |
| 4 | GPS + GLONASS |
| 5 | GPS + BDS + Galileo |
| 6 | GPS + Galileo |

- Требует перезагрузки, сохраняется в NVRAM

**Пример (включить все созвездия):**
```
AT+QGPSCFG="gnssconfig",1
OK
```

---

### 4.8. AT+QGPSCFG="odpcontrol" — Режим ODP (On-Demand Positioning)

```
AT+QGPSCFG="odpcontrol"[,<ODP_control>]
```

| `<ODP_control>` | Описание |
|----------------|----------|
| 0 | ODP отключён |
| 1 | Low power mode |
| 2 | Ready mode |

- Требует перезагрузки, сохраняется в NVRAM

---

### 4.9. AT+QGPSCFG="dpoenable" — DPO Mode (Dynamic Power Optimization)

```
AT+QGPSCFG="dpoenable"[,<DPO_enable>]
```

| `<DPO_enable>` | Описание |
|---------------|----------|
| 0 | DPO отключён |
| 1 | DPO с динамическим duty cycle |
| 2 | DPO только при питании от батареи |

- Вступает в силу немедленно, НЕ сохраняется

---

### 4.10. AT+QGPSCFG="gsvextnmeatype" — Extended GGSV

```
AT+QGPSCFG="gsvextnmeatype"[,<gsvext_NMEA_type>]
```

| `<gsvext_NMEA_type>` | Описание |
|---------------------|----------|
| 0 | Расширенный GGSV отключён |
| 1 | Расширенный GGSV включён |

- Требует перезагрузки, сохраняется в NVRAM

---

### 4.11. AT+QGPSCFG="plane" — Режим плоскости MO AGPS

```
AT+QGPSCFG="plane"[,<plane>]
```

| `<plane>` | Описание |
|----------|----------|
| 0 | User plane без SSL |
| 1 | User plane с SSL |
| 2 | Control plane |

- Требует перезагрузки, сохраняется в NVRAM

---

### 4.12. AT+QGPSCFG="autogps" — Автозапуск GNSS при включении

```
AT+QGPSCFG="autogps"[,<autoGPS>]
```

| `<autoGPS>` | Описание |
|------------|----------|
| 0 | Не запускать GNSS автоматически |
| 1 | Запускать GNSS автоматически при включении |

- Требует перезагрузки, сохраняется в NVRAM

---

### 4.13. AT+QGPSCFG="suplver" — Версия протокола SUPL

```
AT+QGPSCFG="suplver"[,<SUPL_version>]
```

| `<SUPL_version>` | Описание |
|-----------------|----------|
| 1 | SUPL версия 1.0 |
| 2 | SUPL версия 2.0 (по умолчанию) |

- Требует перезагрузки, сохраняется в NVRAM

---

### 4.14. AT+QGPSCFG="agpsposmode" — Режим позиционирования AGPS

```
AT+QGPSCFG="agpsposmode"[,<AGPS_posmode>]
```

Битовая маска режимов (Range: 0–4294967295):

| Бит | Режим |
|-----|-------|
| 0 | Standalone |
| 1 | UP MS-based |
| 2 | UP MS-assisted |
| 3 | CP MS-based (2G) |
| 4 | CP MS-assisted (2G) |
| 5 | CP UE-based (3G) |
| 6 | CP UE-assisted (3G) |
| 7 | UP network measurement report (2G) |
| 8 | UP MS-based (4G) |
| 9 | UP MS-assisted (4G) |
| 10 | CP MS-based (4G) |
| 11 | CP MS-assisted (4G) |
| 16 | Autonomous fallback для SUPL-MSB |
| 17 | A-GLONASS UP MS-based 3G |
| 18 | A-GLONASS UP MS-assisted 3G |
| 19 | A-GLONASS CP MS-based 3G |
| 20 | A-GLONASS CP MS-assisted 3G |
| 21 | A-GLONASS UP MS-based 4G |
| 22 | A-GLONASS UP MS-assisted 4G |
| 23 | A-GLONASS CP MS-based 4G |
| 24 | A-GLONASS CP MS-assisted 4G |

Значения по умолчанию: **775** (China Unicom/Telecom/Mobile) или **33488767** (другие SIM).

---

### 4.15. AT+QGPSCFG="lbsapn" — APN для AGNSS позиционирования

```
AT+QGPSCFG="lbsapn"[,<system_type>,<PDP_type>,<APN>]
```

| `<system_type>` | Описание |
|----------------|----------|
| 0 | Disable |
| 1 | CDMA |
| 2 | HDR |
| 4 | GSM |
| 8 | WCDMA |
| 16 | LTE |

| `<PDP_type>` | Описание |
|-------------|----------|
| 0 | Disable |
| 1 | IPv4 |
| 2 | IPv6 |
| 3 | IPv4v6 |
| 4 | PPP |

`<APN>` — строка APN, например `"CMNET"`, `"CTNET"`.

---

### 4.16. AT+QGPSCFG="agnssprotocol" — Протоколы AGNSS

```
AT+QGPSCFG="agnssprotocol"[,<AGPS_lp>,<AGLONASS_lp>]
```

**AGPS LPP (`<AGPS_lp>`)** — XOR-маска, default=3:
| 1 | User plane LPP |
| 2 | Control plane LPP |

**AGLONASS (`<AGLONASS_lp>`)** — XOR-маска, default=1287:
| 1 | Control plane RRLP |
| 2 | Control plane RRC |
| 4 | Control plane LPP |
| 256 | User plane RRLP |
| 1024 | User plane LPP |

---

### 4.17. AT+QGPSCFG="fixfreq" — Частота вывода NMEA

```
AT+QGPSCFG="fixfreq"[,<freq>]
```

Задаётся только при выключенном GNSS.

| `<freq>` | Описание |
|---------|----------|
| 1 | 1 Гц (по умолчанию) |
| 2 | 2 Гц |
| 5 | 5 Гц |
| 10 | 10 Гц |

> При частоте > 1 Гц: GGA, RMC, VTG, GSA выводятся с заданной частотой; GSV всегда 1 Гц.  
> Прошивки R06 (например EC25JLFAR06A01M4): реальная частота 4 Гц при настройке 5 Гц.

---

## 5. AT+QGPSDEL — Удаление данных помощи (Assistance Data)

Используется для принудительного запуска GNSS в режимах cold/warm/hot start. Выполняется только при выключенном GNSS.

```
AT+QGPSDEL=?                     // Список поддерживаемых типов
AT+QGPSDEL=<delete_type>         // Удалить данные
```

| `<delete_type>` | Описание |
|----------------|----------|
| 0 | Удалить все данные → Cold Start |
| 1 | Ничего не удалять → Hot Start (если условия соблюдены) |
| 2 | Удалить часть данных → Warm Start (если условия соблюдены) |
| 3 | Удалить данные gpsOneXTRA |

- Время ответа: 300 мс
- Вступает в силу немедленно

---

## 6. AT+QGPS — Включение GNSS

```
AT+QGPS=?                                              // Тест
AT+QGPS?                                               // Чтение состояния
AT+QGPS=<GNSS_mode>[,<fix_maxtime>[,<fix_maxdist>[,<fix_count>[,<fix_rate>]]]]
```

### Параметры

| Параметр | Тип | Диапазон | По умолч. | Описание |
|----------|-----|----------|-----------|----------|
| `<GNSS_state>` | Integer | 0/1 | — | 0=OFF, 1=ON |
| `<GNSS_mode>` | Integer | 1–4 | — | Режим работы |
| `<fix_maxtime>` | Integer | 1–255 | 255 | Макс. время позиционирования, сек |
| `<fix_maxdist>` | Integer | 1–1000 | 50 | Порог точности, м |
| `<fix_count>` | Integer | 0–1000 | 0 | 0=непрерывно, N=N раз |
| `<fix_rate>` | Integer | 1–4 | 1 | Интервал между фиксами, сек |

### Режимы GNSS (`<GNSS_mode>`)

| Значение | Режим |
|----------|-------|
| 1 | Stand-alone (автономный) |
| 2 | MS-based (AGPS, вычисление на устройстве) |
| 3 | MS-assisted (AGPS, вычисление на сервере) |
| 4 | Speed-optimal |

- Не сохраняется в NVRAM, вступает немедленно

**Пример включения в автономном режиме:**
```
AT+QGPS=1
OK
```

**Пример: 10 фиксов с интервалом 2 сек, точность 20 м:**
```
AT+QGPS=1,255,20,10,2
OK
```

---

## 7. AT+QGPSEND — Выключение GNSS

```
AT+QGPSEND=?     // OK или ERROR
AT+QGPSEND?      // OK или ERROR
AT+QGPSEND       // Выключить GNSS
```

- Время ответа: 300 мс
- Вступает немедленно

**Пример:**
```
AT+QGPSEND
OK
```

---

## 8. AT+QGPSLOC — Получение данных позиционирования

Требует предварительного включения GNSS через `AT+QGPS`.

```
AT+QGPSLOC=?              // Тест
AT+QGPSLOC=<mode>         // Запрос позиции
```

**Ответ:**
```
+QGPSLOC: <UTC>,<latitude>,<longitude>,<HDOP>,<altitude>,<fix>,<COG>,<spkm>,<spkn>,<date>,<nsat>
```

### Параметры запроса

| `<mode>` | Формат координат |
|---------|-----------------|
| 0 | ddmm.mmmmN/S, dddmm.mmmmE/W (GPGGA) |
| 1 | ddmm.mmmmmmN/S, dddmm.mmmmmmE/W (GPGGA) |
| 2 | (-)dd.ddddd, (-)ddd.ddddd (десятичные градусы) |

### Параметры ответа

| Поле | Описание |
|------|----------|
| `<UTC>` | UTC время формат hhmmss.sss |
| `<latitude>` | Широта (формат зависит от mode) |
| `<longitude>` | Долгота (формат зависит от mode) |
| `<HDOP>` | Горизонтальная точность (0.5–99.9) |
| `<altitude>` | Высота над уровнем моря, м |
| `<fix>` | 2=2D позиционирование, 3=3D |
| `<COG>` | Курс относительно севера, ddd.mm (0–359) |
| `<spkm>` | Скорость, км/ч |
| `<spkn>` | Скорость, узлы |
| `<date>` | Дата UTC, формат ddmmyy |
| `<nsat>` | Кол-во спутников (00–12) |

**Пример:**
```
AT+QGPS=1
OK
AT+QGPSLOC=0
+QGPSLOC: 063416.400,3143.2951N,11713.0655E,0.6,224.9,2,162.57,17.6,9.5,110620,07
OK
```

---

## 9. AT+QGPSSUPLURL — Настройка URL SUPL-сервера

```
AT+QGPSSUPLURL=?              // Тест
AT+QGPSSUPLURL?               // Чтение
AT+QGPSSUPLURL=<SUPL_URL>    // Запись
```

| `<SUPL_URL>` | Формат: "URL:port" |
|-------------|-------------------|
| Примеры | `"supl.nokia.com"`, `"192.0.2.2"`, `"example.com:7275"` |

По умолчанию порт: **7275** (если не указан).

- Вступает немедленно, сохраняется в NVRAM

---

## 10. AT+QGPSSUPLCA — Инъекция SUPL-сертификата

```
AT+QGPSSUPLCA=?                     // OK
AT+QGPSSUPLCA?                      // OK или ERROR
AT+QGPSSUPLCA=<CA_file_name>        // Инъекция сертификата
```

`<CA_file_name>` — имя файла сертификата (предварительно загружается через AT+QFUPL).

- Вступает немедленно

---

## 11. AT+QGPSGNMEA — Получение NMEA-предложений

Требует `AT+QGPSCFG="nmeasrc",1` и запущенного GNSS.

```
AT+QGPSGNMEA=?           // Список поддерживаемых типов
AT+QGPSGNMEA="GGA"       // Запрос GGA
AT+QGPSGNMEA="RMC"       // Запрос RMC
AT+QGPSGNMEA="GSV"       // Запрос GSV
AT+QGPSGNMEA="GSA"       // Запрос GSA
AT+QGPSGNMEA="VTG"       // Запрос VTG
AT+QGPSGNMEA="GNS"       // Запрос GNS
```

**Ответ:**
```
[+QGPSGNMEA: <NMEA_sentence>]
[...]
OK
```

| `<NMEA_type>` | Описание |
|--------------|----------|
| `"GGA"` | GGA (Global Positioning Fix Data) |
| `"RMC"` | RMC (Recommended Minimum Data) |
| `"GSV"` | GSV (Satellites in View) |
| `"GSA"` | GSA (DOP and Active Satellites) |
| `"VTG"` | VTG (Course Over Ground) |
| `"GNS"` | GNS (GNSS Fix Data) |

- Вступает немедленно, не сохраняется

---

## 12. AT+QGPSXTRA — gpsOneXTRA Assistance

Включает/отключает функцию gpsOneXTRA (улучшение TTFF через предзагруженные эфемериды).

```
AT+QGPSXTRA=?              // Список поддерживаемых значений
AT+QGPSXTRA?               // Чтение состояния
AT+QGPSXTRA=<XTRA_enable>  // Установка
```

| `<XTRA_enable>` | Описание |
|----------------|----------|
| 0 | Отключить gpsOneXTRA |
| 1 | Включить gpsOneXTRA |

- Вступает немедленно, сохраняется в NVRAM

---

## 13. AT+QGPSXTRATIME — Инъекция времени gpsOneXTRA

Инъекция текущего времени в GNSS-движок (необходима перед AT+QGPSXTRADATA).

```
AT+QGPSXTRATIME=?                                          // Тест
AT+QGPSXTRATIME=<type>,<xtratime>,<UTC>,<force>,<uncrtn>  // Запись
```

### Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `<type>` | Integer | 0=вручную |
| `<xtratime>` | String | Текущее UTC время формат "yyyy/mm/dd,hh:mm:ss" |
| `<UTC>` | Integer | 0=GPS time, 1=UTC time (рекомендуется) |
| `<force>` | Integer | 0=не форсировать, 1=форсировать (рекомендуется) |
| `<uncrtn>` | Integer | Неопределённость времени, мс. По умолч.: 3500 |

**Пример:**
```
AT+QGPSXTRATIME=0,"2019/01/05,08:30:30",1,1,3500
OK
```

---

## 14. AT+QGPSXTRADATA — Инъекция файла данных gpsOneXTRA

Инъекция xtra-файла в GNSS-движок. Перед использованием: включить gpsOneXTRA (`AT+QGPSXTRA=1`), загрузить файл в RAM или UFS, ввести время (`AT+QGPSXTRATIME`).

```
AT+QGPSXTRADATA=?               // Показать имена файлов
AT+QGPSXTRADATA?                // Статус: срок действия и время инъекции
AT+QGPSXTRADATA=<xtradatafilename>   // Инъекция файла
```

### Параметры ответа на чтение

| Параметр | Описание |
|----------|----------|
| `<xtra_data_durtime>` | Срок действия файла (мин): 0=файла нет/просрочен, 1–10080=срок в минутах |
| `<injected_data_time>` | Начало срока действия, формат "yyyy/mm/dd,hh:mm:ss" |

| `<xtradatafilename>` | Пример |
|--------------------|--------|
| Имя файла в RAM | `"RAM:xtra2.bin"`, `"RAM:xtra3grc.bin"` |

- Время ответа: 1 сек
- Сохраняется в NVRAM

### Файлы gpsOneXTRA

| Файл | Поддерживаемые системы | URL |
|------|------------------------|-----|
| xtra2.bin | GPS + GLONASS | xtrapath4.izatcloud.net/xtra2.bin |
| xtra3grc.bin | GPS + GLONASS + BDS | xtrapath5.izatcloud.net/xtra3grc.bin |
| xtra3grcej.bin | GPS + GLONASS + BDS + Galileo | xtrapath6.izatcloud.net/xtra3grcej.bin |

> После успешной инъекции файл можно удалить из RAM/UFS.  
> При перезагрузке модуля — необходимо повторно вводить время и файл.

---

## 15. AT+QGPSPAI — Информация о помощи позиционирования

Возвращает данные о точности позиционирования. Требует запущенного GNSS и успешного фикса.

```
AT+QGPSPAI=?              // Список поддерживаемых индексов
AT+QGPSPAI=<index>        // Запрос конкретного параметра
```

**Ответ:**
```
+QGPSPAI: <UTC>,<value>
```

| `<index>` | Параметр | Единица |
|----------|----------|---------|
| 1 | Heading Uncertainty | градус |
| 2 | Speed Uncertainty | м/с |
| 3 | Vertical Uncertainty | м |
| 4 | Time Uncertainty | мс |
| 5 | Circular Horizontal Position Uncertainty | м |

- Вступает немедленно

---

## 16. Примеры использования

### Пример 1: Базовое включение/выключение GNSS

```
AT+QGPS=1                    // Включить GNSS (автономный режим)
OK
// NMEA выводится через usbnmea порт автоматически
AT+QGPSLOC=0                 // Запросить текущую позицию
+QGPSLOC: 063416.400,3143.2951N,11713.0655E,0.6,224.9,2,162.57,17.6,9.5,110620,07
OK
AT+QGPSEND                   // Выключить GNSS
OK
```

### Пример 2: Чтение NMEA через AT+QGPSGNMEA

```
AT+QGPSCFG="nmeasrc",1       // Включить источник NMEA для AT+QGPSGNMEA
OK
AT+QGPS=1
OK
AT+QGPSGNMEA="GGA"           // Получить GGA предложение
+QGPSGNMEA: $GPGGA,103647.0,3150.721154,N,11711.925873,E,1,02,4.7,59.8,M,-2.0,M,,*77
OK
AT+QGPSCFG="nmeasrc",0       // Отключить источник
OK
AT+QGPSGNMEA="GGA"           // Теперь вернёт ошибку
+CME ERROR: 507               // Function not enabled
```

### Пример 3: Полная процедура gpsOneXTRA

```
AT+QGPSXTRA=1
OK
// Активировать gpsOneXTRA Assistance. Проверить валидность файла:
AT+QGPSXTRADATA?
// Если файл устарел или отсутствует, загрузить файл:
// (скачать xtra2.bin с http://xtrapath1.izatcloud.net/xtra2.bin на ПК/MCU)
AT+QFUPL="RAM:xtra2.bin",59748,60    // Загрузить файл в RAM модуля
OK
AT+QGPSXTRATIME=0,"2019/01/05,08:30:30",1,1,3500   // Ввести время
OK
AT+QGPSXTRADATA="RAM:xtra2.bin"     // Инъекция файла в GNSS-движок
OK
AT+QFDEL="RAM:xtra2.bin"            // Удалить файл из RAM
OK
AT+QGPS=1                           // Включить GNSS
OK
```

> После перезагрузки нужно повторить инъекцию времени и файла.

---

## 17. Коды ошибок GNSS

| `<errcode>` | Описание |
|------------|----------|
| 501 | Invalid parameter(s) |
| 502 | Operation not supported |
| 503 | GNSS subsystem busy |
| 504 | Session is ongoing |
| 505 | Session not active |
| 506 | Operation timeout |
| 507 | Function not enabled |
| 508 | Time information error |
| 509 | XTRA not enabled |
| 510 | XTRA file opening failed |
| 511 | Bad CRC for XTRA data file |
| 512 | Validity time is out of range |
| 513 | Internal resource error |
| 514 | GNSS locked |
| 515 | End by E911 |
| 516 | Not fixed now |
| 517 | CMUX port is not opened |
| 549 | Unknown error |

---

## 18. Сводная таблица AT-команд

| Команда | Описание |
|---------|----------|
| `AT+QGPSCFG="outport"` | Порт вывода NMEA |
| `AT+QGPSCFG="nmeasrc"` | Источник NMEA для AT+QGPSGNMEA |
| `AT+QGPSCFG="gpsnmeatype"` | Типы GPS NMEA (бitmask) |
| `AT+QGPSCFG="glonassnmeatype"` | Типы GLONASS NMEA |
| `AT+QGPSCFG="galileonmeatype"` | Типы Galileo NMEA |
| `AT+QGPSCFG="beidounmeatype"` | Типы BeiDou NMEA |
| `AT+QGPSCFG="gnssconfig"` | Выбор созвездий |
| `AT+QGPSCFG="odpcontrol"` | Режим ODP |
| `AT+QGPSCFG="dpoenable"` | Dynamic Power Optimization |
| `AT+QGPSCFG="gsvextnmeatype"` | Расширенный GGSV |
| `AT+QGPSCFG="plane"` | Плоскость MO AGPS |
| `AT+QGPSCFG="autogps"` | Автозапуск при включении |
| `AT+QGPSCFG="suplver"` | Версия SUPL протокола |
| `AT+QGPSCFG="agpsposmode"` | Режим позиционирования AGPS |
| `AT+QGPSCFG="lbsapn"` | APN для AGNSS |
| `AT+QGPSCFG="agnssprotocol"` | Протоколы AGNSS |
| `AT+QGPSCFG="fixfreq"` | Частота вывода NMEA |
| `AT+QGPSDEL` | Удаление данных помощи |
| `AT+QGPS` | Включение GNSS |
| `AT+QGPSEND` | Выключение GNSS |
| `AT+QGPSLOC` | Получение позиции |
| `AT+QGPSSUPLURL` | URL SUPL-сервера |
| `AT+QGPSSUPLCA` | SUPL-сертификат |
| `AT+QGPSGNMEA` | Получение NMEA-предложений |
| `AT+QGPSXTRA` | gpsOneXTRA enable/disable |
| `AT+QGPSXTRATIME` | Инъекция времени gpsOneXTRA |
| `AT+QGPSXTRADATA` | Инъекция файла gpsOneXTRA |
| `AT+QGPSPAI` | Информация о точности позиционирования |

---

## 19. Сокращения и термины

| Аббревиатура | Расшифровка |
|-------------|-------------|
| AGPS | Assisted GPS |
| APN | Access Point Name |
| BDS | BeiDou Navigation Satellite System |
| DOP | Dilution of Precision |
| DPO | Dynamic Power Optimization |
| GGA | Global Positioning System Fix Data |
| GLONASS | Global Navigation Satellite System |
| GNSS | Global Navigation Satellite System |
| gpsOneXTRA | Qualcomm Auxiliary Positioning Technology |
| GSA | GPS DOP and Active Satellites |
| GSV | GNSS Satellites in View |
| HDOP | Horizontal DOP |
| LPP | LTE Positioning Protocol |
| NMEA | National Marine Electronics Association 0183 |
| NVRAM | Non-Volatile Random Access Memory |
| ODP | On-Demand Positioning |
| RMC | Recommended Minimum Specific GNSS Data |
| SNTP | Simple Network Time Protocol |
| SSL | Secure Sockets Layer |
| SUPL | Secure User Plane Location |
| TTFF | Time to First Fix |
| UFS | User File System |
| VTG | Course Over Ground |

---

## 20. Связанные документы

- Quectel_EC2x&EG2x&EG9x&EM05_Series_FILE_Application_Note
- Quectel_QCOM_User_Guide
