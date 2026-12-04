---
title: "CLI & Scaffolding"
wiki_page_id: "cli-scaffolding"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/cli/main.py](src/pipecat/cli/main.py)
- [src/pipecat/cli/scaffold.py](src/pipecat/cli/scaffold.py)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
- [src/pipecat/cli/commands/init.py](src/pipecat/cli/commands/init.py)
- [pyproject.toml](pyproject.toml)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
</details>

# CLI & Scaffolding

The Pipecat CLI provides a unified interface for project initialization, scaffolding, and deployment. It acts as the primary entry point for developers to bootstrap new voice and multimodal AI agents, providing tools that automate the creation of project structures, configuration files, and coding-agent guidance.

The CLI is built using the `typer` library and includes a project generator that orchestrates file creation from Jinja2 templates. Sources: [src/pipecat/cli/main.py](src/pipecat/cli/main.py), [src/pipecat/cli/generators/project.py:27](src/pipecat/cli/generators/project.py#L27), [pyproject.toml:144](pyproject.toml#L144).

## System Architecture

The CLI & Scaffolding system follows a modular architecture where the command-line interface delegates to a project generator. The `init` command serves as the primary gateway, routing users to different build methods based on interaction or provided flags.

### Workflow Orchestration

When you run `pipecat init`, the system determines whether to perform interactive scaffolding, non-interactive generation, or to simply prepare the directory for an AI coding agent.

```mermaid
flowchart TD
    A[pipecat init] --> B{Interactive?}
    B -- Yes --> C{Scaffold or Agent?}
    C -- Scaffold --> D[Interactive Wizard]
    C -- Agent --> E[Write AGENTS.md/CLAUDE.md]
    B -- No --> F{Flags/Config?}
    F -- Yes --> G[Non-interactive Scaffold]
    F -- No --> E
    D --> H[ProjectGenerator]
    G --> H
    H --> I[Write Files & Format]
```

The diagram shows how the CLI routes the user's intent to the underlying generation logic. Sources: [src/pipecat/cli/commands/init.py:24-40](src/pipecat/cli/commands/init.py#L24-L40), [src/pipecat/cli/scaffold.py:34-45](src/pipecat/cli/scaffold.py#L34-L45).

## The Init Command

The `pipecat init` command is the single starting point for building a Pipecat application. It performs two primary functions: initializing agent-ready documentation and optionally scaffolding a runnable project. Sources: [src/pipecat/cli/commands/init.py:15-20](src/pipecat/cli/commands/init.py#L15-L20).

### Build Methods

| Method | Description | Primary Output |
| :--- | :--- | :--- |
| **Agent-Ready** | Prepares the directory for an AI coding agent (e.g., Claude Code). | `AGENTS.md`, `CLAUDE.md`, `GETTING_STARTED.md` |
| **Scaffold Wizard** | Interactively prompts the user for project details and services. | Complete runnable project structure |
| **Quickstart** | Scaffolds a canned, pre-configured project for immediate testing. | `pipecat-quickstart` directory |
| **Non-interactive** | Uses CLI flags or a JSON config file to generate the project. | Validated project structure |

Sources: [src/pipecat/cli/commands/init.py:23-53](src/pipecat/cli/commands/init.py#L23-L53), [src/pipecat/cli/scaffold.py:149-158](src/pipecat/cli/scaffold.py#L149-L158).

### Agent Readiness

The CLI drops specific files into the project directory to guide AI coding agents. `AGENTS.md` contains the rules and architecture for building Pipecat apps, while `CLAUDE.md` provides an entry point for Claude-specific tools. Sources: [src/pipecat/cli/commands/init.py:55-65](src/pipecat/cli/commands/init.py#L55-L65), [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md).

## Project Generation

The `ProjectGenerator` class handles the physical creation of the project structure and rendering of templates. It uses Jinja2 to customize files based on user-selected transports, services, and features. Sources: [src/pipecat/cli/generators/project.py:32-45](src/pipecat/cli/generators/project.py#L32-L45).

### File Generation Process

The generator executes several steps to produce a project:
1.  **Directory Creation**: Creates `server/` and optional `client/` directories.
2.  **Bot Logic**: Generates `bot.py` based on either "cascade" (STT/LLM/TTS) or "realtime" (speech-to-speech) modes.
3.  **Dependencies**: Creates a `pyproject.toml` with specific extras (e.g., `pipecat-ai[daily,openai]`).
4.  **Environment**: Generates `.env.example` containing required API keys for the chosen services.
5.  **Deployment**: Optionally creates a `Dockerfile` and `pcc-deploy.toml` for Pipecat Cloud.
6.  **Formatting**: Invokes `ruff` to format the generated Python code.

Sources: [src/pipecat/cli/generators/project.py:143-183](src/pipecat/cli/generators/project.py#L143-L183), [src/pipecat/cli/generators/project.py:530-555](src/pipecat/cli/generators/project.py#L530-L555).

### Service Discovery and Configuration

The generator utilizes a `ServiceRegistry` and `ServiceLoader` to identify available services and their required imports or dependencies.

```mermaid
sequenceDiagram
    participant CLI as CLI/Scaffold
    participant PG as ProjectGenerator
    participant SR as ServiceRegistry
    participant SL as ServiceLoader
    participant T as Templates

    CLI->>PG: init(ProjectConfig)
    PG->>SR: Get service metadata
    PG->>SL: Extract extras & imports
    PG->>T: Render Jinja2 templates
    T-->>PG: Rendered content
    PG->>PG: Write to disk
    PG->>PG: Run ruff format
```

This sequence illustrates how metadata is retrieved to populate templates during generation. Sources: [src/pipecat/cli/generators/project.py:270-285](src/pipecat/cli/generators/project.py#L270-L285), [src/pipecat/cli/scaffold.py:54-70](src/pipecat/cli/scaffold.py#L54-L70).

## Scaffold Configuration

Scaffolding is driven by a `ProjectConfig` object. This configuration can be derived from interactive questions or CLI flags.

### Key Configuration Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `project_name` | `str` | The name of the project and its directory. |
| `bot_type` | `str` | Either `web` or `telephony`. |
| `transports` | `list[str]` | List of transports (e.g., `daily`, `smallwebrtc`, `twilio`). |
| `mode` | `str` | Pipeline mode: `cascade` or `realtime`. |
| `stt_service` | `str` | The Speech-to-Text provider ID. |
| `llm_service` | `str` | The Large Language Model provider ID. |
| `tts_service` | `str` | The Text-to-Speech provider ID. |
| `enable_eval` | `bool` | Adds an `eval` transport and starter scenarios. |

Sources: [src/pipecat/cli/scaffold.py:91-118](src/pipecat/cli/scaffold.py#L91-L118), [src/pipecat/cli/generators/project.py:280-300](src/pipecat/cli/generators/project.py#L280-L300).

## Scaffolding Features

The CLI supports advanced features that modify the generated pipeline and project environment:

*  **Telephony Handling**: For Daily PSTN or Twilio/Daily SIP modes, the generator produces `server.py` and `server_utils.py` to handle dial-in/dial-out webhooks and orchestration. Sources: [src/pipecat/cli/generators/project.py:190-210](src/pipecat/cli/generators/project.py#L190-L210).
*  **Evaluation Harness**: Enabling `--eval` adds a `pipecat-ai[evals]` dependency and scaffolds YAML scenarios in `server/evals/` for headless testing. Sources: [src/pipecat/cli/generators/project.py:405-425](src/pipecat/cli/generators/project.py#L405-L425).
*  **Client Generation**: Supports generating frontend clients using React (Vite or Next.js) or Vanilla JavaScript. Sources: [src/pipecat/cli/generators/project.py:475-495](src/pipecat/cli/generators/project.py#L475-L495).

The CLI and its scaffolding system provide a deterministic way to start projects, ensuring that boilerplate code follows current Pipecat best practices while reducing manual setup errors.
