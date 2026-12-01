# API — Материалы

## API — Материалы

Префикс: /api/v1/materials и /api/v1/courses/:id/materials. Owner-check через course→user.

### 1. Список материалов курса

#### GET /api/v1/courses/:id/materials

// 200 { "items": [ { "id": "uuid", "file_name": "lecture.pdf", // "mime_type": "application/pdf", "file_size": 1024000, // "status": "ready", "text_length": 15420, // "error_code": null, "processing_time_ms": 3200, // "created_at": "..." } ], "total": N, "limit": 20, "offset": 0 }

### 2. Загрузка материала

#### POST /api/v1/courses/:id/materials

// multipart/form-data, field "file" // 202 Accepted { "material": { "id": "uuid", "file_name": "...", // "status": "uploading", "mime_type": "...", "file_size": N } } // Errors: 400 VALIDATION; 403; 404 (курс чужой/удалён); 409 COURSE_LIMIT; // 413 FILE_TOO_LARGE (>10МБ); 415 UNSUPPORTED_FILE_TYPE; 429

**Валидация файла:** size ≤10МБ → extension (.pdf/.docx/.txt) → MIME → magic bytes. Порядок: size → extension → mime → magic.

### 3. Детали материала

#### GET /api/v1/materials/:id

// 200 { "material": { "id", "file_name", "status", "mime_type", "file_size", // "text_length", "error_code", "processing_time_ms", "created_at" } } // extracted_text НЕ отдаётся в MVP UI // Errors: 404

### 4. Файл материала

#### GET /api/v1/materials/:id/file

// 200 + stream файла // Content-Type: из БД (mime_type) // Content-Disposition: inline (preview) | attachment (?download=1) // X-Content-Type-Options: nosniff // Errors: 404 (чужой/удалённый — не различаем)

### 5. Удаление материала

#### DELETE /api/v1/materials/:id

// 204 No Content // Каскадный soft-delete: tests → attempts → answers → feedback // UI показывает последствия через счётчики в деталях курса // Errors: 404

### 6. Повторная обработка

#### POST /api/v1/materials/:id/reprocess

// 202 { "material": { "status": "processing", ... } } // Разрешено из error (transient) или ready (принудительно) // Тесты по материалу остаются (созданы по старому тексту) — OPEN вопрос // Errors: 404; 409 если status='uploading'|'processing'

### 7. Жизненный цикл статуса

uploading → processing → ready | error → deleted

Клиент polling GET /materials/:id каждые 2–3 сек до терминального статуса.

### 8. Бизнес-правила

Лимиты: файл ≤10МБ, типы .pdf/.docx/.txt, ≤20 материалов на курс, ≤20 uploads/час/user.

storage_key = UUID — неугадываемый; оригинальное имя только в file_name.

extracted_text хранится в БД (≤50k), не отдаётся клиенту.

Удаление материала удаляет все тесты и попытки по нему.

### 9. Тест-кейсы

TC-MAT-01..08 (позитивные), TC-N-MAT-01..12, TC-B-02, TC-B-10 — см. ../10-testing/test-cases.md.
