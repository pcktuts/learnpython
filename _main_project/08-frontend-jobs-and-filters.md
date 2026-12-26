---
layout: page
title: "Frontend: Job Board & Filters"
permalink: /main-project/frontend-jobs/
nav_order: 12
---

# Phase 5.3: Job Board (Feature Components + URL Sync + Debounce)

Notice how clean `JobsPage.jsx` becomes once we compose our reusable UI primitives (`Card`, `Badge`, `Input`, `Select`, `Pagination`, `Spinner`, `EmptyState`, `Alert`) with two focused feature components (`JobFilters`, `JobCard`) and `useDebounce`!

---

## 1. `src/components/jobs/JobCard.jsx`

```jsx
import { Link } from "react-router";
import Badge from "../ui/Badge";
import Card from "../ui/Card";
import { JOB_TYPE_TONE } from "../../constants/jobOptions";

export default function JobCard({ job }) {
  const salaryLabel = job.salary_max
    ? `Up to ₹${job.salary_max.toLocaleString("en-IN")}`
    : "Salary undisclosed";

  return (
    <Card className="flex flex-col justify-between transition hover:shadow-md">
      <div>
        <Badge tone={JOB_TYPE_TONE[job.job_type] || "gray"}>{job.job_type}</Badge>
        <h2 className="mt-2.5 text-lg font-semibold text-gray-900">{job.title}</h2>
        <p className="text-sm text-gray-600">
          {job.company_name} · {job.location}
        </p>
      </div>

      <div className="mt-4 flex items-center justify-between border-t border-gray-100 pt-3">
        <span className="text-sm font-semibold text-gray-800">{salaryLabel}</span>
        <Link to={`/jobs/${job.id}`} className="text-sm font-semibold text-indigo-600 hover:underline">
          View →
        </Link>
      </div>
    </Card>
  );
}
```

## 2. `src/components/jobs/JobFilters.jsx`

```jsx
import Card from "../ui/Card";
import Input from "../ui/Input";
import Select from "../ui/Select";
import Button from "../ui/Button";
import { JOB_TYPES, SORT_OPTIONS } from "../../constants/jobOptions";

export default function JobFilters({ search, location, jobType, sortBy, onChange, onReset }) {
  const hasFilters = Boolean(search || location || jobType || sortBy !== "created_at");

  return (
    <aside className="h-fit">
      <Card className="space-y-4">
        <div className="flex items-center justify-between">
          <h2 className="text-sm font-bold text-gray-900">Filters</h2>
          {hasFilters && (
            <Button variant="ghost" size="sm" onClick={onReset}>
              Clear
            </Button>
          )}
        </div>

        <Input
          label="Search"
          type="search"
          value={search}
          onChange={(e) => onChange("search", e.target.value)}
          placeholder="Python, React, Acme..."
        />
        <Input
          label="Location"
          type="text"
          value={location}
          onChange={(e) => onChange("location", e.target.value)}
          placeholder="Kochi, Remote..."
        />
        <Select
          label="Job Type"
          value={jobType}
          options={JOB_TYPES}
          onChange={(e) => onChange("job_type", e.target.value)}
        />
        <Select
          label="Sort By"
          value={sortBy}
          options={SORT_OPTIONS}
          onChange={(e) => onChange("sort_by", e.target.value)}
        />
      </Card>
    </aside>
  );
}
```

---

## 3. `src/pages/JobsPage.jsx`

```jsx
import { useEffect, useState } from "react";
import { useSearchParams } from "react-router";
import JobCard from "../components/jobs/JobCard";
import JobFilters from "../components/jobs/JobFilters";
import Alert from "../components/ui/Alert";
import Button from "../components/ui/Button";
import EmptyState from "../components/ui/EmptyState";
import Pagination from "../components/ui/Pagination";
import Spinner from "../components/ui/Spinner";
import { useDebounce } from "../hooks/useDebounce";
import { apiRequest } from "../lib/api";

const EMPTY_PAGE = { items: [], page: 1, total_pages: 1, has_prev: false, has_next: false, total: 0 };

export default function JobsPage() {
  const [params, setParams] = useSearchParams();
  const [data, setData] = useState(EMPTY_PAGE);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  const search = params.get("search") || "";
  const location = params.get("location") || "";
  const jobType = params.get("job_type") || "";
  const sortBy = params.get("sort_by") || "created_at";
  const page = Number(params.get("page") || 1);

  // Debounce free-text inputs so we don't spam FastAPI on every keystroke!
  const debouncedSearch = useDebounce(search, 300);
  const debouncedLocation = useDebounce(location, 300);

  function updateParam(key, value) {
    const next = new URLSearchParams(params);
    if (value) next.set(key, value);
    else next.delete(key);
    if (key !== "page") next.set("page", "1");
    setParams(next);
  }

  function resetFilters() {
    setParams({});
  }

  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    setError("");

    const qs = new URLSearchParams({ page, page_size: 8, sort_by: sortBy, order: "desc" });
    if (debouncedSearch) qs.set("search", debouncedSearch);
    if (debouncedLocation) qs.set("location", debouncedLocation);
    if (jobType) qs.set("job_type", jobType);

    apiRequest(`/jobs/?${qs}`, { signal: controller.signal })
      .then(setData)
      .catch((err) => {
        if (err.name !== "AbortError") setError(err.message);
      })
      .finally(() => setLoading(false));

    return () => controller.abort();
  }, [debouncedSearch, debouncedLocation, jobType, sortBy, page]);

  return (
    <div className="space-y-6">
      <div>
        <h1 className="text-2xl font-bold text-gray-900 sm:text-3xl">Find Your Next Role</h1>
        <p className="text-sm text-gray-600">{data.total} open positions</p>
      </div>

      <div className="grid grid-cols-1 gap-6 lg:grid-cols-4">
        <JobFilters
          search={search}
          location={location}
          jobType={jobType}
          sortBy={sortBy}
          onChange={updateParam}
          onReset={resetFilters}
        />

        <section className="lg:col-span-3">
          <Alert type="error">{error}</Alert>
          {loading && <Spinner label="Loading jobs..." />}

          {!loading && !error && data.items.length === 0 && (
            <EmptyState
              title="No matching jobs"
              description="Try adjusting your search keywords or clearing filters."
              action={<Button variant="secondary" onClick={resetFilters}>Reset Filters</Button>}
            />
          )}

          {!loading && !error && data.items.length > 0 && (
            <>
              <div className="grid grid-cols-1 gap-4 sm:grid-cols-2">
                {data.items.map((job) => (
                  <JobCard key={job.id} job={job} />
                ))}
              </div>
              <Pagination
                page={data.page}
                totalPages={data.total_pages}
                hasPrev={data.has_prev}
                hasNext={data.has_next}
                onPageChange={(nextPage) => updateParam("page", String(nextPage))}
              />
            </>
          )}
        </section>
      </div>
    </div>
  );
}
```

---

## 4. `src/pages/JobDetailPage.jsx`

```jsx
import { useEffect, useState } from "react";
import { Link, useParams } from "react-router";
import Alert from "../components/ui/Alert";
import Badge from "../components/ui/Badge";
import Button from "../components/ui/Button";
import Card from "../components/ui/Card";
import Input from "../components/ui/Input";
import Spinner from "../components/ui/Spinner";
import { useAuth } from "../context/AuthContext";
import { apiRequest } from "../lib/api";

export default function JobDetailPage() {
  const { id } = useParams();
  const { token, user } = useAuth();
  const [job, setJob] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");
  const [form, setForm] = useState({ resume_url: "", cover_note: "" });
  const [submitting, setSubmitting] = useState(false);
  const [feedback, setFeedback] = useState({ type: "", text: "" });

  useEffect(() => {
    const controller = new AbortController();
    apiRequest(`/jobs/${id}`, { signal: controller.signal })
      .then(setJob)
      .catch((err) => err.name !== "AbortError" && setError(err.message))
      .finally(() => setLoading(false));
    return () => controller.abort();
  }, [id]);

  async function handleApply(e) {
    e.preventDefault();
    setSubmitting(true);
    setFeedback({ type: "", text: "" });
    try {
      await apiRequest(`/jobs/${id}/apply`, { method: "POST", token, body: form });
      setFeedback({ type: "success", text: "Application submitted successfully!" });
      setForm({ resume_url: "", cover_note: "" });
    } catch (err) {
      setFeedback({ type: "error", text: err.message });
    } finally {
      setSubmitting(false);
    }
  }

  if (loading) return <Spinner label="Loading job details..." />;
  if (error || !job) return <Alert type="error">{error || "Job not found."}</Alert>;

  return (
    <div className="mx-auto max-w-3xl space-y-6">
      <Link to="/" className="text-sm font-semibold text-indigo-600 hover:underline">
        ← Back to Jobs
      </Link>

      <Card>
        <div className="flex flex-wrap items-start justify-between gap-2">
          <div>
            <h1 className="text-2xl font-bold text-gray-900">{job.title}</h1>
            <p className="mt-1 text-sm text-gray-600">
              {job.company_name} · {job.location} · {job.job_type}
            </p>
          </div>
          <Badge tone={job.is_open ? "green" : "gray"}>{job.is_open ? "Open" : "Closed"}</Badge>
        </div>
        <hr className="my-5 border-gray-100" />
        <h2 className="text-sm font-bold text-gray-900">About the Role</h2>
        <p className="mt-2 whitespace-pre-line text-sm leading-relaxed text-gray-700">{job.description}</p>
      </Card>

      {user?.role === "candidate" && job.is_open && (
        <Card>
          <h2 className="mb-4 text-lg font-semibold">Apply for this Role</h2>
          <form onSubmit={handleApply} className="space-y-4">
            <Input
              label="Resume URL"
              type="url"
              required
              placeholder="https://drive.google.com/..."
              value={form.resume_url}
              onChange={(e) => setForm({ ...form, resume_url: e.target.value })}
            />
            <div className="space-y-1">
              <label htmlFor="cover-note" className="block text-sm font-medium text-gray-700">
                Cover Note (optional)
              </label>
              <textarea
                id="cover-note"
                rows={3}
                value={form.cover_note}
                onChange={(e) => setForm({ ...form, cover_note: e.target.value })}
                placeholder="Short note about your projects..."
                className="w-full rounded-lg border border-gray-300 px-3 py-2 text-sm focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-100"
              />
            </div>
            <Alert type={feedback.type}>{feedback.text}</Alert>
            <Button type="submit" loading={submitting}>Submit Application</Button>
          </form>
        </Card>
      )}
    </div>
  );
}
```

## Run & Test

```bash
# Terminal 1 (backend/)
fastapi dev app/main.py

# Terminal 2 (frontend/)
npm run dev
```

Open **http://localhost:5173** — watch DevTools **Network** tab while typing `"python"` in Search to verify `useDebounce` fires only **one** request!
