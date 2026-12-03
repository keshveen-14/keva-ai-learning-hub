# KEVA AI Learning Hub

An internal company web portal where employees learn AI through daily AI-generated posters, polls, quizzes, community discussions, an AI chatbot, and a points-based leaderboard, filtered per department.

## Features

- Daily AI poster, poll and quiz for every department
- Community discussions with replies, likes and sorting
- Points, daily login streaks, badges and a leaderboard
- AI chatbot assistant (KEVA)
- Bookmarked posters and employee profiles
- Admin panel: manage employees and departments, generate AI content, view analytics
- Light and dark theme
- Role-based access (Employee / Admin) enforced on the server

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | FastAPI, SQLAlchemy, JWT auth, APScheduler |
| Frontend | HTML, CSS, JavaScript, Bootstrap 5, Chart.js |
| Database | SQLite locally, PostgreSQL in production |
| AI | OpenAI-compatible API (Groq free tier) with an offline fallback |
| Hosting | Render |

## Project Structure

```
.
├── backend/
│   ├── app/            FastAPI app, models, routers, AI service, scheduler
│   ├── requirements.txt
│   └── .env.example
├── frontend/           Pages, CSS, JS and assets (served by the backend)
├── render.yaml         Render deployment blueprint
├── INSTALLATION.md     Detailed setup guide
└── README.md
```

## Run Locally

```bash
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Open http://localhost:8000/app/index.html. API docs are at http://localhost:8000/docs.

On first start the app creates the tables, seeds 10 departments and a default admin, and generates starter content.

**Demo admin:** `admin@keva.ai` / `Admin@123` (change this after the first login).

## AI Configuration

Set these environment variables (in `backend/.env` locally, or in the Render dashboard):

```
AI_PROVIDER=openai
OPENAI_API_KEY=your_api_key
```

If no key is set, or the AI call fails, the app falls back to a built-in content bank, so it keeps working.

## Deploy on Render

1. Push this repository to GitHub.
2. In Render, choose **New → Blueprint** and select the repository.
3. Fill in the prompted environment variables, including the AI API key.
4. Open the generated `.onrender.com` URL.

Free-tier notes: the service sleeps after 15 minutes without traffic, so the first request takes about a minute. Scheduled jobs only run while the service is awake. Render's free Postgres database expires after 30 days.

## Scheduled Jobs

| Time (Asia/Kolkata) | Job |
|---------------------|-----|
| 9:00 AM | New AI quiz per department |
| 4:00 PM | New AI poster per department |
| 5:00 PM | New AI poll per department |

Admins can also generate any of these on demand from the admin panel.

## Author

Keshveen Sonal Kaur
