## API — OpenAPI / Swagger

## 1. Спецификация

**Файл:** docs/api/openapi.yaml (или openapi.json).

**Формат:** OpenAPI 3.0/3.1.

**Источник истины:** endpoints.md — контракты до реализации; openapi.yaml генерируется/поддерживается вместе с кодом.

## 2. Структура спецификации

openapi: 3.0.3 info: title: AI Study Assistant API version: 1.0.0 description: REST API для AI-помощника по учёбе servers: - url:[https://api.example.com/api/v1](https://api.example.com/api/v1) paths: /auth/register: { ... } /auth/login: { ... } /courses: { ... } /courses/{id}: { ... } /courses/{id}/materials: { ... } /materials/{id}: { ... } /materials/{id}/tests: { ... } /tests/{id}: { ... } /tests/{id}/attempts: { ... } /attempts/{id}: { ... } /attempts/{id}/answers/{question_id}: { ... } /attempts/{id}/complete: { ... } /attempts/{id}/result: { ... } /progress: { ... } /profile: { ... } components: schemas: { User, Course, Material, Test, Attempt, Error, ... } securitySchemes: cookieAuth: type: apiKey in: cookie name: session

## 3. Покрытие эндпоинтов

| Группа | Эндпоинты | Схемы |
| --- | --- | --- |
| Auth | register, login, logout | RegisterRequest, LoginRequest, User |
| Profile | GET/PUT profile, POST password | ProfileUpdate, PasswordChange |
| Dashboard | GET dashboard | DashboardResponse |
| Progress | GET progress | ProgressResponse, AttemptSummary |
| Courses | CRUD courses | Course, CourseList |
| Materials | list/upload/get/file/delete/reprocess | Material, MaterialUpload |
| Tests | list/get/delete/generate/feedback/attempts | Test, TestGenerateRequest, Feedback |
| Attempts | start/get/answer/complete/result | Attempt, Question, Answer, Result |

## 4. Генерация и валидация

**Подход:** OpenAPI-first — спека пишется до/вместе с кодом; код генерирует/валидирует по ней.

**Инструменты:** @nestjs/swagger, fastapi (автогенерация), schemathesis (contract testing).

**CI:** проверка spec validity (openapi-spec-validator), contract tests на CI.

## 5. Swagger UI

**Dev/staging:** GET /api/docs — интерактивная документация.

**Prod:** по решению — скрыть или защитить авторизацией.

Альтернатива: ReDoc/Stoplight Elements для статического рендеринга.

## 6. Contract testing

**Schemathesis:** автогенерация тестов из OpenAPI — проверка, что реальные ответы соответствуют схеме.

**Ключевые эндпоинты:** все CRUD + attempts + complete (критичные для состояния).

**Запуск:** в CI на staging; не блокирует deploy, но алертит.

## 7. Версионирование в OpenAPI

/api/v1 — текущая версия.

При /api/v2 — отдельный файл openapi-v2.yaml или servers с разными URL.

Deprecation — через deprecated: true на операции + Sunset header в ответах.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1366, обновлена 2026-11-23T16:11:06.223Z
