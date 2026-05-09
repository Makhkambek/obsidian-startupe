---
type: research
title: Quectel Android RIL Driver AIDL3 V4.4
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, driver, android, ril, aidl]
source: quectel_android_ril_driver_aidl3_v4-4_en.zip
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Quectel Android RIL Driver AIDL3 V4.4

## Описание

Наиболее актуальная версия Android RIL Driver от Quectel, использующая интерфейс AIDL версии 3. Предназначена для новейших Android-платформ. Отличается от AIDL1/AIDL2 расширенным конфигурационным файлом `ql-ril.conf`, в котором добавлены новые параметры: `disable_ims` и `ipv6_slaac_retry_count`. Руководство пользователя идентично AIDL2 (V2.2).

## Структура пакета (полный список файлов)

```
Quectel_Android_RIL_Driver_aidl3_V4.4/
├── RIL_32bits/
│   ├── chat32                   # PPP chat utility (32-bit)
│   ├── ip-down32                # PPP ip-down скрипт
│   ├── ip-up32                  # PPP ip-up скрипт
│   ├── libreference-ril.so      # Основная библиотека RIL (32-bit)
│   ├── libril.so                # Библиотека RIL runtime (32-bit)
│   └── ql-ril.conf              # Файл конфигурации RIL (расширенный)
├── RIL_64bits/
│   ├── chat                     # PPP chat utility (64-bit)
│   ├── ip-down                  # PPP ip-down скрипт
│   ├── ip-up                    # PPP ip-up скрипт
│   ├── libreference-ril.so      # Основная библиотека RIL (64-bit)
│   ├── libril.so                # Библиотека RIL runtime (64-bit)
│   └── ql-ril.conf              # Файл конфигурации RIL (расширенный)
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
│   │   ├── QAndroidLog
│   │   ├── QFirehose
│   │   ├── iperf
│   │   └── mpstat
│   └── armeabi-v7a/
│       ├── QAndroidLog
│       ├── QFirehose
│       ├── iperf
│       └── mpstat
Quectel_Android_RIL_Driver_User_Guide_V2.2.pdf
Quectel_Android_GNSS_Driver_User_Guide_V1.5.pdf
```

## Установка

Документация по установке содержится в PDF `Quectel_Android_RIL_Driver_User_Guide_V2.2.pdf`:

1. Выбрать архитектуру (32-bit или 64-bit)
2. Скопировать RIL-библиотеки:
```bash
adb push RIL_64bits/libreference-ril.so /vendor/lib64/
adb push RIL_64bits/libril.so /vendor/lib64/
adb push RIL_64bits/ql-ril.conf /vendor/etc/
```
3. Для GNSS:
```bash
adb push GNSS_64bits/android.hardware.gnss-service.example /vendor/bin/hw/
adb push GNSS_64bits/gps_cfg.inf /vendor/etc/
adb push GNSS_64bits/gnss-default.xml /vendor/etc/vintf/manifest.d/
```
4. Добавить `gnss-default.rc` в систему инициализации Android

## Конфигурационный файл RIL (`ql-ril.conf`) — AIDL3 расширен

По сравнению с AIDL1/AIDL2 добавлены два новых параметра:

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
# === НОВЫЕ параметры в AIDL3 ===
#disable_ims=1
#ipv6_slaac_retry_count=15
```

### Новые параметры AIDL3

| Параметр | Описание |
|---|---|
| `disable_ims=1` | Отключить IMS (IP Multimedia Subsystem) |
| `ipv6_slaac_retry_count=15` | Количество повторных попыток SLAAC для получения IPv6-адреса |

## Конфигурация GNSS (`gps_cfg.inf`)

```ini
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

- **AIDL версия:** 3 (GNSS HAL AIDL v2) — наиболее актуальная
- **Архитектуры:** armeabi-v7a (32-bit), arm64-v8a (64-bit)
- **Руководство пользователя:** V2.2 (RIL), V1.5 (GNSS)
- **Отличие от AIDL2:** Добавлены параметры `disable_ims` и `ipv6_slaac_retry_count` в конфиге

## Связанные документы

- `Quectel_Android_RIL_Driver_User_Guide_V2.2.pdf`
- `Quectel_Android_GNSS_Driver_User_Guide_V1.5.pdf`
- [[android-ril-driver-aidl1]] — версия AIDL1 (V4.2)
- [[android-ril-driver-aidl2]] — версия AIDL2 (V4.3)
- [[linux-qmi-wwan-driver]] — Linux/Android QMI WWAN драйвер
