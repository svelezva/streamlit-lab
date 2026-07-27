# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This is a lab/scratch repo for experimenting with Streamlit. It is not a production application — expect the structure to be minimal and to change as experiments are added.

## Dependency management

This project uses [uv](https://docs.astral.sh/uv/) (not pip/venv/poetry/conda) for the Python version, virtual environment, and dependencies. `pyproject.toml` and `uv.lock` are the source of truth and are committed; `.venv/` is not.

Common commands:
- `uv sync` — install/update the environment to match `uv.lock` (run after cloning or pulling changes to `pyproject.toml`)
- `uv run streamlit run app.py` — run the app
- `uv add <package>` — add a runtime dependency
- `uv add --dev <package>` — add a dev-only dependency
- `uv remove <package>` — remove a dependency
- `uv lock` — regenerate `uv.lock` after manually editing `pyproject.toml`

Do not use `pip install` directly in this repo — it won't update `pyproject.toml`/`uv.lock` and will drift from the managed environment.

## Current structure

- `app.py` — entrypoint (currently a placeholder; the real Streamlit app logic will live here or in modules added alongside it as experiments grow), named per Streamlit's own convention (see `.claude/skills/developing-with-streamlit`)
- No test suite or linter is configured yet in this repo.
