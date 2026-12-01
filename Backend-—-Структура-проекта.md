# Backend — Структура проекта

## Структура модульного монолита бекенд части

backend/ ├── src/ │ ├── main/ │ │ ├── java/com/examassistant/ │ │ │ ├── security/ ← Spring Security, JWT (shared) │ │ │ ├── common/ ← конфиги, ошибки, логи, утилиты (shared) │ │ │ ├── auth/ ← регистрация, вход, User │ │ │ ├── courses/ ← CRUD курсов │ │ │ ├── materials/ ← файлы, ссылки, статусы обработки │ │ │ ├── jobs/ ← асинхронные задачи, ml-client │ │ │ ├── tests/ ← тесты и вопросы │ │ │ └── messaging/ ← Redis Streams: публикация задач │ │ └── resources/ │ │ └── db.changelog/changes/ ← SQL Запросы и миграция БД │ └── test/java/com/examassistant/ │ ├── architecture/ ← ArchUnit: проверка границ модулей │ ├── auth/service/ ← AuthService, UserService, RefreshToken*, CleanupJob │ ├── common/ ← GlobalExceptionHandler, MlChannels, UuidV5 │ ├── courses/service/ ← CoursesService │ ├── materials/service/ ← MaterialService, S3Service │ ├── messaging/ ← RedisProducer, TasksService │ ├── jobs/ ← listeners, result services, RedisConsumer, MlContractExamples │ ├── security/ ← JwtService, JwtAuthFilter, CustomUserDetails, CurrentUser │ ├── tests/service/ ← TestsService, QuestionsService, AttemptsService │ └── support/TestFixtures.java

## Диаграмма компонентов

![Диаграмма компонентов.jpg](images/Backend-—-Структура-проекта/img01.jpg)

## Диаграмма зависимостей

![image-20261130-141432992.png](images/Backend-—-Структура-проекта/img02.png)
