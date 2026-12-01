## Описание API — AI Exam Assistant

## **1. Общие сведения и регламент взаимодействия**

| **Па**раметр | Значение |
| --- | --- |
| Базовый URL | http://{IP-адрес}:8000/api/ (в Docker — через nginx:https://{host}/api/) |
| Формат данных | application/json, кроме загрузки файла — multipart/form-data |
| Формат дат | ISO-8601, например 2026-10-04T11:00:00.123456Z (OffsetDateTime / Instant) |
| Аутентификация | Authorization: Bearer <accessToken> |
| Access-токен | JWT (HMAC-SHA; конкретный алгоритм HS256/384/512 выбирает jjwt по длине секрета), TTL 60 минут (app.jwt.access-ttl-minutes) |
| Refresh-токен | cookie refresh_token, HttpOnly, Secure, Path=/api/auth, SameSite=Strict, TTL 7 дней (app.jwt.refresh-ttl-days) |
| Публичные методы | POST /api/auth/register, /login, /refresh, /logout, /vk/callback; /actuator/health/**, /swagger-ui/**, /v3/api-docs/** |
| Swagger UI | /swagger-ui.html |
| OpenAPI JSON | /v3/api-docs |
| CORS | origin из app.cors.allowed-origins (через запятую), allowCredentials=true |

### 1.1 **Единый формат ошибок (ApiError)**

Все исключения обрабатываются единым обработчиком GlobalExceptionHandler. При возникновении ошибки клиент получает ответ следующей структуры:JSON{"timestamp": "2026-10-04T11:00:00.123456Z","status": 400,"error": "Bad Request","message": "Email already exists","path": "/api/auth/register"}

**Коды ответов ошибок:**

400 Bad Request — ошибка валидации входных данных (IllegalArgumentException).

401 Unauthorized — невалидный JWT, неверный логин/пароль или просроченный refreshToken.

403 Forbidden — попытка доступа к чужому курсу, материалу или попытке.

404 Not Found — запрашиваемый ресурс не найден.

409 Conflict — конфликт состояния системы (IllegalStateException, например, попытка зарегистрировать существующий email).

500 Internal Server Error — необработанная внутренняя ошибка сервера.

## **2. Модули API**

### **2.1. Модуль авторизации****(/api/auth) — пакет auth/**

#### 2.1.1. Регистрация

POST /api/auth/register → **201 Created**

Запрос RegisterRequest:

| Поле | Обязательное | Ограничения |
| --- | --- | --- |
| email | да | формат email |
| password | да | 8–20 символов |
| firstName | да | до 100 символов |
| lastName | да | до 100 символов |

{ "email": "student@example.com", "password": "StrongPassword123", "firstName": "Иван", "lastName": "Иванов" }

Ответ AuthResponse:

{ "userId": "a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11", "email": "student@example.com", "firstName": "Иван", "lastName": "Иванов", "accessToken": "eyJhbGciOiJIUzI1Ni..." }

Дополнительно выставляется Set-Cookie: refresh_token=.... В теле refresh-токен не возвращается.

Ошибки: 400, 409 (email уже зарегистрирован).

#### 2.1.2. Вход

POST /api/auth/login → **200 OK**, AuthResponse + новая refresh-cookie.

{ "email": "student@example.com", "password": "StrongPassword123" }

Перед выдачей нового токена все активные refresh-токены пользователя отзываются.

Ошибки: 400, 401 (This email doesn't exist / Password is incorrect).

#### 2.1.3. Обновление access-токена

POST /api/auth/refresh → **200 OK**

Тело отсутствует, refresh-токен берётся из cookie refresh_token. Токен **ротируется**: старый помечается отозванным, в ответе приходит новая cookie.

{ "accessToken": "eyJhbGciOiJIUzI1Ni..." }

Ошибки: 401 — Refresh token is null, Token not found, Token revoked, Token expired.

#### 2.1.4. Выход

POST /api/auth/logout → **204 No Content**

Тело отсутствует, используется cookie refresh_token; токен помечается отозванным. Ошибки: 401 (cookie отсутствует или токен не найден).

#### 2.1.5. Вход через VK ID

POST /api/auth/vk/callback → **200 OK**

Запрос VkCallbackRequest:

{ "code": "vk_oauth_code", "codeVerifier": "pkce_code_verifier", "state": "state_value", "deviceId": "device_id" }

Ответ:

{ "accessToken": "eyJhbGciOiJIUzI1Ni...", "email": "user@example.com", "firstName": "Иван", "lastName": "Иванов" }

Логика: backend обменивает код в VK ID (https://id.vk.ru/oauth2/auth), получает профиль (/oauth2/user_info), затем:

ищет пользователя по vk_id;

иначе ищет по email и привязывает vk_id;

иначе создаёт нового пользователя (email vk_<id>@vk.local, если VK не вернул email; пароль — случайный UUID).

Refresh-cookie для VK: TTL 30 дней, SameSite=Lax. Ошибки: 401 при ошибке VK.

### 2.2. Пользователь (/api/user) — пакет auth/

#### 2.2.1. Текущий пользователь

GET /api/user/me → **200 OK**

{ "userId": "a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11", "email": "student@example.com", "firstName": "Иван", "lastName": "Иванов" }

Ошибки: 401, 404.

#### 2.2.2. Изменение персональных данных

PUT /api/user/change/personal → **204 No Content**

Запрос PersonalChangeRequest:

{ "email": "student@example.com", "firstName": "Иван", "lastName": "Иванов" }

Валидация: email — формат email, firstName/lastName — до 100 символов. @NotBlank нет, поэтому передавайте все три поля: сервис записывает их без проверки на null.

Ошибки: 400, 401, 404, 409 (email занят другим пользователем).

#### 2.2.3. Изменение пароля

PUT /api/user/change/password → **204 No Content**

{ "lastPassword": "StrongPassword123", "newPassword": "NewStrongPassword456" }

Оба поля обязательны, 8–20 символов. Дополнительно: новый пароль не должен совпадать со старым, старый должен быть верным.

Ошибки: 400, 401 (Old password is incorrect / Both passwords is equals), 404.

---

### 2.3. Курсы (/api/courses) — пакет courses/

#### 2.3.1. Создание курса

POST /api/courses → **201 Created**

Запрос CreateCourseRequest:

| Поле | Обязательное | Ограничения |
| --- | --- | --- |
| title | да | 1–255 символов, не пустое |
| courseDescription | да | не пустое, до 2000 символов |

{ "title": "Высшая математика", "courseDescription": "Курс подготовки к сессии по линейной алгебре и матанализу" }

Ответ CoursesResponse:

{ "courseId": "b1a2c3d4-0000-1111-2222-333344445555", "title": "Высшая математика", "courseDescription": "Курс подготовки к сессии по линейной алгебре и матанализу" }

Ошибки: 400 (валидация или курс с таким названием уже есть у пользователя), 500.

#### 2.3.2. Список курсов

GET /api/courses → **200 OK**, Page<CoursesResponse>

| Параметр | Обязательный | Значение |
| --- | --- | --- |
| title | нет | подстрока названия, без учёта регистра, до 255 символов |
| page | нет | с 0, по умолчанию 0 |
| size | нет | ≥ 1, по умолчанию 10 |
| sort | нет | поле из белого списка |

Возвращаются только курсы текущего пользователя (owner_id).

Ошибки: 400 (некорректный sort), 500.

#### 2.3.3. Курс по ID

GET /api/courses/{id} → **200 OK**, CoursesResponse

Ошибки: 400 (некорректный UUID), 403 (чужой курс), 404, 500.

#### 2.3.4. Обновление курса

PUT /api/courses/{id} → **200 OK**, CoursesResponse

{ "title": "Высшая математика (обновлено)", "courseDescription": "Новое описание курса" }

Обновление **частичное**: null-поля игнорируются. Ограничения: title 1–255, courseDescription до 2000.

Ошибки: 400 (валидация/дубликат названия), 403, 404, 500.

#### 2.3.5. Удаление курса

DELETE /api/courses/{id} → **204 No Content**

Каскадно удаляются материалы, чанки, тесты, вопросы, попытки, задачи генерации (см. документ по БД).

Ошибки: 403, 404, 500.

---

### 2.4. Материалы (/api/materials) — пакет materials/

Поддерживаются только **PDF** и **DOCX**. Тип определяется по первым 4 байтам файла (%PDF или PK\x03\x04), а не по расширению. Максимальный размер — 50 МБ (spring.servlet.multipart.max-file-size).

#### 2.4.1. Загрузка файла

POST /api/materials/upload?courseId={courseId} → **201 Created**

Content-Type: multipart/form-data, part file (обязательный), query courseId (UUID, обязательный).

Ответ MaterialResponse:

{ "materialId": "c2b3a4d5-1111-2222-3333-444455556666", "courseId": "b1a2c3d4-0000-1111-2222-333344445555", "userId": "a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11", "title": "Лекция_1_Матрицы.pdf", "typeMaterial": "pdf", "statusMaterial": "processing", "sourceUri": "https://storage/.../file.pdf?X-Amz-Signature=...", "materialSize": 1048576, "createdAt": "2026-10-04T10:20:00Z" }

Поведение:

проверяется, что курс принадлежит пользователю (403 иначе);

файл кладётся в S3/SeaweedFS по ключу <materialId>/file.<ext>;

создаётся запись materials со статусом processing;

в Redis публикуется задача ingest:be-to-ml;

в ответе sourceUri — **presigned URL на 15 минут**, а не ключ S3.

Ошибки: 400 (File is empty, File is too large, The type of file can be DOCX or PDF, File is too small to be valid), 401, 403, 404.

#### 2.4.2. Список материалов курса

GET /api/materials?courseId={courseId} → **200 OK**, Page<MaterialResponse>

| Параметр | Обязательный |
| --- | --- |
| courseId | да |
| page<br>,<br>size<br>,<br>sort | нет |

Ошибки: 400 (нет courseId), 401, 403 (чужой курс).

#### 2.4.3. Материал по ID

GET /api/materials/{id} → **200 OK**, MaterialResponse с presigned URL.

Ошибки: 401, 403, 404.

#### 2.4.4. Переименование

PUT /api/materials/change/{id} → **200 OK**, MaterialResponse

{ "title": "Лекция 1. Матрицы" }

Ошибки: 400 (пустой title), 401, 403, 404.

#### 2.4.5. Удаление

DELETE /api/materials/{id} → **204 No Content**

Удаляется и объект в S3, и запись в БД.

Ошибки: 401, 403, 404.

#### 2.4.6. Перемещение материалов в другой курс

POST /api/materials/move → **200 OK**, List<MaterialResponse>

{ "materialIds": ["c2b3a4d5-1111-2222-3333-444455556666"], "targetCourseId": "d4e5f6a7-2222-3333-4444-555566667777" }

Проверяется владение и исходными курсами, и целевым. Несуществующие ID → 404 со списком отсутствующих.

Ошибки: 400, 401, 403, 404.

#### 2.4.7. Массовое удаление

DELETE /api/materials/bulk → **204 No Content**

{ "materialIds": ["c2b3a4d5-1111-2222-3333-444455556666"] }

Ошибки: 400 (пустой список), 401, 403, 404.

#### 2.4.8. Статусы материала

| Значение | Смысл |
| --- | --- |
| processing | загружен, ML выполняет ingest |
| ready | текст извлечён, чанки и эмбеддинги сохранены |
| error | ingest завершился ошибкой |

queued встречается в DDL как DEFAULT, но приложение его не выставляет и не использует.

---

### 2.5. Тесты (/api/tests) — пакет tests/

Генерация теста асинхронная: backend создаёт запись и публикует задачу в ML, вопросы появляются после ответа ML.

#### 2.5.1. Создание теста

POST /api/tests → **201 Created**

Запрос CreateTestRequest:

| Поле | Обязательное | Ограничения |
| --- | --- | --- |
| courseId | да | UUID существующего курса пользователя |
| title | да | до 255 символов, не пустое |
| difficulty | да | easy<br>\|<br>medium<br>\|<br>hard |
| materialIds | да | непустой список UUID материалов |

{ "courseId": "b1a2c3d4-0000-1111-2222-333344445555", "title": "Контрольный тест по Лекции 1", "difficulty": "medium", "materialIds": ["c2b3a4d5-1111-2222-3333-444455556666"] }

Ответ TestsResponse:

{ "testId": "d3c4b5a6-2222-3333-4444-555566667777", "title": "Контрольный тест по Лекции 1", "statusTest": "creating", "difficulty": "medium", "amountQuestions": "0" }

Поведение: создаётся tests со статусом creating и amount_questions = "0", сохраняются связи materials_test, публикуется create-test:be-to-ml.

Ошибки: 400, 403 (курс не принадлежит пользователю), 404.

#### 2.5.2. Тест по ID (polling статуса)

GET /api/tests/{id} → **200 OK**, TestDTO

{ "testId": "d3c4b5a6-2222-3333-4444-555566667777", "courseId": "b1a2c3d4-0000-1111-2222-333344445555", "title": "Контрольный тест по Лекции 1", "amountQuestions": "10", "createdAt": "2026-10-04T10:25:00Z", "statusTest": "created", "difficulty": "medium" }

Рекомендуемый polling: раз в 2–3 секунды до statusTest = created или error.

Ошибки: 403, 404.

#### 2.5.3. Вопросы теста

GET /api/tests/{id}/questions → **200 OK**, List<QuestionResponse>

[ { "questionId": "f1e2d3c4-4444-5555-6666-777788889999", "questionOrder": 1, "type": "single_choice", "text": "Чему равен определитель единичной матрицы 3x3?", "options": ["0", "1", "-1", "3"] }, { "questionId": "f2e3d4c5-5555-6666-7777-888899990000", "questionOrder": 2, "type": "open_answer", "text": "Опишите алгоритм приведения матрицы к ступенчатому виду.", "options": null } ]

Вопросы отсортированы по questionOrder. answer_key и key_points **не отдаются**. Пока тест в creating, вернётся пустой массив (явной проверки статуса нет).

Ошибки: 403, 404.

#### 2.5.4. Список тестов

GET /api/tests → **200 OK**, Page<TestsResponse>

| Параметр | Обязательный | Значение |
| --- | --- | --- |
| courseId | нет | фильтр по курсу |
| statusTest | нет | creating<br>\|<br>created<br>\|<br>passed<br>\|<br>error |
| page | нет | с 0, по умолчанию 0 |
| size | нет | 1–100, по умолчанию 10 |
| sort | нет | поле из белого списка |

Без courseId возвращаются тесты всех курсов пользователя.

Ошибки: 400 (некорректный sort/size), 403.

#### 2.5.5. Удаление теста

DELETE /api/tests/{id} → **204 No Content**

Каскадно удаляются вопросы, попытки и ответы.

Ошибки: 401, 403, 404.

#### 2.5.6. Статусы теста

| Значение | Смысл |
| --- | --- |
| creating | задача отправлена в ML |
| created | вопросы сохранены, тест можно проходить |
| error | ML вернул ошибку или невалидный результат |
| passed | объявлен в enum, текущим кодом не выставляется |

#### 2.5.7. Типы вопросов

| type | Ответ студента | answer_key |
| --- | --- | --- |
| single_choice | {"index": N} | {"correct_index": N} |
| multi_choice | {"indexes": [N, M]} | {"correct_indexes": [N, M]} |
| open_answer | {"text": "..."} | {"reference_answer": "..."}<br>+<br>key_points |

true_false в коде отсутствует.

---

### 2.6. Попытки (/api/tests/{testId}/attempts, /api/attempts/{attemptId}) — пакет tests/

#### 2.6.1. Отправка попытки

POST /api/tests/{testId}/attempts → **202 Accepted**

Запрос SubmitAttemptRequest:

{ "answers": [ { "questionId": "f1e2d3c4-4444-5555-6666-777788889999", "student_answer": { "index": 1 } }, { "questionId": "f2e3d4c5-5555-6666-7777-888899990000", "student_answer": { "text": "..." } } ] }

Обратите внимание: поле называется student_answer (snake_case), а не studentAnswer.

Правила валидации:

тест должен быть в статусе created, иначе 409 Test not ready;

questionId обязателен и должен принадлежать тесту;

один вопрос нельзя ответить дважды;

в student_answer должен быть ровно один ключ: index, indexes или text;

index в диапазоне 0..options.size()-1, indexes — без null и дубликатов;

для open_answer обязателен непустой text.

Ответ:

{ "attemptId": "a1b2c3d4-e5f6-7777-8888-999900001111" }

Backend создаёт student_attempts и строки attempt_answers (ID ответа = UUIDv5 от attemptId + questionId), затем публикует grade-test:be-to-ml. Проверка выполняется асинхронно.

Ошибки: 400 (нарушены правила), 403, 404, 409.

#### 2.6.2. Результат попытки

GET /api/attempts/{attemptId} → **200 OK**, AttemptResponse

{ "attemptId": "a1b2c3d4-e5f6-7777-8888-999900001111", "testId": "d3c4b5a6-2222-3333-4444-555566667777", "status": "finished", "startedAt": "2026-10-04T10:30:00Z", "finishedAt": "2026-10-04T10:45:00Z", "scorePct": 85.00, "grade": 4, "answers": [ { "answerId": "0d53909a-e8e3-5793-8fd1-2b4ebea2be16", "questionId": "f1e2d3c4-4444-5555-6666-777788889999", "studentAnswer": { "index": 1 }, "isCorrect": true, "correctAnswer": { "correct_index": 1 }, "score": 1.00, "feedback": "Правильно! Определитель единичной матрицы всегда равен 1." } ] }

status: processing, пока finished_at не заполнен, затем finished;

scorePct — 0–100, grade — 2–5;

score по вопросу — 0.0–1.0;

если ML не прислал is_correct, backend выставляет score >= 0.5;

если ML не прислал correct_answer, backend подставляет answer_key вопроса.

Доступ только к своей попытке. Ошибки: 401, 404.

---

## 3. Асинхронный контур backend ↔ ML (Redis Streams)

Обмен только через Redis Streams. Формат сообщения: XADD <channel> * payload '<JSON>'.

### 3.1. Каналы

| Канал | Направление | Назначение |
| --- | --- | --- |
| ingest:be-to-ml | backend → ML | обработка загруженного материала |
| ingest:ml-to-be | ML → backend | результат ingest |
| create-test:be-to-ml | backend → ML | генерация теста |
| create-test:ml-to-be | ML → backend | сгенерированный тест |
| grade-test:be-to-ml | backend → ML | проверка попытки |
| grade-test:ml-to-be | ML → backend | результаты проверки |

В ML также объявлен канал rag-question:* (внутренний RAG-запрос), backend его не использует.

Consumer groups: backend — ml-backend (consumer backend-1), ML — ml-workers (consumer = hostname). Backend подписан на три *:ml-to-be канала, подтверждает через XACK и удаляет через XDEL; зависшие сообщения переобрабатываются (XPENDING → XCLAIM, после 5 доставок — poison, ack + delete).

### 3.2. ingest

Запрос:

{ "material_id": "c2b3a4d5-1111-2222-3333-444455556666", "storage_key": "c2b3a4d5-.../file.pdf" }

Ответ:

{ "material_id": "c2b3a4d5-1111-2222-3333-444455556666", "status": "ready" }

При ошибке: {"material_id": "...", "status": "error", "error": "..."}. Backend ставит материалу ready или error.

### 3.3. create-test

Запрос (ровно 5 полей, количество вопросов выбирает ML, 1–30):

{ "task_id": "e5f6a7b8-9999-8888-7777-666655554444", "test_id": "d3c4b5a6-2222-3333-4444-555566667777", "material_ids": ["c2b3a4d5-1111-2222-3333-444455556666"], "title": "Контрольный тест по Лекции 1", "difficulty": "medium" }

Ответ:

{ "task_id": "e5f6a7b8-9999-8888-7777-666655554444", "status": "ok", "test_id": "d3c4b5a6-2222-3333-4444-555566667777", "test": { "title": "Контрольный тест по Лекции 1", "questions": [ { "id": 1, "type": "single_choice", "text": "Чему равен определитель единичной матрицы 3x3?", "options": ["0", "1", "-1", "3"], "key_points": ["Определитель единичной матрицы равен 1"], "answer_key": { "correct_index": 1, "explanation": "По определению единичной матрицы" }, "source_chunk_id": "11111111-2222-3333-4444-555555555555" } ] } }

Backend:

принимает результат только для теста в creating (блокировка PESSIMISTIC_WRITE);

проверяет id вопросов: непрерывно 1..n, answer_key обязателен, у закрытых вопросов ≥ 2 вариантов, индексы в диапазоне;

question_id = uuid5(test_id, "q:" + id), question_order = id;

сохраняет answer_key в test_questions, ставит amount_questions = len(questions), тест → created, задача → finished;

при ошибке ML или невалидном payload — тест → error, задача → error.

При ошибке: {"task_id": "...", "status": "error", "error": "..."}.

### 3.4. grade-test

Запрос:

{ "task_id": "e5f6a7b8-9999-8888-7777-666655554444", "attempt_id": "a1b2c3d4-e5f6-7777-8888-999900001111", "test_id": "d3c4b5a6-2222-3333-4444-555566667777", "answers": [ { "question_id": "f1e2d3c4-4444-5555-6666-777788889999", "student_answer": { "index": 1 } } ] }

Ответ:

{ "task_id": "e5f6a7b8-9999-8888-7777-666655554444", "attempt_id": "a1b2c3d4-e5f6-7777-8888-999900001111", "test_id": "d3c4b5a6-2222-3333-4444-555566667777", "score_pct": 85.0, "grade": 4, "items": [ { "question_id": "f1e2d3c4-4444-5555-6666-777788889999", "is_correct": true, "score": 1.0, "feedback": "Правильно!", "correct_answer": { "correct_index": 1 }, "student_answer": { "index": 1 } } ] }

Backend проставляет finished_at, score_pct, grade, обновляет строки attempt_answers. Если попытка уже удалена — результат подтверждается без изменений. При ошибке ML backend только пишет лог, попытка остаётся в processing.

---

## 4. Сводная таблица эндпоинтов

| Метод | Путь | Успех | Назначение |
| --- | --- | --- | --- |
| POST | /api/auth/register | 201 | регистрация |
| POST | /api/auth/login | 200 | вход |
| POST | /api/auth/refresh | 200 | обновление access-токена |
| POST | /api/auth/logout | 204 | выход |
| POST | /api/auth/vk/callback | 200 | вход через VK ID |
| GET | /api/user/me | 200 | текущий пользователь |
| PUT | /api/user/change/personal | 204 | изменение ФИО/email |
| PUT | /api/user/change/password | 204 | изменение пароля |
| POST | /api/courses | 201 | создание курса |
| GET | /api/courses | 200 | список курсов |
| GET | /api/courses/{id} | 200 | курс по ID |
| PUT | /api/courses/{id} | 200 | обновление курса |
| DELETE | /api/courses/{id} | 204 | удаление курса |
| POST | /api/materials/upload?courseId= | 201 | загрузка PDF/DOCX |
| GET | /api/materials?courseId= | 200 | материалы курса |
| GET | /api/materials/{id} | 200 | материал по ID |
| PUT | /api/materials/change/{id} | 200 | переименование |
| DELETE | /api/materials/{id} | 204 | удаление материала |
| POST | /api/materials/move | 200 | перенос материалов |
| DELETE | /api/materials/bulk | 204 | массовое удаление |
| POST | /api/tests | 201 | создание теста (async) |
| GET | /api/tests | 200 | список тестов |
| GET | /api/tests/{id} | 200 | тест по ID / статус |
| GET | /api/tests/{id}/questions | 200 | вопросы теста |
| DELETE | /api/tests/{id} | 204 | удаление теста |
| POST | /api/tests/{testId}/attempts | 202 | отправка попытки |
| GET | /api/attempts/{attemptId} | 200 | результат попытки |

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №630, обновлена 2026-11-30T10:47:16.469Z
