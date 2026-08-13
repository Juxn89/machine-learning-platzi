# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **machine learning project** from Platzi (a tech education platform). The project uses Python with support for common ML workflows including:
- Jupyter notebooks for exploration and experimentation
- Interactive frameworks like Streamlit and Marimo for building dashboards/applications
- Standard Python tooling for package management and development

## Development Setup

### Python Environment
- Python version should be specified in the project (`.python-version` or similar)
- Use virtual environments: `python -m venv venv` then activate:
  - Windows: `venv\Scripts\activate`
  - macOS/Linux: `source venv/bin/activate`
- Install dependencies with `pip install -r requirements.txt` (once created)

### Common Commands
- **Install dependencies**: `pip install <package>`
- **Run a Jupyter notebook**: `jupyter notebook` (requires `jupyter` installed)
- **Run a Streamlit app**: `streamlit run app.py`
- **Run a Marimo notebook**: `marimo edit notebook.py`
- **Type checking**: `mypy .` (if mypy is configured)
- **Linting**: `ruff check .` (if ruff is configured)
- **Tests**: `pytest` (if pytest is configured)

## Project Structure (to be defined)

As the project develops, follow these conventions:
- **`notebooks/`** - Jupyter notebooks for EDA and experimentation
- **`src/`** - Main source code (model training, utilities)
- **`tests/`** - Unit and integration tests
- **`data/`** - Data files (raw, processed)
- **`models/`** - Trained model artifacts
- **`scripts/`** - One-off utility scripts
- **`requirements.txt`** - Python dependencies

## Important Files to Create
- `requirements.txt` - List all dependencies with pinned versions
- `.python-version` - Specify Python version (if using pyenv)
- `README.md` - Project overview, setup instructions, and usage

## Testing & Code Quality
- Use `pytest` for unit tests
- Use `ruff` for linting and formatting (configured in `pyproject.toml`)
- Use `mypy` for type checking if adding type hints
- Keep notebooks for experimentation, but extract reusable code to `src/`

## Dependencies to Consider
Based on the .gitignore, this project may use:
- **Data**: pandas, numpy
- **ML/Stats**: scikit-learn, scipy, statsmodels
- **Deep Learning**: tensorflow, pytorch
- **Visualization**: matplotlib, seaborn, plotly
- **Notebooks**: jupyter, jupyterlab
- **Apps**: streamlit, marimo
- **Dev**: pytest, ruff, mypy, black

## Conventions
- Use descriptive variable and function names
- Add docstrings to functions and classes
- Keep notebooks focused on one task per notebook
- Extract utility functions from notebooks to `.py` files in `src/`
- Use `.gitignore` to keep data and model artifacts out of version control

## When Starting New Work
1. Check if `requirements.txt` or `pyproject.toml` exists
2. Ensure the Python environment is activated
3. Install dependencies before running code
4. For ML model work: clarify data location, preprocessing steps, and expected outputs
5. For notebooks: keep them organized by purpose (EDA, feature engineering, training, etc.)
