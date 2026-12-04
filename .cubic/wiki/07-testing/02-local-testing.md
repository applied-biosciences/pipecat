---
title: "Local Testing & Development"
wiki_page_id: "local-testing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [README.md](README.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [src/pipecat/cli/agent_templates/GETTING_STARTED.md](src/pipecat/cli/agent_templates/GETTING_STARTED.md)
- [tests/cli/test_init_agent_ready.py](tests/cli/test_init_agent_ready.py)
</details>

# Local Testing & Development

Local testing and development in Pipecat involves using specialized command-line tools, local transports, and behavioral evaluation harnesses to verify AI agents before cloud deployment. Developers utilize the Pipecat CLI to scaffold projects, run bots locally using dev runners, and execute automated test scenarios that simulate user interactions without requiring live telephony or web connections.

The framework supports a "local-first" development cycle where you install dependencies, configure environment variables, and use the `pipecat eval` command to perform behavioral checks. This process ensures that pipeline logic, service integrations, and turn-taking behavior function correctly in a controlled environment.

Sources: [README.md:129-135](README.md#L129-L135), [AGENTS.md:16-35](AGENTS.md#L16-L35), [src/pipecat/cli/agent_templates/AGENTS.md:12-19](src/pipecat/cli/agent_templates/AGENTS.md#L12-L19)

## Environment Setup

You must configure a local development environment to run Pipecat bots and tests. The project uses `uv` for dependency management and Ruff for code linting.

1.  **Install `uv`**: Use the official installer to manage Python environments and dependencies.
2.  **Sync Dependencies**: Run `uv sync --group dev --all-extras` to install core and development packages.
3.  **Configure Environment**: Copy `env.example` to `.env` and provide necessary API keys for services like OpenAI, Deepgram, or Cartesia.
4.  **Install Pre-commit Hooks**: Run `uv run pre-commit install` to enable automated linting and formatting.

Sources: [README.md:139-158](README.md#L139-L158), [CONTRIBUTING.md:113-125](CONTRIBUTING.md#L113-L125), [AGENTS.md:9-15](AGENTS.md#L9-L15)

## Pipecat CLI & Project Scaffolding

The Pipecat CLI facilitates project initialization and local development management. The `pipecat init` command generates a runnable project structure including server-side bot logic and optional client-side code.

### Project Generation Flow

The following diagram illustrates how the CLI generates a project structure.

```mermaid
flowchart TD
    Start[pipecat init] --> Config[User Configuration]
    Config --> DirCreate[Create Project Directory]
    DirCreate --> ServerGen[Generate server/bot.py]
    ServerGen --> DepsGen[Generate pyproject.toml]
    DepsGen --> EnvGen[Generate .env.example]
    EnvGen --> EvalGen[Generate server/evals/]
    EvalGen --> ClientGen{Client requested?}
    ClientGen -- Yes --> ClientPath[Generate client/ directory]
    ClientGen -- No --> Finish[Finalize Project]
    ClientPath --> Finish
```

The CLI generates deterministic project structures including bot entry points and evaluation scenarios.
Sources: [src/pipecat/cli/generators/project.py:91-143](src/pipecat/cli/generators/project.py#L91-L143), [src/pipecat/cli/agent_templates/AGENTS.md:22-55](src/pipecat/cli/agent_templates/AGENTS.md#L22-L55)

### Scaffolding Components

| Component | Description | Path |
| :--- | :--- | :--- |
| Bot Entry Point | Main async `bot(runner_args)` function. | `server/bot.py` |
| Dependencies | `pipecat-ai` extras and dev requirements. | `server/pyproject.toml` |
| Eval Scenarios | Starter YAML files for behavioral testing. | `server/evals/` |
| Environment | API key templates and service settings. | `server/.env.example` |

Sources: [src/pipecat/cli/generators/project.py:145-177](src/pipecat/cli/generators/project.py#L145-L177), [src/pipecat/cli/agent_templates/AGENTS.md:58-67](src/pipecat/cli/agent_templates/AGENTS.md#L58-L67)

## Behavioral Evaluation Harness

The behavioral evaluation harness (`pipecat.evals`) allows you to drive a running bot end-to-end and assert on its behavior. This system verifies transcription, function calls, and turn-taking without manual voice testing.

### Eval Execution Flow

```mermaid
sequenceDiagram
    participant Harness as "Eval Harness"
    participant Bot as "Running Bot"
    participant LLM as "LLM Judge"
    
    Harness->>Bot: Connect via EvalTransport (WS)
    Note over Harness,Bot: Start Scenario Run
    Harness->>Bot: Send User Turn (Text or Audio)
    Bot->>Harness: Bot Response (Text/Audio/Function)
    Harness->>LLM: Evaluate Response (Optional)
    LLM-->>Harness: Judgment Result
    Harness->>Harness: Assert Conditions (e.g. text_contains)
    Harness--xBot: Close Connection
```

The harness connects to the bot's evaluation transport, executes scripted turns, and validates responses.
Sources: [AGENTS.md:173-183](AGENTS.md#L173-L183), [src/pipecat/cli/agent_templates/AGENTS.md:136-160](src/pipecat/cli/agent_templates/AGENTS.md#L136-L160)

### Local Evaluation Modalities

Developers can choose between text-mode and audio-mode for local testing:

*  **Text Mode**: Bypasses STT and TTS for fast logic verification. It is the default for testing LLM decisions and tool calls.
*  **Audio Mode**: Exercises the full round trip, including VAD and real STT/TTS. It uses local models like Kokoro for synthesis and Moonshine for transcription.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:162-180](src/pipecat/cli/agent_templates/AGENTS.md#L162-L180), [src/pipecat/cli/generators/project.py:316-335](src/pipecat/cli/generators/project.py#L316-L335)

## Local Development Transports

To facilitate testing without cloud services, developers use local-friendly transports:

*  **SmallWebRTCTransport**: Provides a peer-to-peer browser test interface. You can access this at `http://localhost:7860` to have voice conversations while iterating.
*  **EvalTransport**: A headless WebSocket transport specifically for the `pipecat eval` command.
*  **Local Audio**: Uses `portaudio` to interact with the machine's physical microphone and speakers.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:79-88](src/pipecat/cli/agent_templates/AGENTS.md#L79-L88), [src/pipecat/cli/generators/project.py:507-515](src/pipecat/cli/generators/project.py#L507-L515)

## Summary

Local testing and development in Pipecat prioritize speed and verifiability. By using the Pipecat CLI to scaffold bots with evaluation transports and running scripted scenarios via `pipecat eval`, you can catch regressions in AI behavior before deploying to production. This workflow leverages local speech models and dev runners to provide a high-fidelity simulation of live environments.

Sources: [src/pipecat/cli/agent_templates/GETTING_STARTED.md:55-65](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L55-L65), [AGENTS.md:185-189](AGENTS.md#L185-L189)
