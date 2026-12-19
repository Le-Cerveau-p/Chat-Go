# Echo Chat

Echo is a full-stack real-time chat application built around a FastAPI backend and React client. It supports authenticated conversations, direct and group messaging, online presence, threaded discussion, profile management, and file sharing.

## Features

- User registration and login with token-based authentication
- Direct chats and group threads with member/admin controls
- Real-time message delivery over WebSockets
- Online user presence tracking
- Thread replies and conversation metadata
- File uploads with generated safe filenames
- SQLite persistence through SQLAlchemy
- Automated coverage for authentication, messages, threads, and WebSockets

## Architecture

- `main.py` — FastAPI routes, WebSocket handling, uploads, and application configuration
- `app/` — authentication, database setup, SQLAlchemy models, and Pydantic schemas
- `presence.py` — in-memory connection/presence manager
- `echo-frontend/` — React/Vite client
- `tests/` — API and real-time behavior tests

## Stack

Python · FastAPI · SQLAlchemy · SQLite · WebSockets · React · Vite · Docker Compose · Pytest

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

In another terminal:

```bash
cd echo-frontend
npm install
npm run dev
```

Copy `.env` to a local configuration and set application/CORS values for your environment. Never commit production secrets. Run tests with `pytest`.
