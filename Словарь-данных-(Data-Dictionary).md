## Словарь данных (Data Dictionary)

## users

| Поле | Тип | Обяз. | Описание | Валидация |
| --- | --- | --- | --- | --- |
| id | UUID | + | PK | gen_random_uuid |
| email | VARCHAR(255) | + | Логин; уникален среди active | trim, lower, RFC-подобный формат, ≤255 |
| password_hash | VARCHAR(255) | + | Хеш пароля | bcrypt/argon2, никогда не отдаётся |
| first_name | VARCHAR(100) | + | Имя | trim, 1–100 |
| last_name | VARCHAR(100) | + | Фамилия | trim, 1–100 |
| role | VARCHAR(20) | + | Роль | только ‘student’ в MVP |
| is_test | BOOLEAN | + | Тестовый аккаунт (исключается из метрик) | default false |
| deleted_at | TIMESTAMPTZ | — | Soft delete | — |
| created_at / updated_at | TIMESTAMPTZ | + | Аудит | серверное время UTC |

## sessions

| Поле | Тип | Описание |
| --- | --- | --- |
| id | UUID | PK |
| user_id | UUID FK | Владелец сессии |
| token_hash | VARCHAR(255) | Хеш токена (в cookie — сырой токен, в БД — хеш) |
| expires_at | TIMESTAMPTZ | Истечение (скользящее продление) |
| revoked_at | TIMESTAMPTZ | Явный отзыв (logout, смена пароля) |

## courses

| Поле | Тип | Описание | Валидация |
| --- | --- | --- | --- |
| id | UUID | PK | — |
| user_id | UUID FK→users | Владелец | owner_id при создании |
| name | VARCHAR(200) | Название | **NOT NULL**, trim, 1–200, без чистого HTML (экранируется на выводе) |
| description | TEXT | Описание | опционально, ≤2000 |
| deleted_at | TIMESTAMPTZ | Soft delete | — |

## materials

| Поле | Тип | Описание | Валидация |
| --- | --- | --- | --- |
| id | UUID | PK | — |
| course_id | UUID FK→courses | Владелец-контекст | — |
| file_name | VARCHAR(500) | Оригинальное имя | санитизация пути при отображении |
| storage_key | VARCHAR(255) | Ключ в хранилище | UUID, генерируется сервером |
| mime_type | VARCHAR(100) | MIME | из whitelist |
| file_size | INTEGER | Байт | ≤10 485 760 (10МБ) |
| status | VARCHAR(20) | uploading/processing/ready/error | CHECK |
| extracted_text | TEXT | Текст материала | ≤50 000 символов (truncation) |
| text_length | INTEGER | Длина извлечённого текста | ≥ MIN_TEXT_LENGTH для генерации |
| error_code | VARCHAR(50) | Код ошибки: EMPTY_TEXT, NO_TEXT_LAYER, PARSE_ERROR, AI_TIMEOUT… | — |
| processing_time_ms | INTEGER | Длительность обработки | метрика |
| deleted_at | TIMESTAMPTZ | Soft delete | — |

## tests

| Поле | Тип | Описание |
| --- | --- | --- |
| id | UUID | PK |
| material_id | UUID FK→materials | Материал-источник |
| course_id | UUID FK→courses | Денормализация курса |
| title | VARCHAR(300) | Название теста (генерируется или = материал) |
| questions_count | INTEGER | Фактическое число вопросов (1–20) |
| generation_time_ms | INTEGER | Время генерации — метрика |
| deleted_at | TIMESTAMPTZ | Soft delete |

## questions

| Поле | Тип | Описание | Валидация |
| --- | --- | --- | --- |
| id | UUID | PK | — |
| test_id | UUID FK→tests | — | cascade |
| position | INTEGER | Порядок в тесте | UNIQUE(test_id,position), 1..N |
| text | TEXT | Текст вопроса | 1–1000 символов |
| options | JSONB | Массив вариантов | 2–5 строк, каждая 1–500 |
| correct_index | INTEGER | Индекс правильного | 0..len(options)-1 |

## test_attempts

| Поле | Тип | Описание |
| --- | --- | --- |
| id | UUID | PK |
| test_id | UUID FK→tests | — |
| user_id | UUID FK→users | Проходящий |
| status | VARCHAR(20) | in_progress/completed/abandoned |
| score_percent | NUMERIC(5,1) | Заполняется при completed |
| correct_answers_count | INTEGER | — |
| started_at / completed_at | TIMESTAMPTZ | — |
| deleted_at | TIMESTAMPTZ | Soft delete |

## attempt_answers

| Поле | Тип | Описание |
| --- | --- | --- |
| attempt_id | UUID FK | cascade |
| question_id | UUID FK | вопрос из того же теста (проверка в коде) |
| selected_index | INTEGER | 0..len(options)-1 |
| answered_at / updated_at | TIMESTAMPTZ | Upsert |

## ai_test_feedback

| Поле | Тип | Описание | Валидация |
| --- | --- | --- | --- |
| rating | SMALLINT | Оценка | 1–5 |
| comment | VARCHAR(500) | Комментарий | опционально, plain text |
| UNIQUE(test_id,user_id) | — | Одна оценка на тест от пользователя | — |

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1339, обновлена 2026-11-23T15:54:30.292Z
