# SmartDiet

AI-powered nutrition companion: track meals, spot possible nutrient gaps from symptoms and blood tests,
follow personal targets and reminders, cook healthy recipes, and prepare for a doctor visit.
Anyone in any country can create an account; each person only ever sees their own data.

```
smartdiet/
  frontend/   React + Vite + HTML/CSS/JS      what the user sees           (port 5173)
  backend/    Python FastAPI                  the API, login, business rules (port 8000)
  database/   SQL schema and database docs
  docker-compose.yml                          frontend, API and persistent PostgreSQL
  docs/FINAL_PROJECT_DOCUMENTATION.md         current architecture, data flow and limitations
```

```
 Browser (React)  --/api requests + login token-->  FastAPI  --SQL-->  PostgreSQL in Docker
                  <------------- JSON ------------            <-------
```

## Run it (4 steps)

You need **Docker Desktop** for the all-in-Docker run. For local development without Docker, you also need **Node.js 20+** and **Python 3.11+**.

**Run the whole app in Docker**
```
copy .env.example .env
# Replace POSTGRES_PASSWORD with a long alphanumeric password and SECRET_KEY with a random value of 32+ characters.
docker compose up --build -d
```

Open **http://localhost:5173**. The API health check is at http://localhost:8000/api/health. PostgreSQL data persists in the `smartdiet-data` Docker volume, and uploaded reports persist in `smartdiet-uploads`. To stop without deleting data, run `docker compose down`; `docker compose down -v` permanently removes both volumes.

To see container state and logs, run `docker compose ps` and `docker compose logs -f backend`. To inspect tables, connect with pgAdmin/psql to `localhost:5432` using database/user `smartdiet` and the password in `.env`. Never use the example credentials on a shared or public host.

**Local development without Docker** (optional)
```
docker compose up -d db
```
Then, in `backend/`:
```
python -m venv .venv
.venv\Scripts\activate           # Windows.  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env           # macOS/Linux: cp .env.example .env
uvicorn app.main:app --reload
```

In `frontend/`, run:
```
npm install
npm run dev
```
The backend's `DATABASE_URL` can be set to `sqlite:///smartdiet.db` for a disposable local SQLite database. Open http://localhost:5173 to create an account. Explore endpoints at http://localhost:8000/docs.

> First start creates all tables and adds 38 foods, 10 recipes and the India care directory automatically.

## What is in the app

| Area | What it does |
| --- | --- |
| Login / Register | Email + password (with brute-force protection), private data per user, **country, city and time zone** at sign-up ("Detect my location" button) |
| Dashboard | Calorie and macro cards, vitamin and mineral bars, streak calendar, meals, weekly chart, suggestions, water, habit insights |
| Food diary + Nutrition database | Log foods, private custom foods, provider-backed USDA/Open Food Facts search and barcode lookup, source attribution, favorites, per-100 g portions and monthly summaries |
| **Targets** | Daily targets for 10 nutrients + water, a 7-day report with a weekly score, a "focus this week" list, print or CSV download, and **pop-up reminders** |
| **Habit tracker** | Sleep, smoking, alcohol, caffeine, exercise, stress. Finds patterns and adjusts advice (for example, daily smokers get a higher vitamin C goal) |
| **Hi Maker** | Recipes with scaled ingredients, step checklist and timers, nutrition analysis against your goals, diet warnings, favourites, log to diary, build your own |
| Symptom check-in, Blood tests | Questionnaire with nutrient suggestions. Blood values with Low / Normal status and real file upload |
| Doctor consultant | Emergency numbers and care directory by country, questions for your doctor, copyable summary |
| History | Timeline of everything you logged, filter, delete, download CSV |
| AI recommendations | Today's nutrient totals, estimated target gaps and general food suggestions |
| Planner | Separate 7-day restriction-aware planner and external recipe search |
| Deficiency detection | Separate research-stage risk screening, filtered local food sources and projected progress |
| Settings | Light / dark / system theme, 5 accent colours, text size, reduce motion, compact layout, notification options, dashboard widgets, region, review stored record counts, download all my data, change password, delete account |

## Tests
```
cd backend
pip install -r requirements-dev.txt
pytest
```
Backend tests use an in-memory SQLite database unless `TEST_DATABASE_URL` is set. See `backend/README.md` for PostgreSQL testing and the optional bounded load check.

In another terminal:
```
cd frontend
npm test
```

## Project finalization documents

- [System architecture, data flow, test guide and limitations](docs/FINAL_PROJECT_DOCUMENTATION.md)
- [API endpoint guide](docs/API_REFERENCE.md)
- [Model evaluation and data gaps](docs/MODEL_EVALUATION.md)
- [Deployment preparation checklist](docs/DEPLOYMENT.md)
- [Editable project presentation](docs/SmartDiet_Final_Presentation.pptx) (rebuild with `docs/create_presentation.py`)

## Common problems

| Message | Fix |
| --- | --- |
| "Cannot reach the SmartDiet server" | The backend is not running. Start step 2 |
| Backend shows `connection refused` | The configured database is not running or `DATABASE_URL` is wrong |
| `password authentication failed` | The user/password in `.env` doesn't match the ones you created |
| `column ... does not exist` after changing models | Run `python reset_db.py` in `backend/` (development only) |
| Port already in use | Close the other program, or start with `uvicorn app.main:app --port 8001` and update `vite.config.js` |

## Speed and safety built in
- **One request at login.** `GET /api/bootstrap` returns everything the app needs (12 requests became 1).
- **Recent history first.** The diary loads the last 120 days. Older days are fetched only when you open them
  (calendar months, diary dates, "Load older history"). Downloads (CSV, JSON) always include everything.
- **Compressed responses** (gzip) and **code splitting** (big pages load only when opened).
- **Login protection.** 8 wrong passwords for the same email and address lock that login for 10 minutes (HTTP 429).

## Before putting it on the internet
Set a long random `SECRET_KEY`, use a strong database password, serve over HTTPS, restrict `CORS_ORIGINS`
to your real website, add database migrations (Alembic), and move the login limiter's counts to Redis if you
run more than one server process. SmartDiet gives general wellness guidance
only. It is not a medical device and cannot diagnose.

The current deployed screening model is trained on CDC NHANES public survey data, not on account data.
Personal health records are not automatically used to train models. The AI Predictions page shows the
measured test-set report and limitations for each trained model.
