---
type: reference
title: "Quectel EC2x/EG2x/EG9x/EM05 — Data Call Application Note"
created: 2026-05-10
updated: 2026-05-10
status: complete
tags:
  - quectel
  - ec25
  - data-call
  - rmnet
  - ecm
  - mbim
  - rndis
  - ppp
  - at-commands
  - linux
  - windows
source: "quectel_ec2xeg2xeg9xem05_series_data_call_application_note_v1-0.pdf"
---

# Data Call — EC2x/EG2x/EG9x/EM05

[[quectel-ec25-gateway]]

## Обзор

Модули серии EC2x/EG2x/EG9x/EM05 поддерживают несколько методов установки соединения передачи данных (data call). Выбор метода определяется конфигурацией USB-интерфейса через `AT+QCFG="usbnet"`.

### Поддерживаемые методы

| Метод | `usbnet` | ОС | Инициатор | Драйвер | Тип IP |
|-------|----------|-----|-----------|---------|--------|
| RmNet (NDIS/QMI_WWAN) | 0 | Windows / Linux | TE | NDIS / qmi_wwan_q / GobiNet | Публичный |
| ECM | 1 | Windows / Linux | TE | CDC-ECM | Приватный |
| MBIM | 2 | Windows / Linux | TE | cdc_mbim (встроен) | Публичный |
| RNDIS | 3 | Windows / Linux | TE | RNDIS (встроен в Linux) | Приватный |
| PPP | — | Windows / Linux | TE | COM-порт | Динамический |
| AT$QCRMCALL | 0 | Windows / Linux | Модуль | NDIS | Публичный |

### Внешний и внутренний data call

**Внешний data call (External):**
- TE отправляет QMI или MBIM-сообщения → модем → IPA hardware accelerator → air interface
- TE получает **публичный IP-адрес**
- Высокая скорость: данные идут напрямую через IPA без участия AP

**Внутренний data call (Internal):**
- AP отправляет QMI → модем; TE получает **приватный IP-адрес**
- Два data path: через IPA hardware или через AP (software path)
- Применяется в ECM, RNDIS

Применимые модули: EC20-CE, EC21, EC25, EG21-G, EG21-GL, EG25-G, EG25-GL, EG91, EG95, EM05.

---

## AT+QCFG="usbnet" — Выбор метода data call

### Синтаксис

```
AT+QCFG="usbnet",<value>
```

| `<value>` | Метод |
|-----------|-------|
| 0 | RmNet (по умолчанию) |
| 1 | ECM |
| 2 | MBIM |
| 3 | RNDIS |

**Важно:** После изменения необходима **перезагрузка модуля** (`AT+CFUN=1,1`).

### Пример

```
# Переключить на ECM
AT+QCFG="usbnet",1
OK

# Перезагрузить
AT+CFUN=1,1
OK
```

---

## 1. Глава 3: Одиночный Data Call (Single Data Call)

### 3.1 Windows

#### Отправка AT-команд в Windows

В Windows для отправки AT-команд используется инструмент **QCOM** (Quectel COM Tool).

#### 3.1.1 RmNet Data Call (Windows)

**Шаги:**

1. Выполнить `AT+QCFG="usbnet",0` для выбора RmNet, перезагрузить модуль
2. Установить драйвер `Quectel_Windows_USB_Driver(Q)_NDIS`
3. В Device Manager проверить появление `"Quectel Wireless Ethernet Adapter"`
4. Выполнить `ipconfig` — убедиться в получении IP-адреса
5. Выполнить `ping` для проверки подключения к Интернету

```
# Результат ipconfig (пример для RmNet):
Mobile Broadband adapter Cellular:
   IPv4 Address: 10.76.14.160
   Subnet Mask: 255.255.255.192
   Default Gateway: 10.76.14.161
```

#### 3.1.2 ECM Data Call (Windows)

1. Выполнить `AT+QCFG="usbnet",1`, перезагрузить модуль
2. Установить драйвер `Quectel_Windows_USB_Driver(Q)_ECM`
3. В Device Manager проверить появление `"Quectel ECM Adapter"`
4. ECM даёт **приватный IP-адрес** (192.168.x.x диапазон)

#### 3.1.3 MBIM Data Call (Windows)

1. Выполнить `AT+QCFG="usbnet",2`, перезагрузить модуль
2. **Дополнительные драйверы не нужны** — Windows поддерживает MBIM нативно
3. Устройство отображается по имени модуля (например, `"EG25-G"`)
4. MBIM даёт **публичный IP-адрес**

#### 3.1.4 RNDIS Data Call (Windows)

1. Выполнить `AT+QCFG="usbnet",3`, перезагрузить модуль
2. Установить драйвер `Quectel_Windows_USB_Driver(Q)_RNDIS`
3. В Device Manager проверить появление `"Remote NDIS based Internet Sharing Device"`
4. Выполнить `ipconfig` — убедиться в получении IP
5. RNDIS даёт **приватный IP-адрес** (192.168.x.x диапазон)

```
# Результат ipconfig для RNDIS:
Ethernet 2:
   IPv4 Address: 192.168.225.26
   Subnet Mask: 255.255.255.0
   Default Gateway: 192.168.225.1
```

---

### 3.2 Linux

#### Отправка AT-команд в Linux (через Minicom)

```bash
# Шаг 1: Установить Minicom
sudo apt-get install minicom

# Шаг 2: Открыть Minicom
sudo minicom -s
# Выбрать "Serial port setup"
# Установить: A - Serial Device: /dev/ttyUSB2, E - Bps/Par/Bits: 115200 8N1

# Шаг 3: Сохранить конфигурацию ("Save setup as dfl"), выйти

# Шаг 4: Подключиться
sudo minicom -D /dev/ttyUSB2
```

#### 3.2.1 RmNet Data Call (Linux) — qmi_wwan_q

Два драйвера для RmNet в Linux: **qmi_wwan_q** и **GobiNet**. Они не могут работать одновременно.

**Установка qmi_wwan_q:**

```bash
# Шаг 1: Настроить usbnet
# (через Minicom) AT+QCFG="usbnet",0 → перезагрузить

# Шаг 2: Удалить конкурирующие драйверы
sudo modprobe -r GobiNet qmi_wwan

# Шаг 3: Проверить lsusb (Driver должен быть null)
lsusb -t

# Шаг 4: Установить qmi_wwan_q
cd Quectel_Linux&Android_QMI_WWAN_Driver
make
sudo make install
lsusb -t  # Проверить: Driver=qmi_wwan_q

# Шаг 5: Установить соединение через quectel-CM
cd quectel-CM
make
sudo ./quectel-CM

# Шаг 6: Проверить сетевую карту
ifconfig wwan0
# inet 40.19.182.5  netmask 255.255.255.252

# Шаг 7: Проверить маршруты и DNS
route -n
cat /etc/resolv.conf
# nameserver 202.103.224.68
# nameserver 202.103.225.68

# Шаг 8: Проверить связь
ping -I wwan0 www.qq.com
```

#### 3.2.1 RmNet Data Call (Linux) — GobiNet

**Важно:** GobiNet и qmi_wwan_q несовместимы. Перед установкой GobiNet удалите qmi_wwan_q.

```bash
# Шаг 2: Удалить все конкурирующие драйверы
sudo modprobe -r qmi_wwan_q qmi_wwan GobiNet

# Шаг 4: Установить GobiNet
cd Quectel_Linux&Android_GobiNet_Driver
make
sudo make install
lsusb -t  # Проверить: Driver=GobiNet

# Шаг 5: Установить соединение
cd quectel-CM
make
sudo ./quectel-CM

# Шаг 6–8: Аналогично qmi_wwan_q
ifconfig wwan0
route -n
ping -I wwan0 www.baidu.com
```

#### 3.2.2 ECM Data Call (Linux)

В Linux встроен ECM-совместимый драйвер `cdc_ether`. **Дополнительная установка не нужна.**

```bash
# Шаг 1: Настроить и перезагрузить
# AT+QCFG="usbnet",1 → AT+CFUN=1,1

# Шаг 2: Проверить lsusb
lsusb -t  # Driver=cdc_ether

# Шаг 3: Проверить сетевую карту
ifconfig usb0
# inet 192.168.225.38  netmask 255.255.255.0  (приватный IP)

# Шаг 4: Проверить маршруты и DNS
route -n
cat /etc/resolv.conf
# nameserver 192.168.225.1

# Шаг 5: Проверить связь
ping -4 -I usb0 www.baidu.com
```

#### 3.2.3 MBIM Data Call (Linux)

В Linux для MBIM не нужен дополнительный драйвер. Используется только **quectel-CM**.

```bash
# Шаг 1: AT+QCFG="usbnet",2 → перезагрузить
# Шаг 2: lsusb -t → Driver=cdc_mbim

# Шаг 3: Установить соединение
cd quectel-CM
make
sudo ./quectel-CM

# Шаг 4: Проверить сетевую карту
ifconfig wwan0
# inet 10.185.130.80  netmask 255.255.255.224  (публичный IP)

# Шаг 5: Проверить маршруты и DNS
route -n
cat /etc/resolv.conf
# nameserver 221.7.136.69
# nameserver 221.7.128.69

# Шаг 6: Проверить связь
ping 8.8.8.8 -I wwan0
```

#### 3.2.4 RNDIS Data Call (Linux)

В Linux встроен RNDIS-совместимый драйвер. **Дополнительная установка не нужна.**

```bash
# Шаг 1: AT+QCFG="usbnet",3 → перезагрузить
# Шаг 2: lsusb -t → Driver=rndis_host

# Шаг 3: Проверить сетевую карту
ifconfig usb0
# inet 192.168.225.35  netmask 255.255.255.0  (приватный IP)

# Шаг 4: Проверить маршруты и DNS
route -n
cat /etc/resolv.conf
# nameserver 192.168.225.1

# Шаг 5: Проверить связь
ping -4 -I usb0 www.baidu.com
```

---

### 3.3 PPP Data Call

PPP (Point-to-Point Protocol) — метод dial-up подключения через последовательный порт. Работает как в Windows, так и в Linux.

**Ссылка:** Подробное описание PPP см. в документе:
- `Quectel_EC2x&EG2x&EG9x&EM05_Series_PPP_Application_Note`

---

### 3.4 AT$QCRMCALL Data Call

RmNet data call инициируется командой `AT$QCRMCALL=1,1` для всех модулей EC2x, EG2x, EG9x и EM05. В отличие от стандартного RmNet, **соединение инициирует сам модуль** (не TE через QMI/MBIM).

#### AT$QCRMCALL — Синтаксис

```
# Инициировать RmNet data call
AT$QCRMCALL=1,1

$QCRMCALL: 1,V4    ← URC: соединение установлено (IPv4)

OK
```

#### 3.4.1 AT$QCRMCALL Windows

```
# Шаг 1: AT+QCFG="usbnet",0 → перезагрузить
# Шаг 2: Удалить другие драйверы (если были RNDIS и т.д.)
# Шаг 3: Установить Quectel_Windows_USB_Driver(Q)_NDIS
# Шаг 4: Проверить "Quectel Wireless Ethernet Adapter" в Device Manager
# Шаг 5: Убедиться, что сеть не подключена (Disconnected)
# Шаг 6: Отправить команду
AT$QCRMCALL=1,1
$QCRMCALL: 1,V4
OK

# Шаг 7: ipconfig → Mobile Broadband adapter Cellular
#   IPv4: 10.76.14.160
#   Mask: 255.255.255.192
#   GW:   10.76.14.161

# Шаг 8: Проверить связь
ping 8.8.8.8 -S 10.76.14.160
```

#### 3.4.2 AT$QCRMCALL Linux

```bash
# Шаг 1: AT+QCFG="usbnet",0 → перезагрузить

# Шаг 2: Открыть Minicom и отправить команду
AT$QCRMCALL=1,1
$QCRMCALL: 1,V4
OK

# Шаг 3: ifconfig → увидеть новый интерфейс (enp0s11u1i4 или подобный)
# Без IP-адреса изначально

# Шаг 4: Отключить и включить интерфейс для получения IP
sudo ifconfig enp0s11u1i4 down
sudo ifconfig enp0s11u1i4 up

# Шаг 5: Получить IP через DHCP
sudo udhcpc -i enp0s11u1i4
# Lease of 10.48.28.169 obtained
# Adding DNS 202.103.224.68

# Шаг 6: Проверить маршруты
route -n
# 0.0.0.0   10.48.28.170  0.0.0.0   UG 101 0 0 enp0s11u1i4

# Шаг 7: Проверить связь
ping 8.8.8.8 -I enp0s11u1i4
```

---

## 2. Глава 4: Linux Multiple Data Call (Множественный Data Call)

**Multiple data call** — создание нескольких виртуальных сетевых карт на одной физической карте. Каждая виртуальная карта обслуживает соединение с отдельным PDN (Public Data Network / APN).

### Архитектура (Multiple Data Call Diagram)

```
Host                    Modem              Core Network
┌─────────────┐         ┌──────────┐
│ Network Card 1 │      │   IP1    │ ←→ PDN1 ←→ APN1
│             │ USB     │          │
│ Network Card 2 │ ←──→ │   IP2    │ ←→ PDN2 ←→ APN2
│             │         │          │
│ Network Card 3 │      │   IP3    │ ←→ PDN3 ←→ APN3
└─────────────┘         └──────────┘
```

**Инструменты:**
- `quectel-CM` — основная программа data call
- `quectel-qmi-proxy` — прокси для множественного PDN через qmi_wwan_q
- `quectel-mbim-proxy` — прокси для множественного PDN через cdc_mbim

### Таблица методов Multiple Data Call (Table 3)

| Драйвер | Шаги настройки |
|---------|---------------|
| qmi_wwan_q | 1. Установить qmap_mode = N (до 4 VLAN); 2. Запустить quectel-qmi-proxy в фоне; 3. Запустить quectel-CM -n \<PDN\> |
| GobiNet | 1. Установить qmap_mode = N (до 4 VLAN); 2. Запустить quectel-CM -n \<PDN\> |
| cdc_mbim | 1. Создать VLAN: `ip link add link wwan0 name wwan0.X type vlan id X`; 2. Запустить quectel-mbim-proxy в фоне; 3. Запустить quectel-CM -n \<PDN\> (n = X) |

---

### 4.1 RmNet Multiple Data Call — qmi_wwan_q

```bash
# Шаг 1: AT+QCFG="usbnet",0 → перезагрузить
# Шаг 2: Подключить модуль к хосту по USB
# Шаг 3: Удалить native драйверы
sudo modprobe -r GobiNet qmi_wwan

# Шаг 4: Установить qmi_wwan_q с поддержкой qmap (4 сетевых карты)
cd Quectel_Linux&Android_QMI_WWAN_Driver
make
sudo insmod qmi_wwan_q.ko qmap_mode=4
lsusb -t  # Проверить: Driver=qmi_wwan_q

# Шаг 5: Запустить прокси в фоне
make
sudo ./quectel-qmi-proxy -d /dev/cdc-wdm0

# Шаг 6: Первое соединение (PDN 1, APN = ctnet)
sudo ./quectel-CM -n 1 -s ctnet
# Создаётся wwan0_1:
#   inet 10.66.207.116  Mask:255.255.255.248

# Шаг 8: Проверить связь по первому PDN
ping 8.8.8.8 -I wwan0_1

# Шаг 9: Второе соединение (PDN 3, APN = ctwap)
sudo ./quectel-CM -n 3 -s ctwap
# Создаётся wwan0_3:
#   inet 10.66.107.40  Mask:255.255.255.240

# Шаг 11: Проверить связь по второму PDN
ping 8.8.8.8 -I wwan0_3
```

---

### 4.2 RmNet Multiple Data Call — GobiNet

```bash
# Шаг 3: Удалить драйверы
sudo rmmod qmi_wwan_q GobiNet

# Шаг 4: Установить GobiNet с qmap
cd Quectel_Linux&Android_GobiNet_Driver
sudo insmod GobiNet.ko qmap_mode=4
lsusb -t  # Driver=GobiNet

# Шаг 5: Первое соединение
make
sudo ./quectel-CM -n 1 -s ctnet
# Создаётся usb0.1:
#   inet 10.68.122.139  Mask:255.255.255.248

# Шаг 7: Проверить связь
ping 8.8.8.8 -I usb0.1

# Шаг 8: Второе соединение
sudo ./quectel-CM -n 3 -s ctwap
# Создаётся usb0.3:
#   inet 10.66.90.169  Mask:255.0.0.0

# Шаг 10: Проверить связь
ping 8.8.8.8 -I usb0.3
```

---

### 4.3 MBIM Multiple Data Call

```bash
# Шаг 1: AT+QCFG="usbnet",2 → перезагрузить
# Шаг 2: lsusb -t → Driver=cdc_mbim
# Шаг 3: su root (нужны права root)
# Шаг 4: ifconfig -a → увидеть wwp0s11u1i4 (без IP)

# Шаг 5: Создать VLAN-карты для PDN1 и PDN2
ip link add link wwp0s11u1i4 name wwp0s11u1i4.1 type vlan id 1
ip link add link wwp0s11u1i4 name wwp0s11u1i4.2 type vlan id 2
# Проверить: ifconfig wwp0s11u1i4.1 и ifconfig wwp0s11u1i4.2

# Шаг 6: Запустить quectel-mbim-proxy в фоне
./quectel-mbim-proxy &

# Шаг 7: Первое соединение (PDN 1, n=1, VLAN id 1)
./quectel-CM -n 1 -s cmnet
# netcard = wwp0s11u1i4.1

# Шаг 8: Второе соединение (PDN 2, n=2, VLAN id 2)
./quectel-CM -n 2 -s 4gnet
# netcard = wwp0s11u1i4.2

# Шаг 9: Добавить маршруты политики
ip ro add 1.1.1.1/32 dev wwp0s11u1i4.1
ip ro add 8.8.8.8/32 dev wwp0s11u1i4.2

# Шаг 10: Проверить связь по обоим PDN
ping 1.1.1.1 -I wwp0s11u1i4.1
ping 8.8.8.8 -I wwp0s11u1i4.2
```

---

## Сводная таблица: Linux — Необходимые драйверы

| Метод | Встроен в ядро? | Доп. драйвер | Инструмент |
|-------|----------------|-------------|-----------|
| RmNet / qmi_wwan_q | Нет | Quectel_Linux&Android_QMI_WWAN_Driver | quectel-CM |
| RmNet / GobiNet | Нет | Quectel_Linux&Android_GobiNet_Driver | quectel-CM |
| ECM | Да (cdc_ether) | — | — |
| MBIM | Да (cdc_mbim) | — | quectel-CM |
| RNDIS | Да (rndis_host) | — | — |

---

## Глоссарий (Table 5: Terms and Abbreviations)

| Аббревиатура | Полное название |
|-------------|----------------|
| AP | Access Point |
| APN | Access Point Name |
| CDC | Communications Device Class |
| DNS | Domain Name Server |
| ECM | Ethernet Control Model |
| IPA | IP Application Accelerator |
| MBIM | Mobile Broadband Interface Model |
| NDIS | Network Driver Interface Specification |
| PDN | Public Data Network |
| PPP | Point-to-Point Protocol |
| QMI | Qualcomm Messaging Interface |
| RmNet | RmNet Network Adapter |
| RNDIS | Remote Network Driver Interface Specification |
| TE | Terminal Equipment |
| USB | Universal Serial Bus |
| VLAN | Virtual Local Area Network |
| WLAN | Wireless Local Area Network |
| WWAN | Wireless Wide Area Network |

---

## Справочные документы (Appendix References)

| # | Документ |
|---|---------|
| [1] | Quectel_QCOM_User_Guide |
| [2] | Quectel_Windows_USB_Driver(Q)_NDIS_Installation_Guide |
| [3] | Quectel_QConnectManager_Linux_User_Guide |
| [4] | Quectel_UMTS_LTE_5G_Linux_USB_Driver_User_Guide |
| [5] | Quectel_EC2x&EG2x&EG9x&EM05_Series_PPP_Application_Note |
| [6] | Quectel_EC2x&EG2x&EG9x&EM05_Series_QCFG_AT_Commands_Manual |
| [7] | Quectel_EC2x&EG9x&EG2x-G&EM05_Series_AT_Commands_Manual |
| [8] | Quectel_Windows_USB_Driver(Q)_ECM_Installation_Guide |
| [9] | Quectel_Windows_USB_Driver(Q)_RNDIS_Installation_Guide |

---

## Связанные документы

- [[quectel-ec25-gateway]] — Проект шлюза
- [[power-backoff]] — Управление мощностью передатчика
- [[security-features]] — Функции безопасности
