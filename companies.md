---
type: research
title: EC25-EUX — Компании и производители
created: 2026-05-09
updated: 2026-05-09
status: active
tags: [companies, oem, manufacturers, hardware]
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Компании — кто использует Quectel EC25-EUX

← [[quectel-ec25-gateway]]

---

## Производители плат на EC25-EUX

### EXVIST (главный OEM для EC25-EUX)
Китайский производитель промышленных IoT-шлюзов. Самый видимый OEM бренд с EC25-EUX на рынке.

| Продукт | Описание | Интерфейсы | Ссылка |
|---------|---------|-----------|--------|
| V519 WiFi Router | Industrial 4G + WiFi роутер | RS232/RS485, RJ45, WiFi, VPN | https://www.amazon.com/EXVIST-Industrial-EC25-EUX-External-Surveillance/dp/B09PMV7BND |
| V518 Embedded Board | PCB-плата (то что у нас?) | RS232/RS485, RJ45, VPN | https://www.exvist.com/products/4g-embedded-industrial-router-ec25-mini-pcie/4736458000003143075 |
| EC25-EUX USB Dongle (LCC) | USB модем | USB 2.0 | https://www.amazon.co.uk/EXVIST-Dongle-EC25-EUX-M2M-Industrial/dp/B096VSN1WL |
| EC25-EUX USB Dongle (Mini PCIe) | Mini PCIe → USB адаптер | USB 2.0 | https://www.amazon.com/EXVIST-Dongle-EC25-EUX-Mini-PCIe/dp/B0B56L1PTF |

V519 specs: 32-bit MCU, RS232+RS485+RJ45+WiFi, OpenVPN/IPsec/L2TP, -40°C до +75°C.

---

### Sixfab (Dev Boards / Eval Kits)
Турецкая компания, делает HAT-платы для Raspberry Pi с EC25.

| Продукт | Ссылка |
|---------|--------|
| RPi 3G/4G-LTE Base HAT | https://sixfab.com/product/raspberry-pi-base-hat-3g-4g-lte-minipcie-cards/ |
| EC25 Mini PCIe модуль отдельно | https://sixfab.com/product/quectel-ec25-mini-pcie-4g-lte-module/ |

Sixfab также ведёт отличную документацию и зеркалирует PDF от Quectel.

---

### Waveshare
Китайский производитель электронных компонентов. В каталоге — Compute Module boards с Mini PCIe слотом (принимает EC25). Сами используют EG25-G (global), но EC25-EUX совместим.

---

### Robustel
Промышленные IoT-роутеры корпоративного класса. Используют Quectel модули внутри (конкретный вариант не раскрывается публично).

| Продукт | Ссылка |
|---------|--------|
| R2000 Dual-SIM VPN Gateway | https://www.robustel.com/product/r2000-dual-sim-vpn-gateway/ |

---

### GL.iNet
OpenWrt-роутеры с Quectel EC25. GL-E750 Mudi, GL-X300B Collie (DIN-rail, RS485) — OpenWrt-based.

---

### NORVI (Industrial Arduino)
Промышленные Arduino-платы с EC25. Ведут хорошую документацию по MQTT и IoT-применению.
- Docs: https://norvi.io/docs/quectel-ec25-mqtt/

---

### EU-дистрибьюторы EC25-EUX

| Компания | Страна | Ссылка |
|---------|--------|--------|
| MC Technologies | Германия | https://mc-technologies.com/en/produkt/quectel-modul-ec25-eux-lcc/ |
| Getic | ЕС | https://www.getic.com/product/quectel-ec25-e-mini-pcie |
| Techship | Швеция/ЕС | https://techship.com/downloads/quectel-ec25-series-hardware-design-guide/ |
| 524wifi.com | ЕС/глобально | https://www.524wifi.com/index.php/quectel-ec25-eux-minipcie-optimized-lte-cat-4-module-ec25-eux-europe-emea-version.html |
| LynxPi | ЕС | https://lynxpi.io/products/quectel-ec25-eux |

---

## Производители Battery Swap станций (контекст нашей платы)

Оранжевый шкаф с отсеком №6 → скорее всего battery swap station для электровелосипедов.

### TYCORUN (крупнейший экспортёр)
- Китай, массовый производитель battery swap кабинетов
- Архитектура: CAN шина + RS485 внутри → 4G/WiFi облако
- Облако: проприетарное (TYCORUN SWAP)
- Сайт: https://www.tycorun.com/
- Блог: https://www.tycorun.com/blogs/news/battery-swap-station-system-solutions

### BITEAN
- Умные шкафы замены батарей
- Сайт: https://www.biteanbox.com/en-US/products/swapping_cabinet

### Yunku Intelligent (GZ Yunku)
- Guangzhou, аналогичные системы
- Документации на английском мало

### DELIXI Electric
- Производит автоматы, которые стоят на плате (видны на фото)
- Также есть своя линейка зарядных станций CDZC-series
- Сайт: https://www.delixi-electric.com/

---

## Кто ещё использует EC25 в промышленных применениях

| Индустрия | Применение |
|----------|-----------|
| Smart metering | Умные счётчики (газ, вода, электричество) |
| EV / e-scooter charging | Зарядные станции (вот наш случай) |
| Industrial automation | Удалённый мониторинг оборудования |
| Asset tracking | Трекинг транспорта / контейнеров |
| Smart city | Умные парковки, светофоры, мусорные баки |
| Lift/elevator IoT | Мониторинг лифтов (Digicom LIFTGATE) |
| Remote sensing | Погодные станции, мониторинг трубопроводов |
| ATM / POS remote | Банкоматы в зонах без кабельного интернета |

---

## Конкуренты EC25-EUX (другие модули LTE Cat 4)

| Модуль | Производитель | DL скорость | Форм-фактор | Цена (est.) | Ключевое |
|--------|-------------|------------|------------|------------|---------|
| **EC25-EUX** | **Quectel** | **150 Mbps** | Mini PCIe / LCC | ~$15–25 | Лучшая экосистема, QuecOpen, OpenWrt |
| SIM7600A | SIMCom | 10 Mbps | LGA | ~$25–35 | Больше GPIO/ADC, компактнее |
| u-blox SARA-R4 | u-blox | 375 kbps | LGA | ~$20–40 | Ultra-low power (LTE-M/NB-IoT) |
| Telit LE910C4 | Telit | 150 Mbps | Mini PCIe | ~$40–60 | Enterprise, ThreadX RTOS |
| Sierra Wireless EM7455 | Sierra | 300 Mbps | M.2 | ~$60–100 | Выше категория, корпоративный |

**Преимущества EC25:** Цена, документация, сообщество, QuecOpen Linux, OpenWrt, GNSS из коробки.  
**Недостатки:** Старый чипсет MDM9215, Linux 3.18 в QuecOpen (устаревший).
