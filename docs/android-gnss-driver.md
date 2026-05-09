---
type: reference
title: Android GNSS Driver User Guide
created: 2026-05-10
updated: 2026-05-10
status: active
tags:
  - quectel
  - ec25
  - gnss
  - gps
  - android
  - driver
  - hal
source: quectel_android_gnss_driver_user_guide_v1-3.pdf
links:
  - "[[quectel-ec25-gateway]]"
---

# Android GNSS Driver — Руководство по интеграции

Руководство описывает установку и настройку GNSS HAL-драйвера Quectel для Android. Драйвер реализован в виде скомпилированной библиотеки `gps.default.so` и конфигурационного файла `gps_cfg.inf`.

## Архитектура

GNSS HAL (Hardware Abstraction Layer) — это слой абстракции оборудования между Android-фреймворком и аппаратным GNSS-модулем. Библиотека `gps.default.so` компилируется отдельно для каждой архитектуры (32/64 бит) и помещается в системный раздел.

## Расположение файлов по версиям Android

### Android < 8.0

| Файл | 32-bit путь | 64-bit путь |
|------|-------------|-------------|
| `gps_cfg.inf` | `/system/etc/` | `/system/etc/` |
| `gps.default.so` | `/system/lib/hw/` | `/system/lib64/hw/` |

### Android >= 8.0 (Treble/Vendor Partition)

| Файл | 32-bit путь | 64-bit путь |
|------|-------------|-------------|
| `gps_cfg.inf` | `/vendor/etc/` | `/vendor/etc/` |
| `gps.default.so` | `/vendor/lib/hw/` | `/vendor/lib64/hw/` |

## Конфигурационный файл gps_cfg.inf

### Для отдельных GNSS-модулей (не GSM/LTE)

```ini
NMEA_PORT_PATH=Serial name
BAUD_RATE=115200
```

> `Serial name` — имя последовательного порта модуля (например, `/dev/ttyUSB1`)

### Для GSM/LTE модулей (EC25 и подобные)

```ini
NMEA_PORT_PATH=rild-nmea
```

> `rild-nmea` — виртуальный NMEA-поток через RIL демон

## Установка драйвера (Android < 8.0)

```bash
adb root
adb remount
adb push gps.default.so /system/lib/hw/           # для 32-bit
# или
adb push gps.default.so /system/lib64/hw/          # для 64-bit
adb push gps_cfg.inf /system/etc/
adb reboot
```

## Установка драйвера (Android >= 8.0)

```bash
adb root
adb remount
adb push gps.default.so /vendor/lib/hw/            # для 32-bit
# или
adb push gps.default.so /vendor/lib64/hw/          # для 64-bit
adb push gps_cfg.inf /vendor/etc/
adb reboot
```

## Просмотр GNSS-логов

### Вывод лога в реальном времени

```bash
adb logcat -s gps_ql -v time
```

### Запись лога в файл (в фоне)

```bash
adb shell
logcat -s gps_ql -v time -f /data/local/tmp/gps_log.txt &
```

### Получение лога на локальный ПК

```bash
adb pull /data/local/tmp/gps_log.txt ./
```

## Конфигурация для Android 8.0+ (Treble HAL)

### Типичная ошибка при отсутствии регистрации HAL

```
Cannot find entry android.hardware.gnss@1.0::IGnss/default
```

### Исправление: manifest.xml

Добавить в `device/rockchip/rk3399/manifest.xml` (или аналог для вашей платы):

```xml
<hal format="hidl">
    <name>android.hardware.gnss</name>
    <transport>hwbinder</transport>
    <version>1.0</version>
    <interface>
        <name>IGnss</name>
        <instance>default</instance>
    </interface>
</hal>
```

### BoardConfig.mk

```makefile
BOARD_HAS_GPS := true
```

### device.mk

```makefile
PRODUCT_PACKAGES += android.hardware.gnss@1.0-impl \
                    android.hardware.gnss@1.0-service
```

### init.rk3399.rc (или аналогичный init-скрипт платы)

```rc
service vendor.gnss-1-0 /vendor/bin/hw/android.hardware.gnss@1.0-service
    class hal
    user gps
    group gps inet
```

## Примечания

- На Android 8.0+ GNSS HAL должен быть зарегистрирован через HIDL (Hardware Interface Definition Language)
- Тег `gps_ql` используется для фильтрации только GNSS-сообщений из общего потока logcat
- Для отладки без перезагрузки можно принудительно перезапустить HAL через `adb shell stop; adb shell start`
- Убедиться, что права на файл `gps.default.so` установлены корректно: `chmod 644`
