# Docuflow

**Contract compliance you can actually audit.**

[![Video Demo](https://img.shields.io/badge/▶_Video_Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/YDsY8cSbjls) [![Slides](https://img.shields.io/badge/📄_Slides-0077B5?style=for-the-badge&logo=googledocs&logoColor=white)](https://drive.google.com/file/d/1zQPpU_O21IU1ti_Yah_hCYzJ73DzN9kK/view?usp=sharing)

Docuflow reads your vendor contracts, pulls out the pricing rules, checks every invoice line against them, and shows you exactly why it flagged or cleared each charge, down to the word-for-word contract quote it relied on.

Built for AP and procurement teams who need to catch overcharges before they become write-offs, without trusting a black box.

---

## The Problem

Accounts Payable teams manually check thousands of invoices against multi-page contracts every month. It takes 15-30 minutes per invoice, mistakes slip through when people get tired, and there's no paper trail for why something was approved. Industry estimates put the cost of these missed overcharges at 1-3% of total vendor spend.

Existing tools either need hand-coded templates for every contract format or use LLMs that summarize contracts but can't prove their conclusions. Neither works when you need an auditable result.

## How Docuflow Works

1. **Upload** a contract and invoices as PDFs
2. **Docuflow extracts** structured clauses and line items using agentic document extraction
3. **The AI reads** the contract and proposes pricing rules, but every rule must include a verbatim quote from the contract text
4. **An evidence layer verifies** that each quote actually exists in the source document. If it doesn't, the rule is thrown out and logged
5. **Plain arithmetic** compares the validated rules against invoice charges. No LLM makes the final call
6. **You get** a full compliance report: violations with dollar amounts, the exact contract clause that was breached, recommended next steps, a risk score, and a highlighted PDF showing which lines were flagged

When the system isn't sure (no matching contract, all evidence checks failed, line items had to be inferred), it doesn't guess. It escalates and tells you exactly what needs a human look.

---

## Screenshots

### Dashboard
![Dashboard](assets/Dashboard.png)

### Invoices
![Invoices](assets/Invoices.png)

### Contracts with Inline Queries
![Contracts with Inline Queries](assets/contracts.png)

### Violation Analysis
![Violation Analysis](assets/ViolationAnalysis.png)

### Audit Trace & Line Evaluations
![Audit Trace & Line Evaluations](assets/AuditTrace.png)

### Highlighted PDFs
![Highlighted PDFs](assets/HighlightedPDF.png)

---

## Key Features

- **Evidence-gated AI**: Every pricing rule the LLM extracts must cite a verbatim contract quote, verified against the source text before it can affect any decision
- **Full audit trail**: Retrieval queries, similarity scores, contract IDs, which rules passed or failed validation and why, line-by-line evaluation outcomes
- **Deterministic compliance checks**: The final judgment is arithmetic (expected price vs. actual price), never an LLM opinion
- **Smart escalation**: Five coded escalation types and six review statuses so the system never fails silently and never defaults to "cleared" when it's unsure
- **Highlighted PDFs**: Flagged charges are annotated directly on the invoice with bounding boxes
- **Contract Q&A**: Ask natural-language questions about your contracts with source-grounded RAG answers
- **Risk scoring**: Quantified financial exposure per invoice with severity tiers (high / medium / low)
- **Hard safety boundaries**: Will never give legal advice, never approve payments, every output includes operational disclaimers

## Tech Stack

- **FastAPI** (Python) for the backend API
- **PostgreSQL + pgvector** for storage and semantic similarity search
- **Google Gemini** for embeddings and text generation
- **Landing AI ADE** for PDF parsing and structured data extraction
- **AWS S3** for PDF storage and highlighted report delivery
- **PyMuPDF** for visual PDF annotation of flagged line items

## Architecture

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Upload PDF  │────▶│  Landing AI ADE   │────▶│  PostgreSQL +   │
│  (Invoice /  │     │  (Parse & Extract)│     │  pgvector       │
│   Contract)  │     └──────────────────┘     │  (Store & Embed)│
└─────────────┘                               └────────┬────────┘
                                                       │
                                                       ▼
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Compliance  │◀────│  Evidence        │◀────│  Vector Search  │
│  Report      │     │  Validation      │     │  (Retrieve      │
│  + Risk Score│     │  (Verify Quotes) │     │   Contract      │
│  + Actions   │     └──────────────────┘     │   Clauses)      │
└──────┬──────┘                               └─────────────────┘
       │
       ▼
┌──────────────┐
│  Highlighted  │
│  PDF on S3    │
└──────────────┘
```

## Getting Started

### Prerequisites

- Python 3.8+
- PostgreSQL with pgvector extension
- [Google Gemini API key](https://aistudio.google.com/)
- [Landing AI API key](https://landing.ai/)

### Setup

```bash
# Clone the repo
git clone <repo-url>
cd server-side

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Fill in your API keys and database credentials in .env

# Run the server
python main.py
```

The API will be available at `http://localhost:8001`.

### Quick Docker Start

```bash
cp .env.example .env
# Edit .env with your credentials

docker-compose up -d
```

## API Overview

| Endpoint | What it does |
|----------|-------------|
| `POST /upload_document` | Upload an invoice or contract PDF |
| `POST /analyze_invoice/{id}` | Run compliance check on a single invoice |
| `POST /analyze_invoices` | Check a specific list of invoices |
| `POST /analyze_invoices_bulk` | Check all pending invoices (up to 200) |
| `POST /query_contracts` | Ask a question about your contracts (RAG) |
| `GET /invoices` | List all invoices |
| `GET /contracts` | List all contracts |
| `GET /invoices/{id}/compliance_report/latest` | Get the latest compliance report |

## What Docuflow Will Not Do

These are architectural boundaries, not disclaimers:

- **No legal advice.** Outputs are operational guidance for AP workflows.
- **No payment decisions.** The system flags and recommends; humans approve.
- **No silent failures.** When something breaks or context is missing, the system escalates with a coded reason instead of guessing.

---

**Built at Cornell Tech.**
