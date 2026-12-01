# API — Форматы запросов и ответов

## API — Форматы запросов и ответов

### 1. Запросы

#### JSON body

Content-Type: application/json; charset=utf-8

Все POST/PUT с телом — JSON, кроме upload (multipart).

Поля — camelCase в JSON? **Нет — snake_case** для консистентности с БД и простоты маппинга.

#### Multipart (upload)

POST /api/v1/courses/:id/materials Content-Type: multipart/form-data; boundary=... file: <binary>

Единственное поле file.

Серверная валидация: size, extension, MIME, magic bytes.

#### Path parameters

:id — UUID строка.

Пример: /api/v1/courses/550e8400-e29b-41d4-a716-446655440000

#### Query parameters

Пагинация: ?limit=20&offset=0

Сортировка: ?sort=-created_at (- = desc)

Фильтры: ?status=ready (whitelist на сервере)

### 2. Ответы

#### Успешные

**200 OK** — GET, PUT, POST с телом результата.

**201 Created** — POST register, feedback (создание ресурса).

**202 Accepted** — POST upload material, POST generate test (асинхронная обработка).

**204 No Content** — DELETE, logout (без тела).

#### Тело ответа

// Успех — ресурс напрямую или конверт { "course": { "id": "uuid", "name": "...", ... } } { "items": [...], "total": N, "limit": L, "offset": O } { "user": {...}, "stats": {...}, "recent_courses": [...], "recent_attempts": [...] }

#### Ошибки

{ "error": { "code": "MATERIAL_NOT_READY", "message": "Тест можно создать только по обработанному материалу", "details": { "material_status": "processing" }, "request_id": "req_01J..." } }

### 3. Типы данных в JSON

| Тип | Формат | Пример |
| --- | --- | --- |
| UUID | string | "550e8400-e29b-41d4-a716-446655440000" |
| DateTime | ISO-8601 UTC | "2026-11-23T12:34:56.789Z" |
| Boolean | true/false | true |
| Integer | number | 42 |
| Decimal | number | 83.3 (score_percent) |
| Enum (status) | string | "ready", "in_progress" |
| JSONB (options) | array | ["вариант1","вариант2","вариант3","вариант4"] |
| null | null | "error_code": null, "user_answer": null |

### 4. Соглашения по именованию

| Уровень | Стиль | Пример |
| --- | --- | --- |
| URL path | kebab-case | /api/v1/auth/login |
| JSON поля | snake_case | first_name, questions_count, score_percent |
| Query params | snake_case | ?sort=-created_at |
| Error codes | UPPER_SNAKE | MATERIAL_NOT_READY, EMAIL_TAKEN |
| Event names | snake_case | test_generation_success |

### 5. Версионирование

Base path /api/v1 — текущая версия.

Ломающие изменения (удаление полей, смена типов) → /api/v2.

Обратно-совместимые изменения (новые поля, новые эндпоинты) — в той же версии.

Deprecation: старый эндпоинт → Deprecation header + Sunset + документация миграции.
