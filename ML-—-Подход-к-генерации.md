# ML — Подход к генерации

## Подход к генерации

Генерация опирается на предварительно проиндексированные чанки: при ingest материал скачивается из S3, режется split_text на чанки 800 символов с перекрытием 100, эмбеддится и кладётся в pgvector. Дальше create_test забирает контекст через RAGService.context_for_materials() — до 60 чанков суммарно, не меньше 2 на материал, — склеивает их в «дайджест» с разделителями и одним вызовом отдаёт LLM через OpenRouter (LLM_MODEL, по умолчанию minimax/minimax-m3:free). Модель обязана вернуть строго один JSON-объект {title, questions[]}, который прогоняется через Test.from_dict: ровно 4 варианта, один правильный индекс0..3, уникальные формулировки, points из difficulty. Проверка попытки (grade_attempt) — детерминированная, без LLM: Grader читает вопросы из test_questions, сравнивает student_answer_index с answer_key.correct_index и собирает score_pct/

## Ограничения

Формат генерации жёстко ограничен single_choice — ни multi_choice, ни open_answer, ни true_false текущий промпт не производит, и Grader для таких типов явно возвращает score=0.0 с feedback «пока не реализована», а не угадывает. Лимиты LLM: max_tokens=4096 для JSON-вызовов (1024 для обычного RAG-ответа) — free-модели OpenRouter не дают полный max_tokens модели, а на10 вопросов с вариантами и объяснениями 4096 хватает впритык. temperature=0.2, до 3 попыток с backoff 1/2/4 с: на первой пробуется response_format={"type":"json_object"}, при 400 откатываемся на text + _extract_json_block, при невалидном JSON следующая попытка получает ужесточённый system prompt. Если после3 попыток валидного JSON нет — Result.err, backend переводит status_test в error. Шкала: ≥90 → 5, ≥70 → 4, ≥50 → 3, иначе 2.

## Способ вызова

HTTP между сервисами нет вообще. Единственный транспорт — Redis Streams: backend делает XADD ml-tasks * payload '<JSON>', воркер читает XREADGROUP с блокировкой 5 с в группе ml-workers, роутит по полю type в чистые хендлеры handlers/rag.py (process_ingest / process_create_test / process_grade_attempt) и публикует результат в ml-results тем же XADD, после чего XACK. Хендлеры не знают про Redis — их можно вызывать из юнит-тестов напрямую, поэтому вся логика проверяется без контейнеров. Воркер stateless: чанки уже в БД, поэтому перезапуск ничего не теряет, а не-XACK-нутое сообщение подхватит любой consumer. Таймаут ожидания на стороне backend — 5 минут, затем один повтор XADD с тем же task_id.
