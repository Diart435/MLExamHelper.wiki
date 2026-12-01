# Backend — База данных

## Схема базы данных платформы генерации тестов

Документ описывает актуальную структуру базы данных PostgreSQL по миграциям: 11 таблиц, внешние ключи, индексы и диаграмму связей в нотации IDEF1X. Используемые расширения: uuid-ossp, vector (pgvector).

### 1. Состав таблиц

| Таблица | Назначение |
| --- | --- |
| users | Пользователи системы (email/пароль и VK ID) |
| refresh_tokens | Refresh-токены пользователей (JWT-сессии) |
| courses | Учебные курсы |
| materials | Учебные материалы (PDF/DOCX) |
| material_chunks | Фрагменты текста материалов для RAG и векторного поиска |
| tests | Сгенерированные тесты |
| test_questions | Вопросы теста |
| student_attempts | Попытки прохождения тестов студентом |
| attempt_answers | Ответы студента на отдельные вопросы попытки |
| query_tasks | Задачи генерации тестов (параметры запроса и статус обработки) |
| query_tasks_materials | Связь задач генерации с использованными материалами (M : N) |
| materials_test | Связь тестов с материалами, использованными при генерации (M:N) |
| event_publications | Реестр публикаций событий Spring Modulith |

### 2. Описание таблиц

#### 2.1. users

Пользователи системы.

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| user_id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор пользователя |
| email | VARCHAR(255) | NOT NULL, UNIQUE | E-mail (логин) |
| password_hash | VARCHAR(255) | NOT NULL | Хэш пароля |
| first_name | VARCHAR(100) | NOT NULL | Имя |
| last_name | VARCHAR(100) | NOT NULL | Фамилия |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата обновления |
| vk_id | VARCHAR(100) | NULL | Идентификатор пользователя VK ID |

#### 2.2. refresh_tokens

Refresh-токены для обновления JWT-сессий пользователей.

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор записи |
| token | VARCHAR(255) | NOT NULL, UNIQUE | Значение refresh-токена |
| user_id | UUID | NOT NULL, FK → users(user_id), ON DELETE CASCADE | Владелец токена |
| expires_at | TIMESTAMPTZ | NOT NULL | Срок действия |
| revoked | BOOLEAN | NOT NULL, DEFAULT FALSE | Признак отзыва токена |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания |

#### 2.3. courses

Учебные курсы.

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| course_id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор курса |
| owner_id | UUID | NOT NULL, FK → users(user_id), ON DELETE CASCADE | Владелец курса |
| title | VARCHAR(255) | NOT NULL | Название |
| course_description | TEXT | NULL | Описание курса |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата обновления |

#### 2.4. materials

Учебные материалы (файлы/ссылки/видео).

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| material_id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор материала |
| course_id | UUID | NOT NULL, FK → courses(course_id), ON DELETE CASCADE | Курс |
| user_id | UUID | NOT NULL | Загрузивший пользователь (FK в БД отсутствует) |
| type_material | VARCHAR(50) | NOT NULL | Тип: file, link, video, web |
| title | VARCHAR(255) | NOT NULL | Название |
| source_uri | TEXT | NOT NULL | Путь в S3/MinIO или URL |
| status_material | VARCHAR(50) | NOT NULL, DEFAULT 'queued' | Статус: queued, processing, ready, error |
| material_size | BIGINT | NOT NULL | Размер материала |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания |

#### 2.5. material_chunks

Фрагменты текста материалов для RAG и векторного поиска.

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| chunk_id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор чанка |
| material_id | UUID | NOT NULL, FK → materials(material_id), ON DELETE CASCADE | Материал |
| text_chunk | TEXT | NOT NULL | Текст чанка (400–800 токенов) |
| page_number | INT | NULL | Номер страницы (PDF/DOCX) |
| heading | VARCHAR(255) | NULL | Заголовок/раздел |
| embedding | vector(1536) | NULL | Векторное представление (pgvector) |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания |

#### 2.6. tests

Сгенерированные тесты.

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| test_id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор теста |
| course_id | UUID | NOT NULL, FK → courses(course_id), ON DELETE CASCADE | Курс |
| title | VARCHAR(255) | NOT NULL | Название |
| amount_questions | VARCHAR(50) | NOT NULL | Количество вопросов: "0" до генерации, затем фактическое число |
| status_test | VARCHAR(50) | NOT NULL | Статус теста |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания |
| difficulty | VARCHAR(20) | DEFAULT 'medium' | Сложность: easy, medium, hard |

#### 2.7. test_questions

Вопросы теста.

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| question_id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор вопроса |
| test_id | UUID | NOT NULL, FK → tests(test_id), ON DELETE CASCADE | Тест |
| type_question | VARCHAR(50) | NOT NULL | Тип: single_choice, multi_choice, true_false, open_answer |
| text_question | TEXT | NOT NULL | Текст вопроса |
| options | JSONB | NULL | Варианты ответов (закрытые вопросы) |
| answer_key | JSONB | NULL | Эталонный ответ / ключи |
| key_points | JSONB | NULL | Критерии оценки открытых вопросов |
| source_chunk_id | UUID | NULL, FK → material_chunks(chunk_id), ON DELETE SET NULL | Чанк-источник (groundedness/цитирование) |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания |
| question_order | INT | NOT NULL, UNIQUE (test_id, question_order) | Порядковый номер вопроса, начиная с 1 |

#### 2.8. student_attempts

Попытки прохождения тестов студентом.

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| attempt_id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор попытки |
| test_id | UUID | NOT NULL, FK → tests(test_id), ON DELETE CASCADE | Тест |
| user_id | UUID | NOT NULL, FK → users(user_id), ON DELETE CASCADE | Студент |
| started_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Начало попытки |
| finished_at | TIMESTAMPTZ | NULL | Завершение попытки |
| score_pct | NUMERIC(5,2) | NULL | Процент правильных ответов (0–100) |
| grade | INT | NULL | Итоговая оценка (2–5) |

#### 2.9. attempt_answers

Ответы студента на отдельные вопросы попытки.

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| answer_id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор ответа |
| attempt_id | UUID | NOT NULL, FK → student_attempts(attempt_id), ON DELETE CASCADE | Попытка |
| question_id | UUID | NOT NULL, FK → test_questions(question_id), ON DELETE CASCADE | Вопрос |
| is_correct | BOOLEAN | NULL | Признак правильности (заполняет backend/ML) |
| student_answer | JSONB | NOT NULL | Текст или выбранные ID вариантов |
| correct_answer | JSONB | NULL | Эталонный ответ (из ответа ML или test_questions.answer_key) |
| score | NUMERIC(3,2) | NULL | Баллы за вопрос (0.0–1.0) |
| feedback | TEXT | NULL | Разбор ошибки и фидбэк от LLM |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания |

#### 2.10. query_tasks

Задачи генерации тестов: параметры запроса (количество вопросов, сложность) и статус обработки.

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| task_id | UUID | PK, DEFAULT gen_random_uuid() | Идентификатор задачи |
| test_id | UUID | NOT NULL, FK → tests(test_id), ON DELETE CASCADE | Тест |
| title | TEXT | NOT NULL | Название |
| amount_questions | VARCHAR(50) | NOT NULL | Количество вопросов (enum min/medium/max в коде) |
| difficulty | VARCHAR(20) | NULL | Сложность |
| course_id | UUID | NOT NULL, FK → courses(course_id), ON DELETE CASCADE | Курс |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания |
| finished_at | TIMESTAMPTZ | NULL | Завершение задачи |
| status_task | VARCHAR(50) | NOT NULL, DEFAULT 'processing' | Статус задачи |

#### 2.11. query_tasks_materials

Связующая таблица «многие ко многим» между задачами генерации и учебными материалами. Первичный ключ составной (task_id, material_id).

| Поле | Тип | Ограничения | Описание |
| --- | --- | --- | --- |
| task_id | UUID | PK (составной), FK → query_tasks(task_id), ON DELETE CASCADE | Задача генерации |
| material_id | UUID | PK (составной), FK → materials(material_id), ON DELETE CASCADE | Материал |

#### 2.12**.materials_test

Связующая таблица M:N между тестами и материалами, по которым генерировался тест. Заполняется в TestsService.create.

| **Поле** | **Тип** | **Ограничения** | **Описание** |
| --- | --- | --- | --- |
| test_id | UUID | PK (составной), FK → tests(test_id), ON DELETE CASCADE | Тест |
| material_id | UUID | PK (составной), FK → materials(material_id), ON DELETE CASCADE | Материал |

#### 2.13. event_publications

Служебная таблица Spring modulith (реестр публикаций событий приложения).

| **Поле** | **Тип** | **Ограничения** | **Описание** |
| --- | --- | --- | --- |
| id | UUID | PK | Идентификатор публикации |
| completion_date | TIMESTAMPTZ | NULL | Дата завершения обработки |
| event_type | VARCHAR(512) | NOT NULL | Тип события |
| listener_id | VARCHAR(512) | NOT NULL | Идентификатор слушателя |
| publication_date | TIMESTAMPTZ | NOT NULL | Дата публикации |
| serialized_event | TEXT | NOT NULL | Сериализованное событие |
| status | VARCHAR(20) | NULL | Статус обработки |
| last_resubmission_date | TIMESTAMPTZ | NULL | Дата последней повторной отправки |
| completion_attempts | INTEGER | NULL | Число попыток завершения |

### 3. Связи между таблицами

| Связь (родитель → потомок) | Кардинальность | Внешний ключ | ON DELETE | Смысл |
| --- | --- | --- | --- | --- |
| users → courses | 1 : M | courses.owner_id | CASCADE | Пользователь владеет курсами |
| users → student_attempts | 1 : M | student_attempts.user_id | CASCADE | Студент выполняет попытки |
| users → refresh_tokens | 1 : M | refresh_tokens.user_id | CASCADE | Токены сессий пользователя |
| courses → materials | 1 : M | materials.course_id | CASCADE | Материалы курса |
| courses → tests | 1 : M | tests.course_id | CASCADE | Тесты курса |
| materials → material_chunks | 1 : M | material_chunks.material_id | CASCADE | Чанки материала |
| materials → materials_test | 1 : M | materials_test.material_id | CASCADE | Тесты, где использован материал |
| tests → test_questions | 1 : M | test_questions.test_id | CASCADE | Вопросы теста |
| tests → student_attempts | 1 : M | student_attempts.test_id | CASCADE | Попытки по тесту |
| tests → materials_test | 1 : M | materials_test.test_id | CASCADE | Материалы теста |
| material_chunks → test_questions | 1 : M (родитель необязателен) | test_questions.source_chunk_id | SET NULL | Вопрос ссылается на чанк-источник |
| student_attempts → attempt_answers | 1 : M | attempt_answers.attempt_id | CASCADE | Ответы в рамках попытки |
| test_questions → attempt_answers | 1 : M | attempt_answers.question_id | CASCADE | Ответы на вопрос |
| courses → query_tasks | 1 : M | query_tasks.course_id | CASCADE | Задачи генерации по курсу |
| tests → query_tasks | 1 : M | query_tasks.test_id | CASCADE | Задачи генерации, связанные с тестом |
| query_tasks → query_tasks_materials | 1 : M | query_tasks_materials.task_id | CASCADE | Материалы, используемые в задаче |
| materials → query_tasks_materials | 1 : M | query_tasks_materials.material_id | CASCADE | Задачи, в которых используется материал |

### 4. Индексы

| Индекс | Таблица (поля) | Тип |
| --- | --- | --- |
| idx_users_email | users(email) | B-tree |
| idx_courses_owner | courses(owner_id) | B-tree |
| idx_materials_course | materials(course_id) | B-tree |
| idx_chunks_material | material_chunks(material_id) | B-tree |
| idx_chunks_embedding | material_chunks(embedding) | HNSW, vector_cosine_ops (косинусный поиск) |
| idx_tests_course | tests(course_id) | B-tree |
| idx_questions_test | test_questions(test_id) | B-tree |
| idx_attempts_user | student_attempts(user_id) | B-tree |
| idx_attempts_test | student_attempts(test_id) | B-tree |
| idx_answers_attempt | attempt_answers(attempt_id) | B-tree |
| idx_refresh_tokens_token | refresh_tokens(token) | B-tree |
| idx_refresh_tokens_user | refresh_tokens(user_id) | B-tree |
| idx_query_tasks_course | query_tasks(course_id) | B-tree |
| idx_query_tasks_test | query_tasks(test_id) | B-tree |
| idx_query_tasks_status | query_tasks(status_task) | B-tree |
| idx_qtm_material | query_tasks_materials(material_id) | B-tree |

### 5. Диаграмма связей (IDEF1X)

![Без имени.jpg](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B0%D0%B7%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85/img01.jpg)

Прямоугольник — независимая сущность с собственным суррогатным PK; связи с родителями неидентифицирующие (пунктирные).

Прямоугольник со скруглёнными углами — зависимая сущность: query_tasks_materials, materials_test (составной PK целиком состоит из внешних ключей), а также attempt_answers и refresh_tokens (PK суррогатный, но жизненный цикл полностью зависит от родителя). Связи с родителями — идентифицирующие (сплошные).

Горизонтальная линия внутри сущности отделяет первичный ключ от прочих атрибутов.

FK — внешний ключ; AK — альтернативный ключ (UNIQUE): users.email, refresh_tokens.token.

Закрашенный кружок — сторона «многие» (потомок, кардинальность 1:M).

Ромб у родителя — необязательная связь: test_questions.source_chunk_id допускает NULL.

### 6. Потоки данных

#### 6.1 Регистрация и сессии

![image-20261130-142726243.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B0%D0%B7%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85/img02.png)

#### 6.2 Материалы и индексация

![image-20261130-142755727.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B0%D0%B7%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85/img03.png)

#### 6.3 Генерация теста

![image-20261130-142819811.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B0%D0%B7%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85/img04.png)

#### 6.4 Сдача и проверка попытки

![image-20261130-142848695.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B0%D0%B7%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85/img05.png)

### 7. Каскады удаления

![image-20261130-142913746.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%91%D0%B0%D0%B7%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85/img06.png)

| **Дейст**вие | Что удаляется в БД | Что происходит с S3 |
| --- | --- | --- |
| DELETE /api/courses/{id} | курс, материалы, чанки, тесты, вопросы, задачи, попытки, ответы | Объекты остаются — S3 не чистится |
| DELETE /api/materials/{id} | материал, чанки, связи materials_test/query_tasks_materials | S3Service.delete(source_uri) |
| DELETE /api/materials/bulk | то же для списка | delete для каждого ключа |
| DELETE /api/tests/{id} | тест, вопросы, задачи, попытки, ответы |  |
| Удаление пользователя | курсы, материалы, тесты, попытки, токены |  |
