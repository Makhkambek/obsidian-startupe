---
type: research
title: EC25-EUX — Безопасность и CVE
created: 2026-05-09
updated: 2026-05-09
status: active
tags: [security, cve, vulnerability, firmware]
links:
  - "[[07_Projects/quectel-ec25-gateway/quectel-ec25-gateway]]"
---

# Безопасность — Quectel EC25-EUX

← [[quectel-ec25-gateway]]

---

## CVE-2021-31698 (CRITICAL — CVSS 9.8)

| Параметр | Значение |
|----------|---------|
| CVE ID | CVE-2021-31698 |
| CVSS Score | 9.8 CRITICAL |
| Тип | OS Command Injection (CWE-78) |
| Затронутые | Quectel EG25-G firmware ≤ 202006130814 |
| Вектор атаки | Remote, без аутентификации |

**Описание:**  
Атакующий отправляет AT-команду со shell-метасимволами в поле ввода функции `quectel_handle_fumo_cfg`, которую обрабатывает `atfwd_daemon`. Это позволяет выполнить произвольный код с привилегиями модуля.

**Важно:** Уязвимость в EG25-G, а не EC25. Но оба работают на схожей архитектуре MDM9607. Требует физического/сетевого доступа к AT-порту.

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2021-31698

---

## PentHertz — FOTA Backdooring (без CVE)

**Исследование:** Quectel модули (EC20 явно, возможно и EC25) раскрывают OMA DM конфигурацию с URL-адресами серверов обновлений и учётными данными.

**Проблемы:**
- FOTA-серверы использовали HTTP (не HTTPS)
- Старые уязвимые фреймворки на серверах
- Bypass аутентификации через verb tampering
- **Последствие:** Массовая компрометация модулей через взлом одного FOTA-сервера

**Митигация:**
- Использовать HTTPS для FOTA
- Проверять подписи прошивок
- Мониторить OMA DM конфигурацию

- Блог: https://penthertz.com/blog/mobile-iot-modules-FOTA-backdooring-at-scale.html

---

## Общая поверхность атаки EC25

### Физический доступ (USB)
- AT-порт `/dev/ttyUSB2` даёт полный контроль:
  - Отправка SMS от имени устройства
  - Управление сессией данных
  - GPS spoofing
  - Чтение IMSI/IMEI
- **Митигация:** Ограничить физический доступ, отключить ненужные AT команды через `AT+QCFG`

### QuecOpen — нет sandboxing
- Приложения QuecOpen работают как root без изоляции
- Компрометация приложения = компрометация всего модуля

### DFOTA по HTTP
- По умолчанию DFOTA использует HTTP (не HTTPS)
- Нужно явно настраивать TLS: `AT+QMTCFG="ssl"` и загружать CA сертификат

### ADB root доступ
- Требует device-specific passcode от Quectel
- Механизм challenge/response защищает от стандартных брутфорс атак
- Но Quectel сами могут предоставить passcode — vendor backdoor

---

## ADB root механизм (подробно)

Quectel использует **per-device challenge/response** для root доступа:

```
AT+QADBKEY?  →  +QADBKEY: 1234567890  (challenge — уникален для каждого модуля)
```

Этот challenge отправляется в Quectel support → они генерируют passcode:
```
AT+QADBKEY="u4c96sYuar7EPn8tlN7Ux0"  →  OK  (unlock)
```

После unlock — root пароль также предоставляется Quectel per-device.

**Вывод:** Нет универсального root пароля. Каждый модуль уникален.

---

## Советы по безопасности при перепрошивке

1. **Сдампить прошивку перед изменениями:**
   ```bash
   pip3 install edl
   edl rl ./backup/ --genxml
   ```

2. **Проверить версию перед прошивкой** (R06 и R08 несовместимы):
   ```
   AT+QGMR
   ```

3. **Использовать только официальную прошивку** от Quectel — не прошивки с Baidu/4PDA/форумов

4. **HTTPS для FOTA** — если настраиваешь удалённое обновление

5. **Не оставлять AT-порт открытым** в production без аутентификации

---

## Ресурсы по безопасности

| Ресурс | Ссылка |
|--------|--------|
| Quectel Security Bulletins | https://security.quectel.com/vulnerability/website/security-bulletins-keyword |
| Quectel IoT Security страница | https://www.quectel.com/iot-product-security/ |
| CVE-2021-31698 NVD | https://nvd.nist.gov/vuln/detail/CVE-2021-31698 |
| PentHertz FOTA research | https://penthertz.com/blog/mobile-iot-modules-FOTA-backdooring-at-scale.html |
