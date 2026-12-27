# Contributing

Thank you for contributing to `food-safety-analytics`.

## Local Setup

Create a virtual environment (or use your global **Python 3.14.7**
distribution) and install the project dependencies:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS / Linux:      source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

This repository targets **Python 3.14.7** (declared in `.python-version` and
`pyproject.toml`). Never commit `.env` files, credentials, or hardcoded local
machine paths.

## Required Checks Before Opening a Pull Request

```bash
ruff check .
pyrefly check
python -m unittest discover -s tests -v
```

If you modify `food-safety-analytics.ipynb`, re-execute all cells end-to-end
and confirm zero errors or deprecation warnings, and verify any regenerated
charts or `visualizations/sf_food_safety_map.html`.

## Guidelines

- Keep changes small, focused, and easy to review.
- Maintain LF line endings and follow `.editorconfig`.
- Validate Markdown (no `MD031`/`MD041` warnings) and YAML files when modifying
  documentation or workflows.
- Report security issues privately via [SECURITY.md](SECURITY.md), not public
  issues.

By contributing, you agree that your contributions will be licensed under the
[MIT License](LICENSE).
