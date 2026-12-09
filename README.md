# Satish Varma Gadiraju

**Software Engineer** — backend and applied-AI systems.
Currently building on the device platform at **Hughes Network Systems** (50,000+ devices, 99.9% uptime): APIs, platform services, and production AI agents — owned end to end, from design docs and API contracts through CI/CD to production.

**Stack:** Go (primary) · Python · TypeScript / Node.js · Java — PostgreSQL (pgvector) · Kafka · Kubernetes · AWS · React

## Projects

- **[rag-evaluation-framework](https://github.com/Satish26-v/rag-evaluation-framework)** — Evaluation harness for a RAG support agent: a 200-question set built from real support cases, grounding/hallucination scoring, and a regression gate that still runs before any agent update ships. *Hallucinated answers −40%, grounding +35% vs. the LLM-only baseline.*
- **[agentic-retrieval-pipeline](https://github.com/Satish26-v/agentic-retrieval-pipeline)** — Production-style RAG agent: 500-document corpus embedded with the OpenAI API into pgvector, a bounded tool-calling loop, and a query API. *p95 under 2 seconds across 1,000+ queries.*
- **[mcp-backend-tools](https://github.com/Satish26-v/mcp-backend-tools)** — An MCP server exposing device-platform backend services to LLM agents: fleet status, per-device health, telemetry trends, and degradation alerts that flag failures before they happen.
- **[ai-test-case-generator](https://github.com/Satish26-v/ai-test-case-generator)** — Generates unit/regression tests with an LLM, then validates every test against the real codebase — the fix for the generator inventing APIs that don't exist. *~40% of test-writing time saved; team-adopted.*

## Elsewhere

- LinkedIn: [linkedin.com/in/satishvarma26](https://www.linkedin.com/in/satishvarma26)
