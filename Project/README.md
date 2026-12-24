# CareerAI

CareerAI is a Django resume and career-guidance application with authentication, resume upload/analysis, interview guidance, and PDF reports.

## Local development

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Copy `.env.example` to `.env` for local settings. SQLite is used locally when `DATABASE_URL` is not set; Render uses PostgreSQL automatically.

## Render deployment

The repository includes `render.yaml`. Create a new Render Blueprint from this repository. Render provisions the web service and free PostgreSQL database, runs migrations during the build, and serves static files with WhiteNoise.

Set optional AI and email variables in Render’s environment settings; never commit secrets.
