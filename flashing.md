---
type: research
title: EC25-EUX — Гайд по прошивке
created: 2026-05-09
updated: 2026-05-09
status: active
tags: [flashing, firmware, qflash, edl, recovery]
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Прошивка — Quectel EC25-EUX

← [[quectel-ec25-gateway]]

---

## Шаг 0 — Диагностика (сделать первым делом)

```bash
# Подключить USB, найти порты
ls /dev/ttyUSB*           # Linux
ls /dev/cu.*              # macOS

# Открыть AT-консоль (обычно ttyUSB2 или cu.usbmodem)
screen /dev/ttyUSB2 115200

# Команды диагностики
ATI                       # Модель: Quectel EC25-EUX
AT+QGMR                  # Прошивка: EC25EUXGAR08A09M1G (например)
AT+CIMI                  # IMSI (проверить SIM)
AT+CSQ                   # Сигнал (0-31)
AT+CPSI?                 # Текущий оператор + частота
```

**По версии прошивки определить серию:**
- `GAR06` → R06 серия (старая)
- `GAR08` → R08 серия (текущая)
- ⚠️ Нельзя прошивать R06 → R08 или наоборот!

---

## Шаг 1 — Получить прошивку

Официальная прошивка **не скачивается публично**. Способы:

### Через форум Quectel
1. Зарегистрироваться на forums.quectel.com
2. Пост в теме EC25-EUX прошивки: https://forums.quectel.com/t/ec25-ec-ec25-eux-firmware/18862
3. Написать версию своего модуля (из `AT+QGMR`) и попросить последнюю прошивку
4. Quectel staff ответят в личку или в тред

### По email
- support@quectel.com
- Указать: вариант (EC25-EUX), текущая версия, регион

### Developer portal (нужна регистрация)
- https://developer.quectel.com/en/resource-download?cid=4

**Актуальные версии (2024):**
- `EC25EUXGAR08A09M1G` — стабильная
- `EC25EUXGAR08A15M1G_20.200.20.200` — последняя известная

---

## Шаг 2A — Прошить через QFlash (Windows)

### Что нужно
- QFlash v5.8 или v5.9 (запросить у Quectel support)
- Quectel USB Driver: https://www.quectel.com/download-zone/
- Папка с прошивкой (содержит `.mbn`, `.ubi` файлы)

### Процедура
```
1. Установить Quectel USB Driver
2. Подключить EC25 по USB
3. Проверить Device Manager → должен быть "Quectel USB DM Port" (COM номер)
4. Открыть QFlash
5. Load FW Files → выбрать prog_nand_firehose_9x07.mbn
   (или файл в подпапке update/firehose/)
6. COM Port → выбрать DM порт
7. Baud Rate: 460800
8. Start → ждать PASS
9. Модуль перезагрузится автоматически
```

⚠️ В пути к папке с прошивкой не должно быть пробелов!  
⚠️ Не прерывать процесс!

Гайд: https://github.com/iamromulan/cellular-modem-wiki/blob/main/quectel/flash_firmware_windows.md

---

## Шаг 2B — Прошить через QFirehose (Linux / macOS)

### Что нужно
- `QFirehose_Linux_Android_V1.4.8` (запросить у Quectel)
- Папка с прошивкой (`update/firehose/` внутри)

### Процедура
```bash
# Остановить ModemManager (перехватывает порты)
sudo systemctl stop ModemManager

# Прошить
./QFirehose -n -f ./EC25EUXGAR08A15M1G/

# После перезагрузки проверить
# AT+QGMR на ttyUSB2
```

Гайд GL.iNet: https://docs.gl-inet.com/router/en/4/tutorials/upgrade_quectel_module_software/

---

## Шаг 2C — Прошить через bkerler/edl (open-source, Linux)

Работает без инструментов от Quectel. Использует Qualcomm EDL протокол.

```bash
# Установить
pip3 install edl

# Сначала — ДАМП на всякий случай!
edl rl ./backup/ --genxml

# Прошить
edl wl ./EC25EUXGAR08A15M1G/
```

Репо: https://github.com/bkerler/edl

---

## Дамп существующей прошивки (сделать ДО любых изменений!)

```bash
# Полный дамп всех разделов
pip3 install edl
edl rl ./backup_$(date +%Y%m%d)/ --genxml

# Или конкретный раздел
edl r system system_backup.ubi
edl r userdata userdata_backup.ubi
```

Это создаёт резервную копию — если что-то пойдёт не так, можно восстановить.

---

## Восстановление (RECOVERY / кирпич)

### Если USB ещё показывает `05C6:9008` (EDL режим)

```bash
# Linux: проверить
lsusb | grep "05c6:9008"

# Восстановить через QFirehose или edl
edl wl ./firmware_folder/
```

### Если модуль вообще не отвечает → принудительный EDL

Нужно перед включением питания замкнуть пин **BOOT** на 1.8V:
- На LGA EC25 это определённый пад
- На OEM-плате может быть тест-поинт или резистор на этом пине
- Найти через: осциллограф + схему PCB

После принудительного EDL → прошивать через `edl wl ./firmware/`

Пример для EG25-G (тот же чип): https://github.com/Biktorgj/quectel_eg25_recovery  
PineModems wiki: https://wiki.pine64.org/wiki/PineModems

---

## Файлы в пакете прошивки

| Файл | Назначение |
|------|-----------|
| `prog_nand_firehose_9x07.mbn` | Firehose programmer (пишет остальные файлы) |
| `appsboot.mbn` | Application bootloader |
| `sbl1.mbn` | Secondary Bootloader |
| `tz.mbn` | TrustZone |
| `rpm.mbn` | RPM firmware |
| `mdm9607-perf-boot.img` | Linux kernel |
| `NON-HLOS.ubi` | Cellular/modem firmware |
| `mdm9607-perf-sysfs.ubi` | Root filesystem |
| `usrdata.ubi` | User data partition |

---

## Прошивка QuecOpen

Если хочешь запускать свой код прямо внутри EC25:

### Fastboot метод (только QuecOpen firmware)
```bash
# Войти в fastboot
echo 'AT+QFASTBOOT' | atinout - /dev/ttyUSB2 -

# Проверить
fastboot devices

# Прошить компоненты
fastboot flash aboot appsboot.mbn
fastboot flash boot mdm9607-perf-boot.img
fastboot flash system mdm9607-perf-sysfs.ubi
fastboot flash userdata usrdata.ubi
```

### SDK нужно запросить у Quectel
- Email: support@quectel.com
- Нужно: название компании, задача, ожидаемый объём
- Дают SDK + matching QuecOpen base firmware

---

## Референс — что уже сделали люди на том же чипе

EC25-EUX построен на Qualcomm MDM9607. Biktorgj сделал ровно то же самое с EG25-G (идентичный чип) для PinePhone:

| Что сделал | Репо |
|-----------|------|
| Сдампил stock прошивку | https://github.com/Biktorgj/quectel_eg25_recovery |
| Написал unlocked bootloader | https://github.com/Biktorgj/quectel_lk |
| Написал полную кастомную прошивку | https://github.com/Biktorgj/pinephone_modem_sdk |

Его код — лучший референс для понимания структуры прошивки EC25.

Статья с пошаговым процессом: https://linmob.net/flashing-biktorgjs-modem-firmware/

---

## Поиск китайского OEM-кода

Если EC25 в стандартном режиме → OEM-код на хосте.  
Если QuecOpen → OEM-код в `/usrdata` на EC25.

### Проверить содержимое /usrdata (QuecOpen)
```bash
# Включить ADB (нужен passcode от Quectel)
AT+QADBKEY?    # получить challenge
# → запросить passcode у Quectel support
AT+QADBKEY="<passcode>"

# После unlock
adb shell ls /usrdata/
adb shell ps aux          # посмотреть процессы
adb pull /usrdata/ ./dump_usrdata/
```

### Проверить через UART debug (1.8V, пины 11/12)
```bash
# При включении — boot log с именами процессов
# На консоли видно что запускается в /etc/init.d/
```
