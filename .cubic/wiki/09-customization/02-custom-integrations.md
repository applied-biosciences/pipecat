---
title: "Creating Custom Service Integrations"
wiki_page_id: "custom-integrations"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [COMMUNITY\_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)
- [AGENTS.md](AGENTS.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [README.md](README.md)
- [src/pipecat/cli/agent\_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [scripts/cli/configs/config\_generator.py](scripts/cli/configs/config_generator.py)
</details>

# Creating Custom Service Integrations

Custom service integrations allow developers to extend Pipecat's capabilities by adding support for new AI providers, including Speech-to-Text (STT), Large Language Models (LLM), Text-to-Speech (TTS), and more. These integrations follow a frame-based architecture where data flows through a pipeline of processors, enabling real-time multimodal interactions.

Pipecat supports community-maintained integrations that reside in separate repositories. This approach enables the ecosystem to grow rapidly while keeping the core framework focused on orchestration and performance. Integrations must follow specific naming conventions, implement standard base classes, and provide foundational examples to ensure compatibility and discoverability within the Pipecat ecosystem.
Sources: [COMMUNITY_INTEGRATIONS.md:1-18](COMMUNITY_INTEGRATIONS.md#L1-L18), [README.md:1-20](README.md#L1-L20)

## Core Architecture and Base Classes

All Pipecat services extend specialized base classes derived from `AIService`. These classes provide the necessary machinery for frame processing, lifecycle management, and metric generation.

### Service Hierarchies
The following diagram illustrates the relationship between the core `FrameProcessor` and specialized AI service types:

```mermaid
classDiagram
    direction BT
    class FrameProcessor {
        +setup()
        +cleanup()
        +process_frame(frame)
    }
    class AIService {
        +start(StartFrame)
        +stop(EndFrame)
        +cancel(CancelFrame)
    }
    class STTService {
        +_handle_transcription()
    }
    class LLMService {
        +_process_context(context)
    }
    class TTSService {
        +run_tts()
    }
    class VisionService {
        +run_vision()
    }
    class ImageGenService {
        +run_image_gen()
    }

    AIService --|> FrameProcessor
    STTService --|> AIService
    LLMService --|> AIService
    TTSService --|> AIService
    VisionService --|> AIService
    ImageGenService --|> AIService
```

This diagram shows the inheritance structure for implementing custom services.
Sources: [COMMUNITY_INTEGRATIONS.md:105-180](COMMUNITY_INTEGRATIONS.md#L105-L180), [AGENTS.md:46-75](AGENTS.md#L46-L75)

### Implementation Patterns by Service Type

| Service Category | Base Class | Key Requirement |
| :--- | :--- | :--- |
| **STT** | `STTService` or `WebsocketSTTService` | Must push `InterimTranscriptionFrames` and `TranscriptionFrames`. |
| **LLM** | `LLMService` or `OpenAILLMService` | Must implement `_process_context(self, context: LLMContext)`. |
| **TTS** | `TTSService` or `WebsocketTTSService` | Must push `TTSAudioRawFrame` and `TTSTextFrame`. |
| **Vision** | `VisionService` | Must implement `run_vision` taking a `UserImageRawFrame`. |
| **Image Gen** | `ImageGenService` | Must implement `run_image_gen` returning an `AsyncGenerator`. |

Sources: [COMMUNITY_INTEGRATIONS.md:105-187](COMMUNITY_INTEGRATIONS.md#L105-L187)

## Service Settings and Configuration

Every AI service exposes a `Settings` dataclass for managing runtime-updatable parameters. This allows the pipeline to modify service behavior mid-session via `UpdateSettingsFrame` objects.

### Settings Dataclass Pattern
A custom service should define a settings class extending `ServiceSettings` (or its subtypes like `LLMSettings`). Fields that can change at runtime belong in `Settings`, while static configurations like API keys remain as `__init__` parameters.

```python
from dataclasses import dataclass, field
from pipecat.services.settings import TTSSettings, NOT_GIVEN

@dataclass
class MyTTSSettings(TTSSettings):
    speaking_rate: float | None = field(default_factory=lambda: NOT_GIVEN)
```

Sources: [COMMUNITY_INTEGRATIONS.md:214-230](COMMUNITY_INTEGRATIONS.md#L214-L230)

### Handling Updates
Services react to changes by overriding `_update_settings`. The implementation must call `super()._update_settings(update)` to apply changes to `self._settings` and return a dictionary of changed fields.

```mermaid
flowchart TD
    A[UpdateSettingsFrame Arrives] --> B[process_frame calls _update_settings]
    B --> C[super()._update_settings applied]
    C --> D{Field Changed?}
    D -- Yes --> E[Perform Side Effects e.g., Reconnect]
    D -- No --> F[Continue Processing]
    E --> G[Return Changed Dict]
```

This flow describes how settings are updated dynamically within a service.
Sources: [COMMUNITY_INTEGRATIONS.md:270-300](COMMUNITY_INTEGRATIONS.md#L270-L300)

## Frame Sequence Requirements

Services must emit specific frame sequences to ensure downstream processors, such as context aggregators, function correctly.

### LLM Response Sequence
1. `LLMFullResponseStartFrame`: Signals the start of a response.
2. `LLMTextFrame`: Contains streamed tokens.
3. `LLMFullResponseEndFrame`: Signals completion.
*Reasoning models should also emit `LLMThought*` frames.*

### Vision and Image Sequence
Vision services must yield:
1. `VisionFullResponseStartFrame`
2. `VisionTextFrame`
3. `VisionFullResponseEndFrame`
Sources: [COMMUNITY_INTEGRATIONS.md:144-180](COMMUNITY_INTEGRATIONS.md#L144-L180)

## Processor Lifecycle Management

Integrations must correctly implement lifecycle hooks to prevent resource leaks.

- **`setup()` / `cleanup()`**: Guaranteed by the framework. Use `setup()` for config-independent resources and `cleanup()` for releasing all resources (sockets, clients, tasks).
- **`start(StartFrame)`**: Use for initialization requiring runtime configuration, such as sample rates.
- **`stop(EndFrame)` / `cancel(CancelFrame)`**: Used for early, time-sensitive teardown like stopping active audio output.

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant S as Service
    P->>S: setup()
    Note over S: Acquire resources
    P->>S: StartFrame
    S->>S: start()
    Note over S: Open Connections
    P->>S: Frame Processing...
    P->>S: EndFrame/CancelFrame
    S->>S: stop()/cancel()
    Note over S: Prompt disconnect
    P->>S: cleanup()
    Note over S: Final resource release
```

This diagram illustrates the order of lifecycle method execution.
Sources: [COMMUNITY_INTEGRATIONS.md:364-445](COMMUNITY_INTEGRATIONS.md#L364-L445)

## Best Practices and Naming

To maintain consistency, community integrations should follow these standards:

- **Naming**: Use `pipecat-{vendor}` for single services and `pipecat-{vendor}-{type}` for specific service types (e.g., `pipecat-deepgram-stt`).
- **HTTP**: Use `aiohttp` for REST communication, as it is a core Pipecat dependency.
- **Tracing**: Decorate key methods with `@traced_stt`, `@traced_llm`, or `@traced_tts`.
- **Metrics**: Enable metrics support by overriding `can_generate_metrics() -> bool`.
- **Error Handling**: Use `await self.push_error(msg)` to notify the pipeline of failures rather than just raising exceptions.
Sources: [COMMUNITY_INTEGRATIONS.md:191-209](COMMUNITY_INTEGRATIONS.md#L191-L209), [COMMUNITY_INTEGRATIONS.md:344-360](COMMUNITY_INTEGRATIONS.md#L344-L360), [COMMUNITY_INTEGRATIONS.md:493-510](COMMUNITY_INTEGRATIONS.md#L493-L510)

## Summary

Creating custom service integrations involves extending Pipecat's base AI service classes, adhering to frame-sequence protocols, and implementing a robust lifecycle for resource management. By utilizing the `Settings` dataclass pattern and standard decorators, developers ensure their services are compatible with Pipecat's real-time, multimodal pipelines. Proper naming and documentation in the community ecosystem allow these services to be easily discovered and utilized by the broader developer community.
