## Взаимодействие Frontend / Backend / Database

## 1. Общая схема

Browser (SPA) │ HTTPS + cookie session ▼ API Server (REST /api/v1) │ auth middleware → session → user_id │ owner-check → resource.owner_id == user_id │ ├──► PostgreSQL (SQL, транзакции) ├──► Queue → Worker → (AI, Storage) └──► File Storage (через API, не напрямую)

## 2. Паттерны взаимодействия

### 2.1. Синхронные запросы (CRUD)

**Запрос:** клиент → GET/POST/PUT/DELETE → API → валидация → сервис → БД → ответ.

**Валидация:** дважды — клиентская (UX) + серверная (безопасность). Сервер — источник истины.

**Транзакции:** write-операции с несколькими таблицами (create test, complete attempt, cascade delete) — в одной TX.

**Ответы:** JSON с конвертом ошибки {error:{code,message,details,request_id}}; успех — ресурс напрямую.

### 2.2. Асинхронные операции (файлы, AI)

Клиент → POST /materials (upload) → 202 + material(status=uploading) Клиент → polling GET /materials/:id каждые 2–3 сек Worker → extract → status=ready|error Клиент видит смену статуса Клиент → POST /materials/:id/tests → 202 + job queued Worker → generate → INSERT test+questions Клиент → polling GET /courses/:id/tests → тест появляется

**Принцип:** тяжёлые операции никогда не блокируют HTTP-запрос. Ответ 202 Accepted + polling или webhook (MVP — polling).

### 2.3. Файловый доступ

**Upload:** multipart через API (≤10МБ) → сервер валидирует → storage → БД.

**Download/preview:** GET /materials/:id/file → API проверяет owner → stream из storage с Content-Type из БД + Content-Disposition.

**Никогда** не отдаём прямой публичный URL из storage.

## 3. Frontend ↔ Backend контракт

| Аспект | Реализация |
| --- | --- |
| Авторизация | Cookie session=<token> HttpOnly+Secure+SameSite=Lax |
| CSRF | SameSite=Lax + (при необходимости) CSRF-token для POST/PUT/DELETE |
| CORS | Только свой домен; credentials: include |
| Идемпотентность | Idempotency-Key header опционально; unique constraints на сервере |
| Polling | Интервал 2–3 сек для статусов material/job; exponential backoff при ошибках |
| Ошибки | Единый формат {error:{code,message,request_id}}; клиент показывает message + retry |

## 4. Backend ↔ Database

| Паттерн | Применение |
| --- | --- |
| ORM/Query builder | Все запросы; параметризованные — защита от SQLi |
| Soft delete | WHERE deleted_at IS NULL везде; каскад в TX |
| Partial indexes | Оптимизация под фильтры deleted_at IS NULL, status, user_id |
| Transactions | Multi-table writes: test creation, attempt completion, cascade delete |
| FOR UPDATE | Защита от гонок при complete attempt |
| Connection pool | PgBouncer или встроенный pool; лимит соединений |

## 5. Backend ↔ Queue ↔ Worker

| Job | Триггер | Данные | Результат |
| --- | --- | --- | --- |
| extract_text | POST /materials | material_id | status ready/error + extracted_text |
| generate_test | POST /materials/:id/tests | material_id, questions_count | test+questions или failed |
| cleanup_deleted | cron daily | — | purge soft-deleted >30d |
| mark_abandoned_attempts | cron 15min | — | in_progress >24h → abandoned |

**Queue:** BullMQ (Redis) или DB-backed jobs (таблица jobs) для MVP.

**Retry:** exponential backoff, max 3; permanent errors — без retry.

**Idempotency:** job по material_id — повторный запуск безопасен (перезапись статуса).

## 6. Backend ↔ AI Provider

Только worker вызывает AI (не API server напрямую).

API-ключ — в env, никогда в коде/логах/ответах.

Timeout 60s, retry ×3 backoff; circuit breaker при повторных сбоях (post-MVP).

Ответ — строго JSON, валидация схемы перед сохранением.

## 7. Backend ↔ Analytics

Клиент → PostHog/Plausible SDK напрямую (batch, retry).

Сервер → backend events (material_processing_completed, test_generation_*) через API аналитики или shared endpoint.

Без PII: user_id UUID, без email/ФИО/контента.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1349, обновлена 2026-11-23T16:05:58.726Z
