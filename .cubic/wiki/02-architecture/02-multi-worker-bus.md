---
title: "Multi-Worker & Bus Architecture"
wiki_page_id: "multi-worker-bus"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [examples/multi-worker/README.md](examples/multi-worker/README.md)
- [examples/multi-worker/ui-worker/document-review/bot.py](examples/multi-worker/ui-worker/document-review/bot.py)
- [examples/multi-worker/ui-worker/async-tasks/README.md](examples/multi-worker/ui-worker/async-tasks/README.md)
</details>

# Multi-Worker & Bus Architecture

Multi-Worker & Bus Architecture enables the construction of complex AI systems where multiple specialized agents cooperate. This architecture moves beyond single-pipeline bots by using a shared message bus to coordinate workers that can hand off control, fan out in parallel, or act as sidecars.

Workers in this system exchange typed messages covering frame transport, lifecycle events, and Remote Procedure Call (RPC) "jobs". This coordination occurs either locally within a single process or across distributed machines using network-based bus implementations.
Sources: [AGENTS.md:89-91](AGENTS.md#L89-L91), [examples/multi-worker/README.md:20-22](examples/multi-worker/README.md#L20-L22)

## Core Components

The architecture relies on three primary components: the Worker, the Bus, and the Registry.

### Worker Model
A **Worker** is the top-level runnable unit in the Pipecat framework. It replaces the legacy "pipeline task" concept. Every worker owns its own activation state, end/cancel logic, and bus subscription.
*  **BaseWorker**: The abstract base class providing job RPC and lifecycle management.
*  **PipelineWorker**: A specialized worker that wraps a user-defined frame processing pipeline.
*  **UIWorker**: A worker that bridges the bus to web clients, handling state updates and async job progress.
Sources: [AGENTS.md:52-58](AGENTS.md#L52-L58), [src/pipecat/cli/agent_templates/AGENTS.md:144-147](src/pipecat/cli/agent_templates/AGENTS.md#L144-L147)

### Worker Bus
The **WorkerBus** provides the abstract pub/sub messaging layer. It handles a `BusMessage` hierarchy split into normal-priority data messages and high-priority system messages.
*  **AsyncQueueBus**: Default in-process implementation for local coordination.
*  **RedisBus / PgmqBus**: Network-based implementations for distributed environments.
Sources: [AGENTS.md:93-97](AGENTS.md#L93-L97), [examples/multi-worker/README.md:24-30](examples/multi-worker/README.md#L24-L30)

### Worker Registry
The **WorkerRegistry** tracks the location and status of both local and remote workers. The `WorkerRunner` manages registration, while other components use `watch()` or the `@worker_ready` decorator to monitor availability.
Sources: [AGENTS.md:99-101](AGENTS.md#L99-L101), [src/pipecat/cli/agent_templates/AGENTS.md:202-204](src/pipecat/cli/agent_templates/AGENTS.md#L202-L204)

## Orchestration and Execution

The `WorkerRunner` serves as the high-level entry point for the architecture. It manages the shared bus and registry while handling graceful shutdowns via signal management.

```mermaid
flowchart TD
    Runner[WorkerRunner] --> Bus[WorkerBus]
    Runner --> Registry[WorkerRegistry]
    Runner --> W1[Worker A]
    Runner --> W2[Worker B]
    W1 <--> Bus
    W2 <--> Bus
    Bus <--> Registry
```

The diagram shows the `WorkerRunner` orchestrating multiple workers through a shared bus and registry.
Sources: [AGENTS.md:66-70](AGENTS.md#L66-L70), [examples/multi-worker/README.md:20-22](examples/multi-worker/README.md#L20-L22)

### Multi-Worker Patterns

| Pattern | Description |
| :--- | :--- |
| **Handoff** | Two or more workers swap active control. A single transport routes audio to the currently active child. |
| **Parallel Fan-out** | A worker dispatches a job to multiple peers simultaneously and synthesizes their responses. |
| **Sidecar** | A main pipeline communicates with a long-lived peer worker that maintains its own internal state. |
| **UI Bridge** | A `UIWorker` forwards snapshots, state updates, and job progress to a web client. |
Sources: [examples/multi-worker/README.md:24-30](examples/multi-worker/README.md#L24-L30), [examples/multi-worker/ui-worker/document-review/README.md:10-18](examples/multi-worker/ui-worker/document-review/README.md#L10-L18)

## Jobs and RPC Logic

Cross-worker communication uses "jobs" and "job groups". A worker exposes functionality using the `@job` decorator. Callers initiate requests using `self.job()` for single workers or `self.job_group()` for fan-out operations.

```mermaid
sequenceDiagram
    participant Caller as "Main Worker"
    participant Bus as "Worker Bus"
    participant Peer as "Peer Worker"
    
    Caller->>Bus: JobRequest (payload)
    Bus->>Peer: Dispatch Job
    activate Peer
    Peer-->>Bus: JobUpdate (progress)
    Bus-->>Caller: Forward Progress
    Peer-->>Bus: JobResponse (result)
    deactivate Peer
    Bus-->>Caller: Final Result
```

The sequence diagram illustrates the job RPC flow where progress updates are streamed back to the caller before a final response.
Sources: [AGENTS.md:103-105](AGENTS.md#L103-L105), [examples/multi-worker/ui-worker/async-tasks/README.md:10-16](examples/multi-worker/ui-worker/async-tasks/README.md#L10-L16)

### UI Job Groups
The `UIWorker` provides specific APIs for fanning out work to peer workers while streaming progress directly to a user interface.
*  **start_ui_job_group**: Dispatches parallel work and forwards lifecycle events (`group_started`, `job_update`, `job_completed`) to the client.
*  **cancelUIJobGroup**: Allows the client to terminate in-flight job groups, which the worker translates into `cancel_job_group` calls on the bus.
Sources: [examples/multi-worker/ui-worker/async-tasks/README.md:10-16](examples/multi-worker/ui-worker/async-tasks/README.md#L10-L16), [examples/multi-worker/ui-worker/document-review/bot.py:166-180](examples/multi-worker/ui-worker/document-review/bot.py#L166-L180)

## Implementation Patterns

### Tool and Job Definition
Workers use decorators to register capabilities. In `LLMWorker` subclasses, methods marked `@tool` are automatically collected and registered with the LLM service. In general `BaseWorker` subclasses, the `@job` decorator makes methods accessible over the bus.
Sources: [AGENTS.md:107-109](AGENTS.md#L107-L109), [examples/multi-worker/ui-worker/document-review/bot.py:164-165](examples/multi-worker/ui-worker/document-review/bot.py#L164-L165)

### Deixis and UI Interaction
The `UIWorker` can ground conversation in visual elements. It reads snapshots from the client and allows workers to issue commands like `scroll_to`, `highlight`, and `select_text`.
Sources: [examples/multi-worker/ui-worker/deixis/README.md:10-14](examples/multi-worker/ui-worker/deixis/README.md#L10-L14), [examples/multi-worker/ui-worker/document-review/README.md:10-12](examples/multi-worker/ui-worker/document-review/README.md#L10-L12)

### Summary
Multi-Worker & Bus Architecture provides a scalable framework for agent coordination. By decoupling the execution of specialized tasks into independent workers and providing a robust messaging bus, Pipecat supports complex behaviors such as parallel research, multi-agent debate, and voice-driven UI manipulation.
Sources: [examples/multi-worker/README.md:20-30](examples/multi-worker/README.md#L20-L30), [src/pipecat/cli/agent_templates/AGENTS.md:202-206](src/pipecat/cli/agent_templates/AGENTS.md#L202-L206)
