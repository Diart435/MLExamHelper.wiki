## 1. Участники, производители и потребители данных

| Компонент | Роль | Что производит | Что потребляет | Хранилище |
|---|---|---|---|---|
| Browser / React SPA | ввод пользователя, отображение | HTTP-запросы, файлы, ответы | JSON, presigned URL | `localStorage` (`accessToken`), `sessionStorage` (временные данные регистрации/VK) |
| nginx | TLS-терминация, reverse proxy, статика | HTTPS-ответы, проксированные запросы | HTTP от браузера | — |
| Spring Boot backend | бизнес-логика, авторизация, оркестрация | REST-ответы, записи в БД, задачи в Redis, объекты в S3 | REST-запросы, результаты ML | PostgreSQL, Redis, S3 |
| PostgreSQL 15 + pgvector | основное хранилище | данные для backend и ML | SQL-запросы | volume `postgres-data` |
| Redis 7.4 Streams | очередь задач и результатов | записи stream | `XADD`, `XREADGROUP`, `XACK`, `XDEL` | volume `redis-data` |
| SeaweedFS S3 | объектное хранилище | presigned URL, объекты | `PutObject`, `GetObject`, `DeleteObject` | volume `seaweedfs-data` |
| ML-сервис (Python) | парсинг, чанкинг, эмбеддинги, генерация, оценка | результаты в Redis, `material_chunks` в PostgreSQL | задачи из Redis, файлы из S3 | PostgreSQL, S3, Redis |
| S3 presigner | подпись временных ссылок | подписанный GET URL | ключ объекта | — |

### 1.1. Кто кого вызывает

```mermaid
flowchart LR
    subgraph CLIENT["Недоверенная зона"]
        U["Пользователь"]
        FE["React SPA"]
    end

    subgraph EDGE["DMZ"]
        N["nginx :443<br/>TLS + reverse proxy"]
    end

    subgraph CORE["Доверенный backend-контур"]
        BE["Spring Boot :8000"]
        PG[("PostgreSQL 15<br/>+ pgvector")]
        RS[("Redis 7.4<br/>Streams")]
        S3[("SeaweedFS S3<br/>:9000")]
    end

    subgraph MLZONE["ML-контур"]
        ML["ML workers<br/>(Python)"]
    end

    U -->|HTTPS| N
    N -->|статика| FE
    FE -->|REST + Bearer JWT| N
    N -->|/api/*| BE
    BE -->|JDBC| PG
    BE -->|XADD / XREADGROUP| RS
    BE -->|PutObject / DeleteObject / presign| S3
    RS <-->|JSON payload| ML
    ML -->|JDBC: material_chunks| PG
    ML -->|GET storage_key| S3
    FE -->|presigned GET, 15 мин| S3
```

Ключевые свойства:

- backend **не вызывает ML по HTTP**; единственный канал «backend → ML» — Redis Streams;
- ML-сервис имеет прямой доступ к PostgreSQL и S3, то есть находится **внутри доверенного контура**, а не за его границей;
- S3-порт `9000` опубликован на хост, поэтому presigned URL работает в обход nginx и JWT;
- nginx не проксирует S3: браузер ходит на `storage.s3.public-endpoint` напрямую.

---

## 2. Границы доверия

| Зона | Компоненты | Что считается доверенным | Основные риски |
|---|---|---|---|
| Недоверенная | браузер, пользовательский ввод | ничего | XSS, кража `localStorage`, подмена запросов, brute force |
| DMZ | nginx, TLS-терминация | сертификаты, конфигурация proxy | ошибка конфигурации TLS, отсутствие security headers |
| Backend | Spring Boot, PostgreSQL, Redis, S3 | код backend, БД, очереди, объекты | IDOR, утечка секретов, orphan-объекты, отсутствие аудита |
| ML | Python-сервис, LLM-провайдер | результаты ML | компрометация Redis/ML → подмена оценок и вопросов |
| Внешний | VK ID, LLM-провайдер | ответы внешних API | SSRF/подмена endpoint, утечка токенов в логи |

---

## 3. DFD уровня 0 (контекстная диаграмма)

```mermaid
flowchart LR
    U["Пользователь"] -->|"HTTPS: регистрация, курсы, материалы, тесты, попытки"| SYS["AI Exam Assistant"]
    SYS -->|"JSON, presigned URL, статусы"| U
    SYS <-->|"OAuth 2.0 / PKCE"| VK["VK ID"]
    SYS <-->|"LLM API"| LLM["LLM-провайдер<br/>(RouterAI / OpenAI-compatible)"]
```

Внешние сущности:

- **Пользователь** — единственный бизнес-актор; администратора и преподавателя как отдельных ролей нет;
- **VK ID** — внешний OAuth-провайдер для входа;
- **LLM-провайдер** — вызывается ML-сервисом, не backend напрямую.

---

## 4. DFD уровня 1 (основные процессы и хранилища)

| ID | Процесс | Вход | Выход | Хранилища |
|---|---|---|---|---|
| P1 | Аутентификация и профиль | `RegisterRequest`, `LoginRequest`, refresh-cookie, VK callback | `AuthResponse`, `UserDTO`, cookie | D1 |
| P2 | Курсы и материалы | CRUD-запросы, multipart-файл | `CoursesResponse`, `MaterialResponse`, presigned URL | D2, D7, D6 |
| P3 | Генерация теста | `CreateTestRequest` | `TestsResponse(status=CREATING)` | D3, D6 |
| P4 | Попытки и оценивание | `SubmitAttemptRequest` | `202 {attemptId}`, `AttemptResponse` | D4, D6 |
| P5 | Ingest материала (ML) | задача `ingest:be-to-ml`, файл из S3 | `material_chunks`, результат `ingest:ml-to-be` | D5, D6, D7 |
| P6 | Генерация вопросов (ML) | задача `create-test:be-to-ml`, чанки | вопросы + `answer_key` в результате | D3, D5, D6 |
| P7 | Проверка попытки (ML) | задача `grade-test:be-to-ml` | `score_pct`, `grade`, `items[]` | D4, D6 |

| ID | Хранилище | Содержимое |
|---|---|---|
| D1 | `users`, `refresh_tokens` | email, `password_hash`, имя, VK ID, refresh-токены |
| D2 | `courses`, `materials` | курсы, владелец, материалы, S3-ключи, статусы |
| D3 | `tests`, `test_questions`, `materials_test`, `query_tasks` | тесты, вопросы, связи, задачи |
| D4 | `student_attempts`, `attempt_answers` | попытки, ответы, оценки, фидбек |
| D5 | `material_chunks` | текст, страница, заголовок, embedding |
| D6 | Redis Streams | задачи и результаты ML |
| D7 | SeaweedFS S3 | исходные PDF/DOCX |

```mermaid
flowchart TB
    U["Browser / React"] -->|"REST"| P1["P1 Auth / Profile"]
    U -->|"REST + multipart"| P2["P2 Courses / Materials"]
    U -->|"REST"| P3["P3 Test generation"]
    U -->|"REST"| P4["P4 Attempts / Grading"]

    P1 --> D1[("D1 users, refresh_tokens")]
    P2 --> D2[("D2 courses, materials")]
    P2 -->|"PutObject / DeleteObject / presign"| D7[("D7 S3")]
    P2 -->|"XADD ingest"| D6[("D6 Redis Streams")]
    P3 --> D3[("D3 tests, questions, materials_test, query_tasks")]
    P3 -->|"XADD create-test"| D6
    P4 --> D4[("D4 attempts, answers")]
    P4 -->|"XADD grade-test"| D6

    D6 -->|"XREADGROUP"| P5["P5 Ingest<br/>ML + listener"]
    D6 -->|"XREADGROUP"| P6["P6 Create-test<br/>ML + listener"]
    D6 -->|"XREADGROUP"| P7["P7 Grade-test<br/>ML + listener"]

    P5 --> D5[("D5 material_chunks")]
    P5 -->|"GET file"| D7
    P6 --> D5
    P6 --> D3
    P7 --> D4

    P5 -->|"XADD ingest result"| D6
    P6 -->|"XADD create-test result"| D6
    P7 -->|"XADD grade-test result"| D6

    U -->|"presigned GET, 15 мин"| D7
```

> На схеме P5–P7 объединяют ML-шаг и backend-listener, который применяет результат. Поэтому стрелки `P6 → D3` и `P7 → D4` означают запись, которую выполняет listener (`CreateTestResultService`, `GradeTestResultService`), а не прямой доступ ML к этим таблицам. ML напрямую пишет только `material_chunks` (D5) и публикует результаты в Redis (D6).

---

## 5. REST-интерфейс: запрос → обработка → ответ

### 5.1. Группы endpoint'ов

| Группа | Базовый путь | Синхронность | Основные данные |
|---|---|---|---|
| Auth | `/api/auth/**` | sync | credentials, JWT, refresh-cookie |
| User | `/api/user/**` | sync | профиль |
| Courses | `/api/courses/**` | sync | курс |
| Materials | `/api/materials/**` | sync + async ingest | файл, S3-ключ, статус |
| Tests | `/api/tests/**` | sync + async generation | тест, вопросы |
| Attempts | `/api/tests/{id}/attempts`, `/api/attempts/{id}` | sync + async grading | ответы, оценка |

Полная карта методов, параметров и ошибок — в `4.1-api-mapping.md`.

### 5.2. Путь возврата для мутаций

| Мутация | Что возвращается сразу | Что происходит позже | Где наблюдать результат |
|---|---|---|---|
| `POST /api/auth/register` | `201 AuthResponse` + `Set-Cookie` | ничего | профиль, `GET /api/user/me` |
| `POST /api/auth/login` | `200 AuthResponse` + `Set-Cookie` | старые refresh-токены отозваны | профиль |
| `POST /api/auth/refresh` | `200 AuthResult` + новый `Set-Cookie` | старый refresh помечен `revoked` | следующий запрос |
| `POST /api/auth/logout` | `204` | refresh отозван в БД | cookie остаётся до истечения |
| `POST /api/courses` | `201 CoursesResponse` | — | `GET /api/courses` |
| `PUT /api/courses/{id}` | `200 CoursesResponse` | — | `GET /api/courses/{id}` |
| `DELETE /api/courses/{id}` | `204` | каскад в БД; S3 не чистится | список курсов |
| `POST /api/materials/upload` | `201 MaterialResponse` + presigned URL | ML ingest, статус `PROCESSING → READY/ERROR` | polling `GET /api/materials?courseId=...` |
| `PUT /api/materials/change/{id}` | `200 MaterialResponse` | — | список материалов |
| `DELETE /api/materials/{id}` | `204` | удаление объекта S3 | список материалов |
| `POST /api/materials/move` | `200 List<MaterialResponse>` | — | материалы целевого курса |
| `DELETE /api/materials/bulk` | `204` | удаление объектов S3 | список материалов |
| `POST /api/tests` | `201 TestsResponse(status=CREATING)` | ML generation, `CREATING → CREATED/ERROR` | polling `GET /api/tests/{id}` |
| `DELETE /api/tests/{id}` | `204` | каскад в БД | список тестов |
| `POST /api/tests/{testId}/attempts` | `202 {attemptId}` | ML grading, `processing → finished` | polling `GET /api/attempts/{attemptId}` |
| `PUT /api/user/change/personal` | `204` | — | `GET /api/user/me` |
| `PUT /api/user/change/password` | `204` | старые сессии не отзываются | следующий login |

---

## 6. Ключевые сценарии (sequence diagrams)

### 6.1. Регистрация

```mermaid
sequenceDiagram
    autonumber
    participant FE as React
    participant AC as AuthController
    participant AS as AuthService
    participant UR as UserRepository
    participant RTS as RefreshTokenService
    participant JWT as JwtService
    participant DB as PostgreSQL

    FE->>AC: POST /api/auth/register {email,password,firstName,lastName}
    AC->>AS: register(RegisterRequest)
    AS->>UR: existsByEmail(email)
    alt email занят
        UR-->>AS: true
        AS-->>FE: 409 Conflict
    else email свободен
        AS->>AS: BCrypt.encode(password)
        AS->>DB: INSERT users(password_hash, ...)
        AS->>JWT: generate(userId, email)
        JWT-->>AS: accessToken (60 мин)
        AS-->>AC: AuthResponse
        AC->>RTS: getToken(userId)
        alt активный refresh есть
            RTS-->>AC: существующий token
        else активного нет
            RTS->>DB: INSERT refresh_tokens(token, expires_at=+7д)
            RTS-->>AC: новый token
        end
        AC-->>FE: 201 AuthResponse + Set-Cookie refresh_token
    end
```

Преобразования:

- `RegisterRequest.password` → BCrypt-хеш; открытый пароль не сохраняется и не логируется;
- `userId` → JWT `sub`; `email` → claim `email`;
- refresh-токен — случайный UUID, не JWT; в ответе его нет, только в `HttpOnly` cookie.

### 6.2. Вход, refresh и logout

```mermaid
sequenceDiagram
    autonumber
    participant FE as React
    participant AC as AuthController
    participant AS as AuthService
    participant RTS as RefreshTokenService
    participant DB as PostgreSQL

    FE->>AC: POST /api/auth/login {email,password}
    AC->>AS: login(LoginRequest)
    AS->>DB: SELECT users WHERE email
    alt пользователь не найден
        AS-->>FE: 401 "This email doesn't exist"
    else пароль не совпал
        AS-->>FE: 401 "Password is incorrect"
    else успех
        AS->>RTS: revokeAllByUserId(userId)
        RTS->>DB: UPDATE refresh_tokens SET revoked=true
        AS->>AS: generate accessToken
        AC->>RTS: getToken(userId)
        RTS->>DB: INSERT refresh_tokens (если активного нет)
        AC-->>FE: 200 + accessToken + Set-Cookie refresh_token
    end

    FE->>AC: POST /api/auth/refresh (Cookie: refresh_token)
    AC->>AS: refresh(token)
    AS->>RTS: validate(token)
    RTS->>DB: SELECT ... FOR token
    alt revoked / expired / not found
        RTS-->>FE: 401 InvalidTokenException
    else валиден
        RTS->>DB: UPDATE revoked=true (старый)
        AS->>DB: SELECT users
        AS->>RTS: create(userId)
        RTS->>DB: INSERT новый refresh_token
        AC-->>FE: 200 {accessToken} + Set-Cookie новый refresh_token
    end

    FE->>AC: POST /api/auth/logout (Cookie: refresh_token)
    AC->>AS: logout(token)
    AS->>RTS: revokeByToken(token)
    RTS->>DB: UPDATE revoked=true
    AC-->>FE: 204
```

Что важно для потока данных:

- access-токен живёт 60 минут и **не отзывается** при logout; до истечения TTL он валиден;
- refresh-токен одноразовый: после успешного refresh старый помечается `revoked=true`;
- при повторном login все прошлые refresh-токены пользователя отзываются;
- frontend хранит `accessToken` в `localStorage`, refresh-cookie ставит браузер;
- `logout` не выставляет `Set-Cookie` с `Max-Age=0`, поэтому cookie остаётся в браузере до истечения.

### 6.3. Создание курса

```mermaid
sequenceDiagram
    participant FE as React
    participant CC as CoursesController
    participant CS as CoursesService
    participant DB as PostgreSQL

    FE->>CC: POST /api/courses {title,courseDescription}
    CC->>CS: create(request, userId из JWT)
    CS->>DB: existsByOwnerIdAndTitle(userId,title)
    alt дубль названия у пользователя
        CS-->>FE: 400
    else
        CS->>DB: INSERT courses(owner_id=userId)
        CS-->>FE: 201 CoursesResponse
    end
```

`owner_id` — единственная точка привязки курса к пользователю. Материалы и тесты наследуют владение через `course_id`, попытки — через `user_id`.

### 6.4. Загрузка материала и ingest в ML

Самый длинный поток: синхронная часть (upload) и асинхронная (обработка).

```mermaid
sequenceDiagram
    autonumber
    participant FE as React
    participant MC as MaterialController
    participant MS as MaterialsService
    participant CS as CoursesService
    participant S3 as SeaweedFS
    participant DB as PostgreSQL
    participant RP as RedisProducer
    participant RS as Redis Streams
    participant ML as ML-сервис
    participant LS as ProcessingMaterialListener

    FE->>MC: POST /api/materials/upload?courseId=... (multipart file)
    MC->>MC: file.isEmpty? size > 50MB?
    MC->>MS: save(courseId, file, userId)
    MS->>CS: getDTOById(courseId,userId)
    alt курс чужой
        CS-->>FE: 403 "This course is not yours"
    else курс свой
        MS->>MS: read 4 байта заголовка
        alt %PDF
            MS->>MS: TypeMaterial.PDF
        else PK\x03\x04
            MS->>MS: TypeMaterial.DOCX
        else иное
            MS-->>FE: 400 "The type of file can be DOCX or PDF"
        end
        MS->>S3: PutObject {materialId}/file.{ext}
        MS->>DB: INSERT materials(status=PROCESSING, user_id, course_id, source_uri=key)
        MS->>RP: publishMaterialProcess({material_id, storage_key})
        RP->>RS: XADD ingest:be-to-ml {payload}
        MS-->>FE: 201 MaterialResponse (presigned URL 15 мин)
    end

    RS->>ML: XREADGROUP ingest:be-to-ml
    ML->>S3: GET storage_key
    ML->>ML: парсинг PDF/DOCX → чанки 400–800 токенов
    ML->>DB: INSERT material_chunks(text_chunk,page,heading,embedding)
    ML->>RS: XADD ingest:ml-to-be {status: ready|error}
    RS->>LS: XREADGROUP ingest:ml-to-be
    LS->>DB: UPDATE materials.status = READY|ERROR
    LS->>RS: XACK + XDEL
```

Детали:

- в S3 кладётся ключ `{materialId}/file{extension}`, где extension берётся из `originalFilename`, а не из magic bytes;
- `source_uri` в БД — это **ключ S3**, а не URL;
- presigned URL генерируется на 15 минут при отдаче `MaterialResponse`;
- `GET /api/materials` (список) возвращает `sourceUri = null`, потому что `MaterialMapper` игнорирует поле;
- статус материала меняет только listener по результату ML; промежуточного `queued` в коде нет, сразу `PROCESSING`;
- ML-сервис пишет `material_chunks` напрямую в PostgreSQL — backend не валидирует содержимое чанков.

#### Состояния материала

```mermaid
stateDiagram-v2
    [*] --> PROCESSING: upload + XADD ingest
    PROCESSING --> READY: ingest:ml-to-be status=ready
    PROCESSING --> ERROR: ingest:ml-to-be status=error
    READY --> [*]: delete material
    ERROR --> [*]: delete material
```

`StatusMaterial` в БД хранится как `processing`, `ready`, `error` (lower-case value), но в API отдаётся `name()` — `PROCESSING`, `READY`, `ERROR`.

### 6.5. Генерация теста

```mermaid
sequenceDiagram
    autonumber
    participant FE as React
    participant TC as TestsController
    participant TS as TestsService
    participant CS as CoursesService
    participant DB as PostgreSQL
    participant RP as RedisProducer
    participant RS as Redis Streams
    participant ML as ML-сервис
    participant CL as CreateTestListener
    participant CRS as CreateTestResultService

    FE->>TC: POST /api/tests {courseId,title,difficulty,materialIds}
    TC->>TS: create(request,userId)
    TS->>CS: getDTOById(courseId,userId)
    alt курс чужой
        CS-->>FE: 403
    else
        TS->>DB: INSERT tests(status=CREATING, amount_questions='0')
        TS->>DB: INSERT materials_test(test_id,material_id)
        TS->>RP: publishCreateTest(...)
        RP->>DB: INSERT query_tasks(status=processing)
        RP->>RS: XADD create-test:be-to-ml
        TS-->>FE: 201 TestsResponse(statusTest=CREATING)
    end

    RS->>ML: XREADGROUP create-test:be-to-ml
    ML->>DB: SELECT material_chunks по material_ids
    ML->>ML: retrieval + LLM → вопросы с answer_key
    ML->>RS: XADD create-test:ml-to-be {status, test.questions[]}
    RS->>CL: XREADGROUP create-test:ml-to-be
    CL->>CRS: apply(message)
    CRS->>DB: SELECT tests FOR UPDATE
    alt status != CREATING
        CRS-->>CL: no-op (идемпотентность)
    else
        CRS->>CRS: валидация вопросов, answer_key, options, order 1..N
        CRS->>DB: INSERT test_questions(question_order, answer_key)
        CRS->>DB: UPDATE tests SET status=CREATED, amount_questions=N
        CRS->>DB: UPDATE query_tasks SET status=finished
        CL->>RS: XACK + XDEL
    end
```

Детали:

- `materialIds` не проверяются на принадлежность курсу — принимается любой существующий UUID материала; это потенциальная межкурсовая утечка контента через ML (см. `5.1-rbac.md`);
- количество вопросов задаёт ML; backend только фиксирует фактическое число в `amount_questions`;
- при ошибке ML (`status=error` или непустой `error`) тест переходит в `ERROR`, задача — в `ERROR`;
- при невалидном результате тест тоже переходит в `ERROR`, а не зависает в `CREATING`;
- `question_id` детерминирован: `UUIDv5(testId, "q:" + order)`, что делает повторную обработку идемпотентной;
- `source_chunk_id` из результата ML проверяется на существование в `material_chunks`; если чанка нет, поле обнуляется.

#### Состояния теста

```mermaid
stateDiagram-v2
    [*] --> CREATING: POST /api/tests
    CREATING --> CREATED: create-test result OK
    CREATING --> ERROR: status=error / invalid result
    CREATED --> [*]: delete test
    ERROR --> [*]: delete test
```

`PASSED` объявлен в enum, но нигде не выставляется. Попытки не меняют статус теста.

### 6.6. Прохождение теста и оценивание

```mermaid
sequenceDiagram
    autonumber
    participant FE as React
    participant AC as AttemptsController
    participant AS as AttemptsService
    participant TS as TestService
    participant QDB as QuestionRepository
    participant DB as PostgreSQL
    participant RP as RedisProducer
    participant RS as Redis Streams
    participant ML as ML-сервис
    participant GL as GradeTestListener
    participant GRS as GradeTestResultService

    FE->>AC: POST /api/tests/{testId}/attempts {answers[]}
    AC->>AS: submit(testId, request, userId)
    AS->>TS: getById(testId,userId)
    alt тест чужой
        TS-->>FE: 403
    else тест не CREATED
        AS-->>FE: 409 TestNotReadyException
    else
        AS->>QDB: вопросы теста
        AS->>AS: валидация: question_id из теста, без дублей, форма ответа по типу
        AS->>DB: INSERT student_attempts(user_id, started_at)
        AS->>DB: INSERT attempt_answers(student_answer)
        AS->>RP: publishGradeTest({attempt_id,test_id,answers[]})
        RP->>RS: XADD grade-test:be-to-ml
        AS-->>FE: 202 {attemptId}
    end

    RS->>ML: XREADGROUP grade-test:be-to-ml
    ML->>ML: проверка single/multi/open, LLM для open
    ML->>RS: XADD grade-test:ml-to-be {score_pct,grade,items[]}
    RS->>GL: XREADGROUP grade-test:ml-to-be
    GL->>GRS: apply(message)
    GRS->>DB: SELECT student_attempts FOR UPDATE
    alt attempt удалён
        GRS-->>GL: no-op
    else
        GRS->>DB: UPDATE student_attempts SET score_pct,grade,finished_at
        loop по items
            GRS->>DB: UPDATE attempt_answers SET score,is_correct,correct_answer,feedback
        end
        GL->>RS: XACK + XDEL
    end

    FE->>AC: GET /api/attempts/{attemptId} (poll)
    AC->>AS: get(attemptId,userId)
    AS->>DB: SELECT attempt WHERE attempt_id AND user_id
    alt чужая или нет
        AS-->>FE: 404
    else
        AS-->>FE: AttemptResponse(status=processing|finished)
    end
```

Детали:

- `status` в ответе вычисляется, а не хранится: `finishedAt == null ? "processing" : "finished"`;
- `correct_answer` заполняется из результата ML; если ML не прислал — из `test_questions.answer_key`;
- порядок ответов в `AttemptResponse` — по `created_at`;
- `attempt_answers` до проверки не содержит `is_correct`/`correct_answer` (в схеме они nullable после миграции 006);
- повторная отправка попытки не блокируется: каждый POST создаёт новую попытку;
- `student_answer` во входе — `snake_case`, в ответе — `studentAnswer` (camelCase).

### 6.7. Профиль и настройки

```mermaid
sequenceDiagram
    participant FE as React
    participant UC as UserController
    participant US as UserService
    participant DB as PostgreSQL

    FE->>UC: GET /api/user/me (Bearer)
    UC->>US: getUserInfo(userId)
    US->>DB: SELECT users
    US-->>FE: 200 UserDTO

    FE->>UC: PUT /api/user/change/personal {email,firstName,lastName}
    UC->>US: changePersonal(...)
    US->>DB: existsByEmail(email) если email меняется
    alt занят
        US-->>FE: 409
    else
        US->>DB: UPDATE users
        US-->>FE: 204
    end

    FE->>UC: PUT /api/user/change/password {lastPassword,newPassword}
    UC->>US: changePassword(...)
    US->>DB: SELECT users
    US->>US: BCrypt.matches(lastPassword)
    alt неверный текущий / совпадает с новым
        US-->>FE: 401 "Old password is incorrect" / "Both passwords is equals"
    else
        US->>DB: UPDATE users.password_hash
        US-->>FE: 204
    end
```

Важно: смена пароля **не отзывает** существующие refresh-токены и не инвалидирует access-токены. Старые сессии продолжают работать до истечения TTL cookie/access.

### 6.8. Удаление и перемещение

| Операция | Что происходит с БД | Что происходит с S3 | Риск/особенность |
|---|---|---|---|
| `DELETE /api/courses/{id}` | `ON DELETE CASCADE` удаляет материалы, тесты, вопросы, попытки, ответы, `query_tasks`, `materials_test` | **ничего** — объекты остаются | orphan-объекты в S3 |
| `DELETE /api/materials/{id}` | удаляет строку материала, каскадом чанки | `DeleteObject` по ключу | сначала S3, потом БД; при сбое БД объект уже удалён |
| `DELETE /api/materials/bulk` | удаляет все найденные материалы | `DeleteObject` по каждому | сначала все S3, потом `deleteAll` |
| `POST /api/materials/move` | меняет `course_id` у материалов | ключи не меняются | `user_id` материала не меняется; проверяются владение источником и целью |
| `DELETE /api/tests/{id}` | удаляет тест, вопросы, попытки, ответы | ничего | S3 не задействован |

---

## 7. Преобразование данных

| Данные | Источник | Преобразование | Приёмник | Валидация |
|---|---|---|---|---|
| Пароль | `RegisterRequest` | BCrypt | `users.password_hash` | 8–20 символов, `@NotBlank` |
| JWT | `JwtService.generate` | HS256, `sub=userId`, `email` | `Authorization` | подпись, срок действия, UUID в `sub` |
| Refresh | `RefreshTokenService.create` | UUID v4, срок +7 дней | `refresh_tokens` + cookie | `revoked`, `expires_at` |
| Курс | `CreateCourseRequest` | DTO → `Course` | `courses` | title 1–255, description ≤2000 |
| Файл | `MultipartFile` | первые 4 байта → `TypeMaterial` | `materials.type_material` | `%PDF` или `PK\x03\x04`, размер ≤50 МБ |
| S3-ключ | `S3Service.upload` | `{materialId}/file{ext}` | `materials.source_uri` | расширение из имени файла |
| Presigned URL | `S3Service.generateDownloadUrl` | подпись GET на 15 минут | `MaterialResponse.sourceUri` | TTL, публичный endpoint |
| Тест | `CreateTestRequest` | DTO → `Test` + `MaterialsTest` | `tests`, `materials_test` | курс принадлежит пользователю; `materialIds` **не проверяются** |
| Задача ML | `RedisProducer` | объект → JSON в `payload` | Redis Stream | `task_id`, `test_id`, `material_ids` |
| Вопросы | `CreateTestResultMessage` | JSON → `Question` | `test_questions` | order 1..N, тип, `answer_key`, options |
| Ответ студента | `SubmitAttemptRequest` | DTO → `AttemptAnswer` | `attempt_answers` | `question_id` из теста, без дублей, форма по типу |
| Оценка | `GradeTestResultMessage` | JSON → поля попытки | `student_attempts`, `attempt_answers` | `attempt_id`, `question_id`, score |
| Enum-статусы | Java enum | `name()` для API, `value` для БД | JSON/БД | см. таблицу ниже |

### 7.1. Регистр enum'ов и имён полей

| Сущность | В БД | В JSON-ответе | Во входе |
|---|---|---|---|
| `StatusMaterial` | `processing`, `ready`, `error` | `PROCESSING`, `READY`, `ERROR` | не принимается |
| `TestStatus` | `CREATING`, `CREATED`, `ERROR` | `CREATING`, `CREATED`, `ERROR` | `statusTest` в query — верхний регистр |
| `TestDifficulty` | `EASY`, `MEDIUM`, `HARD` | `EASY`, `MEDIUM`, `HARD` | `easy`, `medium`, `hard` |
| `QuestionType` | `SINGLE_CHOICE`, ... | `single_choice`, `multi_choice`, `open_answer` | не принимается |
| Ответ | `student_answer` (JSONB) | `studentAnswer` | `student_answer` |

Эта асимметрия — источник ошибок интеграции; подробности в `4.1-api-mapping.md`.

### 7.2. Пагинация и фильтры

| Endpoint | Пагинация | Фильтры | Сортировка |
|---|---|---|---|
| `GET /api/courses` | `page`, `size` (по умолчанию 10) | `title` | whitelist полей |
| `GET /api/materials` | `Pageable` (по умолчанию 20) | `courseId` (обязателен) | без whitelist |
| `GET /api/tests` | `page`, `size` (1–100) | `courseId`, `statusTest` | whitelist полей |

---

## 8. Валидация и обработка ошибок

### 8.1. Слои валидации

| Слой | Что проверяется | Где | Ошибка |
|---|---|---|---|
| HTTP | UUID в path/query, обязательные параметры | Spring MVC | `400` |
| DTO | `@NotBlank`, `@Email`, `@Size`, `@Min/@Max` | Bean Validation | `400` |
| Файл | пустой, >50 МБ, magic bytes | `MaterialController`, `MaterialsService` | `400` |
| Бизнес | владение курсом/материалом/тестом | `CoursesService`, `MaterialsService`, `TestsService` | `403`/`404` |
| Ответ | `question_id` из теста, без дублей, форма по типу | `AttemptsService` | `400` |
| ML-результат | JSON, `test_id`, порядок вопросов, `answer_key`, options | `CreateTestResultService` | тест → `ERROR` |
| Оценка | `attempt_id`, `question_id` | `GradeTestResultService` | сообщение не применяется |
| Очередь | невалидный JSON, отсутствие `payload` | `MlResultAckSupport` | poison → `XACK`+`XDEL` |

### 8.2. Ошибки синхронного контура

`GlobalExceptionHandler` преобразует исключения в `ApiError`:

| Исключение | HTTP | Сообщение |
|---|---|---|
| `MethodArgumentNotValidException` | `400` | объединённые сообщения полей |
| `ConstraintViolationException` | `400` | сообщения ограничений |
| `IllegalArgumentException` | `400` | текст исключения |
| `FileUploadException` | `400` | `File is empty`, `File is too large`, `The type of file can be DOCX or PDF` |
| `MissingServletRequestParameterException` | `400` | `Required parameter 'courseId' is missing` |
| `MethodArgumentTypeMismatchException` | `400` | `Invalid ID format. Must be a UUID` |
| `UserAlreadyExistException` | `409` | `Email already registered` |
| `CourseForbiddenException`, `FileForbiddenException` | `403` | `This course is not yours` |
| `CourseNotFoundException`, `TestNotFoundException`, `FileNotFoundException`, `AttemptNotFoundException`, `UserNotFoundException` | `404` | текст исключения |
| `InvalidTokenException`, `InvalidCredentialsException` | `401` | текст исключения |
| `TestNotReadyException` | `409` | тест ещё не `CREATED` |
| `Exception` | `500` | `ex.getMessage()` |

Особенности:

- `401`/`403` от Spring Security приходят в формате `{status,error,message,path}` без `timestamp`;
- `500` может содержать внутренний текст исключения — frontend не должен показывать его как есть;
- `403` для чужого курса/материала/теста и `404` для чужой попытки — разные модели сокрытия.

### 8.3. Ошибки асинхронного контура

| Сценарий | Поведение | Последствие |
|---|---|---|
| S3 upload успешен, INSERT материала упал | транзакция откатывается, объект остаётся | orphan в S3 |
| INSERT материала успешен, `XADD` упал | транзакция `@Transactional` откатывается, но Redis не участвует в транзакции; объект в S3 остаётся | материал не создан, S3-мусор |
| ML не ответил | материал/тест навсегда в `PROCESSING`/`CREATING` | нет таймаута и компенсирующей задачи |
| ML ответил ошибкой | материал `ERROR`, тест `ERROR`, задача `ERROR` | пользователь видит ошибку, можно повторить |
| Redis недоступен | публикация бросает исключение → `500` | клиент может повторить, но S3-объект уже загружен |
| Повторная доставка create-test | тест уже `CREATED` → no-op | дублей вопросов нет |
| Повторная доставка grade-test | перезапись тех же `score`/`feedback` | идемпотентно по значениям |
| Удаление попытки до ответа ML | `GradeTestResultService` логирует и выходит | сообщение подтверждается, данные не восстанавливаются |
| Удаление курса | каскад в БД, S3 не чистится | storage leak |
| Poison-сообщение | после 5 доставок `XACK`+`XDEL` | сообщение теряется, DLQ нет |

**Вывод:** система обеспечивает eventual consistency для статусов, но не имеет компенсации для «зависших» задач и не чистит S3 при каскадном удалении.

---

## 9. Транзакции и согласованность

| Граница | Что входит | Что не входит | Следствие |
|---|---|---|---|
| `MaterialsService.save` | INSERT `materials` + публикация в Redis | S3 upload выполняется до INSERT | при сбое БД объект остаётся |
| `TestsService.create` | INSERT `tests`, `materials_test`, `query_tasks`, `XADD` | ML-обработка | тест создаётся в `CREATING`; при сбое Redis транзакция откатывается |
| `AttemptsService.submit` | INSERT `student_attempts`, `attempt_answers`, `XADD` | ML-проверка | попытка создаётся сразу, оценка позже |
| `CreateTestResultService.apply` | `SELECT ... FOR UPDATE`, INSERT вопросов, UPDATE теста/задачи | HTTP-ответ | повторная доставка безопасна |
| `GradeTestResultService.apply` | `SELECT ... FOR UPDATE`, UPDATE попытки/ответов | HTTP-ответ | повторная доставка перезаписывает те же значения |

Система **не использует outbox**: запись в БД и публикация в Redis не атомарны. Это допустимо для текущего MVP, но при сбое между шагами возможны потерянные задачи и orphan-объекты.

---

## 10. Наблюдаемость потоков

| Что есть | Где | Ограничение |
|---|---|---|
| `task_id` в Redis-сообщениях | `RedisProducer`, `query_tasks` | не связан с HTTP-запросом |
| `test_id`, `attempt_id`, `material_id` в логах | listeners, services | корреляции по `request_id` нет |
| Статусы задач в `query_tasks` | PostgreSQL | только create-test; ingest/grade не имеют task-таблицы |
| Healthchecks | `/actuator/health/**`, Docker healthcheck | не отражают зависшие задачи |
| Логи | SLF4J, stdout | нет структурированного JSON, нет trace ID |


---
