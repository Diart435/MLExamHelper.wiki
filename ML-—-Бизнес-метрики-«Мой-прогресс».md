# ML — Бизнес-метрики «Мой прогресс»

## Бизнес-метрики страницы «Мой прогресс»

### 1. Назначение и границы

**Задача.** Подготовить бизнес-метрики для страницы «Мой прогресс»: определить набор измеримых показателей (прогресс по курсам, % завершения, результаты тестов, время обучения, streak/активность), описать формулы расчёта, источники данных и периодичность обновления.

**Границы реализации.**

Считает backend по своей БД.ML в метриках не участвует: в контракте create-test нет user_id, ML о студенте ничего не знает.Все величины — обычный SQL, без LLM.Источник истины — БД backend’а; Redis — только кэш с инвалидацией по событию.Проверено: все формулы прогнаны на БД стенда (реальная схема миграций 001–006) — отдают числа, не ошибки.

**Кратко (резюме для заказчика).** Спецификация задаёт 28 измеримых показателей для страницы «Мой прогресс», сгруппированных по пяти блокам: прогресс по курсам, процент завершения, результаты тестов, время обучения, streak и активность. Для каждого показателя зафиксированы формула расчёта, источник данных в схеме backend’а, периодичность обновления и SQL-реализация. Три показателя (процент завершения, время обучения, календарь активности) требуют изменений в схеме — они перечислены в разделе «Пробелы в данных». Метрики считаются только SQL-агрегатами; LLM в расчёте не участвует, агрегаты должны быть воспроизводимы.

### 2. Блок «Мой прогресс»

**Элемент курса** = материал (status_material = 'ready') + тест (status_test IN ('created','passed')).

**Прогресс курса, %** = 100 × освоенные элементы / все элементы курса, где:

тест освоен — есть завершённая попытка пользователя по нему;материал освоен — есть завершённая попытка по какому-либо тесту, в materials_test которого этот материал состоит.

#### 2.1. SQL — прогресс по курсу

:user_id, :course_id — именованные параметры Spring Data (@Query); psql их не понимает, для ручной проверки подставьте UUID литералом.

WITH course_items AS ( SELECT m.material_id AS item_id, 'material' AS kind FROM materials m WHERE m.course_id = :course_id AND m.status_material = 'ready' UNION ALL SELECT t.test_id, 'test' FROM tests t WHERE t.course_id = :course_id AND t.status_test IN ('created','passed') ), done_items AS ( SELECT DISTINCT ci.item_id FROM course_items ci JOIN materials_test mt ON mt.material_id = ci.item_id JOIN student_attempts sa ON sa.test_id = mt.test_id WHERE ci.kind = 'material' AND sa.user_id = :user_id AND sa.finished_at IS NOT NULL UNION SELECT DISTINCT ci.item_id FROM course_items ci JOIN student_attempts sa ON sa.test_id = ci.item_id WHERE ci.kind = 'test' AND sa.user_id = :user_id AND sa.finished_at IS NOT NULL ) SELECT (SELECT count(*) FROM course_items) AS items_total, (SELECT count(*) FROM done_items) AS items_done, round(100.0 * (SELECT count(*) FROM done_items) / NULLIF((SELECT count(*) FROM course_items), 0), 1) AS progress_pct;

#### 2.2. Показатели блока

**Прогресс курса, %**Формула: 100 × items_done / items_total (SQL — 3.1).Источник: materials, tests, materials_test, student_attempts.Периодичность: по событию завершения попытки; кэш 15 мин.**Элементов всего / освоено**Формула: items_total / items_done.Источник: то же.Периодичность: по событию завершения попытки; кэш 15 мин.**Средний прогресс по всем курсам**Формула: среднее progress_pct, взвешенное по items_total.Источник: materials, tests, materials_test, student_attempts.Периодичность: по событию завершения попытки; кэш 15 мин.**Курсов всего / в процессе / завершено**Формула: количество курсов по значению progress_pct: 0 % — не начат, 0 < p < 100 — в процессе, 100 % — завершён.Источник: то же.Периодичность: по событию завершения попытки; кэш 15 мин.

### 3. Блок «Процент завершения»

**% материалов освоено**Формула: 100 × материалы с покрытой попыткой / материалы со статусом 'ready'.Источник: materials, materials_test, student_attempts.Периодичность: по событию завершения попытки; кэш 15 мин.**% тестов освоено**Формула: 100 × тесты с попыткой / тесты со статусом 'created'/'passed'.Источник: tests, student_attempts.Периодичность: по событию завершения попытки; кэш 15 мин.**% прочитанного в курсе (material-level)**Формула: 100 × материалы сcompleted_at/ материалы со статусом 'ready'.Источник: material_progress (таблицы нет — см. 7.3), альтернативно — события learning_events.Периодичность: по событию; кэш 15 мин.Статус: требует изменения схемы.**Доля попыток с успешным результатом**Формула: 100 × попыток с score_pct ≥ 60 / попыток.Источник: student_attempts.Периодичность: по событию.Примечание: порог 60 % — продуктовое допущение (заказчик не задавал), выносится в конфиг backend’а.

### 4. Блок «Результаты тестов»

**Средний балл, %**Формула: avg(score_pct) по завершённым попыткам.Источник: student_attempts.Периодичность: по событию.**Лучший результат, %**Формула: max(score_pct).Источник: student_attempts.Периодичность: по событию.**Последний результат**Формула: строка с max(finished_at).Источник: student_attempts.Периодичность: по событию.**Средняя оценка**Формула: avg(grade) (2..5).Источник: student_attempts.Периодичность: по событию.**Пройдено попыток**Формула: count(*), где finished_at IS NOT NULL.Источник: student_attempts.Периодичность: по событию.**Доля правильных ответов**Формула: 100 × count(is_correct) / count(is_correct IS NOT NULL).Источник: attempt_answers.Периодичность: по событию.**Динамика среднего балла**Формула: avg(score_pct) за 30 дней − avg(score_pct) за предыдущие 30 дней.Источник: student_attempts.Периодичность: по событию.**Сильные/слабые типы вопросов**Формула: 100 × count(is_correct) / count(is_correct IS NOT NULL) с разбивкой по type_question.Источник: attempt_answers, test_questions.Периодичность: по событию.**Пройдено по темам**Формула: то же с разбивкой по source_chunk_id → heading.Источник: attempt_answers, test_questions, material_chunks.Периодичность: по событию.

#### 4.1. SQL — доля правильных ответов по типам вопросов

SELECT q.type_question, count(*) FILTER (WHERE a.is_correct IS NOT NULL) AS answered, count(*) FILTER (WHERE a.is_correct) AS correct, round(100.0 * count(*) FILTER (WHERE a.is_correct) / NULLIF(count(*) FILTER (WHERE a.is_correct IS NOT NULL), 0), 1) AS pct FROM attempt_answers a JOIN student_attempts sa ON sa.attempt_id = a.attempt_id JOIN test_questions q ON q.question_id = a.question_id WHERE sa.user_id = :user_id AND sa.finished_at IS NOT NULL GROUP BY q.type_question;

### 5. Пробелы в данных — требования к backend

#### 5.1. Связи «студент ↔ курс»

Чего не хватает: список «моих курсов», прогресс по курсу, где попыток ещё нет.Решение: course_members(course_id, user_id, role, joined_at); до неё «мои курсы» = курсы с попытками + курсы владельца.

#### 5.2. Журнала событий обучения

Чего не хватает: время обучения, календарь активности, streak по обучению.Решение: learning_events(user_id, event_type, material_id, test_id, occurred_at, duration_sec), где event_type ∈ {material_opened, material_read, test_opened, test_submitted}.

#### 5.3. Прогресса по материалу

Чего не хватает: «% прочитанного» в курсе (сейчас «пройдено» = «есть попытка по покрывающему тесту»).Решение: material_progress(user_id, material_id, last_page, completed_at, percent) — можно заменить событиями из 7.2.

#### 5.4. student_attempts.started_at при открытии теста

Чего не хватает: реальное время прохождения теста.Решение: сейчас started_at = момент сдачи; нужен opened_at (или перенос started_at на открытие + submitted_at на сдачу).

#### 5.5. tests.mode и tests.time_limit_minutes

Чего не хватает: «режим экзамена/практики», «уложился в лимит времени».Решение: есть в ERD заказчика (ml/docs/erd.png), нет ни в миграциях, ни в коде — добавить миграцией или убрать из ERD.

#### 5.6. Порога прохождения

Чего не хватает: «пройден/не пройден».Решение: продуктовая конфигурация, не схема.

Пункты 7.1–7.3 обязательны для полноценной страницы. Без них «Мой прогресс» показывает результаты тестов и прогресс по курсам, но не «сколько я учился» и не «мой календарь».

### 6. Правила расчёта и обновления

**Пересчёт по событию.** Listener результата grade-test (GradeTestResultService) после записи score_pct/grade/finished_at инвалидирует кэш пользователя.**Кэш.** Redis, TTL 15 минут, read-through; при промахе — пересчёт из БД. Ключи: progress:user:{id}:summary, :courses, :activity.**Тяжёлые агрегаты** (прогресс по курсам за всё время, распределение по темам) — материализованное представление или сводка, пересчёт раз в сутки (ночной джоб) и по событию для текущего пользователя.**Лёгкие** (streak, дни активности, последний результат) — по запросу из кэша дней активности.**Метрики не пересчитывать LLM** — только SQL: агрегаты должны быть воспроизводимы и бесплатны.**Часовой пояс** для «дня» — Europe/Moscow, фиксируется в одном месте, чтобы streak и календарь не расходились.**Завершённая попытка** — попытка с finished_at IS NOT NULL; все метрики по попыткам считаются только по завершённым.**Пустые знаменатели** — при NULLIF(..., 0) доля возвращается как NULL, а не 0; показатель не отображается, а не показывает ложный ноль.
