# API — Результаты

## API — Результаты

Результат доступен только владельцу и только после completed.

### 1. Результат попытки

#### GET /api/v1/attempts/:id/result

// 200 { "attempt": { "id", "status": "completed", "score_percent": 83.3, // "correct_answers_count": 5, "questions_count": 6, // "started_at": "...", "completed_at": "..." }, // "test": { "id", "title", "material_file_name" }, // "course": { "id", "name" }, // "questions": [ { "id": "uuid", "position": 1, "text": "...", // "options": ["...","...","...","..."], // "correct_index": 2, // ТОЛЬКО ЗДЕСЬ, после completed // "user_answer": 2 | null, // null = пропущен // "is_correct": true | false } ] } // Errors: 404 (чужой/удалённый); 409 ATTEMPT_NOT_COMPLETED

### 2. Правила доступа к результату

**Только owner:** attempt.user_id == session.user_id → иначе 404.

**Только completed:** status=‘completed’ → иначе 409 ATTEMPT_NOT_COMPLETED.

**correct_index раскрывается только здесь** — в GET /attempts/:id (прохождение) его нет.

**Пропущенные вопросы:** user_answer: null, is_correct: false.

### 3. История результатов

#### GET /api/v1/tests/:id/attempts (см. api-tests.md §6)

// Список попыток пользователя по тесту: score, status, dates

#### GET /api/v1/progress (см. api-progress.md)

// Расширенная статистика + последние попытки (пагинация)

### 4. Формат ответа результата

| Поле | Тип | Описание |
| --- | --- | --- |
| attempt.score_percent | NUMERIC(5,1) | Процент правильных, 1 знак после запятой |
| attempt.correct_answers_count | INTEGER | Число верных ответов |
| questions[].correct_index | INTEGER | Индекс правильного варианта (0-based) |
| questions[].user_answer | INTEGER \| null | Ответ пользователя (null = пропуск) |
| questions[].is_correct | BOOLEAN | user_answer == correct_index |

### 5. Бизнес-правила

Результат иммутабелен после completed — score и разбор не меняются.

Повторное прохождение → новая попытка → новый результат; старые сохраняются.

Удалённый тест/попытка → результат недоступен (404).

Фидбек на тест — отдельный эндпоинт POST /tests/:id/feedback после просмотра результата.

### 6. Тест-кейсы

TC-TST-05, TC-TST-11, TC-N-TST-12, TC-N-TST-07 — см. ../10-testing/test-cases.md.
