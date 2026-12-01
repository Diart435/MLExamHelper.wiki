## API — Коды HTTP и ошибки

## 1. Коды успеха

| Код | Когда | Примеры |
| --- | --- | --- |
| 200 OK | GET, PUT, POST с телом | login, profile, attempts, complete |
| 201 Created | POST создание | register, feedback |
| 202 Accepted | Асинхронная операция | upload material, generate test, reprocess |
| 204 No Content | DELETE, logout | delete course/material/test, logout |

## 2. Коды ошибок клиента (4xx)

| Код | Когда | Примеры code |
| --- | --- | --- |
| 400 | Невалидный ввод | VALIDATION_ERROR, INVALID_EMAIL, PASSWORD_TOO_SHORT, PASSWORD_MISMATCH, INDEX_OUT_OF_RANGE |
| 401 | Нет/невалидная сессия | UNAUTHENTICATED, INVALID_CREDENTIALS |
| 403 | Нет прав (теоретически; в MVP — 404) | FORBIDDEN |
| 404 | Не найдено / soft-deleted / чужой | NOT_FOUND |
| 409 | Конфликт состояния | EMAIL_TAKEN, MATERIAL_NOT_READY, TEST_ALREADY_COMPLETED, COURSE_LIMIT, ALREADY_COMPLETED |
| 413 | Файл слишком большой | FILE_TOO_LARGE |
| 415 | Неподдерживаемый тип файла | UNSUPPORTED_FILE_TYPE |
| 422 | Семантически невалидно | TEXT_TOO_SHORT, INVALID_QUESTIONS_COUNT, ATTEMPT_NOT_COMPLETED |
| 429 | Rate limit / квота | RATE_LIMITED, GENERATION_QUOTA_EXCEEDED |

## 3. Коды ошибок сервера (5xx)

| Код | Когда | Примеры code |
| --- | --- | --- |
| 500 | Внутренняя ошибка | INTERNAL_ERROR |
| 503 | Внешний сервис недоступен | AI_PROVIDER_UNAVAILABLE, STORAGE_UNAVAILABLE, DB_UNAVAILABLE |

## 4. Формат ошибки

{ "error": { "code": "MATERIAL_NOT_READY", "message": "Тест можно создать только по обработанному материалу", "details": { "material_status": "processing" }, "request_id": "req_01J..." } }

| Поле | Обязательность | Описание |
| --- | --- | --- |
| code | + | Машиночитаемый код для клиентской логики |
| message | + | Человекочитаемое сообщение на русском |
| details | — | Дополнительный контекст (status, лимиты) |
| request_id | + | Для трассировки в логах |

## 5. Специфические ошибки по доменам

### Auth

| code | HTTP | Условие |
| --- | --- | --- |
| INVALID_CREDENTIALS | 401 | Неверный email/пароль (без деталей) |
| UNAUTHENTICATED | 401 | Нет cookie/невалидная сессия |
| EMAIL_TAKEN | 409 | Email занят при register/profile update |
| PASSWORD_TOO_SHORT | 400 | <8 символов |
| PASSWORD_MISMATCH | 400 | password ≠ password_confirm |
| INVALID_CURRENT_PASSWORD | 400 | Текущий пароль неверен при смене |

### Materials

| code | HTTP | Условие |
| --- | --- | --- |
| FILE_TOO_LARGE | 413 | >10МБ |
| UNSUPPORTED_FILE_TYPE | 415 | Не .pdf/.docx/.txt или magic bytes mismatch |
| COURSE_LIMIT | 409 | >20 материалов в курсе |
| VALIDATION_ERROR | 400 | Пустое имя файла, path traversal |

### Tests/Attempts

| code | HTTP | Условие |
| --- | --- | --- |
| MATERIAL_NOT_READY | 409 | status ≠ ready |
| TEXT_TOO_SHORT | 422 | text_length < 100 |
| INVALID_QUESTIONS_COUNT | 422 | N вне 1–20 или не int |
| GENERATION_QUOTA_EXCEEDED | 429 | Превышена квота генераций |
| AI_PROVIDER_UNAVAILABLE | 503 | AI-провайдер недоступен |
| AI_INVALID_RESPONSE | 500/422 | AI вернул невалидный ответ (internal) |
| TEST_ALREADY_COMPLETED | 409 | Попытка уже completed |
| ATTEMPT_NOT_COMPLETED | 409 | Результат до завершения |
| INDEX_OUT_OF_RANGE | 400 | selected_index вне options |
| ALREADY_COMPLETED | 409 | Повторный complete (идемпотентно — вернуть результат) |

## 6. Принципы

**404 vs 403:** для чужих ресурсов — всегда 404 (не палим существование ID).

**409 vs 422:** 409 — конфликт с текущим состоянием ресурса; 422 — семантически невалидный запрос.

**429:** всегда с Retry-After header.

**5xx:** не раскрывают внутренние детали; request_id для корреляции с логами.

**Все ошибки** — в едином формате {error:{...}}.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1364, обновлена 2026-11-23T16:10:38.893Z
