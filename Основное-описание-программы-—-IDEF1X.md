## 9. ER/IDEF1X и словарь сущностей

«Тест пользователя» следует разделять на Test, TestAttempt и UserAnswer. UserTestAssignment нужен только для будущего назначения общих тестов. В персональном MVP владелец теста определяется через курс.

| Сущность | Поля | Назначение |
| --- | --- | --- |
| User | id, email, password_hash, first_name, last_name, role | Аккаунт |
| Course | id, owner_id, title, description, timestamps | Курс |
| Material | id, course_id, storage_key, format, size_bytes, status, error_code | Файл |
| Test | id, material_id, title, status, settings | Тест |
| TestVersion | id, test_id, version_no, pass_threshold, time_limit_seconds | Неизменяемое содержание |
| Question | id, test_version_id, text, type, weight, position | Вопрос |
| AnswerOption | id, question_id, text, is_correct, position | Вариант |
| TestAttempt | id, user_id, test_version_id, attempt_no, status, timestamps, score | Прохождение |
| UserAnswer | id, attempt_id, question_id, text_answer, earned_points, grading_status, version | Ответ |
| AnswerSelectedOption | user_answer_id, option_id | Выбранный вариант |
| AnalyticsEvent | id, name, timestamps, object_ids, payload | Событие |

Связи 1:N: User→Course; Course→Material; Material→Test; Test→TestVersion; TestVersion→Question; Question→AnswerOption; User→TestAttempt; TestVersion→TestAttempt; TestAttempt→UserAnswer; Question→UserAnswer; UserAnswer→AnswerSelectedOption; AnswerOption→AnswerSelectedOption.

TestVersion можно физически не выделять в упрощённом MVP, если опубликованное содержание и настройки неизменяемы. Результаты всегда привязаны к неизменяемому содержанию.

Ограничения: уникальный email; один UserAnswer на попытку и вопрос; отсутствие повторов выбранных вариантов; принадлежность вопроса версии попытки и варианта вопросу; уникальный номер попытки; одна активная попытка пользователя на тест; положительный вес; порог 0–100%; завершение не раньше начала; неизменность оценённого результата.

IDEF1X: при независимых surrogate PK основные связи неидентифицирующие. Для AnswerSelectedOption составной PK из двух FK означает идентифицирующие связи с родителями.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №910, обновлена 2026-10-19T11:46:20.508Z
