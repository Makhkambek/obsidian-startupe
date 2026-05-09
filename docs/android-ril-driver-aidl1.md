---
type: research
title: Quectel Android RIL Driver AIDL1 V4.2
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, driver, android, ril, aidl]
source: quectel_android_ril_driver_aidl1_v4-2_en.zip
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Quectel Android RIL Driver AIDL1 V4.2

## Описание

Драйвер RIL (Radio Interface Layer) для Android-устройств, использующий интерфейс AIDL версии 1. Предназначен для модемов Quectel серий EC/EG/EP/EM/BG/AG и обеспечивает связь между Android Telephony Framework и аппаратным модемом по протоколу AT-команд. Пакет включает готовые скомпилированные бинарники для 32-битных (armeabi-v7a) и 64-битных (arm64-v8a) платформ, а также GNSS-драйвер на базе AIDL HAL v2.

## Структура пакета (полный список файлов)

```
Quectel_Android_RIL_Driver_aidl1_V4.2/
├── RIL_32bits/
│   ├── chat32                   # PPP chat utility (32-bit)
│   ├── ip-down32                # PPP ip-down скрипт
│   ├── ip-up32                  # PPP ip-up скрипт
│   ├── libreference-ril.so      # Основная библиотека RIL (32-bit)
│   ├── libril.so                # Библиотека RIL runtime (32-bit)
│   └── ql-ril.conf              # Файл конфигурации RIL
├── RIL_64bits/
│   ├── chat                     # PPP chat utility (64-bit)
│   ├── ip-down                  # PPP ip-down скрипт
│   ├── ip-up                    # PPP ip-up скрипт
│   ├── libreference-ril.so      # Основная библиотека RIL (64-bit)
│   ├── libril.so                # Библиотека RIL runtime (64-bit)
│   └── ql-ril.conf              # Файл конфигурации RIL
├── GNSS_32bits/
│   ├── gps.default.so           # GNSS HAL библиотека (32-bit)
│   ├── gps_cfg.inf              # Конфигурация GNSS
│   ├── gnss-default.rc          # Android init скрипт для GNSS сервиса
│   └── gnss-default.xml         # VINTF manifest для GNSS HAL
├── GNSS_64bits/
│   ├── android.hardware.gnss-service.example  # GNSS HAL сервис (64-bit)
│   ├── gps.default.so           # GNSS HAL библиотека (64-bit)
│   ├── gps_cfg.inf              # Конфигурация GNSS
│   ├── gnss-default.rc          # Android init скрипт
│   └── gnss-default.xml         # VINTF manifest
├── tools/
│   ├── arm64-v8a/
│   │   ├── QAndroidLog          # Утилита сбора логов (64-bit)
│   │   ├── QFirehose            # Утилита прошивки модема (64-bit)
│   │   ├── iperf                # Утилита тестирования пропускной способности
│   │   └── mpstat               # Утилита мониторинга CPU
│   └── armeabi-v7a/
│       ├── QAndroidLog          # Утилита сбора логов (32-bit)
│       ├── QFirehose            # Утилита прошивки модема (32-bit)
│       ├── iperf                # Утилита тестирования пропускной способности
│       └── mpstat               # Утилита мониторинга CPU
Quectel_Android_RIL_Driver_User_Guide_V2.1.pdf
Quectel_Android_GNSS_Driver_User_Guide_V1.4.pdf
```

## Установка

Документация по установке содержится в PDF-файле `Quectel_Android_RIL_Driver_User_Guide_V2.1.pdf`. Общая процедура интеграции:

1. Выбрать нужную архитектуру (32-bit или 64-bit)
2. Скопировать библиотеки RIL на устройство:
```bash
adb push RIL_64bits/libreference-ril.so /vendor/lib64/
adb push RIL_64bits/libril.so /vendor/lib64/
adb push RIL_64bits/ql-ril.conf /vendor/etc/
```
3. Для GNSS — скопировать HAL и конфиг:
```bash
adb push GNSS_64bits/android.hardware.gnss-service.example /vendor/bin/hw/
adb push GNSS_64bits/gps_cfg.inf /vendor/etc/
adb push GNSS_64bits/gnss-default.xml /vendor/etc/vintf/manifest.d/
```
4. Добавить `gnss-default.rc` в систему инициализации Android

## Конфигурационный файл RIL (`ql-ril.conf`)

Файл по умолчанию закомментирован. Все параметры опциональны и изменяются только по инструкции FAE:

```ini
#This file is in a state of unavailability.
#In most cases, there is no need to open any option.
#In special cases, please use it under the guidance of FAE.

#LTE_SignalStrength=-1
#LTE_Is_Report_SignalStrength=1
#At_Cmds_For_Customer_Initialize=at+csq;at+cgreg?;at+cops?;at+qcfg="nwscanmodeex"
#Icc_Constants=EF_ICCID
#support_CDMPhone=1
#URC_delay_mseconds=2000
#Query_Available_Networks=1
#Sim_Hot_Plugging=1  #0-not support; 1-support low level; 2-support high level
#at_qcrmcall=1
#Recovery_App=
#ATT_Test=1
#need_switch_CMT_to_CMTI=1
#RevokeClientIDIndication=1
#PS_ONLY=1
#check_data_stall=1
#POLL_CALL_STATE=1
#support_fota=1
#autoUnlockPin=1
#check_sms_manually=1
#support_x55_loopback=1
#manifest_path=/odm/etc/vintf/xxx.xml
#usb_port_path1=
#usb_port_path2=
#use_dsda=1
#RIL_REQUEST_SHUTDOWN_SUPPORT=0
#RM500Voice=1
#SetPreferredNetworkType_NR=1
#asr_support_gps=1
#stop_sent_at=1
#vzw_test=1
#pcie_only=1
#support_gnssrawdata=1
#allow_nwscanmode_auto_switch=1
#ql_simcfg_cpin_mode=1
#is_continue_read_csim_data=1
```

## Конфигурация GNSS (`gps_cfg.inf`)

```ini
#you can modify this config file to adapt your demand.
;MODULE_TYPE=
NMEA_PORT_PATH=rild-nmea
;RMC_HZ=1
;NMEA_PORT_PATH=/dev/ttyO1
;BAUD_RATE=9600
;DATA_BITS=8
;STOP_BITS=1
;PARITY_TYPE=N
;FLOW_CONTROL=N
;LOG_LEVEL=LOG_DEBUG
```

## VINTF Manifest GNSS (`gnss-default.xml`)

```xml
<manifest version="1.0" type="device">
    <hal format="aidl">
        <name>android.hardware.gnss</name>
        <version>2</version>
        <interface>
            <name>IGnss</name>
            <instance>default</instance>
        </interface>
    </hal>
</manifest>
```

## Android Init скрипт GNSS (`gnss-default.rc`)

```rc
service vendor.gnss-default /vendor/bin/hw/android.hardware.gnss-service.example
    class hal
    user nobody
    group nobody
```

## Ключевые особенности

- **AIDL версия:** 1 (GNSS HAL AIDL v2)
- **Архитектуры:** armeabi-v7a (32-bit), arm64-v8a (64-bit)
- **Интерфейс подключения:** USB / PPP / QMI
- **Android версия:** Android с поддержкой AIDL HAL
- **Руководство пользователя:** V2.1 (RIL), V1.4 (GNSS)
- **Инструменты:** QFirehose (прошивка), QAndroidLog (логирование), iperf, mpstat

## Связанные документы

- `Quectel_Android_RIL_Driver_User_Guide_V2.1.pdf` — основное руководство по интеграции RIL
- `Quectel_Android_GNSS_Driver_User_Guide_V1.4.pdf` — руководство по интеграции GNSS
- [[android-ril-driver-aidl2]] — следующая версия (AIDL2, V4.3)
- [[android-ril-driver-aidl3]] — последняя версия (AIDL3, V4.4)
- [[linux-qmi-wwan-driver]] — Linux/Android QMI WWAN драйвер
