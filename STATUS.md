# SmartDiet - honest status of this snapshot

This file reflects the current workspace. Validation numbers below are from the latest runs in this session;
external services and checks that were not available are called out explicitly.

## Test results actually executed

| Category | Result |
| --- | --- |
| Backend API, auth, database, OCR, ML endpoints, planner and scanner (SQLite) | 135 passed, 8 skipped |
| Backend suite against Docker PostgreSQL 16 using the restricted app role (including RLS tests) | 141 passed, 2 skipped |
| Frontend logic (Vitest) and production build | 56 passed; build succeeded |
| Docker Compose app smoke check | PostgreSQL, backend and frontend healthy; API health returned `{"status":"ok","database":"up"}`; frontend returned HTTP 200 |

Defects found by these tests and fixed before packaging: lost-update race in the daily nutrition total (16 simultaneous meals
counted as 6), lab parser reading "25" from the label "(25-OH)" as the vitamin D value, dietary rules letting chicken, ghee and honey
through for vegetarian/vegan users (frontend suggestions too), habit-profile lookup returning nothing, identical access tokens.

## DONE and verified
- **Authentication (backend)**: register, login, remember-me, logout, logout-everywhere, session list/revoke, refresh-token rotation with theft detection, forgot/reset password (single-use, expiring links), roles (admin), brute-force limiter, forged-token rejection, protected endpoints (every one of 52 checked).
  Password-reset emails are available at /api/dev/outbox in development until you set SMTP_* in backend/.env.
- **Database (PostgreSQL)**: 31 tables with keys, constraints, indexes; PostgreSQL row-level security on every user table; transactions; optimistic locking (409 on stale save); idempotency keys (no duplicate submits); automatic daily nutrition records; health-metric history; notifications with de-duplication; activity log; failed-connection handling (503); export and deletion.
- **ML (real, trained)**: NHANES 2009-2012. Random Forest, XGBoost (early stopping), Decision Tree, Logistic Regression, KNN compared with cross-validation, tuning, train/validation/test, calibration. Diabetes-screening model deployed (test ROC-AUC 0.758, 95% CI 0.71-0.80). BMI-from-lifestyle model trained, FAILED its own rule (R2 about 0) and is NOT deployed. Deficiency prediction NOT trained: the dataset has no blood-nutrient targets (explained in the API at /api/ml/report).
- **Medical reports**: PDF/image upload, text-layer reading, Tesseract OCR, unit conversion, per-value confidence, review-and-confirm step, abnormal-result notifications, history for comparison, follow-up reminders on clinician-advised dates.
- **Smart features (backend)**: daily planner (restrictions, allergies, flagged nutrients, calorie floor), food substitution, weekly report, hydration reminders, AI food scanner.
- **Frontend workflows**: forgot/reset password, onboarding, medical-report upload/review, planner, substitutions, weekly analytics, food scanner, notifications inbox, AI predictions/model report, and settings autosave are implemented. The sidebar links use distinct icons.
- **Data review**: Settings → Data controls shows account-scoped persisted-record counts and a last-reviewed time; History and the full JSON export provide record-level review/download.
- **Docker**: the frontend, API and PostgreSQL run as separate containers. Database and uploaded reports use persistent named volumes. The API connects as a non-superuser, non-BYPASSRLS role.
- **ML performance display**: AI Predictions shows held-out metrics and limitations for the trained screening model and the non-deployed BMI experiment.

## Remaining limitations
- **Live food scanning** needs `ANTHROPIC_API_KEY` in the root `.env`; the service integration was not validated against Anthropic.
- **Kaggle retraining was not done.** The current evaluated classifier was trained from the included CDC NHANES 2009–2012 extract, not a Kaggle dataset. Kaggle dataset/API requests were denied in this environment, and no Kaggle credentials or approved replacement dataset were provided. The existing model is displayed in AI Predictions; user health data is not used for training.
- **Clinical deficiency prediction** remains unavailable because the dataset has no valid measured nutrient-deficiency target labels. The BMI model remains undeployed because it failed its evaluation threshold.
- **Supabase** was not configured or tested; this running stack uses local PostgreSQL.
- Backup/restore scripts exist, but a restore test was not run in this session. Production load/stress testing, cross-browser testing, Lighthouse, and a fresh mobile accessibility audit were not run.
- A prior dashboard axe run reported 18 serious color-contrast issues; those findings have not yet been rechecked or fixed.

## How to run
See README.md. For the all-Docker setup, copy `.env.example` to `.env`, set unique strong passwords/secrets,
then run `docker compose up --build -d`. Do not run `docker compose down -v` unless you intend to delete
the database and uploaded-report volumes. For a local Python install, backend requirements include the
ML libraries; Tesseract is installed in the backend Docker image for scanned reports.
