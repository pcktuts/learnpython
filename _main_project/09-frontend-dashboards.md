---
layout: page
title: "Frontend: Auth & Dashboards"
permalink: /main-project/frontend-dashboards/
nav_order: 13
---

# Phase 5.4: Auth Pages, Dashboards & `NotFoundPage`

All pages compose the exact same reusable UI primitives from `components/ui/` — zero duplicated styling!

---

## 1. `src/pages/LoginPage.jsx` & `RegisterPage.jsx`

`src/pages/LoginPage.jsx`:

```jsx
import { useState } from "react";
import { Link, useNavigate } from "react-router";
import Alert from "../components/ui/Alert";
import Button from "../components/ui/Button";
import Card from "../components/ui/Card";
import Input from "../components/ui/Input";
import { useAuth } from "../context/AuthContext";

export default function LoginPage() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const [form, setForm] = useState({ email: "", password: "" });
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e) {
    e.preventDefault();
    setError("");
    setLoading(true);
    try {
      await login(form.email, form.password);
      navigate("/");
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }

  return (
    <div className="mx-auto max-w-md pt-6">
      <Card>
        <h1 className="text-xl font-bold text-gray-900">Sign In to HireTrack</h1>
        <form onSubmit={handleSubmit} className="mt-5 space-y-4">
          <Input
            label="Email"
            type="email"
            required
            value={form.email}
            onChange={(e) => setForm({ ...form, email: e.target.value })}
          />
          <Input
            label="Password"
            type="password"
            required
            value={form.password}
            onChange={(e) => setForm({ ...form, password: e.target.value })}
          />
          <Alert type="error">{error}</Alert>
          <Button type="submit" loading={loading} className="w-full">Sign In</Button>
        </form>
        <p className="mt-4 text-center text-sm text-gray-600">
          New here? <Link to="/register" className="font-semibold text-indigo-600 hover:underline">Create an account</Link>
        </p>
      </Card>
    </div>
  );
}
```

`src/pages/RegisterPage.jsx`:

```jsx
import { useState } from "react";
import { Link, useNavigate } from "react-router";
import Alert from "../components/ui/Alert";
import Button from "../components/ui/Button";
import Card from "../components/ui/Card";
import Input from "../components/ui/Input";
import Select from "../components/ui/Select";
import { ROLE_OPTIONS } from "../constants/jobOptions";
import { useAuth } from "../context/AuthContext";

export default function RegisterPage() {
  const { register } = useAuth();
  const navigate = useNavigate();
  const [form, setForm] = useState({ full_name: "", email: "", password: "", role: "candidate" });
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e) {
    e.preventDefault();
    setError("");
    setLoading(true);
    try {
      await register(form);
      navigate("/login");
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }

  return (
    <div className="mx-auto max-w-md pt-6">
      <Card>
        <h1 className="text-xl font-bold text-gray-900">Create Account</h1>
        <form onSubmit={handleSubmit} className="mt-5 space-y-4">
          <Input
            label="Full Name"
            required
            value={form.full_name}
            onChange={(e) => setForm({ ...form, full_name: e.target.value })}
          />
          <Input
            label="Email"
            type="email"
            required
            value={form.email}
            onChange={(e) => setForm({ ...form, email: e.target.value })}
          />
          <Input
            label="Password"
            type="password"
            minLength={8}
            required
            value={form.password}
            onChange={(e) => setForm({ ...form, password: e.target.value })}
          />
          <Select
            label="Account Type"
            value={form.role}
            options={ROLE_OPTIONS}
            onChange={(e) => setForm({ ...form, role: e.target.value })}
          />
          <Alert type="error">{error}</Alert>
          <Button type="submit" loading={loading} className="w-full">Create Account</Button>
        </form>
        <p className="mt-4 text-center text-sm text-gray-600">
          Already have an account? <Link to="/login" className="font-semibold text-indigo-600 hover:underline">Sign In</Link>
        </p>
      </Card>
    </div>
  );
}
```

---

## 2. `src/pages/CandidateDashboard.jsx`

```jsx
import { useEffect, useState } from "react";
import { Link } from "react-router";
import Alert from "../components/ui/Alert";
import Badge from "../components/ui/Badge";
import Button from "../components/ui/Button";
import Card from "../components/ui/Card";
import EmptyState from "../components/ui/EmptyState";
import Spinner from "../components/ui/Spinner";
import { STATUS_TONE } from "../constants/jobOptions";
import { useAuth } from "../context/AuthContext";
import { apiRequest } from "../lib/api";

export default function CandidateDashboard() {
  const { token } = useAuth();
  const [apps, setApps] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const controller = new AbortController();
    apiRequest("/applications/me", { token, signal: controller.signal })
      .then(setApps)
      .catch((err) => err.name !== "AbortError" && setError(err.message))
      .finally(() => setLoading(false));
    return () => controller.abort();
  }, [token]);

  async function withdraw(id) {
    try {
      await apiRequest(`/applications/${id}`, { method: "DELETE", token });
      setApps((prev) => prev.filter((a) => a.id !== id));
    } catch (err) {
      setError(err.message);
    }
  }

  if (loading) return <Spinner label="Loading your applications..." />;

  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">My Applications</h1>
      <Alert type="error">{error}</Alert>

      {apps.length === 0 ? (
        <EmptyState
          title="No applications yet"
          description="Browse open roles and apply in seconds."
          action={<Link to="/"><Button>Browse Jobs</Button></Link>}
        />
      ) : (
        <Card className="overflow-x-auto p-0">
          <table className="min-w-full divide-y divide-gray-200 text-sm">
            <thead className="bg-gray-50 text-left font-semibold text-gray-600">
              <tr>
                <th className="px-4 py-3">Job</th>
                <th className="px-4 py-3">Resume</th>
                <th className="px-4 py-3">Status</th>
                <th className="px-4 py-3 text-right">Action</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-gray-100">
              {apps.map((app) => (
                <tr key={app.id}>
                  <td className="px-4 py-3">
                    <Link to={`/jobs/${app.job_id}`} className="font-medium text-indigo-600 hover:underline">
                      Job #{app.job_id}
                    </Link>
                  </td>
                  <td className="px-4 py-3">
                    <a href={app.resume_url} target="_blank" rel="noreferrer" className="text-indigo-600 hover:underline">
                      View PDF ↗
                    </a>
                  </td>
                  <td className="px-4 py-3">
                    <Badge tone={STATUS_TONE[app.status]}>{app.status}</Badge>
                  </td>
                  <td className="px-4 py-3 text-right">
                    <Button variant="ghost" size="sm" className="text-red-600 hover:bg-red-50" onClick={() => withdraw(app.id)}>
                      Withdraw
                    </Button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </Card>
      )}
    </div>
  );
}
```

---

## 3. `src/pages/RecruiterDashboard.jsx`

Notice the dropdown **only lists valid next statuses** from `ALLOWED_TRANSITIONS` — matching the backend state machine!

```jsx
import { useEffect, useState } from "react";
import Alert from "../components/ui/Alert";
import Badge from "../components/ui/Badge";
import Button from "../components/ui/Button";
import Card from "../components/ui/Card";
import EmptyState from "../components/ui/EmptyState";
import Select from "../components/ui/Select";
import Spinner from "../components/ui/Spinner";
import { ALLOWED_TRANSITIONS, STATUS_TONE } from "../constants/jobOptions";
import { useAuth } from "../context/AuthContext";
import { apiRequest } from "../lib/api";

export default function RecruiterDashboard() {
  const { token } = useAuth();
  const [stats, setStats] = useState({ total_jobs: 0, total_applications: 0, by_status: {} });
  const [jobs, setJobs] = useState([]);
  const [applicants, setApplicants] = useState([]);
  const [selectedJobId, setSelectedJobId] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    Promise.all([
      apiRequest("/recruiter/stats", { token }),
      apiRequest("/jobs/mine", { token }),
    ])
      .then(([s, j]) => {
        setStats(s);
        setJobs(j);
      })
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, [token]);

  async function viewApplicants(jobId) {
    setSelectedJobId(jobId);
    setError("");
    try {
      setApplicants(await apiRequest(`/jobs/${jobId}/applications`, { token }));
    } catch (err) {
      setError(err.message);
    }
  }

  async function changeStatus(appId, status) {
    setError("");
    try {
      const updated = await apiRequest(`/applications/${appId}/status`, {
        method: "PATCH",
        token,
        body: { status },
      });
      setApplicants((prev) => prev.map((a) => (a.id === appId ? updated : a)));
      setStats(await apiRequest("/recruiter/stats", { token }));
    } catch (err) {
      setError(err.message);
    }
  }

  if (loading) return <Spinner label="Loading dashboard..." />;

  return (
    <div className="space-y-8">
      <h1 className="text-2xl font-bold">Recruiter Dashboard</h1>
      <Alert type="error">{error}</Alert>

      <div className="grid grid-cols-1 gap-4 sm:grid-cols-3">
        <Card>
          <p className="text-sm text-gray-500">Posted Jobs</p>
          <p className="mt-1 text-2xl font-bold">{stats.total_jobs}</p>
        </Card>
        <Card>
          <p className="text-sm text-gray-500">Total Applications</p>
          <p className="mt-1 text-2xl font-bold">{stats.total_applications}</p>
        </Card>
        <Card>
          <p className="text-sm text-gray-500">Offers Extended</p>
          <p className="mt-1 text-2xl font-bold text-green-700">{stats.by_status?.offer || 0}</p>
        </Card>
      </div>

      <section className="space-y-3">
        <h2 className="text-lg font-semibold">My Posted Jobs</h2>
        {jobs.length === 0 ? (
          <EmptyState title="No jobs posted yet" description="Create your first job post from the API or add a Post Job form." />
        ) : (
          <div className="grid grid-cols-1 gap-3 sm:grid-cols-2">
            {jobs.map((job) => (
              <Card key={job.id} className="flex items-center justify-between">
                <div>
                  <p className="font-semibold text-gray-900">{job.title}</p>
                  <p className="text-sm text-gray-500">{job.location} · {job.job_type}</p>
                </div>
                <Button
                  variant={selectedJobId === job.id ? "primary" : "secondary"}
                  size="sm"
                  onClick={() => viewApplicants(job.id)}
                >
                  Applicants
                </Button>
              </Card>
            ))}
          </div>
        )}
      </section>

      {selectedJobId && (
        <section className="space-y-3">
          <h2 className="text-lg font-semibold">Applicants for Job #{selectedJobId}</h2>
          {applicants.length === 0 ? (
            <EmptyState title="No applicants yet" />
          ) : (
            <Card className="overflow-x-auto p-0">
              <table className="min-w-full divide-y divide-gray-200 text-sm">
                <thead className="bg-gray-50 text-left font-semibold text-gray-600">
                  <tr>
                    <th className="px-4 py-3">Candidate</th>
                    <th className="px-4 py-3">Resume</th>
                    <th className="px-4 py-3">Status</th>
                    <th className="px-4 py-3">Move To</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-gray-100">
                  {applicants.map((a) => {
                    const nextStates = ALLOWED_TRANSITIONS[a.status] || [];
                    return (
                      <tr key={a.id}>
                        <td className="px-4 py-3 font-medium">Candidate #{a.candidate_id}</td>
                        <td className="px-4 py-3">
                          <a href={a.resume_url} target="_blank" rel="noreferrer" className="text-indigo-600 hover:underline">
                            View PDF ↗
                          </a>
                        </td>
                        <td className="px-4 py-3">
                          <Badge tone={STATUS_TONE[a.status]}>{a.status}</Badge>
                        </td>
                        <td className="px-4 py-3">
                          {nextStates.length === 0 ? (
                            <span className="text-xs text-gray-400">Final stage</span>
                          ) : (
                            <Select
                              value=""
                              options={[
                                { value: "", label: "Update..." },
                                ...nextStates.map((s) => ({ value: s, label: s })),
                              ]}
                              onChange={(e) => e.target.value && changeStatus(a.id, e.target.value)}
                              className="w-36 py-1 text-xs"
                            />
                          )}
                        </td>
                      </tr>
                    );
                  })}
                </tbody>
              </table>
            </Card>
          )}
        </section>
      )}
    </div>
  );
}
```

## 4. `src/pages/NotFoundPage.jsx`

```jsx
import { Link } from "react-router";
import Button from "../components/ui/Button";
import EmptyState from "../components/ui/EmptyState";

export default function NotFoundPage() {
  return (
    <EmptyState
      title="404 — Page Not Found"
      description="The page you are looking for does not exist."
      action={<Link to="/"><Button>Back to Jobs</Button></Link>}
    />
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

Verify `/register`, `/login`, `/applications` (candidate), `/recruiter` (recruiter), and an invalid URL like `/nope` (`NotFoundPage`).
