# Rule Engine with AST

A 3-tier rule engine that represents conditional rules as **Abstract Syntax Trees**, so they can be composed, persisted, and evaluated dynamically against attribute data — without redeploying code.

> Express rules like `age > 30 AND department = 'sales'` as a string, store them as a tree, then evaluate any number of records against any combination of saved rules.

## Why ASTs

A rule like `(age > 30 AND department = 'sales') OR salary > 50000` is parsed once into a tree:

```
        OR
       /  \
     AND   >
    /  \   |\
   >    =  salary 50000
   |\   |\
  age 30 dept 'sales'
```

Stored as JSON in Postgres. At eval time the tree is walked against an input record. Combining rules is just `AND` / `OR`-joining their trees.

## Architecture

```
┌────────────┐   HTTP    ┌────────────┐   SQL    ┌────────────┐
│  React +   │ ────────► │  Django +  │ ───────► │ PostgreSQL │
│  Vite (TS) │           │    DRF     │          │            │
└────────────┘           └────────────┘          └────────────┘
   :5173                    :8000                   :5432
```

Each service runs in its own container; orchestrated by `docker-compose`.

## Tech stack

| Layer    | Stack                                              |
| -------- | -------------------------------------------------- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS           |
| Backend  | Django, Django REST Framework, django-cors-headers |
| Database | PostgreSQL 13 (psycopg2)                           |
| Infra    | Docker, Docker Compose                             |

## Getting started

Prereqs: Docker + Docker Compose. Then:

```bash
git clone https://github.com/KartikMouli/Rule-Engine-with-AST.git
cd Rule-Engine-with-AST
docker compose up --build
```

Services:

- Frontend → <http://localhost:5173>
- Backend  → <http://localhost:8000>
- Postgres → `localhost:5432` (user `myuser` / password `mypassword` / db `ruledb`)

To run migrations on the backend container:

```bash
docker compose exec backend python manage.py migrate
```

## Project structure

```
.
├── rule_engine_backend/    # Django + DRF API + AST evaluator
│   ├── rule_engine_backend/  # Django project (settings, urls, wsgi)
│   ├── rules/                # `rules` app — models, views, serializers
│   ├── manage.py
│   ├── requirements.txt
│   └── dockerfile
├── rule_engine_frontend/   # React + Vite + TS UI
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
└── docker-compose.yml
```

## License

MIT — feel free to fork, adapt, and ship.
