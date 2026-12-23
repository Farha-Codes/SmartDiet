# SmartDiet: how it all fits together

> Current feature status, complete data flow, validation instructions and limitations live in [FINAL_PROJECT_DOCUMENTATION.md](FINAL_PROJECT_DOCUMENTATION.md). API routes are in [API_REFERENCE.md](API_REFERENCE.md); model evidence is in [MODEL_EVALUATION.md](MODEL_EVALUATION.md).

Read this before a review or demo.

## 1. Three layers

| Layer | Technology | Job |
| --- | --- | --- |
| Frontend | React, Vite, HTML, CSS, JavaScript | Shows screens, collects input, runs quick calculations for live previews |
| Backend | Python, FastAPI | Checks login, validates data, applies rules, talks to the database |
| Database | SQLAlchemy: SQLite in local development; PostgreSQL is the deployment target | Stores user-scoped application data |

The browser never talks to PostgreSQL. It only talks to the API, and the API decides what each user may see.

## 2. What happens when you log a meal (follow one click from top to bottom)

1. **React** (`FoodDiary.jsx`): you press "Add to breakfast". It calls `onAdd([{ foodId, qty, date, meal }])`.
2. **Store** (`store/AppProvider.jsx`): `addEntries` calls `api.addEntries(items)`.
3. **API client** (`api.js`): sends `POST /api/entries/bulk` with the header `Authorization: Bearer <token>`.
4. **FastAPI** (`routers/entries.py`): `get_current_user` checks the token and finds the user. Pydantic checks the data (quantity above 0, valid meal name, date not in the far future).
5. The server **looks up the food** and **works out the nutrients itself**. The browser's numbers are never trusted.
6. **SQLAlchemy** inserts rows into the `food_entries` table in the configured SQL database, with your `user_id`.
7. The API returns the saved entries as JSON. The store adds them to its list, and React redraws: cards, ring, bars, calendar and suggestions all update, because they are calculated from the same `entries` list.

Every other feature follows this same path.

## 2b. What happens right after login (and why it is fast)

Early versions asked the server 12 separate questions after login (profile, foods, diary, ...). Each question
is a network round trip, which is slow for someone far from the server. Now:

1. React calls **one** endpoint, `GET /api/bootstrap`.
2. The server runs the same database reads in one go and answers once (12 requests became 1; about 3 times less server time).
3. Only the **last 120 days** of diary are included. When you go further back (calendar months, diary dates,
   "Load older history"), the store fetches just that older slice with `GET /api/entries?since=...&until=...`
   and merges it in (`utils/entries.js`, tested).
4. Big responses are gzip-compressed, and the bigger pages are loaded only when you open them.

Measured with one year of heavy use (about 3,000 diary entries): 12 requests to 1, 690 KB to 247 KB raw, about 33 KB to 16 KB over the network.

## 3. Login and "everyone sees only their own data"

- Registering stores your email and a **bcrypt hash** of the password (never the password) plus your name, **country, city and time zone**.
- Login returns a **JWT token**, a signed text that says "this is user 7, valid for 7 days". The browser keeps it and sends it with every request.
- Every route that touches personal data depends on `get_current_user`, and every query filters `WHERE user_id = <that user>`. Asking for someone else's row returns "not found".
- Backend tests check that another user cannot access protected diary, recipe, uploaded-file and reminder records.
- If a token expires, the API answers 401 and the app sends you back to the login page.

## 4. Where location is used
Country, city and time zone are saved at sign-up (the "Detect my location" button guesses them from the browser, no permission needed) and can be changed in Settings. The country decides which **doctor and helpline directory** you see. Today the hand-checked directory covers India; other countries are told so honestly and pointed to their local emergency number. Adding another country means adding rows to `backend/app/seed/providers.json`.

## 5. The main sections

- **Targets and reminders**: targets come from `calcTargets` (Mifflin-St Jeor + activity + goal). Reminders are stored in the configured SQL database; the store checks every 15 seconds whether one is due (`utils/reminders.js`) and shows a pop-up card. A meal reminder stays quiet if that meal is already logged. Snooze works too.
- **Habit tracker**: the lifestyle form and daily logs go through `utils/habits.js`, which creates findings (low sleep, smoking, alcohol, caffeine, activity, stress, skipped breakfast). Some findings add a **Watch** tag to a nutrient (smoking to vitamin C, alcohol to B12, heavy tea/coffee to iron), and daily smoking raises the vitamin C goal by 35 mg.
- **AI recommendations**: compares today's logged nutrient totals with estimated profile targets. It is general wellness guidance and depends on diary completeness.
- **Planner**: generates a separate seven-day plan using targets, saved dietary restrictions, allergies, and locally available recipe/food data. External recipe search sends a query phrase to TheMealDB.
- **Deficiency detection**: shows ten research-stage risk estimates, factors, filtered food suggestions, and projected progress. The demo model is synthetic/rule-based and is not clinically validated.
- **Hi Maker**: a recipe is a list of foods with servings. The **server** adds them up and divides by servings to give nutrition per serving. The pop-up scales ingredients when you change servings, draws the macro split, compares one serving with your daily goals, warns if an ingredient breaks your diet, and can log the dish to your diary.
- **History / Download / Delete / Settings**: History merges your diary, water, habits, check-ins, blood tests and notes. Settings are saved in the database, so your theme follows you to any device.

## 6. Security checklist (what is already done)
Hashed passwords (bcrypt) | login attempt limit (8 wrong tries locks that email and address for 10 minutes) | signed tokens | every query scoped to the user | input validation on every route | uploaded files checked by size, type **and file signature**, stored under random names | download only by the owner | passwords never returned | generic "incorrect email or password" message | CORS limited to the website address | delete-my-data and delete-account.
Still to add for production: HTTPS, database migrations, and Redis for the login limiter if you run several server processes.

## 7. Questions you may be asked

1. **Why split into frontend, backend and database?** Separation of jobs: the screen can change without touching the rules, and the rules can be tested without a browser.
2. **Why PostgreSQL?** Reliable relational database with strong constraints, JSONB for flexible data, and it scales.
3. **How is each user's data kept private?** Token login, and every query filtered by `user_id`.
4. **Why does the server calculate nutrients instead of trusting the browser?** The browser can be tampered with. The server is the single source of truth.
5. **What is a JWT?** A signed token proving who you are, so the server doesn't need to remember sessions.
6. **How do you store passwords?** Only as a bcrypt hash.
7. **How does location help?** It personalises the care directory and time-based reminders and lets people from any country sign up.
8. **How do you know it works?** Run the backend and frontend test suites and use the read-only load smoke check described in the final project documentation. Claims about browser coverage or peer review require those checks to be performed.
9. **What is not finished?** Clinical validation of deficiency screening, a broad provenance-backed food catalog, production migrations and compliance/deployment review.
10. **How would you deploy it?** Follow `docs/DEPLOYMENT.md`; this is preparation guidance, not a deployment or HIPAA attestation.

## 8. Current next steps
Acquire approved measured deficiency outcomes linked with diet and symptoms; validate the demo screen externally; expand food provenance and locale coverage; perform a staging-scale load and cross-browser review; and complete production privacy/security readiness.
