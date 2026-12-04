---
title: "Introduction & Quickstart"
wiki_page_id: "intro-quickstart"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [src/pipecat/cli/commands/init.py](src/pipecat/cli/commands/init.py)
- [src/pipecat/cli/scaffold.py](src/pipecat/cli/scaffold.py)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
- [src/pipecat/cli/agent_templates/GETTING_STARTED.md](src/pipecat/cli/agent_templates/GETTING_STARTED.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [AGENTS.md](AGENTS.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [pyproject.toml](pyproject.toml)
</details>

# Introduction & Quickstart

Pipecat is an open-source Python framework for building real-time voice and multimodal AI agents. It provides the orchestration layer for audio, video, AI services, and transports, allowing you to build complex conversational agents that can hand off tasks, coordinate over a shared bus, or run as distributed systems.

The framework is designed for a "voice-first" experience, integrating speech recognition (STT), text-to-speech (TTS), and LLM handling into composable pipelines. You can deploy agents locally for development and move to cloud environments like Pipecat Cloud for production.

Sources: [README.md:12-28](README.md#L12-L28), [AGENTS.md:6-10](AGENTS.md#L6-L10)

## Core Concepts & Architecture

Pipecat operates on a frame-based pipeline architecture. Data units such as audio, text, and video flow through the system as **Frames** within a chain of **FrameProcessors**.

### The Pipeline Model

A bot is typically defined as a `PipelineWorker` that executes a specific sequence of processors. The standard "cascade" voice loop consists of an input transport, STT, an LLM, TTS, and an output transport.

```mermaid
flowchart TD
    subgraph Input_Layer
        TI[Transport Input]
    end

    subgraph Processing_Chain
        STT[Speech-to-Text]
        UCA[User Context Aggregator]
        LLM[Large Language Model]
        TTS[Text-to-Speech]
    end

    subgraph Output_Layer
        TO[Transport Output]
        ACA[Assistant Context Aggregator]
    end

    TI --> STT
    STT --> UCA
    UCA --> LLM
    LLM --> TTS
    TTS --> TO
    TO --> ACA
```

This diagram represents the data flow in a standard cascade voice agent where the assistant aggregator records the final output produced by the transport.

Sources: [AGENTS.md:16-40](AGENTS.md#L16-L40), [src/pipecat/cli/agent_templates/AGENTS.md:204-227](src/pipecat/cli/agent_templates/AGENTS.md#L204-L227)

### Key Components

| Component | Description |
| :--- | :--- |
| **Worker** | The top-level runnable unit. A `PipelineWorker` wraps a user-defined pipeline. |
| **Frame** | The basic unit of data (audio, video, text) or control (start, end, error) signal. |
| **Processor** | Modular units that receive frames, perform work, and push results downstream. |
| **Transport** | The I/O layer for external communication (WebRTC, WebSocket, Local). |
| **Runner** | The entry point that executes workers, manages signals, and owns the bus. |

Sources: [AGENTS.md:38-65](AGENTS.md#L38-L65), [src/pipecat/cli/agent_templates/AGENTS.md:190-203](src/pipecat/cli/agent_templates/AGENTS.md#L190-L203)

## Getting Started

To begin developing with Pipecat, you must install the `uv` tool for dependency management.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Initializing a Project

The Pipecat CLI is the primary tool for project setup. You install it as a global tool using the `cli` extra.

```bash
uv tool install "pipecat-ai[cli]"
pipecat init
```

The `pipecat init` command offers two main paths:
1. **Coding Agent Path**: Drops guide files (`AGENTS.md`, `CLAUDE.md`, `GETTING_STARTED.md`) to help AI coding assistants build the bot.
2. **Scaffold Path**: An interactive wizard that generates a runnable bot structure including `bot.py`, `pyproject.toml`, and `.env.example`.

Sources: [README.md:144-150](README.md#L144-L150), [src/pipecat/cli/commands/init.py:16-30](src/pipecat/cli/commands/init.py#L16-L30), [src/pipecat/cli/agent_templates/AGENTS.md:15-30](src/pipecat/cli/agent_templates/AGENTS.md#L15-L30)

### Quickstart Preset

For the fastest setup, use the canned quickstart. This scaffolds a bot with SmallWebRTC, Daily transport, Deepgram STT, OpenAI LLM, and Cartesia TTS.

```bash
pipecat init quickstart
```

Sources: [src/pipecat/cli/scaffold.py:145-155](src/pipecat/cli/scaffold.py#L145-L155), [src/pipecat/cli/commands/init.py:284-290](src/pipecat/cli/commands/init.py#L284-L290)

## Development Environment Setup

If you prefer to install Pipecat manually or are contributing to the framework, follow these steps:

1. **Clone and Install**:

```bash
   git clone https://github.com/pipecat-ai/pipecat.git
   cd pipecat
   uv sync --group dev --all-extras --no-extra gstreamer --no-extra local
   ```

2. **Environment Variables**:
  Copy the example environment file and add your API keys.

```bash
   cp env.example .env
   ```

3. **Run Tests**:
  Verify your installation by running the test suite.

```bash
   uv run pytest
   ```

Sources: [README.md:162-182](README.md#L162-L182), [CONTRIBUTING.md:12-25](CONTRIBUTING.md#L12-L25)

## Behavioral Evals

Pipecat includes a behavioral eval harness to test voice bots without requiring a live call. Scenarios are defined in YAML and run against a bot started with the `eval` transport.

```mermaid
sequenceDiagram
    participant Harness as "Eval Harness"
    participant Bot as "Running Bot"
    
    Note over Harness, Bot: Bot started with -t eval
    Harness->>Bot: Connect (WebSocket)
    Harness->>Bot: Send Turn (Text or Synthesized Audio)
    Bot->>Harness: Process through Pipeline
    Bot-->>Harness: Response (Text or Audio)
    Harness->>Harness: Validate expectations (LLM Judge)
```

This diagram shows the interaction between the eval harness and a running bot instance during a test scenario.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:88-100](src/pipecat/cli/agent_templates/AGENTS.md#L88-L100), [src/pipecat/cli/agent_templates/AGENTS.md:377-410](src/pipecat/cli/agent_templates/AGENTS.md#L377-L410)

### Running Evals

1. **Start Bot**: `uv run bot.py -t eval`
2. **Run Scenario**: `uv run pipecat eval run scenarios/starter_text.yaml -v`

Sources: [src/pipecat/cli/generators/project.py:465-470](src/pipecat/cli/generators/project.py#L465-L470), [src/pipecat/cli/agent_templates/AGENTS.md:412-420](src/pipecat/cli/agent_templates/AGENTS.md#L412-L420)

## Next Steps

After project initialization, refer to the following resources:
- **`server/bot.py`**: Modify the pipeline logic and system instructions.
- **`README.md`**: Found in the project root for deployment and production instructions.
- **`GETTING_STARTED.md`**: For guidance on using coding assistants like Claude Code with the project.

Sources: [src/pipecat/cli/generators/project.py:440-460](src/pipecat/cli/generators/project.py#L440-L460), [src/pipecat/cli/agent_templates/GETTING_STARTED.md:3-8](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L3-L8)
