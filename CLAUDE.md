# CLAUDE.md — Shdzh Bot (FastAPI + Telegram/LINE)

## Quick Commands

```sh
pip install -r requirements.txt  # Install deps
uvicorn main:app --reload        # Start API
docker build -t shdzh-bot .      # Build Docker image
docker run shdzh-bot             # Run container
python -m pytest                 # Run tests (if available)
```

## Workflow

### Planning (non-trivial tasks)
1. **Explore** the codebase first — understand existing patterns
2. **Plan in a text file** — iterate until solid. Cheaper than rewriting generated code
3. After approval: **implement everything** from the plan

### Implementation
- Implement it all — do not skip steps
- Do not stop mid-task to ask clarifying questions
- Do not add unnecessary comments or docstrings — keep code clean

### Bugfixes & small tasks
- Skip heavy planning — just fix and verify

## Tech Stack

- Python 3.9, FastAPI, uvicorn
- LINE Bot SDK, Telegram Bot API
- OpenAI API integration
- SQLAlchemy + asyncpg/aiosqlite
- Pydantic v2
- Docker for deployment

## Rules

- Use Pydantic models — no raw dicts or `Any`
- Business logic in services, not in route handlers
- Environment variables via `.env` — never hardcode secrets or API keys
- Async handlers where possible (asyncpg, async SQLAlchemy)
- Keep bot handlers thin — delegate to services
