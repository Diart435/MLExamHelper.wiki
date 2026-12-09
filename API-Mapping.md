# Интеграция фронтенда с бэкендом

## 1. API Mapping

Ниже приведено сопоставление экранов/модулей фронтенда с API-вызовами. Базовый URL Axios-клиента: `VITE_API_URL || /api` (`frontend/src/api/client.ts`).

> Примечание: в части страниц (`CoursesPage`, `CreateTestPage`) материалы запрашиваются через строки вида `/api/materials...` при уже настроенном `baseURL=/api`. Это стоит проверить на предмет двойного префикса `/api/api/...`. В `MaterialsPage` используются пути `/materials...`.

### 1.1. Авторизация и пользователь

| UI / модуль | Frontend функция | Метод | Endpoint | Тело / параметры | Результат на фронте |
|---|---|---|---|---|---|
| LoginPage, authStore | `api/auth.ts::login` | POST | `/auth/login` | `{ email, password }` | `AuthResponse`, сохранение `accessToken`, установка auth state |
| RegisterPage, authStore | `api/auth.ts::register` | POST | `/auth/register` | `{ email, password, firstName, lastName }` | `AuthResponse`, авторизация пользователя |
| Axios interceptor / authStore | `api/auth.ts::refresh` | POST | `/auth/refresh` | cookie/credentials | Новый `accessToken` |
| Logout (CabinetLayout) | `api/auth.ts::logout` | POST | `/auth/logout` | — | Очистка токена и auth state |
| VK login | `api/vkAuth.ts::initiateVkLogin` | Redirect | `https://id.vk.ru/authorize` | PKCE params | Переход на VK ID |
| VkCallbackPage | `api/vkAuth.ts::completeVkLogin` | POST | `/auth/vk/callback` | `{ code, codeVerifier, state, deviceId }` | Данные авторизации VK |
| checkAuth / SettingsPage | `api/user.ts::getMe` | GET | `/user/me` | — | Профиль пользователя |
| SettingsPage | `api/user.ts::changePersonal` | PUT | `/user/change/personal` | `{ email, firstName, lastName }` | Обновление профиля |
| SettingsPage | `api/user.ts::changePassword` | PUT | `/user/change/password` | `{ lastPassword, newPassword }` | Смена пароля |

### 1.2. Курсы

| UI / модуль | Frontend функция | Метод | Endpoint | Тело / параметры | Результат на фронте |
|---|---|---|---|---|---|
| CoursesPage, TestsPage, CabinetLayout | `coursesApi.getAll` | GET | `/courses` | `title, page, size, sort` | `PageResponse<CourseDto>` |
| CabinetLayout, testsApi.getTest | `coursesApi.getById` | GET | `/courses/{id}` | `id` | `CourseDto` |
| CoursesPage | `coursesApi.create` | POST | `/courses` | `{ title, courseDescription }` | Созданный курс |
| coursesApi (доступно) | `coursesApi.update` | PUT | `/courses/{id}` | `{ title?, courseDescription? }` | Обновлённый курс |
| CoursesPage | `coursesApi.delete` | DELETE | `/courses/{id}` | `id` | Удаление курса |

### 1.3. Материалы

| UI / модуль | Frontend функция / вызов | Метод | Endpoint | Тело / параметры | Результат на фронте |
|---|---|---|---|---|---|
| MaterialsPage | `materialsApi.getByCourse` | GET | `/materials` | `courseId, page, size, sort` | `MaterialPage` |
| MaterialsPage | `materialsApi.getById` | GET | `/materials/{id}` | `id` | `MaterialResponse`, открытие `sourceUri` |
| MaterialsPage | `materialsApi.upload` | POST | `/materials/upload?courseId=...` | `FormData(file)` | Загруженный материал |
| MaterialsPage | `materialsApi.remove` | DELETE | `/materials/{id}` | `id` | Удаление материала |
| MaterialsPage | `materialsApi.rename` | PUT | `/materials/change/{id}` | `{ title }` | Переименованный материал |
| CoursesPage | прямой `apiClient.get` | GET | `/api/materials`* | `courseId, page, size` | Список материалов курса |
| CoursesPage | прямой `apiClient.post` | POST | `/api/materials/upload?courseId=...`* | `FormData(file)` | Загрузка материала |
| CoursesPage | прямой `apiClient.delete` | DELETE | `/api/materials/{id}`* | `id` | Удаление материала |
| CreateTestPage | прямой `apiClient.get` | GET | `/api/materials`* | `courseId, page, size` | Выбор материалов для генерации теста |

\* В коде указан путь с `/api/...` при `baseURL=/api`; требуется проверка фактического итогового URL.

### 1.4. Тесты и попытки

| UI / модуль | Frontend функция | Метод | Endpoint | Тело / параметры | Результат на фронте |
|---|---|---|---|---|---|
| TestsPage / testsApi | `testsApi.listAll` -> `fetchRows` | GET | `/tests` | `page, size, sort, courseId?` | Список тестов |
| CreateTestPage | `testsApi.create` | POST | `/tests` | `{ courseId, title, difficulty, amountQuestions?, materialIds }` | `testId` |
| TestsPage | `testsApi.remove` | DELETE | `/tests/{id}` | `id` | Удаление теста |
| TestQuestionPage, TestReviewPage | `testsApi.getTest` | GET | `/tests/{id}` | `id` | `TestDTO` |
| TestQuestionPage, TestReviewPage | `testsApi.getTest` | GET | `/tests/{id}/questions` | `id` | `QuestionResponse[]` |
| TestQuestionPage | `testsApi.submitAttempt` | POST | `/tests/{id}/attempts` | `{ answers: [...] }` | `attemptId` (202/async) |
| TestReviewPage | `testsApi.getReview` | GET | `/attempts/{id}` | `id` | `AttemptResponse`; `null` если ML ещё проверяет |
| CreateTestPage (альтернативный вызов) | прямой `apiClient.post` | POST | `/api/courses/{courseId}/tests/generate`* | `{ materialId, questionCount, difficulty }` | Ответ генерации, переход на `/tests` |

\* В `CreateTestPage.tsx` есть прямой вызов генерации через `/api/courses/.../tests/generate`; параллельно в `testsApi.create` используется `POST /tests`. Нужно подтвердить, какой контракт является актуальным.

## 2. Data Flow Diagram

### 2.1. Общий поток данных

```mermaid
flowchart LR
    User["Пользователь"] --> UI["React Page / Component"]
    UI -->|local state| UIState["useState/useMemo/useRef"]
    UI -->|auth actions| Store["Zustand authStore"]
    UI -->|domain calls| ApiModule["API module\n(auth/courses/tests/user/vk)"]
    UI -->|прямые вызовы| ApiClient["apiClient Axios"]
    Store --> ApiModule
    ApiModule --> ApiClient

    ApiClient --> ReqInt["Request interceptor\nдобавляет Bearer token"]
    ReqInt --> Backend["Backend REST API"]

    Backend --> RespInt["Response interceptor"]
    RespInt -->|200/201/...| UI
    RespInt -->|401 non-auth endpoint| Refresh["POST /auth/refresh"]
    Refresh -->|success| Retry["Повтор исходного запроса"]
    Retry --> Backend
    Refresh -->|fail| LogoutFlow["remove token\nredirect /login"]

    UI --> Draft["localStorage draftStore\nчерновик теста"]
    Draft --> UI
```

### 2.2. Поток авторизации (login/checkAuth/refresh)

```mermaid
sequenceDiagram
    participant U as User
    participant LP as LoginPage
    participant AS as authStore
    participant AA as api/auth.ts
    participant AC as apiClient
    participant BE as Backend

    U->>LP: Ввод email/password
    LP->>AS: login(email,password)
    AS->>AA: apiLogin()
    AA->>AC: POST /auth/login
    AC->>BE: /api/auth/login
    BE-->>AC: AuthResponse + accessToken
    AC-->>AA: response
    AA-->>AS: data
    AS->>AS: localStorage.setItem(accessToken)
    AS-->>LP: isAuthenticated=true
    LP->>LP: navigate(/courses)

    Note over AC,BE: При 401 на защищённом запросе
    AC->>BE: POST /auth/refresh
    BE-->>AC: new accessToken
    AC->>AC: retry original request
```

### 2.3. Поток материалов

```mermaid
flowchart TD
    U["Пользователь"] --> MP["MaterialsPage"]
    MP -->|выбор курса| CA["coursesApi.getAll"]
    MP -->|загрузка списка| MA1["GET /materials?courseId&page&size&sort"]
    MP -->|upload| MA2["POST /materials/upload?courseId"]
    MP -->|open| MA3["GET /materials/{id}"]
    MP -->|rename| MA4["PUT /materials/change/{id}"]
    MP -->|delete| MA5["DELETE /materials/{id}"]
    CA --> AC["apiClient /api"]
    MA1 --> AC
    MA2 --> AC
    MA3 --> AC
    MA4 --> AC
    MA5 --> AC
    AC --> BE["Backend materials/courses API"]
    BE --> MP
    MP --> UI["Таблица, фильтры, статусы, уведомления"]
```

### 2.4. Поток прохождения и проверки теста

```mermaid
flowchart TD
    U["Пользователь"] --> TL["TestsPage"]
    TL -->|listAll| TAPI["testsApi.listAll\nGET /tests (+course filter)"]
    TL -->|take| TQ["TestQuestionPage"]
    TQ -->|getTest| GT["GET /tests/{id}\nGET /tests/{id}/questions"]
    TQ -->|draft| LS["localStorage draftStore"]
    TQ -->|submit| SA["POST /tests/{id}/attempts"]
    SA --> AR["attemptId"]
    AR --> TR["TestReviewPage"]
    TR -->|poll/getReview| GA["GET /attempts/{id}"]
    GA -->|finishedAt == null| Wait["ML проверяет\nповторить позже"]
    Wait --> GA
    GA -->|готово| Review["Оценка, статусы, объяснения"]
```

## 3. Наблюдения по интеграции

- **Плюс:** централизованный Axios-клиент, единая обработка токена и refresh.
- **Плюс:** доменные API-модули есть для auth/courses/tests/user/vk.
- **Риск/техдолг:** смешение подходов — часть страниц вызывает `apiClient` напрямую, часть через API-модули.
- **Риск/техдолг:** возможный двойной `/api` в запросах материалов/генерации теста в некоторых страницах.
- **Риск/техдолг:** есть два потенциальных контракта создания/генерации теста (`POST /tests` и `POST /api/courses/{courseId}/tests/generate`) — требуется подтвердить актуальный.
- **Функциональные заглушки:** страницы Analytics/Results/Main пока не имеют реального data flow с бэкендом.
