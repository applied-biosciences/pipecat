---
title: "Building Custom AI Services"
wiki_page_id: "custom-services"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [COMMUNITY\_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)
- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
</details>

# Building Custom AI Services

Custom AI services allow you to extend Pipecat by integrating third-party providers or proprietary models into the framework's pipeline architecture. You build these services by subclassing base classes like `AIService`, `STTService`, `LLMService`, or `TTSService`. These services act as `FrameProcessors` that consume data frames, perform AI operations, and push resulting frames downstream to other components.

The framework supports over 60 existing provider integrations, including Speech-to-Text (STT), Large Language Models (LLM), and Text-to-Speech (TTS). Developers are encouraged to maintain community integrations in separate repositories following the `pipecat-{vendor}` naming convention to ensure discoverability.

Sources: [README.md:104-135](README.md#L104-L135), [COMMUNITY_INTEGRATIONS.md:1-20](COMMUNITY_INTEGRATIONS.md#L1-L20), [AGENTS.md:16-18](AGENTS.md#L16-L18)

## Service Architecture and Base Classes

Pipecat provides specialized base classes for different AI modalities. Each base class handles common boilerplate, such as metric generation and frame routing.

### Core Service Hierarchy

```mermaid
classDiagram
    class FrameProcessor {
        <<interface>>
        +process_frame(frame)
        +push_frame(frame)
    }
    class AIService {
        +start(frame)
        +stop(frame)
        +cleanup()
    }
    class STTService {
        +can_generate_metrics()
    }
    class LLMService {
        +_process_context(context)
    }
    class TTSService {
        +run_tts(text)
    }

    FrameProcessor <|-- AIService
    AIService <|-- STTService
    AIService <|-- LLMService
    AIService <|-- TTSService
    STTService <|-- WebsocketSTTService
    TTSService <|-- WebsocketTTSService
```

The diagram shows the inheritance structure where specialized AI services extend the core `FrameProcessor` logic.

| Base Class | Purpose | Typical Implementation |
| :--- | :--- | :--- |
| `STTService` | Speech-to-Text | Processes audio frames and pushes `TranscriptionFrames`. |
| `LLMService` | Language Models | Processes `LLMContext` and generates text or tool calls. |
| `TTSService` | Text-to-Speech | Processes text and generates `TTSAudioRawFrame` objects. |
| `VisionService` | Image Analysis | Processes `UserImageRawFrame` to yield analysis results. |
| `ImageGenService` | Image Generation | Implements `run_image_gen` to return an `AsyncGenerator`. |

Sources: [COMMUNITY_INTEGRATIONS.md:79-158](COMMUNITY_INTEGRATIONS.md#L79-L158), [AGENTS.md:16-18](AGENTS.md#L16-L18)

## Implementing LLM Services

LLM services must manage conversation context and follow a specific frame sequence for streaming responses. They use adapters to convert Pipecat's universal `LLMContext` into provider-specific formats.

### Frame Sequence Requirements
When generating a response, the service must yield frames in this exact order:
1. `LLMFullResponseStartFrame`: Signals the beginning of a response.
2. `LLMTextFrame`: Contains the actual content tokens (streamed).
3. `LLMFullResponseEndFrame`: Signals the completion of the response.

If the model supports reasoning, you should also emit `LLMThoughtStartFrame`, `LLMThoughtTextFrame`, and `LLMThoughtEndFrame`.

Sources: [COMMUNITY_INTEGRATIONS.md:112-132](COMMUNITY_INTEGRATIONS.md#L112-L132)

### LLM Adapters
Non-OpenAI compatible services must implement a subclass of `BaseLLMAdapter`. The adapter handles:
- `get_llm_invocation_params`: Extracting parameters from the context.
- `to_provider_tools_format`: Converting standard tool schemas to the provider's format.
- `get_messages_for_logging`: Formatting messages for debug logs.

Sources: [COMMUNITY_INTEGRATIONS.md:104-110](COMMUNITY_INTEGRATIONS.md#L104-L110)

## Service Settings and Configuration

AI services use a `Settings` dataclass to manage runtime-updatable configuration. This separates static initialization parameters (like API keys) from dynamic knobs (like temperature or voice ID).

### Defining Settings
You should extend the modality-specific settings class (e.g., `LLMSettings`, `TTSSettings`) and add service-specific fields. Use `NOT_GIVEN` as the default for optional fields to facilitate delta updates.

```python
@dataclass
class MyTTSSettings(TTSSettings):
    speaking_rate: float | None = field(default_factory=lambda: NOT_GIVEN)
```

### Applying Updates
Services react to runtime changes via `*UpdateSettingsFrame`. You must override `_update_settings` to apply these changes, often requiring a reconnection if the provider does not support in-place configuration changes.

Sources: [COMMUNITY_INTEGRATIONS.md:189-250](COMMUNITY_INTEGRATIONS.md#L189-L250)

## Processor Lifecycle Management

Custom services must implement lifecycle hooks to manage resources correctly. Pipecat distinguishes between framework-driven hooks (guaranteed) and frame-driven hooks (skippable).

### Lifecycle Hook Responsibilities

```mermaid
flowchart TD
    Setup[setup: Guaranteed] --> Start[start: Frame-driven]
    Start --> Run[process_frame]
    Run --> Stop[stop: EndFrame]
    Run --> Cancel[cancel: CancelFrame]
    Stop --> Cleanup[cleanup: Guaranteed]
    Cancel --> Cleanup
```

The flowchart illustrates that `setup` and `cleanup` are the only hooks guaranteed to execute on every exit path.

- **`setup()`**: Acquire resources that do not depend on pipeline configuration.
- **`start(StartFrame)`**: Initialize connections using configuration from the `StartFrame` (e.g., sample rate).
- **`cleanup()`**: Release all resources (sockets, tasks, files). This must be idempotent.
- **`cancel(CancelFrame)`**: Perform prompt, time-sensitive teardown (e.g., stopping active audio output) before the queue drains.

Sources: [COMMUNITY_INTEGRATIONS.md:289-340](COMMUNITY_INTEGRATIONS.md#L289-L340)

## Metrics and Tracing

To participate in Pipecat's observability features, services should enable metrics and use tracing decorators.

1. **Enable Metrics**: Override `can_generate_metrics()` to return `True`.
2. **Apply Decorators**: Use `@traced_stt`, `@traced_llm`, or `@traced_tts` on the primary processing methods (e.g., `_process_context` or `run_tts`).
3. **Error Handling**: Use `await self.push_error(msg, exception, fatal=False)` to notify the pipeline of failures without necessarily terminating the entire process.

Sources: [COMMUNITY_INTEGRATIONS.md:179-187](COMMUNITY_INTEGRATIONS.md#L179-L187), [COMMUNITY_INTEGRATIONS.md:387-393](COMMUNITY_INTEGRATIONS.md#L387-L393), [AGENTS.md:73-75](AGENTS.md#L73-L75)

## Implementation Checklist

When building a new community integration, ensure the following requirements are met:
- Use `aiohttp` for all REST-based communication to avoid extra dependencies.
- Handle idle timeouts with keepalives for WebSocket connections.
- Push `InterimTranscriptionFrames` and `TranscriptionFrames` in STT services.
- Provide a `Foundational example` (single-file bot) in the repository.
- Follow Google-style docstring conventions.

Sources: [COMMUNITY_INTEGRATIONS.md:21-45](COMMUNITY_INTEGRATIONS.md#L21-L45), [CONTRIBUTING.md:118-120](CONTRIBUTING.md#L118-L120), [COMMUNITY_INTEGRATIONS.md:395-397](COMMUNITY_INTEGRATIONS.md#L395-L397)

## Summary

Building custom AI services in Pipecat requires subclassing modality-specific base classes and adhering to the frame-based processing model. By implementing standardized lifecycle hooks, runtime settings, and proper frame sequences, you ensure your service integrates seamlessly with transports and other pipeline processors. Accurate resource management in `cleanup()` and the use of tracing decorators are critical for maintaining pipeline stability and observability.
