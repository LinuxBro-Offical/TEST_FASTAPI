# Sample FastAPI + GitHub Actions

A minimal FastAPI app with automated CI via GitHub Actions.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt

# Start the server
uvicorn app.main:app --reload

# Run tests
pytest tests/ -v
```

Open http://127.0.0.1:8000/docs for the interactive API docs.

## Project layout

```
app/main.py          # FastAPI routes
tests/test_main.py   # API tests
.github/workflows/   # GitHub Actions CI
```
