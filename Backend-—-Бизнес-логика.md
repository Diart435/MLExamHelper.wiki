# Backend — Бизнес-логика

## Диаграммы активности

### 1. Аутентификация и выпуск токенов

![image-20261130-150447984.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img01.png)

**Refresh и logout**

![image-20261130-150612882.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img02.png)

**Вход через VK ID**

![image-20261130-150721367.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img03.png)

### 2. Загрузка и индексация материала

![image-20261130-151042589.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img04.png)

Особенности:

Тип файла определяется **по содержимому**, а не по расширению или Content-Type.

В БД materials.source_uri хранится **ключ S3**, а не URL. Публичная ссылка

генерируется на чтение (GET /api/materials/{id}), живёт 15 минут.

Успешная индексация сама по себе не создаёт вопросы — только material_chunks.

### 3. Генерация теста

Error: Parse error on line 2: ...POST /api/tests<br/>{courseId, title, ma -----------------------^ Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'DIAMOND_START'

Особенности:

Размер теста выбирает **ML-планировщик**, backend только записывает фактическое

len(questions) в tests.amount_questions.

Повторная доставка сообщения идемпотентна: если тест уже не creating, результат

игнорируется (без исключения и без повторной записи вопросов).

source_chunk_id — «мягкая» ссылка: если чанк не найден, вопрос сохраняется с

NULL (groundedness теряется, но тест не ломается).

При ошибке валидации тест переводится в error, а не удаляется.

### 4. Сдача и проверка попытки

Error: Parse error on line 2: ... A([POST /api/tests/{testId}/attempts]) -----------------------^ Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'DIAMOND_START'

**Опрос результата**

Error: Parse error on line 2: ...([GET /api/attempts/{attemptId}]) --> B[ -----------------------^ Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'DIAMOND_START'

## State machines

Жизненные циклы сущностей backend. Состояния хранятся в enum-колонках БД и меняются строго через сервисы. Для каждой машины приведены диаграмма, таблица переходов и источник события.

### 1. Материал — materials.status_material

**Enum:** materials.enums.StatusMaterial → processing, ready, error.

![image-20261130-151736465.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img05.png)

| Из | В | Триггер | Где в коде |
| --- | --- | --- | --- |
| — | processing | Загрузка файла | MaterialsService.save |
| processing | ready | Успешная индексация ML | ProcessingMaterialListener → MaterialsService.changeStatus |
| processing | error | Ошибка индексации ML | ProcessingMaterialListener → MaterialsService.changeStatus |
| ready | ready | Rename / Move | MaterialsService.changeFileName, move |
| любое | — | Удаление материала (каскад из курса или явное) | MaterialsService.delete, deleteAll |

Особенности:

В DDL (001-initial-schema.sql) у колонки стоит DEFAULT 'queued', но в enum

QUEUED отсутствует. Backend всегда явно пишет processing при вставке, поэтому

значение queued на практике не появляется. Это исторический артефакт — при

чтении строки с queued StatusMaterial.fromValue бросит исключение.

Статус меняет только listener. HTTP-ручки статус не редактируют.

Ошибка индексации **не удаляет** материал: файл остаётся в S3, строку можно

переиндексировать.

### 2. Тест — tests.status_test

**Enum:** tests.enums.TestStatus → creating, created, passed, error.

![image-20261130-151818050.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img06.png)

| Из | В | Триггер | Где в коде |
| --- | --- | --- | --- |
| — | creating | Создание теста | TestsService.create |
| creating | created | Валидный результат ML | CreateTestResultService.apply |
| creating | error | Явная ошибка ML | CreateTestResultService.applyError |
| creating | error | Ошибка валидации вопросов | CreateTestResultService.apply → markError |
| created | passed | — | **Не реализовано** (значение enum не используется) |
| любое | — | Удаление теста | TestsService.delete |

Правила перехода в created:

test_id обязателен.

Строка tests блокируется SELECT ... FOR UPDATE.

Если статус уже не creating — результат игнорируется (идемпотентность).

test.questions непустой; id вопросов уникальны и образуют непрерывный ряд

1..N.

Для single_choice / multi_choice — минимум 2 варианта и корректные

answer_key.correct_index / correct_indexes.

answer_key обязателен для всех типов.

source_chunk_id существует в material_chunks, иначе обнуляется.

Только после этого: INSERT test_questions, tests.amount_questions = N,

status_test = created, query_tasks.status_task = finished.

Следствия:

Из creating тест **не может** вернуться в creating повторно — только новый тест.

error — терминальное состояние для автоматики: повторной попытки генерации нет.

Удаление курса каскадно удаляет тесты (ON DELETE CASCADE).

### 3. Задача ML — query_tasks.status_task

**Enum:** messaging.enums.StatusTask → processing, finished, error.

![image-20261130-151834434.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img07.png)

| Из | В | Триггер | Где в коде |
| --- | --- | --- | --- |
| — | processing | Постановка задачи генерации теста | RedisProducer.publishCreateTest → TasksService.create |
| processing | finished | Успешное применение результата | CreateTestResultService.apply |
| processing | error | Ошибка ML / валидации | CreateTestResultService.applyError / markError |
| любое | finished | Перегрузка changeStatus(taskId) | TasksService.changeStatus |

Особенности:

query_tasks создаётся **только** для create-test. Для ingest и grade-test

отдельной строки задачи нет — корреляция идёт по material_id / attempt_id.

query_tasks связан с tests и courses через ON DELETE CASCADE: удаление

теста или курса удаляет историю задач.

Связь задачи с материалами — query_tasks_materials (task_id, material_id),

но текущий RedisProducer её **не заполняет** (материалы передаются только в

payload). Таблица существует для полноты модели/будущего использования.

finished_at в TasksService не проставляется — колонка остаётся NULL.

### 4. Попытка студента — student_attempts

Отдельного enum нет. Состояние выводится из finished_at и отдаётся в API как processing / finished.

![image-20261130-151855667.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img08.png)

| Из | В | Триггер | Где в коде |
| --- | --- | --- | --- |
| — | processing | Сдача попытки | AttemptsService.submit |
| processing | finished | Применение результата ML | GradeTestResultService.apply |
| finished | — | Чтение результата | AttemptsService.get |

Правила:

Создать попытку можно только для теста в статусе created; иначе

TestNotReadyException (HTTP 409).

Пока finished_at IS NULL, API отдаёт status = processing, а score_pct,

grade и оценки ответов — null.

Ошибка от ML (error != null) **не меняет** попытку: она навсегда остаётся

processing. Повторной постановки задачи нет — это известное ограничение.

Повторная доставка успешного результата перезаписывает поля (идемпотентно по

значениям), т.к. отдельного статуса «оценено» нет.

#### Связанная машина: ответ попытки — attempt_answers

![image-20261130-151915735.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img09.png)

| Поле | До проверки | После проверки |
| --- | --- | --- |
| student_answer | заполнен | не меняется |
| is_correct | NULL (колонка nullable с v4.1) | из ML или score >= 0.5 |
| correct_answer | NULL | из ML или question.answer_key |
| score | NULL | 0.00..1.00 |
| feedback | NULL | текст от LLM |

Уникальность (attempt_id, question_id) гарантирует, что повторная сдача того же вопроса в рамках попытки невозможна.

### 5. Refresh-токен — refresh_tokens

![image-20261130-151927951.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81-%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/img10.png)

| Из | В | Триггер | Где в коде |
| --- | --- | --- | --- |
| — | active | Выпуск токена | RefreshTokenService.create / getToken |
| active | revoked | Logout | AuthService.logout → revokeByToken |
| active | revoked | Ротация при refresh | AuthService.refresh |
| active | revoked | Новый логин | AuthService.login → revokeAllByUserId |
| active | expired | Истечение TTL | вычисляется в RefreshTokenService.validate |
| revoked/expired | — | Ежедневная очистка | RefreshTokenCleanupJob (cron 0 0 12 * * *) |

Правила:

validate отклоняет токен, если он не найден, revoked = true или

expires_at < now.

TTL refresh-токена задаётся app.jwt.refresh-ttl-days (по умолчанию 7 дней);

для VK-cookie захардкожено 30 дней.

Access-токен (JWT) живёт app.jwt.access-ttl-minutes (60 мин) и **не хранится**

в БД — отозвать его до истечения нельзя.

revokeAllByUserId реализован bulk-update'ом в репозитории; deleteExpired

удаляет строки с expires_at < now.

### Сводная таблица состояний

| Сущность | Колонка | Значения | Терминальные |
| --- | --- | --- | --- |
| Материал | materials.status_material | processing, ready, error | ready, error (до удаления) |
| Тест | tests.status_test | creating, created, passed, error | created, passed, error |
| Задача ML | query_tasks.status_task | processing, finished, error | finished, error |
| Попытка | student_attempts.finished_at | NULL → processing, NOT NULL → finished | finished |
| Ответ | attempt_answers.score | NULL → pending, NOT NULL → graded | graded |
| Refresh-токен | refresh_tokens.revoked, expires_at | active, revoked, expired | revoked, expired |
