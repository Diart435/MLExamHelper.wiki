## C4 Level 3 — Component Diagram (API Server)

Диаграмма: ../diagrams/c4/component.drawio.

## Структура API Server

API Server ├── AuthModule — register/login/logout, session middleware, owner-check ├── ProfileModule — get/update profile, change password ├── CourseModule — CRUD courses, cascade delete ├── MaterialModule — upload (multer), status polling, reprocess, delete ├── TestModule — generate (enqueue), list, delete, feedback ├── AttemptModule — start/continue, save answer, complete (tx), result ├── ProgressModule — dashboard stats, recent attempts ├── Services/ │ ├── FileStorageService — put/get/delete, signed access │ ├── TextExtractorService — PDF/DOCX/TXT → text │ ├── AIGeneratorService — prompt build, call, parse, validate │ ├── ScoringService — correct/total → percent │ └── AnalyticsService — emit events └── Middleware: auth, owner-check, rate-limit, error-handler, request-id

## Ответственности модулей

| Модуль | Эндпоинты | Сервисы |
| --- | --- | --- |
| Auth | /auth/* | SessionService |
| Profile | /profile, /profile/password | UserService |
| Course | /courses/* | CourseService |
| Material | /materials/*, /courses/:id/materials | FileStorageService, TextExtractor |
| Test | /tests/*, /materials/:id/tests | AIGeneratorService, JobQueue |
| Attempt | /attempts/*, /tests/:id/attempts | ScoringService |
| Progress | /dashboard, /progress | StatsService |

## Middleware-цепочка

request → request-id → rate-limit → auth (session) → owner-check → validation → handler → error-handler → response

## Worker-компоненты

Worker ├── JobConsumer — dequeue, dispatch по типу ├── ExtractJob — download file → extract → normalize → save status ├── GenerateJob — build prompt → AI call → validate → save test+questions ├── CleanupJob — purge soft-deleted + orphan files └── CronScheduler — mark_abandoned_attempts, cleanup_deleted

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1347, обновлена 2026-11-23T16:04:54.775Z
