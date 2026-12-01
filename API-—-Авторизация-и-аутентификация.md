# API — Авторизация и аутентификация

## API — Авторизация и аутентификация

### 1. Механизм

**Cookie-сессия:** session=<token>; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=2592000 (30 дней).

**Хранение:** сырой токен — только в cookie; в БД — SHA-256 хеш (sessions.token_hash).

**Скользящее продление:** expires_at обновляется при активности (при >50% истёкшего срока).

**Отзыв:** revoked_at при logout или смене пароля (все сессии кроме текущей).

### 2. Middleware-цепочка

request → request-id → rate-limit → auth: 1. cookie session → hash → SELECT sessions JOIN users 2. session.expires_at > now()? revoked_at IS NULL? 3. user.deleted_at IS NULL? → user_id в request context → owner-check (на уровне ресурса) → handler

### 3. Эндпоинты

#### POST /api/v1/auth/register

// Request { "email": "s@x.com", "password": "secret123", "password_confirm": "secret123", "first_name": "Иван", "last_name": "Иванов" } // 201 Response { "user": { "id": "uuid", "email": "s@x.com", "first_name": "Иван", "last_name": "Иванов", "role": "student" } } // Set-Cookie: session=... // Errors: 400 VALIDATION_ERROR / PASSWORD_MISMATCH / PASSWORD_TOO_SHORT / INVALID_EMAIL; // 409 EMAIL_TAKEN; 429 RATE_LIMITED

#### POST /api/v1/auth/login

// Request { "email": "...", "password": "..." } // 200 { "user": {...} } + Set-Cookie // Errors: 401 INVALID_CREDENTIALS («Неверный email или пароль» — без деталей); 429

#### POST /api/v1/auth/logout

// 204 + очистка cookie + revoke session

### 4. Правила безопасности

Email нормализуется: trim().toLowerCase() перед проверкой уникальности и поиском.

Пароль: минимум 8 символов, проверка password_confirm.

Пароль хранится как bcrypt(cost≥12) или argon2id hash.

Login rate-limit: 10/мин/IP + 5/мин/email; при превышении — 429 + Retry-After.

Ответ 401 при неверных данных — **без уточнения**, что именно неверно (email или пароль).

После смены пароля — revoke всех сессий кроме текущей.

### 5. Сессии в БД

| Поле | Назначение |
| --- | --- |
| token_hash | SHA-256 хеш токена (уникален) |
| expires_at | Истечение (скользящее продление) |
| revoked_at | Явный отзыв (logout, password change) |
| user_id | Владелец |

Сессии удаляются физически: expired >7 дней или revoked >30 дней (cleanup job).

### 6. Открытые вопросы

OQ-02: срок сессии — 30 дней (OPEN, рекомендация подтверждена).

OQ-01: восстановление пароля — DEFERRED (нет в MVP; риск зафиксирован).

Удаление аккаунта — post-MVP (OQ-35).
