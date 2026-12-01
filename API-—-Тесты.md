# API — Тесты

## API — Тесты

Префикс: /api/v1/tests, /api/v1/materials/:id/tests, /api/v1/courses/:id/tests. Owner-check через material→course→user.

### 1. Список тестов курса

#### GET /api/v1/courses/:id/tests

// 200 { "items": [ { "id": "uuid", "title": "Тест по материалу lecture.pdf", // "questions_count": 10, "material_file_name": "lecture.pdf", // "created_at": "...", "attempts_count": 3, // "best_score_percent": 85.0 } ], "total": N, "limit": 20, "offset": 0 }

### 2. Создание теста (AI-генерация)

#### POST /api/v1/materials/:id/tests

// Request { "questions_count": 10 } // int, 1–20 // 202 { "job": { "id": "uuid", "status": "queued" } } // MVP: polling GET /courses/:id/tests — тест появляется по готовности // Errors: 403; 404; 409 MATERIAL_NOT_READY; // 422 TEXT_TOO_SHORT / INVALID_QUESTIONS_COUNT; // 429 GENERATION_QUOTA_EXCEEDED; 503 AI_PROVIDER_UNAVAILABLE

**Preconditions:** material.status=‘ready’, text_length ≥ MIN(100), квота не превышена, material/course не deleted.

### 3. Детали теста

#### GET /api/v1/tests/:id

// 200 { "test": { "id", "title", "questions_count", "material": {...}, // "attempts_summary": { "total": N, "best_score": X, "last_score": Y } } } // Без вопросов и без correct_index — только метаданные // Errors: 404

### 4. Удаление теста

#### DELETE /api/v1/tests/:id

// 204 No Content // Каскадный soft-delete: attempts → answers → feedback // UI показывает последствия через attempts_count // Errors: 404

### 5. Оценка AI-теста (фидбек)

#### POST /api/v1/tests/:id/feedback

// Request { "rating": 4, "comment": "..."? } // rating: int 1–5; comment: ≤500, plain text // 201/200 { "feedback": { "id", "test_id", "rating", "comment", "created_at" } } // UNIQUE(test_id,user_id) — повторная оценка = upsert (обновление) // Errors: 400 VALIDATION; 404; 409 если нет completed attempt

### 6. История попыток по тесту

#### GET /api/v1/tests/:id/attempts

// 200 { "items": [ { "attempt_id": "uuid", "status": "completed", // "score_percent": 83.3, "started_at": "...", "completed_at": "..." } ], // "total": N, "limit": 20, "offset": 0 } // Только свои попытки

### 7. Жизненный цикл теста

(отсутствует) ──enqueue──► job queued ──► job running ──► test(active) │ │ └──► job failed (теста нет) active ──► deleted (soft, каскад attempts)

Тест иммутабелен после создания — править вопросы нельзя, только удалить и создать заново.

Попыток на тест — неограниченное число.

### 8. Бизнес-правила

Генерация только по материалу ready с text_length ≥ 100.

questions_count 1–20; фактическое может быть меньше (partial).

Квоты: 10/час, 30/день на пользователя (OPEN OQ-20).

Правильные ответы (correct_index) не отдаются до завершения попытки.

Фидбек — только после completed attempt.

### 9. Тест-кейсы

TC-TST-01..13 (позитивные), TC-N-TST-01..17, TC-B-01, TC-B-03, TC-B-04, TC-B-09 — см. ../10-testing/test-cases.md.
