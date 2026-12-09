# Архитектура фронтенда

## 1. Обзор

Фронтенд проекта `tp_ivt_team5_2026` — SPA-приложение на React + TypeScript, собираемое Vite. Приложение отвечает за авторизацию, работу с курсами, материалами, тестами, настройками профиля и просмотр результатов/аналитики.

### Технологический стек

| Слой | Технология | Назначение |
|---|---|---|
| UI | React 19 | Компонентный интерфейс |
| Язык | TypeScript | Типизация |
| Сборка | Vite 8 | Dev-сервер и production build |
| Маршрутизация | React Router DOM 7 | Клиентский роутинг, protected routes, nested routes |
| Состояние | Zustand 5 | Глобальное состояние авторизации |
| HTTP | Axios | API-клиент, interceptors, refresh токена |
| Стили | CSS + Tailwind CSS 4 | Стили страниц/компонентов, utility-классы |
| Качество | ESLint, typescript-eslint | Линтинг и проверка типов |

## 2. Архитектурная схема

```mermaid
flowchart TB
    subgraph Browser["Браузер"]
        Entry["main.tsx\ncreateRoot + StrictMode"]
        App["App.tsx\nBrowserRouter + Routes"]
        PR["ProtectedRoute\ncheckAuth + guard"]
        Layout["CabinetLayout\nSidebar + Header + Outlet"]
        Pages["Pages\nLogin/Register/Courses/Materials/Tests/..."]
        Store["Zustand authStore\nuser, token, auth state"]
        API["API Layer\napi/*.ts"]
        Client["apiClient (Axios)\nbaseURL=/api\nBearer token\n401 refresh"]
        Utils["Utils\npkce, normalizeAnswer, useQuestionIndex"]
    end

    subgraph Backend["Backend API"]
        Auth["/api/auth/*"]
        User["/api/user/*"]
        Courses["/api/courses/*"]
        Materials["/api/materials/*"]
        Tests["/api/tests/*, /api/attempts/*"]
    end

    Entry --> App
    App --> PR
    PR --> Layout
    Layout --> Pages
    App --> Pages
    Pages --> Store
    Pages --> API
    Layout --> Store
    Layout --> API
    Store --> API
    API --> Client
    Client --> Auth
    Client --> User
    Client --> Courses
    Client --> Materials
    Client --> Tests
    Pages --> Utils
    API --> Utils
```

### Ключевые архитектурные решения

1. **Единая точка HTTP-доступа** — все запросы проходят через `src/api/client.ts` (Axios instance).
2. **Аутентификация через access/refresh** — access token хранится в `localStorage`; при 401 interceptor пытается выполнить `POST /auth/refresh`, затем повторяет исходный запрос.
3. **Защита приватных маршрутов** — `ProtectedRoute` проверяет `isInitialized/isAuthenticated` и вызывает `checkAuth()` до отображения кабинета.
4. **Общий layout кабинета** — `CabinetLayout` содержит сайдбар, шапку, logout и `Outlet` для страниц кабинета.
5. **Глобальное состояние только для auth** — Zustand хранит данные пользователя и статус авторизации; остальное состояние преимущественно локальное в страницах.
6. **Локальный черновик прохождения теста** — `testsApi` сохраняет ответы/отметки в `localStorage` (`draftStore`) до отправки попытки.

## 3. Дерево компонентов

```mermaid
flowchart TD
    Main["main.tsx"] --> App["App.tsx"]
    App --> Router["BrowserRouter"]
    Router --> Routes["Routes"]

    Routes --> Login["/login\nLoginPage"]
    Routes --> MainReg["/main-register\nMainRegistrationPage"]
    Routes --> Reg["/register\nRegisterPage"]
    Routes --> Welcome["/welcome\nWelcomePage"]
    Routes --> VK["/auth/vk/callback\nVkCallbackPage"]
    Routes --> Root["/\nNavigate -> /menu"]

    Routes --> Protected["ProtectedRoute"]
    Protected --> Cabinet["CabinetLayout"]
    Cabinet --> Outlet["Outlet"]

    Outlet --> Menu["/menu\nMainPage"]
    Outlet --> Settings["/menu/settings\nSettingsPage"]
    Outlet --> Courses["/courses\nCoursesPage"]
    Outlet --> Materials["/materials\nMaterialsPage"]
    Outlet --> CourseMaterials["/courses/:courseId/materials\nMaterialsPage"]
    Outlet --> Tests["/tests\nTestsPage"]
    Outlet --> TestTake["/tests/:testId/take\nTestQuestionPage"]
    Outlet --> AttemptReview["/attempts/:attemptId/review\nTestReviewPage"]
    Outlet --> Results["/results\nResultsPage"]
    Outlet --> Analytics["/analytics\nAnalyticsPage"]
    Outlet --> CreateTest["/courses/:courseId/tests/create\nCreateTestPage"]
```

### Примечания по дереву

- `CabinetLayout` — общий контейнер для всех защищённых страниц.
- `MaterialsPage` используется в двух маршрутах: общий `/materials` и контекст курса `/courses/:courseId/materials`.
- Страницы `ResultsPage`, `AnalyticsPage`, `MainPage` в текущем состоянии являются заглушками/минимальными экранами.
- В `src/assets` есть `WelcomePage.tsx/css`, но рабочий маршрут использует `src/pages/WelcomePage.tsx`.

## 4. Диаграмма модулей и зависимостей

```mermaid
flowchart LR
    subgraph Entry["Entry"]
        main["main.tsx"]
        app["App.tsx"]
    end

    subgraph Components["Components"]
        layout["components/CabinetLayout.tsx"]
    end

    subgraph Pages["Pages"]
        pAuth["Login/Register/MainRegistration/VkCallback"]
        pCab["Courses/Materials/Tests/CreateTest/TestQuestion/TestReview/Settings"]
        pStub["MainPage/Results/Analytics/Welcome"]
    end

    subgraph State["State"]
        authStore["store/authStore.ts"]
    end

    subgraph Api["API"]
        client["api/client.ts"]
        authApi["api/auth.ts"]
        userApi["api/user.ts"]
        vkApi["api/vkAuth.ts"]
        coursesApi["api/courses.ts"]
        testsApi["api/tests.ts"]
    end

    subgraph Utils["Utils"]
        pkce["utils/pkce.ts"]
        normalize["utils/normalizeAnswer.ts"]
        qIndex["utils/useQuestionIndex.ts"]
    end

    main --> app
    app --> layout
    app --> Pages
    layout --> authStore
    layout --> coursesApi

    pAuth --> authStore
    pAuth --> vkApi
    pCab --> authStore
    pCab --> coursesApi
    pCab --> testsApi
    pCab --> client
    pCab --> userApi

    authStore --> authApi
    authStore --> userApi
    authApi --> client
    userApi --> client
    vkApi --> client
    vkApi --> pkce
    coursesApi --> client
    testsApi --> client
    testsApi --> coursesApi
    testsApi --> normalize
```

## 5. Структура frontend/src

| Путь | Ответственность |
|---|---|
| `src/main.tsx` | Точка входа React |
| `src/App.tsx` | Маршруты, `ProtectedRoute` |
| `src/components/` | Общие компоненты кабинета |
| `src/pages/` | Страницы маршрутов |
| `src/api/` | API-модули и Axios client |
| `src/store/` | Глобальное состояние Zustand |
| `src/utils/` | Вспомогательные утилиты |
| `src/assets/` | Статические ресурсы/наследованные файлы |

## 6. Ограничения и зоны роста

- Часть страниц кабинета пока заглушки (`/results`, `/analytics`, `/menu`).
- В `MaterialsPage` кнопка переноса пока заглушка; в `testsApi` уже есть клиентский контракт переноса/попыток тестов, но покрытие UI неравномерное.
- Логика некоторых страниц обращается к API напрямую через `apiClient`, а не только через доменные API-модули — это усложняет единообразие.
- Есть признаки наследования/дублирования (`assets/WelcomePage.*`, несколько CSS для тестов), что стоит учесть при дальнейшем рефакторинге.
