# BleakFaith Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-d97706?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-1d4ed8?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-4f46e5?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

*An intuitive, extensible, and fully open‑source tool for strategic planning, resource allocation, and timeline management.*

---

## Overview

BleakFaith Planner is a modern, cross‑platform application designed to help individuals, teams, and organizations transform ideas into actionable roadmaps. Whether you are managing a product backlog, coordinating a research project, or simply trying to keep personal goals on track, BleakFaith offers a clean user experience backed by a powerful data model.

Built with **Python 3.11+**, **FastAPI**, and **React** (via Vite), the project follows a modular architecture that separates the core planning engine, the API layer, and the front‑end UI. This separation enables developers to replace or extend any component without affecting the rest of the system.

Key design principles include:

* **Clarity** – Every screen, endpoint, and configuration file is documented and self‑explanatory.
* **Extensibility** – Plug‑in points for custom task types, resource calculators, and visual themes.
* **Reliability** – Comprehensive test coverage, type hints throughout the codebase, and CI pipelines that enforce quality gates.
* **Portability** – Runs on Linux, macOS, and Windows out of the box; Docker images are provided for containerized deployments.

BleakFaith Planner is released under the **MIT License**, encouraging both personal use and commercial integration. Contributions are welcomed from the community, and a clear contribution guide is included in the repository.

---

## Key Features

- **Dynamic Work Breakdown Structure (WBS)**
 - Create hierarchical task trees with unlimited depth.
 - Drag‑and‑drop reordering, cloning, and bulk editing.

- **Resource Allocation Engine**
 - Define resources (people, equipment, budget) with capacity constraints.
 - Automatic load balancing based on skill profiles and availability calendars.

- **Gantt‑Style Timeline Visualization**
 - Interactive charts powered by **visx** that support zoom, pan, and critical‑path highlighting.
 - Export timelines to SVG, PNG, or PDF for presentations.

- **Milestone & KPI Tracking**
 - Attach quantitative Key Performance Indicators to any node.
 - Real‑time progress gauges and trend analysis.

- **Versioned Planning**
 - Every change is stored as a commit‑like snapshot, enabling rollback and audit trails.
 - Compare two plan versions side‑by‑side.

- **Collaborative Editing**
 - WebSocket‑based live editing with conflict resolution.
 - Role‑based permissions (Viewer, Editor, Manager, Administrator).

- **Extensible Plug‑in System**
 - Write plug‑ins in Python or JavaScript to add custom validators, calculators, or UI widgets.
 - Plug‑ins are discovered automatically from a designated directory.

- **Robust API**
 - Fully documented OpenAPI (Swagger) specification.
 - Supports JSON‑API, GraphQL, and WebSocket endpoints for integration with CI pipelines, reporting tools, or other enterprise systems.

- **Internationalisation (i18n)**
 - UI strings externalised; translations can be contributed via standard gettext files.

- **Offline Mode**
 - Service workers cache the UI and data, allowing planning work without an active internet connection.

- **Automated Reporting**
 - Schedule PDF or Markdown reports that summarise progress, risk, and resource utilisation.

---

## Configuration

BleakFaith Planner relies on a small set of configuration files that live in the repository root. All files are **YAML** formatted for readability.

### `config.yaml`

```yaml
# Core server configuration
server:
 host: "0.0.0.0"
 port: 8000
 reload: true # Enable hot‑reload in development
 log_level: "info"

# Database settings – supports PostgreSQL, SQLite, or MySQL
database:
 driver: "postgresql"
 url: "postgresql://bf_user:bf_pass@localhost:5432/bf_planner"
 pool_size: 20
 echo: false # Echo SQL statements for debugging

# Authentication & security
auth:
 jwt_secret: "CHANGE_ME_TO_A_STRONG_RANDOM_VALUE"
 token_expiry_minutes: 120
 password_hash_algo: "argon2"

# Feature toggles – enable/disable optional modules
features:
 offline_mode: true
 analytics: false
 email_notifications: true

# Plug‑in discovery
plugins:
 directory: "./plugins"
 auto_reload: true
```

### `frontend.env`

```env
# Vite environment variables for the React front‑end
VITE_API_BASE_URL=http://localhost:8000/api
VITE_WS_BASE_URL=ws://localhost:8000/ws
VITE_DEFAULT_THEME=light
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `BF_LOG_LEVEL` | Overrides the log level defined in `config.yaml`. | `info` |
| `BF_DEBUG` | Enables debug mode for the FastAPI server. | `false` |
| `BF_PLUGIN_PATH` | Additional directories to search for plug‑ins (colon‑separated). | – |

### Customising Themes

BleakFaith ships with **light** and **dark** themes. To add a new theme:

1. Create a CSS module under `frontend/src/themes/your-theme.module.css`.
2. Export a JSON descriptor in `frontend/src/themes/your-theme.json` containing colour tokens.
3. Register the theme in `frontend/src/themeRegistry.ts`.

---

## Usage

Below is a step‑by‑step guide for developers and end users alike.

### 1. Prerequisites

- **Python 3.11** or newer.
- **Node.js 20+** (for front‑end compilation).
- **Docker** (optional, for containerised deployment).
- **PostgreSQL** (or SQLite for quick local testing).

### 2. Clone the Repository

```bash
git clone https://github.com/your-org/BleakFaith-Planner.git
cd BleakFaith-Planner
```

### 3. Set Up the Backend

```bash
# Create a virtual environment
python -m venv .venv
source .venv/bin/activate # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r backend/requirements.txt

# Apply database migrations
alembic upgrade head
```

### 4. Set Up the Front‑end

```bash
cd frontend
npm ci # Installs exact versions from package-lock.json
npm run dev # Starts Vite dev server on http://localhost:5173
```

The front‑end will automatically proxy API calls to the FastAPI server (configured via `frontend.env`).

### 5. Run the API Server

From the repository root:

```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

You should now have:

- API reachable at `http://localhost:8000/api/docs` (Swagger UI).
- Web UI reachable at `http://localhost:5173`.

### 6. Create Your First Plan

1. Open the web UI and register a new account.
2. Click **“New Plan”**, give it a name, and optionally import a CSV of tasks.
3. Use the **Task Tree** view to add subtasks, assign owners, and set estimates.
4. Switch to **Resources** to define team members, their skill matrix, and availability.
5. Click **“Generate Schedule”** – the engine will compute a feasible timeline respecting all constraints.
6. Save the plan. A version snapshot is automatically created.

### 7. Deploying with Docker (Production)

A production‑ready Dockerfile is provided in the repository root.

```bash
# Build the image
docker build -t bleakfaith/planner:latest .

# Run the container (replace DB URL with your production database)
docker run -d \
 -p 80:8000 \
 -e BF_LOG_LEVEL=warning \
 -e DATABASE_URL=postgresql://user:pass@dbhost:5432/bf \
 -v /path/to/plugins:/app/plugins \
 bleakfaith/planner:latest
```

The container serves both the API and the compiled front‑end assets via **uvicorn** and **Starlette’s static files** middleware.

### 8. Extending with Plug‑ins

Create a new directory under `plugins/` (e.g., `plugins/custom_costs`). Inside, add an `__init__.py` and any supporting modules.

```python
# plugins/custom_costs/__init__.py
from bleakfaith.core import PlannerPlugin

class CostEstimator(PlannerPlugin):
    name = "Custom Cost Estimator"

    def on_task_created(self, task):
        # Example: add a cost field based on task type
        task.metadata["estimated_cost"] = self.calculate_cost(task)

    def calculate_cost(self, task):
        base = 100
        if task.type == "development":
            return base * 1.5
        return base
```

The plug‑in will be auto‑discovered at server start (or hot‑reloaded if `auto_reload` is true).

---
