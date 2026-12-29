# Deploy-1: organisation-service

## Changes
- README: "First-time setup in a container" (`scripts.create_db`, `alembic upgrade head`, `scripts.create_topics`).
- CI: after `docker build`, the workflow now runs the image twice: `uvicorn --version`, then `import app.main` (creating
  `PROMETHEUS_MULTIPROC_DIR` first, as the CMD does; without it the import fails with FileNotFoundError).

## Checks (local image `organisation-service:deploy1`, 314 MB)
- Launcher: pass. App import: pass. `alembic.ini`, the migrations and both scripts are in the image; `alembic history`
  runs and both script modules import. The setup commands were not run against a database or Kafka.
- Unit tests (`tests/unit`): 677 passed.
- The CI workflow itself has not run (nothing pushed).
