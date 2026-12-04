---
title: "Speech-to-Text (STT) Services"
wiki_page_id: "stt-services"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/pipecat-ai/pipecat/blob/main/README.md)
- [AGENTS.md](https://github.com/pipecat-ai/pipecat/blob/main/AGENTS.md)
- [COMMUNITY_INTEGRATIONS.md](https://github.com/pipecat-ai/pipecat/blob/main/COMMUNITY_INTEGRATIONS.md)
- [src/pipecat/cli/generators/project.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/cli/generators/project.py)
- [examples/multi-worker/ui-worker/document-review/bot.py](https://github.com/pipecat-ai/pipecat/blob/main/examples/multi-worker/ui-worker/document-review/bot.py)
- [pyproject.toml](https://github.com/pipecat-ai/pipecat/blob/main/pyproject.toml)
</details>

# Speech-to-Text (STT) Services

Speech-to-Text (STT) services in Pipecat provide the transcription layer for real-time voice and multimodal AI agents. These services process incoming audio streams from transports and convert them into text frames that the rest of the pipeline, such as Large Language Models (LLMs), can consume. The framework supports a wide range of providers including Deepgram, AssemblyAI, Google, and Whisper, utilizing a frame-based architecture to handle both interim and final transcriptions.

STT services function as `FrameProcessors` within a [Pipeline](#architecture). They receive `AudioRawFrames` downstream from an input transport, perform inference via provider SDKs or WebSockets, and push `TranscriptionFrames` further downstream. This architecture allows for low-latency interactions by supporting streaming interim results, which are essential for features like interruption handling and real-time responsiveness.

Sources: [README.md:144-150](README.md#L144-L150), [AGENTS.md:14-25](AGENTS.md#L14-L25), [COMMUNITY_INTEGRATIONS.md:104-106](COMMUNITY_INTEGRATIONS.md#L104-L106)

## Service Architecture and Hierarchy

STT services are organized into a class hierarchy based on how they interact with external providers. This structure ensures that common logic for transcription handling, confidence filtering, and frame generation is reused across different integrations.

### Core STT Classes

| Class Name | Description |
| :--- | :--- |
| `STTService` | The base class for all STT integrations. Defines the standard interface for processing audio and pushing transcripts. |
| `WebsocketSTTService` | Extends `STTService` for services requiring direct WebSocket management. Includes automatic reconnection and keepalive support. |
| `SegmentedSTTService` | Used for file-based or chunk-based services where audio is processed in segments rather than a continuous stream. |

Sources: [AGENTS.md:46-52](AGENTS.md#L46-L52), [COMMUNITY_INTEGRATIONS.md:89-106](COMMUNITY_INTEGRATIONS.md#L89-L106)

The following diagram illustrates the relationship between the base STT classes and specific provider implementations:

```mermaid
classDiagram
    class FrameProcessor
    class AIService
    class STTService
    class WebsocketSTTService
    class SegmentedSTTService

    FrameProcessor <|-- AIService
    AIService <|-- STTService
    STTService <|-- WebsocketSTTService
    STTService <|-- SegmentedSTTService
    
    STTService <|-- DeepgramSTTService
    WebsocketSTTService <|-- CartesiaSTTService
    SegmentedSTTService <|-- NvidiaSTTService

    note for STTService "Base class for audio-to-text"
    note for WebsocketSTTService "Handles WS lifecycle"
```

Sources: [AGENTS.md:46-52](AGENTS.md#L46-L52), [COMMUNITY_INTEGRATIONS.md:89-106](COMMUNITY_INTEGRATIONS.md#L89-L106)

## Data Flow and Frame Types

STT services act as a bridge between raw audio data and structured text. They consume audio frames and emit transcription frames.

### Input and Output Frames

*  **Input:** `AudioRawFrame` containing high-frequency audio data from the transport.
*  **Interim Output:** `InterimTranscriptionFrame` containing partial text as the user is still speaking.
*  **Final Output:** `TranscriptionFrame` containing the finalized text after a pause or end-of-speech detection.

Sources: [AGENTS.md:18-22](AGENTS.md#L18-L22), [COMMUNITY_INTEGRATIONS.md:104-106](COMMUNITY_INTEGRATIONS.md#L104-L106)

### Processing Pipeline

When an STT service is active in a "Cascade" mode (STT → LLM → TTS), it typically follows this flow:

```mermaid
flowchart TD
    A[Transport Input] -->|AudioRawFrame| B[STT Service]
    B -->|InterimTranscriptionFrame| C[User Aggregator]
    B -->|TranscriptionFrame| C
    C -->|LLMContextFrame| D[LLM Service]
    D -->|LLMTextFrame| E[TTS Service]
    E -->|AudioRawFrame| F[Transport Output]
```

Sources: [AGENTS.md:14-25](AGENTS.md#L14-L25), [examples/multi-worker/ui-worker/document-review/bot.py:276-285](examples/multi-worker/ui-worker/document-review/bot.py#L276-L285)

## Service Configuration and Settings

STT services use a `Settings` dataclass to manage runtime-updatable parameters. This allows the pipeline to change models or languages mid-session without re-initializing the entire service.

### STTSettings Parameters

Every STT service exposes a `Settings` object that includes:
*  **model:** The specific provider model to use (e.g., `nova-2`).
*  **language:** The BCP-47 language code for transcription.
*  **confidence_threshold:** A filter that discards transcripts with low confidence (typically recommended > 50%).

Sources: [COMMUNITY_INTEGRATIONS.md:175-195](COMMUNITY_INTEGRATIONS.md#L175-L195), [COMMUNITY_INTEGRATIONS.md:106-107](COMMUNITY_INTEGRATIONS.md#L106-L107)

### Service Metadata

STT services can broadcast an `STTMetadataFrame` during the start phase. This frame informs other processors about:
*  **service_name:** The name of the provider.
*  **ttfs_p99_latency:** The 99th-percentile time from end-of-speech to final transcript, used by turn strategies to tune timing.
*  **user_turn_strategies:** Recommendations for how the user aggregator should detect when speech starts or stops.

Sources: [COMMUNITY_INTEGRATIONS.md:270-290](COMMUNITY_INTEGRATIONS.md#L270-L290)

## Implementation Example

Developers implement specific STT services by overriding the base class and decorating transcription handlers with `@traced_stt` for observability.

```python
class DeepgramSTTService(STTService):
    def __init__(self, api_key: str, **kwargs):
        super().__init__(**kwargs)
        self._api_key = api_key

    @traced_stt
    async def _handle_transcription(self, transcript, is_final, language):
        if is_final:
            await self.push_frame(TranscriptionFrame(transcript, language))
        else:
            await self.push_frame(InterimTranscriptionFrame(transcript, language))
```

Sources: [COMMUNITY_INTEGRATIONS.md:95-98](COMMUNITY_INTEGRATIONS.md#L95-L98), [COMMUNITY_INTEGRATIONS.md:330-335](COMMUNITY_INTEGRATIONS.md#L330-L335)

## Dependencies and Installation

STT capabilities are often provided as optional extras in the `pipecat-ai` package to keep the core installation lightweight.

| Service | Dependency Extra |
| :--- | :--- |
| Deepgram | `pipecat-ai[deepgram]` |
| AssemblyAI | `pipecat-ai[assemblyai]` |
| Google Cloud | `pipecat-ai[google]` |
| Whisper (Local) | `pipecat-ai[whisper]` |
| Groq (Whisper) | `pipecat-ai[groq]` |

Sources: [pyproject.toml:79-115](pyproject.toml#L79-L115), [README.md:195-200](README.md#L195-L200)

Speech-to-Text services represent a critical entry point for user interaction in Pipecat. By standardizing the transcription output into `TranscriptionFrames`, the framework enables seamless integration with various LLM providers and complex conversation flows.
