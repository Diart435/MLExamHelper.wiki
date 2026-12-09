# QA — User Registration

**TEST CASES РЕГИСТРАЦИЯ ПОЛЬЗОВАТЕЛЯ**

Java/Spring Boot API • React frontend • US-01

| **Документ** | Регистрация пользователя |
| --- | --- |
| **User Story** | US-01 |
| **Endpoint** | POST /api/auth/register |
| **Token behavior** | accessToken — в теле ответа; refresh token — в HttpOnly cookie; текущий UI выполняет auto-login |
| **Автоматизация** | Python + pytest + httpx |

## 1. Цель и область

Документ описывает двухшаговую регистрацию через /main-register и /register, POST /api/auth/register, выдачу access token в теле ответа и refresh token через HttpOnly cookie. Требование QA — не выполнять auto-login после регистрации; текущая реализация ему противоречит.

## 2. Актуальные правила токенов

| **Параметр** | **Правило** |
| --- | --- |
| Auto-login после регистрации | Нет; наличие токенов в API-ответе не означает автоматический вход на frontend. |
| Токены после регистрации | В AuthResponse есть accessToken; refresh token передаётся в HttpOnly cookie refresh_token. |
| Login | Возвращает AuthResponse с accessToken; refresh token устанавливается в HttpOnly cookie. |
| Refresh endpoint | POST /api/auth/refresh; refresh token читается из cookie. |
| Refresh response | Возвращается новый accessToken; refresh token обновляется в cookie. |
| Rotation | Да; после успешного refresh старый refresh token отзывается. |
| Access token TTL | 60 минут. |
| Refresh cookie TTL | 7 дней; HttpOnly. |
| Истёкший access token | Клиент на 401 вызывает POST /api/auth/refresh с refresh_token cookie, сохраняет новый accessToken и повторяет запрос. |
| Невалидный/отозванный refresh token | Refresh отклоняется; требуется повторная авторизация. |

## 3. API-контракт

| **Элемент** | **Значение** |
| --- | --- |
| Request DTO | RegisterRequest: email, password, firstName, lastName |
| Endpoint | POST /api/auth/register |
| Response | AuthResponse body: userId, email, firstName, lastName, accessToken; refresh_token — Set-Cookie |
| Success status | 201 Created (AuthController) |
| Frontend behavior | Требование: auto-login после регистрации не выполняется. Текущая реализация вызывает authStore.register и переводит пользователя в /menu; это расхождение отмечено в REG-001/002. |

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
| REG-002 | Отсутствие auto-login после регистрации | P0 | Integration/UI | Да |
| REG-003 | Существующий email | P0 | Negative/API | Да |
| REG-004 | Некорректный email | P1 | Validation/API | Да |
| REG-005 | Пароль вне диапазона 8–20 | P1 | Boundary/API | Да |
| REG-006 | Пустые имя/фамилия | P1 | Validation/API | Да |
| REG-007 | Имя/фамилия длиннее 100 | P1 | Boundary/API | Да |
| REG-008 | AuthResponse без секретных полей | P0 | Security/API | Да |

### REG-001 — Успешная регистрация и проверка поведения после регистрации

| **Предусловия** | Пользователь с уникальным email отсутствует; backend доступен. |
| --- | --- |
| **Приоритет** | P0 / Critical |
| **Endpoint** | POST /api/auth/register |

#### Шаги

Отправить RegisterRequest с email, password, firstName и lastName.

Проверить HTTP status.

Проверить AuthResponse.

Проверить, что frontend не переводит пользователя в авторизованное состояние автоматически.

#### Ожидаемый результат

Пользователь создан.

Возвращается согласованный успешный статус, ожидаемо 201.

Есть userId, email, firstName, lastName и accessToken в теле. Refresh token приходит только в Set-Cookie: refresh_token; поля refreshToken в AuthResponse нет.

Пароль и passwordHash отсутствуют.

Требование: UI не выполняет auto-login. По текущему коду authStore.register сохраняет accessToken и устанавливает isAuthenticated=true, после чего RegisterPage переводит пользователя в /menu. Результат сверки с требованием: Fail.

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

Ожидаемое требованием поведение: пользователь не переводится автоматически на защищённую страницу. Текущий код сохраняет accessToken, устанавливает авторизацию и направляет пользователя в /menu. Результат сверки: Fail.

Открывается login или показывается согласованное сообщение о необходимости входа.

Поведение соответствует UX-контракту.

### REG-003 — Существующий email

| **Приоритет** | P0 / Critical |
| --- | --- |

#### Шаги

Зарегистрировать пользователя.

Повторить регистрацию с тем же email.

#### Ожидаемый результат

Второй запрос отклоняется с 409 Conflict.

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

Каждый невалидный запрос возвращает 400 Bad Request.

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

accessToken находится в теле ответа; refresh token устанавливается в HttpOnly cookie и отсутствует в теле AuthResponse.

Секреты не сохраняются в отчёте в открытом виде.

## 6. Пример связанного API-автотеста

Пример проверяет контракт backend: 201, поля тела ответа и refresh_token cookie.

response = await api_client.post( "/api/auth/register", json={ "email": unique_email, "password": "Strong123!", "firstName": "Иван", "lastName": "Иванов", }, ) assert response.status_code == 201 body = response.json() assert body["userId"] assert body["accessToken"] assert "refreshToken" not in body
assert "refresh_token=" in response.headers["set-cookie"] assert "password" not in body assert "passwordHash" not in body

## 7. Критерии завершения

Проверить POST /api/auth/register: 201 Created, accessToken в теле, refresh_token в Set-Cookie.

Тест API-часть REG-001 соответствует контракту backend; UI-часть расходится с требованием auto-login.

REG-002 должен пройти после исправления auto-login согласно требованию. Текущая реализация расходится с ожидаемым поведением.

accessToken присутствует в AuthResponse; refresh token передаётся cookie.

Регистрационные API-ожидания соответствуют контракту; UI-поведение auto-login остаётся несоответствием, отмеченным в REG-001/002.

## 8. Открытые вопросы

Проверить одинаковые сообщения API при неверном пароле и неизвестном email, чтобы не раскрывать наличие аккаунта.

Не включать пароли и JWT в отчёты.

## Результаты сверки с текущей реализацией

| ID | Статус | Комментарий |
| --- | --- | --- |
| REG-001 | Failed (сверка реализации) | После регистрации интерфейс автоматически авторизует пользователя и перенаправляет на /menu, что противоречит ожидаемому отсутствию автологина. |
| REG-002 | Failed (сверка реализации) | Состояние авторизации сохраняется после успешной регистрации. |
| REG-003 | Pass (сверка реализации) | Валидные данные регистрации принимаются; API возвращает HTTP 201. |
| REG-004 | Pass (сверка реализации) | Невалидные и пропущенные поля отклоняются проверками API. |
| REG-005 | Pass (сверка реализации) | Дубликат email отклоняется с HTTP 409. |
| REG-006 | Pass (сверка реализации) | Пароль и его хеш не возвращаются клиенту. |
| REG-007 | Pass (сверка реализации) | Access token возвращается в ответе, refresh token устанавливается в HttpOnly cookie. |
| REG-008 | Pass (сверка реализации) | После регистрации ответ не раскрывает пароль или его хеш. |
