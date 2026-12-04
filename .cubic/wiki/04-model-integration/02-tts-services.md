---
title: "Text-to-Speech (TTS) Services"
wiki_page_id: "tts-services"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/services/tts_service.py](src/pipecat/services/tts_service.py)
- [src/pipecat/services/cartesia/tts.py](src/pipecat/services/cartesia/tts.py)
- [src/pipecat/services/elevenlabs/tts.py](src/pipecat/services/elevenlabs/tts.py)
- [src/pipecat/services/azure/tts.py](src/pipecat/services/azure/tts.py)
- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
</details>

# Text-to-Speech (TTS) Services

Text-to-Speech (TTS) services in Pipecat convert textual data into synthesized audio streams. These services integrate with various AI providers to facilitate real-time voice interactions within conversational pipelines. TTS components function as specialized `FrameProcessors` that ingest text-based frames and produce audio-raw frames for output transports.

Pipecat supports a modular architecture for TTS, allowing developers to switch between providers such as Cartesia, ElevenLabs, Azure, and OpenAI by utilizing standardized base classes and frame types.
Sources: [README.md](README.md), [src/pipecat/services/tts_service.py](src/pipecat/services/tts_service.py)

## Core Architecture

The TTS system relies on a hierarchy of base classes that define how text is processed and how audio is yielded. All TTS services extend the `TTSService` class, which provides the fundamental logic for handling `TextFrame` and `LLMTextFrame` objects within a pipeline.

### Service Hierarchy

```mermaid
classDiagram
    class AIService {
        <<abstract>>
    }
    class TTSService {
        <<abstract>>
        +run_tts(text)
    }
    class WebsocketTTSService {
        <<abstract>>
    }
    class CartesiaTTSService
    class ElevenLabsTTSService
    class AzureTTSService

    AIService <|-- TTSService
    TTSService <|-- WebsocketTTSService
    TTSService <|-- AzureTTSService
    WebsocketTTSService <|-- CartesiaTTSService
    WebsocketTTSService <|-- ElevenLabsTTSService
```

This diagram illustrates the inheritance structure of TTS services, highlighting the distinction between standard and WebSocket-based streaming services.
Sources: [src/pipecat/services/tts_service.py:34-45](src/pipecat/services/tts_service.py#L34-L45), [src/pipecat/services/cartesia/tts.py](src/pipecat/services/cartesia/tts.py), [src/pipecat/services/elevenlabs/tts.py](src/pipecat/services/elevenlabs/tts.py), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Data Flow and Frame Processing

TTS services operate within a frame-based pipeline. When a `TextFrame` or `LLMTextFrame` arrives at a TTS processor, the service converts the text to speech and pushes `TTSAudioRawFrame` objects downstream.

### Processing Logic
1. **Reception**: The service receives a text-containing frame via `process_frame`.
2. **Synthesis**: The service invokes the provider-specific API (e.g., via WebSocket or HTTP) through the `run_tts` method.
3. **Output**: The service yields audio frames (`TTSAudioRawFrame`) containing the synthesized PCM data and text frames (`TTSTextFrame`) containing the original text.
4. **Metrics**: If enabled, services track Time-to-First-Byte (TTFB) and processing duration using `MetricsData`.

Sources: [src/pipecat/services/tts_service.py:112-140](src/pipecat/services/tts_service.py#L112-L140), [AGENTS.md](AGENTS.md), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

### TTS Sequence Diagram

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant TTS as TTS Service
    participant API as Provider API
    participant T as Transport

    P->>TTS: LLMTextFrame("Hello")
    activate TTS
    TTS->>API: Request Synthesis
    API-->>TTS: Audio Stream (Chunks)
    loop For each chunk
        TTS->>T: TTSAudioRawFrame(audio)
    end
    TTS->>P: LLMFullResponseEndFrame
    deactivate TTS
```

This sequence shows how a text frame is processed into a stream of audio frames sent to the transport.
Sources: [src/pipecat/services/tts_service.py:157-190](src/pipecat/services/tts_service.py#L157-L190), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Service Configurations and Settings

Every TTS service exposes a `Settings` dataclass for managing runtime-updatable parameters like voice IDs and models.

### Common TTS Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `model` | `str` | The specific synthesis model to use (e.g., "sonic-english"). |
| `voice` | `str` | The Voice ID or name provided by the service. |
| `language` | `str` | The language code for synthesis. |
| `sample_rate` | `int` | Output audio sample rate in Hz. |

Sources: [src/pipecat/services/tts_service.py:48-65](src/pipecat/services/tts_service.py#L48-L65), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

### Provider-Specific Implementations

*  **Cartesia**: Uses `WebsocketTTSService` for low-latency streaming. It supports `context_id` for managing synthesis sessions.
*  **ElevenLabs**: Implements `WebsocketTTSService` and handles specific frame serialization for ElevenLabs' real-time API.
*  **Azure**: Utilizes the Azure Cognitive Services Speech SDK for synthesis, supporting both standard and neural voices.

Sources: [src/pipecat/services/cartesia/tts.py](src/pipecat/services/cartesia/tts.py), [src/pipecat/services/elevenlabs/tts.py](src/pipecat/services/elevenlabs/tts.py), [src/pipecat/services/azure/tts.py](src/pipecat/services/azure/tts.py)

## Implementation Details

### Handling Sample Rates
Sample rates are typically initialized during the `start()` method from the `StartFrame` provided by the pipeline. This ensures the TTS output matches the pipeline's expected audio format.

```python
async def start(self, frame: StartFrame):
    await super().start(frame)
    self._settings.output_sample_rate = self.sample_rate
    await self._connect()
```

Sources: [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md), [src/pipecat/services/tts_service.py:145-155](src/pipecat/services/tts_service.py#L145-L155)

### Runtime Updates
TTS services handle `TTSUpdateSettingsFrame` to change parameters mid-session. The `_update_settings` method applies changes to the service's internal state, often requiring a reconnection to the provider API.
Sources: [src/pipecat/services/tts_service.py:195-210](src/pipecat/services/tts_service.py#L195-L210), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Summary
TTS Services in Pipecat provide a flexible interface for real-time speech synthesis. By abstracting provider-specific logic into `TTSService` and `WebsocketTTSService`, the framework enables low-latency audio generation with consistent frame handling across different AI providers. This architecture is essential for building responsive voice assistants that can interrupt and react to user input effectively.
