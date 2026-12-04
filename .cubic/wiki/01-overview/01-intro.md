---
title: "Introduction to Pipecat"
wiki_page_id: "intro"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [src/pipecat/cli/commands/init.py](src/pipecat/cli/commands/init.py)
- [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)

</details>

# Introduction to Pipecat

Pipecat is an open-source Python framework for building real-time voice and multimodal conversational AI agents. It provides the orchestration layer for audio, video, AI services, and transports, allowing you to compose complex behaviors from modular components. You can build single voice assistants or full multi-agent systems where specialists coordinate over a shared bus, locally or across distributed machines.
Sources: [README.md:14-18](README.md#L14-L18), [AGENTS.md:7-9](AGENTS.md#L7-L9)

The framework handles low-latency interactions by integrating speech recognition (STT), text-to-speech (TTS), and Large Language Models (LLMs) into composable pipelines. Pipecat is "multi-agent ready," treating each pipeline as an agent that can participate in handoffs, parallel fan-outs, or sidecar worker configurations.
Sources: [README.md:23-28](README.md#L23-L28), [AGENTS.md:71-73](AGENTS.md#L71-L73)

## Core Architecture

Pipecat uses a frame-based architecture to process data. All information, including audio, text, video, and control signals, flows through the system as **Frame** objects. These frames move through a chain of **FrameProcessors** within a **Pipeline**.
Sources: [AGENTS.md:43-50](AGENTS.md#L43-L50)

### Frame-Based Processing
Data units flow primarily downstream from input to output. Control signals like acknowledgments or errors can flow upstream.
Sources: [AGENTS.md:52-54](AGENTS.md#L52-L54), [src/pipecat/cli/agent_templates/AGENTS.md:144-147](src/pipecat/cli/agent_templates/AGENTS.md#L144-L147)

```mermaid
flowchart TD
    A[Transport Input] --> B[FrameProcessor 1]
    B --> C[FrameProcessor 2]
    C --> D[FrameProcessor N]
    D --> E[Transport Output]
    E -.->|Upstream Error/Ack| A
```

This diagram shows the standard downstream flow of frames through a pipeline and the potential for upstream signaling.
Sources: [AGENTS.md:47-50](AGENTS.md#L47-L50), [src/pipecat/cli/agent_templates/AGENTS.md:144-147](src/pipecat/cli/agent_templates/AGENTS.md#L144-L147)

### Key Framework Components

| Component | Description |
| :--- | :--- |
| **Frame** | The basic unit of data (audio, text, video) or control signals. |
| **FrameProcessor** | A base unit that receives, processes, and pushes frames. |
| **Pipeline** | A sequence that chains multiple FrameProcessors together. |
| **Worker** | The top-level runnable unit (e.g., `PipelineWorker`). |
| **Transport** | Processors used for external I/O (WebRTC, WebSocket, Local). |
| **Bus** | A shared message bus for inter-worker coordination. |
Sources: [AGENTS.md:52-85](AGENTS.md#L52-L85), [src/pipecat/cli/agent_templates/AGENTS.md:139-142](src/pipecat/cli/agent_templates/AGENTS.md#L139-L142)

## Execution Model: Workers and Runners

Pipecat replaces traditional task management with a worker-based model. A **Worker** is the primary runnable unit. The `PipelineWorker` is the most common subclass, wrapping a user-defined pipeline for a single-bot instance.
Sources: [AGENTS.md:65-73](AGENTS.md#L65-L73), [src/pipecat/cli/agent_templates/AGENTS.md:139-142](src/pipecat/cli/agent_templates/AGENTS.md#L139-L142)

The **WorkerRunner** serves as the entry point for executing workers. It manages the `WorkerBus` and handles system signals (SIGINT/SIGTERM) to ensure graceful shutdowns.
Sources: [AGENTS.md:75-81](AGENTS.md#L75-L81), [src/pipecat/cli/agent_templates/AGENTS.md:150-153](src/pipecat/cli/agent_templates/AGENTS.md#L150-L153)

```mermaid
sequenceDiagram
    participant R as WorkerRunner
    participant W as PipelineWorker
    participant P as Pipeline
    participant B as WorkerBus
    
    R->>R: add_workers(W)
    R->>W: run()
    W->>P: send(StartFrame)
    W->>B: subscribe()
    Note over W,P: Pipeline processes frames
    P-->>W: EndFrame
    W-->>R: worker_finished
```

This sequence illustrates how the `WorkerRunner` initializes and executes a `PipelineWorker`.
Sources: [AGENTS.md:68-81](AGENTS.md#L68-L81), [src/pipecat/cli/agent_templates/AGENTS.md:150-153](src/pipecat/cli/agent_templates/AGENTS.md#L150-L153)

## Integration and Services

Pipecat supports over 60 AI provider integrations, categorized by their function. Developers can extend base classes like `AIService`, `LLMService`, and `TTSService` to add new providers.
Sources: [README.md:105-117](README.md#L105-L117), [AGENTS.md:83-85](AGENTS.md#L83-L85), [COMMUNITY_INTEGRATIONS.md:11-13](COMMUNITY_INTEGRATIONS.md#L11-L13)

### Standard Voice Pipeline Modes
Pipecat typically operates in one of two modes:
1.  **Cascade Mode:** Sequentially links STT -> LLM -> TTS.
2.  **Realtime Mode:** Uses speech-to-speech (S2S) services that handle STT and TTS internally.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:155-168](src/pipecat/cli/agent_templates/AGENTS.md#L155-L168)

```mermaid
graph TD
    subgraph Cascade_Mode
    C_IN[Input] --> STT[STT Service]
    STT --> LLM[LLM Service]
    LLM --> TTS[TTS Service]
    TTS --> C_OUT[Output]
    end

    subgraph Realtime_Mode
    R_IN[Input] --> S2S[Realtime S2S Service]
    S2S --> R_OUT[Output]
    end
```

This diagram compares the two primary ways Pipecat orchestrates voice conversation flows.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:155-168](src/pipecat/cli/agent_templates/AGENTS.md#L155-L168)

## Project Initialization and CLI

The `pipecat` CLI (installed via `pipecat-ai[cli]`) provides the `init` command to scaffold new projects. It generates a runnable bot structure including a `bot.py` entry point, environment templates, and optional deployment configurations.
Sources: [README.md:126-130](README.md#L126-L130), [src/pipecat/cli/commands/init.py:27-35](src/pipecat/cli/commands/init.py#L27-L35), [src/pipecat/cli/generators/project.py:126-155](src/pipecat/cli/generators/project.py#L126-L155)

### Scaffolding Process
The CLI configures the project based on user-selected services and transports:
1.  **Transport Selection:** Configures WebRTC (Daily, SmallWebRTC) or Telephony (Twilio, Telnyx).
2.  **Service Mapping:** Maps providers to STT, LLM, and TTS roles.
3.  **Environment Setup:** Generates `.env.example` with required API keys.
4.  **Deployment:** Optionally generates Dockerfiles and `pcc-deploy.toml` for Pipecat Cloud.
Sources: [src/pipecat/cli/generators/project.py:269-325](src/pipecat/cli/generators/project.py#L269-L325), [src/pipecat/cli/agent_templates/AGENTS.md:27-46](src/pipecat/cli/agent_templates/AGENTS.md#L27-L46)

## Summary

Pipecat provides a robust, modular framework for building sophisticated real-time AI agents. By utilizing a frame-based pipeline architecture and a centralized worker execution model, it simplifies the orchestration of multiple AI services and transports. Whether building a simple voice assistant or a complex multi-agent system, Pipecat's extensible design and CLI tools facilitate rapid development and deployment.
Sources: [README.md:14-20](README.md#L14-L20), [AGENTS.md:43-50](AGENTS.md#L43-L50), [src/pipecat/cli/commands/init.py:27-35](src/pipecat/cli/commands/init.py#L27-L35)
