# Text-to-SQL

[![CI](https://github.com/guptaom31619-prog/Text-to-SQL/actions/workflows/ci.yml/badge.svg)](https://github.com/guptaom31619-prog/Text-to-SQL/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Demo project: convert **natural language** into SQL, run it against a multi-table SQLite database, and see results instantly — powered by **GPT-4o-mini**, **FastAPI**, and **React**.

> Portfolio / learning demo — run locally. Not a production deployment.

---

## Features

- Natural language → SQL with OpenAI GPT-4o-mini
- Full SQL support: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `REPLACE`, `CREATE`, `ALTER`, `DROP`, `PRAGMA`, `EXPLAIN`
- Multi-table SQLite schema with foreign keys (`customers`, `products`, `orders`, `order_items`)
- Live schema introspection — new tables are available to the LLM immediately
- Built-in example prompts across query types
- Color-coded query-type badges in the UI
- GitHub Actions CI on every push

---

## Architecture

```
Natural language → FastAPI /query → GPT-4o-mini → SQL → SQLite → Results → React UI
```

| Layer | Tech |
|-------|------|
| Backend | Python 3.11+, FastAPI, Uvicorn, Pydantic |
| LLM | OpenAI GPT-4o-mini |
| Database | SQLite (auto-seeded on startup) |
| Frontend | React 19, Vite 7 |
| CI | GitHub Actions |

---

## Project structure

```
Text-to-SQL/
├── .github/workflows/ci.yml   # Security, backend, frontend checks
├── backend/
│   ├── main.py                # FastAPI app + routes
│   ├── database.py            # Schema, seed data, SQL execution
│   ├── llm.py                 # OpenAI SQL generation
│   ├── models.py              # Pydantic request/response models
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/                   # React UI
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── Makefile
├── security-check.sh
├── LICENSE
└── README.md
```

---

## Quick start

### Prerequisites

- Python 3.11+
- Node.js 18+
- [OpenAI API key](https://platform.openai.com/api-keys)

### Setup

```bash
git clone https://github.com/guptaom31619-prog/Text-to-SQL.git
cd Text-to-SQL

cp backend/.env.example backend/.env
# Set OPENAI_API_KEY=sk-... in backend/.env

make install
make dev
```

| Service | URL |
|---------|-----|
| Frontend | http://localhost:5173 |
| Backend API | http://127.0.0.1:8000 |
| API docs | http://127.0.0.1:8000/docs |

---

## Commands

| Command | Description |
|---------|-------------|
| `make install` | Install backend + frontend dependencies |
| `make dev` | Run backend and frontend together |
| `make backend` | Backend only |
| `make frontend` | Frontend only |
| `make stop` | Stop running servers |
| `make clean` | Remove cache, `node_modules`, and local DB |
| `./security-check.sh` | Scan for secrets before pushing |

---

## Example prompts

| Type | Prompt |
|------|--------|
| SELECT | Show all customers from USA |
| SELECT | What are the top 5 best-selling products? |
| INSERT | Add a customer named Jane from London |
| UPDATE | Update all pending orders to processing |
| DELETE | Delete all cancelled orders |
| CREATE | Create a notes table with id, content, created_at |
| PRAGMA | Show column info for the orders table |

---

## Database schema

Seeded automatically on backend startup:

| Table | Description |
|-------|-------------|
| `customers` | Customer profiles |
| `products` | Electronics & office products |
| `orders` | Orders with status tracking |
| `order_items` | Line items per order |

```
customers 1───* orders 1───* order_items *───1 products
```

---

## Environment

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENAI_API_KEY` | Yes | OpenAI API key |

Copy from the template:

```bash
cp backend/.env.example backend/.env
```

`.env`, `*.db`, `node_modules`, and `dist` are gitignored — never commit secrets or runtime data.

---

## CI

On every push and pull request:

| Job | Checks |
|-----|--------|
| Security | No tracked `.env` / `*.db`, no leaked API keys |
| Backend | Dependency install, Python syntax compile |
| Frontend | ESLint + production Vite build |
| Integration | Required project files present |

---

## License

MIT — see [LICENSE](LICENSE)
