## Обработка невалидных ответов AI

Что происходит, когда AI возвращает некорректный ответ. Часть test-generation.md §5.

## 1. Типы невалидных ответов

| Тип | Пример | Детекция |
| --- | --- | --- |
| Невалидный JSON | Текст вместо JSON, обрезанный JSON | JSON.parse fail |
| Неверная схема | Отсутствуют поля, лишние поля | Schema validation fail |
| Семантически невалидный | correct_index вне диапазона, <2 options | Field validation fail |
| Пустой результат | {"questions":[]} или 0 валидных | len(valid)==0 |
| Частичный результат | 5 валидных при N=10 | len(valid)<N |
| Дубликаты | Одинаковые вопросы | Dedup filter |

## 2. Алгоритм обработки

response = ai_client.chat(...) 1. PARSE: json = parse_response(response) - strip markdown ```json - extract JSON object - JSON.parse - FAIL → repair×1 → FAIL → AI_INVALID_RESPONSE 2. VALIDATE: questions = validate_and_filter(json, N) - filter невалидные вопросы - dedup - take first N 3. DECIDE: - len(questions) == 0 → fail AI_INVALID_RESPONSE - 0 < len < N → success partial=true - len == N → success

## 3. Repair-стратегия

При невалидном JSON:

Попытка 1: исходный промпт → невалидный ответ Попытка 2: repair prompt → «Твой ответ не был валидным JSON. Верни ТОЛЬКО JSON по схеме: {...}» При успехе → продолжаем валидацию При неудаче → AI_INVALID_RESPONSE

Repair — максимум 1 раз; не зацикливаемся.

## 4. Коды ошибок

| error_code | Условие | Пользователь видит |
| --- | --- | --- |
| AI_INVALID_RESPONSE | Невалидный JSON после repair, или 0 валидных вопросов | «Не удалось создать тест по этому материалу. Попробуйте другой материал или повторите позже.» |
| AI_PROVIDER_ERROR | 5xx/timeout после retry | «Сервис генерации временно недоступен. Попробуйте позже.» |
| AI_TIMEOUT | >60 сек | «Генерация заняла слишком много времени. Попробуйте ещё раз.» |
| GENERATION_QUOTA_EXCEEDED | Превышена квота | «Лимит генераций исчерпан. Попробуйте завтра.» |

## 5. Что НЕ делаем

**Не сохраняем невалидные вопросы** — только прошедшие валидацию.

**Не показываем сырой ответ AI** — только обработанный результат.

**Не ретраим бесконечно** — максимум 3 retry на уровне HTTP + 1 repair.

**Не логируем контент** — только метаданные (tokens, latency, error_code).

## 6. Тест-кейсы

AI вернул текст вместо JSON → repair → fail/успех.

AI вернул {"questions":[]} → AI_INVALID_RESPONSE.

AI вернул 0 валидных вопросов → AI_INVALID_RESPONSE.

AI вернул 5 валидных при N=10 → partial success.

AI вернул дубли → dedup → success.

TC-N-TST-16, TC-N-TST-17, TC-TST-13 — см. ../10-testing/test-cases.md.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1376, обновлена 2026-11-23T16:17:40.518Z
