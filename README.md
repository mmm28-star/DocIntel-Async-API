# DocIntel Async API

![tests](https://github.com/mmm28-star/DocIntel-Async-API/actions/workflows/tests.yml/badge.svg)

An asynchronous document-processing API built around a job queue. Clients submit invoice text and get a job id back immediately. A separate worker does the extraction, so the API stays responsive while documents are processed.

## Services

| Service | Role |
|---|---|
| `api` | FastAPI app that validates input, creates the job and enqueues it |
| `worker` | Reads jobs from Redis, extracts fields, writes results |
| `redis` | Job queue |
| `postgres` | Job status and results |

## Diagram

```mermaid
flowchart LR
    C([Client]) -->|raw_text or file| A[API]
    A -->|insert QUEUED| P[(Postgres)]
    A -->|enqueue| Q[[Redis queue]]
    Q -->|dequeue| W[Worker]
    W -->|PROCESSING, then COMPLETED or FAILED| P
    C -->|poll job id| A
    A -->|read row| P
```

Job states: `QUEUED`, `PROCESSING`, `COMPLETED`, `FAILED`.

## Quick start

```
cp .env.example .env
docker compose up --build
curl http://localhost:8000/health
```

Submit an invoice and read the result:

```
curl -X POST http://localhost:8000/ingest \
  -F $'raw_text=Invoice #INV-1001
From: Acme Corporation
Invoice Date: 2026-03-01
Currency: USD
Total Amount Due: 1200.50'

curl http://localhost:8000/result/<job_id>
```

You can also upload a text file with `-F "file=@sample_data/invoice_1.txt"`.

## Listing jobs

`GET /jobs` returns recent jobs, newest first. Optional query parameters: `status` (QUEUED, PROCESSING, COMPLETED or FAILED), `limit` (1 to 100, default 20) and `offset`.

## Retries

The worker tries each job up to `MAX_ATTEMPTS` times (default 3), waiting `RETRY_DELAY_SECONDS` (default 1) between attempts, before marking it `FAILED`.

## Output

A completed job returns the six required fields (`document_type`, `invoice_number`, `invoice_date`, `vendor_name`, `currency`, `total_amount`), optional `due_date`, `tax_amount`, `po_number` and `payment_terms`, a `confidence_score` between 0 and 1, and a summary such as:

```
Invoice INV-1001 from Acme Corporation dated 2026-03-01 with total USD 1200.50.
```

## Running the tests

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest -q
```

The tests use Python 3.10 or newer (the Docker images use 3.11). The API tests replace the database and the queue with stubs, so they need no running services. They cover the field extraction, the defaults when nothing matches, and the `/health`, `/ingest` and `/result` endpoints.

## Notes

Design notes are in `docs/ARCHITECTURE.md`. The processor is rule-based on purpose, so the queue and service boundaries can be settled before any model is added.

## Known limitations

- Extraction is a set of regular expressions. It works on plain-text English invoices that follow a labelled layout and will miss other formats. The vendor name stops at the next field label, so a vendor whose name contains a word such as Total or Invoice is cut short.
- Uploads and text larger than 1 MB (`MAX_UPLOAD_BYTES`) are rejected with HTTP 413.
- PDFs and images are not parsed. A binary upload is stored as a placeholder string.
- Line items and addresses exist in the schema but are never filled in. The PO number and payment terms are only picked up when they are labelled, for example `PO Number: PO-7731` and `Payment Terms: Net 30`.
- The confidence score is the weighted share of fields found in the text. It measures completeness, not whether the values are correct.
- There is no authentication. Jobs are not separated per user.
- Failed jobs are retried (3 attempts, 1 second apart by default) with the whole job repeated. The extractor is deterministic, so retries help with transient failures such as a database outage, not with input it cannot parse.
- The Kubernetes folder only holds a placeholder README.
- The tests stub the database and queue. The full Docker Compose stack is not covered by automated tests.
