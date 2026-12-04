---
title: "Quickstart & Setup"
wiki_page_id: "quickstart"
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
- [pyproject.toml](pyproject.toml)
</details>

# Quickstart & Setup

Pipecat provides an automated environment for building real-time voice and multimodal AI agents. The setup process focuses on rapid prototyping through a command-line interface (CLI) that scaffolds project structures, configures AI services, and prepares the environment for both human developers and AI coding agents.

The core of the setup experience is the `pipecat init` command, which serves as the primary entry point for new projects. It allows you to either scaffold a runnable bot immediately or set up a collaborative environment for coding assistants like Claude Code or Codex.
Sources: [README.md:1-20](README.md#L1-L20), [src/pipecat/cli/commands/init.py:7-25](src/pipecat/cli/commands/init.py#L7-L25)

## Installation Prerequisites

Pipecat requires Python 3.11 or higher, with 3.12+ recommended for optimal performance. The framework relies on the `uv` package manager for dependency resolution and environment management.
Sources: [README.md:143-145](README.md#L143-L145), [pyproject.toml:13](pyproject.toml#L13)

### Core Framework and CLI

1.  **Install uv**: Use the official installer to get the package manager.

```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

2.  **Install Pipecat CLI**: The CLI is an optional extra that provides project scaffolding and evaluation tools.

```bash
    uv tool install "pipecat-ai[cli]"
    ```

Sources: [README.md:104-110](README.md#L104-L110), [pyproject.toml:127-133](pyproject.toml#L127-L133)

## Project Initialization

The `pipecat init` command initializes a project directory and provides different build paths depending on your requirements.

```mermaid
flowchart TD
    Start[pipecat init] --> CheckInteractive{Interactive?}
    CheckInteractive -- Yes --> Method[Select Build Method]
    Method --> Agent[AI Agent Path]
    Method --> Scaffold[Scaffold Now]
    CheckInteractive -- No --> NonInt[Non-Interactive Scaffold]
    Agent --> WriteDocs[Write AGENTS.md & GETTING_STARTED.md]
    Scaffold --> WriteBot[Generate bot.py & server/]
    NonInt --> WriteBot
```

This diagram shows the decision logic for the `pipecat init` command, routing between interactive wizardry and automated scaffolding.
Sources: [src/pipecat/cli/commands/init.py:250-300](src/pipecat/cli/commands/init.py#L250-L300), [src/pipecat/cli/scaffold.py:44-55](src/pipecat/cli/scaffold.py#L44-L55)

### Build Method Options

| Method | Description | Primary Use Case |
| :--- | :--- | :--- |
| **Quickstart** | Canned preset with SmallWebRTC, Daily, Deepgram, and OpenAI. | Fastest path to a running bot. |
| **AI Agent Path** | Drops `AGENTS.md` and `CLAUDE.md` for coding assistants. | Building complex logic via AI assistants. |
| **Manual Scaffold** | Interactively select STT, LLM, TTS, and Transports. | Customizing specific provider stacks. |
Sources: [src/pipecat/cli/scaffold.py:155-185](src/pipecat/cli/scaffold.py#L155-L185), [src/pipecat/cli/commands/init.py:270-285](src/pipecat/cli/commands/init.py#L270-L285)

## Scaffolding a Runnable Bot

When you choose to scaffold a bot, Pipecat generates a `server/` directory containing a complete, runnable application.

### Generated Project Structure
- **server/bot.py**: The entry point containing the pipeline logic and service initialization.
- **server/pyproject.toml**: Dependency definitions including required Pipecat extras.
- **server/.env.example**: Template for API keys and service configurations.
- **server/evals/**: Starter behavioral evaluation scenarios (if `--eval` is enabled).
- **client/**: A React or Vanilla JS frontend (optional).
Sources: [src/pipecat/cli/generators/project.py:133-175](src/pipecat/cli/generators/project.py#L133-L175), [src/pipecat/cli/agent_templates/AGENTS.md:46-55](src/pipecat/cli/agent_templates/AGENTS.md#L46-L55)

### Non-Interactive Scaffolding
For automation and AI agents, you must pass flags to skip the interactive wizard.

```bash
pipecat init . \
  --transport daily \
  --mode cascade \
  --stt deepgram_stt \
  --llm openai_llm \
  --tts cartesia_tts \
  --eval
```

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:27-40](src/pipecat/cli/agent_templates/AGENTS.md#L27-L40), [src/pipecat/cli/commands/init.py:317-340](src/pipecat/cli/commands/init.py#L317-L340)

## Service Configuration

Pipecat uses a pluggable architecture where services are enabled via Python extras. The CLI automatically resolves these extras based on your scaffold choices.

### Common Transport and Service Flags

| Flag | Category | Example Values |
| :--- | :--- | :--- |
| `--transport` | Connectivity | `daily`, `smallwebrtc`, `twilio`, `livekit` |
| `--stt` | Speech-to-Text | `deepgram_stt`, `assemblyai_stt`, `azure_stt` |
| `--llm` | Language Model | `openai_llm`, `anthropic_llm`, `gemini_llm` |
| `--tts` | Text-to-Speech | `cartesia_tts`, `elevenlabs_tts`, `azure_tts` |
Sources: [src/pipecat/cli/scaffold.py:25-36](src/pipecat/cli/scaffold.py#L25-L36), [src/pipecat/cli/generators/project.py:377-400](src/pipecat/cli/generators/project.py#L377-L400)

## Verification and Behavioral Evals

Pipecat uses a behavioral evaluation harness to test bots without requiring live voice calls. This is enabled via the `--eval` flag during setup.

```mermaid
sequenceDiagram
    participant Harness as Eval Harness
    participant Bot as Bot (bot.py -t eval)
    Harness->>Bot: Connect (WebSocket)
    Harness->>Bot: Send User Turn (Text/Audio)
    Bot->>Bot: Process Pipeline
    Bot-->>Harness: Response Frame
    Harness->>Harness: Assert Expectation
```

The evaluation flow allows for automated testing of conversation logic by simulating user turns and verifying bot responses.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:158-180](src/pipecat/cli/agent_templates/AGENTS.md#L158-L180), [src/pipecat/cli/generators/project.py:438-450](src/pipecat/cli/generators/project.py#L438-L450)

### Running Evals
1.  **Start the bot** in eval mode:

```bash
    uv run bot.py -t eval
    ```

2.  **Run scenarios** from another terminal:

```bash
    uv run pipecat eval run evals/starter_text.yaml -v
    ```

Sources: [src/pipecat/cli/generators/project.py:530-538](src/pipecat/cli/generators/project.py#L530-L538), [src/pipecat/cli/agent_templates/AGENTS.md:185-195](src/pipecat/cli/agent_templates/AGENTS.md#L185-L195)

## Summary

Setting up a Pipecat project involves installing the `uv` tool and the `pipecat-ai[cli]` package, followed by running `pipecat init`. The system supports a dual-path setup: one for rapid scaffolding of runnable bots and another for AI-assisted development through structured guide files. Verification is handled through a built-in eval harness that supports both text-mode logic testing and audio-mode round-trip validation.
Sources: [README.md:104-120](README.md#L104-L120), [src/pipecat/cli/commands/init.py:7-25](src/pipecat/cli/commands/init.py#L7-L25)
