---
title: "Behavioral Evals Framework"
wiki_page_id: "behavioral-evals"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/evals/harness.py](src/pipecat/evals/harness.py)
- [src/pipecat/evals/judge.py](src/pipecat/evals/judge.py)
- [src/pipecat/evals/scenario.py](src/pipecat/evals/scenario.py)
- [src/pipecat/cli/commands/eval.py](src/pipecat/cli/commands/eval.py)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
</details>

# Behavioral Evals Framework

The Behavioral Evals Framework is a testing system used to verify the end-to-end behavior of real-time conversational agents. It connects to a running bot as a client to execute scripted user turns and validate bot responses against defined expectations. This framework confirms that features like interruptions, function calls, and multi-turn logic work correctly in a live environment rather than just testing isolated code components.

Sources: [AGENTS.md:321-325](AGENTS.md#L321-L325), [src/pipecat/cli/agent_templates/AGENTS.md:394-400](src/pipecat/cli/agent_templates/AGENTS.md#L394-L400)

## Architecture and Components

The framework operates by using a test harness that drives a bot via an evaluation transport. It utilizes YAML-defined scenarios to represent a conversation history and expected outcomes.

### Core Components

| Component | Description |
| :--- | :--- |
| **Eval Harness** | The execution engine that manages the connection to the bot, plays user turns, and evaluates assertions. |
| **Scenarios** | YAML files defining a sequence of user turns and expectations for the bot's behavior. |
| **Eval Transport** | A specialized transport in the bot that allows the harness to connect via WebSockets using the RTVI protocol. |
| **Judge** | An optional component (often an LLM) that performs natural language evaluation of bot replies. |

Sources: [src/pipecat/evals/harness.py](src/pipecat/evals/harness.py), [src/pipecat/evals/scenario.py](src/pipecat/evals/scenario.py), [src/pipecat/cli/agent_templates/AGENTS.md:402-415](src/pipecat/cli/agent_templates/AGENTS.md#L402-L415)

### Data Flow

The harness initiates a session with the bot, sends frames representing user input, and listens for outgoing frames from the bot. It evaluates these outgoing frames against the `expect` block of the current turn in the scenario.

```mermaid
flowchart TD
    Harness[Eval Harness] -->|Sends User Input| Bot[Running Bot]
    Bot -->|Bot Frames| Harness
    Harness -->|Assertions| Results[Test Results]
    Harness -.->|Optional| Judge[LLM Judge]
    Judge -.->|Score/Reasoning| Harness
```

The diagram shows the communication loop between the test harness and the bot under test.
Sources: [src/pipecat/evals/harness.py](src/pipecat/evals/harness.py), [src/pipecat/cli/agent_templates/AGENTS.md:424-432](src/pipecat/cli/agent_templates/AGENTS.md#L424-L432)

## Execution Modalities

The framework supports two primary testing modes: **Text Mode** and **Audio Mode**.

### Text Mode
Text mode is the high-speed "inner loop" for testing logic. It bypasses Speech-to-Text (STT), Voice Activity Detection (VAD), and Text-to-Speech (TTS). User turns are sent as raw text, and assertions are made against the bot's text output or function calls.

### Audio Mode
Audio mode provides a full round-trip test. The harness synthesizes user speech (using local models like Kokoro) to test the bot's VAD and STT. It also transcribes the bot's audio output (using Moonshine) to verify the spoken response.

| Feature | Text Mode | Audio Mode |
| :--- | :--- | :--- |
| **Primary Use** | LLM logic, tool calls, context | VAD timing, STT accuracy, TTS pronunciation |
| **Speed** | Very Fast | Slower (requires synthesis/transcription) |
| **Local Models** | None | Kokoro (TTS), Moonshine (STT) |

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:444-463](src/pipecat/cli/agent_templates/AGENTS.md#L444-L463)

## Scenario Schema

Scenarios are defined in YAML files. Each scenario contains metadata and a list of `turns`. A turn consists of a `user` input and an `expect` list of assertions.

### Expectation Events
The framework validates behavior by checking for specific events:
*  **response**: Validates the content of the bot's verbal reply.
*  **function_call**: Asserts that a specific tool was called with correct arguments.
*  **user_started_speaking / user_stopped_speaking**: (Audio mode only) Verifies turn-taking behavior.

### LLM Judging
When a response requires natural language understanding, the framework uses an LLM judge. The judge evaluates the bot's response based on a text prompt provided in the `eval` field of an expectation.

```yaml
name: check_stock_scenario
turns:
  - user: "Do you have tulips?"
    expect:
      - event: function_call
        name: check_stock
        args: { item: "tulips" }
      - event: response
        eval: "the bot confirms tulips are in stock"
```

Sources: [src/pipecat/evals/scenario.py](src/pipecat/evals/scenario.py), [src/pipecat/cli/agent_templates/AGENTS.md:434-442](src/pipecat/cli/agent_templates/AGENTS.md#L434-L442)

## CLI Integration

The `pipecat eval` command provides the interface for running tests. It supports single scenario runs and full suite execution using a manifest.

### Commands

*  **`pipecat eval run <scenario.yaml>`**: Runs a single scenario against a bot.
*  **`pipecat eval suite <manifest.yaml>`**: Spawns multiple bots and runs scenarios in parallel.

### Useful Flags
*  `-v`: Verbose output.
*  `-a`: (Audio mode) Saves the session to a `.wav` file for manual review.
*  `-d`: Generates a debug log containing full STT/TTS and judge details.
*  `--bot-url`: Specifies the WebSocket URL of the target bot.

Sources: [src/pipecat/cli/commands/eval.py:25-80](src/pipecat/cli/commands/eval.py#L25-L80), [AGENTS.md:40-45](AGENTS.md#L40-L45)

## Setup and Configuration

To enable evaluation, a bot must be configured with `EvalTransportParams`.

### Bot Side Configuration
You must add the evaluation transport to the bot's runner arguments:

```python
from pipecat.evals.transport import EvalTransportParams

transport_params = {
    "eval": lambda: EvalTransportParams(audio_in_enabled=True, audio_out_enabled=True),
}
```

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:406-412](src/pipecat/cli/agent_templates/AGENTS.md#L406-L412), [src/pipecat/cli/generators/project.py:190-205](src/pipecat/cli/generators/project.py#L190-L205)

### Harness Workflow

```mermaid
sequenceDiagram
    participant Harness
    participant Bot
    participant Judge
    Harness->>Bot: Connect (RTVI WebSocket)
    Harness->>Bot: Send StartFrame
    Harness->>Bot: Send User Turn (Text/Audio)
    Bot-->>Harness: Bot Response Frame
    Note over Harness: Assert Deterministic Rules
    Harness->>Judge: Evaluate Response (Natural Language)
    Judge-->>Harness: Result (Pass/Fail + Reasoning)
    Harness->>Bot: Disconnect
```

The sequence diagram illustrates the lifecycle of a single evaluation turn within the harness.
Sources: [src/pipecat/evals/harness.py](src/pipecat/evals/harness.py), [src/pipecat/cli/agent_templates/AGENTS.md:424-442](src/pipecat/cli/agent_templates/AGENTS.md#L424-L442)

## Summary

The Behavioral Evals Framework provides an automated, headless way to verify complex voice AI interactions. By supporting both high-speed text-based logic checks and full audio-path validation, it allows developers to maintain high confidence in agent behavior. The integration with LLM judges enables the testing of natural language requirements that are difficult to verify with standard unit tests.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:394-400](src/pipecat/cli/agent_templates/AGENTS.md#L394-L400), [src/pipecat/cli/agent_templates/GETTING_STARTED.md:65-72](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L65-L72)
