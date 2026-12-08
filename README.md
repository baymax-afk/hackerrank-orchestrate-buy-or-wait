# Buy or Wait? — Agentic AI Financial Decision Engine

A hybrid AI system that evaluates whether a user can afford a purchase by analysing financial transactions, recurring expenses, payment preferences, messages and document images.

Developed for **HackerRank Orchestrate — September 2026**, the project explores how LLMs can interpret unstructured information while deterministic algorithms retain control over critical financial decisions.

## Project Highlights

| Metric | Result |
|---|---:|
| Financial decision scenarios | 250 |
| Automated tests documented | 71 |
| Supported currencies | 5 |
| Vision extraction agreement | 16/16 |
| Sensitivity analysis configurations | 12 |
| Estimated inference cost per request | $0.0032 |
| API calls during the recorded cached run | 0 |

## Problem Statement

Determining whether someone can afford a purchase requires more than checking their current bank balance. Pending transactions, recurring expenses, confirmed income, payment schedules and personal financial commitments must also be considered.

The system evaluates five possible recommendations:

- Full payment
- Partial payment
- Instalments
- Wait until financially feasible
- Do not proceed

Each payment plan is evaluated against projected cash flow, essential expenses and minimum balance requirements.

## System Architecture

The architecture separates probabilistic LLM-based evidence extraction from deterministic financial reasoning.

```mermaid
flowchart TD
    A[Financial Data] --> D[Financial Ledger]
    B[Messages and Images] --> C[Multimodal AI Agents]
    C --> D
    D --> E[Cash Flow Forecasting]
    E --> F[Payment Plan Generation]
    F --> G[Constraint Checking and Ranking]
    G --> H[Independent Decision Critic]
    H --> I[Grounded Explanation Agent]
    I --> J[Output Validation]
    J --> K[Final Recommendation]
    C --- L[Evidence Cache]
    I --- L
```

## Agent Orchestration

| Component | Responsibility |
|---|---|
| Vision Agent | Extracts financial information from receipts, bills and payroll documents using independently framed readings and arithmetic verification. |
| Message Agent | Extracts structured financial facts from unstructured messages using confidence gating and evidence-span verification. |
| Explanation Agent | Generates human-readable explanations grounded in verified financial calculations. |
| Decision Engine | Forecasts cash flow, generates candidate payment plans and ranks feasible recommendations. |
| Independent Critic | Re-simulates financial decisions and verifies payment constraints before final output. |

The LLM agents never directly control financial calculations or payment recommendations.

## Key Engineering Features

### Reliable Agentic AI

- Bounded multi-agent orchestration
- JSON Schema-constrained LLM outputs
- Evidence grounding and verification
- Prompt injection safeguards
- Deterministic decision validation

### Fault Tolerance and Cost Optimisation

- Content-hash caching with provenance tracking
- API circuit breakers and retry mechanisms
- Request-level fault isolation
- Deterministic fallback mechanisms
- Configurable inference spending threshold
- Token usage and API latency monitoring

### Financial Decision Engine

- Cash-flow forecasting and recurrence detection
- Multi-currency transaction processing
- Decimal-based financial arithmetic
- Constraint-based payment plan optimisation
- Independent decision verification

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python 3.10+ |
| Generative AI | Anthropic Claude API |
| AI Architecture | Multi-Agent Orchestration, Multimodal AI |
| Data Processing | CSV, JSON, JSONL, Decimal |
| Validation | JSON Schema, Rule-Based Validation |
| Testing | Pytest, Regression Testing, Sensitivity Analysis |
| Observability | Structured Logging, Token and Cost Tracking |

## Getting Started

Clone the repository:

```bash
git clone https://github.com/baymax-afk/hackerrank-orchestrate-buy-or-wait.git
cd hackerrank-orchestrate-buy-or-wait
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

### Offline Execution

```bash
python code/main.py --no-llm
```

The complete pipeline can run without API credentials using cached model outputs and deterministic processing.

### Enable Live LLM Agents

```bash
cp .env.example .env
```

Configure `ANTHROPIC_API_KEY` in the `.env` file.

```bash
python code/main.py
```

The generated predictions are saved to `output.csv`.

## Evaluation

Run automated tests:

```bash
python -m pytest tests -q
```

Evaluate against the 25 supplied labelled examples:

```bash
python code/main.py --sample-check --no-llm
```

Inspect an individual decision:

```bash
python code/main.py --explain request_42 --no-llm
```

Perform sensitivity analysis:

```bash
python code/tools/confidence.py
```

### Calibration Results

| Evaluation Metric | Agreement |
|---|---:|
| Affordability status | 88% |
| Payment method | 92% |
| Payment plan | 88% |
| Earliest payment date | 92% |
| Spending changes | 88% |
| Mean relative safe-amount error | 2.51% |

These results were obtained on the 25 supplied calibration examples and do not represent independent hidden-test accuracy.

### Inference Cost Analysis

| Metric | Value |
|---|---:|
| Requests processed | 250 |
| Recorded model calls behind cached outputs | 285 |
| Total tokens | 272,072 |
| Estimated total inference cost | $0.7996 |
| Average cost per request | $0.003198 |

The recorded cached full-dataset run required no additional API calls.

See the [complete usage report](code/evaluation/usage_report.md).

## Repository Structure

```text
.
├── code/
│   ├── agents/          # Multimodal LLM agents
│   ├── evidence/        # Evidence extraction and validation
│   ├── cache/           # Cached model outputs
│   ├── evaluation/      # Cost and confidence reports
│   ├── tools/           # Calibration and evaluation utilities
│   ├── main.py          # Pipeline orchestration
│   ├── decide.py        # Decision engine
│   ├── ledger.py        # Financial ledger
│   ├── recurrence.py    # Recurring transaction detection
│   ├── forecast.py      # Cash-flow forecasting
│   ├── plans.py         # Payment plan optimisation
│   ├── critic.py        # Independent verification
│   └── validate.py      # Output validation
├── dataset/
├── tests/
├── research/
├── output.csv
├── requirements.txt
└── problem_statement.md
```

## Limitations

The system is a hackathon prototype evaluated on the supplied financial dataset. Its predictions depend on the quality of available evidence and forecasting assumptions.

The default 86-day forecast horizon was calibrated against the provided examples. The original 90-day horizon can be restored through `BOW_HORIZON_DAYS=90`.

Offline execution relies on previously cached model outputs and cannot perform fresh vision inference on unseen documents.

The project does not connect to live banking services or execute financial transactions.

## Documentation

- [Detailed Technical Documentation](code/README.md)
- [Original Problem Statement](problem_statement.md)
- [Research and Calibration](research/synthesis.md)
- [Code Review](research/code_review.md)
- [Inference Cost Analysis](code/evaluation/usage_report.md)
