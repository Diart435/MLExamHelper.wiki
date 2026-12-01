## Продуктовая аналитика — Метрики AI-генерации

Детали генерации: ../06-ai-materials/test-generation.md. События: analytics-events.md.

## 1. Технические метрики

| Метрика | Формула | Источник | Цель |
| --- | --- | --- | --- |
| Success rate | test_generation_success / test_generation_started ×100 | События | ≥90% |
| Failure rate | test_generation_failed / started ×100 | События | <10% |
| Partial rate | tests с questions_count < requested / success | БД | <20% |
| p50 latency | Медиана generation_time_ms | БД | ≤30 сек |
| p95 latency | 95-й перцентиль | БД | ≤60 сек |
| p99 latency | 99-й перцентиль | БД | ≤120 сек |

## 2. Контентные метрики

| Метрика | Формула | Источник | Цель |
| --- | --- | --- | --- |
| Avg rating | AVG(ai_test_feedback.rating) | БД | ≥3.5/5 |
| Rating distribution | COUNT по rating 1–5 | БД | Большинство ≥4 |
| Low rating rate | rating ≤2 / all feedback | БД | <10% |
| Comments with issues | comment содержит «ошибка/неверно/не соответствует» | БД | <5% |
| Tests deleted without attempts | deleted tests / created | БД | <20% |

## 3. Использование

| Метрика | Формула | Описание |
| --- | --- | --- |
| Generations per user | COUNT(tests) / users_with_tests | Глубина использования AI |
| Tests per material | COUNT(tests) / ready_materials | Повторная генерация |
| Avg questions per test | AVG(questions_count) | Полнота тестов |
| Regeneration rate | tests по material с >1 test / materials | Довольность первой генерацией |

## 4. Стоимость

| Метрика | Формула | Единица |
| --- | --- | --- |
| Tokens per generation | AVG(tokens_input + tokens_output) | tokens |
| Cost per generation | tokens × price | USD |
| Daily AI spend | SUM(cost) за день | USD |
| Cost per active user | daily_spend / DAU | USD |
| Quota utilization | generations / limit | % |

## 5. Качество по сегментам

| Сегмент | Метрики |
| --- | --- |
| По типу файла | PDF vs DOCX vs TXT: success rate, rating |
| По размеру файла | <1МБ vs 1–5МБ vs >5МБ |
| По длине текста | <5k vs 5–20k vs >20k chars |
| По prompts_version | v1 vs v2 (когда будет) |
| По модели | gpt-4o-mini vs другие |

## 6. Дашборд

Success/failure rate (line chart).

Latency percentiles (p50/p95/p99).

Rating distribution (bar chart).

Partial rate trend.

Cost per day (line chart).

Generations per user (histogram).

## 7. Алерты

| Сигнал | Порог | Действие |
| --- | --- | --- |
| Success rate <80% | daily | Warn |
| Failure spike >10% | hourly | Warn |
| Avg rating <3.0 | weekly | Warn |
| p95 latency >90s | hourly | Warn |
| Daily cost >budget | daily | Page |

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №1294, обновлена 2026-11-23T16:30:17.501Z
