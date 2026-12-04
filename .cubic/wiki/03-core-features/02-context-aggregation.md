---
title: "Context & Message Aggregation"
wiki_page_id: "context-aggregation"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/processors/aggregators/llm\_context.py](src/pipecat/processors/aggregators/llm_context.py)
- [src/pipecat/processors/aggregators/llm\_context\_summarizer.py](src/pipecat/processors/aggregators/llm_context_summarizer.py)
- [src/pipecat/utils/context/llm\_context\_summarization.py](src/pipecat/utils/context/llm_context_summarization.py)
- [src/pipecat/processors/aggregators/llm\_response\_universal.py](src/pipecat/processors/aggregators/llm_response_universal.py)
- [AGENTS.md](AGENTS.md)
</details>

# Context & Message Aggregation

Pipecat manages conversational state through **Context & Message Aggregation**. This system accumulates interaction history, including user transcriptions and assistant responses, into a structured format for Large Language Model (LLM) consumption. The architecture ensures that real-time voice and multimodal agents maintain awareness of the current conversation turn and historical context.

The aggregation logic relies on a pair of processors—the `LLMUserAggregator` and `LLMAssistantAggregator`—which bracket the LLM and Text-to-Speech (TTS) components of a pipeline. These components interact with a shared `LLMContext` object to track messages, tool definitions, and system instructions. Sources: [AGENTS.md](AGENTS.md), [src/pipecat/processors/aggregators/llm\_response\_universal.py](src/pipecat/processors/aggregators/llm\_response\_universal.py)

## Architecture and Data Flow

The aggregation system operates by capturing frames at specific points in the pipeline. All data flows as `Frame` objects through a sequence of `FrameProcessors`. Sources: [AGENTS.md](AGENTS.md)

```mermaid
flowchart TD
    subgraph Pipeline
        Input[Transport Input] --> STT[STT Service]
        STT --> UserAgg[LLMUserAggregator]
        UserAgg --> LLM[LLM Service]
        LLM --> TTS[TTS Service]
        TTS --> Output[Transport Output]
        Output --> AssistantAgg[LLMAssistantAggregator]
    end

    UserAgg <--> Context[(LLMContext)]
    AssistantAgg <--> Context
    LLM <--> Context
```

*This diagram illustrates the canonical "cascade" voice loop where aggregators bracket the response leg to record actual produced output.* Sources: [AGENTS.md](AGENTS.md)

### Key Components

| Component | Description |
| :--- | :--- |
| `LLMContext` | Accumulates messages in OpenAI format and manages tool definitions. |
| `LLMUserAggregator` | Detects user turn boundaries and pushes accumulated context to the LLM. |
| `LLMAssistantAggregator` | Records the assistant's produced response after it leaves the transport. |
| `LLMContextAggregatorPair` | A factory class that creates linked user and assistant aggregators. |

Sources: [src/pipecat/processors/aggregators/llm\_context.py](src/pipecat/processors/aggregators/llm\_context.py), [src/pipecat/processors/aggregators/llm\_response\_universal.py](src/pipecat/processors/aggregators/llm\_response\_universal.py), [AGENTS.md](AGENTS.md)

## Message Accumulation Logic

### User Message Aggregation
The `LLMUserAggregator` captures `TranscriptionFrame` objects. It appends these transcripts to the `LLMContext` as user messages. When a turn boundary is detected—usually via a user turn stop strategy—the aggregator pushes an `LLMContextFrame` containing the full history to the LLM service. Sources: [src/pipecat/processors/aggregators/llm\_response\_universal.py:165-200](src/pipecat/processors/aggregators/llm\_response\_universal.py#L165-L200), [AGENTS.md](AGENTS.md)

### Assistant Message Aggregation
The `LLMAssistantAggregator` sits after the transport output. It captures `TTSTextFrame` or `LLMTextFrame` objects to reconstruct the assistant's turn. Placing this aggregator at the end of the pipeline ensures that the context only records what was actually spoken or displayed to the user. Sources: [src/pipecat/processors/aggregators/llm\_response\_universal.py:310-340](src/pipecat/processors/aggregators/llm\_response\_universal.py#L310-L340), [AGENTS.md](AGENTS.md)

## Context Summarization

To manage long-running conversations and token limits, Pipecat provides automated summarization utilities. The `LLMContextSummarizer` processor triggers summarization when message counts or token usage exceed defined thresholds. Sources: [src/pipecat/processors/aggregators/llm\_context\_summarizer.py](src/pipecat/processors/aggregators/llm\_context\_summarizer.py), [src/pipecat/utils/context/llm\_context\_summarization.py](src/pipecat/utils/context/llm\_context\_summarization.py)

### Summarization Process Flow

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant S as LLMContextSummarizer
    participant U as SummarizationUtils
    participant L as LLM Service

    P->>S: LLMFullResponseEndFrame
    S->>S: Check Thresholds
    alt Threshold Exceeded
        S->>U: summarize_context(context)
        U->>L: Request Summary
        L-->>U: Summary Text
        U->>S: Updated Context (System + Summary + Recent)
        S->>P: Push Summary Frame
    end
```

*The summarization flow replaces historical messages with a concise summary while preserving the system prompt and recent turns.* Sources: [src/pipecat/processors/aggregators/llm\_context\_summarizer.py:80-120](src/pipecat/processors/aggregators/llm\_context\_summarizer.py#L80-L120)

### Configuration Parameters
The summarization utilities utilize specific configuration options:

- **`threshold`**: The number of messages or tokens that trigger a summary.
- **`system_instruction`**: The prompt used to instruct the LLM on how to summarize the history.
- **`context`**: The `LLMContext` instance to be modified.

Sources: [src/pipecat/utils/context/llm\_context\_summarization.py:20-45](src/pipecat/utils/context/llm\_context\_summarization.py#L20-L45)

## Implementation Details

### Frame Handling
Aggregators must handle specific frame types to maintain context integrity:

1. **`LLMFullResponseStartFrame`**: Signals the beginning of a new assistant response.
2. **`LLMFullResponseEndFrame`**: Signals the completion of the turn and triggers context updates.
3. **`LLMUpdateSettingsFrame`**: Allows runtime changes to tool definitions or system instructions.

Sources: [src/pipecat/processors/aggregators/llm\_context.py:110-140](src/pipecat/processors/aggregators/llm\_context.py#L110-L140), [src/pipecat/processors/aggregators/llm\_response\_universal.py:220-250](src/pipecat/processors/aggregators/llm\_response\_universal.py#L220-L250)

### Tool and Function Management
The `LLMContext` object manages tools registered with the LLM. When a `FunctionCallFrame` is processed, the system updates the context to include the function request and subsequent result, maintaining a complete trace of the model's reasoning and actions. Sources: [src/pipecat/processors/aggregators/llm\_context.py:45-75](src/pipecat/processors/aggregators/llm\_context.py#L45-L75), [AGENTS.md](AGENTS.md)

## Summary
Context and Message Aggregation serves as the memory of a Pipecat agent. By using linked `LLMUserAggregator` and `LLMAssistantAggregator` components, the framework ensures that conversation history is accurately captured, while `LLMContextSummarizer` provides the necessary tools to scale conversations over time without exceeding model constraints. Sources: [src/pipecat/processors/aggregators/llm\_response\_universal.py](src/pipecat/processors/aggregators/llm\_response\_universal.py), [src/pipecat/processors/aggregators/llm\_context\_summarizer.py](src/pipecat/processors/aggregators/llm\_context\_summarizer.py)
