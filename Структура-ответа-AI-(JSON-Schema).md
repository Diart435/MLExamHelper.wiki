## Структура ответа AI (JSON Schema)

## 1. Ожидаемый формат

AI должен вернуть строго JSON-объект:

{ "questions": [ { "text": "Что такое производная функции?", "options": [ "Скорость изменения функции", "Площадь под графиком", "Точка экстремума", "Наклон секущей" ], "correct_index": 0 } ] }

## 2. JSON Schema (валидация)

{ "type": "object", "required": ["questions"], "properties": { "questions": { "type": "array", "items": { "type": "object", "required": ["text", "options", "correct_index"], "properties": { "text": { "type": "string", "minLength": 5, "maxLength": 1000 }, "options": { "type": "array", "items": { "type": "string", "minLength": 1, "maxLength": 500 }, "minItems": 2, "maxItems": 5 }, "correct_index": { "type": "integer", "minimum": 0 } }, "additionalProperties": false } } }, "additionalProperties": false }

## 3. Требования к полям

| Поле | Тип | Ограничения | Пример |
| --- | --- | --- | --- |
| questions | array | 1–N элементов | [{...}, {...}] |
| text | string | 5–1000 символов, без HTML/JSON-мусора | “Что такое X?” |
| options | array[string] | 2–5 элементов, каждая 1–500 | ["a","b","c","d"] |
| correct_index | integer | 0 ≤ idx < len(options) | 0 |

## 4. Парсинг ответа

### Шаги

1. raw = response.choices[0].message.content 2. Если raw содержит ```json ... ``` — извлечь содержимое 3. Если raw содержит текст до/после JSON — извлечь JSON-объект 4. JSON.parse → объект 5. При неудаче → repair×1 (повторный запрос с уточнением)

### Repair-стратегия

Если AI вернул невалидный JSON → повторный запрос: «Твой предыдущий ответ не был валидным JSON. Верни ТОЛЬКО JSON по схеме.»

Максимум 1 repair-попытка; при повторной неудаче → AI_INVALID_RESPONSE.

## 5. Что НЕ в схеме

id, position, test_id — присваиваются сервером.

created_at — серверное время.

Объяснения, подсказки — не генерируются (MVP).

Метаданные вопроса (сложность, тема) — post-MVP.

## 6. Примеры валидных/невалидных ответов

### Валидный

{"questions":[{"text":"Столица Франции?","options":["Париж","Лондон","Берлин","Мадрид"],"correct_index":0}]}

### Невалидный — correct_index вне диапазона

{"questions":[{"text":"Q?","options":["a","b"],"correct_index":5}]}

### Невалидный — options <2

{"questions":[{"text":"Q?","options":["a"],"correct_index":0}]}

### Невалидный — не JSON

Вот вопросы: 1. Что такое X? Ответ: a

## 7. Тест-кейсы

TC-N-TST-16 (correct_index вне диапазона), TC-N-TST-17 (дубли), TC-TST-13 (AI недоступен) — см. ../10-testing/test-cases.md.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1373, обновлена 2026-11-23T16:16:55.825Z
