# streamlit-lab
Lab repo to test streamlit

## Dependency management with uv

This project uses [uv](https://docs.astral.sh/uv/) to manage its Python version, virtual environment, and dependencies.

### Setup

1. Install uv (if you don't have it already):
   ```
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
2. Sync the environment (creates `.venv` and installs exact versions from `uv.lock`):
   ```
   uv sync
   ```

### Common commands

- Run the app: `uv run streamlit run app.py`
- Add a dependency: `uv add <package>`
- Add a dev-only dependency: `uv add --dev <package>`
- Remove a dependency: `uv remove <package>`
- Update the lockfile after manual edits to `pyproject.toml`: `uv lock`

### Notes

- `pyproject.toml` and `uv.lock` are committed and define the reproducible environment; `.venv/` is not committed.
- The Python version is pinned in `.python-version`.
