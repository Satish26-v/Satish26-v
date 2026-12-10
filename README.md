# Satish Varma Gadiraju

**Software Engineer at Hughes Network Systems** — I build backend and
applied-AI systems for a device platform serving **50,000+ devices at
99.9% uptime**, owned end to end: design docs and API contracts through
CI/CD to production.

**Java · Python · Go** (all primary, mostly Java and Python) ·
TypeScript / Node.js — PostgreSQL (pgvector) · Kafka · Kubernetes ·
AWS · React

**Contact:** satish2001v@gmail.com ·
[linkedin.com/in/satishvarma26](https://www.linkedin.com/in/satishvarma26)

## What I build

- **Production LLM products, and the evaluations that keep them
  honest.** My RAG evaluation framework — a 200-question set built from
  real support cases — cut hallucinated answers 40% and raised
  grounding 35% against the LLM-only baseline. It still runs as a
  regression gate before any agent update ships.
- **Device-platform services at fleet scale.** APIs, telemetry
  ingestion, and fleet operations for 50,000+ terminals, plus an AI
  test-case generator my team adopted that saves ~40% of test-writing
  time.

> My Hughes Java, Python and Go work is proprietary platform code, so
> it isn't public here. The repos below are runnable public versions of
> the same kinds of systems — including a Java fleet platform built to
> the same 50,000-device scale I work at.

## Projects

- **[device-fleet-platform](https://github.com/Satish26-v/device-fleet-platform)**
  — OTA firmware rollouts for 50,000 intermittently connected
  terminals: in simulation, a telemetry health gate caught a degrading
  build after 100 devices and rolled it back, protecting 49,477.
  Java 21, PostgreSQL and Redis adapters, 53 tests.
  Run it: see the repo README for the two simulation scenarios.
- **[rag-evaluation-framework](https://github.com/Satish26-v/rag-evaluation-framework)**
  — Evaluation harness for a RAG support agent: 200 real support cases,
  grounding and hallucination scoring, and a release gate.
  *Hallucinated answers −40%, grounding +35% vs. the LLM-only baseline.*
  Run it: `python run_eval.py --mode rag`
- **[agentic-retrieval-pipeline](https://github.com/Satish26-v/agentic-retrieval-pipeline)**
  — Production-style RAG agent: 500-document corpus embedded into
  pgvector, a bounded tool-calling loop, and a query API.
  *p95 under 2 seconds across 1,000+ queries.*
  Run it: `python scripts/run_demo.py`
- **[mcp-backend-tools](https://github.com/Satish26-v/mcp-backend-tools)**
  — An MCP server exposing device-platform backend services to LLM
  agents: fleet status, per-device health, telemetry trends, and
  degradation alerts that flag failures before they happen.
  Run it: `python -m mcp_server.client_demo`
- **[ai-test-case-generator](https://github.com/Satish26-v/ai-test-case-generator)**
  — Generates unit and regression tests with an LLM, then validates
  every test against the real codebase — the fix for the generator
  inventing APIs that don't exist. *~40% of test-writing time saved;
  team-adopted.*
