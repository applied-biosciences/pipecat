---
title: "Workers, Bus & RPC Jobs"
wiki_page_id: "worker-architecture"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [examples/multi-worker/ui-worker/document-review/bot.py](examples/multi-worker/ui-worker/document-review/bot.py)
- [examples/multi-worker/ui-worker/async-tasks/README.md](examples/multi-worker/ui-worker/async-tasks/README.md)
- [examples/multi-worker/README.md](examples/multi-worker/README.md)
</details>

# Workers, Bus & RPC Jobs

Pipecat supports multi-agent systems composed of multiple cooperating **Workers** coordinated by a shared **Bus**. A worker is the top-level runnable unit in a Pipecat application, replacing the deprecated "pipeline task" concept. These workers interact through typed messages for lifecycle management, frame transport, and Remote Procedure Calls (RPC) known as **Jobs**.

Workers can be deployed locally within a single process or distributed across different machines. The system enables complex interaction patterns such as handoffs between specialized agents, parallel fan-outs for synthesis, and sidecar background workers.

Sources: [AGENTS.md](AGENTS.md), [examples/multi-worker/README.md](examples/multi-worker/README.md)

## Worker Architecture

A worker is an abstract base unit that owns its own activation, cancellation, and bus subscription. Specialized workers include the `PipelineWorker`, which wraps a user-defined conversation pipeline, and the `UIWorker`, which bridges the bus to a web client.

### Worker Types and Roles

| Worker Type | Description |
| :--- | :--- |
| **BaseWorker** | The abstract base providing activation, bus subscription, and job RPC. |
| **PipelineWorker** | Wraps a frame-based pipeline. Common for single-bot use cases. |
| **LLMWorker** | Adds automatic tool collection and registration with LLM services. |
| **UIWorker** | Bridges the worker bus to web clients via RTVI, supporting snapshots and job progress. |

Sources: [AGENTS.md](AGENTS.md), [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)

### Execution and Management
The `WorkerRunner` serves as the high-level entry point for executing workers. It manages a shared `WorkerBus` and a `WorkerRegistry`. The runner handles signal management (SIGINT/SIGTERM) to ensure graceful shutdown of all registered workers.

```mermaid
flowchart TD
    Runner[WorkerRunner] --> Bus[WorkerBus]
    Runner --> Registry[WorkerRegistry]
    Runner --> W1[Worker A: LLM]
    Runner --> W2[Worker B: UI]
    Runner --> W3[Worker C: Sidecar]
    W1 -.-> Bus
    W2 -.-> Bus
    W3 -.-> Bus
```

The diagram shows the relationship between the Runner, the shared Bus, and multiple concurrent Workers.

Sources: [AGENTS.md](AGENTS.md), [examples/multi-worker/ui-worker/document-review/bot.py:339-373](examples/multi-worker/ui-worker/document-review/bot.py#L339-L373)

## The Worker Bus

The `WorkerBus` is a pub/sub message bus that facilitates communication between workers. It supports different implementations depending on the deployment environment:
- **AsyncQueueBus**: The default in-process implementation for local multi-worker setups.
- **PgmqBus / RedisBus**: Networked implementations for distributed workers running in separate processes or machines.

### Bus Messages
Messages on the bus are split into two priority tiers:
1. **Normal Priority**: Data messages for frame transport.
2. **High Priority**: System messages for worker lifecycle events and job RPC.

Sources: [AGENTS.md](AGENTS.md), [examples/multi-worker/README.md](examples/multi-worker/README.md)

## Job RPC System

Jobs provide a mechanism for cross-worker Remote Procedure Calls (RPC). A worker exposes specific functions to the bus using the `@job` decorator. Callers invoke these jobs to request data, trigger actions, or stream progress updates.

### Job Patterns

| Pattern | Description |
| :--- | :--- |
| **Single Job** | A caller opens a request to a single named worker and awaits results. |
| **Job Group** | A fan-out request where one worker dispatches work to multiple peers in parallel. |
| **UI Job Group** | Specialized fan-out that automatically forwards progress events to a web client. |

Sources: [AGENTS.md](AGENTS.md), [examples/multi-worker/ui-worker/async-tasks/README.md](examples/multi-worker/ui-worker/async-tasks/README.md)

### Parallel Fan-out Sequence
Parallel fan-out allows a main worker to delegate sub-tasks to specialized peers. For example, a document reviewer might spawn "Clarity" and "Tone" reviewers simultaneously.

```mermaid
sequenceDiagram
    participant Client as Web Client
    participant Main as Main Worker (UI)
    participant Peer1 as Clarity Reviewer
    participant Peer2 as Tone Reviewer
    
    Client->>Main: "Review this paragraph"
    Main->>Main: start_ui_job_group()
    Main->>Peer1: job_request (text)
    Main->>Peer2: job_request (text)
    Peer1-->>Main: job_update (progress)
    Peer2-->>Main: job_update (progress)
    Main-->>Client: RTVI UIJobGroup events
    Peer1-->>Main: job_response (feedback)
    Peer2-->>Main: job_response (feedback)
    Main-->>Client: add_note commands
```

The diagram illustrates the flow of a UI job group dispatching work to peer workers and streaming events back to the client.

Sources: [examples/multi-worker/ui-worker/document-review/bot.py:165-212](examples/multi-worker/ui-worker/document-review/bot.py#L165-L212), [examples/multi-worker/ui-worker/async-tasks/README.md](examples/multi-worker/ui-worker/async-tasks/README.md)

## Implementation Details

### Defining a Job Handler
Workers define handlers using decorators. In a `UIWorker`, the `@ui_event` decorator handles incoming events from the client, while peer workers use `on_job_request` to process incoming RPC calls.

```python
# Example of a UI Event Handler
@ui_event("note_click")
async def on_note_click(self, message) -> None:
    """User clicked a note in the panel; jump to its paragraph."""
    ref = (message.payload or {}).get("ref")
    if ref:
        await self.scroll_to(ref)
        await self.select_text(ref)
```

Sources: [examples/multi-worker/ui-worker/document-review/bot.py:228-236](examples/multi-worker/ui-worker/document-review/bot.py#L228-L236)

### Starting Job Groups
The `start_ui_job_group` API dispatches parallel work and manages the lifecycle events (`group_started`, `job_update`, `job_completed`, `group_completed`). These are forwarded to the client as `RTVIEvent.UIJobGroup` envelopes.

Sources: [examples/multi-worker/ui-worker/async-tasks/README.md](examples/multi-worker/ui-worker/async-tasks/README.md), [examples/multi-worker/ui-worker/document-review/bot.py:192-205](examples/multi-worker/ui-worker/document-review/bot.py#L192-L205)

## Summary

Pipecat's worker and bus architecture provides a scalable foundation for multi-agent systems. By decoupling the runnable units (Workers) from the communication layer (Bus) and providing a structured RPC mechanism (Jobs), the framework supports diverse interaction patterns ranging from simple local handoffs to complex distributed synthesis systems.
