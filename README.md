# Food Safety Analytics — San Francisco Restaurants

[![CI](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/ci.yml)
[![CodeQL](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/codeql.yml/badge.svg)](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/codeql.yml)
[![Security Review](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/security.yml/badge.svg)](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/security.yml)
[![Dependency Security](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/dependency-security.yml/badge.svg)](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/dependency-security.yml)
[![Secret Scanning](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/secret-scanning.yml/badge.svg)](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/secret-scanning.yml)
[![Code Scanning](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/code-scanning.yml/badge.svg)](https://github.com/asteroidcrib729/food-safety-analytics/actions/workflows/code-scanning.yml)
[![Python 3.14.7](https://img.shields.io/badge/python-3.14.7-blue.svg)](.python-version)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Exploratory data analysis, data quality auditing, predictive non-pass risk
modeling (`RandomForestClassifier`), and interactive geospatial visualization
of San Francisco food facility health inspections using the official
[DataSF Health Inspections (2023–Present)](https://data.sfgov.org/d/tvy3-wexg)
dataset (`tvy3-wexg`).

## Key Insights & Verified Metrics

| Metric | Value |
| :--- | :--- |
| **Raw Dataset (`tvy3-wexg`)** | `23,243` rows x `26` columns (`8,802` permits, `7,639` DBAs) |
| **Cleaned Records** | `23,103` inspections (`2024-01-02` to `2026-11-20`) after removing `139` exact duplicates and `1` future-date outlier (`2031-05-16`) |
| **Outcome Breakdown** | `20,350` Pass · `694` Conditional Pass · `476` Closure · `1,583` Unspecified |
| **Data Anomalies Resolved** | `409` invalid `total_time` values (`<= 0` or `> 600` min), non-food permits (`H31`), and out-of-bounds SF coordinates |
| **Top Risk Neighborhood** | Japantown (`12.40%` non-pass rate, `250` rated inspections), followed by Bernal Heights (`9.91%`) and Lakeshore (`8.73%`) |
| **Top CalCode Citations** | `114067` (`6,613`), `114143` (`5,965`), `114259` (`5,965`), `113984` (`5,068`), `113953` (`5,035`) |
| **Reinspection Turnaround** | `859` matched non-pass to reinspection pairs (`0–90` days): median `3` days, mean `6.80` days |
| **Model Split (Chronological 80/20)** | Train: `17,216` (`2024-01-02` to `2025-10-02`) · Test: `4,304` (`2025-10-03` to `2026-11-20`, `160` non-pass) |
| **Model Performance (Holdout)** | `ROC-AUC = 0.6300` · `PR-AUC = 0.0811` · `Accuracy = 0.95` · Non-Pass Precision `0.16` / Recall `0.11` / F1 `0.13` (at `0.50` threshold) |

> **Interpreting Predicted Non-Pass Risk:** Because the model is leak-free
> (excluding same-day violation counts and inspection duration) and uses
> `class_weight='balanced'`, scores are relative inspection-priority rankings
> rather than calibrated failure probabilities.

## Visual Highlights

### Neighborhood Risk & Geospatial Distribution

![Neighborhood non-pass rates and San Francisco spatial outcome map](visualizations/neighborhood_risk_and_map.png)

Explore the interactive facility map (`Esri.WorldTopoMap`, `557` facilities with
predicted risk popups):
[Open interactive `sf_food_safety_map.html`](https://htmlpreview.github.io/?https://github.com/asteroidcrib729/food-safety-analytics/blob/main/visualizations/sf_food_safety_map.html)
(or open `visualizations/sf_food_safety_map.html` directly in any browser).

### Top Cited California Retail Food Code (CalCode) Sections

![Top 15 cited CalCode sections](visualizations/top_calcode_citations.png)

### Predictive Non-Pass Risk Model Evaluation

![ROC curve, confusion matrix, and top 12 feature importances](visualizations/model_evaluation.png)

<details>
<summary><strong>Additional Charts (Outcomes & Monthly Trends)</strong></summary>

#### Overall Inspection Ratings & Violation Counts

![Overall rating distribution and restaurant violation count boxplots](visualizations/outcome_and_violations.png)

#### Monthly Inspection Volume vs. Non-Pass Rate

![Monthly inspection volume and non-pass rate trend](visualizations/monthly_compliance_trend.png)

</details>

## Quick Start

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS / Linux:      source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# Run automated verification checks
ruff check .
pyrefly check
python -m unittest discover -s tests -v
```

Open `food-safety-analytics.ipynb` in VS Code or Jupyter (select your Python
`3.14.7` kernel) and click **Run All** to reproduce all metrics, the serialized
model, charts, and interactive map.

## Dataset

- **File:** `dataset/sf_health_inspections.csv` (`23,243` rows, `26` columns,
  ~22.8 MB)
- **Source:** [DataSF Health Inspections (2023-Present)](https://data.sfgov.org/d/tvy3-wexg)
  (San Francisco Department of Public Health, `data_as_of` through
  `2026-11-21`)
- **Direct CSV Endpoint:**
  `https://data.sfgov.org/api/views/tvy3-wexg/rows.csv?accessType=DOWNLOAD`
- **Key Fields:** `permit_number`, `dba`, `permit_type`,
  `street_address_clean`, `analysis_neighborhood`, `supervisor_district`,
  `latitude`, `longitude`, `inspection_date`, `inspection_type`,
  `inspection_frequency_type`, `total_time`, `inspector`,
  `facility_rating_status`, `violation_count`, `violation_codes`,
  `suspension_notes`, `inspection_notes`

## Project Structure

- `food-safety-analytics.ipynb` — Unified end-to-end EDA, data cleaning,
  CalCode mining, leak-free `RandomForestClassifier`, and Folium mapping
  notebook
- `dataset/sf_health_inspections.csv` — Unified DataSF inspection dataset
- `model/food_safety_random_forest_model.pkl` — Serialized
  `RandomForestClassifier` pipeline (`model`, `numeric_features`,
  `categorical_features`, `threshold`)
- `visualizations/` — Exported analysis PNGs and interactive
  `sf_food_safety_map.html` (marked `linguist-generated=true` in
  `.gitattributes`)
- `tests/test_project.py` — Automated `unittest` suite covering config
  validity, notebook compilation, dataset invariants, model inference, and
  visualization outputs
- `.github/` — Dependabot, `CODEOWNERS`, issue/PR templates, and CI/security
  workflows (`ci.yml`, `codeql.yml`, `security.yml`, `dependency-security.yml`,
  `secret-scanning.yml`, `code-scanning.yml`)
- `.editorconfig`, `.gitattributes`, `.gitignore`, `.gitleaks.toml`,
  `.python-version`, `pyproject.toml`, `pyrefly.toml`, `requirements.txt` —
  Formatting, hygiene, Python version, tooling, and flexible dependency specs
- `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE` —
  Governance and MIT licensing

<details>
<summary><strong>Detailed Environment, IDE & Pyrefly Setup</strong></summary>

### Python 3.14.7 Configuration

- **`.python-version`**: Declares `3.14.7` for environment managers and IDEs.
- **`pyproject.toml`**: Declares `requires-python = ">=3.14.7,<3.15"`, core
  runtime dependencies, and typing stub dependencies (`pandas-stubs`,
  `types-seaborn`).
- **`requirements.txt`**: Freezes runtime, notebook execution, typing stub, and
  transitive dependencies with flexible version bounds (`>=installed,<next_major`
  for SemVer and `>=installed` for CalVer packages).

Verify your active Python version:

```bash
python --version
# Expected: Python 3.14.7
```

> **Windows Note:** If multiple Python versions are installed, run `py -0p` to
> confirm `3.14` is active or invoke `py -3.14 -m pip ...` explicitly.

To install directly into a global Python `3.14.7` installation instead of a
virtual environment:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Pyrefly Configuration (`pyrefly.toml`)

Pyrefly checks syntax, types, and missing imports across both `**/*.py*` and
`**/*.ipynb` using `fallback-python-interpreter-name = "python"` and
`python-version = "3.14"`, with no machine-specific paths:

```bash
# Optional: install Pyrefly CLI outside VS Code
python -m pip install pyrefly

# Run checks and inspect resolved interpreter paths
pyrefly check
pyrefly dump-config
```

### VS Code / Antigravity Configuration (`.vscode/`)

Opening the folder applies `.vscode/settings.json` and recommends extensions
in `.vscode/extensions.json`:

- **Recommended Extensions:** `ms-python.python`,
  `ms-python.vscode-python-envs`, `meta.pyrefly`, `ms-toolsai.jupyter`, and
  `charliermarsh.ruff`.
- **Portable Workspace Settings:** Uses `"python.defaultInterpreterPath": "python"`,
  `"ruff.interpreter": ["python"]`, `"python.languageServer": "None"` (avoiding
  Pylance/Pyrefly conflicts), `"pyrefly.pyreflyExecutable": "bundled"`,
  `"python.pyrefly.diagnosticMode": "workspace"`,
  `"python.pyrefly.syncNotebooks": true`, and
  `"jupyter.excludeUserSitePackages": false`.

### Standalone Browser Notebook & Troubleshooting

- **Standalone Jupyter UI:** VS Code runs the notebook via `ipykernel` and
  `ms-toolsai.jupyter`. To launch the browser UI separately:

  ```bash
  python -m pip install notebook
  python -m notebook food-safety-analytics.ipynb
  ```

- **Missing imports:** Ensure `pip install -r requirements.txt` ran under the
  same Python `3.14.7` interpreter reported by `pyrefly dump-config` and
  selected in the notebook kernel picker.
- **Wrong kernel selected:** Open the Command Palette (`Ctrl+Shift+P`), run
  **Notebook: Select Notebook Kernel**, and choose your Python `3.14.7`
  interpreter.
- **Interactive map inline rendering:** If `IFrame` is blocked in a restricted
  viewer, open `visualizations/sf_food_safety_map.html` directly in a browser.

</details>

## Contributing & Security

- See [CONTRIBUTING.md](CONTRIBUTING.md) for local workflow and PR checks.
- See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community guidelines.
- See [SECURITY.md](SECURITY.md) for private vulnerability reporting and
  automated security controls.

## License

This project is licensed under the [MIT License](LICENSE).
