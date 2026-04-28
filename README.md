# Agentic Invoice Processing AI — Groq Edition

An AI-powered invoice automation system using **Groq API** (`llama-3.3-70b-versatile`) for lightning-fast agentic invoice processing, Q&A, and decisions.

## Features

- 📄 **PDF Ingestion** — Extracts invoice fields (number, vendor, amount, date) from real PDFs using PyMuPDF
- 🤖 **AI Agent** — Uses Groq's tool-calling API to approve, flag, or reject invoices with full reasoning
- 💬 **Invoice Q&A** — Upload any invoice PDF and ask natural language questions
- 🗣️ **Multi-turn Chat** — Conversational assistant for general invoice and finance queries
- 📊 **ERP Integration** — Simulated push to ERP system (plug in your real endpoint)
- 📝 **Audit Logging** — All decisions logged with AI summary to `logs/invoice_results.json`

## Quick Start

### 1. Clone & Install

```bash
git clone <your-repo>
cd invoice-agent-ai
pip install -r requirements.txt
```

### 2. Set Your Groq API Key

```bash
set GROQ_API_KEY=gsk_your-key-here
```

Get your key from: https://console.groq.com/

### 3. Run the Server

```bash
uvicorn app:app --reload
```

Open: http://localhost:8000

##Dashboard UI

The project includes a professional web dashboard built with FastAPI + Jinja2 templates:
- Process Invoice — Drag & drop PDF upload with instant AI decisioning
- Chat with Agent — Multi-turn conversational interface for invoice queries
- Invoice Logs — View processed invoices with AI reasoning and audit trail
- Config Panel — Adjustable approval threshold (₹100,000 default) and file restrictions
- Powered by Groq API — Lightning-fast inference with llama-3.3-70b-versatile


## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`  | `/` | Dashboard UI |
| `POST` | `/process_invoice` | Upload PDF → full agentic pipeline |
| `POST` | `/ask` | Upload PDF + question → AI answer |
| `POST` | `/chat` | Multi-turn invoice chat |
| `GET`  | `/logs` | View all processed invoice logs |
| `GET`  | `/health` | Health check |
| `GET`  | `/docs` | Swagger UI |

## Model Used

**`llama-3.3-70b-versatile`** via Groq — supports native tool/function calling.

## Approval Rules

- ✅ **Auto-approve** — amount ≤ ₹100,000 and no anomalies
- ⚠️ **Flag for review** — amount > ₹100,000 OR suspicious signals detected
- ❌ **Reject** — critical fields missing, fraudulent data, zero/negative amount

## Running Tests

```bash
pytest tests/ -v
```

Tests use mocking — no real API key required.

## Project Structure

```
invoice-agent-ai/
├── app.py                  # FastAPI application
├── src/
│   ├── agent.py            # Groq AI agent (tool-calling)
│   ├── ingestion.py        # PDF text extraction
│   ├── validation.py       # Field validation
│   ├── approval.py         # Rule-based fallback
│   ├── erp_integration.py  # ERP push (simulated)
│   └── logger.py           # Audit logging
├── templates/
│   └── index.html          # Dashboard UI
├── tests/                  # Pytest test suite
├── sample-invoice.pdf      # Sample invoice for testing
├── requirements.txt
└── .env.example
```
