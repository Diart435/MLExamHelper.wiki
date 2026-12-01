## API — общие правила

Детали: formats.md, http-errors.md, pagination.md, openapi.md.

## 1. Базовые параметры

**Base URL:** [https://api.example.com/api/v1](https://api.example.com/api/v1)

**Протокол:** HTTPS only; JSON (application/json; charset=utf-8); multipart для upload.

**Версионирование:** /v1 в пути; ломающие изменения → /v2.

**Формат дат:** ISO-8601 UTC (2026-11-23T12:34:56.789Z). Клиент форматирует локально.

**ID:** UUID строками.

**Язык:** сообщения об ошибках — на русском.

## 2. Аутентификация

Cookie-сессия: session=<token>; HttpOnly; Secure; SameSite=Lax; Path=/.

Токен в БД — SHA-256 хеш; сырой токен только в cookie.

**Каждый** запрос к защищённому ресурсу: session valid → user_id → owner-check.

401 — нет/невалидная сессия; 403/404 — чужой ресурс; клиент на 401 → редирект на /login.

## 3. Идемпотентность и гонки

PUT ответов, POST complete — идемпотентны (upsert / unique + return existing).

Idempotency-Key header — для POST /attempts и POST /tests/generate (опционально).

Все write-операции возвращают актуальный ресурс или 2xx с телом.

## 4. Rate limiting

| Группа | Лимит |
| --- | --- |
| /auth/login, /auth/register | 10/мин/IP + 5/мин/email |
| upload | 20/час/user |
| generate test | 10/час/user, 30/день/user |
| answers save | 120/мин/user |
| Прочие | 300/мин/user |

Заголовки: X-RateLimit-Remaining, Retry-After при 429.

## 5. Безопасность API

Валидация всех входных данных на сервере.

ORM/параметризованные запросы — защита от SQLi.

Экранирование вывода — защита от XSS.

correct_index **не включается** в ответы прохождения (только в /result после completed).

Лимит размера тела запроса; лимит полей текста.

Заголовки: X-Content-Type-Options: nosniff, X-Frame-Options: DENY, CSP.

request_id в каждом ответе и логе.

## 6. Сводка эндпоинтов

См. ../05-api/endpoints.md §8 — полная таблица 22 эндпоинтов.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1354, обновлена 2026-11-23T16:07:57.341Z
