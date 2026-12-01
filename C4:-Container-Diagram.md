## C4 Level 2 — Container Diagram

Диаграмма: ../diagrams/c4/container.drawio.

## Контейнеры

| Контейнер | Технология | Ответственность |
| --- | --- | --- |
| **SPA-клиент** | React/Vue + Vite | Экраны, формы, polling статусов |
| **API Server** | Node.js (NestJS/Express) или Python (FastAPI) | REST API, auth, валидация, оркестрация |
| **Worker** | Тот же код, отдельный процесс | extract_text, generate_test, cleanup |
| **PostgreSQL** | 15+ | Все данные, транзакции, индексы |
| **File Storage** | S3-совместимое | Оригинальные файлы, приватный доступ |
| **Queue** | Redis + BullMQ / DB-backed jobs | Очередь задач для worker |
| **AI Adapter** | Модуль внутри API/Worker | Промпты, вызов провайдера, парсинг, retry |

## Ключевые потоки

client → api : HTTPS JSON REST, cookie-сессия api → queue → worker: тяжёлые задачи (никогда синхронно) worker → ai : сервер-сервер, API-ключ только на сервере client → storage : только через API (signed URL или прокси) api/worker → db : параметризованные запросы, транзакции

## Коммуникация

**Синхронная:** клиент↔API (REST), API↔DB.

**Асинхронная:** API→Queue→Worker для extract/generate/cleanup.

**Worker→AI:** синхронный вызов внутри job с retry.

## Развёртывание контейнеров

SPA — статические файлы на CDN/nginx.

API и Worker — отдельные процессы на одном или разных хостах.

PostgreSQL, Redis/Queue, S3 — управляемые сервисы или self-hosted.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1346, обновлена 2026-11-23T16:04:38.743Z
