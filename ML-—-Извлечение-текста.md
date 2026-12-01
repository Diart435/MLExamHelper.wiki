# ML — Извлечение текста

## Назначение модуля

Модуль извлечения текста в ml/app/parsers/ решает три задачи:

единообразно извлекать текст из всех поддерживаемых форматов (PDF, TXT, MD, DOCX, PPTX, MP3, MP4, MOV/MKV/AVI/WebM/WAV/M4A/OGG/FLAC, а также URL);

корректно обрабатывать повреждённые, защищённые паролем, неизвестные и частично-пустые файлы без падения воркера;

выявлять пустой результат (файл нулевого размера, скан без OCR, страница только с изображениями, ошибка парсинга) и явно сообщать об этом downstream-логике через структурированный status="error" или через пустую строку + лог.

## Архитектура модуля

Точка входа — app/parsers/base.py::download_and_extract(storage_key). Она:

Если storage_key начинается с http:// или https:// — идёт через app/services/url_source.fetch_and_extract_url (отдельный путь, не через registry, потому что URL не имеет расширения).

Иначе — app/parsers/registry.get_parser(storage_key) выбирает парсер по расширению файла (case-insensitive), затем fetch_bytes(storage_key) (локальный файл или MinIO) отдаёт bytes, и парсер делает чистый синхронный extract(data: bytes, *, source: str) -> str.

Все парсеры реализуют один и тот же протокол Parser (extract синхронный и чистый), что позволяет гонять их в asyncio.to_thread(...) и в тестах без поднятого Redis/MinIO.

Поддерживаемые расширения (через registry.supported_extensions()):

.pdf, .txt, .md, .markdown, .docx, .pptx;

.mp3, .wav, .m4a, .ogg, .flac;

.mp4, .mov, .mkv, .avi, .webm.

Извлечение по форматам

## PDF (app/parsers/pdf.py)

Используется pypdf.PdfReader. Алгоритм:

читаются все страницы по порядку;

page.extract_text() or "" — пустые страницы возвращают пустую строку, в лог пишется logger.warning(f"Page {i} extracted empty text from {source}");

непустые страницы склеиваются через "\n\n".

Корректно обрабатываются: многоуровневые заголовки, абзацы, формулы (как plain text — без рендеринга LaTeX), колонтитулы (попадают в текст страницы, как в исходном PDF). Изображения и таблицы без текстового слоя

пропускаются — содержимое не извлекается, страница логируется как пустая. Это документированное поведение для сканов без OCR: модуль не делает OCR (это вне MVP), а только сигнализирует о пустых страницах.

## TXT (app/parsers/text.py)

Декодируется как UTF-8 с errors="replace". Битые байты не поднимают исключение, а заменяются на \ufffd. Это покрывает:

документы в Latin-1, Windows-1251 и других кириллических кодировках — они прочитаются, пусть и с заменой отдельных байтов;

битые файлы — парсер не упадёт.

## Markdown (app/parsers/markdown.py)

Конвертация делается в два шага: markdown-it-py → HTML → BeautifulSoup(...).get_text("\n"). Разметка (#, **, backticks, ссылки) снимается, текст ссылок и содержимое code-блоков сохраняются. Заголовки выходят как

отдельные параграфы — это важно для retrieval, потому что эмбеддинги тренируются на естественном языке и markdown-синтаксис мешает.

## DOCX (app/parsers/docx.py)

Через python-docx. Извлекаются:

параграфы (doc.paragraphs), фильтруются пустые/whitespace-only;

ячейки всех таблиц (doc.tables → rows → cells), тоже с фильтрацией пустых.

Сохранение порядка: параграфы и таблицы идут в порядке следования в документе, ячейки — по строкам. Колонтитулы в текущей реализации не извлекаются (python-docx требует отдельного раздела headers/footers); это явно

отмечено как зона для follow-up.

## PPTX (app/parsers/pptx.py)

Через python-pptx. Алгоритм:

для каждого слайда собирается текст всех text_frame (с фильтрацией пустых);

если есть notes_slide, его текст добавляется к блоку слайда — заметки спикера часто несут основной контент лекции;

блок оборачивается префиксом [Слайд N] для трассировки.

Пустая презентация → пустая строка (покрыто тестом test_pptx_empty_presentation).

## Аудио (app/parsers/audio.py)

Через локальный faster-whisper (CTranslate2). Модель грузится лениво и кешируется на инстансе парсера (загрузка 5–30 секунд, 150 МБ–1.5 ГБ RAM в зависимости от размера). Транскрибация идёт с beam_size=5, периодически

логируется прогресс каждые 30 секунд аудио. На выходе — конкатенация seg.text.strip() через пробел.

Если WHISPER_ENABLED=false — RuntimeError("Whisper is disabled …"), fail-fast (покрыто test_audio_parser_disabled_fails_fast).

## Видео (app/parsers/video.py)

Через ffmpeg извлекается аудиодорожка в формате 16 kHz mono WAV (предпочитаемый Whisper'ом), затем байты передаются в AudioParser.extract(). ffmpeg вызывается как subprocess.run (синхронный I/O, offload в thread). При

ошибке ffmpeg — RuntimeError("ffmpeg failed to extract audio …") со строкой stderr.

## URL (app/services/url_source.py)

Через httpx.Client (синхронный, offload в thread) + trafilatura.extract(..., include_comments=False, include_tables=True, favor_recall=True). Trafilatura сама отделяет тело статьи от навигации, футера и комментариев —

это покрыто тестом test_url_fetcher_extracts_article_text. При HTTP-ошибке (5xx, 404) httpx.HTTPStatusError пробрасывается наверх — решает вызывающий код.

Обработка ошибок

4.1. Неподдерживаемый формат

registry.get_parser(storage_key) бросает UnsupportedFormatError ДО любого I/O. Это экономит трафик: если backend прислал .zip или файл без расширения, MinIO даже не дёргается. Покрыто тестами

test_unknown_extension_raises и test_no_extension_raises.

4.2. Файл не найден

fetch_bytes либо читает локальный файл (Path.is_file()), либо тянет из MinIO. Если в MinIO объекта нет, minio-py бросает исключение, которое оборачивается в FileNotFoundError(f"Object '{storage_key}' not found in

bucket '{bucket}': {e}").

4.3. Повреждённый файл

PDF: pypdf бросит PdfReadError/PyPDF2.errors.PdfReadError. Это исключение ловится общим except Exception в app/handlers/rag.py::process_ingest, который возвращает IngestResult.err(task_id, f"{type(e).**name**}: {e}"). То есть бэкенд получает status="error" и понятный error, а не сырой стек-трейс.

DOCX/PPTX: python-docx/python-pptx бросят PackageNotFoundError или подобное при битом zip-контейнере. Ловится тем же except Exception в handler'е.

Аудио/видео: ошибка ffmpeg → RuntimeError("ffmpeg failed …"). Ошибка Whisper (повреждённый файл) пробрасывается; handler возвращает status="error".

4.4. Защищённый паролем PDF

pypdf бросит PdfReadError("File has not been decrypted"). На уровне MVP это обрабатывается так же, как повреждённый файл — status="error" с понятным текстом. Отдельного «password prompt»-потока нет, потому что в

LMS-материалах защита паролем не используется (по требованию заказчика).

4.5. HTTP-ошибки URL

httpx.HTTPStatusError пробрасывается из fetch_and_extract_url дальше — download_and_extract его не глотает, и handler возвращает status="error", error="…HTTPStatusError: 404 Not Found…".

Частичное извлечение и пустой результат

5.1. PDF, где только часть страниц содержит текст

В app/parsers/pdf.py::_read_pages для каждой страницы независимо проверяется text.strip(). Пустые страницы не валят парсинг, они просто логируются warning'ом и пропускаются. Если в результате не осталось ни одной

непустой страницы — функция вернёт пустую строку.

5.2. Выявление пустого результата

Реализовано в двух местах:

Парсер возвращает пустую строку, если в документе реально нет текста (скан без OCR, пустой файл, битый файл, из которого всё-таки удалось достать bytes). Никакой is_empty flag парсер сам не выставляет — это responsibility downstream-кода.

Проверка в app/demo.py (для URL и JOB-режимов): responsibility downstream-кода.

Проверка в app/demo.py (для URL и JOB-режимов): if not text.strip(): print(" [FAIL] пустой текст после extract") return

Это явная проверка is_empty в вызывающем коде.

Проверка в app/services/chunker.py::split_text: if not text or not text.strip(): return []

Чанкер не падает на пустом входе, возвращает пустой список. Дальше RAGService.index_material логирует logger.warning(f"No chunks produced for material {mid}") и возвращает 0.

Проверка в app/handlers/rag.py::process_ingest: при chunks_indexed == 0 всё равно возвращается IngestResult.ok(..., chunks_indexed=0). Это сознательный выбор: пустой материал — не ошибка парсинга, а валидный (хоть и пустой) результат ingest'а. Если нужно — backend по chunks_indexed=0 сам решит, что делать.

5.3. Логирование причины пустого результата

Причины пишутся в лог с разным уровнем:

logger.warning("Page {i} extracted empty text from {source}") — конкретная страница PDF не дала текста (вероятно, изображение/скан).

logger.warning("No chunks produced for material {mid}") — итог: чанков нет, потому что текст пустой.

logger.error("Ingest failed for {storage_key}: {e}") — невозможность распарсить (битый, защищённый).

logger.warning(f"Extracted {len(full)} chars from {path.name}") — успешный парсинг, по числу chars=0 можно постфактум заметить пустой результат.

То есть в логах остаётся полный аудит-трейл: какой файл, какая страница, по какой причине текст не извлёкся.

Граничные случаи

Файл нулевого размера. TextParser.extract(b"", source="x.txt") → "". Чанкер вернёт [], ingest вернёт chunks_indexed=0. Покрыто test_text_parser_returns_empty_or_replaced(b"").

Битые байты в TXT. b"\x00\x01\x02" → str через errors="replace", без падения. Покрыто тем же параметризованным тестом.

Документ из одной страницы без текста. PDF-парсер логирует warning, возвращает "". Чанкер не падает, ingest возвращает 0 чанков.

Битая кодировка в TXT. UTF-8 с errors="replace" — никаких исключений.

PPTX без слайдов. PptxParser.extract(...) → "". Покрыто test_pptx_empty_presentation.

DOCX с пустыми параграфами. Отбрасываются, в выход попадают только непустые. Покрыто test_docx_skips_blank_paragraphs.

Регистр расширения (.PDF, .TXT, .MD). Registry хранит ключи в lower-case, dispatch корректный. Покрыто параметризованным test_dispatch_by_extension.

URL без article (trafilatura не нашёл контент). Возвращается пустая строка (не None). Покрыто test_url_fetcher_returns_empty_when_no_article.

MP3/MP4 при выключенном Whisper. Явный RuntimeError("Whisper is disabled …"). Handler ловит, возвращает status="error".

Контракт ошибок для downstream

Все ошибки парсинга в итоге попадают в один из двух форматов:

status="error" + error="<ExceptionClassName>: <message>" в JSON-результате задачи ingest (см. app/contracts.py::IngestResult.err).

FileNotFoundError для ненайденного объекта в MinIO (app/services/storage.py::fetch_bytes).

UnsupportedFormatError для неизвестного расширения (app/parsers/registry.py).

RuntimeError для отказа внешней зависимости (ffmpeg, Whisper).

Никакие сырые traceback не утекают в результат — только типизированная ошибка. Backend получает структурированный JSON и может по error-полю решить, отдавать ли 502 клиенту или показать «файл не удалось обработать» в UI.

Покрытие тестами

Парсеры покрыты11 модульными тестами в ml/tests/parsers/:

test_registry.py — dispatch по расширению, case-insensitive, ошибки на неизвестных/без расширения.

test_text_markdown.py — извлечение TXT, обработка битых UTF-8, снятие markdown-разметки.

test_docx_pptx.py — параграфы и ячейки таблиц DOCX, заметки спикера и пустая презентация PPTX.

test_audio_video.py — моки Whisper и ffmpeg, проверка wiring (модель кешируется, ffmpeg вызывается с нужными флагами).

test_url.py — мок httpx + реальный trafilatura, проверка извлечения статьи и обработки HTTP-ошибок.

Все 11 тестов зелёные. Дополнительная стабильность обеспечивается тем, что extract каждого парсера — чистая синхронная функция над bytes, без сайд-эффектов и без обращения к диску/сети: каждый тест полностью детерминирован.

Что осталось как follow-up

Извлечение колонтитулов DOCX (через section.header/section.footer). В текущей реализации они не попадают в выход.

OCR-контур для PDF-сканов. Сейчас PDF-парсер берёт только text-layer; страница только с изображениями даёт пустую строку + warning. Для OCR нужно подключить отдельный модуль (Tesseract через pytesseract или облачный OCR) — это вне MVP.

Извлечение alt-текста изображений из DOCX/PPTX. Сейчас картинки без подписи просто пропускаются.
