# Big Order Scanner - Render Ready Package

Flask + yfinance web app for scanning uploaded CSV/XLSX ticker lists for high traded-value volume events.

## Render deployment

1. Extract this ZIP.
2. Push the extracted folder to a GitHub repository.
3. In Render, choose **New +** → **Web Service**.
4. Connect the GitHub repository.
5. Use these settings:

   - Environment: `Python 3`
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --threads 4 --timeout 300`
   - Health check path: `/health`

You can also deploy using the included `render.yaml` as a Blueprint.

## Local run

```bash
pip install -r requirements.txt
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

## Notes

- Upload CSV/XLSX/XLS ticker files.
- Supported ticker formats: `RELIANCE`, `RELIANCE.NS`, `NSE:RELIANCE`.
- The app scans one ticker/timeframe at a time from the browser so progress, Stop, and Clear work reliably.
- For very large watchlists, Render is more suitable than Vercel because long-running yfinance scans can exceed serverless limits.
