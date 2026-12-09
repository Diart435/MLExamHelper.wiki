# QA — User Login

**TEST CASES АВТОРИЗАЦИЯ ПОЛЬЗОВАТЕЛЯ**

Java/Spring Boot API • React frontend • US-01

## 1. Цель и область

Документ описывает авторизацию, использование access token через Spring Security и обновление пары токенов с rotation. Access token действует 60 минут; после истечения клиент выполняет refresh flow.

## 2. Актуальные правила токенов

| **Параметр** | **Правило** |
| --- | --- |
| Auto-login после регистрации | Нет; наличие токенов в API-ответе не означает автоматический вход на frontend. |
| Токены после регистрации | AuthResponse содержит accessToken; refresh token передаётся в HttpOnly cookie refresh_token. |
| Login | Возвращает AuthResponse с accessToken; refresh token устанавливается в HttpOnly cookie. |
| Refresh endpoint | POST /api/auth/refresh. |
| Refresh response | Возвращается новый accessToken; refresh cookie ротируется. |
| Rotation | Да; старый refresh token после успешного refresh повторно использовать нельзя. |
| Access token TTL | 60 минут. |
| Refresh cookie TTL | 7 дней; HttpOnly. |
| Истёкший access token | API client вызывает refresh с cookie, сохраняет новый accessToken и повторяет запрос. |
| Невалидный/отозванный refresh token | Автоматическое обновление невозможно; требуется повторная авторизация. |

## 3. API-контракт

| **Элемент** | **Значение** |
| --- | --- |
| Login endpoint | POST /api/auth/login |
| Login DTO | LoginRequest: email, password |
| Refresh endpoint | POST /api/auth/refresh |
| Refresh DTO | Тело пустое; refresh token передаётся в HttpOnly cookie refresh_token |
| Response | AuthResponse body: userId, email, firstName, lastName, accessToken; refresh_token передаётся Set-Cookie |
| Protected endpoint | Любой endpoint, защищённый Spring Security; пример GET /api/courses |
| Access token TTL | 60 минут |
| Refresh rotation | Да; после refresh старый refresh token недействителен |

## 4. Тестовые данные

| **Поле** | **Значение / правило** |
| --- | --- |
| email | Email зарегистрированного пользователя. |
| password | Корректный пароль Strong123!. |
| wrong password | WrongPassword123!. |
| refresh token | Действующий, старый после rotation, повреждённый и истёкший токен. |

## 5. Реестр тест-кейсов

| **ID** | **Название** | **Приоритет** | **Тип** | **Авто** |
| --- | --- | --- | --- | --- |
| LOGIN-001 | Успешная авторизация | P0 | Positive/API | Да |
| LOGIN-002 | Доступ по accessToken через Spring Security | P0 | Security/API | Да |
| LOGIN-003 | Запрос без accessToken | P0 | Security/API | Да |
| LOGIN-004 | Неверный пароль | P0 | Negative/API | Да |
| LOGIN-005 | Несуществующий email | P0 | Negative/Security | Да |
| LOGIN-006 | Refresh возвращает новую пару токенов | P0 | Token/API | Да |
| LOGIN-007 | Старый refresh token отклоняется после rotation | P0 | Security/API | Да |
| LOGIN-008 | Истёкший access token запускает refresh flow | P1 | Integration | Да |
| LOGIN-009 | Невалидный refresh token | P0 | Security/API | Да |

### LOGIN-001 — Успешная авторизация

| **Предусловия** | Пользователь зарегистрирован; известны email/password. |
| --- | --- |
| **Приоритет** | P0 / Critical |
| **Endpoint** | POST /api/auth/login |

#### Шаги

Передать email пользователя.

Передать корректный пароль.

Отправить запрос.

Проверить AuthResponse.

#### Ожидаемый результат

Статус 200 OK, если иное не указано в OpenAPI.

Есть userId, email, firstName, lastName.

Есть accessToken в теле ответа и HttpOnly refresh_token cookie.

Токены непустые и соответствуют контракту.

Пароль отсутствует в response.

### LOGIN-002 — Access token разрешает защищённый запрос

| **Предусловия** | Есть accessToken после login. |
| --- | --- |
| **Приоритет** | P0 / Security |
| **Endpoint** | Spring Security protected endpoint, например GET /courses |

#### Шаги

Добавить Authorization: Bearer <accessToken>.

Вызвать защищённый endpoint.

#### Ожидаемый результат

Запрос успешен.

Spring Security принимает token.

Возвращаются данные только текущего пользователя.

### LOGIN-003 — Запрос без access token

| **Приоритет** | P0 / Security |
| --- | --- |

#### Шаги

Вызвать защищённый endpoint без заголовка Authorization.

#### Ожидаемый результат

401 Unauthorized.

Данные не возвращаются.

### LOGIN-004/005 — Неверные credentials

| **Приоритет** | P0 |
| --- | --- |

#### Шаги

Выполнить login с неверным паролем.

Выполнить login с неизвестным email.

#### Ожидаемый результат

401 Unauthorized в обоих сценариях.

Токены не выдаются.

Текущая реализация раскрывает наличие аккаунта: для неизвестного email и неверного пароля возвращаются разные сообщения. Сверка LOGIN-005: Fail.

### LOGIN-006 — Refresh возвращает новую пару

| **Приоритет** | P0 / Critical |
| --- | --- |
| **Endpoint** | POST /api/auth/refresh |

#### Шаги

Получить accessToken и refreshToken после login.

Сохранить старую пару.

Отправить POST /api/auth/refresh с refresh_token cookie, без refreshToken в теле.

#### Ожидаемый результат

Ответ успешен.

В теле ответа возвращается новый accessToken; в Set-Cookie устанавливается новая refresh_token cookie.

Новый accessToken отличается от старого.

Set-Cookie содержит новый refresh_token, отличный от старого.

Срок нового accessToken — 60 минут.

### LOGIN-007 — Rotation refresh token

| **Приоритет** | P0 / Security |
| --- | --- |

#### Шаги

Выполнить refresh с действующей refresh_token cookie.

Повторить запрос со старым значением cookie.

#### Ожидаемый результат

Первый refresh успешен.

Старый refreshToken после rotation отклоняется.

Повторный запрос со старым cookie отклоняется; новый accessToken не выдаётся.

### LOGIN-008 — Истёкший access token

| **Приоритет** | P1 |
| --- | --- |
| **Тип** | Integration; frontend API client реализован |

#### Шаги

Выполнить запрос с истёкшим accessToken.

Получить ошибку авторизации.

Выполнить refresh по действующему refreshToken.

Повторить исходный запрос с новым accessToken.

#### Ожидаемый результат

Первый запрос отклонён Spring Security.

Refresh возвращает новый accessToken в body и обновляет refresh_token cookie.

Повторный запрос успешен.

Пользователь не вводит email/password повторно.

### LOGIN-009 — Невалидный refresh token

| **Приоритет** | P0 / Security |
| --- | --- |

#### Шаги

Отправить запрос без refresh_token cookie, с повреждённой, истёкшей или отозванной cookie.

#### Ожидаемый результат

401 Unauthorized.

Новая пара токенов не выдаётся.

При отозванном refresh требуется повторная авторизация.

## 6. Пример связанного API-автотеста

Проверяется accessToken в теле ответа и ротация refresh_token cookie.

login = await api_client.post("/api/auth/login", json={"email": user_email, "password": "Strong123!"})
assert login.status_code == 200
old = login.json()
assert old["accessToken"]
assert "refreshToken" not in old
old_cookie = login.cookies["refresh_token"]
refresh = await api_client.post("/api/auth/refresh", cookies={"refresh_token": old_cookie})
assert refresh.status_code == 200
new = refresh.json()
new_cookie = refresh.cookies["refresh_token"]
assert new["accessToken"] != old["accessToken"]
assert new_cookie != old_cookie
old_refresh = await api_client.post("/api/auth/refresh", cookies={"refresh_token": old_cookie})
assert old_refresh.status_code == 401

## 7. Критерии завершения

Login возвращает AuthResponse.

Access token принимается защищённым endpoint.

Refresh выдаёт новую пару токенов.

Старый refresh token после rotation недействителен.

Истёкший access token обрабатывается через refresh flow.

LOGIN-005 не соответствует требованию не раскрывать наличие аккаунта; токен-контракт остальных кейсов исправлен по реализации.

## 8. Открытые вопросы

Устранить различие сообщений при неверном пароле и неизвестном email, чтобы не раскрывать наличие аккаунта.

Не включать пароли и JWT в отчёты.

## 6. Результаты сверки с текущей реализацией

| ID | Статус | Комментарий |
| --- | --- | --- |
| LOGIN-001 | Pass (сверка реализации) | Успешная авторизация соответствует API-контракту. |
| LOGIN-002 | Pass (сверка реализации) | Ошибка при неверном пароле обрабатывается. |
| LOGIN-003 | Pass (сверка реализации) | Неизвестный адрес отклоняется. |
| LOGIN-004 | Pass (сверка реализации) | Проверки обязательных и некорректных значений соответствуют реализации. |
| LOGIN-005 | Failed (сверка реализации) | Ответы для неизвестного email и неверного пароля различаются и раскрывают наличие учётной записи. |
| LOGIN-006 | Pass (сверка реализации) | Успешный ответ содержит accessToken; refresh token передаётся HttpOnly cookie. |
| LOGIN-007 | Pass (сверка реализации) | Refresh использует cookie, ротирует refresh token и возвращает accessToken. |
| LOGIN-008 | Pass (сверка реализации) | Клиент повторяет запрос после обновления access token. |
| LOGIN-009 | Pass (сверка реализации) | Выход очищает клиентскую сессию. |
