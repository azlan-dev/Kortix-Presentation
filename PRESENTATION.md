# BlackCube Labs – Engineering Team Discussion
## Technical Analysis of the Suna / Kortix Platform

**Prepared by:** Muhammad Azlan  
**Date:** February 2026  
**Context:** This document covers my analysis of the project repository as preparation for the engineering team discussion.

---

## 1. System Understanding & Architecture

### What the System Is

**Suna** (branded as Kortix) is an open-source, full-stack AI agent development platform. It allows users to create, configure, deploy, and monitor autonomous AI agents that can perform real-world tasks: browsing the web, executing code, managing files, interacting with external services, and running multi-step workflows.

**BlackCube Labs** has forked and extended this platform by integrating evaluation, benchmarking, and RL-training-analysis tooling — drawing from their background in decentralized reinforcement learning infrastructure.

### High-Level Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Client Layer                      │
│  Web (Next.js 15)  │  Desktop (Electron)  │  Mobile  │
│                    │                      │  (RN)    │
└────────────────────┬─────────────────────────────────┘
                     │  REST + SSE
┌────────────────────▼─────────────────────────────────┐
│               Backend API (FastAPI)                   │
│                                                       │
│  ┌────────────┐  ┌───────────────┐  ┌─────────────┐  │
│  │  Agents    │  │  AgentPress   │  │    Tools    │  │
│  │  (CRUD,    │  │ (Orchestration│  │  (40+ tools │  │
│  │  Runner)   │  │  Engine)      │  │  + MCP)     │  │
│  └─────┬──────┘  └───────┬───────┘  └──────┬──────┘  │
│        │                 │                 │          │
│  ┌─────▼─────────────────▼─────────────────▼──────┐   │
│  │           Sandbox Runtime (Daytona / Docker)    │   │
│  │   Browser · Terminal · Files · Port Forwarding  │   │
│  └─────────────────────────────────────────────────┘   │
└────────────────────┬─────────────────────────────────┘
                     │
┌────────────────────▼─────────────────────────────────┐
│                 Data & Infra Layer                    │
│  Supabase (Postgres)  │  Redis  │  Supabase Storage   │
└──────────────────────────────────────────────────────┘
```

### End-to-End Request Flow

1. **User** sends a message via the web UI or SDK.
2. **Frontend** calls `POST /v1/agents/{id}/run` on the backend.
3. **Backend** authenticates via Supabase JWT, creates an `agent_run` record, and spawns a background async task.
4. **AgentRunner** initialises tools, MCP connections, and system prompt; calls the LLM (via LiteLLM) with streaming enabled.
5. **ThreadManager** manages the conversation loop: receives tool call requests from the LLM, dispatches them to the tool system, appends results back into the message history, and continues until a stop condition.
6. **Tool execution** happens either locally (built-in tools) or inside an isolated Docker sandbox (Daytona SDK) — browser, terminal, files.
7. **Responses stream** back to the client via Server-Sent Events (SSE), buffered through a Redis stream with a 10-minute TTL.
8. **Billing** credits are deducted per LLM token consumed; Langfuse traces each generation for observability.
9. **Evaluation pipeline** (BlackCube-added) can replay agent runs against GAIA or custom benchmarks, scoring results via Braintrust.

### Key Components

| Component | Tech | Purpose |
|-----------|------|---------|
| `backend/api.py` | FastAPI | Entry point, 35+ routers |
| `core/agentpress/` | Python async | LLM loop orchestration, tool dispatch, prompt caching |
| `core/agents/runner/` | Python async | Per-run setup: tools, MCP, prompt, config |
| `core/sandbox/` | Daytona SDK | Isolated Docker environments per user session |
| `core/tools/` | Python | 40+ tools: browser, files, terminal, search, vision |
| `core/mcp_module/` | MCP Protocol | Bridge to 2700+ external services |
| `apps/frontend/` | Next.js 15 | Chat UI, agent builder, monitoring dashboard |
| `backend/evals/` | Braintrust | Evaluation runner, scorers, GAIA integration |
| `sdk/kortix/` | Python/httpx | Programmable client for embedding agents |

---

## 2. Technical Assessment

### Strengths

**Well-structured async backend**  
The backend is consistently async throughout, using `asyncio` with FastAPI and an async Supabase HTTP/2 client. The use of HTTP/2 multiplexing for database connections (100 streams per connection, up to 800 concurrent requests per container) is an intelligent way to avoid the overhead of a traditional connection pool.

**Thoughtful operational design**  
The graceful shutdown sequence in `api.py` is notably careful: it flips a shutdown flag so the Kubernetes readiness probe fails first, gives the load balancer time to drain, then cancels active agent runs and writes their final state to DB before closing connections. This level of care for production operations is a positive signal.

**Extensible tool architecture**  
The tool system (`ToolRegistry`, `Tool` base class, MCP bridge) is cleanly abstracted. Adding a new built-in tool or connecting an external MCP server are both low-friction operations, which matters a lot for a platform like this.

**Good observability foundation**  
Memory watchdog, structured logging with `structlog`, Langfuse tracing per LLM call, CloudWatch worker metrics in production, `/metrics` and `/debug/redis` endpoints — the observability story is solid relative to what many early-stage platforms ship with.

**Evaluation system (BlackCube contribution)**  
The `evals/` module is a meaningful addition. Having GAIA benchmark integration, structured `EvalCase`/`EvalResult` data classes, and Braintrust experiment tracking creates a foundation for rigorous, reproducible agent evaluation — something most agent platforms lack entirely.

**Prompt caching**  
`agentpress/prompt_caching.py` shows awareness of Anthropic's cache-control tokens, which can yield substantial cost savings on long conversations with stable system prompts.

---

### Concerns & Design Tradeoffs

**1. In-process cancellation dictionary is a single point of failure**  
`_cancellation_events` in `core/agents/api.py` is a plain in-memory dict on the FastAPI process. In a multi-worker Gunicorn setup, each worker has its own copy. If the client reconnects to a different worker, it cannot cancel or stream the run from the original worker. This is a known distributed systems problem, but it has real consequences: orphaned runs, stale streams, and confusing UX.

**2. Redis stream as primary streaming transport has limitations**  
SSE responses are buffered into a Redis stream (TTL: 10 min). This works well for reconnection resilience, but it couples streaming reliability tightly to Redis availability. There is no fallback if Redis is degraded — the agent run will silently fail to deliver output to the client. The `api.py` startup logic even notes "Continue without Redis — the application will handle Redis failures gracefully", but it is not obvious how gracefully the streaming path actually degrades.

**3. Sandbox lifecycle coupling**  
Each agent run spins up (or reuses) a Daytona sandbox. The sandbox management code needs careful lifecycle management to avoid: leaked containers, billing anomalies, and resource exhaustion. The orphan cleanup on startup is a helpful safeguard, but there is no clear evidence of proactive sandbox heartbeat or TTL enforcement beyond the `SANDBOX_TIMEOUT` env variable.

**4. No persistent message queue for agent runs**  
Agent runs are triggered in-process as background `asyncio` tasks. If the worker process dies mid-run (OOM, deployment restart), the run is orphaned and the cleanup relies on startup-time reconciliation. A proper task queue (Celery + Redis, or a managed queue like SQS) would give durability, retry semantics, and horizontal scalability without this coupling.

**5. Monolithic router surface area**  
`api.py` includes 35+ routers at application startup. While modular, this means the entire application must start successfully for any endpoint to be available. There is no service isolation — a bad import in `core/composio_integration` would prevent the core chat API from starting.

**6. Frontend environment variable leakage risk**  
`NEXT_PUBLIC_BACKEND_URL` and similar env vars are baked into the frontend bundle at build time. In the Dockerfile, `ARG` values are passed as `ENV`, which means they are visible in the image layers. For a self-hosted platform this is acceptable, but for the SaaS deployment it requires careful CI/CD management.

**7. SDK is minimal**  
The Python SDK (`sdk/kortix/`) is functional but thin — it covers the happy path (create agent, run, stream) but has no retry logic, no error classification, no pagination for list operations, and limited type safety. This limits its usefulness for production integrations.

---

## 3. Improvement Priorities

If I were joining BlackCube Labs, I would prioritise the following in order:

### Priority 1 — Decouple Agent Execution from the Web Worker

**Problem:** Agent runs live inside the same process as the HTTP server. This creates coupling between web request handling and long-running async tasks, making deployment, scaling, and crash recovery harder.

**Proposed solution:** Extract agent execution into a dedicated worker process using an async task queue — `arq` (Redis-backed, Python native) is a good fit here given the existing Redis dependency. The API layer enqueues a job; the worker pool picks it up; Redis streams remain the SSE transport. This decouples web traffic from CPU/IO-heavy agent execution.

**Expected impact:** Cleaner crash isolation, independent horizontal scaling of workers vs. API servers, proper retry semantics for transient LLM failures.

### Priority 2 — Harden the Sandbox Lifecycle

**Problem:** Daytona sandboxes are expensive resources. Current evidence suggests they are created on demand but not proactively monitored or reaped.

**Proposed solution:** Implement a sandbox registry (a Redis hash of `sandbox_id → last_heartbeat + owner`) and a background sweeper that terminates sandboxes that exceed TTL or have no active agent run. Add sandbox provisioning metrics to the `/metrics` endpoint.

**Expected impact:** Prevent runaway cost from leaked containers; enable pre-warming a pool of warm sandboxes to reduce cold-start latency.

### Priority 3 — Build a Proper Evaluation Feedback Loop

**Problem:** The evaluation system exists (`evals/`) but is a batch, developer-run tool. There is no integration between production agent runs and continuous evaluation.

**Proposed solution:** Instrument agent runs to emit structured telemetry (tool call sequences, latency per turn, token cost). Pipe a sampled percentage of production runs through the scorer. Build a dashboard showing score trends over time per agent configuration and model version.

**Expected impact:** This directly extends BlackCube Labs' stated mission — continuous model improvement driven by real production data, not just GAIA benchmark runs.

### Priority 4 — SDK Quality & Reliability

**Problem:** External developers using the SDK encounter silent failures, no retry logic, and limited error messages.

**Proposed solution:** Add exponential-backoff retry for transient HTTP errors, typed exception classes, structured error responses aligned with FastAPI's error models, and pagination helpers. Publish to PyPI properly (currently requires git install).

**Expected impact:** Enables third-party integrations; reduces support burden; signals platform maturity.

### Priority 5 — Frontend Data Fetching Consistency

**Problem:** Mixing raw `fetch` calls, a custom `backendApi` client, and TanStack Query without a consistent pattern leads to inconsistent error handling and cache invalidation across the UI.

**Proposed solution:** Standardise all server state on TanStack Query with a unified error boundary strategy. Generate typed API clients from the FastAPI OpenAPI spec using `openapi-typescript`.

**Expected impact:** Fewer client-side race conditions, better loading/error states, reduced frontend bugs.

---

## 4. Risks & Scalability Considerations

### Risk 1 — Single Redis Instance (High Impact, Medium Probability)

Redis is used for SSE streaming, caching, and (if arq is adopted) task queuing. Currently, there is no mention of Redis Sentinel or Cluster configuration. A Redis failure cascades into: no streaming output, potential agent run loss, billing state inconsistency.

**Mitigation:** Use Upstash Redis (which is already a declared dependency) or AWS ElastiCache with Multi-AZ replication for production. Implement circuit-breaker patterns in streaming code so clients get a clear error rather than a hanging connection.

### Risk 2 — LLM Provider Dependency (High Impact, Low Probability)

LiteLLM abstracts provider selection, which is good. However, the agent's tool-calling logic has meaningful surface area around XML tool parsing (Anthropic-specific) vs. native tool calling. A change in Anthropic's API or a need to switch models for cost reasons could require significant prompt engineering changes.

**Mitigation:** Invest in provider-agnostic integration tests. The eval system is the right place to catch regressions from model or prompt changes before they reach production.

### Risk 3 — Sandbox Resource Exhaustion (Medium Impact, High Probability at Scale)

Each sandbox runs a full Docker container with a browser, file system, and potentially running processes. Without aggressive limits and proactive cleanup, this is the most likely bottleneck at scale.

**Mitigation:** Enforce hard limits on sandbox count per account, per region, and globally. Consider a sandbox pool with pre-warmed containers for common configurations to reduce both latency and resource spikes.

### Risk 4 — Context Window Costs & Truncation (Medium Impact, High Probability)

Long agent runs accumulate large conversation histories. Without aggressive context management, token costs grow quadratically and eventually hit model context limits, causing cryptic failures or cost spikes.

**Mitigation:** The `ContextManager` in agentpress handles this, but it needs a documented and tested strategy: summarisation, sliding window, or selective retention. This should be a first-class feature, not a silent fallback.

### Risk 5 — Authentication Boundary at the Sandbox Level

The sandbox runs as a Docker container with access to the user's file system. MCP tool connections use stored credentials. If sandbox isolation has a flaw (privilege escalation, network misconfiguration), a malicious agent could exfiltrate credentials.

**Mitigation:** Enforce strict network egress rules on sandbox containers (allowlist only required domains). Audit credential storage — credentials should never be written to the sandbox filesystem. Consider running sandboxes in a separate network namespace per user.

### Scalability Path

| Current | Near-term | Scale target |
|---------|-----------|-------------|
| Single backend pod (multi-worker Gunicorn) | Separate API + Worker deployments | Auto-scaling worker pool keyed on queue depth |
| Single Redis instance | Redis with replication | Redis Cluster or Upstash |
| Supabase shared pool | Read replica for analytics queries | Connection pooler (PgBouncer/Supavisor) |
| Daytona on-demand sandboxes | Pre-warmed sandbox pool | Regional sandbox fleet |

---

## 5. Open Questions

Before making any significant architectural or implementation changes, I would seek answers to the following:

**On product direction:**
1. What is the primary user persona today — developers building agents, or non-technical users running pre-built agents? This changes prioritisation significantly (SDK quality vs. UI quality).
2. How central is the BlackCube Labs evaluation infrastructure to the product roadmap vs. the Suna agent platform? Are these converging into one product or being maintained as separate concerns?

**On operational reality:**
3. What is the current production scale? (monthly agent runs, peak concurrent sandboxes, p95 latency for a turn) — I cannot fully assess scalability risks without baseline numbers.
4. Has the team experienced Redis or sandbox resource issues in production? If so, what were the failure modes and how were they resolved?
5. What is the current deployment architecture — how many ECS tasks, what does auto-scaling look like, is there a CDN in front of the frontend?

**On technical constraints:**
6. Is there a specific reason agent execution was kept in-process (vs. a task queue)? Understanding the history here would help me avoid re-litigating solved decisions.
7. What is the contract with Daytona SDK — is it a managed service, self-hosted, or is there a migration plan? Vendor risk here is non-trivial given how central the sandbox is.
8. Are there any compliance or data-residency requirements that would constrain where sandboxes or the database can run?

**On evaluation:**
9. What is the current GAIA benchmark score for the default agent configuration? Is there a target score that drives model or prompt changes?
10. How are evaluation results acted on today — is there a feedback loop from eval scores to prompt or tool changes, or is it purely observational?

---

## Summary

Suna is a well-architected, pragmatic AI agent platform with a solid async foundation, extensible tool system, and thoughtful operational detail. The BlackCube Labs additions — particularly the evaluation infrastructure — are a strategically important differentiator.

The most significant near-term risks are architectural: in-process agent execution limits resilience and scaling, and the sandbox lifecycle needs tighter control as usage grows. Both are solvable with incremental changes that preserve the existing clean abstractions.

The evaluation pipeline is the most exciting opportunity. Connecting production telemetry to the scoring system would create a genuine continuous improvement loop — which is precisely the capability BlackCube Labs is positioned to deliver.

---

*This document was prepared based on analysis of the project repository. All assessments are based on static code analysis and architectural review; I have not run the system end-to-end.*
