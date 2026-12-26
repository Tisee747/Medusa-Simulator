# Algorithm Learning Simulator

Interactive algorithm learning platform built for Medusa Technology's OpenSim virtual world. Learners select a difficulty tier, write and submit Python solutions through a web code editor, receive automated evaluation and scoring from a FastAPI backend, and watch their solutions execute as live in-world LSL animations alongside a session leaderboard.

## Key Capabilities

- **Sandboxed Code Evaluation**: Executes and validates submitted Python solutions with configurable timeout, memory, and output limits (`Backend/app/code_runner.py`).
- **Four Difficulty Tiers**:
  - `easy`: Traffic Light control, single-vehicle parking
  - `medium`: Package sorting, package data analysis, parking loop, parking session totals
  - `hard`: River crossing recursion and BFS, rescue path validation and BFS
  - `extreme`: Rescue optimal routing and reinforcement learning scenarios
- **Real-Time OpenSim Visualization**: Syncs evaluation outcomes with in-world LSL scene controllers and actors (`idle`, `traffic`, `parking`, `package_sort`, `river`, `rescue`).
- **Scoring & Leaderboards**: Tracks attempts, completion scores, question metrics, and station status in MariaDB/MySQL (with SQLite support for local testing).

## Repository Structure

```text
.
|-- Backend/
|   |-- app/
|   |   |-- main.py          # FastAPI routes, Jinja2 pages, and station lifecycle
|   |   |-- code_runner.py   # Python submission runner with resource guards
|   |   |-- config.py        # Environment-based runtime configuration
|   |   |-- database.py      # MariaDB/SQLite persistence and leaderboard queries
|   |   |-- evaluators/      # Per-problem solution evaluators
|   |   |-- animations/      # Animation payload builders per scene
|   |   |-- questions/       # Problem registry (easy, medium, hard, extreme)
|   |   |-- services/        # Attempt handling, animation dispatch, and scoring
|   |   |-- templates/       # Web UI templates (levels, questions, editor, leaderboard)
|   |   `-- static/          # Frontend CSS and JavaScript assets
|   |-- requirements.txt
|   |-- DEPLOY.md            # Server packaging and deployment runbook
|   `-- start.sh / stop.sh / restart.sh / deploy.sh
`-- LSL/
    |-- simulator master.lsl # Main station controller
    |-- monitor.lsl          # Web view display controller
    |-- leaderboard.lsl      # In-world leaderboard display
    |-- start_button.lsl / home_button.lsl / reset_button.lsl / play_result_button.lsl
    `-- *_scene/             # Per-scene visibility controllers and actor scripts
```

## Tech Stack

- **Backend**: Python, FastAPI, Uvicorn, Jinja2, PyMySQL, python-dotenv
- **Database**: MariaDB / MySQL (SQLite optional for local testing)
- **Virtual World**: OpenSim, Linden Scripting Language (LSL)

## Configuration

Create a local `Backend/.env` file (not tracked in version control) with the required settings from `Backend/app/config.py`:

```env
PUBLIC_BASE_URL=http://127.0.0.1:8011
APP_HOST=0.0.0.0
APP_PORT=8011
STATION_CODE=MAIN_01

DB_ENGINE=sqlite
SQLITE_PATH=./simulator_test.db
# For MariaDB/MySQL production deployments:
# DB_ENGINE=mariadb
# DB_HOST=localhost
# DB_PORT=3306
# DB_USER=medusa
# DB_PASSWORD=your_password
# DB_NAME=simulator_alpro

RUNNER_TIMEOUT_SECONDS=4
RUNNER_MEMORY_MB=256
RUNNER_MAX_OUTPUT=20000
LOG_LEVEL=INFO
```

## Run Locally

```bash
cd Backend
python -m venv .venv
# Activate your virtual environment, then install dependencies:
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8011 --reload
```

Verify the service health at `http://127.0.0.1:8011/health`. For server deployment steps, see [Backend/DEPLOY.md](Backend/DEPLOY.md).
