# ML — RAG

## Описание

Реализовал базовый RAG-пайплайн для ML-сервиса: парсит PDF лекций, разбивает на чанки, считает эмбеддинги через OpenRouter и отвечает на вопросы студентов строго по содержимому документов

Использовал LLM: deepseek/deepseek-v4.1-flash

Эмбеддинг модель: openai/text-embedding-3-small (Бесплатная)

## Основной вызов

в Main коде осуществяется основной поток работы: вызов сервисов и вывод результатов в терминале

![image-20261006-114711446.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/ML-%E2%80%94-RAG/img01.png)

## Итог

Работу базовой реализации RAG c pdf обработкой файлов

![image-20261006-114539122.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/ML-%E2%80%94-RAG/img02.png)
