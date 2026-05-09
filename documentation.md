---
type: research
title: EC25-EUX — Документация и ссылки
created: 2026-05-09
updated: 2026-05-09 (добавлены реальные проекты людей)
status: active
tags: [documentation, datasheet, links, quectel]
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Документация — Quectel EC25-EUX

← [[quectel-ec25-gateway]]

---

## Контекст поиска (что искали и что нашли)

Искали: YouTube-видео где человек делает дамп EC25 / IoT gateway. **Вывод: такого видео не существует.** Эта тема живёт в GitHub и XDA текстом — слишком нишевая для YouTube (промышленное железо, не потребительский телефон). Ближайший аналог — Biktorgj и PinePhone сообщество (EG25-G, тот же чип).

---

## YouTube видео (найденные, релевантные)

### Прямо по EC25
| Видео | Ссылка | Что показывает |
|-------|--------|---------------|
| How to flash EC25 firmware | https://www.youtube.com/watch?v=bSeJTILhfAU | Прошивка EC25 через QFlash |
| Quectel EC25 LTE-bands (на русском) | https://www.youtube.com/watch?v=rMM6EaYCWPQ | Разбор полос EC25-E |
| OpenWRT + EC25 в QMI режиме | https://www.youtube.com/watch?v=DRddwfZ_TBY | Настройка как модема |
| EC25 + MQTT Amazon IoT | https://www.youtube.com/watch?v=sbLJNXTRLxc | Работа с MQTT через AT |
| QFlash в действии (UG95, тот же инструмент) | https://www.youtube.com/watch?v=sd7EwFysCY8 | Как выглядит QFlash |

### Дамп прошивки через Qualcomm EDL (тот же чип MDM9207)
| Видео | Ссылка | Что показывает |
|-------|--------|---------------|
| QFIL backup Qualcomm firmware | https://www.youtube.com/watch?v=FBfQLYEVldA | Именно бэкап/дамп через QFIL |
| Как войти в EDL Mode (4 способа) | https://www.youtube.com/watch?v=Ae-Ejl0GSV8 | Методы входа в EDL |
| Easy JTAG dump через EDL 9008 | https://www.youtube.com/watch?v=H1QPFBRJzlc | Дамп партиций через EDL |
| Backup firmware Qualcomm NCK Box | https://www.youtube.com/watch?v=x0azQ4LPIWc | Пример дампа прошивки |

**Примечание:** Видео сняты на смартфонах (Xiaomi, OnePlus) — но процесс EDL идентичен для EC25 потому что чип один и тот же (Qualcomm MDM9207 / EDL протокол универсальный).

---

## Официальные PDF (прямые ссылки)

### Hardware Design
| Документ | Версия | Ссылка |
|---------|--------|--------|
| EC25 Series Hardware Design | V2.4 (2024) | https://quectel.com/content/uploads/2024/02/Quectel_EC25_Mini_PCIe_Hardware_Design_V2.4-2.pdf |
| EC25 Series Hardware Design | V2.5 | https://www.muziot.com/wp-content/uploads/2022/08/Quectel_EC25_Series_Hardware_Design_V2.5.pdf |
| EC25 Series Specification | V2.7 (2024) | https://www.quectel.com/content/uploads/2024/03/Quectel_EC25_Series_LTE_Standard_Specification_V2.7-1.pdf |
| EC25 Hardware Design на Scribd | V2.7 | https://www.scribd.com/document/726326454/Quectel-EC25-Series-Hardware-Design-V2-7 |
| EC25 Hardware Design (Techship) | актуальная | https://techship.com/downloads/quectel-ec25-series-hardware-design-guide/ |

### AT Commands Manuals
| Документ | Версия | Ссылка |
|---------|--------|--------|
| EC25/EC21 AT Commands Manual | V1.3 (official) | https://quectel.com/content/uploads/2021/03/Quectel_EC25EC21_AT_Commands_Manual_V1.3.pdf |
| EC25/EC21 AT Commands Manual | V1.2 (Sixfab mirror) | https://sixfab.com/wp-content/uploads/2018/09/Quectel_EC25EC21_AT_Commands_Manual_V1.2.pdf |
| AT Commands на ManualsLib | online viewer | https://www.manualslib.com/manual/1511434/Quectel-Ec25.html |
| AT Commands на archive.org | V1.3 | https://archive.org/details/quectel-ec-25-ec-21-at-commands-manual-v-1.3 |

### GNSS / GPS
| Документ | Версия | Ссылка |
|---------|--------|--------|
| GNSS AT Commands Manual | V1.1 (Sixfab) | https://sixfab.com/wp-content/uploads/2018/09/Quectel_EC25EC21_GNSS_AT_Commands_Manual_V1.1.pdf |
| GNSS Application Note (EC2x) | — | https://forums.quectel.com/uploads/short-url/jujxS4iCyMIMmoYNv61ixKO9Ij9.pdf |

### Application Notes (протоколы)
| Документ | Ссылка |
|---------|--------|
| MQTT Application Note V1.1 | https://sixfab.com/wp-content/uploads/2020/08/Quectel_EC2xEG9xEM05_MQTT_Application_Note_V1.1.pdf |
| MQTT Application Note V1.2 | https://sixfab.com/wp-content/uploads/2021/02/Quectel_LTE_Standard_MQTT_Application_Note_V1.2.pdf |
| HTTP(S) AT Commands Manual | https://sixfab.com/wp-content/uploads/2018/09/Quectel_EC2xEG9xEM05_HTTPS_AT_Commands_Manual_V1.0.pdf |
| TCP/IP AT Commands Manual | https://sixfab.com/wp-content/uploads/2018/09/Quectel_EC2xEG9xEM05_TCPIP_AT_Commands_Manual_V1.0.pdf |
| Power Management App Note | https://sixfab.com/wp-content/uploads/2021/02/Quectel_EC2xEG9x_Power_Management_Application_Note_V1.0.pdf |
| QuecOpen DFOTA App Note | https://forums.quectel.com/uploads/short-url/vYTduexg86kzXXdzDasK9ztkcr2.pdf |
| UART Forwarding App Note | https://forums.quectel.com/uploads/short-url/tSSvOBS5pmRLgVIWtuICiPiWV8H.pdf |

---

## Порталы Quectel

| Ресурс | URL |
|--------|-----|
| Официальная страница EC25 | https://www.quectel.com/product/lte-ec25-series/ |
| Download Zone (firmware, tools) | https://www.quectel.com/download-zone/ |
| Developer Resource Portal | https://developer.quectel.com/en/resource-download |
| 4G firmware раздел | https://developer.quectel.com/en/resource-download?cid=4 |
| Quectel DMP (Device Mgmt Platform) | https://iot-cloud.quectel.com/Login |
| DMP документация | https://iot-cloud-docs.quectel.com/en/productIntroduce/product-01.html |
| QuecCloud IoT страница | https://www.quectel.com/services/queccloud-iot/ |
| Форум (EC25 тред) | https://forums.quectel.com/t/ec25-ec-ec25-eux-firmware/18862 |
| Security Bulletins | https://security.quectel.com/vulnerability/website/security-bulletins-keyword |
| IoT Security страница | https://www.quectel.com/iot-product-security/ |

---

## GitHub репозитории

| Репо | Описание | Ссылка |
|------|---------|--------|
| bacnh85/Quectel_Linux_USB_Driver | Linux USB драйвер для EC25 | https://github.com/bacnh85/Quectel_Linux_USB_Driver |
| bacnh85/Quectel_QuecOpen_Examples | QuecOpen C примеры | https://github.com/bacnh85/Quectel_QuecOpen_Examples |
| bacnh85/go-quecopen | Go wrapper для QuecOpen | https://github.com/bacnh85/go-quecopen |
| bacnh85/Quectel-AT-Examples | AT command логи | https://github.com/bacnh85/Quectel-AT-Examples |
| bkerler/edl | Open-source EDL flash/dump tool | https://github.com/bkerler/edl |
| Biktorgj/quectel_eg25_recovery | Recovery firmware EG25-G (тот же чип) | https://github.com/Biktorgj/quectel_eg25_recovery |
| Biktorgj/quectel_lk | Unlocked bootloader EC20/21/25/EG25 | https://github.com/Biktorgj/quectel_lk |
| the-modem-distro/quectel_eg25_kernel | Community Linux kernel для MDM9607 | https://github.com/the-modem-distro/quectel_eg25_kernel |
| IndustrialArduino/EC25_MQTT | MQTT пример с Arduino+EC25 | https://github.com/IndustrialArduino/EC25_MQTT |
| Quectel-Community/meta-quectel-community | Yocto layer с EC25 USB драйвером | https://github.com/Quectel-Community/meta-quectel-community |
| defencore/tech_documentation | Разбор разделов flash и прошивки | https://github.com/defencore/tech_documentation/blob/main/002-quectel-ec25-firmware-flashing.md |
| skrishnakanth/ESP32_FOTA_via_EC25-module | ESP32 OTA через EC25 AT | https://github.com/skrishnakanth/ESP32_FOTA_via_EC25-module |
| mobilityhouse/ocpp | OCPP Python (протокол зарядных станций) | https://github.com/mobilityhouse/ocpp |

---

## Реальные проекты людей — кто уже сделал это

### Biktorgj — главный человек по теме

Единственный кто полностью разобрал и перепрошил Quectel на **том же чипе Qualcomm MDM9607** (EG25-G ≈ EC25-EUX). Написал с нуля открытую прошивку для PinePhone.

| Репо | Что сделал |
|------|-----------|
| https://github.com/Biktorgj/quectel_eg25_recovery | Stock дампы прошивки EG25-G + recovery процедура |
| https://github.com/Biktorgj/quectel_lk | Разлоченный bootloader для EC20/EC21/EC25/EG25 |
| https://github.com/Biktorgj/pinephone_modem_sdk | Полная кастомная прошивка на MDM9607 (открытый код) |

Статья как прошить: https://linmob.net/flashing-biktorgjs-modem-firmware/
PineModems wiki (EG25/EC25 тот же чип): https://wiki.pine64.org/wiki/PineModems

---

### EC25 специфично

| Репо | Что внутри |
|------|-----------|
| https://github.com/sht4/Quectel_EC25-EU_Ubuntu_adb | ADB на EC25-EU (почти идентичен EUX) под Ubuntu 24.04 |
| https://github.com/defencore/tech_documentation/blob/main/002-quectel-ec25-firmware-flashing.md | Детальный разбор разделов flash EC25 + процедура прошивки |
| https://github.com/needle2k/Quectel_EC2x_QuecOpen_Examples | QuecOpen примеры для EC2x (включая EC25) |
| https://github.com/bacnh85/Quectel_QuecOpen_Examples | Самый полный набор QuecOpen примеров |
| https://github.com/JitterCompany/ec2x-provisioning | Provisioning tool для EC21/EC25 |

---

### bkerler/edl — главный инструмент для дампа

Инструмент работает с Qualcomm MDM9607 (чип внутри EC25). 3.5k+ звёзд на GitHub.

| Ресурс | Ссылка |
|--------|--------|
| GitHub репо | https://github.com/bkerler/edl |
| Getting Started гайд | https://deepwiki.com/bkerler/edl/2-getting-started |
| Issue про Quectel modem | https://github.com/bkerler/edl/issues/667 |
| bkerler блог (разбор EDL) | https://bkerler.github.io/2020/08/03/bring-light-to-the-darkness-p3/ |
| BananaHackers EDL guide | https://sites.google.com/view/bananahackers/development/edl |

---

### XDA Forums — гайды по Qualcomm EDL дампу

XDA — крупнейший форум по прошивкам. Те же инструменты, тот же чип.

| Гайд | Ссылка |
|------|--------|
| Как сдампить и восстановить любое Qualcomm устройство через EDL | https://xdaforums.com/t/guide-how-to-dump-and-write-back-the-storage-on-most-of-qualcomm-devices.3949588/ |
| Дамп прошивки TCL Qualcomm (конкретный пример) | https://xdaforums.com/t/dump-current-firmware-from-any-tcl-qualcomm.4637265/ |
| Вопрос: дамп через EDL режим | https://xdaforums.com/t/q-extract-partition-img-using-qualcomm-edl-mode.4001287/ |
| EDL + QFIL флэш/анбрик | https://xdaforums.com/t/edl-qfil-flash-unbrick-convert-rom.4667658/ |

---

## Форумы и статьи

| Ресурс | Ссылка |
|--------|--------|
| Quectel Forum — прошивки EC25-EUX | https://forums.quectel.com/t/ec25-ec-ec25-eux-firmware/18862 |
| Quectel Forum — QFlash флэш | https://forums.quectel.com/t/flash-ec25-module-by-qflash/10888 |
| Quectel Forum — ADB root | https://forums.quectel.com/t/adb-and-root-password-for-ec25-e/55584 |
| Quectel Forum — Enable ADB | https://forums.quectel.com/t/how-to-enable-adb-interface-for-new-ec25-e-modem/21951 |
| Quectel Forum — QuecOpen SDK | https://forums.quectel.com/t/ec25-e-quecopen-sdk-and-documentation/26415 |
| Quectel Forum — EC25 EDL mode | https://forums.quectel.com/t/ec25-always-in-emergency-download-mode-05c6-9008-usb-device/44652 |
| Quectel Forum — EC25 Jetson Orin | https://forums.quectel.com/t/quectel-ec25-eux-jetson-orin-linux-driver/25560 |
| bacnh85 Blog — QuecOpen guide | https://bacnh.com/quectel-quecopen-development-guide/ |
| bacnh85 Blog — ADB troubleshooting | https://bacnh.com/why-linux-box-cant-connect-to-quectel-iot-modems-via-adb-interface-troubleshooting-with-quectel-modules-ec2x-quecopen/ |
| bacnh85 Blog — Linux USB troubleshooting | https://bacnh.com/quectel-linux-usb-drivers-troubleshooting/ |
| OpenWrt Forum — EC25 QMI | https://forum.openwrt.org/t/openwrt-and-qmi-mode-lte-quectel-ec25-e-raw-ip/97680 |
| OpenWrt Forum — EC25 drivers | https://forum.openwrt.org/t/help-installing-ec25-drivers/60530 |
| NORVI — EC25 MQTT guide | https://norvi.io/docs/quectel-ec25-mqtt/ |
| NORVI — ThingsBoard + EC25 | https://www.hackster.io/bhanuka/send-modbus-data-to-thingsboard-with-quectel-ec25-28d02c |
| Sixfab Docs — EC25 Getting Started | https://docs.sixfab.com/docs/getting-started-with-base-hat-and-quectel-ec25-eg25-module |
| GL.iNet — QFirehose upgrade | https://docs.gl-inet.com/router/en/4/tutorials/upgrade_quectel_module_software/ |
| PineModems Wiki (EG25-G, тот же чип) | https://wiki.pine64.org/wiki/PineModems |
| iamromulan — QFlash Windows guide | https://github.com/iamromulan/cellular-modem-wiki/blob/main/quectel/flash_firmware_windows.md |
| linmob.net — Biktorgj firmware flashing | https://linmob.net/flashing-biktorgjs-modem-firmware/ |
| linuxgemini — EC25-EUX musings | https://blog.linuxgemini.space/musings-with-quectel-ec25-eux-lte-module |
| PentHertz — FOTA backdooring | https://penthertz.com/blog/mobile-iot-modules-FOTA-backdooring-at-scale.html |
