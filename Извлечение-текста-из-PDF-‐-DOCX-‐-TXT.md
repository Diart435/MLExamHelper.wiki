## Извлечение текста из PDF / DOCX / TXT

Часть конвейера: material-lifecycle.md. Валидация файла до этого этапа — там же §2.

## 1. Форматы и библиотеки

| Формат | Расширение | MIME | Библиотека (рекомендация) | Нюансы |
| --- | --- | --- | --- | --- |
| PDF | .pdf | application/pdf | pdf-parse / pdfjs-dist | Только текстовый слой; скан → пустой текст |
| DOCX | .docx | application/vnd.openxmlformats-officedocument.wordprocessingml.document | mammoth | Абзацы; таблицы частично; images игнорируются |
| TXT | .txt | text/plain | чтение UTF-8, fallback cp1251 | BOM-учёт; бинарный мусор → отклонить |

## 2. Алгоритм извлечения

1. Worker получает material_id → загрузить material из БД 2. Проверить status='processing' и deleted_at IS NULL 3. Storage: GET {storage_key} → bytes 4. Определить extractor по mime_type/ext 5. extract(bytes) → raw_text 6. normalize(raw_text) → clean_text (см. text-preprocessing.md) 7. truncate до MAX_TEXT_CHARS=50_000 8. quality_checks(clean_text) → ready | error 9. UPDATE materials SET status, extracted_text, text_length, ...

## 3. Обработка по форматам

### PDF

Извлекается только текстовый слой (не OCR).

Скан без текстового слоя → text_length=0 → error NO_TEXT_LAYER.

Многостраничные PDF — весь текст конкатенируется с \n\n между страницами.

Таймаут на файл: 120 сек → WORKER_TIMEOUT.

### DOCX

mammoth.extractRawText() → plain text.

Заголовки, списки, таблицы → текст с сохранением структуры (абзацы).

Images, embedded objects — игнорируются.

Повреждённый DOCX (невалидный ZIP) → PARSE_ERROR.

### TXT

Кодировка: UTF-8 (BOM-aware); fallback cp1251 для кириллицы.

\r\n → \n; control-символы кроме \n\t удаляются.

Пустой файл (0 байт) → EMPTY_TEXT.

## 4. Коды ошибок извлечения

| error_code | Условие | Retry? |
| --- | --- | --- |
| PARSE_ERROR | Файл повреждён/нечитаем | Нет |
| NO_TEXT_LAYER | PDF-скан без текста | Нет |
| EMPTY_TEXT | text_length < 100 | Нет |
| GARBLED_TEXT | Мусорные символы >30% | Нет |
| FILE_CORRUPT | Невалидная структура | Нет |
| WORKER_TIMEOUT | >120 сек | Да (transient) |
| STORAGE_ERROR | Не удалось получить файл | Да (transient) |
| UNKNOWN | Прочее | Да ×3 |

## 5. Тест-кейсы

TC-MAT-01 (PDF ok), TC-MAT-04 (скан), TC-N-MAT-08 (NO_TEXT_LAYER), TC-N-MAT-09 (cp1251), TC-N-MAT-10 (пустой TXT) — см. ../10-testing/test-cases.md.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1368, обновлена 2026-11-23T16:14:58.441Z
