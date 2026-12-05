# CS1530_Project_Team_Falcons
Chinese Cuisine Knowledge Base

**Team name:** Team Falcons

**Team members:**

1. Mingyu Chen
2. Jiakai Dai
3. Haoyang Sun
4. Runxi Lao

## Project Purpose

Chinese Cuisine Knowledge Base helps college students and young adults who cook at home decide what to make with the ingredients they already have. Users enter their available ingredients in English or Chinese, and the system returns Chinese recipes ranked by how well they match and shows which ingredients are missing. Users can save favorite recipes on their device and switch the interface between English and Chinese.

The system is a React Native + Expo client (runs in a web browser and on Android/iOS through Expo Go) that talks to a Python FastAPI backend. Recipe and ingredient data are stored in PostgreSQL with UTF-8 encoding so that Chinese and English names can be stored side by side.

At the start of the project we were unsure how to match ingredient names typed in Chinese and in English to the same ingredient. Our solution is to store every ingredient with an English name, a Chinese name and a list of aliases. The search service normalizes what the user types (trimming spaces, ignoring upper/lower case) and compares it against all three, so `tomato`, `Tomatoes`, `番茄` and `西红柿` all find the same recipes.

## Tech Stack

| Layer | Technology |
|---|---|
| Languages | JavaScript (client), Python (server), SQL / PostgreSQL (data) |
| Frontend | React Native + Expo (web + Android/iOS), i18next (English/Chinese), AsyncStorage (favorites on the device) |
| Backend | Python 3.12+ with FastAPI, served by Uvicorn, psycopg 3 for PostgreSQL |
| Database | PostgreSQL 17 with UTF-8 encoding, run locally with Docker Compose |
| Testing | pytest + httpx (backend), Jest + React Native Testing Library (frontend) |
| CI | GitHub Actions (backend and frontend build and tests) |
| APIs / External services | None (recipe data is loaded into our own database by a seed script) |
| Deployment / Hosting | Runs locally: Expo web in the browser, Expo Go on phones. Hosting on Render was planned but not done. |

## Architecture

### Subsystem decomposition (Sprint 3)

![Subsystem decomposition](docs/images/subsystem-decomposition.png)

The system follows a three-layer client-server architecture: a client tier, a server tier for application logic, and a server tier for data.

### Deployment diagram (Sprint 4)

![Deployment diagram](docs/images/deployment-diagram.png)

Everything runs on the developer's laptop: the Expo client calls the FastAPI server over HTTP/REST (JSON), and the server talks to PostgreSQL over SQL/TCP.

### Which folder contains which subsystem

| Layer | Subsystem (Sprint 3) | Folder | Final status |
|---|---|---|---|
| Client tier | User Interface | `frontend/ui/`, `frontend/api/` | Implemented: search screen, ingredient input and tags, recipe cards, English/Chinese switch, API client |
| Client tier | Favorites | `frontend/favorites/` | Implemented: favorites screen and on-device storage |
| Server tier – application logic | Search & Matching | `backend/search_matching/` | Implemented: `GET /health`, `GET /ingredients`, `POST /search` |
| Server tier – application logic | Recipe Catalog | `backend/recipe_catalog/` | Skeleton only: `GET /recipes/health` |
| Server tier – application logic | Recipe Administration | `backend/recipe_admin/` | Not implemented (placeholder `.gitkeep`) |
| Server tier – application logic | Comments | `backend/comments/` | Not implemented (placeholder `.gitkeep`) |
| Server tier – data | Data Management | `backend/data_management/` | Implemented: schema, seed data, database setup and reading |

```
CS1530_Project_Team_Falcons/
├── .github/workflows/ci.yml   # CI: backend + frontend build and tests
├── backend/
│   ├── main.py                # FastAPI entry point, registers routers, CORS
│   ├── requirements.txt       # runtime dependencies
│   ├── requirements-dev.txt   # + test dependencies
│   ├── search_matching/       # Search & Matching (routes.py, service.py)
│   ├── recipe_catalog/        # Recipe Catalog (skeleton)
│   ├── recipe_admin/          # Recipe Administration (placeholder)
│   ├── comments/              # Comments (placeholder)
│   └── data_management/       # schema.sql, seed_data.py, init_db.py, database.py
├── frontend/
│   ├── App.js                 # app shell: language switch, Search / Favorites
│   ├── api/client.js          # calls the backend API
│   ├── ui/                    # User Interface components and i18n
│   ├── favorites/             # Favorites screen and storage
│   ├── __tests__/             # Jest tests
│   └── .env.example           # backend URL setting
├── tests/                     # backend pytest tests
├── docs/
│   ├── images/                # architecture diagrams
│   ├── sprint4-*-test.txt     # Sprint 4 skeleton test log
│   └── sprint5-evidence/      # test results, API responses, screenshots
├── compose.yaml               # local PostgreSQL (Docker)
├── user-stories.md
└── README.md
```

### Backend API

With the backend running, interactive documentation is available at <http://127.0.0.1:8000/docs>.

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check, returns `{"status": "ok"}` |
| `GET` | `/recipes/health` | Health check for the Recipe Catalog router |
| `GET` | `/ingredients` | All known ingredients with English name, Chinese name and aliases |
| `POST` | `/search` | Body `{"ingredients": ["tomato", "鸡蛋"]}`; returns matching recipes with matched/missing ingredients, sorted by match quality |

If the database cannot be reached, `/ingredients` and `/search` return HTTP 503.

## Features

### Search recipes by ingredients (US1, US2)
Type the ingredients you have in English or Chinese (for example `tomato` or `鸡蛋`) and press Enter or **Add**, or tap a common ingredient below the input. Each ingredient appears as a tag; tap a tag to remove it, or use **Clear all**. The app returns Chinese dishes that use at least one of your ingredients: full matches appear first under "You can cook these now", and partial matches follow, sorted by how many ingredients match.

### See missing ingredients (US3)
Each recipe card shows "Matched X of Y ingredients", the ingredients you already have, and the ingredients you are missing in red. Recipes with nothing missing are marked "All ingredients ready", so you know what to buy before you cook.

### Save favorite recipes (US6)
Tap the star icon on a recipe card to save it, and tap it again to remove it. Open **Favorites** at the top of the page to see all saved recipes and remove any of them. Favorites are stored on your device, so no account or login is needed.

### English and Chinese interface
Tap **中文** / **English** in the top-right corner to switch the interface language. Recipe names are shown in both languages.

### Sample data

The seed script loads a small development data set: 4 ingredients (egg / 鸡蛋, tomato / 番茄, cooked rice / 米饭, cucumber / 黄瓜) and 4 recipes (Tomato and Eggs 番茄炒蛋, Egg Fried Rice 蛋炒饭, Cucumber Salad 凉拌黄瓜, Tomato and Egg Rice 番茄鸡蛋饭). Try searching for `tomato` + `egg`, or `西红柿` + `鸡蛋`. Ingredients that are not in the data set return no results.

## How to Run

### Prerequisites

- Python 3.12 or newer
- Node.js (LTS version, CI uses Node 24) and npm
- Docker Desktop (to run PostgreSQL), or a local PostgreSQL installation
- Git

### 1. Clone the repository

```bash
git clone https://github.com/CmyzzZ/CS1530_Project_Team_Falcons.git
cd CS1530_Project_Team_Falcons
```

### 2. Start the database

Make sure Docker Desktop is running, then start PostgreSQL from the repository root:

```bash
docker compose up -d
```

This starts PostgreSQL 17 with UTF-8 encoding on `127.0.0.1:55432`. The data is kept in a Docker volume, so it survives restarts.

If you use your own PostgreSQL installation instead of Docker, create a UTF-8 database and use its connection string as `DATABASE_URL` in the next step.

### 3. Set up the backend

Create and activate a virtual environment (Windows PowerShell shown; on macOS/Linux use `python3 -m venv .venv` and `source .venv/bin/activate`):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r backend/requirements.txt
```

Set the `DATABASE_URL` environment variable. It is only valid in the current terminal, so set it again whenever you open a new one:

```powershell
# Windows PowerShell
$env:DATABASE_URL="postgresql://falcons:falcons_dev@127.0.0.1:55432/falcons"
```

```bash
# macOS / Linux / Git Bash
export DATABASE_URL="postgresql://falcons:falcons_dev@127.0.0.1:55432/falcons"
```

Create the tables and load the development recipes (safe to run more than once):

```bash
python -m backend.data_management.init_db
```

You should see `Database tables and development data are ready.`

### 4. Start the backend

From the repository root, in the same terminal:

```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Check it at <http://127.0.0.1:8000/health> (should show `{"status":"ok"}`) and <http://127.0.0.1:8000/docs>.

### 5. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npx expo start --web
```

The web app opens at <http://localhost:8081>. By default it calls the backend at `http://127.0.0.1:8000`.

#### Running on a phone with Expo Go (optional)

1. Install **Expo Go** on your phone. The phone and the laptop must be on the same Wi-Fi network.
2. Start the backend so other devices can reach it (use `--host 0.0.0.0` instead of `127.0.0.1`):

   ```bash
   python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000
   ```

3. Copy `frontend/.env.example` to `frontend/.env.local` and set `EXPO_PUBLIC_API_URL` to your laptop's LAN IP, for example `http://192.168.1.20:8000`. The phone cannot reach `127.0.0.1` on your laptop. (Find the IP with `ipconfig` on Windows or `ipconfig getifaddr en0` on macOS.)
4. In `frontend/`, run `npx expo start` and scan the QR code with Expo Go (Android) or the Camera app (iOS). Restart Expo after changing `.env.local`.

### 6. Run the tests

Backend (from the repository root, with the virtual environment active):

```bash
pip install -r backend/requirements-dev.txt
python -m pytest -v
```

The PostgreSQL integration test is skipped unless `TEST_DATABASE_URL` is set. To run it against the Docker database (it creates and removes its own temporary schema, so your data is not changed):

```powershell
$env:TEST_DATABASE_URL="postgresql://falcons:falcons_dev@127.0.0.1:55432/falcons"
python -m pytest -v
```

Frontend (from `frontend/`):

```bash
npm test
```

GitHub Actions runs the same backend and frontend tests, plus a backend import check and an Expo web export, on every push and pull request to `main`.

### 7. Stop everything

Press `Ctrl+C` in the backend and frontend terminals, then stop the database:

```bash
docker compose down
```

Use `docker compose down -v` only if you also want to delete the database data.

### Troubleshooting

- `ModuleNotFoundError: No module named 'backend'` – you started Uvicorn from inside `backend/`. Go back to the repository root and run the command again.
- `python` is not found on macOS/Linux – use `python3` instead.
- PowerShell blocks `Activate.ps1` – run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or use Git Bash.
- Port 8000 is already in use – start with `--port 8001` and set `EXPO_PUBLIC_API_URL` in `frontend/.env.local` to the same port.
- Port 55432 is already in use – another PostgreSQL container is running; stop it or change the port in `compose.yaml` and in `DATABASE_URL`.
- `docker` is not recognized – install Docker Desktop, start it, and open a new terminal.
- The app shows that the recipe database is unavailable (HTTP 503) – `DATABASE_URL` is not set in the terminal running the backend, the database container is not running (`docker compose up -d`), or `init_db` has not been run.
- The web app cannot reach the backend – make sure the backend is running on port 8000 and you opened the app at `http://localhost:8081` (the backend only allows requests from the Expo web ports `8081` and `19006`; set `FRONTEND_ORIGINS` to allow others).
- The phone shows a network error – the backend must be started with `--host 0.0.0.0`, `EXPO_PUBLIC_API_URL` must use the laptop's LAN IP, and Windows Firewall must allow Python on private networks.

### Secrets

Do not commit passwords or API keys. `.env` and `.env.local` are ignored by Git. The database password in `compose.yaml` is for local development only.

## Final Status

### What works

- Ingredient search (US1, US2): enter ingredients in English or Chinese (including aliases such as `西红柿`) and get Chinese recipes ranked by match quality, with full matches first.
- Missing ingredients (US3): each recipe card shows matched and missing ingredients.
- Favorites (US6): save and remove recipes with the star icon; favorites are stored on the device.
- The interface can switch between English and Chinese.
- Recipe and ingredient data are stored in PostgreSQL (UTF-8) and loaded through the Data Management subsystem.
- Automated tests for the backend (pytest) and frontend (Jest), run by CI on every pull request to `main`. Test results and screenshots are in `docs/sprint5-evidence/`.

### What was not implemented

- Recipe details with cooking steps and prep time (US5).
- Filtering by regional cuisine or dietary restriction (US4).
- Comments (US7) and Recipe Administration (US8–US10).
- Ingredient substitution suggestions (US11).
- Deployment: the app is not hosted online; it only runs locally.
