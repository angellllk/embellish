# ADR-001: Split HTTP Interactions and Render Worker into Separate Processes

**Status:** Proposed  
**Date:** 2026-04-27

## Context

Embellish has two workloads with conflicting characteristics. Handling Discord interactions requires <3 second response times and high concurrency for incoming POST requests. Rendering Markdown components (Mermaid, charts, code) requires headless Chromium with significant per-render latency (200-1500ms) and substantial memory footprint per active render.

If both workloads run in the same process, a Chromium crash, freeze, or memory spike during rendering can block or delay the interactions endpoint, causing Discord to time out unrelated requests. The interaction ACK deadline (3 seconds) is non-negotiable: missing it results in user-visible failures regardless of the actual render outcome.

We need to decide whether to keep these workloads in a single binary or split them into separate processes communicating asynchronously.

## Decision

Embellish runs as two separate processes:

1. **Interactions API**: a stateless HTTP server receiving Discord interactions, validating signatures, parsing commands, enqueueing render jobs and returning ACK responses within Discord's 3-second deadline.

2. **Render Worker**: a background process consuming jobs from a queue, executing Chromium-based rendering, uploading results to object storage and patching Discord messages with the final output.

The two processes communicate asynchronously through a queue mechanism (specific implementation deferred to a future ADR). They share access to the same database and object storage but have independent lifecycles.

## Alternatives Considered

- **Monolith (single binary)** — Both workloads in the same process. Simpler deployment and local dev, but Chromium failures or resource spikes risk affecting the interactions endpoint. Rejected due to failure isolation requirements.

- **Monolith with goroutine pool isolation** — Single binary using bounded goroutine pools, memory limits, and strict timeouts to isolate rendering from interactions. Reduces failure blast radius but does not isolate process-level crashes (Chromium subprocess kills, OOM). Rejected as insufficient.

- **Split with external rendering service** — Interactions API as a Go binary, rendering as a separate Browserless/Playwright service called via HTTP. Adds an additional deployment surface and external dependency. Rejected for MVP; may be reconsidered if self-hosted Chromium becomes operationally heavy.

## Consequences

**Positive:**
- Render Worker can scale horizontally based on queue depth, independent of interactions traffic
- Chromium crashes, memory leaks, or freezes are contained to the worker process; the interactions API remains responsive
- Worker can be redeployed or restarted without dropping incoming Discord requests
- Each process has a focused responsibility, making testing and reasoning simpler

**Negative:**
- Operational complexity increases: two services to deploy, monitor, version, and align
- Local development requires running both processes (likely via docker-compose or a process manager)
- Cross-process flow tracing requires correlation IDs in logs
- The simplicity of Go's single-binary deployment is lost

**Neutral:**
- A queue mechanism must be chosen and implemented (see future ADR)
- Schema for render jobs (input source, status, output URL, error info) needs to be defined
- Health checks and shutdown coordination must be considered in deployment
