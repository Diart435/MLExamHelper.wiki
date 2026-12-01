# API — Попытки прохождения

## API — Попытки прохождения (Attempts)

Префикс: /api/v1/attempts, /api/v1/tests/:id/attempts. Owner-check через attempt→test→material→course→user.

### 1. Начать/продолжить попытку

#### POST /api/v1/tests/:id/attempts

// 200/201 { "attempt": { "id": "uuid", "status": "in_progress", // "started_at": "...", "questions_count": N } } // Если in_progress существует → возвращает её (продолжение), не создаёт вторую // Errors: 404 (тест чужой/удалён); 429 (rate-limit)

### 2. Состояние попытки (для прохождения)

#### GET /api/v1/attempts/:id

// 200 { "attempt": { "id", "status", "questions_count", "answered_count" }, // "questions": [ { "id": "uuid", "position": 1, "text": "...", // "options": ["...","...","...","..."] } ], // "answers": { "question_uuid": selected_index } } // ВАЖНО: correct_index ОТСУТСТВУЕТ; options перемешаны seed=attempt_id // Errors: 404; 409 ATTEMPT_ALREADY_COMPLETED (для прохождения — /result)

### 3. Сохранить ответ

#### PUT /api/v1/attempts/:id/answers/:question_id

// Request { "selected_index": 2 } // 200 { "answer": { "question_id": "uuid", "selected_index": 2, "answered_at": "..." } } // Upsert по (attempt_id, question_id) — повторная отправка перезаписывает // Errors: 400 INDEX_OUT_OF_RANGE; 404 (question не из этого теста/попытки); // 409 TEST_ALREADY_COMPLETED

### 4. Завершить попытку

#### POST /api/v1/attempts/:id/complete

// 200 { "attempt": { "id", "status": "completed", "score_percent": 83.3, // "correct_answers_count": 5, "questions_count": 6, "completed_at": "..." } } // Идемпотентно: повторный вызов → тот же результат // Транзакция: SELECT FOR UPDATE → validate answers → score → UPDATE completed // Правило: можно завершить с ≥1 ответа (OQ-NEW-1); пропуски = неверно // Errors: 409 ALREADY_COMPLETED (вернуть тот же результат)

**Scoring:** score_percent = round(correct/total * 100, 1) где correct = count(selected_index == correct_index).

### 5. Правила попытки

Одна активная in_progress на (test, user) — partial unique index.

in_progress старше 24ч → abandoned (cron каждые 15 мин) → можно начать новую.

Ответы можно менять до complete; после — read-only (409).

Пропуск вопросов при завершении — допустимо (OQ-NEW-1 OPEN; рекомендация: разрешить, пропуск=неверно).

Попытки неограниченны; каждая сдача = новая попытка.

### 6. Тест-кейсы

TC-TST-04..12 (прохождение), TC-N-TST-07..15, TC-N-TST-13, TC-B-07, TC-B-09 — см. ../10-testing/test-cases.md.
