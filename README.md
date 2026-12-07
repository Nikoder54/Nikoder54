# Hi, I'm Nikhil 👋

Software engineer in Pune, working on **AI platform and AI observability**: making
LLM agents visible, measurable and governable in production.

I've spent the last few years building backend microservices and, more recently,
LLM-powered agents and the telemetry pipelines that watch them. This profile is where
I build in public: small, complete projects with tests, CI and honest READMEs.

[LinkedIn](https://www.linkedin.com/in/nikhil-wadkhelkar)

## What I work on

- **LLM agents.** Agents that call LLM APIs (OpenAI, Anthropic Claude) with tool calling,
  and the prompts that drive them.
- **AI agent observability.** OpenTelemetry instrumentation for agent-to-agent and
  agent-to-tool interactions, including a custom OpenTelemetry Collector exporter.
- **Telemetry pipelines.** Kafka + Kubernetes ingestion of agent telemetry for an AI
  governance platform, feeding a graph-based anomaly detector, with React UIs on top.
- **Backend services.** Java / Spring Boot and Python / FastAPI microservices.

## Currently learning (by building)

RAG, embeddings, vector search (pgvector) and LLM evaluation. The projects below are
how I'm learning them, so each README says what works and what doesn't yet.

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | Java, Python |
| Backend | Spring Boot, FastAPI, REST |
| AI / LLM | OpenAI API, Anthropic Claude API, tool calling, prompt design |
| Observability | OpenTelemetry (SDKs, Collector) |
| Data & streaming | PostgreSQL, Kafka |
| Frontend | React |
| Cloud & infra | AWS, Docker, Kubernetes, GitHub Actions |

## Projects

| Project | What it shows | Status |
| --- | --- | --- |
| Traced LLM agent | A tool-calling agent where every LLM call, tool call, token count, latency and cost is an OpenTelemetry span, plus a dashboard | Planned |
| RAG service | Document ingestion, embeddings, pgvector retrieval and answer generation in FastAPI, with an evaluation set | Planned |
| Agent policy checker | Reads agent traces and flags tool calls an agent was not allowed to make | Planned |

Each row gets a link once the repo has working code.
