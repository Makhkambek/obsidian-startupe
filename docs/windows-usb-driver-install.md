---
type: reference
title: Windows USB Drivers Installation Guide (UC20/UC15/EC20/EC21/EC25)
created: 2026-05-10
updated: 2026-05-10
status: active
tags:
  - quectel
  - ec25
  - ec21
  - ec20
  - uc20
  - uc15
  - windows
  - usb
  - driver
  - installation
source: quectel_uc20uc15ec20ec21ec25_windows_usb_drivers_installation_guide_v1-2.pdf
links:
  - "[[quectel-ec25-gateway]]"
---

# Windows USB Drivers — Руководство по установке

Руководство описывает процесс установки USB-драйверов Quectel для модемов серий UC20, UC15, EC20, EC21, EC25 на операционной системе Windows.

## Информация о пакете

| Параметр | Значение |
|----------|----------|
| Пакет драйверов | `Quectel_USB_Drivers_for_UC20&UC15&EC20_V1.1.zip` |
| Версия драйвера | V2.3.0.0 |
| Путь установки по умолчанию | `D:\Program Files\Quectel\UC20&UC15&EC20\` |
| Инсталлятор | InstallShield Wizard |

## Установка драйверов

### Шаг 1: Подготовка

1. Распаковать архив `Quectel_USB_Drivers_for_UC20&UC15&EC20_V1.1.zip`
2. Открыть папку с распакованными файлами
3. Убедиться, что модем **не подключён** к компьютеру до завершения установки

### Шаг 2: Запуск установщика

1. Запустить файл `setup.exe` из распакованной папки
2. Откроется мастер InstallShield Wizard
3. Нажать **Next** для продолжения

### Шаг 3: Выбор пути установки

1. Оставить путь по умолчанию: `D:\Program Files\Quectel\UC20&UC15&EC20\` или изменить при необходимости
2. Нажать **Next**

### Шаг 4: Установка

1. Нажать **Install** для начала установки
2. Дождаться завершения копирования файлов
3. При запросе разрешения UAC нажать **Yes**

### Шаг 5: Завершение

1. Нажать **Finish** по завершении
2. Подключить модем через USB-кабель
3. Windows автоматически установит устройства

## Распознаваемые устройства после установки

### UC20 — COM-порты и устройства

| Устройство | COM-порт |
|-----------|----------|
| Quectel USB Modem | — |
| Quectel USB AT Port | COM54 |
| Quectel USB DM Port | COM52 |
| Quectel USB NMEA Port | COM53 |

### UC15 — COM-порты и устройства

| Устройство | Примечание |
|-----------|-----------|
| Quectel USB Modem #3 | PPP |
| Quectel HS-USB WWAN Adapter | NDIS-адаптер |
| Quectel USB AT Port | AT-команды |
| Quectel USB DM Port | Диагностика |
| Quectel USB RESERVED Port | Зарезервирован |

### EC20 — COM-порты и устройства

| Устройство | Примечание |
|-----------|-----------|
| Quectel USB Modem #2 | PPP |
| Quectel Wireless Ethernet Adapter #2 | NDIS |
| Quectel USB AT Port | AT-команды |
| Quectel USB DM Port | Диагностика |
| Quectel USB NMEA Port | GPS данные |

> EC21 и EC25 используют аналогичную схему портов как EC20.

## Проверка установки

После подключения модема открыть **Диспетчер устройств** (Device Manager):

- Найти секцию **Ports (COM & LPT)**
- Должны появиться порты Quectel (AT Port, DM Port, NMEA Port, Modem)
- Убедиться, что нет устройств с жёлтым треугольником (ошибка драйвера)

Проверку также можно выполнить через **Computer Management**:
1. Правой кнопкой на «Мой компьютер» → Управление (Manage)
2. Диспетчер устройств (Device Manager)
3. Найти устройства Quectel в разделах «Modems» и «Ports»

## Удаление драйверов

### Способ 1: Через Панель управления

1. Открыть **Control Panel** → **Programs and Features**
2. Найти **Quectel USB Drivers** в списке программ
3. Нажать **Uninstall**
4. Подтвердить удаление нажав **Yes**
5. Дождаться завершения

### Проверка удаления

После удаления через **Computer Management → Device Manager** в разделе **Other devices** должны появиться записи **UMTS/HSPA Module** (неопознанные устройства) — это подтверждает, что драйверы удалены и модем больше не распознаётся корректно.

## Устранение неполадок

| Проблема | Решение |
|---------|---------|
| Устройства не появляются | Перезапустить Диспетчер устройств или перезагрузить ПК |
| Жёлтый треугольник у устройства | Переустановить драйверы через правую кнопку → Update driver |
| COM-порты не появляются | Проверить USB-кабель и USB-контроллер |
| Ошибка установки | Запустить установщик от имени Администратора |

## Поддерживаемые версии Windows

- Windows XP
- Windows Vista
- Windows 7 (32-bit / 64-bit)
- Windows 8 / 8.1
- Windows 10
