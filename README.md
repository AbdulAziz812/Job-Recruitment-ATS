# Job Recruitment & Applicant Tracking System

A recruitment platform with separate workspaces for candidates, recruiters and admins. n8n sends the emails and produces AI summaries of applications. The AI supports the review; people make every hiring decision.

![Recruiter overview](docs/screenshots/1-recruiter-overview.png)

*Screenshots use invented sample data.*

## What each role can do

| Role | Features |
|---|---|
| **Candidate** | Upload PDF CVs, apply for jobs, track each application, withdraw and re-apply, see scheduled interviews |
| **Recruiter** | Review applicants for assigned jobs, open CVs through temporary links, move stages, schedule interviews, add private notes, read AI summaries |
| **Admin** | Create, open and close jobs, assign or remove recruiters, manage recruiter accounts, monitor the pipeline |

## Rules the backend enforces

- Stages move one step at a time: Applied → Shortlisted → Interview → Offer → Hired. An application can be rejected at any stage before it is final.
- Interviews must be in the future and cannot overlap another interview for the same recruiter.
- A job closes automatically when all its openings are filled.
- A candidate can have only one active application per job.
- CVs must be PDF files, up to 2 MB by default, and open through links that expire after 10 minutes.
- Recruiters can only act on jobs assigned to them.

## AI summaries

n8n reads the CV and the job requirements, then returns 3–5 profile points, the requirements found and not found, and exactly 3 interview questions. The backend rejects a summary that has the wrong structure or mentions listed personal attributes such as age, gender, religion or marital status. The AI does not score, rank or recommend candidates.

If n8n is not configured, the rest of the application still works.

## Screenshots

| Applicants | Schedule an interview | Admin overview |
|---|---|---|
| ![Applicants](docs/screenshots/2-applicants.png) | ![Schedule an interview](docs/screenshots/3-schedule-interview.png) | ![Admin overview](docs/screenshots/4-admin-overview.png) |

## Tech stack

- **Frontend:** React, TypeScript, Vite
- **Backend:** Python, FastAPI
- **Data, sign-in and file storage:** Supabase (PostgreSQL)
- **Automation:** n8n

## Run locally

You need Python 3.10+, a current Node.js LTS release and a Supabase project.

**1. Backend**

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # then fill in your Supabase values
uvicorn main:app --reload
```

**2. Frontend** (in a second terminal)

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The API runs at http://localhost:8000, with interactive docs at `/docs`. To use another API address, set `VITE_API_URL` (including `/api`) in `frontend/.env`.

### Supabase setup

The database schema and the n8n workflow exports are not in this repository yet. The backend expects:

- **Tables:** `profiles`, `jobs`, `job_recruiters`, `cvs`, `applications`, `application_stage_history`, `interviews`, `recruiter_notes`, `ai_summaries`, `email_events`
- **Storage bucket:** `cv-files` (keep it private)

Keep `SUPABASE_SERVICE_ROLE_KEY` on the server only. Never put it in the frontend.

## Project structure

```
backend/
  main.py            FastAPI routes, permissions and hiring rules
  requirements.txt
  .env.example
frontend/
  src/main.tsx       Candidate, recruiter and admin workspaces
  src/style.css
docs/screenshots/
```

## Author

**Abdul Aziz** · [LinkedIn](https://www.linkedin.com/in/abdul-aziz-aiengineer/)
