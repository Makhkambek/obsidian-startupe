---
type: reference
title: "EC2x&EG9x&EM05 Series PPP Application Note"
created: 2026-05-10
updated: 2026-05-10
status: active
tags:
  - quectel
  - ec25
  - ppp
  - dial-up
  - linux
  - windows
  - at-commands
source: "quectel_ec2xeg9xem05_ppp_application_note_v1-1.pdf"
links: []
---

# EC2x&EG9x&EM05 Series PPP Application Note

**Версия:** 1.1  
**Применимые модули:** EC20, EC21, EC25, EG91, EG95, EM05

PPP (Point-to-Point Protocol) — протокол точка-точка, используемый для установки соединения с интернетом через модем. Данный документ описывает настройку PPP dial-up соединения на Windows 10 и Linux.

---

## 1. Обзор PPP

PPP используется для инкапсуляции сетевых протоколов (IP, IPX) при передаче через последовательные каналы. При работе с LTE-модулем Quectel:

- Модуль выступает как **DCE** (Data Communication Equipment)
- TE (компьютер) выступает как **DTE** (Data Terminal Equipment)
- Порт для PPP: как правило `/dev/ttyUSB3` (Linux) или виртуальный COM-порт (Windows)
- Перед установкой PPP необходимо настроить PDP-контекст командой `AT+CGDCONT`

### Ключевые термины

| Термин | Описание |
|--------|----------|
| APN | Access Point Name — имя точки доступа оператора |
| CHAP | Challenge Handshake Authentication Protocol |
| DCD | Data Carrier Detect |
| DNS | Domain Name Server |
| DTR | Data Terminal Ready |
| GPRS | General Packet Radio Service |
| IP | Internet Protocol |
| IPCP | IP Control Protocol |
| LCP | Link Control Protocol |
| PAP | Password Authentication Protocol |
| PDP | Packet Data Protocol |
| PPP | Point-to-Point Protocol |

---

## 2. AT-команды для PPP

### Настройка PDP-контекста

```
AT+CGDCONT=1,"IP","<APN>"
```

- `1` — ID PDP-контекста (1–15)
- `"IP"` — тип протокола (IP/IPV6/IPV4V6)
- `"<APN>"` — имя точки доступа оператора, например `"CMNET"`, `"internet"`, `"3gnet"`

**Пример:**
```
AT+CGDCONT=1,"IP","CMNET"
OK
```

### Набор номера для установки PPP

```
ATD*99#
```

или с указанием CID и профиля:

```
ATD*99***1#     // PDP context 1
ATD*99***2#     // PDP context 2
```

### Завершение PPP-сессии

```
AT&D2           // Завершить сессию при опускании сигнала DTR
+++             // Перейти в командный режим из data-режима
ATH             // Повесить трубку
```

---

## 3. Настройка PPP на Windows 10

### Шаг 1: Установка драйвера модема

1. Открыть **Диспетчер устройств** → **Модемы** → **Добавить устаревшее оборудование**
2. Выбрать **Установка вручную** → **Модемы**
3. Выбрать **Standard 19200 bps Modem**
4. Указать COM-порт модуля (например, COM5 — Quectel USB AT Port)
5. Убедиться, что модем появился в разделе **Модемы**

### Шаг 2: Создание Dial-Up подключения

1. **Параметры** → **Сеть и Интернет** → **Коммутируемое** → **Настройка нового подключения**
2. Выбрать **Подключиться к Интернету** → **Коммутируемое**
3. Ввести:
   - Номер телефона: `*99#`
   - Имя пользователя: (оставить пустым или задать по требованию оператора)
   - Пароль: (оставить пустым или задать по требованию оператора)
4. Нажать **Создать**

### Шаг 3: Настройка дополнительных параметров модема

1. **Диспетчер устройств** → **Модемы** → двойной клик по модему
2. Вкладка **Дополнительно** → в поле **Дополнительные инициализирующие команды** ввести:
   ```
   AT+CGDCONT=1,"IP","CMNET"
   ```
   (заменить CMNET на APN вашего оператора)

### Шаг 4: Подключение

- Открыть **Параметры** → **Сеть и Интернет** → **Коммутируемое**
- Выбрать созданное подключение → **Подключить**

### Шаг 5: Отключение

- **Параметры** → **Сеть и Интернет** → **Коммутируемое** → **Отключить**

---

## 4. Настройка PPP на Linux

### 4.1 Метод 1: pppd с конфигурационными файлами

Необходимо создать три файла:

#### Файл 1: `/etc/ppp/peers/quectel-ppp`

```
/dev/ttyUSB3 115200
user "test"
password "test"
connect '/usr/sbin/chat -s -v -f /etc/ppp/quectel-chat-connect'
disconnect '/usr/sbin/chat -s -v -f /etc/ppp/quectel-chat-disconnect'
noauth
persist
defaultroute
usepeerdns
hide-password
noipdefault
novj
novjccomp
ipcp-accept-local
ipcp-accept-remote
```

**Параметры:**
- `/dev/ttyUSB3` — последовательный порт модуля (обычно ttyUSB3 для Quectel)
- `115200` — скорость порта
- `user`, `password` — учётные данные (если требует оператор)
- `defaultroute` — добавить маршрут по умолчанию через ppp0
- `usepeerdns` — использовать DNS-серверы от оператора

#### Файл 2: `/etc/ppp/quectel-chat-connect`

```
TIMEOUT 30
ABORT "BUSY"
ABORT "NO CARRIER"
ABORT "NO DIALTONE"
ABORT "ERROR"
ABORT "NO ANSWER"
"" AT
OK ATE0
OK ATI;+CSUB;+CSQ;+CPIN?;+COPS?;+CGREG?;&D2
OK AT+CGDCONT=1,"IP","3gnet",,0,0
OK ATD*99#
CONNECT
```

**Примечания:**
- `3gnet` — заменить на APN вашего оператора
- `ATD*99#` — стандартный номер для GPRS/LTE
- `CONNECT` — ожидание ответа от модема

#### Файл 3: `/etc/ppp/quectel-chat-disconnect`

```
TIMEOUT 20
ABORT "ERROR"
"" +++
"" +++
"" +++
SAY "Sent break three times\n"
"" ATH
SAY "Sent hang-up\n"
"" AT&F
SAY "Restored factory defaults\n"
```

#### Запуск PPP:

```bash
sudo pppd call quectel-ppp &
```

#### Проверка соединения:

```bash
ifconfig ppp0          # Посмотреть IP-адрес
route -n               # Посмотреть таблицу маршрутизации
cat /etc/resolv.conf   # Посмотреть DNS
ping -4 www.amazon.com # Проверить подключение
```

#### Завершение PPP:

```bash
sudo killall pppd
# или
sudo ./quectel-ppp-kill
# или через minicom:
AT&D2
```

---

### 4.2 Метод 2: Скрипт quectel-pppd.sh

Более простой способ — использовать готовый shell-скрипт:

```bash
./quectel-pppd.sh /dev/ttyUSB3 cmnet test test ATD*99***2#
```

**Параметры скрипта:**

| Параметр | Переменная | Описание |
|----------|-----------|----------|
| 1 | `QL_DEVNAME` | Последовательный порт модуля |
| 2 | `QL_APN` | APN оператора |
| 3 | `QL_USER` | Имя пользователя |
| 4 | `QL_PASSWORD` | Пароль |
| 5 | `QL_PDP` | Номер набора (ATD*99#, ATD*99***1# и т.д.) |

Дополнительные переменные в скрипте: `QL_IP` (тип IP-протокола).

**Проверка и завершение:**

```bash
# Проверить интерфейс
ifconfig ppp0

# Завершить
sudo killall pppd
```

---

## 5. Пример полного сеанса (Linux pppd)

```
# Запуск
sudo pppd call quectel-ppp &

# Вывод (journalctl или stderr):
Script /usr/sbin/chat -s -v -f /etc/ppp/quectel-chat-connect finished (pid XXXX), status = 0x0
Serial connection established.
using channel 1
Using interface ppp0
Connect: ppp0 <--> /dev/ttyUSB3
local IP address 10.88.159.130
remote IP address 10.64.64.64
primary DNS address 119.6.6.6
secondary DNS address 119.7.7.7

# Проверка
$ ifconfig ppp0
ppp0  Link encap:Point-to-Point Protocol
      inet addr:10.88.159.130  P-t-P:10.64.64.64  Mask:255.255.255.255
      UP POINTOPOINT RUNNING NOARP MULTICAST  MTU:1500  Metric:1

$ ping -4 www.amazon.com
PING www.amazon.com (54.239.26.128): 56 data bytes
64 bytes from 54.239.26.128: icmp_seq=0 ttl=223 time=97.6 ms
```

---

## 6. Типичные проблемы

| Проблема | Решение |
|----------|---------|
| pppd не запускается | Проверить наличие `/dev/ttyUSB3`, права доступа (`sudo`) |
| ABORT "NO CARRIER" | Проверить APN, вставку SIM-карты (`AT+CPIN?`) |
| Нет маршрута по умолчанию | Добавить `defaultroute` в файл peers |
| DNS не работает | Добавить `usepeerdns` в файл peers |
| Windows: ошибка при дозвоне | Проверить COM-порт в Extra Settings, правильность APN |
