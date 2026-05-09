---
type: research
title: EC25-EUX — IoT SaaS и облачные платформы
created: 2026-05-09
updated: 2026-05-09
status: active
tags: [saas, cloud, iot, mqtt, platform]
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# IoT SaaS / Cloud Platforms — Quectel EC25-EUX

← [[quectel-ec25-gateway]]

---

## Quectel DMP (собственная платформа Quectel)

Quectel имеет свою IoT-платформу — **Quectel DMP** (также называют QuecCloud).

| Параметр | Значение |
|----------|---------|
| Login portal | https://iot-cloud.quectel.com/Login |
| Документация | https://iot-cloud-docs.quectel.com/en/productIntroduce/product-01.html |
| Страница | https://www.quectel.com/services/queccloud-iot/ |
| Протоколы | MQTT, LwM2M |
| Поддерживаемые сети | 2G/3G/4G/5G/NB-IoT |

**Функции:**
- Provisioning устройств
- OTA (FOTA) — удалённое обновление прошивки
- Remote debugging
- Rule engine
- OpenAPI (REST)
- Per-device TLS сертификаты
- QuecPython интеграция

---

## ThingsBoard (open-source IoT)

Популярная open-source IoT платформа. EC25 подключается через MQTT.

**Как это работает с EC25:**
1. AT+QMTOPEN → подключиться к ThingsBoard MQTT broker
2. AT+QMTCONN с device access token как username
3. Публиковать телеметрию на `v1/devices/me/telemetry`

| Ресурс | Ссылка |
|--------|--------|
| EC25 + ThingsBoard guide (NORVI) | https://www.hackster.io/bhanuka/send-modbus-data-to-thingsboard-with-quectel-ec25-28d02c |
| ThingsBoard MQTT docs | https://thingsboard.io/docs/user-guide/integrations/mqtt/ |
| ThingsBoard + EMQX | https://www.emqx.com/en/blog/how-to-use-thingsboard-to-access-mqtt-data |

---

## EMQX (MQTT Broker)

Высокопроизводительный MQTT брокер. Работает нативно с EC25 через стандартные AT MQTT команды. Никакого специального драйвера не нужно — только протокол.

- Сайт: https://www.emqx.com/
- Порты: 1883 (plain), 8883 (TLS), 8083 (WebSocket)

---

## AWS IoT Core

EC25 подключается через MQTT + TLS. Нужно загрузить CA сертификат через `AT+QFUPL`.

- Форум Quectel: https://forums.quectel.com/t/ec25-g-aws-iot-mqtt-not-working/27230
- Порт: 8883 (MQTT over TLS)
- Аутентификация: X.509 сертификаты

---

## Azure IoT Hub

EC25 + Azure через MQTT с SAS токеном.

- Форум: https://forums.quectel.com/t/ec25-azure-mqtt-using-sas-token/24466
- Протокол: MQTT или AMQP
- Аутентификация: SAS токен или X.509

---

## Alibaba Cloud IoT (Aliyun IoT Platform)

Стандарт для большинства китайских OEM-систем. Battery swap станции китайского производства скорее всего используют именно Aliyun.

- Протокол: MQTT на порту 1883/8883
- Собственные темы в формате: `/<productKey>/<deviceName>/user/...`
- Аутентификация: TripleAuth (productKey + deviceName + deviceSecret)
- Документация: https://www.alibabacloud.com/help/en/iot-platform/

---

## Huawei Cloud IoT / OneNET / Tencent IoT Hub

Все три используются в китайских промышленных системах. Работают по MQTT или CoAP. EC25 подключается через стандартные AT MQTT команды.

**OneNET** (China Mobile IoT Platform) — часто используется в smart city проектах.

---

## HiveMQ

Enterprise MQTT брокер. Работает идентично EMQX с EC25.

---

## Типичный стек battery swap станции

```
[Каждый отсек]
    STM32/GD32 MCU → RS485 Modbus RTU
        → Зарядный ток, BMS данные, температура, замок
        → Датчик дыма

[Главная плата (хост-SoC)]
    RS485 master → опрашивает все отсеки
    → Переводит Modbus в MQTT/HTTP
    → Управляет EC25 через AT-команды

[Quectel EC25-EUX]
    4G LTE → облако
    MQTT publish → telemetry (заряд, статус, тревоги)
    MQTT subscribe → команды (открыть замок, перезагрузить)

[Облако (Aliyun / проприетарное)]
    → Мобильное приложение пользователя
    → Дашборд оператора
    → Биллинг
    → Нотификации (пожар, неисправность)
```

---

## OCPP (Open Charge Point Protocol)

Открытый стандарт для зарядной инфраструктуры. В секторе battery swap для электровелосипедов пока не стандарт, но OCPP 2.1 добавил поддержку battery swap.

| Ресурс | Ссылка |
|--------|--------|
| OCPP Python (open-source) | https://github.com/mobilityhouse/ocpp |
| OpenOCPP embedded stack | https://openocpp.com/ |

---

## Сравнение платформ

| Платформа | Open Source | Цена | Протокол | Где используется |
|----------|------------|------|---------|-----------------|
| Quectel DMP | Нет | Коммерческий | MQTT, LwM2M | Quectel-based устройства |
| ThingsBoard | Да (Community) | Free / Enterprise | MQTT, HTTP, CoAP | Глобально |
| EMQX | Да (Community) | Free / Enterprise | MQTT | Глобально |
| AWS IoT Core | Нет | Pay-per-use | MQTT, HTTP | Enterprise |
| Azure IoT Hub | Нет | Pay-per-use | MQTT, AMQP | Enterprise |
| Aliyun IoT | Нет | Коммерческий | MQTT, CoAP | Китайские OEM |
| OneNET | Нет | Коммерческий | MQTT, CoAP | Smart City Китай |
