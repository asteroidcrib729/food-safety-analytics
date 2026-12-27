# Security Policy

## Supported Versions

Security updates are applied to the latest code on the `main` branch.

| Version / Branch | Supported |
| :--- | :--- |
| `main` (`0.1.x`) | Yes |
| Older commits / tags | No |

## Reporting a Vulnerability

Do **not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via
[GitHub Security Advisories](https://github.com/asteroidcrib729/food-safety-analytics/security/advisories/new).
Please include:

- A description of the vulnerability and its potential impact.
- Minimal reproduction steps or a proof of concept.
- The affected file, notebook cell, or dependency version.

## Response Expectations

- **Acknowledgement:** Within 3 business days.
- **Triage & status update:** Within 7 business days.
- **Fix & disclosure:** Coordinated privately once a patch is verified.

## Security Practices

- **Serialized Model Safety:** `model/food_safety_random_forest_model.pkl` is a
  `joblib`/pickle artifact trained solely from the public DataSF dataset in
  `food-safety-analytics.ipynb`. Never load untrusted `.pkl` files from
  unverified sources.
- **No Secrets or Personal Paths:** Keep credentials, tokens, `.env` files, and
  machine-specific absolute paths out of tracked repository files.
- **Automated Security Controls:** This repository runs Dependabot (alerts,
  security updates, and weekly version updates), Dependency Review, `pip-audit`,
  CodeQL (`python` and `actions`), Bandit, Ruff security rules (`S`), Trivy
  filesystem/misconfiguration scanning, and Gitleaks secret scanning.

## Temporary Advisory Exceptions

- **`CVE-2026-137940` (`pillow==13.0.0`, Medium):** Integer overflow in
  `PIL.ImageMath` (`DIV_I`/`MOD_I`) on crafted 32-bit signed TIFF images. As of
  `2026-12-27`, `13.0.0` is the latest release on PyPI (fix targeted in
  `13.1.0`). This project only uses Pillow transitively via `matplotlib` to
  export charts and does not invoke `ImageMath` or parse untrusted images.
  Remove `--ignore-vuln CVE-2026-137940` from
  `.github/workflows/dependency-security.yml` once `pillow>=13.1.0` is
  published.
