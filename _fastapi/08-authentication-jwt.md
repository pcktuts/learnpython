---
layout: page
title: Authentication (JWT)
permalink: /fastapi/authentication-jwt/
nav_order: 9
---

# Authentication with Password Hashing & JWT

Most backends need user accounts where **only logged-in users** can access protected endpoints. The two golden rules are:
1. **Never store plain-text passwords** — always hash them with a slow, salted algorithm (**Argon2** via `pwdlib`).
2. **Issue a signed JWT (JSON Web Token)** on login — the client sends it in `Authorization: Bearer <token>` on future requests.

## 1. Install Packages

```bash
pip install "pwdlib[argon2]" pyjwt
```

## 2. Password & Token Helpers (`security.py`)

```python
from datetime import datetime, timedelta, timezone
import jwt
from pwdlib import PasswordHash
from config import settings

password_hash = PasswordHash.recommended()


def hash_password(plain_password: str) -> str:
    return password_hash.hash(plain_password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    return password_hash.verify(plain_password, hashed_password)


def create_access_token(user_id: int) -> str:
    expire = datetime.now(timezone.utc) + timedelta(
        minutes=settings.access_token_expire_minutes
    )
    payload = {"sub": str(user_id), "exp": expire}
    return jwt.encode(payload, settings.secret_key, algorithm=settings.algorithm)


def decode_access_token(token: str) -> int | None:
    try:
        payload = jwt.decode(
            token, settings.secret_key, algorithms=[settings.algorithm]
        )
        return int(payload["sub"])
    except (jwt.InvalidTokenError, KeyError, ValueError):
        return None
```

## 3. Add a `User` Model

```python
from sqlalchemy import String
from sqlalchemy.orm import Mapped, mapped_column
from database import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(120), unique=True, nullable=False)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
```

## 4. Register, Login & Protect Routes

```python
from typing import Annotated
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel, ConfigDict, EmailStr, Field
from sqlalchemy import select
from sqlalchemy.orm import Session

import models
from database import get_db
from security import (
    create_access_token,
    decode_access_token,
    hash_password,
    verify_password,
)

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")


class RegisterIn(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8)


class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    email: EmailStr


@app.post("/auth/register", response_model=UserOut, status_code=201)
def register(payload: RegisterIn, db: Session = Depends(get_db)):
    exists = db.scalar(select(models.User).where(models.User.email == payload.email))
    if exists:
        raise HTTPException(status_code=409, detail="Email already registered")
    user = models.User(
        email=payload.email,
        hashed_password=hash_password(payload.password),
    )
    db.add(user)
    db.commit()
    db.refresh(user)
    return user


@app.post("/auth/login")
def login(
    form: Annotated[OAuth2PasswordRequestForm, Depends()],
    db: Session = Depends(get_db),
):
    user = db.scalar(select(models.User).where(models.User.email == form.username))
    if not user or not verify_password(form.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid email or password",
        )
    token = create_access_token(user.id)
    return {"access_token": token, "token_type": "bearer"}


def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    db: Annotated[Session, Depends(get_db)],
) -> models.User:
    user_id = decode_access_token(token)
    if user_id is None:
        raise HTTPException(status_code=401, detail="Invalid or expired token")
    user = db.get(models.User, user_id)
    if not user:
        raise HTTPException(status_code=401, detail="User not found")
    return user


@app.get("/auth/me", response_model=UserOut)
def read_me(current_user: Annotated[models.User, Depends(get_current_user)]):
    return current_user
```

Tip
{: .label .label-green }
In `/docs`, click the green **Authorize** button, enter your email as `username` and your password, and Swagger UI will automatically attach the Bearer token to every protected request!

Warning
{: .label .label-red }
JWT payloads are **Base64-encoded, not encrypted** — anyone can decode them. Store only minimal identifiers (like `sub` = user ID and `exp`), never passwords or private data.

---

## Run & Test

Make sure PostgreSQL is running and `.env` has both `DATABASE_URL` and `SECRET_KEY`. Remember to call `Base.metadata.create_all(bind=engine)` (or create the `users` table in PostgreSQL).

```bash
fastapi dev main.py
```

### Quick Test Flow (via `/docs` or `curl`)

1. Open **http://127.0.0.1:8000/docs**.
2. Call `POST /auth/register` with `{"email": "anu@example.com", "password": "strongpassword"}`.
3. Click **Authorize** (top-right), enter `anu@example.com` as `username` and `strongpassword` as `password`, then submit.
4. Call `GET /auth/me` — you get back `{"id": 1, "email": "anu@example.com"}`.
5. Clear **Authorize** and call `GET /auth/me` again — expect **`401 Unauthorized`**.

Or test from the terminal:

```bash
curl -X POST http://127.0.0.1:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"anu@example.com","password":"strongpassword"}'

curl -X POST http://127.0.0.1:8000/auth/login \
  -d "username=anu@example.com&password=strongpassword"

# Copy the returned access_token and call /auth/me
curl http://127.0.0.1:8000/auth/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```
