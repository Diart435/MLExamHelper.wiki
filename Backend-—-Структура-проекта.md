# Backend — Структура проекта

## Структура модульного монолита бекенд части

backend/ ├── src/ │ ├── main/ │ │ ├── java/com/examassistant/ │ │ │ ├── security/ ← Spring Security, JWT (shared) │ │ │ ├── common/ ← конфиги, ошибки, логи, утилиты (shared) │ │ │ ├── auth/ ← регистрация, вход, User │ │ │ ├── courses/ ← CRUD курсов │ │ │ ├── materials/ ← файлы, ссылки, статусы обработки │ │ │ ├── jobs/ ← асинхронные задачи, ml-client │ │ │ ├── tests/ ← тесты и вопросы │ │ │ └── messaging/ ← Redis Streams: публикация задач │ │ └── resources/ │ │ └── db.changelog/changes/ ← SQL Запросы и миграция БД │ └── test/java/com/examassistant/ │ ├── architecture/ ← ArchUnit: проверка границ модулей │ ├── auth/service/ ← AuthService, UserService, RefreshToken*, CleanupJob │ ├── common/ ← GlobalExceptionHandler, MlChannels, UuidV5 │ ├── courses/service/ ← CoursesService │ ├── materials/service/ ← MaterialService, S3Service │ ├── messaging/ ← RedisProducer, TasksService │ ├── jobs/ ← listeners, result services, RedisConsumer, MlContractExamples │ ├── security/ ← JwtService, JwtAuthFilter, CustomUserDetails, CurrentUser │ ├── tests/service/ ← TestsService, QuestionsService, AttemptsService │ └── support/TestFixtures.java

## Диаграмма компонентов

![Диаграмма компонентов.jpg](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0/img01.jpg)

## Диаграмма зависимостей

![image-20261130-141432992.png](https://raw.githubusercontent.com/wiki/Diart435/MLExamHelper/images/Backend-%E2%80%94-%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0/img02.png)
