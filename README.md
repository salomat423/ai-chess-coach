# AI Chess Coach - case study

> Production platform that turns a student's own games into a personal training plan.
> **Code is private** (commercial product); this repository documents the problem, architecture and engineering decisions.

**Scale:** deployed across **20 chess academies**, each with **30+ students**
**Role:** core developer in a team of five - built most of the AI layer (coach chat, game and opponent analysis, AI-generated training roadmaps) and large parts of the frontend
**Stack:** Python, Flask, SQLAlchemy + Alembic, PostgreSQL 15, Flask-SocketIO, OpenAI API, python-chess + Stockfish, OpenCV, Docker Compose, Nginx, GitHub Actions

---

## Problem

Chess coaches in an academy network cannot review every game of every student. Students repeat the same mistakes, and generic courses do not target *their* weaknesses.

## What the platform does

| Feature | How it works |
|---|---|
| **Game analysis** | Every move is evaluated by Stockfish; positions are cached by FEN so repeated positions cost nothing |
| **Mistake mining** | Engine evaluations are classified into tactical / positional / endgame mistakes and stored per student |
| **AI coach chat** | An LLM answers questions with the student's real context: profile, rating, recent games, recurring mistakes, PGN of a specific game |
| **Opponent preparation** | Upload up to 100 games of an opponent; the system analyses up to 50 of them and summarises their patterns and weak spots |
| **Personal roadmap** | The LLM turns the mistake profile into a week-by-week training plan with daily tasks, lessons and tests, and updates it as the student improves |
| **Board from a photo** | Computer-vision pipeline detects the board and pieces on a photo and produces a FEN position for analysis |
| **Real-time play** | PvP games over WebSockets with matchmaking, time control, bots and seasonal rankings |

## Architecture

```mermaid
flowchart LR
    UI[Web frontend<br/>vanilla JS] -- REST + JWT --> API[Flask API]
    UI -- WebSocket --> WS[Socket.IO<br/>PvP + matchmaking]
    API --> SVC[Service layer]
    SVC --> SF[Stockfish<br/>python-chess]
    SVC --> LLM[OpenAI API]
    SVC --> CV[OpenCV board +<br/>piece detection]
    SVC --> DB[(PostgreSQL)]
    SF -. FEN cache .-> DB
```

Requests never go from the browser to the LLM directly: the backend assembles the student's context, builds the prompt, calls the model and validates the result before saving it.

## Engineering decisions

- **Engine first, LLM second.** Stockfish provides the ground truth (evaluations, best moves); the LLM only explains and plans on top of it. This keeps the AI from inventing chess facts.
- **Model routing by task complexity.** A lightweight router sends simple questions to a small, cheap model and analysis requests (PGN, "why", tactics, openings, endgames) to a stronger one, cutting cost without hurting answer quality where it matters.
- **Structured outputs.** Roadmaps and opponent reports are requested as JSON, validated, and only then written to the database, so the UI never renders half-broken AI output.
- **Model selection by evaluation.** Local open models (Qwen, Llama via LangChain) were evaluated first; hosted models were chosen after comparing quality against inference cost.
- **Human review.** AI analyses and learning plans were reviewed with five coaches rated about 1700+ Elo before rollout.
- **Caching.** Engine evaluations are cached per FEN, so popular openings and repeated positions are analysed once.
- **Operations.** Docker Compose (app, PostgreSQL, Nginx, Certbot), Alembic migrations, rate limiting, JWT + SMS authentication, CI/CD with GitHub Actions.

## Contact

Happy to walk through the system in an interview - GitHub: [@salomat423](https://github.com/salomat423)
