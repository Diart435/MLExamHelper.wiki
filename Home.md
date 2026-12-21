# MLExamHelper — AI Exam Assistant

**Веб-приложение для самостоятельной подготовки студентов к экзаменам по собственным учебным материалам.**
Учебный цикл: курс → свой материал (PDF/DOCX/PPTX/TXT/MD) → AI-тест → прохождение с ИИ-помощником → score и разбор ошибок → прогресс.

**Стенд:** https://qaizzy.localhost.cc · **Swagger:** https://qaizzy.localhost.cc/swagger-ui/index.html · **Репозиторий:** https://github.com/Diart435/MLExamHelper

> Это оглавление базы знаний. Всё, что нужно для приёмки, — в один клик отсюда.

## Обзор — продукт, для кого, сценарии

Что за продукт, целевая аудитория, AS-IS/TO-BE, бизнес-цели и метрики.

- [Видение и концепция продукта](%D0%92%D0%B8%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BA%D0%BE%D0%BD%D1%86%D0%B5%D0%BF%D1%86%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B4%D1%83%D0%BA%D1%82%D0%B0)
- [Паспорт проекта](%D0%9F%D0%B0%D1%81%D0%BF%D0%BE%D1%80%D1%82-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)
- [Видение проекта](%D0%92%D0%B8%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)
- [AS-IS / TO-BE](AS%E2%80%90IS-%E2%80%90-TO%E2%80%90BE)
- [Бизнес-цели и задачи](%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81%E2%80%90%D1%86%D0%B5%D0%BB%D0%B8-%D0%B8-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87%D0%B8)
- [Бизнес-метрики](%D0%91%D0%B8%D0%B7%D0%BD%D0%B5%D1%81%E2%80%90%D0%BC%D0%B5%D1%82%D1%80%D0%B8%D0%BA%D0%B8)
- [Системная аналитика](%D0%A1%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%BD%D0%B0%D1%8F-%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0)
- [Продуктовая аналитика](%D0%9F%D1%80%D0%BE%D0%B4%D1%83%D0%BA%D1%82%D0%BE%D0%B2%D0%B0%D1%8F-%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0)

## Аналитика — истории, критерии, DoR/DoD

Пользовательские истории, критерии приёмки, матрицы прослеживаемости, результаты проверок.

- [Аналитика — все страницы (индекс)](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0)
- [Требования и проектирование](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0-%E2%80%94-%D0%A2%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%B8-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)
- [Подготовка к защите](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0-%E2%80%94-%D0%9F%D0%BE%D0%B4%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D0%BA%D0%B0-%D0%BA-%D0%B7%D0%B0%D1%89%D0%B8%D1%82%D0%B5)
- [Проверка корректности метрик](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0-%E2%80%94-%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D0%BA%D0%BE%D1%80%D1%80%D0%B5%D0%BA%D1%82%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D0%BC%D0%B5%D1%82%D1%80%D0%B8%D0%BA)
- [PO Go/No-Go ревью](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0-%E2%80%94-PO-GoNoGo-%D1%80%D0%B5%D0%B2%D1%8C%D1%8E)
- [UI/UX аудит](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0-%E2%80%94-UI-UX-%D0%B0%D1%83%D0%B4%D0%B8%D1%82)
- [Документация Analyst](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0-%E2%80%94-%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-Analyst)

## Архитектура и API

C4-диаграммы, контракт API по группам эндпоинтов, форматы запросов/ответов.

- [Backend — индекс](Backend)
- [API — индекс и системные интеграции](API-%D0%B8-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%BD%D1%8B%D0%B5-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8)
- [API — Авторизация](API-%E2%80%94-%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8-%D0%B0%D1%83%D1%82%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F)
- [API — Курсы](API-%E2%80%94-%D0%9A%D1%83%D1%80%D1%81%D1%8B)
- [API — Материалы](API-%E2%80%94-%D0%9C%D0%B0%D1%82%D0%B5%D1%80%D0%B8%D0%B0%D0%BB%D1%8B)
- [API — Тесты](API-%E2%80%94-%D0%A2%D0%B5%D1%81%D1%82%D1%8B)
- [API — Попытки прохождения](API-%E2%80%94-%D0%9F%D0%BE%D0%BF%D1%8B%D1%82%D0%BA%D0%B8-%D0%BF%D1%80%D0%BE%D1%85%D0%BE%D0%B6%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F)
- [API — Результаты](API-%E2%80%94-%D0%A0%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D1%8B)
- [API — Прогресс](API-%E2%80%94-%D0%9F%D1%80%D0%BE%D0%B3%D1%80%D0%B5%D1%81%D1%81)
- [API — Профиль](API-%E2%80%94-%D0%9F%D1%80%D0%BE%D1%84%D0%B8%D0%BB%D1%8C)
- [API — Форматы запросов](API-%E2%80%94-%D0%A4%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D1%8B-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%BE%D0%B2-%D0%B8-%D0%BE%D1%82%D0%B2%D0%B5%D1%82%D0%BE%D0%B2)
- [C4 — System Context](C4%3A-System-Context)
- [C4 — Container Diagram](C4%3A-Container-Diagram)
- [C4 — Component Diagram](C4%3A-Component-Diagram)

## Тестирование

Тест-кейсы, отчёт о регрессе v1.0.0, критерии приёмки, DoR/DoD.

- [QA — индекс](QA)
- [Итоговый отчёт регресса v1.0.0](%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9-%D0%BE%D1%82%D1%87%D0%B5%D1%82-%D1%80%D0%B5%D0%B3%D1%80%D0%B5%D1%81%D1%81%D0%B0-v1.0.0)
- [Тест-кейсы по пользовательским историям](%D0%A2%D0%B5%D1%81%D1%82-%D0%BA%D0%B5%D0%B9%D1%81%D1%8B-%D0%BF%D0%BE-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%BC-%D0%B8%D1%81%D1%82%D0%BE%D1%80%D0%B8%D1%8F%D0%BC)
- [Acceptance Criteria](Acceptance-Criteria)
- [Definition of Ready / Done](Definition-of-Ready-%E2%80%90-Definition-of-Done)

## Процесс

Команда, спринты, дейлики, распределение ответственности.

- [Процесс и команда — индекс](%D0%9F%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81-%D0%B8-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D0%B0)
- [Состав команды](%D0%A1%D0%BE%D1%81%D1%82%D0%B0%D0%B2-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B)
- [Спринты](%D0%A1%D0%BF%D1%80%D0%B8%D0%BD%D1%82%D1%8B)
- [Дейлик от 18.12.2026](%D0%94%D0%B5%D0%B9%D0%BB%D0%B8%D0%BA-%D0%BE%D1%82-18.12.2026)

## Релиз

CHANGELOG и release notes, стенд, Swagger, материалы приёмки.

- [CHANGELOG v1.0.0 (репозиторий)](https://github.com/Diart435/MLExamHelper/blob/master/CHANGELOG.md)
- [README проекта (репозиторий)](https://github.com/Diart435/MLExamHelper/blob/master/README.md)
- [API-документация (репозиторий)](https://github.com/Diart435/MLExamHelper/blob/master/api-docs.md)
- [Swagger на стенде](https://qaizzy.localhost.cc/swagger-ui/index.html)
- [Стенд](https://qaizzy.localhost.cc)
- [Wiki — Подготовка к защите](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0-%E2%80%94-%D0%9F%D0%BE%D0%B4%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D0%BA%D0%B0-%D0%BA-%D0%B7%D0%B0%D1%89%D0%B8%D1%82%D0%B5)
- [Релиз v1.0 — Финальное демо](%D0%A0%D0%B5%D0%BB%D0%B8%D0%B7-v1.0-%E2%80%94-%D0%A4%D0%B8%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B5-%D0%B4%D0%B5%D0%BC%D0%BE) — календарь релиза, go/no-go, сценарии, демо-данные, план Б
- [Протокол приёмки](%D0%9F%D1%80%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BB-%D0%BF%D1%80%D0%B8%D1%91%D0%BC%D0%BA%D0%B8) — шаблон для команды приёмки
- [Итоговый отчет регресса v1.0.0](%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9-%D0%BE%D1%82%D1%87%D0%B5%D1%82-%D1%80%D0%B5%D0%B3%D1%80%D0%B5%D1%81%D1%81%D0%B0-v1.0.0)

## Команды (рабочие разделы)

| Раздел | Индекс |
| --- | --- |
| Backend | [Backend](Backend) |
| Frontend | [Frontend](Frontend) |
| ML | [ML](ML) |
| QA | [QA](QA) |
| UI-UX | [UI-UX](UI%E2%80%90UX) |
| Аналитика | [Аналитика](%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0) |
| Процесс и команда | [Процесс и команда](%D0%9F%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81-%D0%B8-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D0%B0) |

## Служебное

- [Archive](Archive) — устаревшие страницы (сохранены)
- [Состав команды](%D0%A1%D0%BE%D1%81%D1%82%D0%B0%D0%B2-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B)
- [Спринты](%D0%A1%D0%BF%D1%80%D0%B8%D0%BD%D1%82%D1%8B)
