## Sequence Diagrams

Файлы диаграмм: ../diagrams/sequence/all.drawio (4 диаграммы в одном файле).

## 1. Вход (login)

Client → API: POST /auth/login {email, password} API → DB: SELECT user WHERE lower(email)=lower(?) API → API: verify password_hash (bcrypt/argon2) API → DB: INSERT session (token_hash, expires_at) API → Client: 200 {user} + Set-Cookie: session=<token> Client → Client: redirect /dashboard

**Альтернативы:** невалидные данные → 401; email занят при register → 409; rate-limit → 429.

## 2. Загрузка материала

Client → API: POST /courses/:id/materials (multipart) API → API: auth + owner-check курса + лимиты API → API: валидация файла (size/ext/mime/magic) API → Storage: PUT materials/{uuid}.{ext} API → DB: INSERT materials(status='uploading') API → DB: UPDATE status='processing' API → Queue: enqueue extract_text(material_id) API → Client: 202 {material} Worker → Queue: dequeue Worker → Storage: GET {storage_key} Worker → Worker: extract → normalize → checks Worker → DB: UPDATE status='ready'|'error', extracted_text, ... Worker → Analytics: material_processing_completed Client → API: polling GET /materials/:id → видит статус

## 3. Генерация теста

Client → API: POST /materials/:id/tests {questions_count: N} API → API: auth + owner-check + material.status=='ready' + квота API → Queue: enqueue generate_test(material_id, N) API → Client: 202 {job} Worker → Queue: dequeue Worker → DB: SELECT material (re-check status, deleted_at) Worker → Worker: context = extracted_text[:50000] Worker → AI: chat(completion, system+user prompt) AI → Worker: response JSON Worker → Worker: parse → repair×1 → validate questions Worker → DB: TX INSERT test + questions[] Worker → Analytics: test_generation_success Client → API: polling GET /courses/:id/tests → тест появляется

## 4. Прохождение теста

Client → API: POST /tests/:id/attempts API → DB: check existing in_progress → return or INSERT API → Client: 200 {attempt} Client → API: GET /attempts/:id API → DB: SELECT questions (без correct_index) + answers API → Client: 200 {attempt, questions[], answers{}} Client → API: PUT /attempts/:id/answers/:qid {selected_index} API → DB: upsert attempt_answers API → Client: 200 {answer} Client → API: POST /attempts/:id/complete API → DB: TX SELECT FOR UPDATE → validate → score → UPDATE completed API → Client: 200 {attempt+score} Client → API: GET /attempts/:id/result API → DB: SELECT questions WITH correct_index + answers API → Client: 200 {result с разбором}

## 5. Каскадное удаление

Client → API: DELETE /courses/:id API → DB: TX UPDATE deleted_at на courses, materials, tests, attempts, feedback API → Queue: enqueue cleanup файлов (отложенно) API → Client: 204

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1353, обновлена 2026-11-23T16:07:00.307Z
