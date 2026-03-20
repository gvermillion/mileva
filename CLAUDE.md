# CLAUDE.md

This file provides guidance for AI assistants working with the **Mileva** repository.

## Project Overview

**Mileva** is a Python wrapper for the [Stellar SDK](https://stellar-sdk.readthedocs.io/). The project is in its early stages — only skeleton files exist currently (README, LICENSE, .gitignore). No source code, tests, or packaging configuration have been added yet.

- **Language:** Python
- **License:** MIT
- **Author:** Grant Vermillion

## Repository Structure

```
mileva/
├── .gitignore        # Python-specific ignore patterns
├── LICENSE           # MIT License
├── README.md         # Brief project description
└── CLAUDE.md         # This file
```

No source code exists yet. When implemented, the project will likely follow a standard Python package structure:

```
mileva/
├── mileva/           # Main package source
│   └── __init__.py
├── tests/            # Test suite
├── pyproject.toml    # Packaging and dependency config (or setup.py/setup.cfg)
└── requirements.txt  # Runtime dependencies
```

## Development Conventions

### Python Style
- Follow [PEP 8](https://peps.python.org/pep-0008/) for code style.
- Use type annotations where possible.
- Prefer `pyproject.toml` over `setup.py` for modern Python packaging.

### Testing
- Use `pytest` as the test runner (the `.gitignore` includes pytest/coverage patterns).
- Place tests in a `tests/` directory.
- Run tests with: `pytest`
- Use coverage reporting: `pytest --cov=mileva`

### Dependencies
- Pin dependencies using a `requirements.txt` or `pyproject.toml`.
- Use a virtual environment for development: `python -m venv .venv && source .venv/bin/activate`

### Stellar SDK
- The primary external dependency will be the [Stellar Python SDK](https://pypi.org/project/stellar-sdk/).
- Install with: `pip install stellar-sdk`
- Docs: https://stellar-sdk.readthedocs.io/

## Git Workflow

- **Default branch:** `main` (remote), `master` (local legacy)
- **Feature branches:** Use descriptive names, e.g. `feat/add-account-wrapper`
- Commit messages should be clear and imperative: `Add account balance lookup wrapper`

## Current State

The repository contains no source code. When contributing:

1. Set up a Python virtual environment.
2. Define the package structure under `mileva/`.
3. Add `pyproject.toml` (or `setup.py`) with dependencies.
4. Implement wrappers around the Stellar SDK.
5. Add tests in `tests/`.
6. Document public APIs with docstrings.
