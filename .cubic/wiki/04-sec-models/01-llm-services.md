---
title: "LLM & Text Completion Services"
wiki_page_id: "llm-services"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/services/llm_service.py](src/pipecat/services/llm_service.py)
- [src/pipecat/services/openai/llm.py](src/pipecat/services/openai/llm.py)
- [src/pipecat/services/anthropic/llm.py](src/pipecat/services/anthropic/llm.py)
- [src/pipecat/adapters/base_llm_adapter.py](src/pipecat/adapters/base_llm_adapter.py)
- [AGENTS.md](AGENTS.md)
- [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)
</details>

# LLM & Text Completion Services

LLM & Text Completion Services provide the core reasoning and text generation capabilities within the Pipecat framework. These services process conversational context—accumulated as a sequence of messages—to generate streaming text responses, thought frames for reasoning models, and function-calling signals.

The architecture uses a provider-agnostic `LLMService` base class and a specialized `BaseLLMAdapter` system. This allows the framework to normalize different provider formats (e.g., OpenAI, Anthropic, Gemini) into a standard internal representation used by the pipeline.

## Architecture and Data Flow

Pipecat processes LLM interactions through a frame-based pipeline. Data enters the service as an `LLMContextFrame`, which contains the full conversation history. The service then uses an adapter to translate this context into provider-specific payloads.

```mermaid
flowchart TD
    A[LLMContextFrame] --> B[LLMService]
    B --> C{Adapter}
    C --> D[Provider Format]
    D --> E[API Request]
    E --> F[Provider Stream]
    F --> G[LLMFullResponseStartFrame]
    F --> H[LLMTextFrame / LLMThoughtFrame]
    F --> I[LLMFullResponseEndFrame]
    G --> J[Downstream Processors]
    H --> J
    I --> J
```

This diagram shows the flow of a context frame through the service, its translation via an adapter, and the resulting stream of specialized frames.
Sources: [AGENTS.md](AGENTS.md), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

### Frame Sequence Requirements
To maintain pipeline consistency, LLM services must emit frames in a specific order:
1.  **LLMFullResponseStartFrame**: Signals the beginning of a new generated response.
2.  **LLMThoughtFrame** (Optional): Contains chain-of-thought or reasoning tokens for compatible models.
3.  **LLMTextFrame**: Contains the actual content tokens of the response.
4.  **LLMFullResponseEndFrame**: Signals the completion of the response.
Sources: [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Core Components

### LLMService Base Class
The `LLMService` is the primary interface for all text generation integrations. It manages service metadata, metrics tracking, and the processing of context frames.

*  **`_process_context(context)`**: The central abstract method implemented by specific providers. It takes an `LLMContext` object and manages the API lifecycle.
*  **`service_metadata_frame()`**: Provides information to the pipeline about service capabilities, such as whether it is a realtime (speech-to-speech) service.
Sources: [src/pipecat/services/llm_service.py:72-108](src/pipecat/services/llm_service.py#L72-L108), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

### LLM Adapters
Adapters decouple the pipeline's universal context representation from specific provider requirements. Every `LLMService` points to an `adapter_class` attribute.

| Method | Description |
| :--- | :--- |
| `get_llm_invocation_params` | Extracts provider-specific parameters from the universal context. |
| `to_provider_tools_format` | Converts standard tool schemas into the provider's specific format. |
| `get_messages_for_logging` | Formats the conversation history for internal logging and debugging. |
Sources: [src/pipecat/adapters/base_llm_adapter.py:22-54](src/pipecat/adapters/base_llm_adapter.py#L22-L54), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Function Calling and Tools
Pipecat automates tool registration for LLM services. Methods marked with the `@tool` decorator on an `LLMWorker` are automatically collected.

```mermaid
sequenceDiagram
    participant LLM as LLMService
    participant Adapter as BaseLLMAdapter
    participant API as Provider API
    LLM->>Adapter: to_provider_tools_format(tools_schema)
    Adapter-->>LLM: Provider-specific tools JSON
    LLM->>API: Request with tools
    API-->>LLM: Function Call Signal
    Note over LLM: Emit FunctionCallFrame
```

This sequence shows how tool schemas are adapted and sent to providers to enable function calling.
Sources: [AGENTS.md](AGENTS.md), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Configuration and Settings
LLM services use Pydantic-based `InputParams` for initialization and `LLMSettings` for runtime updates.

### Common LLM Parameters
| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `model` | `str` | Required | The specific model identifier (e.g., "gpt-4o"). |
| `system_instruction` | `str` | `None` | Persistent identity or rules for the bot. |
| `temperature` | `float` | `NOT_GIVEN` | Controls randomness in generation. |
| `max_tokens` | `int` | `NOT_GIVEN` | Maximum length of the generated response. |
Sources: [src/pipecat/services/openai/llm.py](src/pipecat/services/openai/llm.py), [src/pipecat/services/anthropic/llm.py](src/pipecat/services/anthropic/llm.py), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Implementation Patterns

### OpenAI-Compatible Services
Many providers utilize the OpenAI SDK format. These services often subclass `OpenAILLMService` to inherit standard streaming and tool handling logic.
Sources: [src/pipecat/services/openai/llm.py](src/pipecat/services/openai/llm.py), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

### Reasoning Models
For models supporting extended thinking, services emit `LLMThoughtStartFrame`, `LLMThoughtTextFrame`, and `LLMThoughtEndFrame`. This allows the pipeline (or UI workers) to distinguish between the model's internal reasoning and its external response.
Sources: [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Summary
LLM & Text Completion Services act as the "brain" of a Pipecat agent. By utilizing a standardized frame sequence and an extensible adapter system, the framework supports a wide range of providers while ensuring that downstream components (like TTS or UI workers) receive consistent data formats. This modularity allows developers to switch between providers—or even switch providers mid-conversation—without restructuring the main application logic.
