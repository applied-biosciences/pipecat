---
title: "Distributed Multi-Agent Pipelines"
wiki_page_id: "multi-agent-distributed"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/bus/network/pgmq.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/bus/network/pgmq.py)
- [src/pipecat/bus/network/redis.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/bus/network/redis.py)
- [examples/multi-worker/README.md](https://github.com/pipecat-ai/pipecat/blob/main/examples/multi-worker/README.md)
- [src/pipecat/workers/proxy/websocket/client.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/workers/proxy/websocket/client.py)
- [AGENTS.md](https://github.com/pipecat-ai/pipecat/blob/main/AGENTS.md)
- [README.md](https://github.com/pipecat-ai/pipecat/blob/main/README.md)
- [examples/multi-worker/ui-worker/document-review/README.md](https://github.com/pipecat-ai/pipecat/blob/main/examples/multi-worker/ui-worker/document-review/README.md)
</details>

# Distributed Multi-Agent Pipelines

Distributed Multi-Agent Pipelines allow Pipecat agents to cooperate across different processes and machines. This architecture enables specialists to hand off tasks, fan out work in parallel, and coordinate via a shared network bus or point-to-point proxies. Each pipeline functions as an independent worker, allowing developers to build complex systems where specialized agents handle specific parts of a conversation or business logic.

Sources: [README.md:10-14](README.md#L10-L14), [examples/multi-worker/README.md:21-25](examples/multi-worker/README.md#L21-L25), [AGENTS.md:73-77](AGENTS.md#L73-L77)

## Architecture Overview

The distributed system relies on the **Worker** model, where a worker is the top-level runnable unit. Multiple workers coordinate using a shared message bus to exchange lifecycle events, frame data, and remote procedure calls (RPC) known as jobs.

### Key Components

| Component | Description |
| :--- | :--- |
| **Worker** | A runnable unit (e.g., `PipelineWorker`, `LLMWorker`, `UIWorker`) that can be local or remote. |
| **WorkerBus** | An abstract message bus facilitating pub/sub communication between workers. |
| **WorkerRegistry** | Tracks local and remote workers, allowing workers to discover each other. |
| **WorkerRunner** | The entry point for executing workers and managing signal-based graceful shutdowns. |
| **Job / Job Group** | Mechanisms for cross-worker RPC (single request or parallel fan-out). |

Sources: [AGENTS.md:73-90](AGENTS.md#L73-L90), [examples/multi-worker/README.md:21-26](examples/multi-worker/README.md#L21-L26)

### Distributed Data Flow

The following diagram illustrates how multiple workers interact across a network bus.

```mermaid
flowchart TD
    subgraph Machine_A[Machine A]
        W1[PipelineWorker] <--> B1[BusBridge]
    end
    subgraph Machine_B[Machine B]
        W2[LLMWorker] <--> B2[BusBridge]
    end
    subgraph Network_Bus[Network Bus]
        DB[Redis / PGMQ]
    end
    B1 <--> DB
    B2 <--> DB
```

The `BusBridgeProcessor` bridges an internal pipeline to the external bus, while the `BusSubscriber` mixin allows the receive-side to process incoming messages.
Sources: [AGENTS.md:92-98](AGENTS.md#L92-L98), [examples/multi-worker/README.md:32-33](examples/multi-worker/README.md#L32-L33)

## Network Bus Implementations

Distributed deployments replace the default in-process `AsyncQueueBus` with network-aware implementations.

### Redis Bus
The `RedisBus` uses Redis as a backend for message distribution. It manages connections to a Redis server and handles asynchronous pub/sub messaging.
Sources: [src/pipecat/bus/network/redis.py](src/pipecat/bus/network/redis.py), [examples/multi-worker/README.md:32-33](examples/multi-worker/README.md#L32-L33)

### PGMQ Bus
The `PgmqBus` uses Postgres Message Queue (PGMQ). This implementation is suitable for infrastructure environments like Supabase where Postgres is already present.
Sources: [src/pipecat/bus/network/pgmq.py](src/pipecat/bus/network/pgmq.py), [examples/multi-worker/README.md:32-33](examples/multi-worker/README.md#L32-L33)

## Job Orchestration and Multi-Worker Patterns

Workers expose handlers using the `@job` decorator and invoke peers using `self.job()` or `self.job_group()`.

### Common Patterns

*  **Handoff**: One worker passes active control of the conversation to another worker.
*  **Parallel Fan-out**: A main worker dispatches jobs to multiple specialized workers (e.g., an analyst and a critic) and synthesizes their results.
*  **Sidecar Workers**: A main pipeline interacts with a long-lived peer worker that maintains its own state (e.g., a hardware controller or sensor).
*  **UI Workers**: A `UIWorker` bridges the bus to a web client, allowing user actions and snapshots to flow between the UI and the agent system.

Sources: [examples/multi-worker/README.md:28-36](examples/multi-worker/README.md#L28-L36), [AGENTS.md:100-103](AGENTS.md#L100-L103), [examples/multi-worker/ui-worker/document-review/README.md:6-14](examples/multi-worker/ui-worker/document-review/README.md#L6-L14)

### Job Execution Sequence

This sequence shows a fan-out pattern where a coordinator worker requests work from multiple peers.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant P1 as Peer_Worker_1
    participant P2 as Peer_Worker_2
    C->>P1: Job Request (ID: 123)
    C->>P2: Job Request (ID: 124)
    activate P1
    activate P2
    P1-->>C: JobStatus (Streaming Updates)
    P2-->>C: JobStatus (Streaming Updates)
    P1-->>C: Final Result
    P2-->>C: Final Result
    deactivate P1
    deactivate P2
    Note over C: Synthesize Results
```

Sources: [AGENTS.md:100-103](AGENTS.md#L100-L103), [examples/multi-worker/README.md:29-30](examples/multi-worker/README.md#L29-L30)

## Point-to-Point Proxies

When a full shared bus is not required, Pipecat provides `WebSocketProxyClient` and `WebSocketProxyServer` for point-to-point connections. This setup allows a local transport to forward messages directly to a remote LLM worker over a WebSocket.

Sources: [src/pipecat/workers/proxy/websocket/client.py](src/pipecat/workers/proxy/websocket/client.py), [examples/multi-worker/README.md:34-35](examples/multi-worker/README.md#L34-L35)

## UI Worker Integration

A `UIWorker` is a specialized component that manages the synchronization between the agent bus and a web client using the Real-Time Voice Interface (RTVI) protocol.

### Document Review Pattern
The `document-review` example demonstrates complex UI worker behavior, including:
*  **Read-side deixis**: Grounding the agent's context in a specific UI element (e.g., a selected paragraph).
*  **Async job-group fan-out**: Spawning multiple reviewers in parallel and streaming their progress back to UI cards.
*  **Custom UI commands**: Emitting specific commands (like `add_note`) to the client based on job results.
*  **Client-emitted events**: Handling events from the UI (like `note_click`) to trigger agent actions.

Sources: [examples/multi-worker/ui-worker/document-review/README.md:6-14](examples/multi-worker/ui-worker/document-review/README.md#L6-L14), [AGENTS.md:83-84](AGENTS.md#L83-L84)

## Summary

Distributed Multi-Agent Pipelines expand Pipecat from single-bot deployments into coordinated multi-process systems. By utilizing network buses (Redis, PGMQ) or WebSocket proxies, agents can scale across machines, share specialized tasks through job RPC, and integrate deeply with interactive UIs via UI-specific workers.
