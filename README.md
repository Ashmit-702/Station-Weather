# Station — a Python-backed weather instrument

A weather app with a Flask backend and a vanilla JS/CSS frontend styled like a
physical weather-station instrument panel (barograph trend line, sun-path arc,
air-quality gauge) instead of the usual "card with an icon" template.

The frontend never talks to OpenWeatherMap directly — it only calls this
server's own `/api/*` routes, so the API key stays server-side.

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env        # then paste your OpenWeatherMap key into .env
python app.py                # serves at http://localhost:5000
```

Get a free key at https://openweathermap.org/api (new keys can take up to an
hour to activate).

## Run the tests

```bash
pytest -v
```

## Deploying to Vercel

The repo already includes `vercel.json` and `api/index.py`, which is the
entrypoint structure Vercel's Python builder expects. Two things matter:

1. **Set the environment variable in the Vercel dashboard**, not just in
   `.env` (which isn't deployed): Project → Settings → Environment Variables
   → add `OPENWEATHER_API_KEY`.
2. **The database is ephemeral on Vercel.** Serverless functions run on a
   read-only filesystem except `/tmp`, so `services/db.py` detects that
   (`VERCEL` env var) and writes there instead — search history will work,
   but resets between cold starts. That's expected on serverless; use a
   hosted DB (Postgres, Turso, etc.) instead of SQLite if persistent history
   matters for the deployed version. The app also now degrades gracefully:
   if the DB layer fails to initialize for any reason, weather lookups keep
   working and history silently returns empty instead of crashing the whole
   function.

## Project layout

```
app.py                        Flask routes, error → HTTP status mapping
services/
  weather_service.py          Orchestrates OpenWeatherMap calls, concurrency, shaping
  cache.py                    Thread-safe TTL cache
  db.py                       SQLite-backed search history
  exceptions.py                Custom exception hierarchy
templates/index.html          Jinja shell
static/css/style.css          Instrument-panel styling
static/js/app.js              Frontend logic (fetch, render, SVG drawing)
tests/test_weather_service.py Unit tests (pure logic + mocked HTTP)
```

## What this demonstrates (good for a Python internship task / interview)

- **Multi-endpoint API orchestration**: current weather, 5-day forecast, and
  air quality are three separate OpenWeatherMap endpoints, chained together
  (forecast + air quality need coordinates from the first call).
- **Concurrency**: the forecast and air-quality calls are independent once
  coordinates are known, so they run in parallel via
  `concurrent.futures.ThreadPoolExecutor` instead of sequentially — a
  measurable latency win, and `fetched_in_ms` in the response shows it.
- **Thread-safe caching**: a small TTL cache with a `threading.Lock`, since
  Flask's dev server (and most WSGI servers) can handle concurrent requests
  and the free OpenWeatherMap tier has a strict rate limit.
- **A real database, not just in-memory state**: recent searches persist in
  SQLite via the stdlib `sqlite3` module, with parameterized queries only.
- **Custom exception hierarchy**: `CityNotFoundError`, `InvalidAPIKeyError`,
  `UpstreamTimeoutError` map cleanly to HTTP status codes in the Flask layer,
  instead of one generic try/except.
- **Server-side date/timezone math**: sunrise/sunset and "how far through
  daylight are we" are computed in Python with `datetime`/`timezone`, not
  guessed at in JavaScript.
- **Security-conscious architecture**: the API key lives in an environment
  variable and is never sent to the browser — the frontend is a pure
  consumer of our own JSON API.
- **Tests with mocked HTTP**: `unittest.mock.patch` stands in for
  `requests.get`, so the suite runs in under a second with no network access
  or real API key, and covers success, 404, 401, and cache-expiry paths.

## Ideas to push it further

- Swap SQLite for Postgres and add a `Dockerfile` for deployment.
- Add rate limiting per client IP (e.g. `Flask-Limiter`) in front of `/api/weather`.
- Add a `/api/weather/compare?cities=a,b,c` endpoint that fans out concurrent
  lookups for several cities at once — a natural extension of the existing
  `ThreadPoolExecutor` pattern.
