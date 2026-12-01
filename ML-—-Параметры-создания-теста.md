# ML — Параметры создания теста

## 2. Форматы данных вопросов

Единый формат — JSON, версия схемы 1.0. Он используется при создании теста, как результат разбора файла и в обмене frontend ↔ backend. Тест состоит из описания и массива вопросов.

### 2.1. Структура теста

{

"schema_version": "1.0",

"test": { "title": "Планеты Солнечной системы", "subject": "Астрономия", "language": "ru" },

"questions": [ /* вопросы */ ]

}

### 2.2. Общие поля вопроса

| **Поле** | **Тип** | **Обязательно** | **Описание и ограничения** |
| --- | --- | --- | --- |
| id | string | да | Уникален в тесте, 1–32 символа (q1, q2, …) |
| type | enum | да | single_choice \| multiple_choice \| fill_in \| matching |
| text | string | да | 1–1000 символов |
| points | integer | нет | 1–10, по умолчанию 1 |
| explanation | string | нет | До 1000 символов, показывается по настройке теста |
| topic | string | нет | До 100 символов, для аналитики по темам |
| difficulty | enum | нет | easy \| medium \| hard |

### 2.3. single_choice и multiple_choice

| **Поле** | **Тип** | **Обязательно** | **Ограничения** |
| --- | --- | --- | --- |
| options | array of {id, text} | да | single: 2–6 элементов; multiple: 3–8. id уникален внутри вопроса (a, b, c…). Тексты не повторяются |
| correct | array of option id | да | single: ровно 1 элемент; multiple: от 2 до (options − 1). Все id существуют в options |

{

"id": "q1", "type": "single_choice", "points": 1,

"text": "Какая планета ближе всех к Солнцу?",

"options": [

{ "id": "a", "text": "Венера" },

{ "id": "b", "text": "Меркурий" },

{ "id": "c", "text": "Марс" }

],

"correct": ["b"],

"explanation": "Меркурий — первая планета от Солнца."

}

{

"id": "q2", "type": "multiple_choice", "points": 2,

"text": "Какие планеты относятся к газовым гигантам?",

"options": [

{ "id": "a", "text": "Юпитер" }, { "id": "b", "text": "Марс" },

{ "id": "c", "text": "Сатурн" }, { "id": "d", "text": "Земля" }

],

"correct": ["a", "c"]

}

### 2.4. fill_in

| **Поле** | **Тип** | **Обязательно** | **Ограничения** |
| --- | --- | --- | --- |
| answer_type | enum | да | text \| number |
| accepted_answers | array of string | да | 1–10 элементов, каждый до 100 символов. Для number — только числа |
| case_sensitive | boolean | нет | Только для text, по умолчанию false |
| tolerance | number ≥ 0 | нет | Только для number, по умолчанию 0 |

{

"id": "q3", "type": "fill_in", "points": 1,

"text": "Столица Франции — ___.",

"answer_type": "text",

"accepted_answers": ["Париж"]

}

{

"id": "q4", "type": "fill_in", "points": 1,

"text": "Ускорение свободного падения на Земле (м/с²), округлите до сотых: ___",

"answer_type": "number",

"accepted_answers": ["9.81"],

"tolerance": 0.01

}

### 2.5. matching

| **Поле** | **Тип** | **Обязательно** | **Ограничения** |
| --- | --- | --- | --- |
| left | array of {id, text} | да | 2–8 элементов, id уникальны (l1, l2…) |
| right | array of {id, text} | да | Не меньше, чем left, но не более left + 2. Лишние элементы — отвлекающие |
| pairs | array of {left, right} | да | Ровно по одной паре на каждый элемент left; right не повторяется |

{

"id": "q5", "type": "matching", "points": 2,

"text": "Соотнесите страну и её столицу.",

"left": [ { "id": "l1", "text": "Франция" }, { "id": "l2", "text": "Италия" } ],

"right": [ { "id": "r1", "text": "Рим" }, { "id": "r2", "text": "Париж" },

{ "id": "r3", "text": "Мадрид" } ],

"pairs": [ { "left": "l1", "right": "r2" }, { "left": "l2", "right": "r1" } ]

}

### 2.6. Ответ пользователя (для API проверки)

{ "question_id": "q2", "answer": ["a", "c"] } // single/multiple: массив id

{ "question_id": "q4", "answer": "9,81" } // fill_in: строка как введена

{ "question_id": "q5", "answer": { "l1": "r2", "l2": "r1" } } // matching
