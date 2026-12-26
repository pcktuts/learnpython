---
layout: page
title: Applications Workflow & Stats
permalink: /main-project/applications-workflow/
nav_order: 8
---

# Phase 4.4: Applications Workflow, Stats & `app/main.py`

Real backends enforce **valid status transitions** (a rejected applicant shouldn't magically jump straight to `offer` by mistake) and return **aggregated dashboard stats** straight from PostgreSQL.

## 1. Schemas (`app/schemas/application.py`)

```python
from datetime import datetime
from typing import Literal
from pydantic import BaseModel, ConfigDict, HttpUrl

AppStatus = Literal["applied", "shortlisted", "interview", "offer", "rejected"]


class ApplyIn(BaseModel):
    resume_url: HttpUrl
    cover_note: str | None = None


class StatusUpdateIn(BaseModel):
    status: AppStatus


class ApplicationOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    job_id: int
    candidate_id: int
    resume_url: str
    cover_note: str | None
    status: str
    applied_at: datetime
```

## 2. Applications Router (`app/routers/applications.py`)

```python
from typing import Annotated
from fastapi import APIRouter, Depends, HTTPException, Response, status
from sqlalchemy import func, select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from app.database import get_db
from app.models.entities import Application, Job, User
from app.routers.auth import require_role
from app.schemas.application import ApplicationOut, ApplyIn, StatusUpdateIn

router = APIRouter(tags=["Applications"])

DB = Annotated[Session, Depends(get_db)]
Candidate = Annotated[User, Depends(require_role("candidate"))]
Recruiter = Annotated[User, Depends(require_role("recruiter"))]

ALLOWED_TRANSITIONS = {
    "applied": {"shortlisted", "interview", "rejected"},
    "shortlisted": {"interview", "rejected"},
    "interview": {"offer", "rejected"},
    "offer": set(),
    "rejected": set(),
}


@router.post("/jobs/{job_id}/apply", response_model=ApplicationOut, status_code=201)
def apply_to_job(job_id: int, payload: ApplyIn, db: DB, candidate: Candidate):
    job = db.get(Job, job_id)
    if not job or not job.is_open:
        raise HTTPException(status_code=404, detail="Open job not found")

    app_record = Application(
        job_id=job_id,
        candidate_id=candidate.id,
        resume_url=str(payload.resume_url),
        cover_note=payload.cover_note,
    )
    db.add(app_record)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        raise HTTPException(status_code=409, detail="You already applied to this job")
    db.refresh(app_record)
    return app_record


@router.get("/applications/me", response_model=list[ApplicationOut])
def my_applications(db: DB, candidate: Candidate):
    stmt = (
        select(Application)
        .where(Application.candidate_id == candidate.id)
        .order_by(Application.applied_at.desc())
    )
    return db.scalars(stmt).all()


@router.delete("/applications/{app_id}", status_code=status.HTTP_204_NO_CONTENT)
def withdraw_application(app_id: int, db: DB, candidate: Candidate):
    rec = db.get(Application, app_id)
    if not rec:
        raise HTTPException(status_code=404, detail="Application not found")
    if rec.candidate_id != candidate.id:
        raise HTTPException(status_code=403, detail="Not your application")
    db.delete(rec)
    db.commit()
    return Response(status_code=status.HTTP_204_NO_CONTENT)


@router.get("/jobs/{job_id}/applications", response_model=list[ApplicationOut])
def list_job_applicants(job_id: int, db: DB, recruiter: Recruiter):
    job = db.get(Job, job_id)
    if not job:
        raise HTTPException(status_code=404, detail="Job not found")
    if job.recruiter_id != recruiter.id:
        raise HTTPException(status_code=403, detail="Not your job posting")
    stmt = (
        select(Application)
        .where(Application.job_id == job_id)
        .order_by(Application.applied_at.desc())
    )
    return db.scalars(stmt).all()


@router.patch("/applications/{app_id}/status", response_model=ApplicationOut)
def update_status(app_id: int, payload: StatusUpdateIn, db: DB, recruiter: Recruiter):
    rec = db.get(Application, app_id)
    if not rec:
        raise HTTPException(status_code=404, detail="Application not found")
    if rec.job.recruiter_id != recruiter.id:
        raise HTTPException(status_code=403, detail="Not allowed to update this application")
    if payload.status not in ALLOWED_TRANSITIONS[rec.status]:
        raise HTTPException(
            status_code=400,
            detail=f"Cannot move application from '{rec.status}' to '{payload.status}'",
        )
    rec.status = payload.status
    db.commit()
    db.refresh(rec)
    return rec


@router.get("/recruiter/stats")
def recruiter_stats(db: DB, recruiter: Recruiter):
    total_jobs = db.scalar(
        select(func.count(Job.id)).where(Job.recruiter_id == recruiter.id)
    ) or 0
    rows = db.execute(
        select(Application.status, func.count(Application.id))
        .join(Job, Application.job_id == Job.id)
        .where(Job.recruiter_id == recruiter.id)
        .group_by(Application.status)
    ).all()
    by_status = {status_name: count for status_name, count in rows}
    return {
        "total_jobs": total_jobs,
        "total_applications": sum(by_status.values()),
        "by_status": by_status,
    }
```

## 3. Wire Everything in `app/main.py`

```python
import logging
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.core.config import settings
from app.routers import applications, auth, jobs

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")

app = FastAPI(title="HireTrack API", version="1.0.0")

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


@app.get("/health", tags=["System"])
def health():
    return {"status": "ok"}


app.include_router(auth.router)
app.include_router(jobs.router)
app.include_router(applications.router)
```

## Run & Test

```bash
fastapi dev app/main.py
```

In **http://127.0.0.1:8000/docs**:
1. Authorize as **recruiter**, call `POST /jobs/` to create a job.
2. Authorize as **candidate**, call `POST /jobs/1/apply` twice — verify **201**, then **409 Conflict**!
3. Authorize back as **recruiter**, move status `applied → shortlisted` (`200`), then try `shortlisted → applied` (`400`).
4. Call `GET /recruiter/stats` — verify grouped SQL counts.
