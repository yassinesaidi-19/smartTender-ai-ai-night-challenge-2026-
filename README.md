# SmartTender AI

**Automated Tender–CV Matching Platform** — Parse tender documents, extract candidate profiles from resumes, score alignment, and generate professional cover letters. Built for the Inetum Tunisie AI Night hackathon.

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.54-FF4B4B?logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.120-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-Hackathon-yellow)

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Local Installation](#local-installation)
  - [Docker](#docker)
- [Usage](#usage)
  - [Streamlit Dashboard](#streamlit-dashboard)
  - [CLI Tools](#cli-tools)
  - [REST API](#rest-api)
- [Scoring Algorithm](#scoring-algorithm)
- [Tender Parser](#tender-parser)
- [Resume Parser](#resume-parser)
- [Dashboard Pages](#dashboard-pages)
- [Testing](#testing)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [Authors](#authors)

---

## Overview

SmartTender AI automates the traditionally manual process of evaluating CVs against tender requirements. It provides three ways to interact with the system:

1. **Streamlit Dashboard** — Upload a tender PDF/TXT and multiple CVs, get instant ranked results with AI-generated cover letters.
2. **CLI Tools** — Parse tenders and resumes from the command line.
3. **REST API** — Integrate resume parsing into existing workflows via FastAPI.

Everything runs **100% offline** — no cloud API calls, no LLM dependencies at runtime.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Streamlit Dashboard                    │
│                      (app.py)                            │
├────────────┬──────────────────┬──────────────────────────┤
│            │                  │                          │
│  Tender    │  Resume Parser   │    Matcher Engine        │
│  Parser    │  Framework       │    (matcher_offline.py)  │
│            │                  │                          │
├────────────┼──────────────────┼──────────────────────────┤
│ tender_    │ ResumeParser     │ score_candidate()        │
│ parser_    │ Framework        │ ├─ score_skills (35%)    │
│ offline.py │ ├─ FileParser    │ ├─ score_years (20%)     │
│            │ │  ├─ PDF        │ ├─ score_certs (25%)     │
│            │ │  └─ DOCX       │ └─ score_domain (20%)    │
│            │ └─ Extractors    │                          │
│            │    ├─ Name       │  Mandatory miss penalty  │
│            │    ├─ Email      │  × 0.70 per miss         │
│            │    └─ Skills     │                          │
└────────────┴──────────────────┴──────────────────────────┘
         │                              │
         ▼                              ▼
   requirements.json            ranked_results.json
```

---

## Features

| Feature | Description |
|---|---|
| **Tender Parsing** | Extracts skills, certifications, domains, languages, experience requirements, deadlines, and project titles from PDF/TXT/DOCX tenders |
| **Resume Parsing** | Parses PDF and DOCX resumes into structured candidate profiles (name, email, skills, experience, certifications, domains) |
| **Smart Matching** | Weighted multi-dimensional scoring with fuzzy matching (RapidFuzz) and mandatory requirement penalty |
| **Cover Letter Generation** | Auto-generates professional first-person cover letters from candidate data — no LLM required |
| **Compliance Matrix** | Exportable CSV showing met/missing requirements per candidate |
| **Project Persistence** | Save and reload analysis runs from disk (`runs/` folder) |
| **Interactive Dashboard** | 4-page Streamlit app: Dashboard, Projects, Reports, New Analysis |
| **REST API** | FastAPI endpoint with Swagger UI for resume parsing |
| **Docker Support** | Production-ready Dockerfile and docker-compose |
| **Offline-First** | Zero external API calls at runtime |

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Streamlit 1.54, custom CSS (Inter + JetBrains Mono) |
| **Backend** | Python 3.11+, FastAPI, Uvicorn |
| **NLP / ML** | spaCy (en_core_web_sm), HuggingFace Transformers, PyTorch |
| **PDF Parsing** | PyMuPDF (fitz) |
| **DOCX Parsing** | docx2txt |
| **Fuzzy Matching** | RapidFuzz |
| **Data** | pandas, pydantic |
| **Testing** | pytest, pytest-mock |
| **Containerisation** | Docker, docker-compose |

---

## Project Structure

```
simple_resume_parser/
│
├── app.py                          # Streamlit dashboard (main entry)
├── tender_parser_offline.py        # Tender document parser
├── matcher_offline.py              # Candidate–tender scoring engine
├── parse_resume_cli.py             # CLI resume parser
├── run_server_local.py             # Local FastAPI dev server
│
├── api/
│   └── server.py                   # FastAPI REST API
│
├── src/
│   ├── config.py                   # Global configuration
│   ├── models.py                   # Data models (ResumeData, DocumentChunk)
│   ├── exceptions.py               # Custom exceptions
│   ├── logging.py                  # Logging setup
│   ├── conftest_helpers.py         # Shared test helpers
│   │
│   ├── parse_classes/
│   │   ├── resume_parser_framework.py   # Main parsing orchestrator
│   │   ├── field_extractor/             # Name, email, skills extractors
│   │   ├── file_parser/                 # PDF and DOCX file parsers
│   │   └── resume_extractor/            # Extraction coordinator
│   │
│   └── test_helpers/               # Mock data generators
│
├── tests/                          # pytest test suite
│   ├── conftest.py
│   ├── test_parse_classes/
│   └── test_helpers/
│
├── test_documents/                 # Sample test files
│   ├── test_pdfs/
│   ├── test_docx/
│   └── test_txt/
│
├── .streamlit/
│   └── config.toml                 # Streamlit theme config
│
├── Dockerfile                      # Production container
├── docker-compose.yml              # Container orchestration
├── entrypoint.sh                   # Docker entrypoint
├── requirements.txt                # Python dependencies
├── pytest.ini                      # Test configuration
└── README.md                       # This file
```

---

## Getting Started

### Prerequisites

- **Python 3.11+** (tested with 3.11 and 3.14)
- **pip** (or Poetry)
- **Git**

### Local Installation

```bash
# Clone the repository
git clone <repository-url>
cd simple_resume_parser

# Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate      # Linux/macOS
.venv\Scripts\activate         # Windows

# Install dependencies
pip install -r requirements.txt

# Download spaCy model (included in requirements.txt, but just in case)
python -m spacy download en_core_web_sm
```

### Docker

```bash
# Build and start
docker-compose up --build

# The FastAPI server will be available at http://localhost:8000
# Swagger UI at http://localhost:8000/docs
```

---

## Usage

### Streamlit Dashboard

```bash
cd simple_resume_parser
python -m streamlit run app.py --server.port 8501
```

Open **http://localhost:8501** in your browser.

**Workflow:**

1. Navigate to **"New Analysis"** page
2. Upload a tender document (PDF or TXT)
3. Upload one or more CVs (PDF or DOCX)
4. Click **"Run Analysis"**
5. View ranked candidates on the **Dashboard** page
6. Explore the **Compliance Matrix** and **Cover Letter** tabs
7. Download results as CSV or TXT

### CLI Tools

**Parse a resume:**

```bash
python parse_resume_cli.py path/to/resume.pdf
python parse_resume_cli.py path/to/resume.pdf --json-out candidate.json
```

**Parse a tender:**

```bash
python tender_parser_offline.py path/to/tender.pdf
python tender_parser_offline.py path/to/tender.pdf -o requirements.json
```

**Score candidates against a tender:**

```bash
python matcher_offline.py -r requirements.json -c candidates.json -o ranked_results.json
```

### REST API

```bash
# Start the API server
python run_server_local.py
# Server runs at http://0.0.0.0:8001
```

**Parse a resume via API:**

```bash
curl -X POST http://localhost:8001/parse_resume \
  -F "file=@resume.pdf"
```

**Response:**

```json
{
  "name": "Ahmed Ben Ali",
  "skills": ["Python", "Docker", "AWS"],
  "years_experience": 5.0,
  "certifications": ["AWS Solutions Architect"],
  "domain_experience": ["Banking", "Telecom"]
}
```

Swagger UI available at **http://localhost:8001/docs**.

---

## Scoring Algorithm

The matcher uses a **weighted multi-dimensional scoring** model:

| Dimension | Weight | Description |
|---|---|---|
| **Skills** | 35% | Fuzzy-matched against tender skill requirements |
| **Experience (Years)** | 20% | Partial credit for approaching required experience |
| **Certifications** | 25% | Exact and fuzzy match against required certs |
| **Domain Experience** | 20% | Industry domain alignment |

**Mandatory Requirement Penalty:** Each unmet mandatory requirement applies a **×0.70 multiplier** to the final score.

**Fuzzy Matching:** Powered by RapidFuzz with a default threshold of 78% (token sort ratio), plus exact and substring fallbacks.

**Output per candidate:**
- `overall_score` (0–100)
- `matched_requirements` (list)
- `missing_requirements` (list)
- `score_breakdown` (per-dimension)
- `explanation` (human-readable summary)

---

## Tender Parser

`tender_parser_offline.py` extracts structured requirements from raw tender documents.

**Supported formats:** PDF, DOCX, TXT, Markdown

**Extracted fields:**

| Field | Method |
|---|---|
| Project title | First heading / uppercase line extraction |
| Deadline | Date pattern matching (multiple formats) |
| Skills | Regex against 90+ known skills dictionary |
| Certifications | Regex against 40+ known certifications |
| Domains | Keyword matching (Banking, Healthcare, etc.) |
| Languages | Natural language detection (English, French, Arabic, etc.) |
| Experience | "X years of Y" pattern extraction (EN + FR) |
| Priority | Context-based must/nice classification |

Each requirement is classified as **mandatory** or **optional** based on surrounding context words ("required", "must" vs. "preferred", "optional").

---

## Resume Parser

`ResumeParserFramework` orchestrates the full pipeline:

```
File Upload → FileParser → DocumentChunks → FieldExtractors → ResumeData
```

**File Parsers:**
- `PDFParser` — PyMuPDF-based text extraction
- `WordDocumentParser` — docx2txt-based extraction

**Field Extractors:**
- `NameExtractor` — NLP-based name detection
- `EmailExtractor` — Regex email extraction
- `SkillsExtractor` — ML + dictionary-based skill identification

**Output model (`ResumeData`):**
- `name`, `email`, `skills`, `years_experience`, `certifications`, `domain_experience`
- Converts to `CandidateProfile` dict via `to_candidate_profile()`

---

## Dashboard Pages

### 1. Dashboard (Home)
- **Stats row:** Candidates count, requirements count, average score, top score
- **Top 3 cards:** Gold/silver/bronze podium with score bars
- **Deep dive:** Select any candidate to view AI assessment, matched/gaps tags, score breakdown
- **Deliverables:** Compliance Matrix (CSV export) + Cover Letter (TXT download)
- **Full ranking table** for 4+ candidates

### 2. Projects
- Lists all analysis runs (current session + saved runs from disk)
- Filter by status (Completed, In Review, Archived) and search by name
- Per-project stats: date, CV count, top score, status

### 3. Reports
- Score distribution bar chart
- Most common skill gaps
- Score breakdown by dimension (Skills, Exp, Certs, Domain)
- Skill coverage across all candidates
- Full candidate summary table

### 4. New Analysis
- Upload tender document (PDF/TXT)
- Upload CVs (PDF/DOCX, multiple files)
- Configure minimum score threshold
- Run analysis with progress tracking
- Results auto-save to `runs/` for persistence

---

## Testing

```bash
# Run the full test suite
pytest

# Run with verbose output
pytest -v

# Run a specific test file
pytest tests/test_parse_classes/field_extractors/test_skills_extractor.py

# Run tests matching a pattern
pytest -k "test_email"
```

**Test configuration** (from `pytest.ini`):
- Test path: `tests/`
- Python path: `.` (project root)
- Options: `-v --tb=short`
- Suppresses `DeprecationWarning`

---

## Configuration

### Streamlit Theme (`.streamlit/config.toml`)

```toml
[theme]
base = "light"
primaryColor = "#4f46e5"
backgroundColor = "#f7f8fc"
secondaryBackgroundColor = "#f0f1f5"
textColor = "#111827"
font = "sans serif"

[server]
headless = true
```

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `API_AUTO_START` | `true` | Auto-start FastAPI in Docker |
| `OMP_NUM_THREADS` | `1` | OpenMP thread limit |
| `MKL_NUM_THREADS` | `1` | MKL thread limit |
| `HF_HOME` | `/app/cache` | HuggingFace model cache (Docker) |

### Key Dependencies

| Package | Version | Purpose |
|---|---|---|
| `streamlit` | 1.54+ | Dashboard UI |
| `fastapi` | 0.120 | REST API |
| `uvicorn` | 0.38 | ASGI server |
| `spacy` | 3.6.1 | NLP (named entity recognition) |
| `transformers` | 4.57.1 | ML models |
| `torch` | 2.2.2 | Deep learning backend |
| `PyMuPDF` | 1.26.5 | PDF text extraction |
| `RapidFuzz` | 3.14.1 | Fuzzy string matching |
| `pydantic` | 2.12.3 | Data validation |
| `pandas` | — | Data manipulation |

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit changes (`git commit -m "Add my feature"`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

Please ensure all tests pass before submitting:

```bash
pytest -v
```

---

## Authors

**SmartTender AI** — Built for the **Inetum Tunisie AI Night Hackathon**

---

> *SmartTender AI — Matching talent to tenders, intelligently.*
