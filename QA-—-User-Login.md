# QA — User Login

**TEST CASES АВТОРИЗАЦИЯ ПОЛЬЗОВАТЕЛЯ**

Java/Spring Boot backend • Python API automation • US-01

## 1. Цель и область

Документ описывает авторизацию, использование access token через Spring Security и обновление пары токенов с rotation. Access token действует 60 минут; после истечения клиент выполняет refresh flow.

## 2. Актуальные правила токенов

| **Параметр** | **Правило** |
| --- | --- |
| Auto-login после регистрации | Нет; наличие токенов в API-ответе не означает автоматический вход на frontend. |
| Токены после регистрации | Да: accessToken и refreshToken входят в AuthResponse. |
| Login | Возвращает новую AuthResponse с access/refresh tokens. |
| Refresh endpoint | POST /auth/refresh. |
| Refresh response | Возвращается новая пара accessToken и refreshToken. |
| Rotation | Да; старый refresh token после успешного refresh повторно использовать нельзя. |
| Access token TTL | 60 минут. |
| Истёкший access token | Защищённый запрос отклоняется Spring Security; клиент выполняет refresh и повторяет запрос. |
| Невалидный/отозванный refresh token | Автоматическое обновление невозможно; требуется повторная авторизация. |

## 3. API-контракт

| **Элемент** | **Значение** |
| --- | --- |
| Login endpoint | POST /auth/login |
| Login DTO | LoginRequest: email, password |
| Refresh endpoint | POST /auth/refresh |
| Refresh DTO | RefreshRequest: refreshToken |
| Response | AuthResponse: userId, email, firstName, lastName, accessToken, refreshToken |
| Protected endpoint | Любой endpoint, защищённый Spring Security; пример GET /courses |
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
| LOGIN-008 | Истёкший access token запускает refresh flow | P1 | Integration | После FE-клиента |
| LOGIN-009 | Невалидный refresh token | P0 | Security/API | Да |

### LOGIN-001 — Успешная авторизация

| **Предусловия** | Пользователь зарегистрирован; известны email/password. |
| --- | --- |
| **Приоритет** | P0 / Critical |
| **Endpoint** | POST /auth/login |

#### Шаги

Передать email пользователя.

Передать корректный пароль.

Отправить запрос.

Проверить AuthResponse.

#### Ожидаемый результат

Статус 200 OK, если иное не указано в OpenAPI.

Есть userId, email, firstName, lastName.

Есть accessToken и refreshToken.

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

Ответ не раскрывает существование пользователя.

### LOGIN-006 — Refresh возвращает новую пару

| **Приоритет** | P0 / Critical |
| --- | --- |
| **Endpoint** | POST /auth/refresh |

#### Шаги

Получить accessToken и refreshToken после login.

Сохранить старую пару.

Отправить refreshToken на /auth/refresh.

#### Ожидаемый результат

Ответ успешен.

Возвращаются новый accessToken и новый refreshToken.

Новый accessToken отличается от старого.

Новый refreshToken отличается от старого.

Срок нового accessToken — 60 минут.

### LOGIN-007 — Rotation refresh token

| **Приоритет** | P0 / Security |
| --- | --- |

#### Шаги

Выполнить refresh с действующим токеном.

Повторно отправить старый refreshToken.

#### Ожидаемый результат

Первый refresh успешен.

Старый refreshToken после rotation отклоняется.

Новая пара не выдаётся по старому токену.

### LOGIN-008 — Истёкший access token

| **Приоритет** | P1 |
| --- | --- |
| **Тип** | Integration; после реализации API-клиента |

#### Шаги

Выполнить запрос с истёкшим accessToken.

Получить ошибку авторизации.

Выполнить refresh по действующему refreshToken.

Повторить исходный запрос с новым accessToken.

#### Ожидаемый результат

Первый запрос отклонён Spring Security.

Refresh возвращает новую пару.

Повторный запрос успешен.

Пользователь не вводит email/password повторно.

### LOGIN-009 — Невалидный refresh token

| **Приоритет** | P0 / Security |
| --- | --- |

#### Шаги

Отправить пустой, повреждённый, истёкший или отозванный refreshToken.

#### Ожидаемый результат

400/401 согласно контракту.

Новая пара токенов не выдаётся.

При отозванном refresh требуется повторная авторизация.

## 6. Пример связанного API-автотеста

Пример приведён теоретически; фактический запуск выполняется после доступности backend и подтверждения OpenAPI.

login = await api_client.post( "/auth/login", json={ "email": user_email, "password": "Strong123!", }, ) assert login.status_code == 200 old = login.json() refresh = await api_client.post( "/auth/refresh", json={"refreshToken": old["refreshToken"]}, ) assert refresh.status_code == 200 new = refresh.json() assert new["accessToken"] != old["accessToken"] assert new["refreshToken"] != old["refreshToken"] old_refresh = await api_client.post( "/auth/refresh", json={"refreshToken": old["refreshToken"]}, ) assert old_refresh.status_code in (400, 401)

## 7. Критерии завершения

Login возвращает AuthResponse.

Access token принимается защищённым endpoint.

Refresh выдаёт новую пару токенов.

Старый refresh token после rotation недействителен.

Истёкший access token обрабатывается через refresh flow.

P0 пройден; Blocker/Critical отсутствуют.

## 8. Открытые вопросы

Подтвердить точные HTTP-коды и формат ошибок в Swagger/OpenAPI.

Уточнить context path: /auth/... или /api/auth/....

Тесты выполняются напрямую против backend, так как frontend и backend пока не соединены.

Не использовать реальные пароли, email и JWT в отчётах или логах.

Подтвердить точный endpoint Spring Security protected resource, например /courses.

Подтвердить формат ответа refresh: полный AuthResponse или отдельный token response.

Уточнить: автоматическое обновление выполняется frontend/API-клиентом после 401, а не самим Spring Security.

Невалидный refresh token нельзя обновить автоматически; требуется повторная авторизация.
