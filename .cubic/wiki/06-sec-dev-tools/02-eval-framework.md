---
title: "Evaluation Harness & Scenarios"
wiki_page_id: "eval-framework"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/evals/scenario.py](src/pipecat/evals/scenario.py)
- [scripts/release-evals/README.md](scripts/release-evals/README.md)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
- [src/pipecat/cli/agent_templates/GETTING_STARTED.md](src/pipecat/cli/agent_templates/GETTING_STARTED.md)
</details>

# Evaluation Harness & Scenarios

The Pipecat evaluation harness is a behavioral testing framework that drives real AI agents end-to-end to verify their functional performance. It connects to an agent's evaluation transport as a client, executes scripted conversation turns, and validates the agent's behavior against semantic expectations. This system allows developers to confirm complex features like interruptions, function calling, and multimodal interactions without requiring live voice calls.

Sources: [AGENTS.md:214-220](AGENTS.md#L214-L220), [src/pipecat/evals/scenario.py:12-16](src/pipecat/evals/scenario.py#L12-L16)

## Architecture and Data Flow

The evaluation framework operates by simulating a user through a specialized `EvalTransport`. The harness acts as an RTVI client that sends inputs—such as text, synthesized audio, or DTMF keys—to the agent and observes the resulting frames and events emitted by the pipeline.

### High-Level Component Interaction

The following diagram illustrates how the harness interacts with a running Pipecat agent:

```mermaid
flowchart TD
    subgraph Harness [Evaluation Harness]
        S[Scenario Loader] --> H[Harness Logic]
        H --> J[LLM Judge]
        H --> STT[Local STT]
        H --> TTS[Local TTS]
    end
    
    subgraph Agent [Target Bot]
        ET[Eval Transport] --> P[Pipeline]
        P --> ET
    end
    
    H --RTVI Commands--> ET
    ET --RTVI Events--> H
    TTS --Audio Stream--> ET
    ET --Audio Stream--> STT
```

The harness utilizes local models for Speech-to-Text (STT) and Text-to-Speech (TTS) to process audio-modality evaluations without external API costs.

Sources: [scripts/release-evals/README.md:8-16](scripts/release-evals/README.md#L8-L16), [src/pipecat/cli/agent_templates/AGENTS.md:434-442](src/pipecat/cli/agent_templates/AGENTS.md#L434-L442)

## Scenarios and Turns

A scenario is a YAML-formatted specification of a conversation. It consists of a sequence of **turns**, where each turn provides input to the agent and defines **expectations** for the agent's response.

### Scenario Components
| Component | Description |
| :--- | :--- |
| **`name`** | Unique identifier for the behavioral evaluation scenario. |
| **`turns`** | A list of interaction steps between the harness and the bot. |
| **`context`** | Optional list of LLM messages to seed the bot's initial state. |
| **`user`** | Defines input modality (audio/text) and local TTS settings for user simulation. |
| **`judge`** | Defines output modality and the LLM service used to validate semantic correctness. |

Sources: [src/pipecat/evals/scenario.py:113-205](src/pipecat/evals/scenario.py#L113-L205), [scripts/release-evals/README.md:18-20](scripts/release-evals/README.md#L18-L20)

### Interaction Modalities
The harness supports two primary modalities for testing:
1.  **Text Mode**: The fast inner loop that sends `send-text` commands and asserts on LLM text output. It bypasses VAD, STT, and TTS processing.
2.  **Audio Mode**: The full round-trip test. The harness synthesizes user speech (via Kokoro) and transcribes bot audio (via Moonshine/Whisper) to verify real-time voice handling, VAD, and transcription accuracy.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:454-475](src/pipecat/cli/agent_templates/AGENTS.md#L454-L475), [src/pipecat/evals/scenario.py:149-178](src/pipecat/evals/scenario.py#L149-L178)

## Behavioral Expectations

Expectations are semantic events the harness expects to receive from the bot. If an expectation is not met within a specified timeframe, the evaluation fails.

### Expectation Types and Assertions
*  **`event`**: The specific RTVI event to monitor (e.g., `user_started_speaking`, `response`, `function_call`).
*  **`within_ms`**: A latency budget for the event. Defaults to 60,000ms.
*  **`text_contains`**: A substring check on the text content of the event.
*  **`eval`**: A natural-language criterion evaluated by a Judge LLM (e.g., "the bot identifies the user's intent").
*  **`calls`**: Validates that specific function calls were made with expected arguments.
*  **`absent`**: Asserts that a specific event does *not* occur within the budget.

Sources: [src/pipecat/evals/scenario.py:38-76](src/pipecat/evals/scenario.py#L38-L76), [src/pipecat/evals/scenario.py:270-305](src/pipecat/evals/scenario.py#L270-L305)

### Expectation Sequence Flow

```mermaid
sequenceDiagram
    participant H as Harness
    participant B as Bot (via RTVI)
    
    Note over H: Turn 1 Starts
    H->>B: User: "What is the capital of France?"
    B->>H: event: llm_started
    B->>H: event: response (Text: "Paris")
    Note over H: Validate "Paris" via text_contains or eval
    
    Note over H: Turn 2 Starts (Barge-in test)
    H->>B: User: "Stop talking!" (Send after delay)
    B->>H: event: user_started_speaking
    Note over H: Assert bot interrupts current output
```

Sources: [src/pipecat/evals/scenario.py:80-92](src/pipecat/evals/scenario.py#L80-L92), [src/pipecat/cli/agent_templates/AGENTS.md:465-470](src/pipecat/cli/agent_templates/AGENTS.md#L465-L470)

## Execution Workflows

Pipecat provides CLI tools to execute evaluations at various scales, from single scenarios to full release suites.

### Execution Commands
| Command | Purpose |
| :--- | :--- |
| `pipecat eval run <file>.yaml` | Runs a single scenario against a running bot. |
| `pipecat eval suite <manifest>.yaml` | Spawns multiple bots and runs parallel scenarios defined in a manifest. |
| `run.sh` | A wrapper for `pipecat eval suite` that includes debug logging and concurrency controls. |

Sources: [AGENTS.md:22-26](AGENTS.md#L22-L26), [scripts/release-evals/README.md:45-52](scripts/release-evals/README.md#L45-L52)

### Release Evaluation Workflow
The release suite uses a `manifest.yaml` to map bots to specific scenarios. The process involves:
1.  **Spawning**: The suite spawns bot subprocesses with `-t eval`.
2.  **Concurrency**: It manages parallel execution (defaulted via `-c`). Concurrency is limited by CPU/RAM as audio models run locally.
3.  **Logging**: It generates per-run logs, including bot stdout, harness decision traces (`.eval.log`), and debug logs (`.debug.log`).

Sources: [scripts/release-evals/README.md:54-68](scripts/release-evals/README.md#L54-L68), [src/pipecat/cli/generators/project.py:358-375](src/pipecat/cli/generators/project.py#L358-L375)

## Judge LLM Configuration

The "Judge" is an LLM used to evaluate the semantic quality of bot responses. It is primarily used for natural-language criteria that cannot be verified with simple string matching.

*  **Local Judge**: Defaults to [Ollama](https://ollama.com) using the `gemma2:9b` model for cost-free, private evaluation.
*  **Remote Judge**: Can be configured to use OpenAI (e.g., `gpt-4o-mini`) or other providers by setting the `judge.eval` configuration in the scenario.

Sources: [src/pipecat/evals/scenario.py:164-169](src/pipecat/evals/scenario.py#L164-L169), [scripts/release-evals/README.md:23-28](scripts/release-evals/README.md#L23-L28)

## Summary

The Evaluation Harness & Scenarios system provides a deterministic way to validate real-time multimodal AI agents. By utilizing local speech models and LLM-based judging, it ensures that agents adhere to complex conversational logic, maintain low latency, and handle multi-turn interactions correctly before deployment. This framework is essential for maintaining stability across the Pipecat ecosystem's 100+ examples and service integrations.

Sources: [scripts/release-evals/README.md:4-6](scripts/release-evals/README.md#L4-L6), [src/pipecat/cli/agent_templates/AGENTS.md:424-428](src/pipecat/cli/agent_templates/AGENTS.md#L424-L428)
