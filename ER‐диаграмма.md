## ER-диаграмма

Файл диаграммы: ../diagrams/er-model.drawio (открывается в diagrams.net / VS Code Draw.io Integration).

## 1. Назначение

Физическая ER-диаграмма всех таблиц: сущности, атрибуты с типами, PK/FK, кардинальности связей.

## 2. Состав диаграммы

| Сущность | Атрибуты на диаграмме | Связи |
| --- | --- | --- |
| users | id(PK), email(UQ), password_hash, first_name, last_name, role, is_test, deleted_at, created_at, updated_at | 1:N → sessions, courses, test_attempts, ai_test_feedback |
| sessions | id(PK), user_id(FK), token_hash(UQ), expires_at, revoked_at, created_at | N:1 → users |
| courses | id(PK), user_id(FK), name, description, deleted_at, timestamps | N:1 → users; 1:N → materials, tests |
| materials | id(PK), course_id(FK), file_name, storage_key, mime_type, file_size, status, extracted_text, text_length, error_code, processing_time_ms, deleted_at, timestamps | N:1 → courses; 1:N → tests |
| tests | id(PK), material_id(FK), course_id(FK), title, questions_count, generation_time_ms, deleted_at, timestamps | N:1 → materials, courses; 1:N → questions, test_attempts, ai_test_feedback |
| questions | id(PK), test_id(FK), position, text, options(JSONB), correct_index, created_at; UQ(test_id,position) | N:1 → tests; N:N → attempt_answers |
| test_attempts | id(PK), test_id(FK), user_id(FK), status, score_percent, correct_answers_count, started_at, completed_at, deleted_at, timestamps | N:1 → tests, users; 1:N → attempt_answers |
| attempt_answers | id(PK), attempt_id(FK), question_id(FK), selected_index, answered_at, updated_at; UQ(attempt_id,question_id) | N:1 → test_attempts, questions |
| ai_test_feedback | id(PK), test_id(FK), user_id(FK), rating(1–5), comment, created_at; UQ(test_id,user_id) | N:1 → tests, users |

## 3. Чтение диаграммы

Сплошные линии с «воронкой» — identifying-связи (PK ребёнка включает FK): sessions.user_id, questions.test_id, attempt_answers.

Обычные линии — non-identifying: courses.user_id, materials.course_id, tests.*, test_attempts.*.

Все FK-колонки проиндексированы; частичные индексы WHERE deleted_at IS NULL показаны пометкой.

## 4. Связанные документы

Логическая модель: logical-model.md

DDL: physical-model.md

IDEF1X-представление: idef1x.md, ../diagrams/data/idef1x.drawio

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1336, обновлена 2026-11-23T16:01:11.321Z
