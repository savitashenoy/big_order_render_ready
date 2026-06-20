# Big Order Scanner - Render Ready

This package is configured for Render deployment.

## Why this fixed package exists

Your Render build was using Python 3.14, which forced pandas to compile from source and failed during C/C++ compilation. This package pins Python to 3.11.9 using `runtime.txt` and `.python-version`, and uses dependency versions with stable prebuilt wheels.

## Render settings

Build Command:

```bash
python -m pip install --upgrade pip setuptools wheel && pip install --only-binary=:all: -r requirements.txt
```

Start Command:

```bash
gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --threads 4 --timeout 300
```

Health Check Path:

```text
/health
```

## Local run

```bash
pip install -r requirements.txt
python app.py
```

Then open:

```text
http://127.0.0.1:5000
```

## Notes

- For large ticker files, Render free instances may take time to scan because yfinance calls are network-bound.
- If Render still uses Python 3.14, check that `runtime.txt` is committed at the repository root.
