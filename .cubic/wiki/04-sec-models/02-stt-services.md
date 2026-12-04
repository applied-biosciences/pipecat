---
title: "Speech-to-Text (STT) Services"
wiki_page_id: "stt-services"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
- [src/pipecat/cli/agent_templates/GETTING_STARTED.md](src/pipecat/cli/agent_templates/GETTING_STARTED.md)
</details>

# Speech-to-Text (STT) Services

Speech-to-Text (STT) services in Pipecat provide the capability to transcribe real-time audio streams into text frames. These services act as the primary input layer in a voice-first conversational pipeline, enabling AI agents to process human speech. Pipecat supports over 20 different STT providers, ranging from cloud-based SDKs to local streaming implementations.

STT services function as [FrameProcessors](#frame-based-pipeline-processing) that receive audio frames from a transport and output transcription frames to be consumed by Large Language Models (LLMs). The framework manages transcription states, including interim results for low-latency feedback and final results for context aggregation.

Sources: [README.md:99-105](README.md#L99-L105), [AGENTS.md:32-35](AGENTS.md#L32-L35)

## Architecture and Integration Patterns

Pipecat categorizes STT services into three primary implementation patterns based on how they interact with provider APIs. This modular architecture allows the framework to support diverse connection methods while maintaining a consistent interface for the pipeline.

### Integration Categories

| Pattern | Base Class | Description |
| :--- | :--- | :--- |
| **Websocket-based** | `WebsocketSTTService` | Used for services requiring manual websocket management, providing built-in reconnection and keepalives. |
| **SDK-based** | `STTService` | Used for providers that offer a Python SDK to manage streaming connections internally. |
| **File/Segmented** | `SegmentedSTTService` | Used for services that process discrete audio segments rather than continuous streams. |

Sources: [COMMUNITY_INTEGRATIONS.md:65-92](COMMUNITY_INTEGRATIONS.md#L65-L92)

### Data Flow Logic
STT services receive raw audio data and emit two types of transcription frames:
1. **InterimTranscriptionFrame**: Contains partial, real-time results as the user is speaking.
2. **TranscriptionFrame**: Contains the final, stable text once a phrase is completed.

Services are encouraged to filter transcriptions for confidence values greater than 50% to ensure accuracy.

Sources: [COMMUNITY_INTEGRATIONS.md:94-98](COMMUNITY_INTEGRATIONS.md#L94-L98)

```mermaid
flowchart TD
    A[Transport Audio Input] --> B[STT Service]
    B --> C{Result Type?}
    C -- Partial --> D[InterimTranscriptionFrame]
    C -- Final --> E[TranscriptionFrame]
    D --> F[UI/Feedback Layer]
    E --> G[LLM Context Aggregator]
```

The diagram above shows how audio data flows from transport through the STT service to become text frames for different pipeline components.
Sources: [AGENTS.md:105-115](AGENTS.md#L105-L115), [COMMUNITY_INTEGRATIONS.md:94-98](COMMUNITY_INTEGRATIONS.md#L94-L98)

## Supported Providers

Pipecat integrates with a wide variety of industry-standard STT providers. These can be enabled by installing specific extras during project setup.

| Provider | Extra Name | Implementation Type |
| :--- | :--- | :--- |
| **Deepgram** | `deepgram` | SDK-based Streaming |
| **Google** | `google` | SDK-based Streaming |
| **Cartesia** | `cartesia` | Websocket-based |
| **OpenAI (Whisper)** | `openai` | API-based |
| **AssemblyAI** | `assemblyai` | Cloud API |
| **Soniox** | `soniox` | High-fidelity STT |
| **Moonshine** | `moonshine` | Local (Offline) |

Sources: [README.md:126-126](README.md#L126), [pyproject.toml:98-150](pyproject.toml#L98-L150)

## Service Configuration

STT services use a `Settings` dataclass for runtime-updatable parameters. This allows the pipeline to change models or languages mid-session without re-initializing the entire service.

### Runtime Updateable Settings
- **Model**: The specific transcription model to use (e.g., "nova-2").
- **Language**: The BCP-47 language code for transcription (e.g., "en-US").
- **Transcription Knobs**: Service-specific tuning parameters like profanity filters or punctuation settings.

Sources: [COMMUNITY_INTEGRATIONS.md:214-230](COMMUNITY_INTEGRATIONS.md#L214-L230)

### Service Metadata
STT services can broadcast an `STTMetadataFrame` to auto-configure other pipeline components. This frame includes metrics like `ttfs_p99_latency` (time from end-of-speech to final transcript), which helps [User Turn Strategies](AGENTS.md#user-turn-strategies) tune their timing.

Sources: [COMMUNITY_INTEGRATIONS.md:300-315](COMMUNITY_INTEGRATIONS.md#L300-L315)

## Development and Testing

The Pipecat CLI provides tools for scaffolding and testing STT integrations. Developers can use the headless eval harness to verify transcription behavior without live audio calls.

### Scaffolding with the CLI
You can initialize a project with a specific STT provider using the `--stt` flag:

```bash
pipecat init . --transport smallwebrtc --stt deepgram_stt --llm openai_llm --tts cartesia_tts --eval
```

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:22-26](src/pipecat/cli/agent_templates/AGENTS.md#L22-L26)

### Behavioral Evals
The eval harness allows you to play scripted user turns and check how the STT service handles them.
- **Text Mode**: Bypasses STT for fast logic testing.
- **Audio Mode**: Uses local models like Moonshine to synthesize audio, exercising the real STT and VAD (Voice Activity Detection) round trip.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:145-165](src/pipecat/cli/agent_templates/AGENTS.md#L145-L165)

```mermaid
sequenceDiagram
    participant User as "User/Eval Harness"
    participant STT as "STT Service"
    participant VAD as "VAD Analyzer"
    participant LLM as "LLM Provider"
    
    User->>VAD: Audio Stream
    VAD->>STT: UserStartedSpeakingFrame
    User->>STT: Raw Audio Data
    STT-->>User: InterimTranscriptionFrame
    VAD->>STT: UserStoppedSpeakingFrame
    STT-->>LLM: TranscriptionFrame
```

This sequence illustrates the interaction between VAD and STT during a typical user turn.
Sources: [AGENTS.md:118-125](AGENTS.md#L118-L125), [COMMUNITY_INTEGRATIONS.md:94-98](COMMUNITY_INTEGRATIONS.md#L94-L98)

## Summary
STT Services are the entry point for voice interaction in Pipecat. They convert audio into structured text frames while providing metadata for turn-taking and latency optimization. By supporting various implementation patterns (Websocket, SDK, Segmented), Pipecat ensures compatibility with most modern AI transcription providers.
