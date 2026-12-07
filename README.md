# Vaishu's Copilot — AI Career Assistant

An AI-powered career copilot for students: structured onboarding profiles, resume parsing (PDF/DOCX), a Gemini-backed career chat, AI-generated skill assessments with verified-skill tracking, learning plans, a progress dashboard with skill-gap analysis, and optional job recommendations via the Adzuna API.
##
**Live Demo** — [https://vaishu-scopilot.onrender.com/](https://vaishu-scopilot.onrender.com/)
## Project Overview

Students often don't know which skills they're actually missing for a target role. Vaishu's Copilot solves this by combining a structured student profile (education, skills, career goals) with AI-generated quizzes. Passing a quiz (≥ `PASSING_SCORE_PERCENTAGE`, default 70%) marks a skill as **verified**; the dashboard then aggregates all attempts into topic-level proficiency, compares them against the target role's required skills, and recommends a concrete next action.

## Key Features

- 🔐 **Authentication** — salted scrypt password hashing, HttpOnly `vaishu_session` cookie, server-side token hash + TTL, logout revocation
- 👤 **Student profiles** — strict Pydantic-validated profile (personal info, education, career info, skills, goals); unique email index
- 📄 **Resume ingestion** — PDF (`pypdf`) and DOCX (`python-docx` / zipped-XML) parsing, versioned resume history, 10 MB cap
- 💬 **AI career chat** — Gemini-powered replies personalized with profile + resume context; token budgets, retries, timeouts, per-user rate limiting
- 📝 **Skill assessments** — AI-generated quizzes (5/10/15 questions, Easy/Medium/Hard), timed, with per-topic analysis, weak/strong topics, and a mock-quiz mode for development
- ✅ **Verified skills** — passing assessments upsert a `skill_verifications` record keyed by normalized skill name
- 📊 **Progress dashboard** — score trend, topic summary, strongest/weakest topics, target-role skill gap, learning-plan progress, and a computed `next_action`
- 📚 **Learning plans & calendars** — generated remediation tasks with completion tracking
- 💼 **Job recommendations** — optional Adzuna integration with provider caching and per-user preferences
- 🛡️ **Graceful degradation** — in-memory fallback stores keep the app functional when MongoDB is unavailable; secrets are scrubbed from error logs
- ❤️ **Health checks** — `/health` reports DB readiness (200/503) for orchestrators

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Static HTML/CSS/JS multi-page app (`frontend/`), served by FastAPI `StaticFiles` |
| Backend | Python 3.12, FastAPI, Uvicorn, Pydantic v2 (`pydantic[email]`) |
| Database | MongoDB via Motor (`AsyncIOMotorClient`) + PyMongo |
| AI/ML | Google Gemini (`google-genai`, default model `gemini-2.5-flash`) |
| Resume parsing | `pypdf`, `python-docx`, `zipfile` + `xml.etree.ElementTree` |
| External APIs | Adzuna Jobs API via stdlib `urllib` |
| Config | `python-dotenv` |
| Testing | `unittest` + FastAPI `TestClient` |
| Deployment | Render (`render.yaml`), persistent disk for uploads |

## System Architecture

```mermaid
graph TD
    Browser["Browser (static frontend)"] -->|"HTTP + vaishu_session cookie"| API["FastAPI app (backend/main.py)"]
    API -->|"StaticFiles"| FE["frontend/ (HTML/CSS/JS)"]
    API -->|"Motor async"| Mongo["MongoDB"]
    API -->|"google-genai"| Gemini["Google Gemini"]
    API -->|"urllib"| Adzuna["Adzuna Jobs API"]
    API -->|"on DB failure"| FB["In-memory fallback stores"]
    Mongo --> C1["user_profiles"]
    Mongo --> C2["assessment_attempts"]
    Mongo --> C3["skill_verifications"]
    Mongo --> C4["learning_plans / learning_tests"]
    Mongo --> C5["resume_versions / job_* / topic_learning_progress"]
```

## Project Folder Structure

```
Vaishu-sCopilot/
├── backend/
│   ├── main.py            # Entire FastAPI app: models, auth, chat, tests, dashboard, resumes, jobs
│   ├── requirements.txt   # Python dependencies
│   ├── .env.example       # All configuration variables
│   ├── test_auth.py       # Auth/session tests
│   ├── test_tests.py      # Assessment & learning-plan tests
│   ├── test_deployment.py # Static-serving & /health tests
│   └── uploads/           # Resume storage (UPLOAD_DIR)
├── frontend/
│   ├── index.html         # Onboarding
│   ├── chat.html/.js/.css # AI chat + test panel + dashboard UI
│   ├── dashboard.html     # Progress dashboard
│   ├── users.html         # Saved profiles
│   └── *.css / *.js       # Shared styles & scripts
└── render.yaml            # Render deployment (web service, disk, env vars)
```

## Installation and Setup

```bash
# 1. Clone the repository
git clone https://github.com/vaishnavi-799/Vaishu-sCopilot.git
cd Vaishu-sCopilot

# 2. Create a virtual environment and install dependencies
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install -r backend/requirements.txt

# 3. Configure environment
cp backend/.env.example backend/.env
# Edit backend/.env: set MONGODB_URI and GEMINI_API_KEY

# 4. Start MongoDB locally (or use an Atlas URI)
# e.g. mongod --dbpath /path/to/data

# 5. Run the app
uvicorn main:app --app-dir backend --host 0.0.0.0 --port 8080

# 6. Open http://localhost:8080 — the frontend is served by FastAPI
```

Run the tests:

```bash
cd backend
python -m unittest test_auth.py test_tests.py test_deployment.py
```

## Environment Variables

Copy `backend/.env.example` → `backend/.env`. Key variables:

| Variable | Example | Purpose |
|---|---|---|
| `MONGODB_URI` | `mongodb://127.0.0.1:27017/` | MongoDB connection string |
| `MONGODB_DATABASE` | `krishna_ai_assistant` | Database name |
| `MONGODB_COLLECTION` | `user_profiles` | Profiles collection |
| `GEMINI_API_KEY` | `your_gemini_api_key_here` | Google Gemini API key (**secret**) |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Model name |
| `FRONTEND_ORIGINS` | `http://localhost:5500` | CORS allow-list |
| `UPLOAD_DIR` | `uploads` | Resume storage path |
| `RESUME_MAX_BYTES` | `10485760` | Max resume size (10 MB) |
| `AUTH_SESSION_TTL_SECONDS` | `604800` | Session lifetime (7 days) |
| `AUTH_COOKIE_SECURE` | `false` (dev) / `true` (prod) | Secure cookie flag |
| `CHAT_MAX_REQUESTS` / `CHAT_RATE_LIMIT_WINDOW` | `20` / `3600` | Chat rate limit |
| `CHAT_MAX_CONTEXT_TOKENS` / `GEMINI_MAX_OUTPUT_TOKENS` | `16000` / `800` | Token budget |
| `PASSING_SCORE_PERCENTAGE` | `70` | Verification threshold |
| `SKILL_LEVEL_DEVELOPING_MIN` / `_PROFICIENT_MIN` / `_STRONG_MIN` | `50` / `70` / `85` | Skill-level thresholds |
| `TEST_ACTIVE_TTL_SECONDS` | `86400` | Active quiz expiry |
| `ENABLE_MOCK_QUIZ` | `false` | Dev-only sample quizzes |
| `ADZUNA_ENABLED` / `ADZUNA_APP_ID` / `ADZUNA_APP_KEY` / `ADZUNA_COUNTRY` | `false` / `` / `` / `in` | Job API integration |

## Database Configuration

On startup the app connects with `AsyncIOMotorClient` (10s selection/connect timeouts, `appname="VaishuAI"`), pings the server, and creates indexes:

- `user_profiles`: unique index on `personal_information.email`
- `chat_rate_limits`: TTL index on `created_at`
- `learning_tests`: TTL index on `expires_at`
- `resume_versions`: `(user_id, version desc)`
- `assessment_attempts`: `(user_id, submitted_at desc)`
- `skill_verifications`: unique `(user_id, skill_key)`
- `learning_plans`, `topic_learning_progress`, `job_recommendations`, `job_preferences`, `job_provider_cache`, `learning_calendars`

If the connection fails, `mongo_status` becomes `unavailable` and the app falls back to in-memory stores (`fallback_active_tests`, `fallback_skill_verifications`, `fallback_learning_plans`, `fallback_rate_limit`).

## API Documentation

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/auth/login` | Authenticate; sets HttpOnly `vaishu_session` cookie |
| `GET` | `/api/auth/session` | Restore session → returns profile |
| `POST` | `/api/auth/logout` | Revoke session (clears stored token hash) |
| `GET` | `/api/users/{user_id}` | Fetch a profile (session-guarded; cross-user → 401) |
| `GET` | `/api/tests/skills` | List verified skills for the current user |
| `GET` | `/health` | Liveness/readiness probe (200 healthy / 503 DB down) |
| `GET` | `/` | Serves the static frontend |

Protected routes resolve the session via `require_profile`, which returns 401 when the session is missing or expired. Chat, test-generation/submission, resume upload, dashboard, learning-plan, and job endpoints are all session-guarded.

## Application Workflow

```mermaid
sequenceDiagram
    participant U as Browser
    participant A as FastAPI
    participant M as MongoDB
    participant G as Gemini

    U->>A: POST /api/auth/login
    A->>M: verify scrypt hash, store token hash + TTL
    A-->>U: Set-Cookie: vaishu_session (HttpOnly)
    U->>A: Upload resume / chat / request test
    A->>A: require_profile (session → profile)
    A->>G: prompt + profile_context (token-budgeted)
    G-->>A: reply / quiz JSON
    U->>A: Submit answers
    A->>M: insert assessment_attempt
    alt score >= PASSING_SCORE_PERCENTAGE
        A->>M: upsert skill_verifications (user_id, skill_key)
    end
    A->>M: read attempts + verifications + plan
    A-->>U: build_dashboard → overview, skill gap, next_action
```

## Screenshots

| Onboarding | AI Chat | Assessment |
|---|---|---|
| `![Onboarding](docs/screenshots/onboarding.png)` | `![Chat](docs/screenshots/chat.png)` | `![Test](docs/screenshots/test.png)` |

| Results | Dashboard |
|---|---|
| `![Results](docs/screenshots/results.png)` | `![Dashboard](docs/screenshots/dashboard.png)` |

## Usage Instructions

1. **Onboard** — open `/`, fill in your profile (education, skills, career goals), optionally upload a PDF/DOCX resume.
2. **Log in** — your session is kept in an HttpOnly cookie for 7 days.
3. **Chat** — ask for career plans, interview prep, or skill advice; answers are personalized from your profile and resume.
4. **Take a test** — click "✦ Take a Test", pick a subject/difficulty/question count, answer the timed quiz.
5. **Review results** — see score, weak/strong topics, concepts to revisit, and a recommended learning plan. Passing verifies the skill.
6. **Dashboard** — track score trends, topic proficiency, target-role skill gaps, verified skills, and your next recommended action.

## Deployment

Configured for **Render** via `render.yaml`:

- **Build:** `python -m pip install -r backend/requirements.txt`
- **Start:** `uvicorn main:app --app-dir backend --host 0.0.0.0 --port ${PORT:-8080}`
- **Health check:** `/health`
- **Persistent disk:** `vaishu-resume-storage` (1 GB) mounted at `/var/data`; `UPLOAD_DIR=/var/data/uploads`
- **Env:** `MONGODB_URI` and `GEMINI_API_KEY` are `sync: false` secrets; `AUTH_COOKIE_SECURE=true`; `FRONTEND_ORIGINS` set to the deployed URL; `PYTHON_VERSION=3.12.8`

## Future Enhancements

- Split `main.py` into routers/services for maintainability
- Refresh-token rotation and Redis-backed sessions/rate limits for multi-instance scaling
- Expanded role→skill maps for richer gap analysis
- Additional job providers beyond Adzuna
- CI pipeline running the unittest suite on every push




