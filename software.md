---
type: research
title: EC25-EUX — Software, Firmware, AT-команды
created: 2026-05-09
updated: 2026-05-09
status: active
tags: [firmware, at-commands, quecopen, software]
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Software & Firmware — Quectel EC25-EUX

← [[quectel-ec25-gateway]]

---

## Два типа прошивки — важно понять разницу

| Тип | Что это | Когда используется |
|-----|---------|-------------------|
| **Standard AT firmware** | EC25 = просто модем. Хост управляет через AT-команды. | Большинство OEM IoT-шлюзов. OEM-код на хосте, не в EC25. |
| **QuecOpen firmware** | EC25 = embedded Linux-компьютер. Приложение работает прямо на модуле. | Когда EC25 — единственный процессор. |

**Как определить какая стоит:**
```
AT+QGMR
→ EC25EUXGAR08A09M1G        # Standard firmware
→ EC25EUXGAR08A09M1G_...QUECOPEN   # QuecOpen
```

---

## Версии прошивки (известные)

| Версия | Статус |
|--------|--------|
| `EC25EUXGAR06A06M4G_01.005.01.005` | Старая R06 серия |
| `EC25EUXGAR08A05M1G_01.001.01.001` | R08 ранняя |
| `EC25EUXGAR08A07M1G_01.001.01.001` | R08 |
| `EC25EUXGAR08A09M1G` | R08 стабильная |
| `EC25EUXGAR08A15M1G_20.200.20.200` | Последняя известная (2024) |

⚠️ **R06 и R08 несовместимы.** Перепутаешь версию → модуль умрёт навсегда.

---

## AT-команды (основные)

### Диагностика и инициализация
```
ATI                              # Модель
AT+QGMR                         # Версия прошивки
AT+CIMI                         # IMSI (SIM)
AT+CGSN                         # IMEI
AT+CSQ                          # Сигнал (0-31, 99=нет)
AT+CPSI?                        # Подробно: сеть, RAT, полоса
AT+CREG?                        # Регистрация в сети
AT+COPS?                        # Текущий оператор
```

### Подключение к интернету
```
AT+CFUN=1                       # Включить модем
AT+CPIN?                        # SIM готов? → +CPIN: READY
AT+CGDCONT=1,"IP","<APN>"      # Настроить APN
AT+CGACT=1,1                    # Активировать PDP контекст
AT+CGPADDR=1                    # Получить IP
AT+QPING=1,"8.8.8.8"           # Пинг-тест
AT+QNTP=1,"pool.ntp.org"       # Синхронизация времени
```

### MQTT (для IoT-платформ)
```
AT+QMTCFG="recv/mode",0,0,1   # Режим получения (буферный)
AT+QMTOPEN=0,"<broker>",1883  # Подключиться к брокеру
AT+QMTCONN=0,"<clientID>","<user>","<pass>"  # MQTT CONNECT
AT+QMTCONN?                    # Статус подключения
AT+QMTSUB=0,1,"<topic>",1     # Подписаться (QoS 1)
AT+QMTPUBEX=0,1,1,0,"<topic>",<len>  # Публикация
AT+QMTRECV=0,1                 # Прочитать буферное сообщение
AT+QMTDISC=0                   # Disconnect
AT+QMTCLOSE=0                  # Закрыть TCP
```

### GNSS / GPS
```
AT+QGPS=1                      # Включить GNSS
AT+QGPSLOC=2                   # Получить координаты (decimal degrees)
AT+QGPSEND                     # Выключить GNSS
AT+QGPSCFG="nmeasrc",1        # NMEA на UART
AT+QGPSCFG="gpsnmeatype",31   # Все типы NMEA
```

### HTTP
```
AT+QHTTPCFG="contextid",1     # PDP контекст для HTTP
AT+QHTTPURL=<len>,80          # URL (потом Ctrl+Z)
AT+QHTTPGET=80                 # GET запрос
AT+QHTTPREAD=80                # Прочитать ответ
AT+QHTTPPOST=<len>,80,80      # POST запрос
```

### Управление питанием
```
AT+QSCLK=1                    # Включить sleep mode
AT+QSCLK=0                    # Выключить sleep mode
# DTR HIGH → sleep, DTR LOW → wake
# RI пульсирует 120ms при URC в sleep
```

### OTA обновление прошивки
```
AT+QFOTADL="http://<url>/delta.bin"  # Начать DFOTA
# URC: +QIND: "FOTA","HTTPSTART"
# URC: +QIND: "FOTA","END",0         # 0=успех
```

### Управление ADB (только QuecOpen)
```
AT+QADBKEY?                    # Получить challenge-код → отправить в Quectel для пароля
AT+QADBKEY="<passcode>"       # Ввести passcode от Quectel
AT+QCFG="usbcfg",0x2C7C,0x0125,1,1,1,1,1,1,0  # Включить ADB интерфейс
```

---

## QuecOpen SDK

EC25 внутри работает на ARM Cortex-A7 с Linux 3.18. QuecOpen открывает доступ к этому Linux.

### Структура SDK
```
ql-ol-sdk/
├── ql-ol-bootloader/      # Bootloader
├── ql-ol-crosstool/       # Кросс-компилятор (ARMv7a gnueabihf)
│   └── ql-ol-crosstool-env-init   # source этого файла сначала
├── ql-ol-extsdk/          # Quectel API headers и библиотеки
├── ql-ol-kernel/          # Linux 3.18 kernel source для MDM9607
└── ql-ol-rootfs/          # Pre-built root filesystem (~20 MB)
```

Пользовательское приложение живёт в `/usrdata` (100 MB, read-write).

### Как получить SDK
SDK **не публичный**. Нужно написать в Quectel:
- Email: support@quectel.com
- Указать: компания, регион, задача, ожидаемый объём производства

### Сборка и деплой
```bash
# Инициализировать toolchain
source ql-ol-sdk/ql-ol-crosstool/ql-ol-crosstool-env-init

# Собрать пример
cd ql-ol-extsdk/example/HelloWorld
mkdir build && cd build && cmake .. && make

# Залить на модуль
adb push helloworld /usrdata/
adb shell chmod +x /usrdata/helloworld
adb shell /usrdata/helloworld
```

### Ресурсы QuecOpen
- Примеры: https://github.com/bacnh85/Quectel_QuecOpen_Examples
- Go wrapper: https://github.com/bacnh85/go-quecopen
- Гайд: https://bacnh.com/quectel-quecopen-development-guide/
- Презентация PDF: https://sisoog.com/wp-content/uploads/2019/01/Quectel_EC25EC21EC20-R2.0-QuecOpen_Solution_Presentation_V1.0.pdf

---

## OpenWrt поддержка

EC25 поддерживается в OpenWrt через:
- `qmi_wwan` драйвер — QMI протокол
- `/dev/cdc-wdm0` — QMI интерфейс  
- `GobiNet` — альтернативный драйвер
- AT-порты работают стандартно через `option` драйвер

Форум: https://forum.openwrt.org/t/openwrt-and-qmi-mode-lte-quectel-ec25-e-raw-ip/97680

---

## Инструменты

| Инструмент | Назначение | Ссылка |
|-----------|-----------|--------|
| QFlash v5.8/5.9 | Windows прошивальщик | Запрос у Quectel support |
| QFirehose | Linux/macOS прошивальщик | Запрос у Quectel support |
| bkerler/edl | Open-source EDL/dump/flash | https://github.com/bkerler/edl |
| Quectel USB Driver | Windows драйвер | https://www.quectel.com/download-zone/ |
| bacnh85 Linux Driver | Linux USB драйвер | https://github.com/bacnh85/Quectel_Linux_USB_Driver |
| screen / minicom | AT консоль | Стандартный Linux/macOS |
