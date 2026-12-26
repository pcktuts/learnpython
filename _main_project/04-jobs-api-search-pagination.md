---
layout: page
title: Jobs API (Search & Pagination)
permalink: /main-project/jobs-api/
nav_order: 7
---

# Phase 4.3: Jobs API (Search, Multi-Filter, Safe Sort & Pagination)

## 1. Shared Pagination Helper (`app/schemas/common.py`)

```python
import math
from pydantic import BaseModel


class Page[T](BaseModel):
    items: list[T]
    total: int
    page: int
    page_size: int
    total_pages: int
    has_next: bool
    has_prev: bool


def build_page(items: list, total: int, page: int, page_size: int) -> dict:
    total_pages = math.ceil(total / page_size) if total > 0 else 1
    return {
        "items": items,
        "total": total,
        "page": page,
        "page_size": page_size,
        "total_pages": total_pages,
        "has_next": page < total_pages,
        "has_prev": page > 1,
    }
```

## 2. Job Schemas (`app/schemas/job.py`)

```python
from datetime import datetime
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field, model_validator

JobType = Literal["full-time", "part-time", "internship", "remote"]


class JobCreate(BaseModel):
    title: str = Field(min_length=3, max_length=150)
    company_name: str = Field(min_length=2, max_length=120)
    location: str = Field(min_length=2, max_length=100)
    job_type: JobType
    salary_min: int | None = Field(default=None, ge=0)
    salary_max: int | None = Field(default=None, ge=0)
    description: str = Field(min_length=20)

    @model_validator(mode="after")
    def check_salary_range(self):
        if self.salary_min is not None and self.salary_max is not None:
            if self.salary_max < self.salary_min:
                raise ValueError("salary_max must be >= salary_min")
        return self


class JobUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=3, max_length=150)
    location: str | None = Field(default=None, min_length=2, max_length=100)
    job_type: JobType | None = None
    salary_min: int | None = Field(default=None, ge=0)
    salary_max: int | None = Field(default=None, ge=0)
    description: str | None = Field(default=None, min_length=20)
    is_open: bool | None = None


class JobOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str
    company_name: str
    location: str
    job_type: str
    salary_min: int | None
    salary_max: int | None
    description: str
    is_open: bool
    recruiter_id: int
    created_at: datetime
```

## 3. Jobs Router (`app/routers/jobs.py`)

```python
from typing import Annotated, Literal
from fastapi import APIRouter, Depends, HTTPException, Query, Response, status
from sqlalchemy import asc, desc, func, or_, select
from sqlalchemy.orm import Session

from app.database import get_db
from app.models.entities import Job, User
from app.routers.auth import require_role
from app.schemas.common import Page, build_page
from app.schemas.job import JobCreate, JobOut, JobType, JobUpdate

router = APIRouter(prefix="/jobs", tags=["Jobs"])

DB = Annotated[Session, Depends(get_db)]
Recruiter = Annotated[User, Depends(require_role("recruiter"))]

SORT_MAP = {
    "created_at": Job.created_at,
    "salary_max": Job.salary_max,
    "title": Job.title,
}


@router.get("/", response_model=Page[JobOut])
def list_jobs(
    db: DB,
    page: int = Query(default=1, ge=1),
    page_size: int = Query(default=9, ge=1, le=50),
    search: str | None = Query(default=None, min_length=1, max_length=100),
    location: str | None = None,
    job_type: JobType | None = None,
    min_salary: int | None = Query(default=None, ge=0),
    sort_by: Literal["created_at", "salary_max", "title"] = "created_at",
    order: Literal["asc", "desc"] = "desc",
):
    stmt = select(Job).where(Job.is_open.is_(True))
    count_stmt = select(func.count(Job.id)).where(Job.is_open.is_(True))

    if search:
        term = f"%{search.strip()}%"
        cond = or_(Job.title.ilike(term), Job.company_name.ilike(term), Job.description.ilike(term))
        stmt = stmt.where(cond)
        count_stmt = count_stmt.where(cond)

    if location:
        cond = Job.location.ilike(f"%{location.strip()}%")
        stmt = stmt.where(cond)
        count_stmt = count_stmt.where(cond)

    if job_type:
        stmt = stmt.where(Job.job_type == job_type)
        count_stmt = count_stmt.where(Job.job_type == job_type)

    if min_salary is not None:
        cond = Job.salary_max >= min_salary
        stmt = stmt.where(cond)
        count_stmt = count_stmt.where(cond)

    sort_col = SORT_MAP[sort_by]
    order_expr = asc(sort_col) if order == "asc" else desc(sort_col)
    offset = (page - 1) * page_size

    total = db.scalar(count_stmt) or 0
    items = db.scalars(
        stmt.order_by(order_expr, Job.id.desc()).offset(offset).limit(page_size)
    ).all()

    return build_page(items, total, page, page_size)


@router.get("/mine", response_model=list[JobOut])
def my_posted_jobs(db: DB, recruiter: Recruiter):
    stmt = select(Job).where(Job.recruiter_id == recruiter.id).order_by(Job.created_at.desc())
    return db.scalars(stmt).all()


@router.get("/{job_id}", response_model=JobOut)
def get_job(job_id: int, db: DB):
    job = db.get(Job, job_id)
    if not job:
        raise HTTPException(status_code=404, detail="Job not found")
    return job


@router.post("/", response_model=JobOut, status_code=201)
def create_job(payload: JobCreate, db: DB, recruiter: Recruiter):
    job = Job(**payload.model_dump(), recruiter_id=recruiter.id)
    db.add(job)
    db.commit()
    db.refresh(job)
    return job


@router.patch("/{job_id}", response_model=JobOut)
def update_job(job_id: int, payload: JobUpdate, db: DB, recruiter: Recruiter):
    job = db.get(Job, job_id)
    if not job:
        raise HTTPException(status_code=404, detail="Job not found")
    if job.recruiter_id != recruiter.id:
        raise HTTPException(status_code=403, detail="You can only edit your own jobs")
    for k, v in payload.model_dump(exclude_unset=True).items():
        setattr(job, k, v)
    db.commit()
    db.refresh(job)
    return job


@router.delete("/{job_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_job(job_id: int, db: DB, recruiter: Recruiter):
    job = db.get(Job, job_id)
    if not job:
        raise HTTPException(status_code=404, detail="Job not found")
    if job.recruiter_id != recruiter.id:
        raise HTTPException(status_code=403, detail="You can only delete your own jobs")
    db.delete(job)
    db.commit()
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

## Run & Test

```bash
fastapi dev app/main.py
```

```bash
# Public search + filter + sort + pagination
curl "http://127.0.0.1:8000/jobs/?search=python&job_type=remote&min_salary=500000&sort_by=salary_max&order=desc&page=1&page_size=5"

# Invalid sort_by -> blocked with 422
curl -i "http://127.0.0.1:8000/jobs/?sort_by=invalid"
```
