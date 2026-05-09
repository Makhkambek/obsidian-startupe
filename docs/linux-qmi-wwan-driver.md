---
type: research
title: Quectel Linux Android QMI WWAN Driver V1.3
created: 2026-05-10
updated: 2026-05-10
status: active
tags: [quectel, ec25, driver, linux, android, qmi, wwan, kernel]
source: quectel_linux_android_qmi_wwan_driver_v1-3_en.zip
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Quectel Linux Android QMI WWAN Driver V1.3

## Описание

Драйвер ядра Linux `qmi_wwan_q` — модифицированная версия стандартного драйвера `qmi_wwan` с расширенной поддержкой устройств Quectel. Реализован в виде загружаемого модуля ядра (`.ko`). Поддерживает работу в режимах RawIP, QMAP (мультиплексирование), Bridge Mode и NSS (Qualcomm Network Sub System) для роутеров на базе OpenWRT/QSDK. Лицензия GPL v2.

## Структура пакета (полный список файлов)

```
Quectel_Linux_Android_QMI_WWAN_Driver_V1.3/
├── qmi_wwan_q.c         # Основной исходный код драйвера
├── qmi_wwan_q.mod       # Информация о модуле ядра
├── rmnet_nss.c          # NSS (Network Sub System) поддержка для Qualcomm
├── Makefile             # Сборочный файл
├── License.txt          # Лицензионное соглашение (GPL v2)
├── ReleaseNote.txt      # История версий
└── log/
    ├── how_to_use_bridge.txt           # Руководство по Bridge Mode
    └── how_to_use_bridge_and_QMAP.txt  # Руководство по Bridge + QMAP режиму
Quectel_UMTS_LTE_5G_Linux_USB_Driver_User_Guide_V3.4.pdf
```

## История версий (ReleaseNote.txt)

| Версия | Дата | Изменения |
|---|---|---|
| V1.2.7 | 01.01.2024 | Поддержка платформы SDX35 |
| V1.2.6 | 25.05.2023 | Поддержка Linux 6.1 |
| V1.2.5 | 04.05.2023 | Поддержка Linux 5.19, NSS/SFE на 9574 |
| V1.2.4 | 14.04.2023 | Поддержка платформы SDX7X |
| V1.2.3 | 20.09.2022 | Поддержка 9x07 (pid 0x030E) |
| V1.2.2 | 07.09.2022 | Оптимизация очереди отправки, Bridge LAN пакеты, MTU > 1500 |
| V1.2.1 | 26.09.2021 | Поддержка NSS IPQ5018, использование rmnet_nss.c от QSDK |
| V1.2.0.24 | 06.09.2021 | Поддержка BG95, Linux 5.14.0 |
| V1.2.0.22 | 05.02.2021 | Исправление panic (memory-access-after-free) |
| V1.2.0.21 | 04.02.2021 | Рефакторинг QMAP и rmnet |
| V1.2.0.7 | 25.04.2020 | X55 поддержка bridge mode |
| V1.2.0.4 | 08.04.2020 | Поддержка X55 QMAP V5 |

## Сборка и установка (Makefile)

```makefile
obj-m += qmi_wwan_q.o

DIR := $(shell pwd)
OUTPUTDIR=/lib/modules/`uname -r`/kernel/drivers/net/usb/

default:
	$(MAKE) ARCH=${ARCH} CROSS_COMPILE=${CROSS_COMPILE} -C $(KDIR) M=$(DIR) modules

install: default
	cp $(DIR)/qmi_wwan_q.ko /lib/modules/$(shell uname -r)/kernel/drivers/net/usb/
	depmod

clean:
	rm -rf *~ .tmp_versions modules.order Module.symvers
	find . -type f -name "*~" -o -name "*.o" -o -name "*.ko" -o -name "*.cmd" -o -name "*.mod.c" | xargs rm -rf
```

### Команды сборки

```bash
# Сборка для текущего ядра
make

# Установка модуля
make install

# Кросс-компиляция для роутера (пример)
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- KDIR=/path/to/kernel

# Очистка
make clean
```

### Загрузка модуля

```bash
# Стандартная загрузка
insmod qmi_wwan_q.ko

# Загрузка с QMAP (4 подынтерфейса) и Bridge Mode для wwan0.2, wwan0.3
insmod qmi_wwan_q.ko qmap_mode=4 bridge_mode=6
```

## Исходный код (qmi_wwan_q.c) — заголовок

```c
/*
    Copyright (c) Bjørn Mork of author <bjorn@mork.no>
    GNU General Public License v2+
    
    Based on version modification, the author is Quectel <fae-support@quectel.com>
*/

#include <linux/module.h>
#include <linux/version.h>
#include <linux/netdevice.h>
#include <linux/usb.h>
#include <linux/usb/cdc.h>
#include <linux/usb/usbnet.h>
#include <linux/usb/cdc-wdm.h>
// Совместимость с ядрами 3.10 — 6.x
// Поддержка ETH_P_MAP, ARPHRD_RAWIP
// NSS (IPQ807x, IPQ5018, IPQ8074) через rmnet_nss_callbacks
```

## Bridge Mode (как использовать)

Режим моста позволяет подключить устройства по Ethernet через LTE-соединение модема без NAT.

### Требования
- Включить `QUECTEL_BRIDGE_MODE` в `qmi_wwan_q.c` перед компиляцией

### Пример: простой bridge (wwan0 + eth0)

```bash
insmod qmi_wwan_q.ko
brctl addbr br0
brctl addif br0 eth0
brctl addif br0 wwan0
ifconfig br0 up

# Запустить Connection Manager
./quectel-CM &
# CM автоматически выдаст IP и запишет:
# echo '0x64b69855' > /sys/module/qmi_wwan_q/parameters/bridge_ipv4
```

### Пример: QMAP + Bridge (несколько PDP-контекстов)

```bash
# Загрузить с QMAP mode=4, bridge на wwan0.2 и wwan0.3 (BIT(1)|BIT(2)=6)
insmod qmi_wwan_q.ko qmap_mode=4 bridge_mode=6

# Создать мосты
brctl addbr br2 && brctl addif br2 wwan0.2
brctl addbr br3 && brctl addif br3 wwan0.3

# Запустить QMI proxy и несколько Connection Manager'ов
./quectel-qmi-proxy &
./quectel-CM -n 2 &    # PDP контекст 2 → wwan0.2 → br2
./quectel-CM -n 3 &    # PDP контекст 3 → wwan0.3 → br3
./quectel-CM -n 1 &    # PDP контекст 1 → wwan0.1

# Получить IP по DHCP
udhcpc -i br2
udhcpc -i br3
```

## Поддерживаемые устройства

Из логов драйвера:
```
Quectel EC25 & EC21 & EG91 & EG95 & EG06 & EP06 & EM06
       EG12 & EP12 & EM12 & EG16 & EG18 & BG96 & AG35
       work on RawIP mode
```

Дополнительно через QMAP V5: модем X55, EM12 (LTE-A).

## Лицензия

GPL v2.0. Основан на оригинальном коде Bjørn Mork, модифицирован Quectel (`fae-support@quectel.com`). Компоненты: aufs5-linux, cifs.

## Параметры модуля

| Параметр | Описание |
|---|---|
| `qmap_mode=N` | Количество QMAP-подынтерфейсов (1, 4 и др.) |
| `bridge_mode=N` | Битовая маска интерфейсов для bridge (например, 6 = BIT(1)\|BIT(2)) |

## Sysfs-интерфейс (runtime управление)

```bash
# Установить IPv4-адрес шлюза для bridge (пишет CM автоматически)
echo '0x64b69855' > /sys/module/qmi_wwan_q/parameters/bridge_ipv4

# Для QMAP-интерфейса
echo '0x64502688' > /sys/class/net/wwan0.2/bridge_ipv4

# Проверить bridge_mode конкретного интерфейса
cat /sys/class/net/wwan0.2/bridge_mode
```

## Связанные документы

- `Quectel_UMTS_LTE_5G_Linux_USB_Driver_User_Guide_V3.4.pdf`
- [[android-ril-driver-aidl1]] — Android RIL Driver (AIDL1)
- [[windows-usb-driver]] — Windows USB NDIS драйвер
