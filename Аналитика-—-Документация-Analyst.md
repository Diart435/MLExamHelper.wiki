# Аналитика — Финализация документации (Analyst)

> Связанный issue: [#97 [Analyst] Финализировать документацию](https://github.com/Diart435/MLExamHelper/issues/97)
> Дата проверки: 15.12.2026

## Статус документов

| Документ | Статус | Комментарий |
|---|---|---|
| `00-governance/changelog.md` | ✅ Есть | Версии 0.1–0.2, правила ведения описаны |
| `00-governance/document-registry.md` | ✅ Есть | Реестр DOC-ID → файл → владелец |
| `00-governance/open-questions.md` | ⚠️ Частично | OPEN-вопросы, влияющие на релиз (OQ-02 срок сессии, OQ-08 лимиты, OQ-13 страницы PDF и др.), не закрыты |
| `05-api/openapi.md` | ❌ Не готова | Файл — шаблон/план, а не OpenAPI-спека; `openapi.yaml` отсутствует |
| `docs/05-api/*` контракты | ❌ Расходятся с реализацией | См. ниже |
| `docs/07-ui-ux/*` | ✅ Обновлено 15.12 | Приведено к реальным экранам + скриншоты (`screenshots/`) |

## Критичное расхождение: документация API vs реализация

Документация описывает: cookie-сессия `session=<token>`, база `/api/v1`, поэтапное прохождение (`PUT /attempts/:id/answers/:qid` + `POST /complete`), профиль `/api/v1/profile`, дашборд `/api/v1/dashboard`, прогресс `/api/v1/progress`.

Фактическая реализация (qaizzy.localhost.cc, проверено 15.12.2026):

- JWT `accessToken` в теле login + `refresh_token` cookie (`HttpOnly; Secure; SameSite=Strict`, Path=/api/auth, 7 дней).
- База `/api` (без `/v1`): `/auth/login|register|logout|refresh`, `/user/me`, `/user/change/personal|password`, `/courses`, `/materials?courseId=`, `/materials/upload?courseId=`, `/materials/change/:id`, `/tests`, `/tests/:id`, `/tests/:id/questions`, `/tests/:id/attempts`, `/attempts/:id`, `/summary`.
- Попытка создаётся один раз submit'ом всех ответов; сервер сам считает scorePct/grade.
- Нет `/dashboard`, `/progress`, `/profile` — функциональность в `/user/me`, `/summary`, `/analytics` (UI).
- Формат ошибок: `{timestamp,status,error,message,path}` (Spring-style), не `{status,error,message}` из docs.
- Пагинация Spring Page (`content, totalElements, pageable`).

**Требуется:** сгенерировать актуальный OpenAPI по реализации либо привести реализацию к контрактам — до этого Analyst-задача #97 не закрывается.

## Что обновлено в рамках задачи

- Постраничная UI/UX-документация `docs/07-ui-ux/` приведена к фактическим экранам, добавлены скриншоты — см. [[Аналитика-—-UI-UX-аудит]].
- Добавлены страницы результатов ревью в разделе «Аналитика».

## Блокеры для закрытия #97

1. OpenAPI-спека отсутствует — нужен `openapi.yaml` по фактическому API.
2. OPEN-вопросы, влияющие на релиз (OQ-02, OQ-08, OQ-13 и др.), не закрыты.
3. CHANGELOG не содержит записи о реализации/изменениях API.

## Связанные страницы

- [[Аналитика-—-PO-GoNoGo-ревью]]
- [[Аналитика-—-UI-UX-аудит]]
