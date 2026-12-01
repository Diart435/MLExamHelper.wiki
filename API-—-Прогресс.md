# API — Прогресс

## API — Прогресс и дашборд

### 1. Дашборд

#### GET /api/v1/dashboard

// 200 { "user": { "first_name": "...", "role": "student" }, "stats": { "courses_count": 3, "materials_count": 8, "completed_tests_count": 5, "avg_score_percent": 72.5 }, "recent_courses": [ { "id": "...", "name": "...", "updated_at": "..." } ], // ≤6 "recent_attempts": [ { "attempt_id": "...", "test_title": "...", "course_name": "...", "score_percent": 80.0, "completed_at": "..." } ] } // ≤5

**Правила:** - Счётчики — только активные (deleted_at IS NULL), только completed attempts. - avg_score_percent — AVG по completed attempts пользователя; null/0 при отсутствии. - recent_courses — последние обновлённые ≤6. - recent_attempts — последние completed ≤5; abandoned не отображаются.

### 2. Прогресс

#### GET /api/v1/progress?limit&offset

// 200 { "stats": { courses_count, materials_count, completed_tests_count, // avg_score_percent, total_attempts, best_score_percent }, // "attempts": { "items": [...], "total": N, "limit": 20, "offset": 0 } } // attempts.items: { attempt_id, test_title, course_name, score_percent, // status, started_at, completed_at }

**Отличие от dashboard:** расширенная статистика + пагинированная история всех попыток.

### 3. Источники данных

| Метрика | Источник | Правило |
| --- | --- | --- |
| courses_count | courses WHERE user_id=? AND deleted_at IS NULL | COUNT |
| materials_count | materials JOIN courses WHERE user_id=? | COUNT |
| completed_tests_count | test_attempts WHERE user_id=? AND status='completed' | COUNT DISTINCT test_id? Нет — COUNT attempts |
| avg_score_percent | AVG(score_percent) по completed | Только completed, is_test=false |
| recent_attempts | test_attempts WHERE user_id=? AND status='completed' ORDER BY completed_at DESC LIMIT 5 | — |

### 4. Бизнес-правила

Прогресс пересчитывается при каждом запросе (не кэшируется) — данные всегда актуальны.

Удалённые курсы/тесты исключаются автоматически (deleted_at IS NULL).

Abandoned-попытки не влияют на средний результат и «последние».

is_test=true пользователи исключены из метрик (внутренние тесты).

### 5. Тест-кейсы

TC-PRG-01..06 — см. ../02-system-analysis/acceptance-criteria.md и ../10-testing/test-cases.md.
