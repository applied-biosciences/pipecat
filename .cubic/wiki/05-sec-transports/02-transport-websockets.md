---
title: "WebSocket & Local Transports"
wiki_page_id: "transport-websockets"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/transports/websocket/server.py](src/pipecat/transports/websocket/server.py)
- [src/pipecat/transports/websocket/fastapi.py](src/pipecat/transports/websocket/fastapi.py)
- [src/pipecat/transports/local/audio.py](src/pipecat/transports/local/audio.py)
- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)

</details>

# WebSocket & Local Transports

Pipecat uses transports to manage external I/O layers, allowing AI agents to communicate over different protocols and hardware interfaces. Transports function as specialized FrameProcessors that handle the entry and exit of data in a pipeline, such as audio, video, and control signals.

WebSocket and Local transports represent two primary integration methods. WebSocket transports allow agents to communicate with web clients or telephony providers (like Twilio or Telnyx) using structured messages. Local transports interface directly with system hardware, such as microphones and speakers, primarily for development and local testing.

Sources: [README.md:16-18](README.md#L16-L18), [AGENTS.md:32-37](AGENTS.md#L32-L37), [src/pipecat/cli/agent_templates/AGENTS.md:92-105](src/pipecat/cli/agent_templates/AGENTS.md#L92-L105)

## WebSocket Transports

WebSocket transports allow real-time, bidirectional communication between a Pipecat agent and a remote client. They utilize **Serializers** to convert Pipecat internal `Frame` objects into wire formats suitable for transmission.

### FastAPI WebSocket Transport
The `FastAPIWebsocketTransport` integrates Pipecat with FastAPI applications. It is frequently used for telephony integrations where a provider sends a stream of audio over a WebSocket. This transport requires a `FrameSerializer` (e.g., Twilio, Plivo, or Protobuf) to handle provider-specific protocols and audio encodings like μ-law.

Sources: [AGENTS.md:52-57](AGENTS.md#L52-L57), [src/pipecat/cli/agent_templates/AGENTS.md:95-97](src/pipecat/cli/agent_templates/AGENTS.md#L95-L97)

### WebSocket Server Transport
The `WebsocketServerTransport` implements a standalone WebSocket server. It allows clients to connect directly to the agent without requiring a separate web framework.

### WebSocket Data Flow
Communication follows a structured flow where incoming wire data is deserialized into frames for the pipeline, and outgoing frames are serialized for the wire.

```mermaid
flowchart TD
    Client[Remote Client] <-->|Wire Data| Serializer[Frame Serializer]
    Serializer <-->|Pipecat Frames| WS_Transport[WebSocket Transport]
    WS_Transport <-->|Downstream/Upstream| Pipeline[Processing Pipeline]
```

The diagram shows the relationship between the remote client, the serialization layer, and the internal Pipecat pipeline.
Sources: [AGENTS.md:20-25](AGENTS.md#L20-L25), [AGENTS.md:52-57](AGENTS.md#L52-L57)

## Local Audio Transport

The `LocalAudioTransport` enables an agent to use the host machine's physical audio hardware. It uses the `pyaudio` library to capture input from a microphone and output audio to speakers. This transport is the primary tool for testing voice agents locally without network latency or cloud service requirements.

Sources: [pyproject.toml:144](pyproject.toml#L144), [examples/README.md:12-14](examples/README.md#L12-L14), [src/pipecat/cli/agent_templates/AGENTS.md:107-111](src/pipecat/cli/agent_templates/AGENTS.md#L107-L111)

### Key Components of Local Transport
*  **Input**: Captures raw audio buffers from the system microphone.
*  **Output**: Playbacks `TTSAudioRawFrame` data through system speakers.
*  **System Dependencies**: Requires `portaudio` to be installed on the host operating system to function.

Sources: [examples/README.md:12-14](examples/README.md#L12-L14), [AGENTS.md:32-37](AGENTS.md#L32-L37)

## Transport Configuration and Features

Transports are configured using specific parameters defined in Pydantic models. These parameters control behavior such as audio sampling rates, serialization types, and network settings.

### Configuration Parameters
| Transport Type | Parameter Class | Key Options |
| :--- | :--- | :--- |
| **FastAPI WebSocket** | `FastAPIWebsocketParams` | `serializer`, `audio_out_enabled`, `add_rtvi_metadata` |
| **Local Audio** | `LocalAudioTransportParams` | `sample_rate`, `channels` |
| **WebRTC** | `TransportParams` | `api_url`, `token` |

Sources: [AGENTS.md:123-128](AGENTS.md#L123-L128), [src/pipecat/cli/agent_templates/AGENTS.md:315-325](src/pipecat/cli/agent_templates/AGENTS.md#L315-L325)

### Frame Management and Interruptions
Transports participate in the pipeline's interruption logic. When a user "barges in" (detected via VAD or turn strategies), an `InterruptionFrame` is broadcast. Transports respond by clearing internal buffers to stop pending audio output immediately.

```mermaid
sequenceDiagram
    participant User as User/Client
    participant Trans as Transport
    participant Pipe as Pipeline
    User->>Trans: Audio Input
    Trans->>Pipe: UserStartedSpeakingFrame
    Note over Pipe: Interruption Triggered
    Pipe-->>Trans: InterruptionFrame
    Note right of Trans: Clear Outgoing Audio Buffers
    Pipe->>Trans: New Response Frames
    Trans-->>User: Audio Output
```

This sequence illustrates how a transport handles a user interruption to maintain natural turn-taking.
Sources: [AGENTS.md:85-91](AGENTS.md#L85-L91), [src/pipecat/cli/agent_templates/AGENTS.md:213-221](src/pipecat/cli/agent_templates/AGENTS.md#L213-L221)

## Implementation Patterns

When implementing or using these transports, developers follow specific lifecycle and data patterns:

1.  **Serialization**: For WebSocket transports, you must provide a serializer that matches the client's expected format (e.g., `ProtobufFrameSerializer` for web clients).
2.  **Lifecycle**: Transports must be initialized within the `PipelineWorker`. The `WorkerRunner` manages the overall execution and graceful shutdown of these components.
3.  **Real-time Requirements**: Audio transports typically require fixed sample rates (often 16kHz or 24kHz) to maintain compatibility with AI services like STT and TTS.

Sources: [AGENTS.md:46-51](AGENTS.md#L46-L51), [src/pipecat/cli/agent_templates/AGENTS.md:139-145](src/pipecat/cli/agent_templates/AGENTS.md#L139-L145), [src/pipecat/cli/agent_templates/AGENTS.md:154-162](src/pipecat/cli/agent_templates/AGENTS.md#L154-L162)

WebSocket and Local transports provide the essential connectivity for Pipecat agents, bridging the gap between internal frame-based logic and external audio/data streams. While WebSockets enable scalable cloud and telephony deployments, Local transports facilitate rapid local development and testing.
