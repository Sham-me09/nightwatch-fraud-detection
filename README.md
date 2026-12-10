# NIGHT WATCH — Real-Time Banking Fraud Detection Engine

**BYTE CITY — AI Hackathon | RUET CSE Fest 2K27**  
**NIGHT WATCH — Mission 01 · Online Preliminary**  
**Competition date:** 10 December 2026  
**Organizer:** Department of Computer Science and Engineering, RUET

## Overview

Night Watch is an event-driven banking fraud detection and decision engine developed for the BYTE CITY AI Hackathon at RUET CSE Fest 2K27.

The project addresses a central banking security problem: how to evaluate financial events in real time, identify suspicious activity, apply configurable fraud rules, and maintain consistent transaction outcomes when events are delayed, duplicated, missing, or received out of order.

The system is designed around a fictional banking environment, Byte City Bank, where financial events must be processed reliably while protecting legitimate customers and preventing fraudulent transactions.

## Problem Statement

Modern digital banking systems face multiple forms of financial fraud, including:

- Account takeover and unauthorized access.
- Mule-account activity and suspicious money transfers.
- Social engineering and scam-related transactions.
- Card testing and unusual transaction patterns.
- Attacks targeting dormant or inactive accounts.

A fraud detection system must do more than identify suspicious transactions. It must also handle real-world event-processing challenges:

- Events may arrive late, more than once, or out of order.
- Some expected events may never arrive.
- Multiple events may be processed concurrently.
- Financial balances and transaction outcomes must remain consistent.
- Fraud rules may need to be expressed and updated dynamically.

Night Watch was developed to address these challenges through an event-driven architecture and a rule-based decision engine.

## Our Solution

Night Watch receives banking events through an API, validates their structure, processes them through the event-handling and rule-evaluation logic, and produces transaction decisions.

The system supports three primary transaction decisions:

- **APPROVE** — allow the transaction.
- **HOLD** — temporarily hold the transaction for further review.
- **DECLINE** — reject the transaction.

It also supports fraud and legitimate-activity verdict handling, with corresponding financial consequences managed by the engine.

The implementation combines API validation, event processing, fraud-rule evaluation, session state, and transaction handling.

## Key Features

### 1. Event-driven processing

- Accepts banking events through a FastAPI application.
- Processes events using the engine and rule-evaluation modules.
- Handles event envelopes and validates incoming data.
- Includes event-processing and replay-related functionality.

### 2. Fraud rule evaluation

- Evaluates transaction conditions against available event and historical information.
- Supports fraud decision outcomes such as APPROVE, HOLD, and DECLINE.
- Uses rule priorities and severity handling to resolve competing decisions.
- Includes rule-condition evaluation and rule compilation components.

### 3. Transaction and financial handling

- Processes financial events through the engine.
- Supports transaction holds and related outcomes.
- Handles fraud and legitimate verdict scenarios.
- Includes balance, account-session, and transaction-state logic.

### 4. Validation and error handling

- Checks incoming event structure and required fields.
- Validates timestamps and integer-valued fields.
- Rejects malformed JSON and invalid event payloads.
- Provides structured error responses for invalid requests.

### 5. Duplicate and event consistency checks

- Includes duplicate-delivery handling.
- Tests repeated event delivery and sequence-related payload mismatches.
- Includes tests for missing events and unknown event types.

### 6. Automated testing

The project includes automated tests for API behavior, event flows, fraud rules, duplicate handling, error cases, freezes, holds, and missing events.

## System Architecture

```mermaid
flowchart TD
    A[Banking Event / Client] --> B[FastAPI Application]
    B --> C[Event Validation]
    C --> D[Event Engine]
    D --> E[Session and Event State]
    D --> F[Rule Engine]
    F --> G[Fraud Decision]
    G --> H[Transaction Handling]
    H --> I[Financial State and Outcome]
    J[Rule Compiler] --> F
    K[Replay Utility] --> B
```

### Main Components

| File | Responsibility |
|---|---|
| `main.py` | FastAPI application and API endpoints |
| `validation.py` | Incoming event validation and error handling |
| `engine.py` | Event processing, sessions, decisions, and transaction handling |
| `rules.py` | Rule evaluation and historical fact logic |
| `compiler.py` | Rule compilation and condition processing |
| `replay.py` | Event submission and replay/check utility |
| `tests/` | Automated test suite |
| `Night_Watch_Night_0.json` | Provided practice/reference scenario |

## Technology Stack

- **Language:** Python
- **API framework:** FastAPI
- **ASGI server:** Uvicorn
- **HTTP and API testing:** HTTPX
- **Automated testing:** Pytest, pytest-asyncio
- **Version control:** Git and GitHub

## Project Structure

```text
nightwatch/
│
├── .github/
│   └── workflows/
│       └── keep-alive.yml
│
├── tests/
│   ├── conftest.py
│   ├── test_api.py
│   ├── test_api_flow.py
│   ├── test_api_fraud_rules.py
│   ├── test_duplicates.py
│   ├── test_errors.py
│   ├── test_freezes.py
│   ├── test_holds.py
│   └── test_missing_events.py
│
├── compiler.py
├── engine.py
├── main.py
├── replay.py
├── rules.py
├── validation.py
├── requirements.txt
├── requirements-dev.txt
├── Night_Watch_Night_0.json
├── .gitignore
└── README.md
```

## API

### Health Check

**Method:** `GET`  
**Endpoint:** `/health`

Checks whether the application is responding.

Example response:

```json
{
  "status": "ok"
}
```

### Submit a Decision Event

**Method:** `POST`  
**Endpoint:** `/decide`

Submits a banking event for validation and processing.

The application validates the incoming JSON payload before passing a valid event to the event-processing engine.

Refer to the implementation and competition specification for the exact event envelope and supported event types.

## Competition Evaluation

The official competition evaluation is divided into the following dimensions:

| Evaluation dimension | Marks |
|---|---:|
| Facts & features | 18 |
| Rule engine | 14 |
| Concurrency | 12 |
| Out-of-order handling | 12 |
| Consequences (Taka) | 12 |
| Ledger | 10 |
| Idempotency | 9 |
| Validation | 7 |
| Isolation | 6 |
| **Total** | **100** |

The competition also specifies operational requirements, including an 8-second `/decide` timeout, 90-second health readiness, a 1500 ms event-gap timeout, concurrent bursts of approximately 30, and a 48-hour uptime window.

The Taka-saving formula specified in the guidelines is:

```text
Saved = Fraud Taka held or declined
        - 1.5 × Legitimate Taka held or declined
```

These are competition evaluation requirements, not claims that every requirement has already been independently verified in this repository.

## Installation and Setup

### Prerequisites

- Python 3.11 or a compatible Python version.
- Git.
- pip.

### 1. Clone the repository

```bash
git clone https://github.com/Sham-me09/nightwatch-fraud-detection.git
cd nightwatch-fraud-detection
```

### 2. Create a virtual environment

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux/macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements-dev.txt
```

### 4. Run the application

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

The API will be available at:

```text
http://127.0.0.1:8000
```

Health check:

```text
http://127.0.0.1:8000/health
```

## Running Tests

Run the complete automated test suite:

```bash
python -m pytest -v
```

### Current Test Result

**57 tests passed, 0 failed.**

The test suite covers:

- API behavior and event flows.
- Fraud-rule decisions and rule priorities.
- Duplicate event delivery.
- Invalid and missing event data.
- Account freezes and transaction holds.
- Error handling and sequence-related checks.

This result represents the local automated test run. It does not, by itself, establish performance under the competition's full hidden evaluation or 48-hour uptime conditions.

## Practice Data

`Night_Watch_Night_0.json` is included as a provided practice/reference scenario.

It is not represented as the hidden competition evaluation dataset.

## Development and Team Contribution

The project was developed collaboratively for the BYTE CITY AI Hackathon. The work involved designing and implementing the fraud-detection workflow, event-processing logic, rule evaluation, API behavior, transaction handling, validation, and automated testing.

The repository brings these components together as a single application.

## Verification and Limitations

The repository includes a working FastAPI application and an automated test suite with 57 passing tests in the recorded local run.

The following competition-level properties should be evaluated separately before claiming full compliance:

- Sustained 48-hour availability.
- Performance under the specified concurrent workload.
- Exact event-gap and out-of-order behavior under all evaluation scenarios.
- Full ledger and account-isolation correctness under hidden tests.
- Compliance with the competition's timeout and readiness requirements.
- Final competition Taka score.

## Acknowledgment

Developed for **BYTE CITY — AI Hackathon | RUET CSE Fest 2K27**, organized by the Department of Computer Science and Engineering, Rajshahi University of Engineering & Technology (RUET).

**NIGHT WATCH — Mission 01 · Online Preliminary**

---

*This repository documents the project implementation and development work. Competition-specific requirements are distinguished from features and test results verified locally.*