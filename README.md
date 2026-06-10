# DecodeLabs Backend Development Project 3

Complete FastAPI Secure Authentication System using SQLite, SQLAlchemy, bcrypt password hashing, and JWT authentication.

## Features

- Register users with email and password
- Hash passwords before saving them
- Prevent duplicate email registration
- Login with email and password
- Generate JWT access token after login
- Protected `/profile` route that requires a valid JWT token
- SQLite database using SQLAlchemy ORM
- Beginner-friendly Swagger UI testing

## Project Files

```text
DecodeLabs_Backend_P3/
├── main.py
├── requirements.txt
└── README.md
```

The SQLite database file `users.db` is created automatically when you run the app.

## User Table

The `users` table has:

- `id`
- `email`
- `hashed_password`

## Setup on MacBook

Open Terminal and run these commands:

```bash
cd "/Users/bhavyasawara/Documents/VS Code/DecodeLabs_Backend_P3"
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

After the server starts, open:

```text
http://127.0.0.1:8000/docs
```

## How to Test

### 1. Register a User

Use `POST /register` with this JSON body:

```json
{
  "email": "student@example.com",
  "password": "mypassword123"
}
```

Successful response status:

```text
201 Created
```

If the email already exists:

```text
409 Conflict
```

### 2. Login

Use `POST /login` with this JSON body:

```json
{
  "email": "student@example.com",
  "password": "mypassword123"
}
```

Successful response:

```json
{
  "access_token": "your.jwt.token",
  "token_type": "bearer"
}
```

If the email or password is wrong:

```text
401 Unauthorized
```

### 3. Access Protected Profile Route

In Swagger UI:

1. Click the `Authorize` button.
2. Paste the JWT token from login.
3. Click `Authorize`.
4. Run `GET /profile`.

Successful response:

```json
{
  "id": 1,
  "email": "student@example.com"
}
```

Without a valid token, `/profile` returns:

```text
401 Unauthorized
```

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Check if API is running |
| `POST` | `/register` | Register a new user |
| `POST` | `/login` | Login and receive JWT token |
| `GET` | `/profile` | Protected user profile route |

## Important Note

For learning, the JWT secret key is written directly in `main.py`. In real projects, store secret keys in environment variables.
