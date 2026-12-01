Нашёл дефект в POST /api/auth/refresh.

Если cookie refresh_token отсутствует, endpoint возвращает 500 Internal Server Error. Ожидаемо 400 Bad Request или 401 Unauthorized, потому что отсутствие обязательного refresh token — это клиентская ошибка, а не внутренняя ошибка сервера.

Воспроизведение: удалить cookie refresh_token и отправить POST /api/auth/refresh без body.

Дополнительно: cookie устанавливается с Secure, хотя API доступен по http://localhost:8000. Из-за этого строгие HTTP-клиенты, например httpx, не отправляют cookie, и refresh возвращает 500. Для локального HTTP-окружения Secure нужно убрать либо использовать HTTPS.

Также прошу подтвердить ожидаемый статус для: отсутствующего cookie, невалидного refresh token и истёкшего refresh token.

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №781, обновлена 2026-10-10T20:14:28.650Z
