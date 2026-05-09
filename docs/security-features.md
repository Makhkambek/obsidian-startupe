---
type: reference
title: "Quectel EC2x/EG2x/EG9x — Security Feature Application Note"
created: 2026-05-10
updated: 2026-05-10
status: complete
tags:
  - quectel
  - ec25
  - security
  - secure-boot
  - secure-debug
  - at-commands
source: "quectel_ec2xeg2xeg9x_series_security_feature_application_note_v1-1.pdf"
---

# Security Features — EC2x/EG2x/EG9x

[[quectel-ec25-gateway]]

## Обзор

Серия модулей EC2x/EG2x/EG9x поддерживает три основных механизма безопасности:

| Функция | Описание | Обратимость |
|---------|----------|-------------|
| **Secure Boot** | Верификация цепочки загрузки через аппаратный eFuse | Необратима (однократная запись eFuse) |
| **Secure Debug** | Защита паролем доступа к DM log, RAM dump, ADB, Linux console | Обратима |
| **Secure DFOTA** | RSA-верификация delta-пакетов прошивки | Встроена в recovery, не конфигурируется |

Управление большинством функций безопасности выполняется через команду `AT+QSECCFG`.

Применимые модули: EC20-CE, EC21, EC25, EG21-G, EG21-GL, EG25-G, EG25-GL, EG91, EG95.

---

## AT+QSECCFG — Основная команда конфигурации безопасности

### Запрос поддерживаемых подкоманд

```
AT+QSECCFG=?

+QSECCFG: "dbg_pwd"
+QSECCFG: "dm_log_ctl"
+QSECCFG: "dump_ctl"
+QSECCFG: "adb_auth"
+QSECCFG: "secboot"

OK
```

---

## 1. Secure Debug — Управление паролем

### AT+QSECCFG="dbg_pwd" — Управление паролем отладки

#### Запрос текущего состояния

```
AT+QSECCFG="dbg_pwd"

+QSECCFG: "dbg_pwd",<pwd_status>,<dbg_status>

OK
```

**Параметры ответа:**

| Параметр | Значение | Описание |
|----------|----------|----------|
| `<pwd_status>` | 0 | Пароль не установлен |
| `<pwd_status>` | 1 | Пароль установлен |
| `<dbg_status>` | 0 | Secure Debug не авторизован |
| `<dbg_status>` | 1 | Secure Debug авторизован |

#### Установка или смена пароля (mode=1)

```
AT+QSECCFG="dbg_pwd",1,<cpwd>,<npwd>
```

| Параметр | Описание |
|----------|----------|
| `<cpwd>` | Текущий пароль (если пароль ещё не установлен — пустая строка `""`) |
| `<npwd>` | Новый пароль (8–16 байт, двойные кавычки `"` внутри пароля запрещены) |

**Примеры:**
```
# Установить пароль впервые (пароля нет)
AT+QSECCFG="dbg_pwd",1,"","MyPass123"

OK

# Сменить пароль
AT+QSECCFG="dbg_pwd",1,"MyPass123","NewPass456"

OK
```

**Важно:** Установка нового пароля **сбрасывает конфигурацию отладки к значениям по умолчанию**.

#### Авторизация Secure Debug (mode=2)

После авторизации становятся доступны инструменты отладки (DM log, RAM dump, ADB, Linux console):

```
AT+QSECCFG="dbg_pwd",2,<cpwd>

OK
```

#### Отзыв авторизации Secure Debug (mode=3)

```
AT+QSECCFG="dbg_pwd",3,<cpwd>

OK
```

#### Удаление пароля (mode=0)

```
AT+QSECCFG="dbg_pwd",0,<cpwd>

OK
```

Параметр `<npwd>` при mode=0 не указывается. После удаления пароля Secure Debug будет доступен без авторизации.

#### Блокировка при ошибках ввода пароля

**Критично:** При вводе неверного пароля **3 раза подряд** модуль автоматически перезагружается.

---

## 2. DM Log — Управление журналом диагностики

### AT+QSECCFG="dm_log_ctl" — Включение/отключение DM log

#### Запрос текущего состояния

```
AT+QSECCFG="dm_log_ctl"

+QSECCFG: "dm_log_ctl",<switch>

OK
```

#### Установка

```
AT+QSECCFG="dm_log_ctl",<switch>
```

| `<switch>` | Описание |
|-----------|----------|
| 0 | DM log отключён |
| 1 | DM log включён |

**Важно:** Изменение вступает в силу **после перезагрузки модуля**.

**Пример:**
```
# Включить DM log
AT+QSECCFG="dm_log_ctl",1
OK

# Перезагрузить модуль для применения
AT+CFUN=1,1
OK
```

---

## 3. RAM Dump — Управление дампом памяти

### AT+QSECCFG="dump_ctl" — Включение/отключение RAM dump

#### Запрос текущего состояния

```
AT+QSECCFG="dump_ctl"

+QSECCFG: "dump_ctl",<switch>

OK
```

#### Установка

```
AT+QSECCFG="dump_ctl",<switch>
```

| `<switch>` | Описание |
|-----------|----------|
| 0 | RAM dump отключён (значение по умолчанию) |
| 1 | RAM dump включён |

**Важно:** В отличие от `dm_log_ctl`, изменение **вступает в силу немедленно** (без перезагрузки).

**Пример:**
```
# Включить RAM dump
AT+QSECCFG="dump_ctl",1
OK
```

---

## 4. ADB Authentication — Аутентификация ADB

### AT+QSECCFG="adb_auth" — Аутентификация ADB-соединения

ADB (Android Debug Bridge) используется для отладки модуля. При включённом Secure Debug для ADB требуется аутентификация.

#### Шаг 1 — Получить зашифрованный вызов (challenge)

```
AT+QSECCFG="adb_auth"

+QSECCFG: "adb_auth",<ciphertext>

OK
```

- `<ciphertext>` — строка длиной **344 байта** (Base64-кодированный зашифрованный вызов)

#### Шаг 2 — Расшифровать challenge и отправить plaintext

```
AT+QSECCFG="adb_auth",<plaintext>

OK
```

- `<plaintext>` — **16 байт** открытого текста, полученного расшифровкой `<ciphertext>` с помощью закрытого ключа

**Процесс аутентификации:**
```
TE → AT+QSECCFG="adb_auth"
Модуль → +QSECCFG: "adb_auth","<344-byte ciphertext>"

# TE расшифровывает ciphertext закрытым ключом → получает 16-byte plaintext

TE → AT+QSECCFG="adb_auth","<16-byte plaintext>"
Модуль → OK  (ADB авторизован)
```

---

## 5. Secure Boot — Защищённая загрузка

### AT+QSECCFG="secboot" — Запрос состояния Secure Boot

```
AT+QSECCFG="secboot"

+QSECCFG: "status",<secboot_status>
+QSECCFG: "serial_num",<serial_number>
+QSECCFG: "root_hash",<root_hash>

OK
```

| Параметр | Описание |
|----------|----------|
| `<secboot_status>` | 0 = Secure Boot выключен, 1 = Secure Boot включён |
| `<serial_number>` | Серийный номер модуля (hex-строка) |
| `<root_hash>` | Root hash публичного ключа (hex-строка), встроенный в eFuse |

**Пример:**
```
AT+QSECCFG="secboot"

+QSECCFG: "status",1
+QSECCFG: "serial_num",A1B2C3D4E5F60001
+QSECCFG: "root_hash",3A4B5C6D7E8F9A0B1C2D3E4F5A6B7C8D9E0F1A2B3C4D5E6F7A8B9C0D1E2F3A4B

OK
```

---

## Secure Boot — Детальное описание

### Принцип работы

Secure Boot использует **аппаратный механизм eFuse** для верификации загружаемого программного обеспечения:

```
Питание включено
      ↓
Boot ROM (неизменяемый, в кремнии)
      ↓
Читает root hash из eFuse
      ↓
Верифицирует подпись загрузчика (XBL/SBL)
      ↓
Загрузчик верифицирует HLOS (Linux kernel)
      ↓
Linux верифицирует остальные компоненты
      ↓
Система загружена
```

### Ключевые свойства

| Свойство | Значение |
|----------|----------|
| Тип хранилища ключей | Аппаратный eFuse (однократная запись) |
| Обратимость | **Необратима** — после включения отключить невозможно |
| Алгоритм | RSA-2048 + SHA-256 (цепочка доверия) |
| Уровни верификации | Boot ROM → XBL → SBL → HLOS → приложения |

**Предупреждение:** Включение Secure Boot является необратимой операцией. После записи eFuse модуль будет отказываться загружать любое ПО без действительной подписи Quectel.

### Последствия включения Secure Boot

- Невозможно установить стороннее или самостоятельно скомпилированное ПО
- Все обновления прошивки должны быть подписаны Quectel
- Доступ к ADB и другим отладочным интерфейсам требует авторизации через Secure Debug
- DM log недоступен без авторизации

---

## Полные примеры последовательностей

### Последовательность включения и настройки Secure Debug

```
# 1. Проверить текущее состояние
AT+QSECCFG="dbg_pwd"
+QSECCFG: "dbg_pwd",0,0
OK
# pwd_status=0 (пароль не установлен), dbg_status=0 (не авторизован)

# 2. Установить пароль
AT+QSECCFG="dbg_pwd",1,"","SecurePass1"
OK

# 3. Проверить статус после установки пароля
AT+QSECCFG="dbg_pwd"
+QSECCFG: "dbg_pwd",1,0
OK
# pwd_status=1 (пароль установлен), dbg_status=0 (не авторизован)

# 4. Авторизовать Secure Debug (разрешить доступ к DM log, dump, ADB)
AT+QSECCFG="dbg_pwd",2,"SecurePass1"
OK

# 5. Проверить: теперь dbg_status=1
AT+QSECCFG="dbg_pwd"
+QSECCFG: "dbg_pwd",1,1
OK

# 6. Включить DM log (требует перезагрузки)
AT+QSECCFG="dm_log_ctl",1
OK

# 7. Включить RAM dump (вступает в силу немедленно)
AT+QSECCFG="dump_ctl",1
OK

# 8. Перезагрузить для применения dm_log_ctl
AT+CFUN=1,1
OK
```

### Последовательность отзыва авторизации и удаления пароля

```
# 1. Деавторизовать Secure Debug
AT+QSECCFG="dbg_pwd",3,"SecurePass1"
OK

# 2. Удалить пароль
AT+QSECCFG="dbg_pwd",0,"SecurePass1"
OK

# 3. Проверить: pwd_status=0, dbg_status=0
AT+QSECCFG="dbg_pwd"
+QSECCFG: "dbg_pwd",0,0
OK
```

---

## Таблица сводки команд AT+QSECCFG

| Подкоманда | Операция | Синтаксис |
|-----------|----------|-----------|
| `"dbg_pwd"` | Запрос состояния | `AT+QSECCFG="dbg_pwd"` |
| `"dbg_pwd"` | Установить/сменить пароль | `AT+QSECCFG="dbg_pwd",1,<cpwd>,<npwd>` |
| `"dbg_pwd"` | Авторизовать debug | `AT+QSECCFG="dbg_pwd",2,<cpwd>` |
| `"dbg_pwd"` | Деавторизовать debug | `AT+QSECCFG="dbg_pwd",3,<cpwd>` |
| `"dbg_pwd"` | Удалить пароль | `AT+QSECCFG="dbg_pwd",0,<cpwd>` |
| `"dm_log_ctl"` | Запрос / включение DM log | `AT+QSECCFG="dm_log_ctl"[,<0\|1>]` |
| `"dump_ctl"` | Запрос / включение RAM dump | `AT+QSECCFG="dump_ctl"[,<0\|1>]` |
| `"adb_auth"` | Получить challenge | `AT+QSECCFG="adb_auth"` |
| `"adb_auth"` | Отправить plaintext | `AT+QSECCFG="adb_auth",<plaintext>` |
| `"secboot"` | Запрос состояния Secure Boot | `AT+QSECCFG="secboot"` |

---

## Связанные документы

- [[secure-dfota]] — RSA-верификация delta-пакетов прошивки
- [[dfota-upgrade-guide]] — Процесс DFOTA, AT+QFOTADL
- Quectel_EC2x&EG2x&EG9x&EM05_Series_AT_Commands_Manual — полный справочник AT-команд
