# SmartDiet
SmartDiet, AI-powered nutrition management system designed to promote healthier lifestyles through personalized meal recommendations, dietary tracking, micronutrient deficiency analysis, and health insights. It combines intelligent data analysis with nutrition science to help users make informed dietary decisions &amp; improve their overall well-being.

SmartDiet is an intelligent diet and nutrition application designed to help users track, analyze, and improve their daily eating habits using a modern full-stack and machine learning architecture.

---

## Features

- **User Interface (`frontend/`)** — Interactive web interface for viewing plans, nutrition insights, and tracking progress.
- **Backend API (`backend/`)** — Handles core business logic, user data, and communication between the frontend, database, and ML layer.
- **Machine Learning (`ml/`)** — Houses nutrition/diet modeling, data processing, and prediction pipelines.
- **Database (`database/`)** — Stores schemas, migrations, and structured data definitions.
- **Containerized Setup (`docker-compose`)** — Simplifies running the full application stack together locally.
- **Launch Scripts** — Includes `backend-launch` and `frontend-launch` helper files for starting services individually.

---

## Project Structure

```text
smartdiet/
├── backend/            # API server and backend logic
├── database/           # Database schemas and setup files
├── docs/               # Project documentation
├── frontend/           # Client-side user interface
├── ml/                 # Machine learning models and scripts
├── .dockerignore       # Files excluded from Docker builds
├── .env.example        # Template for environment variables
├── .gitattributes      # Git attribute settings
├── .gitignore          # Files ignored by Git (including .env)
├── backend-launch      # Backend startup notes/script
├── docker-compose.yml  # Multi-container orchestration config
├── frontend-launch     # Frontend startup notes/script
├── README.md           # Project overview and setup guide
└── STATUS.md           # Current project status and roadmap
