# ops-1 report: organisation-service

| Part | Status |
| --- | --- |
| O1 CI (`.github/workflows/ci.yml`) | green locally |
| O2 Dockerfile / .dockerignore | built OK, 314MB |
| O3 metrics | n/a |
| O4 Sentry | done, tested with a fake event |

## O1 CI
`uv sync`, `ruff check app tests scripts`, `pytest tests/unit`, `docker build`. tests/api, tests/postgres and tests/integration need Postgres or Kafka and are not run.

Unit tests: 677 passed (672 existing plus 5 new). ruff: all checks passed.

## O2 Docker
Existing Dockerfile unchanged; `docker build` passes (314MB). Added .dockerignore.

## O3 Metrics
Not in scope (the reference implementation for multiprocess metrics).

## O4 Sentry
`app/core/sentry.py` + `app/core/redaction.py`; initialised at import of `app/main.py`, so every uvicorn worker process has it, and the outbox relay, consumer and job runner run inside those processes. Consumer failures are captured once per (topic, partition, offset) (retries and the DLQ share the key), jobs once per job, worker crashes once per distinct error. Test: `tests/unit/test_sentry.py`.

Redaction (`app/core/redaction.py`): drops request bodies, cookies and `request.env`, query strings, local variables and user data except the id; blanks any key named like key, token, secret, password, credential, authorization, cookie, jwt, bearer, email, invite, share, signature, razorpay (substring) or otp, code, pin, phone, session, content, body, document, prompt, message, text, snippet, summary, fact, title, filename, payload (whole word); masks JWTs, Bearer tokens, e-mail addresses, Razorpay ids, API keys and URL secrets inside strings. `traces_sample_rate` 0.05, `send_default_pii=False`, no local variables. Without a DSN nothing starts.

## Environment variables the owner must set
`SENTRY_DSN` (empty = Sentry off), `SENTRY_ENVIRONMENT` (defaults to `ENVIRONMENT`), `SENTRY_RELEASE` (the git sha, set by the deploy)


## Still red / not done
Nothing red.
