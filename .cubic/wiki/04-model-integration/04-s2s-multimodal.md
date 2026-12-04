---
title: "Realtime Speech-to-Speech (S2S)"
wiki_page_id: "s2s-multimodal"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/services/openai/realtime/llm.py](src/pipecat/services/openai/realtime/llm.py)
- [src/pipecat/services/google/gemini\_live/llm.py](src/pipecat/services/google/gemini_live/llm.py)
- [src/pipecat/services/aws/nova\_sonic/llm.py](src/pipecat/services/aws/nova_sonic/llm.py)
- [README.md](README.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [AGENTS.md](AGENTS.md)
</details>

# Realtime Speech-to-Speech (S2S)

Realtime Speech-to-Speech (S2S) represents a pipeline configuration where a single multimodal service handles both speech recognition (STT) and speech synthesis (TTS) internally. This mode reduces latency by removing the need for separate STT and TTS components in the cascade, allowing for direct audio-to-audio interaction with a Large Language Model (LLM).

In a Pipecat pipeline, S2S services consume raw audio frames directly from the transport and produce audio output frames. This bypasses traditional text-based intermediate steps for turn-taking, although the system still maintains an `LLMContext` for tracking conversation history and supporting tool calls.

Sources: [README.md:143-149](README.md#L143-L149), [src/pipecat/cli/agent_templates/AGENTS.md:213-221](src/pipecat/cli/agent_templates/AGENTS.md#L213-L221)

## Architectural Overview

The S2S architecture simplifies the traditional voice loop. Instead of the STT → LLM → TTS cascade, the S2S service acts as a unified multimodal processor.

### Data Flow Comparison

The following diagram illustrates the difference between a standard cascade pipeline and a Realtime S2S pipeline.

```mermaid
flowchart TD
    subgraph Cascade_Mode[Cascade Mode]
        T_IN1[Transport Input] --> STT[STT Service]
        STT --> U_AGG1[User Aggregator]
        U_AGG1 --> LLM1[LLM Service]
        LLM1 --> TTS[TTS Service]
        TTS --> T_OUT1[Transport Output]
        T_OUT1 --> A_AGG1[Assistant Aggregator]
    end

    subgraph S2S_Mode[Realtime S2S Mode]
        T_IN2[Transport Input] --> U_AGG2[User Aggregator]
        U_AGG2 --> S2S[S2S LLM Service]
        S2S --> T_OUT2[Transport Output]
        T_OUT2 --> A_AGG2[Assistant Aggregator]
    end
```

The Realtime S2S pipeline removes STT and TTS processors because the S2S service handles audio input and output internally.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:204-221](src/pipecat/cli/agent_templates/AGENTS.md#L204-L221), [AGENTS.md:139-146](AGENTS.md#L139-L146)

### Context Aggregation in S2S

Even in S2S mode, context aggregators are required. The **Assistant Aggregator** is positioned after the `transport.output()` to record what the service actually produced. When using S2S services, the `LLMContext` auto-enables realtime mode via metadata flags.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:213-221](src/pipecat/cli/agent_templates/AGENTS.md#L213-L221), [COMMUNITY_INTEGRATIONS.md:329-331](COMMUNITY_INTEGRATIONS.md#L329-L331)

## Supported S2S Services

Pipecat integrates several provider-specific S2S implementations, each utilizing internal websocket or SDK connections to manage audio streaming.

| Service | Category | Implementation File |
| :--- | :--- | :--- |
| **OpenAI Realtime** | Speech-to-Speech | `src/pipecat/services/openai/realtime/llm.py` |
| **Gemini Multimodal Live** | Speech-to-Speech | `src/pipecat/services/google/gemini_live/llm.py` |
| **AWS Nova Sonic** | Speech-to-Speech | `src/pipecat/services/aws/nova_sonic/llm.py` |

Sources: [README.md:143-149](README.md#L143-L149)

### Service Metadata and Turn Detection

S2S services often describe themselves to the pipeline via `service_metadata_frame()`. This allows the pipeline to auto-configure. For example, a service that performs internal end-of-turn detection returns `ExternalUserTurnStrategies`, instructing the `LLMUserAggregator` to defer to the service's own frames instead of running local VAD.

Sources: [COMMUNITY_INTEGRATIONS.md:313-324](COMMUNITY_INTEGRATIONS.md#L313-L324), [src/pipecat/services/openai/realtime/llm.py:465-472](src/pipecat/services/openai/realtime/llm.py#L465-L472)

## Implementation Details

### Frame Handling
S2S services process various frame types to manage conversation state and multimodal input.

*  **Audio Inputs**: Services receive `AudioRawFrame` or `TTSAudioRawFrame` and transmit them to the provider.
*  **System Instructions**: Handled via `LLMContextFrame` or `LLMUpdateSettingsFrame`.
*  **Interruption**: Services monitor for server-side interruption events (like `input_audio_buffer.cleared` in OpenAI) and broadcast an `InterruptionFrame` to clear the pipeline.

Sources: [src/pipecat/services/openai/realtime/llm.py:408-415](src/pipecat/services/openai/realtime/llm.py#L408-L415), [src/pipecat/services/google/gemini_live/llm.py:430-440](src/pipecat/services/google/gemini_live/llm.py#L430-L440)

### Connection Management
Because S2S services are highly stateful, they manage complex websocket lifecycles.

```mermaid
sequenceDiagram
    participant P as PipelineWorker
    participant S as S2S Service
    participant API as Provider API (WS)

    P->>S: setup()
    S->>API: Connect Websocket
    API-->>S: session.created / setup_complete
    P->>S: process_frame(AudioRawFrame)
    S->>API: Send Audio Binary
    API-->>S: response.audio.delta
    S->>P: push_frame(TTSAudioRawFrame)
    API-->>S: input_audio_buffer.speech_started
    S->>P: broadcast_interruption()
```

S2S services manage the websocket connection and translate provider-specific events (like speech detection) into Pipecat frames.
Sources: [src/pipecat/services/openai/realtime/llm.py:770-800](src/pipecat/services/openai/realtime/llm.py#L770-L800), [src/pipecat/services/google/gemini_live/llm.py:350-380](src/pipecat/services/google/gemini_live/llm.py#L350-L380)

## Configuration Options

S2S services utilize a `Settings` dataclass for runtime configuration. Common parameters across these services include:

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `model` | `str` | The specific multimodal model identifier. |
| `voice` | `str` | The voice ID for speech synthesis output. |
| `instructions` | `str` | System instructions for the model. |
| `input_audio_format` | `str` | Encoding format for input (e.g., `pcm16`). |
| `turn_detection` | `dict` | Configuration for server-side VAD/turn taking. |

Sources: [src/pipecat/services/openai/realtime/llm.py:65-105](src/pipecat/services/openai/realtime/llm.py#L65-L105), [src/pipecat/services/google/gemini_live/llm.py:57-79](src/pipecat/services/google/gemini_live/llm.py#L57-L79)

### Code Example: OpenAI Realtime Setup

The following snippet demonstrates how the `OpenAILiveLLMService` (OpenAI Realtime) is initialized with its specific settings.

```python
# src/pipecat/services/openai/realtime/llm.py

class OpenAILiveLLMService(LLMService):
    def __init__(
        self,
        *,
        api_key: str,
        model: str = "gpt-4o-realtime-preview-2024-10-01",
        settings: Optional[Settings] = None,
        **kwargs
    ):
        # Default settings for the realtime session
        default_settings = self.Settings(
            model=model,
            voice="alloy",
            input_audio_format="pcm16",
            output_audio_format="pcm16",
            modalities=["text", "audio"],
        )
        if settings:
            default_settings.apply_update(settings)
        super().__init__(settings=default_settings, **kwargs)
```

Sources: [src/pipecat/services/openai/realtime/llm.py:276-305](src/pipecat/services/openai/realtime/llm.py#L276-L305)

## Conclusion
Realtime Speech-to-Speech (S2S) services are a core component for building ultra-low latency voice agents in Pipecat. By integrating STT and TTS into the LLM logic, these services simplify pipeline structures while maintaining compatibility with Pipecat's frame-based processing and context management systems.
