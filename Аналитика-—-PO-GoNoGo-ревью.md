# Аналитика — PO Go/No-Go ревью по чек-листу готовности MVP

> Issue: [#100 [PO] Go/No-Go ревью](https://github.com/Diart435/MLExamHelper/issues/100)
> Дата проверки: 15.12.2026
> Стенд: https://qaizzy.localhost.cc (логин test@gmail.com)
> Чек-лист: `docs/10-testing/checklist.md`

## Вердикт: **No-Go**

Функциональное ядро работает, критических утечек данных не обнаружено, но есть блокеры: rate-limit не подтверждён, AI-генерация нестабильна, документация API не соответствует реализации, отсутствуют фактические данные пилота для оценки go/no-go метрик.

## Что проверено фактически (API + UI)

### Функциональность — частично подтверждена

| Проверка | Результат |
|---|---|
| Login / register | ✅ POST /api/auth/login → JWT accessToken + refresh-cookie; register 201 |
| Список курсов / материалы | ✅ GET /api/courses, /api/materials?courseId= (READY-материал есть) |
| Upload файла | ✅ PDF → 202 PROCESSING → READY (валидный PDF); txt/exe → 400 «The type of file can be DOCX or PDF» |
| Создание теста | ⚠️ POST /api/tests → CREATING → **CREATED 1 из 3 попыток**; 2 → ERROR |
| Вопросы теста | ✅ GET /api/tests/:id/questions — БЕЗ correct_index/ответов |
| Прохождение | ✅ POST /api/tests/:id/attempts {answers:[{questionId, student_answer:{index|indexes|text}}]} → attemptId; GET /api/attempts/:id → finished, scorePct, grade |
| Результат/разбор | ✅ correctAnswer отдаётся только после finished |
| Профиль | ⚠️ PUT /api/user/change/personal без email → **500** (NOT NULL email); с email — OK. PUT /api/user/change/password — валидация работает (401 old password, 400 length 8–20) |
| UI /tests | ✅ Список, статусы «Ошибка», фильтры (курс/оценка), поиск, «Удалить» |
| Logout | ⚠️ POST /api/auth/logout с Bearer → 401 (ожидает refresh-cookie; end-to-end не проверен) |

### Безопасность

| Проверка | Результат |
|---|---|
| Auth без токена / мусорный токен | ✅ 401 |
| IDOR (чужой course/material/test/questions) | ✅ 403 «This course is not yours» — но **отклонение от ТЗ: ожидался 404** (раскрывает существование ресурса) |
| Rate-limit login | ❌ **27 неудачных попыток → 0 ответов 429.** Порог по docs — 5/мин/email + 10/мин/IP. Не подтверждён → блокер |
| Валидация файлов | ✅ типы DOCX/PDF; magic bytes/size не проверены |
| Заголовки | ✅ HTTPS; refresh-cookie `Secure; HttpOnly; SameSite=Strict`; nosniff; X-Frame-Options DENY |
| Пароли | ⚠️ bcrypt cost=10 (в docs ≥12) |
| Токены | ⚠️ accessToken (JWT) в localStorage — уязвим к XSS; в docs — HttpOnly cookie-сессия |

### Аналитика

| Проверка | Результат |
|---|---|
| /api/summary («Мой прогресс») | ✅ Отдаёт статистику по тестам/попыткам |
| Эмиссия событий, is_test, дашборды | ❓ Не верифицируется снаружи — нужен доступ к аналитике/логам |

### Документация

| Проверка | Результат |
|---|---|
| CHANGELOG, реестр документов | ✅ Есть (`00-governance/changelog.md`, `document-registry.md`) |
| OpenAPI | ❌ `05-api/openapi.md` — шаблон, а не сгенерированная спека |
| Соответствие docs ↔ реализация | ❌ **Критично:** docs описывают cookie-сессию `/api/v1/*`, реализация — JWT `/api/*` с другими контрактами (attempts создаются submit'ом всех ответов, а не поэтапно; другие имена полей) |

## Go/No-Go метрики пилота — по фактическим данным

| Метрика | Порог | Факт | Оценка |
|---|---|---|---|
| Активация (полный сценарий) | ≥35% | Нет данных пилота (1 тест-аккаунт) | ❓ не оценено |
| Файлы ready | ≥85% | 2/3 загрузок → READY (1 — пустой тестовый PDF → ERROR, легитимно) | ⚠️ n мало |
| AI-генерация успех | ≥90% | **1/3 = 33%** (2 теста → ERROR) | ❌ ниже порога |
| Завершение/начало попыток | ≥80% | 1/1 попыток завершена | ⚠️ n=1 |
| API 5xx | ≤1% | Единичные 500: /attempts/:id/results (нет роута), change/personal без email | ⚠️ |
| AI-рейтинг | ≥3.5/5 | Нет данных | ❓ |
| Инциденты доступа к чужим данным | 0 | 0 (все IDOR → 403) | ✅ |

## Блокеры (DoD: все перечислены и назначены)

| # | Блокер | Severity | Рекомендуемый исполнитель |
|---|---|---|---|
| B1 | Rate-limit на login/register/upload/generate не подтверждён (27 попыток без 429) | Critical | BE / QA (#84) |
| B2 | AI-генерация нестабильна: 2/3 создания → ERROR; нет retry для пользователя | High | ML (#90, #91) + FE |
| B3 | ~~Документация API не соответствует реализации~~ → **снято 15.12**: `05-api` переписан + создан `openapi.yaml` | — | Analyst (#97) |
| B4 | Нет фактических данных пилота — go/no-go метрики не оценены | High | PO/SM (#101 демо) |
| B5 | IDOR возвращает 403 вместо 404 — раскрывает существование ресурсов | Medium | BE (#81) |
| B6 | PUT /api/user/change/personal → 500 при пустом email (нет серверной валидации) | Medium | BE |
| B7 | accessToken в localStorage вместо HttpOnly cookie; bcrypt cost=10 | Medium | BE/Security |

## Замечания (не блокеры)

- `/api/attempts/:id/results` → 500 «No static resource» — результат доступен через `GET /api/attempts/:id`.
- Генерируемые вопросы содержат «mojibake» при тестовом контенте — качество AI-валидации требует контрольного набора (#90).
- UI/UX документация обновлена по реальным экранам и скриншотам — см. [[Аналитика-—-UI-UX-аудит]].

## Связанные страницы

- [[Аналитика-—-UI-UX-аудит]] — постраничный аудит UI/UX со скриншотами
- [[Аналитика-—-Документация-Analyst]] — статус финализации документации
