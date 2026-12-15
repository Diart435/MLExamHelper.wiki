# Аналитика — UI/UX аудит и постраничная документация

> Связанные issues: [#98 [FE] Финальный UI/UX-аудит](https://github.com/Diart435/MLExamHelper/issues/98), [#100 Go/No-Go](https://github.com/Diart435/MLExamHelper/issues/100)
> Дата: 15.12.2026. Источник макетов: Frame-скриншоты из корня проекта → `docs/07-ui-ux/screenshots/`.

## Что сделано

1. Все PNG-фреймы (Frame 1–29, Hero, Group 275) идентифицированы через OCR иразложены по `docs/07-ui-ux/screenshots/` с семантическими именами.
2. Обновлены постраничные документы `docs/07-ui-ux/`: `screen-map.md`, `screens.md`, `navigation-logic.md`, `user-routes.md`, `layout-*.md` (8 файлов), `README.md`, `figma-links.md` — приведены к реальным маршрутам и API приложения.
3. В каждый layout-документ встроены скриншоты реализованных экранов.

## Реальные маршруты приложения (подтверждено кодом фронтенда и стендом)

| Маршрут | Экран | Скриншот |
|---|---|---|
| /login | Вход (email/пароль, VK ID) | login.png |
| /main-register | Регистрация, 2 шага | register-step1/2.png |
| /welcome | Промо-экран | hero.png |
| /courses | Список курсов, готовность к сессии, модалка создания/удаления | courses.png, course-create-modal.png, course-delete-confirm.png |
| /courses/:id/materials | Страница курса: материалы + тесты, bulk-выбор, пустые состояния | course-detail*.png, course-materials-bulk.png |
| /materials | Все материалы, фильтр курса, модалка загрузки | materials*.png |
| /courses/:id/tests/create | Создание теста: выбор материалов + сложность | test-create*.png |
| /tests | Все тесты, фильтры курс/оценка, поиск, статусы | tests*.png |
| /tests/:id/take | Прохождение + чат с ИИ-помощником | test-take-ai-chat.png |
| /attempts/:id/results, /review | Результат и разбор ошибок | test-result.png |
| /analytics | «Мой прогресс» — фильтры период/сложность/курс | ⚠️ скриншот отсутствует |
| /menu/settings | Настройки: смена пароля и данных | settings.png |

## Расхождения документации и реализации (зафиксированы)

| Было в docs | Фактически |
|---|---|
| /dashboard как главная | Главная — /courses; статистика на /analytics |
| /profile | Реальный маршрут — /menu/settings |
| /progress | Реальный маршрут — /analytics («Мой прогресс») |
| /courses/:id детали материала | Страница курса — /courses/:id/materials с вкладками |
| Cookie-сессия, header-навигация | JWT в localStorage + refresh-cookie; sidebar-навигация |
| Прохождение: поэтапные PUT answers + complete | Submit всех ответов разом: POST /api/tests/:id/attempts |
| Однотипные варианты ответов (radio) | 3 типа: single_choice / multi_choice / open_answer |
| Фидбек-оценка теста (1–5) | Не обнаружена в API/ UI |
| «Создать тест» из деталей материала | Создание — отдельная страница /courses/:id/tests/create по набору материалов |

## Замечания по UI/UX

- **Положительное:** пустые состояния с CTA, модалки с числами последствий удаления, статусы материалов/тестов с polling, draft ответов в localStorage, ИИ-чат на экране прохождения.
- **Риски:** у теста в статусе ERROR нет retry — только «удалить и создать заново»; на /take ответы не сохраняются на сервер до submit (потеря при закрытии без «Сохранить и выйти» — draft только локальный).
- **Пробел покрытия:** нет скриншотов /analytics и take-экрана без ИИ-чата — нужна досъёмка.

## Связанные страницы

- [[Аналитика-—-PO-GoNoGo-ревью]]
- [[Аналитика-—-Документация-Analyst]]
