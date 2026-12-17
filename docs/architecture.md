# System Architecture — NEGOTAI

NEGOTAI instantiates the **LLM-Modulo** design pattern, separating qualitative natural language synthesis from deterministic symbolic computation and constraint verification.

![NEGOTAI System Architecture](images/architecture.png)

## 1. Architectural Design Principles

1. **Deterministic Core:** Financial bounds, remaining surpluses, and calendar milestone deadlines are calculated deterministically in Python.
2. **Constrained Generation:** Google Gemini (`gemini-3.1-flash-lite`) is restricted to populating predefined JSON text fields without altering computed numbers or dates.
3. **Fallback to Deterministic Templates:** Generative responses are accepted only after passing strict JSON schema validation; otherwise, deterministic rule-based templates are substituted.
4. **Post-Generation Validation:** An independent validation engine audits the aggregated plan for arithmetic consistency, budget coverage, and chronological ordering.
5. **Grounding Without Invention:** Vendor recommendations are retrieved exclusively from verified local SQLite directory records.

## 2. Multi-Agent Coordination Pipeline

```mermaid
flowchart TD
    U[User Web Browser] --> F[Flask Web Layer: Auth, CSRF, Input Normalization]
    F --> O[Agent Orchestrator]
    O -->|Phase 1: Parallel ThreadPoolExecutor| ST[Strategy Agent]
    O -->|Phase 1: Parallel ThreadPoolExecutor| SC[Schedule Agent]
    ST -->|Phase 2: Unidirectional Strategy Context| B[Budget Agent]
    B --> V[Post-Generation Validation Engine]
    SC --> V
    B --> VM[Vendor Retrieval Manager]
    VM --> DB[(SQLite Database)]
    V --> DB
```

- **Phase 1 (Parallel):** `Strategy Agent` and `Schedule Agent` execute concurrently using a 2-thread `ThreadPoolExecutor`.
- **Phase 2 (Sequential Feedforward):** Strategic context (theme, priorities, planning note) is passed unidirectionally to the `Budget Agent`, preventing circular negotiation deadlocks.
