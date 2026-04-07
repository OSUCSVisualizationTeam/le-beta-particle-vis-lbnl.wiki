_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Developer Setup & Project Conventions

## Prerequisites
-   **Runtime:** Python 3.10+
-   **GUI Framework:** PySide6 (Install via pip)
-   **Database:** MySQL (Local or Docker container)
-   **Cache/Signals:** Redis (Local or Docker container)
-   **Tooling:** Docker & Docker Compose (for spinning up test backend services)

## Clone and setup
```bash
git clone https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl.git
cd le-beta-particle-vis-lbnl
```

## Run locally (Desktop GUI)

### 1. Create the conda environment

```bash
conda env create -f environment.yml   # creates the "mlccd_viz" environment
conda activate mlccd_viz
```

### 2. Launch the application

```bash
python run_app.py
```

### 3. Run tests & linting (mirrors CI)

```bash
# Lint — fatal errors first, then all warnings
flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics --exclude=archive
flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics --exclude=archive

# Unit tests
PYTHONPATH=src pytest tests/
```

### Database Setup

Under the database-docker directory in the project, add a new file named .env and insert the following:
```
DB_ROOT_PASSWORD=PasswordOfYourChoice
```
Now with Docker installed, under the database-docker directory to launch the local MySQL server:
```bash
docker-compose up -d
```

### Alternative: UV environment

If you prefer [uv](https://docs.astral.sh/uv/) over conda:

```bash
uv sync                                        # install dependencies (Python 3.10 pinned in .python-version)
uv run lbnlvis                                 # launch the app
uv sync --extra dev                            # install dev dependencies
QT_QPA_PLATFORM=offscreen uv run pytest tests  # run tests headless
```

### Database on macOS (Docker Desktop)

The project includes a ready-to-use Docker Compose setup under `database-docker/`.

**Prerequisites:** [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)

1.  Create the environment file:
    ```bash
    echo "DB_ROOT_PASSWORD=PasswordOfYourChoice" > database-docker/.env
    ```

2.  Start the MySQL container:
    ```bash
    cd database-docker
    docker compose up -d
    ```
    The `lbnlfits` database is created automatically and the schema from
    `init-scripts/eventPersistence.sql` is applied on first launch.

3.  Verify the container is running:
    ```bash
    docker ps                                           # should show mysql-database
    mysql -h 127.0.0.1 -P 3306 -u root -p lbnlfits     # connect and inspect
    ```

4.  Stop or tear down:
    ```bash
    docker compose down         # stop container, keep data
    docker compose down -v      # stop container and wipe data volume
    ```

### Building release packages

Release builds use a UV virtual environment (not conda) to avoid opencv
bundling issues with PyInstaller:

```bash
python packaging/build.py                      # auto-detects platform and arch
python packaging/build.py --platform macos     # explicit platform
python packaging/build.py --skip-pyinstaller   # repackage existing dist/ output
python packaging/build.py --no-use-venv        # use current Python instead of UV venv
python packaging/build.py --clear              # remove all build artifacts
```

The build script creates a `.packaging-venv` with the required tools
(PyInstaller, Pillow, etc.) and produces platform-specific installers in
`dist/` named `LBNLVis-{OS}-{arch}-{version}.{ext}`.

## Repo layout (conventions)

```
le-beta-particle-vis-lbnl/
├── run_app.py                  # Application entry point
├── environment.yml             # Conda environment definition (mlccd_viz)
│
├── src/le_beta_vis/
│   ├── common/                 # Shared models, services & utilities (re-exported via __init__.py)
│   ├── config/                 # defaults.yaml and config bootstrap
│   ├── frontend/               # PySide6 desktop GUI
│   │   ├── views/              #   View layer (QWidgets)
│   │   ├── viewmodels/         #   ViewModel layer (pure Python, no Qt types)
│   │   ├── widgets/            #   Reusable custom widgets
│   │   └── fitsconverters/     #   FITS-to-image conversion helpers
│   ├── backend/                # Unattended processing pipeline & DB schema
│   └── resources/              # Icons and other static assets
│
├── tests/                      # Unit tests (ViewModels & services; no QApplication)
├── wiki/                       # Project documentation (mirrors GitHub wiki)
└── archive/                    # Historical artifacts and experiments
```

