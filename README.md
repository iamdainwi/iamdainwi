# Dainwi Kumar — Backend & AI Engineer

I build backend systems and AI-powered developer tools with **Python** and **TypeScript**: REST APIs, secure approval workflows, transactional data, and retrieval-augmented generation (RAG) that is measured, not guessed.

Final-year B.Tech Computer Science student at Galgotias University, graduating in 2027. Looking for **backend or AI engineering roles**.

[Portfolio](https://dainwi.vercel.app) · [Resume](https://dainwi.vercel.app/dainwi.pdf) · [LinkedIn](https://linkedin.com/in/dainwi-choudhary) · [Email](mailto:iamdainwichoudhary@gmail.com)

---

## What I work on

- **Backend engineering:** API design, authentication and role-based access control, database transactions, concurrency-safe updates, caching and rate limiting.
- **AI engineering:** RAG pipelines, syntax-aware code indexing, vector search, and evaluating retrieval quality with proper metrics and significance tests.
- **Reliability:** automated tests, CI, Docker, and load testing before claiming performance.

---

## Featured projects

### [CodeMind](https://github.com/iamdainwi/codemind) — RAG for code question answering
`Python` `FastAPI` `Tree-sitter` `ChromaDB` `Ollama` `MongoDB` `Docker`

Ask questions about a codebase and get streamed answers grounded in the relevant source code.

- Syntax-aware chunking with Tree-sitter keeps functions and classes intact: **0 of 108** definitions split, against **26.9%** with fixed-size chunks.
- Evaluated on a 15-query benchmark: **Precision@10 rose from 0.13 to 0.21** (p = 0.018) over a fixed-size baseline. The gain came mainly from a small synthetic repository; on the real codebase the two approaches performed similarly. Details are in the repository.
- Research paper based on this work submitted to ICACCP 2027 (under review).

### [OpsFlow](https://github.com/iamdainwi/opsflow) — service-request and approval platform
`TypeScript` `NestJS` `Next.js` `MySQL` `Drizzle ORM` `Redis` `Docker`

Employees raise requests, managers approve them, and every change leaves an auditable trail.

- JWT authentication with role-based access control and request-level authorization; nobody can approve their own request.
- Concurrency-safe ticket state machine: conflicting updates are rejected instead of silently overwriting each other.
- Each ticket change and its audit record are committed in the same database transaction.
- Redis caching and sliding-window rate limiting; a local load test with 10,001 tickets measured **p99 latency below 50 ms** (developer-machine benchmark).

---

## Skills

| Area | Tools |
| :--- | :--- |
| Languages | Python, TypeScript, SQL |
| Backend | FastAPI, NestJS, REST APIs, JWT, role-based access control |
| Databases | MySQL, PostgreSQL, MongoDB, Redis |
| AI engineering | RAG, ChromaDB, Ollama, Tree-sitter, retrieval evaluation |
| Tools & testing | Docker, Git, GitHub Actions, pytest, Vitest |
| Frontend | React, Next.js |

---

## Currently

- Building an agentic AI system that audits approval records against written policies, with deterministic checks, cited findings and a labelled evaluation set.
- Learning AI agent architectures with LangGraph.

---

## Contact

The fastest way to reach me is [email](mailto:iamdainwichoudhary@gmail.com) or [LinkedIn](https://linkedin.com/in/dainwi-choudhary).
