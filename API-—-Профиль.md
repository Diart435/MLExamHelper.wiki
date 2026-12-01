# API — Профиль

## API — Профиль

Префикс: /api/v1/profile. Только свои данные.

### 1. Просмотр профиля

#### GET /api/v1/profile

// 200 { "user": { "id": "uuid", "email": "s@x.com", // "first_name": "Иван", "last_name": "Иванов", // "role": "student", "created_at": "..." } } // password_hash НИКОГДА не отдаётся

### 2. Обновление профиля

#### PUT /api/v1/profile

// Request { "first_name": "...", "last_name": "...", "email": "..." } // Все поля обязательны; email нормализуется (trim+lower) // 200 { "user": { ...обновлённые данные... } } // Errors: 400 VALIDATION_ERROR (пустые поля, невалидный email); // 409 EMAIL_TAKEN (email занят другим пользователем)

### 3. Смена пароля

#### POST /api/v1/profile/password

// Request { "current_password": "...", "new_password": "...", // "new_password_confirm": "..." } // 200 { "message": "Пароль изменён" } + revoke других сессий // Errors: 400 INVALID_CURRENT_PASSWORD / PASSWORD_TOO_SHORT / PASSWORD_MISMATCH

### 4. Бизнес-правила

role — read-only в ответе; всегда ‘student’ в MVP.

Email уникален среди active (case-insensitive) — смена на занятый → 409.

first_name, last_name: trim, 1–100 символов.

Пароль: ≥8 символов, подтверждение совпадает.

При смене пароля — revoke всех сессий кроме текущей (безопасность).

Профиль нельзя удалить через API в MVP (post-MVP).

### 5. Валидация полей

| Поле | Правило |
| --- | --- |
| first_name | trim, 1–100, plain text |
| last_name | trim, 1–100, plain text |
| email | trim, lower, формат RFC-подобный, ≤255, уникален |
| current_password | обязателен, проверяется bcrypt |
| new_password | ≥8, ≠ подтверждению проверяется |

### 6. Тест-кейсы

TC-PRF-01..05, TC-N-PRF-01..05 — см. ../10-testing/test-cases.md.
