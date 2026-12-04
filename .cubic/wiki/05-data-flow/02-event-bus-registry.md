---
title: "Event Bus & Data Distribution"
wiki_page_id: "event-bus-registry"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/bus/network/pgmq.py](src/pipecat/bus/network/pgmq.py)
- [src/pipecat/bus/network/redis.py](src/pipecat/bus/network/redis.py)
- [src/pipecat/bus/local/async_queue.py](src/pipecat/bus/local/async_queue.py)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
</details>

# Event Bus & Data Distribution

Pipecat utilizes a frame-based architecture where data flows through pipelines. For multi-agent systems and complex interactions, Pipecat provides an **Event Bus** (specifically the `WorkerBus`) to coordinate multiple **workers**. This bus serves as a shared communication layer that allows specialists to hand off tasks, fan out in parallel, or run as sidecars across processes and machines.

The system supports both local, in-process communication and distributed networking via external providers like Redis or PGMQ.

Sources: [README.md](README.md), [AGENTS.md:105-109](AGENTS.md#L105-L109)

## Core Architecture

The Event Bus architecture revolves around a pub/sub message pattern. A `WorkerBus` acts as the abstract messaging interface, while specialized implementations handle the physical transport of messages.

### Key Components

| Component | Description |
| :--- | :--- |
| **WorkerBus** | Abstract base class for the pub/sub message bus. |
| **BusMessage** | Typed messages covering frame transport, worker lifecycle, and job RPC. |
| **BusBridgeProcessor** | Bridges a standard pipeline to the bus to exchange frames with other workers. |
| **WorkerRegistry** | Tracks local and remote workers to facilitate discovery. |

Sources: [AGENTS.md:111-118](AGENTS.md#L111-L118)

### Message Flow Diagram

This diagram illustrates how a `WorkerRunner` manages workers and their interaction with the shared bus.

```mermaid
flowchart TD
    WR[WorkerRunner] -->|Manages| REG[WorkerRegistry]
    WR -->|Owns| BUS[WorkerBus]
    BUS -->|Local| AQB[AsyncQueueBus]
    BUS -->|Distributed| NET[Network Bus: Redis/PGMQ]
    W1[Worker 1] <--> BUS
    W2[Worker 2] <--> BUS
    REG -.->|Tracks| W1
    REG -.->|Tracks| W2
```

The `WorkerRunner` acts as the high-level entry point that executes workers and manages the shared bus infrastructure.

Sources: [AGENTS.md:95-99, 111-114](AGENTS.md#L95-L99)

## Bus Implementations

Pipecat provides three primary bus implementations to handle different deployment scenarios.

### Local: AsyncQueueBus
The `AsyncQueueBus` is the default in-process implementation. It uses internal asynchronous queues to route messages between workers running in the same Python process.

Sources: [AGENTS.md:112](AGENTS.md#L112), [src/pipecat/bus/local/async_queue.py](src/pipecat/bus/local/async_queue.py)

### Distributed: RedisBus
The `RedisBus` enables cross-process and cross-machine communication by leveraging Redis. It is suitable for distributed multi-agent systems where workers live on different hosts.

Sources: [AGENTS.md:112](AGENTS.md#L112), [src/pipecat/bus/network/redis.py](src/pipecat/bus/network/redis.py)

### Distributed: PgmqBus
The `PgmqBus` provides a distributed messaging layer using Postgres Message Queue (PGMQ). Like the Redis implementation, it facilitates communication between remote workers.

Sources: [AGENTS.md:112](AGENTS.md#L112), [src/pipecat/bus/network/pgmq.py](src/pipecat/bus/network/pgmq.py)

## Multi-Worker Coordination

Multi-agent coordination is achieved through a shared bus using **Jobs** and **Job Groups**. This allows for complex interactions like parallel specialists or remote proxies.

### Job RPC Mechanism
Workers expose functionality using the `@job` decorator. Callers initiate these functions using `self.job()` for single workers or `self.job_group()` for parallel fan-out.

1.  **Request**: A worker sends a request over the bus.
2.  **Execution**: The target worker receives the message and executes the decorated job handler.
3.  **Result**: `JobStatus` results and streamed updates are sent back over the bus to the caller.

Sources: [AGENTS.md:119-122](AGENTS.md#L119-L122), [src/pipecat/cli/agent_templates/AGENTS.md:280-282](src/pipecat/cli/agent_templates/AGENTS.md#L280-L282)

### Worker Interaction Sequence

```mermaid
sequenceDiagram
    participant W1 as Worker A
    participant BUS as WorkerBus
    participant W2 as Worker B
    W1->>BUS: Job Request (Worker B)
    BUS->>W2: Route Message
    W2->>W2: Execute @job
    W2->>BUS: JobStatus Update
    BUS->>W1: Return Result
```

Messages are categorized into normal-priority data messages and high-priority system messages for lifecycle management.

Sources: [AGENTS.md:114-115, 120-122](AGENTS.md#L114-L115)

## Integration Patterns

### Pipeline Bridging
To connect a standard frame-based pipeline to the bus, Pipecat uses the `BusBridgeProcessor`. This processor acts as an adapter that converts internal `Frame` objects into `BusMessage` objects and vice versa.

### Worker Discovery
The `WorkerRegistry` handles the tracking of both local and remote workers. Developers use the `watch(name, handler)` method or the `@worker_ready` decorator to be notified when a specific named worker becomes available on the bus.

Sources: [AGENTS.md:113-118](AGENTS.md#L113-L118)

## Summary

The Event Bus and Data Distribution system in Pipecat enables the scaling of conversational agents from single pipelines to complex, distributed multi-agent networks. By abstracting the transport layer (Local vs. Network), the framework allows developers to transition from local development to production-scale distributed systems while maintaining the same programming model of Workers, Jobs, and the Shared Bus.

Sources: [README.md](README.md), [AGENTS.md:105-115](AGENTS.md#L105-L115)
