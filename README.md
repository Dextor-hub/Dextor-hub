# Alok Sakunde

**GenAI Engineer · I ship RAG, agents & data pipelines with evals.**

<!-- Paid client project line goes here once filled in (see NOTES.md):
**Paid client project:** a voice-calling agent for [CLIENT/DOMAIN] that [WHAT IT DOES]. Demo: [DEMO LINK]
-->

I'm in the 2027 batch, looking for GenAI / AI Engineer internships at BFSI and tech GCCs in Pune or Bengaluru.

Most of what I build is for banks, insurers and retailers, and it follows a few habits. Money and policy decisions happen in plain code, not in the prompt. Every answer cites where it came from. Every project ships with an eval set, and the README says what the numbers do and don't prove.

![Oracle OCI AI Foundations](https://img.shields.io/badge/Oracle-OCI%20AI%20Foundations-F80000?logo=oracle&logoColor=white)

## Projects

| Name | Problem | Stack | Metric |
|---|---|---|---|
| [Stockout Radar](https://github.com/Dextor-hub/stockout-radar) | Store managers find out about stockouts after the shelf is already empty | DuckDB (raw, staging, marts), LightGBM, FastAPI, Streamlit, guarded text-to-SQL | daily forecast WAPE 35.2% vs 51.2% for seasonal naive over a 6-week backtest; 25/25 text-to-SQL questions, 45/45 unsafe queries blocked |
| [Fraud Triage Console](https://github.com/Dextor-hub/fraud-triage-console) | Fraud analysts get alerts with a score but no reason, in no useful order | DuckDB features, XGBoost with SHAP reason codes, FastAPI, Streamlit | PR-AUC 0.963 vs 0.253 for a rules baseline; precision@100 of 1.00; 30 ms p50 per scored transaction (PaySim-style synthetic data) |
| [TriageOps](https://github.com/Dextor-hub/triageops) | Service-desk tickets land with the wrong team and wait | FastAPI, Pydantic, scikit-learn, SQLite, GitHub Actions eval gate | 85% routing accuracy on a 60-ticket golden set; the CI gate fails any change that drops it below 80% |
| [LLM Guardrail Gateway](https://github.com/Dextor-hub/llm-guardrail-gateway) | Every team calls LLMs its own way, with no PII control or budget | FastAPI, OpenAI-compatible API, Redis, Prometheus, Grafana | PII recall 75/75 (Aadhaar, PAN, UPI, cards); 30/30 red-team prompts blocked, 9/15 on a holdout set; adds 3.6 ms p50 |
| [askdata-text-to-sql](https://github.com/Dextor-hub/askdata-text-to-sql) | Letting people ask a database questions in English without letting them break it | sqlglot, DuckDB, offline rules translator, optional Claude | Read-only, SELECT only, table allowlist and row cap; shared by Stockout Radar and Fraud Triage |
| [Returns & Refunds Agent](https://github.com/Dextor-hub/returns-refund-agent) | A support bot can be talked into refunds the policy doesn't allow | Claude tool use, FastAPI, SQLite, Streamlit | 25/25 right outcome, 0 unsafe refunds, 10/10 injection attacks blocked even with the model assumed fooled (offline mock agent) |
| [Commerce MCP Server](https://github.com/Dextor-hub/commerce-mcp-server) | Outside shopping agents need a safe, standard way into a store's catalog, orders and cart | MCP Python SDK, Pydantic, SQLite, Uvicorn | 6 typed tools behind API-key scopes and per-key rate limits; 31 tests through a real MCP client |

Where a number comes from an offline or scripted model, the project README says so. Those runs check that the pipeline, rules and guardrails are wired correctly. The Claude-driven runs are the next numbers I'll add.

### Coming next

Code for these is written and evaluated, and goes public over the next few days:

- **Circular Copilot**: answers questions on RBI/SEBI circulars and warns when one has been replaced. Source recall 27/27.
- **Policy Explainer**: says whether an insurance policy covers something, quoting the clause. 28/33 verdicts right, 0 false "covered".
- **Annual Report Analyst**: answers numeric questions from bank annual reports with a safe calculator. 20/20 hand-checked.
- **Loan Pre-Screening Agent**: first-pass credit checks with a human sign-off step. 20/20, 0 approvals without a human.
- **Transaction Dispute Agent**: handles duplicate and failed-UPI disputes. 25/25 cases, 15/15 tool attacks refused.
- **Financial News Research Agent**: sourced briefs on listed Indian companies. Caught 155/155 planted false claims.

## What I work with

Python, Claude API (tool use), MCP, LangGraph, FastAPI, Pydantic, SQLite, DuckDB, LightGBM, XGBoost, Qdrant, BM25 and sentence-transformers retrieval, sqlglot, Prometheus, Streamlit, pytest, Playwright, GitHub Actions.
