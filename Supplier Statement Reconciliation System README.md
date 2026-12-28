# Supplier Statement Reconciliation System

A modular monolith built with **FastAPI**, **PostgreSQL**, and **React** to automate B2B supplier statement reconciliation—covering document ingestion, transaction normalization, deterministic matching, discrepancy review workflows, and audit-ready reporting with strict organization-level data isolation.

## Why This Exists

Manual supplier reconciliation slows down accounts payable teams and lets duplicate invoices, unapplied credits, and billing drift slip through. This system takes raw supplier statements and internal ledger records, normalizes them into a single schema, runs deterministic matching passes, flags exceptions for human review, and produces verifiable audit trails.

Keeping it as a **modular monolith** keeps transactional integrity, tenant isolation, and hosting costs practical for pilot rollouts without unnecessary microservice overhead.

## Core Features

- **Document Ingestion:** Accepts uploaded supplier statements (PDFs, scans, and CSV/Excel exports) and extracts line items into structured staging tables with quality checks.
- **Transaction Normalization:** Standardizes dates, currencies, reference codes, invoice numbers, and debit/credit signs across inconsistent supplier formats.
- **Deterministic Matching Engine:** Runs rule-based passes (exact reference/amount, composite keys, and configurable tolerance thresholds) to classify matches, partial matches, duplicates, missing invoices, and rounding variances.
- **Exception Review Queue:** Routes unmatched or ambiguous line items to a human review workflow with approval, rejection, adjustment notes, and status tracking.
- **Audit-Ready Reporting:** Produces reconciliation summaries, exception logs, and exportable audit trails linked to reviewer actions and source documents.
- **Organization-Level Data Isolation:** Scopes API access, database queries, and stored files by `organization_id` so client data remains strictly segregated.

## Architecture

```text
[React Frontend]
       |
       v
[FastAPI Modular Monolith]
  ├── Ingestion & Extraction
  ├── Normalization Service
  ├── Deterministic Matching Engine
  ├── Exception & Review Workflow
  ├── Reporting & Exports
  └── Auth & Tenant Isolation
       |
       v
[PostgreSQL] (org-scoped records, audit logs, reconciliation runs)
```

## Tech Stack

- **Backend:** Python, FastAPI, SQLAlchemy, PostgreSQL
- **Frontend:** React
- **Infrastructure:** Docker (optional), managed PostgreSQL, object storage for source statements

## Project Structure

```text
supplier-reconciliation-system/
├── backend/
│   ├── app/
│   │   ├── modules/
│   │   │   ├── ingestion/       # File upload, validation, staging extraction
│   │   │   ├── normalization/   # Parsers, reference/currency standardization
│   │   │   ├── matching/        # Deterministic rules & tolerance checks
│   │   │   ├── reviews/         # Discrepancy queue & resolution actions
│   │   │   ├── reporting/       # Audit summaries & exports
│   │   │   └── organizations/   # Tenant scoping & access control
│   │   ├── db/                  # Database session & migrations
│   │   └── main.py
│   └── tests/
├── frontend/
│   ├── src/
│   │   ├── features/            # Uploads, matching workbench, reviews, reports
│   │   └── components/
│   └── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL 15+

### Backend Setup

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in `backend/` with your database and auth settings:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/supplier_recon
SECRET_KEY=replace-with-a-secure-secret
```

Run migrations and start the API:

```bash
alembic upgrade head
uvicorn app.main:app --reload
```

API docs will be available at `http://localhost:8000/docs`.

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## Testing

```bash
cd backend
pytest
```

## Security & Data Integrity

- Every query, mutation, and export is scoped by `organization_id`.
- Extracted statement lines remain in staging until validated and reconciled.
- Manual overrides, threshold updates, and reconciliation runs are logged for auditability.

## Roadmap

- [ ] Expand extraction handling for skewed multi-page statements and manual adjustments.
- [ ] Add fixture-based regression tests for split payments, credit memos, and partial settlements.
- [ ] Finalize lean cloud deployment setup (containerized API, managed PostgreSQL, object storage).
- [ ] Add a seeded demo organization for B2B pilot walkthroughs.

## License

All rights reserved. Update this section with your preferred license (e.g., MIT or proprietary).