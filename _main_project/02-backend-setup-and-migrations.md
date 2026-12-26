---
layout: page
title: Backend Setup & Alembic
permalink: /main-project/backend-setup-and-migrations/
nav_order: 5
---

# Phase 4.1: Backend Setup & Alembic Migrations

## 1. Create Project & Virtual Environment

```powershell
mkdir hiretrack
cd hiretrack
mkdir backend
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

*(On Linux/macOS: `source .venv/bin/activate`)*

## 2. Create `requirements.txt` & Install

```text
fastapi[standard]
sqlalchemy>=2.0
psycopg[binary]
alembic
pydantic-settings
pwdlib[argon2]
pyjwt
pytest
httpx
```

```bash
pip install -r requirements.txt
```

## 3. `.env.example` & `.env`

```text
DATABASE_URL=postgresql+psycopg://postgres:yourpassword@localhost:5432/hiretrack_db
SECRET_KEY=replace-with-a-64-char-random-secret-key
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

## 4. Core Config & Database (`app/core/config.py`, `app/database.py`)

`app/core/config.py`:

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str
    secret_key: str
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30
    refresh_token_expire_days: int = 7
    allowed_origins: str = "http://localhost:5173"

    model_config = SettingsConfigDict(env_file=".env")

    @property
    def cors_origins(self) -> list[str]:
        return [o.strip() for o in self.allowed_origins.split(",") if o.strip()]


settings = Settings()
```

`app/database.py`:

```python
from collections.abc import Generator
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, Session, sessionmaker
from app.core.config import settings

engine = create_engine(settings.database_url, pool_pre_ping=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)


class Base(DeclarativeBase):
    pass


def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

## 5. SQLAlchemy Models (`app/models/`)

> **Why ORM here?** We already designed the exact SQL blueprint in [Phase 2: Schema Design]({{ '/main-project/schema-design/' | relative_url }}). Now we define the same tables, `CHECK`/`UNIQUE` constraints, foreign keys, and indexes in **Python** — and **Alembic** creates them in the empty `hiretrack_db` database automatically.

`app/models/entities.py`:

```python
from datetime import datetime
from sqlalchemy import (
    Boolean,
    CheckConstraint,
    DateTime,
    ForeignKey,
    Index,
    Integer,
    String,
    Text,
    UniqueConstraint,
    func,
)
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.database import Base


class User(Base):
    __tablename__ = "users"
    __table_args__ = (
        CheckConstraint("role IN ('candidate', 'recruiter')", name="ck_users_role"),
    )

    id: Mapped[int] = mapped_column(primary_key=True)
    full_name: Mapped[str] = mapped_column(String(100), nullable=False)
    email: Mapped[str] = mapped_column(String(120), unique=True, nullable=False, index=True)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    role: Mapped[str] = mapped_column(String(20), nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())

    jobs: Mapped[list["Job"]] = relationship(back_populates="recruiter")


class Job(Base):
    __tablename__ = "jobs"
    __table_args__ = (
        CheckConstraint(
            "job_type IN ('full-time', 'part-time', 'internship', 'remote')",
            name="ck_jobs_type",
        ),
        CheckConstraint(
            "salary_max IS NULL OR salary_min IS NULL OR salary_max >= salary_min",
            name="ck_jobs_salary_range",
        ),
        Index("idx_jobs_open_created", "is_open", "created_at"),
    )

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(150), nullable=False)
    company_name: Mapped[str] = mapped_column(String(120), nullable=False)
    location: Mapped[str] = mapped_column(String(100), nullable=False, index=True)
    job_type: Mapped[str] = mapped_column(String(20), nullable=False, index=True)
    salary_min: Mapped[int | None] = mapped_column(Integer)
    salary_max: Mapped[int | None] = mapped_column(Integer)
    description: Mapped[str] = mapped_column(Text, nullable=False)
    is_open: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    recruiter_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), nullable=False, index=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())

    recruiter: Mapped[User] = relationship(back_populates="jobs")
    applications: Mapped[list["Application"]] = relationship(back_populates="job")


class Application(Base):
    __tablename__ = "applications"
    __table_args__ = (
        UniqueConstraint("job_id", "candidate_id", name="uq_job_candidate"),
        CheckConstraint(
            "status IN ('applied', 'shortlisted', 'interview', 'offer', 'rejected')",
            name="ck_applications_status",
        ),
    )

    id: Mapped[int] = mapped_column(primary_key=True)
    job_id: Mapped[int] = mapped_column(ForeignKey("jobs.id", ondelete="CASCADE"), nullable=False, index=True)
    candidate_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), nullable=False, index=True)
    resume_url: Mapped[str] = mapped_column(String(500), nullable=False)
    cover_note: Mapped[str | None] = mapped_column(Text)
    status: Mapped[str] = mapped_column(String(20), default="applied", nullable=False)
    applied_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())

    job: Mapped[Job] = relationship(back_populates="applications")
    candidate: Mapped[User] = relationship()
```

## 6. Set Up & Run Alembic Migrations

```bash
alembic init alembic
```

Update `alembic/env.py` (near the top):

```python
from app.core.config import settings
from app.database import Base
from app.models import entities  # noqa: F401 (registers all models!)

config.set_main_option("sqlalchemy.url", settings.database_url)
target_metadata = Base.metadata
```

## Run & Verify

Make sure PostgreSQL has an empty `hiretrack_db` database, then run:

```bash
alembic revision --autogenerate -m "create initial tables"
alembic upgrade head
alembic current
```

Expected: Alembic creates `users`, `jobs`, `applications`, and prints `(head)`. Whenever you add a column later, run `alembic revision --autogenerate -m "..."` and `alembic upgrade head`!
