# API — Курсы

## API — Курсы

Базовый префикс: /api/v1/courses. Все эндпоинты требуют сессии + owner-check.

### 1. Список курсов

#### GET /api/v1/courses?limit&offset&sort

// 200 { "items": [ { "id": "uuid", "name": "Математика", "description": "...", "materials_count": 3, "tests_count": 5, "updated_at": "..." } ], "total": 3, "limit": 20, "offset": 0 } // sort: -created_at, name, -updated_at (whitelist)

### 2. Создание курса

#### POST /api/v1/courses

// Request { "name": "Математика", "description": "..."? } // name: обязателен, trim, 1–200 символов // 201 { "course": { "id": "uuid", "name": "...", "description": "...", "created_at": "..." } } // Errors: 400 VALIDATION_ERROR (пустое имя, >200)

### 3. Детали курса

#### GET /api/v1/courses/:id

// 200 { "course": {...}, "materials": [...], "tests": [...] } // materials_count, tests_count, attempts_count — для диалога удаления // Errors: 404 NOT_FOUND (чужой/удалённый — не различаем)

### 4. Обновление курса

#### PUT /api/v1/courses/:id

// Request { "name": "..."?, "description": "..."? } // 200 { "course": {...} } // Errors: 400 VALIDATION_ERROR; 404

### 5. Удаление курса

#### DELETE /api/v1/courses/:id

// 204 No Content // Каскадный soft-delete: materials → tests → attempts → answers → feedback // UI заранее получает счётчики через GET /courses/:id // Errors: 404

**Последствия для пользователя:** все материалы, тесты и результаты в курсе удаляются безвозвратно (через 30 дней физически). UI показывает диалог с числами: «Будут удалены: N материалов, M тестов, K результатов».

### 6. Бизнес-правила

Курс принадлежит одному пользователю; владелец = session.user_id.

Имя курса: trim, 1–200, без чистого HTML (экранируется на выводе).

Описание: опционально, ≤2000.

Лимиты (OPEN): материалов ≤20, тестов ≤50 на курс.

Два курса с одинаковым названием — допустимы.

Удаление — только с подтверждением; каскад необратим.

### 7. Тест-кейсы

TC-CRS-01..06 (позитивные), TC-N-CRS-01..04, TC-N-MAT-05, TC-B-08 — см. ../10-testing/test-cases.md и ../02-system-analysis/acceptance-criteria.md.
