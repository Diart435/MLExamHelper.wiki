## 1. Краткий ответ

В системе **нет классического RBAC** с ролями `ADMIN`, `TEACHER`, `STUDENT`. Есть одна техническая роль `ROLE_USER`, которая выдаётся любому аутентифицированному пользователю. Реальное разграничение построено на **владении ресурсом (ownership)**:

- курс принадлежит пользователю: `courses.owner_id = users.user_id`;
- материал принадлежит курсу: `materials.course_id → courses.course_id`;
- тест принадлежит курсу: `tests.course_id → courses.course_id`;
- попытка принадлежит пользователю: `student_attempts.user_id = users.user_id`.

Главное правило:

> `user1` не может читать, изменять или удалять материалы, тесты и попытки `user2`. Чужой курс, материал и тест дают `403 Forbidden`; чужая попытка — `404 Not Found` (намеренная маскировка).

При этом есть **критический дефект**: `POST /api/tests` проверяет владение курсом `courseId`, но **не проверяет, что каждый `materialId` принадлежит этому курсу и пользователю**. Поэтому `user1` может сгенерировать тест по чужим материалам `user2`, если знает их UUID. Подробности — в разделе 8.1.

### 1.1. Ответ на вопрос «реализован ли RBAC»

| Вопрос | Ответ |
|---|---|
| Есть ли роли `ADMIN`/`TEACHER`/`STUDENT`? | Нет |
| Есть ли матрица «роль × ресурс»? | Формально нет; есть ownership-матрица «владелец / чужой / аноним» |
| Работает ли изоляция пользователей? | Да, для курсов, материалов, тестов, вопросов и попыток — за исключением дефекта `materialIds` |
| Можно ли назвать это RBAC? | Нет. Это **resource-level authorization на основе владения** (ownership-based access control), близкая к ABAC |
| Где принимается решение? | В сервисах (`CoursesService`, `MaterialsService`, `TestsService`, `AttemptsService`), а не в Spring Security |

---

## 2. Участники и роли

| Обозначение | Кто это | Роль / authority | Что может | Ограничения |
|---|---|---|---|---|
| **Anon** | без access-токена | нет | `POST /api/auth/register`, `/login`, `/refresh`, `/logout`, `/vk/callback`; Swagger; health | всё остальное → `401` |
| **Роль 1** | любой зарегистрированный пользователь | `ROLE_USER` | создавать свои курсы; читать/менять только свои ресурсы | нет доступа к чужим `owner_id` |
| **Пользователь 1 (`user1`)** | владелец ресурсов | `ROLE_USER` | полный CRUD своего курса и всего, что из него вытекает | — |
| **Пользователь 2 (`user2`)** | другой аутентифицированный | `ROLE_USER` | полный CRUD **своих** ресурсов | чужие ресурсы → `403`, чужие попытки → `404` |
| **VK-пользователь** | вход через VK ID | `ROLE_USER` | то же, что обычный пользователь | отдельной роли нет |
| **ML-сервис** | Python workers | нет HTTP-роли | читает/пишет `material_chunks`, меняет статусы, пишет вопросы и оценки | **не проходит Spring Security**; доступ к Redis/PostgreSQL/S3 |
| **Администратор** | — | **отсутствует** | — | эндпоинтов администрирования нет |

### 2.1. Почему `ROLE_USER` — не RBAC

`SecurityConfig` разрешает всё, кроме публичного списка, любому аутентифицированному запросу:

```java
.requestMatchers("/api/auth/**", "/actuator/health/**", "/v3/api-docs/**",
                 "/swagger-ui/**", "/swagger-ui.html").permitAll()
.anyRequest().authenticated()
```

`JwtAuthFilter` всегда выдаёт ровно одну authority:

```java
List.of(new SimpleGrantedAuthority("ROLE_USER"))
```

Проверок `hasRole(...)`/`hasAuthority(...)` в проекте нет. Значит, Spring Security отвечает только за **аутентификацию** (`401`), а **авторизация** целиком лежит на сервисах (`403`/`404`). Это архитектурно важно: любой новый эндпоинт, который забудет вызвать ownership-проверку, автоматически станет IDOR.

---

## 3. Цепочка владения

```mermaid
erDiagram
    USERS ||--o{ COURSES : "owner_id"
    USERS ||--o{ STUDENT_ATTEMPTS : "user_id"
    USERS ||--o{ REFRESH_TOKENS : "user_id"
    COURSES ||--o{ MATERIALS : "course_id"
    COURSES ||--o{ TESTS : "course_id"
    COURSES ||--o{ QUERY_TASKS : "course_id"
    MATERIALS ||--o{ MATERIAL_CHUNKS : "material_id"
    MATERIALS ||--o{ MATERIALS_TEST : "material_id"
    TESTS ||--o{ TEST_QUESTIONS : "test_id"
    TESTS ||--o{ MATERIALS_TEST : "test_id"
    TESTS ||--o{ STUDENT_ATTEMPTS : "test_id"
    STUDENT_ATTEMPTS ||--o{ ATTEMPT_ANSWERS : "attempt_id"
    TEST_QUESTIONS ||--o{ ATTEMPT_ANSWERS : "question_id"

    USERS {
        uuid user_id PK
        varchar email UK
        varchar password_hash
        varchar first_name
        varchar last_name
        varchar vk_id
    }
    COURSES {
        uuid course_id PK
        uuid owner_id FK
        varchar title
        text course_description
    }
    MATERIALS {
        uuid material_id PK
        uuid course_id FK
        uuid user_id
        varchar type_material
        varchar status_material
        text source_uri
    }
    TESTS {
        uuid test_id PK
        uuid course_id FK
        varchar status_test
        varchar difficulty
        varchar amount_questions
    }
    STUDENT_ATTEMPTS {
        uuid attempt_id PK
        uuid test_id FK
        uuid user_id FK
        numeric score_pct
        int grade
    }
```

Ключевые свойства:

- `materials.user_id` дублирует владельца, но **авторизация по нему не идёт** — только через `course_id → courses.owner_id`;
- `tests` не имеют `owner_id`, владелец вычисляется через курс;
- `attempt_answers` не имеют `user_id`, принадлежность вычисляется через `attempt_id → student_attempts.user_id`;
- `material_chunks` не имеют `user_id`, доступны ML напрямую;
- каскадные удаления: удаление пользователя → курсы → материалы/тесты → попытки; удаление курса → материалы/тесты.

---

## 4. Матрица «роль × ресурс»

Обозначения:

- **—** — нет доступа;
- **R** — чтение;
- **W** — запись (создание, изменение, удаление);
- **R/W** — чтение и запись;
- **служ.** — служебный доступ вне HTTP/RBAC (Redis, PostgreSQL, S3).

| Ресурс | Anon | Роль 1: `user1` (владелец) | Роль 1: `user2` (чужой) | ML-сервис | Админ |
|---|---|---|---|---|---|
| Свой профиль | — | R/W | R/W (свой) | — | — |
| Чужой профиль | — | — | — | — | — |
| Курсы | — | R/W (свои) | R/W (свои), чужие — | — | — |
| Материалы | — | R/W (свои) | R/W (свои), чужие — | R/W служ. (S3, `material_chunks`) | — |
| Тесты | — | R/W (свои) | R/W (свои), чужие — | W служ. (вопросы через результат) | — |
| Вопросы теста | — | R (свои, без `answer_key`) | — | W служ. | — |
| Попытки / результаты | — | R (свои) | R (свои), чужие — | W служ. (оценки) | — |
| `refresh_tokens` | — | — | — | — | — |
| Redis Streams | — | — | — | R/W служ. | — |
| Администрирование | — | — | — | — | — |

> «Чужие —» означает, что API возвращает `403` (курсы, материалы, тесты) или `404` (попытки). Это не «чтение с ограничениями», а полный отказ.

### 4.1. Матрица по операциям: аккаунт и аутентификация

**A** — владелец (`user1`), **B** — другой аутентифицированный (`user2`), **Anon** — без токена. В ячейках — ожидаемый HTTP-статус.

| Операция | Endpoint | A | B | Anon | Комментарий |
|---|---|---|---|---|---|
| Регистрация | `POST /api/auth/register` | `201` | `201` | `201` | публичный |
| Вход | `POST /api/auth/login` | `200` | `200` | `200` | публичный |
| Refresh | `POST /api/auth/refresh` | `200` | `200` | `401` | нужна cookie |
| Logout | `POST /api/auth/logout` | `204` | `204` | `401` | нужна cookie |
| VK callback | `POST /api/auth/vk/callback` | `200` | `200` | `200` | публичный, PKCE/state проверяет frontend |
| Свой профиль | `GET /api/user/me` | `200` | `200` | `401` | всегда текущий JWT-пользователь |
| Чужой профиль | — | — | — | — | **эндпоинта нет**, `userId` из тела не принимается |
| Сменить свои данные | `PUT /api/user/change/personal` | `204` | `204` | `401` | `userId` берётся из JWT |
| Сменить свой пароль | `PUT /api/user/change/password` | `204` | `204` | `401` | `userId` берётся из JWT |

> `B` не может «стать» `A` через эти эндпоинты: идентификатор пользователя нигде не передаётся в теле или path, только из подписанного JWT.

### 4.2. Курсы

| Операция | Endpoint | A (владелец курса) | B (чужой) | Anon | Где проверка |
|---|---|---|---|---|---|
| Создать курс | `POST /api/courses` | `201` | `201` | `401` | `owner_id = userId` |
| Список курсов | `GET /api/courses` | `200`, только свои | `200`, только свои | `401` | `findByOwnerId(userId)` |
| Курс по ID | `GET /api/courses/{id}` | `200` | `403` | `401` | `CoursesService.getById` |
| Обновить | `PUT /api/courses/{id}` | `200` | `403` | `401` | `ownerId.equals(userId)` |
| Удалить | `DELETE /api/courses/{id}` | `204` | `403` | `401` | `ownerId.equals(userId)` |

`B` не увидит курс `A` даже в списке: фильтрация идёт на уровне запроса к БД, а не на клиенте.

### 4.3. Материалы

| Операция | Endpoint | A (владелец курса) | B (чужой) | Anon | Где проверка |
|---|---|---|---|---|---|
| Загрузить в свой курс | `POST /api/materials/upload?courseId=A` | `201` | `403` | `401` | `MaterialsService.save` → `getDTOById(courseId,userId)` |
| Загрузить в чужой курс | `POST /api/materials/upload?courseId=B` | `403` | `403` | `401` | то же |
| Список материалов курса | `GET /api/materials?courseId=A` | `200` | `403` | `401` | `findByCourseId` |
| Материал по ID | `GET /api/materials/{id}` | `200` + presigned URL | `403` | `401` | `findById` → владение курсом |
| Переименовать | `PUT /api/materials/change/{id}` | `200` | `403` | `401` | `findById` |
| Удалить | `DELETE /api/materials/{id}` | `204` | `403` | `401` | `delete` |
| Массовое удаление | `DELETE /api/materials/bulk` | `204` | `403` | `401` | `deleteAll` проверяет каждый курс |
| Перенос | `POST /api/materials/move` | `200` | `403` | `401` | проверяются и источник, и цель |

Особенности:

- при bulk-удалении смешанного набора «свои + чужие» выбрасывается `403` и **ничего не удаляется** (одна транзакция);
- при переносе проверяются все исходные курсы и целевой курс;
- `sourceUri` в списке материалов равен `null`, поэтому S3-ключи чужих материалов через список не утекают;
- одиночный `GET /api/materials/{id}` возвращает **presigned URL на 15 минут**. Это capability-ссылка: если `A` передаст её `B`, `B` скачает файл без JWT. Формально это обход RBAC, но не через API, а через утечку ссылки.

### 4.4. Тесты и вопросы

| Операция | Endpoint | A (владелец курса) | B (чужой) | Anon | Где проверка |
|---|---|---|---|---|---|
| Создать тест | `POST /api/tests` | `201` | `201` (в свой курс) | `401` | проверяется только `courseId` |
| Список тестов | `GET /api/tests` | `200`, только свои | `200`, только свои | `401` | `findByCourseOwnerId(userId)` |
| Список по чужому курсу | `GET /api/tests?courseId=A` | `200` | `403` | `401` | `getDTOById(courseId,userId)` |
| Тест по ID | `GET /api/tests/{id}` | `200` | `403` | `401` | `TestsService.getById` → владение курсом |
| Вопросы теста | `GET /api/tests/{id}/questions` | `200` | `403` | `401` | `QuestionsService.getByTestId` |
| Удалить тест | `DELETE /api/tests/{id}` | `204` | `403` | `401` | `TestsService.delete` |
| Отправить попытку | `POST /api/tests/{id}/attempts` | `202` | `403` | `401` | `testService.getById` |

> **Важно:** тесты не являются общими. `B` не может пройти тест `A`, потому что `submit` сначала вызывает `testService.getById(testId, userId)`, а тот проверяет владение курсом. Это отличается от типовой LMS-модели «преподаватель создал — студент проходит»; здесь и создатель, и проходящий — один и тот же пользователь.

### 4.5. Попытки и результаты

| Операция | Endpoint | A (владелец попытки) | B (чужая попытка) | Anon | Где проверка |
|---|---|---|---|---|---|
| Получить попытку | `GET /api/attempts/{attemptId}` | `200` | `404` | `401` | `findById(...).filter(userId)` |
| Получить чужую попытку по ID теста | — | — | — | — | эндпоинта списка попыток нет |

`AttemptsService.get`:

```java
StudentAttempt attempt = attemptRepository.findById(attemptId)
        .filter(item -> item.getUserId().equals(userId))
        .orElseThrow(() -> new AttemptNotFoundException(attemptId));
```

Чужая попытка **неотличима от несуществующей** — это осознанная защита от перебора UUID. Для курсов/материалов/тестов выбран другой подход (`403`), который раскрывает факт существования ресурса.

---

## 5. Конкретный сценарий: `user1` и `user2`

| Шаг | Действие | `user1@example.test` | `user2@example.test` |
|---|---|---|---|
| 1 | Регистрация | `201` | `201` |
| 2 | `POST /api/courses` «Алгебра» | `201`, `courseId = C1` | `201`, `courseId = C2` |
| 3 | `POST /api/materials/upload?courseId=C1` | `201`, `materialId = M1` | — |
| 4 | `POST /api/materials/upload?courseId=C2` | — | `201`, `materialId = M2` |
| 5 | `GET /api/materials?courseId=C1` | `200`, видит `M1` | `403` |
| 6 | `GET /api/materials/{M1}` | `200` + URL | `403` |
| 7 | `DELETE /api/materials/{M1}` | `204` | `403` |
| 8 | `GET /api/courses/{C1}` | `200` | `403` |
| 9 | `POST /api/tests {courseId: C1, materialIds:[M1]}` | `201`, `testId = T1` | — |
| 10 | `POST /api/tests {courseId: C2, materialIds:[M2]}` | — | `201`, `testId = T2` |
| 11 | `GET /api/tests/{T1}` | `200` | `403` |
| 12 | `GET /api/tests/{T1}/questions` | `200` | `403` |
| 13 | `POST /api/tests/{T1}/attempts` | `202`, `attemptId = A1` | `403` |
| 14 | `GET /api/attempts/{A1}` | `200` | `404` |
| 15 | `DELETE /api/tests/{T1}` | `204` | `403` |
| 16 | `GET /api/materials/{M1}` после удаления теста | материал не удалён, `200` | `403` |
| 17 | `POST /api/tests {courseId: C1, materialIds:[M2]}` | **сейчас `201` — P0** | — |

**Вывод:** горизонтальная изоляция пользователей работает для чтения, изменения, удаления и прохождения. Исключение — шаг 17: `user1` может подставить `M2` в свой тест, и backend это примет.

---

## 6. Точки принуждения в коде

| Проверка | Класс/метод | Исключение | HTTP |
|---|---|---|---|
| Курс существует и принадлежит | `CoursesService.getById`, `update`, `delete` | `CourseNotFoundException` / `CourseForbiddenException` | `404` / `403` |
| Список курсов только свои | `CoursesService.search` → `findByOwnerId` | — | `200` |
| Материал принадлежит курсу пользователя | `MaterialsService.findById`, `delete`, `findByCourseId` | `FileForbiddenException` | `403` |
| Массовые операции | `MaterialsService.deleteAll`, `move` | `FileForbiddenException` | `403` |
| Тест принадлежит курсу пользователя | `TestsService.getById`, `delete` | `CourseForbiddenException` | `403` |
| Вопросы только по своему тесту | `QuestionsService.getByTestId` → `testService.getById` | `CourseForbiddenException` | `403` |
| Попытка только своя | `AttemptsService.get` → `filter(userId)` | `AttemptNotFoundException` | `404` |
| Попытка только по своему тесту | `AttemptsService.submit` → `testService.getById` | `CourseForbiddenException` | `403` |
| Пользователь только свой | `UserController` → `@AuthenticationPrincipal` | — | `401` при отсутствии JWT |
| `materialIds` принадлежат курсу | **отсутствует** | — | — |

---

## 7. Что проверяется, а что нет

### 7.1. Проверяется

- `courseId` при создании теста — через `courseService.getDTOById(courseId, userId)`;
- владение курсом при загрузке, чтении, переименовании, удалении, переносе и bulk-удалении материалов;
- владение курсом при чтении, удалении теста и получении вопросов;
- владение тестом при отправке попытки;
- владение попыткой при чтении результата;
- `userId` всегда берётся из `@AuthenticationPrincipal`, а не из тела запроса.

### 7.2. Не проверяется

- `materialIds` в `POST /api/tests` — ни существование, ни принадлежность курсу/пользователю;
- принадлежность `materialIds` к `courseId` (можно смешать материалы разных курсов);
- дубликаты `materialIds` (повтор UUID приведёт к нарушению PK в `materials_test` и `500`);
- отзыв access-токена при logout/смене пароля;
- доступ ML-сервиса к Redis/PostgreSQL/S3 (он вне RBAC);
- содержимое `material_chunks`, которые ML пишет напрямую.

---

## 8. Дефекты и ограничения модели

### 8.1. P0: `materialIds` в `POST /api/tests` не проверяются на владельца

`TestsService.create` проверяет только курс:

```java
CourseDTO course = courseService.getDTOById(request.getCourseId(), userId);
...
saveMaterialsTest(saved.getTestId(), request.getMaterialIds());
sendTestTask(saved, request.getMaterialIds());
```

Нет проверки, что каждый `materialId`:

1. существует;
2. принадлежит курсу `courseId`;
3. принадлежит пользователю `userId`.

Следствие: `user1` может отправить `materialIds = [M2]` (материал `user2`) в свой курс и получить тест, сгенерированный по чужому содержимому. UUID материалов не отдаются в списке чужих курсов, но их можно получить из логов, presigned URL, Postman-коллекций, утечек или перебором (UUID v4 — маловероятно, но доступ к `material_chunks`/S3 меняет картину).

**Рекомендация:** в `TestsService.create` загрузить материалы по ID и проверить `material.courseId == request.courseId` (и, для защиты от межкурсового смешивания, владение курсом). Иначе — `403`/`404`. Дополнительно дедуплицировать `materialIds` и проверять, что список не пуст.

### 8.2. P1: `403` раскрывает существование ресурса

Для курсов, материалов и тестов чужой существующий ресурс даёт `403`, а несуществующий — `404`. Это позволяет перебирать UUID и отличать «есть у кого-то» от «нет ни у кого». Для попыток это уже исправлено (`404`).

**Рекомендация:** либо везде `404` для чужих ресурсов, либо принять риск и задокументировать его как осознанный (удобство отладки).

### 8.3. P1: presigned URL — обходимая capability

`GET /api/materials/{id}` возвращает ссылку на S3, действующую 15 минут. Любой, кому она попала (history, referer, скриншот, лог), скачает файл без JWT. Это не дефект API, а свойство presigned URL.

**Рекомендация:** сократить TTL до 1–5 минут, не логировать URL, при необходимости — проксировать скачивание через backend с проверкой ownership.

### 8.4. P2: нет совместного доступа

Нельзя поделиться курсом, материалом или тестом с другим пользователем: любая попытка даёт `403`. Если продукту нужен сценарий «преподаватель → студент», потребуется новая модель (`course_members`, роли `OWNER`/`VIEWER`/`STUDENT`) и пересмотр всех проверок.

### 8.5. P2: ML-контур вне RBAC

ML-сервис пишет в `material_chunks`, а результаты генерации и проверки публикует в Redis; backend-listener'ы применяют их к `test_questions`, `attempt_answers` и статусам, не проходя Spring Security. Компрометация Redis или ML-сервиса позволяет подменить оценки и содержимое тестов. Это не RBAC-дефект backend, а граница доверия; меры — в `5.2-security-architecture.md`.

### 8.6. P2: удаление курса не чистит S3

Каскад БД удаляет материалы, но объекты в S3 остаются. Это не влияет на доступ через API (строки материалов удалены), но оставляет данные физически. С точки зрения приватности это нарушает ожидание «удалил курс — удалил данные».

### 8.7. P2: `materials.user_id` не используется для авторизации

Поле заполняется при загрузке, но все проверки идут через `course_id → courses.owner_id`. Если материал перенести в другой курс, `user_id` останется прежним; это не влияет на доступ, но создаёт расхождение между «владельцем материала» и «владельцем курса». При будущем шаринге это нужно унифицировать.

### 8.8. P3: нет административных ролей и аудита

Нет возможности заблокировать пользователя, посмотреть чужие ресурсы, назначить роль или увидеть журнал доступов. Для production-эксплуатации это ограничение, а не дефект текущего MVP.

---