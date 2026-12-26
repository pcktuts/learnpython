---
layout: page
title: Auth & Role-Based Access
permalink: /main-project/auth-and-rbac/
nav_order: 6
---

# Phase 4.2: Authentication (Access + Refresh JWT) & RBAC

Production apps separate **Authentication** (*who are you?*) from **Authorization / RBAC** (*what are you allowed to do?*).

## 1. Security Helpers (`app/core/security.py`)

```python
from datetime import datetime, timedelta, timezone
import jwt
from pwdlib import PasswordHash
from app.core.config import settings

password_hash = PasswordHash.recommended()


def hash_password(plain: str) -> str:
    return password_hash.hash(plain)


def verify_password(plain: str, hashed: str) -> bool:
    return password_hash.verify(plain, hashed)


def create_token(user_id: int, role: str, token_type: str, expires_delta: timedelta) -> str:
    payload = {
        "sub": str(user_id),
        "role": role,
        "type": token_type,  # "access" or "refresh"
        "exp": datetime.now(timezone.utc) + expires_delta,
    }
    return jwt.encode(payload, settings.secret_key, algorithm=settings.algorithm)


def create_token_pair(user_id: int, role: str) -> dict[str, str]:
    access = create_token(
        user_id, role, "access", timedelta(minutes=settings.access_token_expire_minutes)
    )
    refresh = create_token(
        user_id, role, "refresh", timedelta(days=settings.refresh_token_expire_days)
    )
    return {"access_token": access, "refresh_token": refresh, "token_type": "bearer"}


def decode_token(token: str, expected_type: str = "access") -> dict | None:
    try:
        payload = jwt.decode(token, settings.secret_key, algorithms=[settings.algorithm])
        if payload.get("type") != expected_type:
            return None
        return payload
    except jwt.InvalidTokenError:
        return None
```

## 2. Schemas (`app/schemas/auth.py`)

```python
from typing import Literal
from pydantic import BaseModel, ConfigDict, EmailStr, Field


class RegisterIn(BaseModel):
    full_name: str = Field(min_length=2, max_length=100)
    email: EmailStr
    password: str = Field(min_length=8, max_length=100)
    role: Literal["candidate", "recruiter"]


class RefreshIn(BaseModel):
    refresh_token: str


class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    full_name: str
    email: EmailStr
    role: str
```

## 3. Auth Router & `require_role` Dependency (`app/routers/auth.py`)

```python
from typing import Annotated
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from sqlalchemy import select
from sqlalchemy.orm import Session

from app.core.security import create_token_pair, decode_token, hash_password, verify_password
from app.database import get_db
from app.models.entities import User
from app.schemas.auth import RefreshIn, RegisterIn, UserOut

router = APIRouter(prefix="/auth", tags=["Auth"])
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")

DB = Annotated[Session, Depends(get_db)]


def get_current_user(token: Annotated[str, Depends(oauth2_scheme)], db: DB) -> User:
    payload = decode_token(token, expected_type="access")
    if not payload:
        raise HTTPException(status_code=401, detail="Invalid or expired token")
    user = db.get(User, int(payload["sub"]))
    if not user:
        raise HTTPException(status_code=401, detail="User not found")
    return user


def require_role(*roles: str):
    def checker(user: Annotated[User, Depends(get_current_user)]) -> User:
        if user.role not in roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Requires role: {', '.join(roles)}",
            )
        return user

    return checker


@router.post("/register", response_model=UserOut, status_code=201)
def register(payload: RegisterIn, db: DB):
    email = payload.email.lower()
    if db.scalar(select(User).where(User.email == email)):
        raise HTTPException(status_code=409, detail="Email already registered")
    user = User(
        full_name=payload.full_name.strip(),
        email=email,
        hashed_password=hash_password(payload.password),
        role=payload.role,
    )
    db.add(user)
    db.commit()
    db.refresh(user)
    return user


@router.post("/login")
def login(form: Annotated[OAuth2PasswordRequestForm, Depends()], db: DB):
    user = db.scalar(select(User).where(User.email == form.username.lower()))
    if not user or not verify_password(form.password, user.hashed_password):
        raise HTTPException(status_code=401, detail="Invalid email or password")
    return create_token_pair(user.id, user.role)


@router.post("/refresh")
def refresh_tokens(payload: RefreshIn, db: DB):
    data = decode_token(payload.refresh_token, expected_type="refresh")
    if not data:
        raise HTTPException(status_code=401, detail="Invalid or expired refresh token")
    user = db.get(User, int(data["sub"]))
    if not user:
        raise HTTPException(status_code=401, detail="User not found")
    return create_token_pair(user.id, user.role)


@router.get("/me", response_model=UserOut)
def read_me(user: Annotated[User, Depends(get_current_user)]):
    return user
```

## Run & Test

Start the app (after wiring `app/main.py` in Step 5 or including `auth.router`):

```bash
fastapi dev app/main.py
```

In **http://127.0.0.1:8000/docs**:
1. Register a `recruiter` (`hr@acme.com`) and a `candidate` (`anu@example.com`).
2. Call `POST /auth/login` — copy `access_token` and `refresh_token`.
3. Test `POST /auth/refresh` returns a fresh token pair.
4. Click **Authorize** and call `GET /auth/me`.
