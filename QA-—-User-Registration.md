# QA — User Registration

**TEST CASES РЕГИСТРАЦИЯ ПОЛЬЗОВАТЕЛЯ**

Java/Spring Boot backend • Python API automation • US-01

| **Документ** | Регистрация пользователя |
| --- | --- |
| **User Story** | US-01 |
| **Endpoint** | POST /auth/register |
| **Token behavior** | Токены возвращаются; auto-login отсутствует |
| **Автоматизация** | Python + pytest + httpx |

## 1. Цель и область

Документ описывает регистрацию пользователя с учётом обновлённых правил: auto-login после регистрации не выполняется, но API возвращает accessToken и refreshToken. Frontend и backend пока не соединены, поэтому UI-проверка auto-login отмечена как отложенная.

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
| Request DTO | RegisterRequest: email, password, firstName, lastName |
| Endpoint | POST /auth/register |
| Response | AuthResponse: userId, email, firstName, lastName, accessToken, refreshToken |
| Success status | Ожидаемо 201 Created; окончательно подтвердить в OpenAPI |
| Frontend behavior | После регистрации auto-login не выполняется; UI не переводит пользователя в защищённую область автоматически. |

## 4. Тестовые данные

| **Поле** | **Значение / правило** |
| --- | --- |
| email | Уникальный qa.<timestamp>@example.test; @Email; @NotBlank. |
| password | Strong123!; @NotBlank; 8–20 символов. |
| firstName | Иван; @NotBlank; максимум 100 символов. |
| lastName | Иванов; @NotBlank; максимум 100 символов. |

## 5. Реестр тест-кейсов

| **ID** | **Название** | **Приоритет** | **Тип** | **Авто** |
| --- | --- | --- | --- | --- |
| REG-001 | Успешная регистрация с выдачей токенов | P0 | Positive/API | Да |
| REG-002 | Отсутствие auto-login после регистрации | P0 | Integration/UI | После интеграции FE |
| REG-003 | Существующий email | P0 | Negative/API | Да |
| REG-004 | Некорректный email | P1 | Validation/API | Да |
| REG-005 | Пароль вне диапазона 8–20 | P1 | Boundary/API | Да |
| REG-006 | Пустые имя/фамилия | P1 | Validation/API | Да |
| REG-007 | Имя/фамилия длиннее 100 | P1 | Boundary/API | Да |
| REG-008 | AuthResponse без секретных полей | P0 | Security/API | Да |

### REG-001 — Регистрация возвращает токены без auto-login

| **Предусловия** | Пользователь с уникальным email отсутствует; backend доступен. |
| --- | --- |
| **Приоритет** | P0 / Critical |
| **Endpoint** | POST /auth/register |

#### Шаги

Отправить RegisterRequest с email, password, firstName и lastName.

Проверить HTTP status.

Проверить AuthResponse.

Проверить, что frontend не переводит пользователя в авторизованное состояние автоматически.

#### Ожидаемый результат

Пользователь создан.

Возвращается согласованный успешный статус, ожидаемо 201.

Есть userId, email, firstName, lastName, accessToken и refreshToken.

Пароль и passwordHash отсутствуют.

UI не выполняет auto-login; API-тест проверяет только выдачу токенов, UI-проверка выполняется после интеграции FE/BE.

### REG-002 — Auto-login после регистрации не выполняется

| **Предусловия** | Frontend и backend соединены; регистрация успешна. |
| --- | --- |
| **Приоритет** | P0 |
| **Тип** | UI/Integration |

#### Шаги

Открыть страницу регистрации.

Заполнить валидные данные.

Нажать кнопку регистрации.

Проверить маршрут и состояние авторизации.

#### Ожидаемый результат

Регистрация успешна.

Пользователь не переводится автоматически на защищённую страницу.

Открывается login или показывается согласованное сообщение о необходимости входа.

Поведение соответствует UX-контракту.

### REG-003 — Существующий email

| **Приоритет** | P0 / Critical |
| --- | --- |

#### Шаги

Зарегистрировать пользователя.

Повторить регистрацию с тем же email.

#### Ожидаемый результат

Второй запрос отклоняется, обычно 409 Conflict.

Новая запись не создаётся.

Токены не выдаются в ошибочном ответе.

### REG-004/005/006/007 — Валидация полей

| **Приоритет** | P1 |
| --- | --- |
| **Правила** | Email @Email/@NotBlank; password 8–20; firstName/lastName @NotBlank/max 100. |

#### Шаги

Проверить пустой/неверный email.

Проверить пароль длиной 7 и 21 символ.

Проверить пустые имя и фамилию.

Проверить длину имени/фамилии 101 символ.

#### Ожидаемый результат

Каждый невалидный запрос возвращает 400/422 согласно OpenAPI.

Пользователь не создаётся.

Токены не выдаются.

### REG-008 — AuthResponse не содержит секретные поля

| **Приоритет** | P0 / Security |
| --- | --- |

#### Шаги

Выполнить успешную регистрацию.

Проверить response body и логи теста.

#### Ожидаемый результат

Нет password, passwordHash, passwordConfirm.

accessToken и refreshToken присутствуют только в предназначенных полях.

Секреты не сохраняются в отчёте в открытом виде.

## 6. Пример связанного API-автотеста

Пример приведён теоретически; фактический запуск выполняется после доступности backend и подтверждения OpenAPI.

response = await api_client.post( "/auth/register", json={ "email": unique_email, "password": "Strong123!", "firstName": "Иван", "lastName": "Иванов", }, ) assert response.status_code in (200, 201) body = response.json() assert body["userId"] assert body["accessToken"] assert body["refreshToken"] assert "password" not in body assert "passwordHash" not in body

## 7. Критерии завершения

Подтвердить HTTP-код регистрации и OpenAPI.

Тест REG-001 проходит напрямую против backend.

REG-002 auto-login выполняется после интеграции frontend/backend.

Access/refresh tokens присутствуют в AuthResponse.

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
