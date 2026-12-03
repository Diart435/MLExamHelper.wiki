## 1. Общие соглашения

| Параметр | Фактическое значение |
|---|---|
| Базовый путь REST | `/api/**` |
| Backend в Docker | `http://backend:8000`, снаружи — через nginx: `https://{host}/api/` |
| Backend локально | `http://localhost:8080` по умолчанию (в `application.properties` порт не задан; `8000` включается только профилем `docker`) |
| Формат тела | `application/json`; загрузка файла — `multipart/form-data` |
| Авторизация | `Authorization: Bearer <accessToken>` |
| Access-токен | JWT, TTL 60 минут (`app.jwt.access-ttl-minutes=60`) |
| Refresh-токен | HttpOnly cookie `refresh_token`, `Path=/api/auth`, `Secure`, `SameSite=Strict`; для VK — `SameSite=Lax` |
| TTL refresh | 7 дней в БД (`app.jwt.refresh-ttl-days=7`); VK-cookie выставляется на 30 дней, но запись в `refresh_tokens` всё равно живёт 7 дней — фактический срок 7 дней |
| Формат дат | ISO-8601, `OffsetDateTime` / `Instant`, например `2026-10-04T11:00:00.123456Z` |
| Пагинация | Spring `Page`: `content`, `totalPages`, `totalElements`, `size`, `number`, `numberOfElements`, `first`, `last`, `empty` |
| Query пагинации | `page` (с 0), `size`, `sort=field,asc\|desc` |
| Ошибка | `ApiError`: `timestamp`, `status`, `error`, `message`, `path`; у ошибок Spring Security поля `timestamp` нет |
| CORS | origin из `app.cors.allowed-origins`, `allowCredentials=true`, только `/api/**` |

### 1.1. Коды ответов

| Код | Когда возникает |
|---|---|
| `200 OK` | успешное чтение/обновление, refresh, VK callback |
| `201 Created` | создание курса, материала, теста; регистрация |
| `202 Accepted` | попытка теста принята в асинхронную проверку |
| `204 No Content` | удаление, смена пароля/профиля, logout |
| `400 Bad Request` | валидация DTO, неверный UUID, неподдерживаемый/пустой файл, неверный текущий пароль |
| `401 Unauthorized` | нет/просрочен/повреждён access-токен, неверные credentials, невалидный refresh-токен |
| `403 Forbidden` | ресурс существует, но принадлежит другому пользователю |
| `404 Not Found` | сущность не найдена; чужая попытка намеренно маскируется под `404` |
| `409 Conflict` | email уже занят, тест ещё не готов к прохождению |
| `500 Internal Server Error` | необработанное исключение; в `message` может попасть внутренний текст |

### 1.2. Особенности пагинации

- `GET /api/courses` и `GET /api/tests` задают `size` по умолчанию `10`; у курсов нет верхней границы, у тестов — `@Max(100)`.
- `GET /api/materials` принимает `Pageable` напрямую: если `size` не передан, Spring Data использует значение по умолчанию (`20`), верхней границы нет.
- Сортировка курсов и тестов ограничена белым списком полей; у материалов белого списка нет, некорректное поле может дать `500`.

---

## 2. Сводная карта endpoint'ов

### 2.1. Аутентификация и профиль

| Метод | Путь | Назначение | Auth | Request | Success | Основные ошибки |
|---|---|---|---|---|---|---|
| `POST` | `/api/auth/register` | регистрация | нет | `RegisterRequest` | `201` + `AuthResponse` + `Set-Cookie` | `400`, `409` |
| `POST` | `/api/auth/login` | вход | нет | `LoginRequest` | `200` + `AuthResponse` + `Set-Cookie` | `400`, `401` |
| `POST` | `/api/auth/refresh` | обновление access-токена | refresh-cookie | нет тела | `200` + `AuthResult` + новый `Set-Cookie` | `400`, `401` |
| `POST` | `/api/auth/logout` | выход, отзыв refresh-токена | refresh-cookie | нет тела | `204` | `400`, `401` |
| `POST` | `/api/auth/vk/callback` | вход через VK ID | нет | `VkCallbackRequest` | `200` + `{accessToken,email,firstName,lastName}` + `Set-Cookie` | `401` |
| `GET` | `/api/user/me` | профиль текущего пользователя | Bearer | — | `200` + `UserDTO` | `401`, `404` |
| `PUT` | `/api/user/change/personal` | изменение имени/фамилии/email | Bearer | `PersonalChangeRequest` | `204` | `400`, `401`, `404`, `409` |
| `PUT` | `/api/user/change/password` | смена пароля | Bearer | `PasswordChangeRequest` | `204` | `400`, `401`, `404` |

Примечания:

- `RefreshRequest` в коде есть, но контроллер его не использует: refresh-токен читается только из cookie.
- `POST /api/auth/logout` отзывает refresh-токен в БД, но не выставляет `Set-Cookie` с `Max-Age=0`; cookie остаётся в браузере до истечения.
- `AuthResponse` не содержит refresh-токен: он уходит только в `Set-Cookie`.
- VK-callback возвращает `Map`, а не типизированный DTO; поля — `accessToken`, `email`, `firstName`, `lastName`.

### 2.2. Курсы

| Метод | Путь | Назначение | Auth | Request | Success | Основные ошибки |
|---|---|---|---|---|---|---|
| `POST` | `/api/courses` | создать курс | Bearer | `CreateCourseRequest` | `201` + `CoursesResponse` | `400` |
| `GET` | `/api/courses` | список курсов текущего пользователя | Bearer | query: `title`, `page`, `size`, `sort` | `200` + `Page<CoursesResponse>` | `400` |
| `GET` | `/api/courses/{id}` | курс по ID | Bearer | path UUID | `200` + `CoursesResponse` | `400`, `403`, `404` |
| `PUT` | `/api/courses/{id}` | обновить курс | Bearer | `UpdateCourseRequest` | `200` + `CoursesResponse` | `400`, `403`, `404` |
| `DELETE` | `/api/courses/{id}` | удалить курс | Bearer | path UUID | `204` | `403`, `404` |

`GET /api/courses` фильтрует по `owner_id = userId` на уровне запроса к БД, а не на клиенте.

### 2.3. Материалы

| Метод | Путь | Назначение | Auth | Request | Success | Основные ошибки |
|---|---|---|---|---|---|---|
| `POST` | `/api/materials/upload?courseId={uuid}` | загрузить PDF/DOCX | Bearer | `multipart/form-data`: `file` | `201` + `MaterialResponse` | `400`, `401`, `403`, `404` |
| `GET` | `/api/materials?courseId={uuid}` | материалы курса | Bearer | query: `courseId`, `page`, `size`, `sort` | `200` + `Page<MaterialResponse>` | `400`, `403`, `404` |
| `GET` | `/api/materials/{id}` | материал + ссылка на скачивание | Bearer | path UUID | `200` + `MaterialResponse` | `403`, `404` |
| `PUT` | `/api/materials/change/{id}` | переименовать материал | Bearer | `ChangeFileNameRequest` | `200` + `MaterialResponse` | `400`, `403`, `404` |
| `DELETE` | `/api/materials/{id}` | удалить материал | Bearer | path UUID | `204` | `403`, `404` |
| `POST` | `/api/materials/move` | перенести материалы в другой курс | Bearer | `MoveMaterialsRequest` | `200` + `List<MaterialResponse>` | `400`, `403`, `404` |
| `DELETE` | `/api/materials/bulk` | массовое удаление | Bearer | `BulkDeleteMaterialsRequest` (body) | `204` | `400`, `403`, `404` |

Примечания:

- `DELETE /api/materials/bulk` принимает JSON-body. В Axios его нужно передавать как `apiClient.delete(url, { data: payload })`, иначе body потеряется.
- `GET /api/materials` возвращает `sourceUri = null`: `MaterialMapper` игнорирует это поле. Presigned URL приходит только в ответах upload/get-by-id/change/move.
- Presigned URL действует 15 минут и указывает на публичный S3-endpoint из `storage.s3.public-endpoint`.
- Поддерживаются только `PDF` и `DOCX`; проверяются первые 4 байта файла, а не расширение. TXT/MD, ссылки и видео backend не принимает.

### 2.4. Тесты

| Метод | Путь | Назначение | Auth | Request | Success | Основные ошибки |
|---|---|---|---|---|---|---|
| `POST` | `/api/tests` | создать тест и запустить генерацию | Bearer | `CreateTestRequest` | `201` + `TestsResponse` | `400`, `403`, `404` |
| `GET` | `/api/tests` | список тестов | Bearer | query: `courseId`, `statusTest`, `page`, `size`, `sort` | `200` + `Page<TestsResponse>` | `400` |
| `GET` | `/api/tests/{id}` | тест по ID | Bearer | path UUID | `200` + `TestDTO` | `403`, `404` |
| `GET` | `/api/tests/{id}/questions` | вопросы теста без ключей ответов | Bearer | path UUID | `200` + `List<QuestionResponse>` | `403`, `404` |
| `DELETE` | `/api/tests/{id}` | удалить тест | Bearer | path UUID | `204` | `403`, `404` |

Примечания:

- `POST /api/tests` проверяет владение курсом `courseId`, но **не проверяет**, что каждый `materialId` существует, принадлежит этому курсу и этому пользователю. Это дефект RBAC, подробности — в `5.1-rbac.md`.
- `materialIds` не дедуплицируются: повтор UUID в списке приведёт к нарушению PK в `materials_test` и `500`.
- Количество вопросов выбирает ML; backend при создании пишет `amountQuestions = "0"`, после ответа ML — фактическое число.
- `statusTest` в ответе — enum `TestStatus`; в JSON по умолчанию отдаётся `name()`, то есть `CREATING`, `CREATED`, `ERROR` (не lower-case).
- `difficulty` в ответе — `EASY`, `MEDIUM`, `HARD`; на вход `CreateTestRequest` принимает lower-case `easy`, `medium`, `hard` через `@JsonCreator`. Это асимметрия контракта.
- `GET /api/tests?statusTest=...` принимает имя enum в верхнем регистре (`CREATED`, `ERROR`, `CREATING`), потому что Spring MVC конвертирует query-параметр через `Enum.valueOf`.

### 2.5. Попытки и оценивание

| Метод | Путь | Назначение | Auth | Request | Success | Основные ошибки |
|---|---|---|---|---|---|---|
| `POST` | `/api/tests/{testId}/attempts` | отправить попытку на проверку | Bearer | `SubmitAttemptRequest` | `202` + `{attemptId}` | `400`, `403`, `404`, `409` |
| `GET` | `/api/attempts/{attemptId}` | статус и результат попытки | Bearer | path UUID | `200` + `AttemptResponse` | `404` |

Примечания:

- `POST /api/tests/{testId}/attempts` требует, чтобы тест имел статус `CREATED`; иначе `409 TestNotReadyException`.
- Тело ответа: `answers[]`, внутри — `questionId` (camelCase) и `student_answer` (snake_case). В ответе `AttemptAnswerResponse` поле уже называется `studentAnswer` (camelCase). Это ещё одна асимметрия.
- `student_answer` должен содержать ровно одно из `index`, `indexes`, `text`.
- `GET /api/attempts/{attemptId}` возвращает `status = "processing"` или `"finished"`; статуса `error` нет.
- Повторный `POST` создаёт новую попытку; идемпотентного ключа нет.

---

## 3. DTO-контракты

### 3.1. Auth

| DTO | Поля | Примечание |
|---|---|---|
| `RegisterRequest` | `email` (`@Email`, `@NotBlank`), `password` (`@NotBlank`, 8–20), `firstName` (`@NotBlank`, ≤100), `lastName` (`@NotBlank`, ≤100) | — |
| `LoginRequest` | `email` (`@Email`, `@NotBlank`), `password` (`@NotBlank`) | — |
| `AuthResponse` | `userId` (String), `email`, `firstName`, `lastName`, `accessToken` | refresh-токена в теле нет |
| `AuthResult` | `accessToken` | ответ `/refresh` |
| `PasswordChangeRequest` | `lastPassword` (8–20), `newPassword` (8–20) | оба обязательны |
| `PersonalChangeRequest` | `email` (`@Email`), `firstName` (≤100), `lastName` (≤100) | поля не помечены `@NotBlank`; `null`/пустые значения могут дойти до БД |
| `UserDTO` | `userId` (String), `email`, `firstName`, `lastName` | секретов нет |
| `VkCallbackRequest` | `code`, `codeVerifier`, `state`, `deviceId` | без Bean Validation; проверка state — на frontend |

### 3.2. Курсы и материалы

| DTO | Поля | Примечание |
|---|---|---|
| `CreateCourseRequest` | `title` (1–255), `courseDescription` (≤2000) | оба обязательны |
| `UpdateCourseRequest` | `title` (1–255, nullable), `courseDescription` (≤2000, nullable) | частичное обновление |
| `CoursesResponse` | `courseId`, `title`, `courseDescription` | без `ownerId`, `createdAt`, `updatedAt` |
| `MaterialResponse` | `materialId`, `courseId`, `userId`, `title`, `typeMaterial`, `statusMaterial`, `sourceUri`, `materialSize`, `createdAt` | `sourceUri` — presigned URL на 15 минут только в ответах upload/get-by-id/change/move; в списке всегда `null` |
| `ChangeFileNameRequest` | `title` (`@NotBlank`) | нет ограничения длины, хотя колонка `VARCHAR(255)` |
| `MoveMaterialsRequest` | `materialIds` (непустой список), `targetCourseId` | — |
| `BulkDeleteMaterialsRequest` | `materialIds` (непустой список) | — |

Фактические значения:

- `typeMaterial`: `PDF`, `DOCX` (mapper возвращает `enum.name()`);
- `statusMaterial`: `PROCESSING`, `READY`, `ERROR` (mapper возвращает `enum.name()`);
- `materialSize` — байты.

### 3.3. Тесты и попытки

| DTO | Поля | Примечание |
|---|---|---|
| `CreateTestRequest` | `courseId`, `title` (≤255), `difficulty` (`easy\|medium\|hard`), `materialIds` (непустой список) | **нет** `mode`, `timeLimitMinutes`, `questionCount` |
| `TestsResponse` | `testId`, `title`, `statusTest`, `difficulty`, `amountQuestions` (строка) | `statusTest`/`difficulty` — enum, в JSON по умолчанию `CREATING`/`MEDIUM` и т.п. |
| `TestDTO` | `testId`, `courseId`, `title`, `amountQuestions`, `createdAt`, `statusTest`, `difficulty` | — |
| `QuestionResponse` | `questionId`, `questionOrder`, `type`, `text`, `options` | `answerKey` и `sourceChunkId` наружу не отдаются; `type` — lower-case (`single_choice`, `multi_choice`, `open_answer`) |
| `SubmitAttemptRequest` | `answers[]`: `questionId`, `student_answer` | `student_answer` — ровно одно из `index`, `indexes`, `text` |
| `SubmitAttemptResponse` | `attemptId` | `202` |
| `AttemptResponse` | `attemptId`, `testId`, `status`, `startedAt`, `finishedAt`, `scorePct`, `grade`, `answers[]` | `status`: `processing` / `finished` |
| `AttemptAnswerResponse` | `answerId`, `questionId`, `studentAnswer`, `isCorrect`, `correctAnswer`, `score`, `feedback` | `correctAnswer` появляется после проверки |

Типы вопросов backend: `single_choice`, `multi_choice`, `open_answer`.
Статусы теста backend: `CREATING`, `CREATED`, `PASSED` (в коде не выставляется), `ERROR`.
Статусы материала backend: `PROCESSING`, `READY`, `ERROR`; состояния `QUEUED` в enum нет, хотя в миграции `status_material` имеет `DEFAULT 'queued'`.

---

## 4. Матрица «экран/действие → endpoint»

Обозначения: ✅ — контракт совпадает; ⚠️ — работает частично или есть расхождение; ❌ — не реализовано/вызывается несуществующий endpoint.

| Экран / действие | Файл frontend | Метод | Endpoint | Параметры | Тело | Ответ | Ошибки | Статус |
|---|---|---|---|---|---|---|---|---|
| Вход | `src/pages/LoginPage.tsx`, `src/api/auth.ts` | `POST` | `/api/auth/login` | — | `{email,password}` | `200 AuthResponse` + cookie | `400`, `401` | ✅ |
| Регистрация, шаг 1 | `src/pages/MainRegistrationPage.tsx` | — | — | — | email/password в `sessionStorage` | — | — | ⚠️ пароль хранится в `sessionStorage` |
| Регистрация, шаг 2 | `src/pages/RegisterPage.tsx`, `src/api/auth.ts` | `POST` | `/api/auth/register` | — | `{email,password,firstName,lastName}` | `201 AuthResponse` + cookie | `400`, `409` | ✅ |
| VK-вход | `src/pages/VkCallbackPage.tsx`, `src/api/vkAuth.ts` | `POST` | `/api/auth/vk/callback` | — | `{code,codeVerifier,state,deviceId}` | `200 {accessToken,email,firstName,lastName}` + cookie | `401` | ✅ (state проверяет frontend) |
| Выход | `src/store/authStore.ts`, `src/api/auth.ts` | `POST` | `/api/auth/logout` | — | — | `204` | `400`, `401` | ✅ (cookie не очищается) |
| Профиль | `src/pages/SettingsPage.tsx`, `src/api/user.ts` | `GET` | `/api/user/me` | — | — | `200 UserDTO` | `401`, `404` | ✅ |
| Смена имени/email | `SettingsPage.tsx` | `PUT` | `/api/user/change/personal` | — | `PersonalChangeRequest` | `204` | `400`, `401`, `404`, `409` | ✅ |
| Смена пароля | `SettingsPage.tsx` | `PUT` | `/api/user/change/password` | — | `PasswordChangeRequest` | `204` | `400`, `401`, `404` | ✅ |
| Список курсов | `src/pages/CoursesPage.tsx`, `src/api/courses.ts` | `GET` | `/api/courses` | `title`, `page`, `size`, `sort` | — | `200 Page<CoursesResponse>` | `400` | ✅ |
| Создать курс | `CoursesPage.tsx` | `POST` | `/api/courses` | — | `CreateCourseRequest` | `201 CoursesResponse` | `400` | ✅ |
| Открыть курс | `CoursesPage.tsx` | `GET` | `/api/courses/{id}` | path UUID | — | `200 CoursesResponse` | `400`, `403`, `404` | ✅ |
| Обновить курс | `CoursesPage.tsx` | `PUT` | `/api/courses/{id}` | path UUID | `UpdateCourseRequest` | `200 CoursesResponse` | `400`, `403`, `404` | ✅ |
| Удалить курс | `CoursesPage.tsx` | `DELETE` | `/api/courses/{id}` | path UUID | — | `204` | `403`, `404` | ✅ |
| Материалы курса | `CoursesPage.tsx`, `MaterialsPage.tsx` | `GET` | `/api/materials` | `courseId`, `page`, `size`, `sort` | — | `200 Page<MaterialResponse>` | `400`, `403`, `404` | ✅ |
| Загрузить материал | `CoursesPage.tsx`, `MaterialsPage.tsx` | `POST` | `/api/materials/upload?courseId=...` | `courseId` | `multipart/form-data`, поле `file` | `201 MaterialResponse` | `400`, `401`, `403`, `404` | ✅ |
| Открыть материал | `MaterialsPage.tsx` | `GET` | `/api/materials/{id}` | path UUID | — | `200 MaterialResponse` + presigned URL | `403`, `404` | ✅ |
| Переименовать материал | `MaterialsPage.tsx` | `PUT` | `/api/materials/change/{id}` | path UUID | `{title}` | `200 MaterialResponse` | `400`, `403`, `404` | ✅ |
| Удалить материал | `MaterialsPage.tsx` | `DELETE` | `/api/materials/{id}` | path UUID | — | `204` | `403`, `404` | ✅ |
| Массовое удаление | `MaterialsPage.tsx` | `DELETE` | `/api/materials/{id}` × N | path UUID | — | `204` каждый | `403`, `404` | ⚠️ bulk-endpoint не используется, N запросов вместо одного |
| Перенос материалов | — | `POST` | `/api/materials/move` | — | `MoveMaterialsRequest` | `200 List<MaterialResponse>` | `400`, `403`, `404` | ❌ UI не реализован |
| Материалы для теста | `CreateTestPage.tsx` | `GET` | `/api/materials` | `courseId` | — | `200 Page<MaterialResponse>` | `400`, `403`, `404` | ✅ |
| Создать тест | `CreateTestPage.tsx` | `POST` | `/courses/{courseId}/tests/generate` | — | `{title,mode,timeLimitMinutes,materialIds,questionCount,difficulty}` | — | — | ❌ endpoint не существует; backend ждёт `POST /api/tests` с `{courseId,title,difficulty,materialIds}` |
| Список тестов | `src/pages/TestsPage.tsx` | — | — | — | — | `MOCK_TESTS` | — | ❌ backend `GET /api/tests` не используется |
| Тест по ID | — | `GET` | `/api/tests/{id}` | path UUID | — | `200 TestDTO` | `403`, `404` | ❌ UI не вызывает |
| Вопросы теста | — | `GET` | `/api/tests/{id}/questions` | path UUID | — | `200 List<QuestionResponse>` | `403`, `404` | ❌ UI не вызывает |
| Удалить тест | — | `DELETE` | `/api/tests/{id}` | path UUID | — | `204` | `403`, `404` | ❌ UI не вызывает |
| Пройти тест | — | `POST` | `/api/tests/{testId}/attempts` | path UUID | `SubmitAttemptRequest` | `202 {attemptId}` | `400`, `403`, `404`, `409` | ❌ экран прохождения не реализован |
| Результат попытки | `src/pages/ResultsPage.tsx` | — | `/api/attempts/{attemptId}` | — | — | — | — | ❌ страница-заглушка, polling не реализован |
| Аналитика | `src/pages/AnalyticsPage.tsx` | — | — | — | — | — | — | ❌ endpoint отсутствует, страница-заглушка |

### 4.1. Что frontend домысливает

`mapCourseDtoToUI` подставляет `materialsCount: 0`, `testsCount: 0`, `progress: 0`, `createdAt: new Date().toISOString()`, потому что `CoursesResponse` этих полей не содержит. Карточки курсов показывают нули и текущую дату — это не баг отображения, а отсутствие данных в API.

`TestsPage` использует `MOCK_TESTS`, поэтому счётчики, даты, оценки и статусы не связаны с backend.

`CreateTestPage` отправляет `mode`, `timeLimitMinutes`, `questionCount`, которых нет в `CreateTestRequest`; backend их проигнорировал бы, даже если бы endpoint совпадал.

---

## 5. Фактическое использование API во frontend

### 5.1. Совпадающие вызовы

| Frontend | Файл | Endpoint | Статус |
|---|---|---|---|
| `login()` | `src/api/auth.ts` | `POST /auth/login` | ✅ |
| `register()` | `src/api/auth.ts` | `POST /auth/register` | ✅ |
| `refresh()` | `src/api/auth.ts` | `POST /auth/refresh` | ✅ |
| `logout()` | `src/api/auth.ts` | `POST /auth/logout` | ✅ |
| `getMe()` | `src/api/user.ts` | `GET /user/me` | ✅ |
| `changePersonal()` | `src/api/user.ts` | `PUT /user/change/personal` | ✅ |
| `changePassword()` | `src/api/user.ts` | `PUT /user/change/password` | ✅ |
| `coursesApi.getAll()` | `src/api/courses.ts` | `GET /courses` | ✅ |
| `coursesApi.getById()` | `src/api/courses.ts` | `GET /courses/{id}` | ✅ |
| `coursesApi.create()` | `src/api/courses.ts` | `POST /courses` | ✅ |
| `coursesApi.update()` | `src/api/courses.ts` | `PUT /courses/{id}` | ✅ |
| `coursesApi.delete()` | `src/api/courses.ts` | `DELETE /courses/{id}` | ✅ |
| Материалы: список | `MaterialsPage.tsx`, `CoursesPage.tsx`, `CreateTestPage.tsx` | `GET /materials?courseId=...` | ✅ |
| Материалы: загрузка | `MaterialsPage.tsx`, `CoursesPage.tsx` | `POST /materials/upload?courseId=...` | ✅ |
| Материалы: открыть | `MaterialsPage.tsx` | `GET /materials/{id}` | ✅ |
| Материалы: переименовать | `MaterialsPage.tsx` | `PUT /materials/change/{id}` | ✅ |
| Материалы: удалить | `MaterialsPage.tsx` | `DELETE /materials/{id}` | ✅ |
| VK callback | `src/api/vkAuth.ts` | `POST /auth/vk/callback` | ✅ |

### 5.2. Расхождения и незавершённая интеграция

| Frontend | Файл | Что вызывает | Фактический backend | Проблема |
|---|---|---|---|---|
| Создание теста | `CreateTestPage.tsx` | `POST /courses/{courseId}/tests/generate` | `POST /api/tests` | ❌ endpoint не существует; backend ждёт `courseId`, `title`, `difficulty`, `materialIds` в теле |
| Параметры теста | `CreateTestPage.tsx` | `mode`, `timeLimitMinutes`, `questionCount`, `difficulty` | `mode`/`timeLimitMinutes`/`questionCount` не поддерживаются; количество вопросов определяет ML | ❌ контракт не совпадает |
| Список тестов | `TestsPage.tsx` | только `GET /courses` | `GET /api/tests` | ⚠️ тесты — `MOCK_TESTS`, backend-список не используется |
| Результаты | `ResultsPage.tsx` | — | `GET /api/attempts/{id}` | ⚠️ страница-заглушка, прохождения нет |
| Аналитика | `AnalyticsPage.tsx` | — | endpoint отсутствует | ⚠️ страница-заглушка |
| Попытка теста | — | — | `POST /api/tests/{testId}/attempts` | ❌ UI прохождения не реализован |
| Массовое удаление | `MaterialsPage.tsx` | `Promise.allSettled(DELETE /materials/{id})` | есть `DELETE /materials/bulk` | ⚠️ bulk-endpoint не используется, N запросов вместо одного |
| Перенос материалов | — | — | `POST /api/materials/move` | ⚠️ UI не реализован |
| Ссылки/видео | — | — | `TypeMaterial` только `PDF`, `DOCX` | ❌ обещанные в документации link/video не реализованы |
| TXT/MD | — | — | проверяются только `%PDF` и `PK\x03\x04` | ❌ чек-лист ожидает TXT/MD, backend их отклоняет |

---

## 6. Ошибки и их представление

Успешные и ошибочные ответы обрабатываются `GlobalExceptionHandler`.

| Исключение | HTTP | Сообщение (пример) |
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

Особенности, которые нужно учитывать frontend:

- `401` от Spring Security приходит в формате `{status,error,message,path}` без `timestamp`;
- `403` от Spring Security — `{status:403,error:"Forbidden",message:"Access denied",path}`;
- `500` может содержать внутренний текст исключения — frontend не должен показывать его пользователю как есть;
- `403` для чужого курса/материала/теста и `404` для чужой попытки — это разные модели сокрытия, их нельзя унифицировать на клиенте без изменения backend.

---

## 7. Чек-лист приведения контракта в порядок

1. Заменить в `CreateTestPage.tsx` вызов `/courses/{courseId}/tests/generate` на `POST /api/tests` с телом `{ courseId, title, difficulty, materialIds }`.
2. Убрать из frontend `mode`, `timeLimitMinutes`, `questionCount` либо добавить эти поля в backend-контракт и в `CreateTestRequest` (сейчас backend их игнорирует).
3. Подключить `TestsPage` к `GET /api/tests` вместо `MOCK_TESTS`.
4. Реализовать экран прохождения: `GET /tests/{id}/questions` → `POST /tests/{id}/attempts` → polling `GET /attempts/{id}`.
5. Заменить `N × DELETE /materials/{id}` на `DELETE /api/materials/bulk` (не забыть `{ data }` в Axios).
6. Добавить в `CoursesResponse` `materialsCount`, `testsCount`, `progress`, `createdAt` либо отдельный агрегат-эндпоинт; убрать подстановку нулей в `mapCourseDtoToUI`.
7. Добавить `sourceChunkId`/ссылку на фрагмент в `QuestionResponse`, если UI должен показывать источник вопроса (сейчас поле хранится, но не отдаётся).
8. Реализовать страницы `ResultsPage` и `AnalyticsPage` на реальных endpoint'ах; сейчас это заглушки.
9. При проектировании link/video-материалов расширить `TypeMaterial`, `POST /materials/upload` и контракт ML — сейчас поддержаны только PDF/DOCX.
10. Унифицировать регистр enum'ов: либо добавить `@JsonValue`/`@JsonCreator` на `TestStatus` и `TestDifficulty`, либо зафиксировать в OpenAPI фактический формат (`CREATING` в ответе, `easy` во входе).
11. Унифицировать имена полей ответа: `questionId` + `student_answer` во входе, `questionId` + `studentAnswer` в ответе.
12. Добавить contract-тесты (OpenAPI/Schemathesis) на соответствие DTO и кодов ответов.

