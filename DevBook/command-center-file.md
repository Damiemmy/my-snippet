---------------------------###---------------------------------------------------
cd /mnt/c/Users/blog/Desktop/myprojects/FastApi/LessonOne/birthday-command-center

printf '\n===== PROJECT ROOT =====\n'
pwd

printf '\n===== CURRENT STRUCTURE =====\n'
tree -L 4

printf '\n===== GIT STATUS =====\n'
git status --short --branch

printf '\n===== DOCKER VERSION =====\n'
docker --version
docker compose version

printf '\n===== RUNNING CONTAINERS =====\n'
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}"

---------------------------###---------------------------------------------------






1.)BACKEND:


backend/
├── pyproject.toml
├── alembic.ini
├── .env.example
├── migrations/
│
├── src/
│   └── bmcc/
│       ├── main.py
│       │
│       ├── core/
│       │   ├── config.py
│       │   ├── logging.py
│       │   └── exceptions.py
│       │
│       ├── api/
│       │   └── v1/
│       │       ├── router.py
│       │       └── health.py
│       │
│       ├── security/
│       │   ├── keycloak.py
│       │   ├── jwt.py
│       │   ├── dependencies.py
│       │   ├── permissions.py
│       │   └── schemas.py
│       │
│       ├── infrastructure/
│       │   └── database/
│       │       ├── base.py
│       │       ├── session.py
│       │       └── models/
│       │
│       └── modules/
│           ├── users/
│           │   ├── router.py
│           │   ├── schemas.py
│           │   ├── models.py
│           │   ├── selectors.py
│           │   └── services.py
│           │
│           ├── services/
│           └── incidents/
│
└── tests/
    ├── unit/
    ├── integration/
    └── e2e/



2.)FRONTEND:


frontend/
├── src/
│   ├── app/
│   │   ├── App.tsx
│   │   ├── router.tsx
│   │   └── providers.tsx
│   │
│   ├── features/
│   │   ├── auth/
│   │   │   ├── AuthProvider.tsx
│   │   │   ├── useAuth.ts
│   │   │   └── ProtectedRoute.tsx
│   │   │
│   │   ├── users/
│   │   ├── services/
│   │   └── incidents/
│   │
│   ├── shared/
│   │   ├── api/
│   │   │   ├── client.ts
│   │   │   └── errors.ts
│   │   ├── components/
│   │   └── types/
│   │
│   └── main.tsx
│
├── package.json
└── vite.config.ts


Our infrastructure will eventually look like this:

birthday-command-center/
│
├── backend/
│
├── frontend/
│
├── infrastructure/
│   ├── docker/
│   │   └── docker-compose.yml
│   │
│   ├── keycloak/
│   │   └── ...
│   │
│   └── monitoring/
│
├── docs/
│   ├── architecture/
│   ├── decisions/
│   └── api/
│
├── .env.example
├── .gitignore
└── README.md
