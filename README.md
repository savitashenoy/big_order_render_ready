# Big Order Scanner - Render Ready

This package is prepared for Render deployment.

## Render Settings

Build Command:

```bash
python --version && python -m pip install --upgrade pip setuptools wheel && pip install --prefer-binary -r requirements.txt
```

Start Command:

```bash
gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --threads 4 --timeout 300
```

Health Check Path:

```text
/health
```

## Dependency Fix

The previous package pinned `pandas==2.2.2`, which failed on Render when the build environment selected Python 3.14-compatible package candidates. This package uses compatible version ranges and keeps `runtime.txt` plus `.python-version` in the project root.

## Important

Deploy the contents of this folder as the root of your GitHub repository. The files `runtime.txt`, `requirements.txt`, `app.py`, and `render.yaml` must be in the repo root.
