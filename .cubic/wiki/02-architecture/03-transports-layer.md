---
title: "Transports I/O Layer"
wiki_page_id: "transports-layer"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/transports/base_transport.py](src/pipecat/transports/base_transport.py)
- [src/pipecat/transports/daily/transport.py](src/pipecat/transports/daily/transport.py)
- [src/pipecat/transports/livekit/transport.py](src/pipecat/transports/livekit/transport.py)
- [src/pipecat/transports/websocket/server.py](src/pipecat/transports/websocket/server.py)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
- [README.md](README.md)
</details>

# Transports I/O Layer

The Transports I/O Layer acts as the external interface for Pipecat pipelines, facilitating the exchange of data frames between the internal processing logic and external communication channels. Transports function as specialized **FrameProcessors** that handle the serialization and transmission of audio, video, and control data. They bridge the gap between high-level AI services and low-level communication protocols like WebRTC and WebSockets.

Sources: [AGENTS.md:29-32](AGENTS.md#L29-L32), [README.md:144-150](README.md#L144-L150)

## Architecture and Base Classes

Transports are organized around a base interface that defines how data enters and exits the pipeline. The system uses a hierarchical class structure to separate input and output concerns while providing a unified transport interface for applications.

### Core Components

| Class | Description |
| :--- | :--- |
| `BaseTransport` | The top-level abstract class providing access to input and output transport components. |
| `BaseInputTransport` | Handles incoming data from external sources and pushes it into the pipeline as Frames. |
| `BaseOutputTransport` | Receives Frames from the pipeline and transmits them to external recipients. |

Sources: [src/pipecat/transports/base_transport.py:17-21, 35-40, 68-73](src/pipecat/transports/base_transport.py#L17-L21)

### Transport Data Flow
The following diagram illustrates how the Transport layer sits at the edges of a Pipecat pipeline, managing the conversion between external protocols and internal Frames.

```mermaid
flowchart TD
    Ext[External Source/Sink] <--> InOut[Transport Layer]
    subgraph Pipeline
        InOut --> InProc[Input Processor]
        InProc --> LLM[LLM / AI Services]
        LLM --> OutProc[Output Processor]
        OutProc --> InOut
    end
```

Transports interface directly with external sources (like WebRTC peers or WebSocket clients) and feed data into the pipeline via an input processor while simultaneously acting as the sink for output frames.
Sources: [AGENTS.md:23-28](AGENTS.md#L23-L28), [AGENTS.md:112-120](AGENTS.md#L112-L120)

## Supported Transport Types

Pipecat provides several built-in transports to support different deployment scenarios, ranging from web-based voice assistants to traditional telephony.

### WebRTC Transports
WebRTC transports provide ultra-low latency audio and video communication suitable for browser-based and mobile applications.

*  **Daily Transport**: Uses the Daily.co WebRTC infrastructure. It supports advanced features like server-side recording, transcription, and Krisp noise cancellation.
*  **LiveKit Transport**: Integrates with the LiveKit WebRTC ecosystem for scalable real-time audio and video.
*  **SmallWebRTCTransport**: A lightweight WebRTC implementation often used for local development and peer-to-peer testing.

Sources: [src/pipecat/transports/daily/transport.py](src/pipecat/transports/daily/transport.py), [src/pipecat/transports/livekit/transport.py](src/pipecat/transports/livekit/transport.py), [src/pipecat/cli/generators/project.py:187-194](src/pipecat/cli/generators/project.py#L187-L194), [README.md:146-148](README.md#L146-L148)

### WebSocket Transports
WebSocket transports are primarily used for telephony integrations and custom client-server protocols.

*  **FastAPI WebSocket Transport**: Acts as a server endpoint that receives provider-specific protocols (e.g., Twilio, Telnyx).
*  **WebSocket Server Transport**: A generic WebSocket implementation for custom real-time data streaming.

Sources: [src/pipecat/transports/websocket/server.py](src/pipecat/transports/websocket/server.py), [src/pipecat/cli/generators/project.py:657-665](src/pipecat/cli/generators/project.py#L657-L665), [README.md:149](README.md#L149)

## Configuration and Initialization

Transports are typically initialized using a `transport_params` dictionary during project scaffolding or manual setup. The `create_transport` utility factory simplifies this by resolving the correct parameters based on the runtime environment.

### Common Transport Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `audio_in_enabled` | `bool` | Enables the capture and processing of incoming audio. |
| `audio_out_enabled` | `bool` | Enables the transmission of generated audio to the client. |
| `video_in_enabled` | `bool` | Enables the capture of incoming video frames. |
| `video_out_enabled` | `bool` | Enables the transmission of video frames. |
| `camera_out_enabled` | `bool` | Specifically enables camera output for WebRTC clients. |

Sources: [src/pipecat/transports/daily/transport.py:44-52](src/pipecat/transports/daily/transport.py#L44-L52), [src/pipecat/cli/generators/project.py:750-765](src/pipecat/cli/generators/project.py#L750-L765), [examples/flows/podcast_interview.py:62-75](examples/flows/podcast_interview.py#L62-L75)

### Scaffolding Logic
When generating a new bot, the CLI determines which transport classes to import based on user selection. For telephony bots, it combines `FastAPIWebsocketParams` with a specific provider serializer (like Twilio or Telnyx) to handle the wire format.

Sources: [src/pipecat/cli/generators/project.py:350-368](src/pipecat/cli/generators/project.py#L350-L368), [src/pipecat/cli/generators/project.py:840-855](src/pipecat/cli/generators/project.py#L840-L855)

## Frame Handling and Serializers

While WebRTC transports often handle audio/video encoding natively, WebSocket-based transports rely on **Serializers** to convert Frames to and from external wire formats.

### Serializer Sequence
The following sequence diagram shows how a WebSocket transport interacts with a Serializer to process incoming telephony data.

```mermaid
sequenceDiagram
    participant Ext as Telephony Provider
    participant WS as WebSocket Transport
    participant Ser as Serializer
    participant Pipe as Pipeline
    
    Ext->>WS: Audio Payload (u-law/JSON)
    WS->>Ser: deserialize(payload)
    Ser-->>WS: InputAudioRawFrame
    WS->>Pipe: Push Frame Downstream
    Pipe-->>WS: TTSAudioRawFrame
    WS->>Ser: serialize(frame)
    Ser-->>WS: Provider JSON/Binary
    WS->>Ext: Binary Audio Response
```

Serializers handle provider-specific protocols (like Twilio's "media" events) and audio encoding formats like u-law or pcm.
Sources: [AGENTS.md:144-148](AGENTS.md#L144-L148), [src/pipecat/cli/generators/project.py:860-870](src/pipecat/cli/generators/project.py#L860-L870)

## Conclusion

The Transports I/O Layer is the foundation for connectivity in Pipecat. By abstracting communication protocols into standard FrameProcessors, it allows developers to swap between WebRTC for web apps and WebSockets for telephony without changing the core AI logic of their agents. The layer ensures that real-time data flows reliably through the pipeline while maintaining low latency across diverse transport methods.
