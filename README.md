# NEGOTAI: A Hybrid Multi-Agent Framework for Intelligent Event Planning

> **Research Paper Repository** — Official academic documentation, system architecture, benchmark methodology, and empirical results for the NEGOTAI IEEE research paper.

[![Paper](https://img.shields.io/badge/Paper-IEEE%20Format-blue.svg)](paper/NEGOTAI_IEEE_Paper.pdf)
[![Benchmark](https://img.shields.io/badge/Benchmark-72%20Factorial%20Scenarios-green.svg)](#-12-experimental-dataset-and-methodology)
[![Framework](https://img.shields.io/badge/Pattern-LLM--Modulo-orange.svg)](#-4-proposed-solution)
[![Institution](https://img.shields.io/badge/Saveetha%20Engineering%20College-AIML-purple.svg)](#-21-authors-guide-and-institution)

---

## 📌 1. Project Overview

**NEGOTAI** is a hybrid multi-agent event-planning framework that instantiates the **LLM-Modulo** design pattern to balance creative event conceptualization with strict mathematical and chronological constraint satisfaction.

Planning an event—such as a wedding, corporate conference, birthday party, or college fest—requires harmonizing an artistic vision, attendee capacity, multi-category budgets, preparation milestones, and vendor selection. While Large Language Models (LLMs) generate fluent event narratives, unconstrained generative models suffer from arithmetic hallucinations, chronological errors, fabricated vendor contacts, and catastrophic failures under cloud API congestion.

NEGOTAI separates **deterministic symbolic computation** from **generative language synthesis**: all financial bounds, preference multipliers, surplus/deficit balances, and calendar milestone deadlines are computed deterministically in Python, while Google Gemini (`gemini-3.1-flash-lite`) is used exclusively for stylistic enrichment under strict JSON schema validation and defensive rule-based fallback.

### Core Research Highlights
- Evaluated across a reproducible **72-scenario factorial benchmark** (`4 Event Types × 3 Guest Scales × 3 Budget Conditions × 2 Lead Times`).
- Implements **three specialized agents** (`Strategy`, `Budget`, `Schedule`) in an asymmetric feedforward pipeline.
- Enforces **closed-loop JSON schema validation** with automatic **rule-based fallback** during API timeouts or HTTP 503 outages.
- Includes an independent **6-check post-generation validation engine** and **grounded SQLite vendor retrieval**.
- Achieves **100.0% completion resilience (72/72)**, **100.0% Arithmetic Integrity Rate (AIR)**, and **100.0% Schedule Validity Rate (SVR)** in deterministic mode, compared to **51.39% completion (37/72)** for the unaugmented live Gemini baseline.

---

## 🎯 2. Research Objectives

1. **Deterministic Constraint Enforcement:** Guarantee exact category budget summation and arithmetic balance consistency without relying on LLM arithmetic.
2. **Chronological Milestone Integrity:** Compute valid preparation deadlines using deterministic calendar offsets (`D_target - k_i`).
3. **API Fault Tolerance:** Eliminate unhandled application crashes during cloud API congestion, rate limits, or HTTP 503 outages via rule-based fallback.
4. **Grounded Vendor Retrieval:** Prevent vendor hallucination by querying verified local directory records from a relational database.
5. **Empirical Benchmarking:** Quantify reliability, constraint consistency, deficit detection sensitivity, and latency across varying API availability regimes.

---

## ⚠️ 3. Problem Statement

Unaugmented LLM-based event planners exhibit four critical failure modes in constraint-driven domains:
1. **Arithmetic Hallucination:** Category cost allocations fail to sum to the declared total budget, or remaining balances violate basic subtraction.
2. **Temporal Hallucination:** Preparation milestones are assigned invalid dates, out-of-order sequences, or deadlines after the event date.
3. **Supplier Hallucination:** Language models fabricate vendor names, phone numbers, and ungrounded price quotations.
4. **Cloud Service Fragility:** Runtime API congestion, socket timeouts, and HTTP 503 capacity errors cause unhandled exceptions and complete workflow failures.

---

## 💡 4. Proposed Solution

NEGOTAI adopts the **LLM-Modulo** paradigm, where deterministic Python engines serve as the primary computational core and symbolic verifier, while the LLM acts as a schema-constrained qualitative enhancer.

| Stage | Component | Role |
| :--- | :--- | :--- |
| **1** | **Web Layer (`app.py`)** | Authentication, CSRF protection, input normalization (40 Indian cities) |
| **2** | **Parallel Phase (`Strategy`, `Schedule`)** | Concurrent theme/priority synthesis and date-offset milestone generation |
| **3** | **Feedforward Phase (`Budget`)** | Deterministic cost bounds, preference scaling, and contextualized tips |
| **4** | **Validation & Grounding** | 6-check symbolic auditor (`passed`/`warning`/`failed`) + SQLite vendor query |
| **5** | **Persistence & Provenance** | Stores `plan_json` and per-agent `execution_mode` / `duration_ms` |

---

## 🏗️ 5. System Architecture

![NEGOTAI System Architecture](docs/images/architecture.png)

```mermaid
flowchart TD
    U[User Web Browser] --> F[Flask Web Layer: Login, CSRF, Input Validation]
    F --> O[Agent Orchestrator]
    O -->|Parallel: 2 Threads| ST[Strategy Agent]
    O -->|Parallel: 2 Threads| SC[Schedule Agent]
    ST -->|Unidirectional Strategy Context| B[Budget Agent]
    B --> V[Post-Generation Validation Engine]
    SC --> V
    B --> VM[Vendor Retrieval Manager]
    VM --> DB[(SQLite Database)]
    V --> DB
```

For full architectural details, see [docs/architecture.md](docs/architecture.md).

---

## 🤖 6. Three-Agent Framework – Strategy, Budget and Schedule

| Agent | Deterministic Core (Python) | Gemini Output (Schema-Checked) | Defensive Fallback |
| :--- | :--- | :--- | :--- |
| **Strategy Agent** | Base theme & priorities per event type; scale class (`<=50`, `<=200`, `>200` guests) | Theme, exactly 4 priorities, planning note | Base theme and 4 standard priorities |
| **Budget Agent** | Category costs (`V`, `f`, `D`, `E`), totals, remaining budget, exceeded flag | Exactly 3 suggestions using strategy context | 3 rule-based suggestions |
| **Schedule Agent** | Task list and deadlines (`D_target - k_i`) | Reworded task text only (same count & order) | Original template task text |

---

## 🧠 7. Hybrid AI Methodology

When `GEMINI_API_KEY` is configured, each agent sends a strict JSON-only prompt to `gemini-3.1-flash-lite`. A response is accepted **only** if:
1. It parses cleanly as a valid JSON object without syntax errors.
2. All required schema keys are present with non-empty string values.
3. Array cardinalities match exact specifications (4 priorities, 3 budget suggestions, exact milestone count `m`).

---

## 🔄 8. Agent Orchestration and Workflow

- **Phase 1 (Concurrent Execution):** `Strategy Agent` and `Schedule Agent` run in parallel using Python's `ThreadPoolExecutor(max_workers=2)`.
- **Phase 2 (Feedforward Execution):** Once Strategy completes, its theme, priorities, and planning note are passed unidirectionally to the `Budget Agent`, avoiding circular negotiation deadlocks.

---

## 💰 9. Budget Calculation and Validation

For `n` guests, given calibrated baseline ranges for Venue `[V_min, V_max]`, Food per person `[f_min, f_max]`, Decoration `[D_min, D_max]`, and Entertainment `[E_min, E_max]` scaled by user preference multipliers:

```text
C_min = V_min + n * f_min + D_min + E_min        (1)
C_max = V_max + n * f_max + D_max + E_max        (2)
R_min = B - C_max,    R_max = B - C_min          (3)
```

Where `B` is the user-specified budget and `R` is the remaining surplus/deficit. A budget deficit is flagged when `B < C_min`.

---

## 📅 10. Schedule Generation and Validation

Each event type uses a standardized milestone template with lead-time day offsets `k_i` prior to event date `D`:

```text
t_i = D - k_i                                    (4)
```

- **Birthday:** `30, 21, 14, 7, 2, 1, 0` days
- **Wedding:** `180, 120, 90, 60, 30, 7, 1, 0` days
- **Corporate:** `60, 45, 30, 21, 7, 1, 0` days
- **College Fest:** `90, 60, 45, 30, 14, 7, 1, 0` days

Conditional milestones (e.g., Weather contingency for Outdoor venues, Technical AV rehearsal for High entertainment) are injected deterministically.

---

## 🛡️ 11. Fallback and Reliability Mechanisms

Every agent initializes a deterministic rule-based template first. If `GEMINI_API_KEY` is absent, JSON parsing fails, schema validation fails, or the API raises a timeout/HTTP 503 error, the agent catches the exception, logs `execution_mode = "rule_based"`, and returns the deterministic template without crashing.

The **Post-Generation Validation Engine** independently verifies:
1. Event date format and future validity.
2. Estimate consistency (non-negative, `min <= max`).
3. Budget coverage (`B < C_min` → error; `C_min <= B < C_max` → warning).
4. Remaining budget arithmetic (within `0.01 INR` of Eq. 3).
5. Schedule list validity.
6. Task date validity and chronology.

---

## 📊 12. Experimental Dataset and Methodology

The benchmark is a **72-scenario full-factorial design** (`4 × 3 × 3 × 2 = 72`) anchored to reference date `2027-01-01`:

| Dimension | Levels / Tiers | Specific Parameter Values | Count |
| :--- | :--- | :--- | :---: |
| **Event Type** | 4 categories | Birthday, Wedding, Corporate, College Fest | 4 |
| **Guest Scale** | 3 tiers | Small (15–100), Medium (50–350), Large (120–1,200) | 3 |
| **Budget Condition** | 3 conditions | Below Min (24), Feasible (24), Above Max (24) | 3 |
| **Lead Time** | 2 intervals | Short (5 days; `2027-01-06`) vs. Standard (30 days; `2027-01-31`) | 2 |

---

## ❓ 13. Research Questions and Hypotheses

**Research Question (RQ):**
> *"How effectively does deterministic constraint handling improve the reliability and constraint consistency of LLM-based event planning under varying levels of API availability?"*

- **H1 (Arithmetic Integrity):** Integrating a post-hoc constraint validator achieves `AIR = 100%` compared to standalone LLM generation.
- **H2 (Deficit Detection & Calibration):** A hybrid constraint engine detects budget deficits with measurable sensitivity, where residual misses are bounded by domain-model calibration margins rather than stochastic errors.
- **H3 (Fallback Resilience):** Deterministic rule-based fallback achieves `100%` end-to-end task completion and schema validity under cloud API outages, whereas an unaugmented baseline suffers catastrophic failures proportional to API error rates.

---

## 📈 14. Experimental Results and Performance Tables

> **Note:** All metrics below are **paper-reported** from the NEGOTAI IEEE research paper. The three regimes represent distinct execution conditions and are not a fully matched live comparison.

| Metric / Dimension | Single-LLM Baseline (Live Gemini) | NEGOTAI (Deterministic Mode) | NEGOTAI Live Smoke Test |
| :--- | :--- | :--- | :--- |
| **Scenarios Evaluated** | 72 scenarios | 72 scenarios | 3 scenarios (controlled) |
| **Execution Mode** | Live API (`gemini-3.1-flash-lite`) | Rule-based (0 API calls) | Live API with Fallback |
| **Successful Completions** | 37 / 72 (51.39%) | 72 / 72 (100.0%) | 3 / 3 (100.0%) |
| **Uncaught API Errors (HTTP 503)** | 35 scenarios (48.61%) | 0 scenarios (0.00%) | 0 uncaught (all fell back) |
| **Structured Output Validity (SOVR)** | 51.39% (100% on completed) | 100.0% | 100.0% |
| **Arithmetic Integrity Rate (AIR)** | 51.39% (100% on completed) | 100.0% | 100.0% |
| **Schedule Validity Rate (SVR)\*** | 51.39% (100% on completed) | 100.0% | 100.0% |
| **Text-Data Contradictions (TDCR)** | 0.00% | 0.00% | 0.00% |
| **Budget Deficit Detection (BCDR)** | 9/24 overall (9/12 compl., 75.0%) | 19 / 24 (79.17%) | 2 / 2 deficit cases (100.0%) |
| **Plan Status Distribution** | 34 passed / 0 warn / 38 failed | 33 passed / 36 warn / 3 failed\*\* | 0 passed / 3 warn / 0 failed |
| **Processing Latency (Mean)** | 49,086.5 ms (on 37 completed) | 2.19 ms (local computation) | 188,309.3 ms (timeout delay) |
| **Latency Spread (Min / Med / p95)** | 4,612 / 14,735 / 233,515 ms | 1 / 2 / 3 ms | 183,953 / 184,166 / 196,809 ms |

*\*Evaluator limitation: Standard SVR checks `d_i <= D_target` and does not penalize tasks dated before `D_ref`. \*\*In deterministic mode, 3 plans failed due to declared budget below minimum; 36 plans received warnings due to 5-day short lead times (164 past deadlines, mean 4.5 per plan). All 5 missed deficit cases (`79.17%` BCDR) stemmed from discrete preference multipliers (`0.85` Budget priority, `0.70` Low decor) scaling internal minimums below unweighted benchmark thresholds.*

---

## 🛠️ 15. Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Python 3.11 | Core deterministic logic and orchestration |
| **Web Framework** | Flask 3.0 + Flask-WTF | Routing, CSRF protection, session hardening |
| **Database** | SQLite 3.42 | Persistent storage (`users`, `events`, `agent_runs`, `vendors`) |
| **Generative AI** | Google GenAI SDK (`gemini-3.1-flash-lite`) | Schema-constrained text enrichment |
| **Concurrency** | `ThreadPoolExecutor` | Parallel Strategy and Schedule execution |

---

## 🔄 16. Complete System Workflow

```text
START
  │
  ▼
User Request (Event Type, City, Date, Guests, Budget, Preferences)
  │
  ▼
Flask Web Layer (Auth, CSRF, City Normalization)
  │
  ▼
Agent Orchestrator
  ├──► [Parallel] Strategy Agent (Python Core + Optional Gemini + Fallback)
  └──► [Parallel] Schedule Agent (Date Offsets + Optional Gemini + Fallback)
  │
  ▼
[Sequential] Budget Agent (Cost Bounds, Multipliers, Strategy Context + Fallback)
  │
  ├──► Vendor Retrieval Manager (Verified SQLite Directory)
  └──► Post-Generation Validation Engine (6 Deterministic Checks)
  │
  ▼
Persist Plan & Provenance to SQLite (passed / warning / failed)
  │
  ▼
END
```

---

## ⚠️ 17. Research Limitations

1. **Incomplete Live Comparative Run:** A full 72-scenario live Gemini run of NEGOTAI was not completed due to cloud API congestion (~3.5 hours projected runtime); text quality differences between AI and rule-based modes were not quantitatively scored.
2. **Sequential Timeout Overhead:** Under persistent API outages, sequential client socket timeouts across phases introduced 184–197 s end-to-end latency.
3. **Regional Cost Calibration:** Baseline cost tables are calibrated in INR for Indian metropolitan markets.
4. **Feedforward Coordination:** Agent interaction is unidirectional (Strategy → Budget) without iterative re-planning after validation warnings.
5. **Static Vendor Listings:** Vendor records are retrieved from local SQLite tables without live calendar availability or real-time pricing.

---

## 🚀 18. Future Enhancements

- **Closed-Loop Iterative Repair:** Use validation warnings/errors to trigger targeted re-prompting and constraint adjustment.
- **Dynamic Lead-Time Compression:** Scale milestone day-offsets proportionally when `Delta_t` is shorter than template offsets.
- **Resilient API Middleware:** Add asynchronous task queues (Celery/Redis), 5-second connection timeouts, and circuit breakers.
- **Multi-Turn Bilateral Negotiation:** Enable dynamic trade-off negotiation between Budget and Strategy agents.
- **Human-Subject Usability Studies:** Evaluate hybrid AI plans against professional human event planners (e.g., System Usability Scale).

---

## 📖 19. Research Contributions

1. **Hybrid LLM-Modulo Instantiation** for event resource allocation with deterministic Python computation and defensive fallback.
2. **Asymmetric Concurrent Pipeline** eliminating circular negotiation deadlocks.
3. **Post-Generation Symbolic Validation Engine** guaranteeing arithmetic and chronological consistency.
4. **Reproducible 72-Scenario Factorial Benchmark** with formal metrics (`SOVR`, `AIR`, `SVR`, `TDCR`, `BCDR`).
5. **Empirical Error Characterization** under authentic cloud API congestion.

---

## 📄 20. Publication Information

- **Paper Title:** *NEGOTAI: A Hybrid Multi-Agent Framework for Intelligent Event Planning Under Constraint and API Availability Boundaries*
- **Document Formats:** [PDF](paper/NEGOTAI_IEEE_Paper.pdf) | [DOCX](paper/NEGOTAI_IEEE_Paper.docx)
- **Citation Metadata:** [CITATION.cff](CITATION.cff)

---

## 👥 21. Authors, Guide and Institution

| Role | Name | Department & Institution | Email |
| :--- | :--- | :--- | :--- |
| **Mentor / Guide** | **Dr. Anitha Julian** | Dept. of Computer Science and Engineering, Saveetha Engineering College, Chennai, India | `anithajulian@saveetha.ac.in` |
| **Author** | **Mohanram Gunasekar** | Dept. of Artificial Intelligence and Machine Learning, Saveetha Engineering College, Chennai, India | `212223240095@saveetha.ac.in` |
| **Author** | **Roop Sagar S L** | Dept. of Artificial Intelligence and Machine Learning, Saveetha Engineering College, Chennai, India | `212223040175@saveetha.ac.in` |
| **Author** | **Pagadala Mithun Kalayan** | Dept. of Artificial Intelligence and Machine Learning, Saveetha Engineering College, Chennai, India | `212223040142@saveetha.ac.in` |

---

## ⭐ 22. Acknowledgements and References

We thank the Department of Artificial Intelligence and Machine Learning and the Department of Computer Science and Engineering, **Saveetha Engineering College**, Chennai, India, for their guidance and support.

Key foundational references cited in the paper include:
- Q. Wu et al., *"AutoGen: Enabling next-gen LLM applications via multi-agent conversation,"* COLM, 2024.
- S. Yao et al., *"ReAct: Synergizing reasoning and acting in language models,"* ICLR, 2023.
- J. Xie et al., *"TravelPlanner: A benchmark for real-world planning with language agents,"* ICML, 2024.
- K. Valmeekam et al., *"On the planning abilities of large language models: A critical investigation,"* NeurIPS, 2023.
- S. Kambhampati et al., *"Position: LLMs can't plan, but can help planning in LLM-Modulo frameworks,"* ICML, 2024.
- D. Jobson and Y. Li, *"Investigating the potential of using large language models for scheduling,"* ACM AIware, 2024.
- Z. Ji et al., *"Survey of hallucination in natural language generation,"* ACM Comput. Surv., 2023.
