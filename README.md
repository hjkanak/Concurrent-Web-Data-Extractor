# Concurrent-Web-Data-Extractor

A typed, tested command-line tool that fetches many pages at once, retries failures, respects
robots.txt and per-host rate limits, and saves clean text as JSONL: the first stage of a RAG or data
pipeline.


## Features

- Concurrent fetching with asyncio and httpx, with a global concurrency limit
- Retries with exponential backoff and jitter, including `Retry-After`
- robots.txt support and per-host rate limiting
- HTML cleaned to readable text in a process pool, saved as JSONL

## Setup (Windows PowerShell, Python 3.12+)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt -e .
```

## Usage

```powershell
python scripts/make_urls.py
fetcher fetch data/urls.txt -o data/pages.jsonl
fetcher stats data/pages.jsonl
python scripts/to_chunks.py data/pages.jsonl
```

Set your own user agent before crawling sites that aren't yours:

```powershell
$env:FETCHER_USER_AGENT = "your-bot-name/0.1 (+mailto:you@example.com)"
```

## What's inside

```
src/fetcher/
  models.py     Page and Status: what one fetched page looks like (Pydantic)
  config.py     FetchConfig: every knob in one frozen dataclass
  fetch.py      Fetcher: asyncio + httpx, semaphore, retries, rate limit, robots.txt
  retry.py      which failures to retry, exponential backoff with full jitter, Retry-After
  ratelimit.py  per-host rate limiter
  robots.py     robots.txt cache (RFC 9309 rules for 4xx and 5xx)
  clean.py      HTML -> readable text
  log.py        JSON logs that print above the progress bar
  output.py     JSONL writer and reader
  cli.py        Typer CLI: `fetcher fetch` and `fetcher stats`
scripts/        URL list builder, fetch demo, flaky test server, benchmark, RAG chunking
tests/          pytest with httpx.MockTransport (no real network)
```

## Options

```
fetcher fetch URLS_FILE [-o pages.jsonl] [--concurrency 10] [--rps 10] [--timeout 10]
                        [--retries 3] [--workers 4] [--no-robots] [--user-agent ...]
                        [--log-level info]
```

`--concurrency` caps requests in flight across all hosts; `--rps` caps requests per second to any
single host (0 turns it off); `--workers` is how many processes clean HTML (0 = one thread).

## Benchmark

Compare concurrency, rate limit and worker settings on your own machine:

```powershell
python scripts/bench.py
```

## Checks

```powershell
ruff check .
ruff format --check .
mypy
pytest -v
```



## Retries and timeouts, locally

`scripts/flaky_server.py` starts a server that fails on purpose (503s, a 429 with Retry-After, a
404, a page slower than the timeout, and a robots.txt rule), so you can watch the retry logic work:

Start the server in one PowerShell window:

```powershell
python scripts/flaky_server.py 8765
```

Then, in a second window with the virtual environment activated:

```powershell
python scripts/demo_fetch.py --timeout 2 http://127.0.0.1:8765/flaky/1 http://127.0.0.1:8765/slow
```
