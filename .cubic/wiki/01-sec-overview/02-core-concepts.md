---
title: "Core Concepts & Terminology"
wiki_page_id: "core-concepts"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [README.md](README.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [src/pipecat/cli/commands/init.py](src/pipecat/cli/commands/init.py)
- [examples/flows/README.md](examples/flows/README.md)
</details>

# Core Concepts & Terminology

Pipecat is a framework for building real-time voice and multimodal conversational AI agents. It uses a frame-based architecture to orchestrate audio, video, AI services, and transports. This architecture allows developers to compose complex agent behaviors using modular components called **FrameProcessors** linked in a **Pipeline**.

Sources: [README.md:14-18](README.md#L14-L18), [AGENTS.md:12-14](AGENTS.md#L12-L14)

## Pipeline Architecture

The Pipeline is the fundamental structure in Pipecat. It chains multiple processors together to create a continuous data flow. Data units, known as **Frames**, move through these processors either downstream (from input to output) or upstream (for control signals like errors or acknowledgments).

Sources: [AGENTS.md:19-25](AGENTS.md#L19-L25), [src/pipecat/cli/agent_templates/AGENTS.md:144-149](src/pipecat/cli/agent_templates/AGENTS.md#L144-L149)

### Frame-Based Processing Flow
The diagram below illustrates the standard flow of data through a Pipecat pipeline.

```mermaid
flowchart TD
    A[Transport Input] --> B[STT Service]
    B --> C[User Aggregator]
    C --> D[LLM Service]
    D --> E[TTS Service]
    E --> F[Transport Output]
    F --> G[Assistant Aggregator]
    
    style G fill:#f9f,stroke:#333,stroke-width:2px
```

This diagram shows the canonical "cascade" loop where speech is converted to text, processed by an LLM, and converted back to speech.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:175-184](src/pipecat/cli/agent_templates/AGENTS.md#L175-L184)

### Key Pipeline Components

| Component | Description |
| :--- | :--- |
| **Frame** | The basic unit of data (audio, text, video) or control signals. |
| **FrameProcessor** | A modular unit that receives, processes, and pushes frames. |
| **Pipeline** | A sequence of FrameProcessors chained together. |
| **ParallelPipeline** | A structure that runs multiple pipelines concurrently. |
| **Transport** | A specialized processor for external I/O (e.g., WebRTC, WebSockets). |

Sources: [AGENTS.md:27-41](AGENTS.md#L27-L41), [src/pipecat/cli/agent_templates/AGENTS.md:144-149](src/pipecat/cli/agent_templates/AGENTS.md#L144-L149)

## Workers and Execution

A **Worker** is the top-level runnable unit in Pipecat. It replaces the older concept of a "pipeline task." Workers manage activation, lifecycle events, and communication over a shared bus.

Sources: [AGENTS.md:43-46](AGENTS.md#L43-L46), [src/pipecat/cli/agent_templates/AGENTS.md:136-138](src/pipecat/cli/agent_templates/AGENTS.md#L136-L138)

### Types of Workers

*  **PipelineWorker**: The most common worker type. It wraps a user-defined pipeline and manages its execution.
*  **LLMWorker**: A specialized worker that handles `@tool` collection and registration for Large Language Models.
*  **UIWorker**: Manages interaction with user interfaces, such as web clients.
*  **BaseWorker**: The abstract base class for all worker implementations.

Sources: [AGENTS.md:43-60](AGENTS.md#L43-L60), [src/pipecat/cli/agent_templates/AGENTS.md:136-138](src/pipecat/cli/agent_templates/AGENTS.md#L136-L138)

### The Worker Runner
The **WorkerRunner** serves as the entry point for executing one or more workers. It manages the **WorkerBus** for inter-worker communication and handles system signals (SIGINT/SIGTERM) for graceful shutdowns.

```mermaid
sequenceDiagram
    participant Runner as WorkerRunner
    participant Bus as WorkerBus
    participant Worker as PipelineWorker
    
    Runner->>Bus: Initialize Bus
    Runner->>Worker: add_workers(worker)
    Runner->>Worker: run()
    Worker->>Bus: Subscribe to Topics
    Note over Worker: Processing Frames...
    Runner->>Worker: Signal SIGTERM
    Worker->>Runner: Graceful Shutdown
```

The sequence shows how the Runner coordinates the lifecycle and communication of a worker.
Sources: [AGENTS.md:62-68](AGENTS.md#L62-L68), [src/pipecat/cli/agent_templates/AGENTS.md:164-168](src/pipecat/cli/agent_templates/AGENTS.md#L164-L168)

## Conversational State and Logic

Pipecat provides two primary methods for managing conversation flow: simple context aggregation and structured "Flows."

### Context Aggregation
The framework uses **LLMContext** to accumulate messages. Context aggregators (User and Assistant) work in pairs to keep the conversation history updated. In a standard pipeline, the **Assistant Aggregator** must be placed after the **Transport Output** to ensure it only records what the bot actually spoke.

Sources: [AGENTS.md:104-110](AGENTS.md#L104-L110), [src/pipecat/cli/agent_templates/AGENTS.md:185-188](src/pipecat/cli/agent_templates/AGENTS.md#L185-L188)

### Pipecat Flows
For complex, multi-stage conversations (e.g., intake -> ordering -> payment), Pipecat utilizes the **Flows** framework. Flows represent a state machine where each node contains:
*  A specific system prompt.
*  A set of tools/functions.
*  Defined transitions to other nodes.

Sources: [examples/flows/README.md:1-5](examples/flows/README.md#L1-L5), [src/pipecat/cli/agent_templates/AGENTS.md:231-236](src/pipecat/cli/agent_templates/AGENTS.md#L231-L236)

## Inter-Worker Communication

In multi-agent systems, workers coordinate over a **WorkerBus**. This allows for patterns such as specialist handoffs, parallel processing, and distributed deployments.

*  **Bus**: The pub/sub system for messages. It can be local (`AsyncQueueBus`) or distributed using Redis or PGMQ.
*  **Jobs**: Cross-worker Remote Procedure Calls (RPC). Workers expose handlers using the `@job` decorator.
*  **Registry**: The `WorkerRegistry` tracks active workers across the bus, allowing them to discover and interact with each other.

Sources: [README.md:14-18](README.md#L14-L18), [AGENTS.md:75-87](AGENTS.md#L75-L87)

## Real-Time Interface (RTVI)

The **Real-Time Voice Interface (RTVI)** protocol bridges the gap between client applications and the Pipecat pipeline.
*  **RTVIProcessor**: Handles incoming messages from clients (e.g., audio, text, or function results).
*  **RTVIObserver**: Converts pipeline events (e.g., bot speaking, transcripts, metrics) into outgoing messages for the client.

Sources: [AGENTS.md:96-102](AGENTS.md#L96-L102)

## Summary

Pipecat’s core strength lies in its modular **Frame-Based Pipeline** architecture, which separates the concerns of I/O (**Transports**), AI logic (**Services**), and execution (**Workers**). By combining these with **Context Aggregation** or **Flows**, developers can build low-latency, multimodal agents that function as standalone bots or complex multi-agent systems.

Sources: [README.md:14-30](README.md#L14-L30), [AGENTS.md:12-18](AGENTS.md#L12-L18)
