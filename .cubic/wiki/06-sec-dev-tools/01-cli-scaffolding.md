---
title: "Pipecat CLI & App Scaffolding"
wiki_page_id: "cli-scaffolding"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/cli/main.py](src/pipecat/cli/main.py)
- [src/pipecat/cli/scaffold.py](src/pipecat/cli/scaffold.py)
- [src/pipecat/cli/commands/init.py](src/pipecat/cli/commands/init.py)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [src/pipecat/cli/agent_templates/GETTING_STARTED.md](src/pipecat/cli/agent_templates/GETTING_STARTED.md)
</details>

# Pipecat CLI & App Scaffolding

The Pipecat CLI is the primary entry point for initializing and scaffolding real-time voice and multimodal AI applications. It provides tools to generate runnable bot projects, configure service integrations, and set up environments for both human developers and AI coding agents. The CLI automates the creation of boilerplate code, allowing users to focus on unique agent logic and specialized service configurations.

Sources: [src/pipecat/cli/commands/init.py:17-37](src/pipecat/cli/commands/init.py#L17-L37), [src/pipecat/cli/generators/project.py:23-35](src/pipecat/cli/generators/project.py#L23-L35)

## CLI Entry Points and Commands

The CLI is invoked via the `pipecat` or `pc` commands. The primary command is `init`, which handles project initialization and scaffolding.

### The `init` Command
The `init` command serves as the single starting point for building a Pipecat app. It supports two main paths:
1.  **Agent-Led Development:** Writes guidance files (`AGENTS.md`, `CLAUDE.md`, `GETTING_STARTED.md`) that instruct AI coding agents how to build the application.
2.  **Interactive Scaffolding:** Launches a wizard to generate a runnable bot immediately, including `bot.py`, dependencies, and configuration files.

Sources: [src/pipecat/cli/commands/init.py:17-37](src/pipecat/cli/commands/init.py#L17-L37), [src/pipecat/cli/main.py](src/pipecat/cli/main.py)

### Canned Quickstart
Running `pipecat init quickstart` scaffolds a pre-configured "quickstart" project. This bypasses the interactive wizard and sets up a project with SmallWebRTC, Daily, Deepgram STT, OpenAI LLM, and Cartesia TTS.

Sources: [src/pipecat/cli/scaffold.py:157-172](src/pipecat/cli/scaffold.py#L157-L172), [src/pipecat/cli/commands/init.py:270-281](src/pipecat/cli/commands/init.py#L270-L281)

## Project Scaffolding Architecture

The scaffolding system uses a Jinja2-based generator to create project structures. It resolves user inputs from CLI flags, interactive prompts, or JSON configuration files.

```mermaid
flowchart TD
    Start[pipecat init] --> CheckFlags{Scaffold Flags?}
    CheckFlags -- Yes --> NonInteractive[Resolve Config & Generate]
    CheckFlags -- No --> WriteGuides[Write Agent Guides]
    WriteGuides --> Interactive{Interactive TTY?}
    Interactive -- No --> PrintReady[Show Agent Instructions]
    Interactive -- Yes --> PromptMethod{Build Method?}
    PromptMethod -- Agent --> WriteDevGuide[Write GETTING_STARTED.md]
    PromptMethod -- Scaffold --> Wizard[Run Scaffold Wizard]
    Wizard --> Generate[ProjectGenerator.generate]
    NonInteractive --> Generate
```

This diagram represents the decision logic within the `init` command to determine whether to prompt the user or proceed with automated scaffolding.
Sources: [src/pipecat/cli/commands/init.py:291-315](src/pipecat/cli/commands/init.py#L291-L315), [src/pipecat/cli/scaffold.py:44-55](src/pipecat/cli/scaffold.py#L44-L55)

### Core Components

| Component | Description |
| :--- | :--- |
| `ProjectGenerator` | Orchestrates file creation, directory structure, and template rendering. |
| `ServiceLoader` | Resolves required Python imports and `pyproject.toml` extras for selected services. |
| `ServiceRegistry` | Maintains a list of supported transports (WebRTC, Telephony) and AI services (STT, LLM, TTS). |
| `ProjectConfig` | Data structure containing validated user selections (services, features, deployment). |

Sources: [src/pipecat/cli/generators/project.py:26-55](src/pipecat/cli/generators/project.py#L26-L55), [src/pipecat/cli/scaffold.py:34-40](src/pipecat/cli/scaffold.py#L34-L40)

## Scaffolding Process and File Generation

The `ProjectGenerator` creates a standard directory structure and populates it with rendered templates.

### Directory Structure
A scaffolded project typically contains:
*  `server/`: Contains the bot logic (`bot.py`), dependencies (`pyproject.toml`), and environment examples (`.env.example`).
*  `server/evals/`: Generated if `--eval` is enabled; contains starter behavioral evaluation scenarios.
*  `client/`: Optional web client (React or Vanilla JS) generated if requested.
*  `Dockerfile` & `pcc-deploy.toml`: Generated if `--deploy-to-cloud` is enabled.

Sources: [src/pipecat/cli/generators/project.py:136-169](src/pipecat/cli/generators/project.py#L136-L169), [src/pipecat/cli/agent_templates/AGENTS.md:52-64](src/pipecat/cli/agent_templates/AGENTS.md#L52-L64)

### Python File Formatting
After generating Python files like `bot.py`, the CLI invokes `ruff` to format the code and organize imports, ensuring the generated boilerplate adheres to project style guidelines.

Sources: [src/pipecat/cli/generators/project.py:417-448](src/pipecat/cli/generators/project.py#L417-L448)

## Configuration and Service Resolution

The CLI validates service combinations and ensures that all required dependencies are included in the generated `pyproject.toml`.

### Service Extras and Dependencies
The generator automatically extracts the necessary "extras" for the `pipecat-ai` package based on the selected services. For example, selecting `deepgram_stt` adds the `deepgram` extra to the dependency list.

Sources: [src/pipecat/cli/generators/project.py:239-265](src/pipecat/cli/generators/project.py#L239-L265)

### Transport-Specific Server Files
For certain telephony transports (Daily PSTN, Twilio + Daily SIP), the generator creates additional utility files (`server.py` and `server_utils.py`) to manage webhooks and dial-out logic.

Sources: [src/pipecat/cli/generators/project.py:175-202](src/pipecat/cli/generators/project.py#L175-L202)

## Agent Guidance System

A unique feature of Pipecat's initialization is the "Agent-Ready" system. It places Markdown files in the project root to assist AI coding agents in understanding the framework's architecture and latest APIs.

### Key Guidance Files
*  `AGENTS.md`: The primary guide for AI agents. It details the frame-based architecture, pipeline order, and "Golden Rules" to avoid using outdated APIs.
*  `CLAUDE.md`: A simple import file (`@AGENTS.md`) for tools like Claude Code.
*  `GETTING_STARTED.md`: Guidance for the human developer on how to prompt an AI agent effectively to build the specific bot.

Sources: [src/pipecat/cli/commands/init.py:39-50](src/pipecat/cli/commands/init.py#L39-L50), [src/pipecat/cli/agent_templates/AGENTS.md:1-25](src/pipecat/cli/agent_templates/AGENTS.md#L1-L25), [src/pipecat/cli/agent_templates/GETTING_STARTED.md:1-15](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L1-L15)

### Sequence of Agent-Led Development

```mermaid
sequenceDiagram
    participant User
    participant CLI as Pipecat CLI
    participant Agent as AI Coding Agent
    User->>CLI: pipecat init
    CLI->>User: Writes AGENTS.md & GETTING_STARTED.md
    User->>Agent: "Build a phone assistant based on AGENTS.md"
    Agent->>CLI: pipecat init . --transport twilio --llm openai ...
    CLI->>Agent: Scaffolds runnable bot.py
    Agent->>User: Bot is ready for testing
```

This diagram illustrates the handoff between the developer, the CLI, and an AI coding agent during the project lifecycle.
Sources: [src/pipecat/cli/agent_templates/GETTING_STARTED.md:18-40](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L18-L40), [src/pipecat/cli/agent_templates/AGENTS.md:32-45](src/pipecat/cli/agent_templates/AGENTS.md#L32-L45)

## Behavioral Evaluation (Evals) Setup

If the `--eval` flag is provided during scaffolding, the CLI configures the project for behavioral testing:
1.  Adds the `evals` extra to `pyproject.toml`.
2.  Creates `server/evals/starter_audio.yaml` (and `starter_text.yaml` for cascade bots).
3.  Wires an `eval` transport into `bot.py` allowing the bot to be driven headless by the `pipecat eval` command.

Sources: [src/pipecat/cli/generators/project.py:284-303](src/pipecat/cli/generators/project.py#L284-L303), [src/pipecat/cli/agent_templates/AGENTS.md:204-220](src/pipecat/cli/agent_templates/AGENTS.md#L204-L220)

Pipecat CLI & App Scaffolding provides a structured, automated approach to starting AI projects. By integrating service resolution, code generation, and AI agent guidance, it ensures that both developers and automated tools can build robust, real-time conversational agents following framework best practices.
