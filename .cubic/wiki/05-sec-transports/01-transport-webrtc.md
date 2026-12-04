---
title: "WebRTC Transports"
wiki_page_id: "transport-webrtc"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/transports/daily/transport.py](src/pipecat/transports/daily/transport.py)
- [src/pipecat/transports/livekit/transport.py](src/pipecat/transports/livekit/transport.py)
- [src/pipecat/transports/smallwebrtc/transport.py](src/pipecat/transports/smallwebrtc/transport.py)
- [README.md](README.md)
- [src/pipecat/runner/run.py](src/pipecat/runner/run.py)
- [AGENTS.md](AGENTS.md)
</details>

# WebRTC Transports

WebRTC Transports in Pipecat provide the external I/O layer for real-time voice and multimodal AI agents. These transports function as specialized frame processors that interface with WebRTC-based communication platforms to handle audio and video data streams. Sources: [README.md:120-125](README.md#L120-L125), [AGENTS.md:52-54](AGENTS.md#L52-L54)

The framework supports multiple WebRTC implementations, including Daily, LiveKit, and a built-in SmallWebRTCTransport for local development and direct peer-to-peer connections. Each transport encapsulates the complexities of signaling, stream synchronization, and participant management, exposing a unified interface to the Pipecat pipeline. Sources: [src/pipecat/runner/run.py:27-38](src/pipecat/runner/run.py#L27-L38), [README.md:144-149](README.md#L144-L149)

## Architecture and Core Components

WebRTC transports inherit from `BaseTransport`, `BaseInputTransport`, and `BaseOutputTransport`. They are integrated into the pipeline to receive frames from AI services (like TTS or Image Generation) and push them to the external network, while simultaneously converting incoming network audio/video into frames for the pipeline. Sources: [AGENTS.md:52-54](AGENTS.md#L52-L54)

### Transport Lifecycle and Data Flow

The lifecycle of a WebRTC transport involves initialization, connection to a room or peer, and the continuous exchange of frames. The `PipelineWorker` sends a `StartFrame` to trigger the activation of these processors. Sources: [AGENTS.md:59-62](AGENTS.md#L59-L62)

```mermaid
flowchart TD
    subgraph Pipeline
        Input[Transport Input] --> STT[STT Service]
        STT --> LLM[LLM Service]
        LLM --> TTS[TTS Service]
        TTS --> Output[Transport Output]
    end
    
    Remote[Remote Participant] <-->|WebRTC Stream| Input
    Output <-->|WebRTC Stream| Remote
```

The diagram shows the bidirectional flow between a remote participant and the Pipecat pipeline through transport input and output components. Sources: [src/pipecat/cli/agent_templates/AGENTS.md:278-288](src/pipecat/cli/agent_templates/AGENTS.md#L278-L288)

## Supported WebRTC Implementations

### Daily Transport
The Daily transport interfaces with the Daily.co WebRTC platform. It manages room URLs and meeting tokens to join sessions as a participant. It supports advanced features like PSTN/SIP integration and cloud-based noise cancellation (Krisp). Sources: [src/pipecat/runner/run.py:27-28](src/pipecat/runner/run.py#L27-L28), [src/pipecat/cli/agent_templates/AGENTS.md:255-260](src/pipecat/cli/agent_templates/AGENTS.md#L255-L260)

### LiveKit Transport
The LiveKit transport connects to LiveKit SFU (Selective Forwarding Unit) instances. It handles participant tracking and media track subscriptions natively within the LiveKit ecosystem. Sources: [README.md:144-149](README.md#L144-L149), [AGENTS.md:104](AGENTS.md#L104)

### SmallWebRTC Transport
Designed for local development and lightweight implementations, `SmallWebRTCTransport` provides a built-in browser test UI. It allows developers to test telephony or web bots locally without external infrastructure. Sources: [src/pipecat/runner/run.py:205-210](src/pipecat/runner/run.py#L205-L210), [src/pipecat/cli/agent_templates/AGENTS.md:238-241](src/pipecat/cli/agent_templates/AGENTS.md#L238-L241)

## Configuration and Parameters

Transports are configured using Pydantic `BaseModel` classes for parameters. This ensures type safety and validation when initializing the transport layer. Sources: [AGENTS.md:129-135](AGENTS.md#L129-L135)

| Parameter Type | Transport | Description |
| :--- | :--- | :--- |
| `DailyParams` | Daily | Configures room URL, tokens, and Daily-specific media settings. |
| `TransportParams` | SmallWebRTC | General parameters for local WebRTC peer connections. |
| `EvalTransportParams` | Eval | Special parameters for headless behavioral evaluation. |

Sources: [src/pipecat/runner/run.py:596-610](src/pipecat/runner/run.py#L596-L610), [src/pipecat/cli/agent_templates/AGENTS.md:468-472](src/pipecat/cli/agent_templates/AGENTS.md#L468-L472)

## Integration Patterns

### Multi-Transport Support
The Pipecat development runner can host multiple transports simultaneously. A single bot entry point can detect the incoming transport type and configure the pipeline accordingly. Sources: [src/pipecat/runner/run.py:41-55](src/pipecat/runner/run.py#L41-L55)

```mermaid
sequenceDiagram
    participant Client as Client Application
    participant Runner as Dev Runner
    participant Bot as Bot Module
    participant WebRTC as WebRTC Transport

    Client->>Runner: POST /start (transport: "webrtc")
    Runner-->>Client: 200 OK (sessionId)
    Client->>Runner: POST /api/offer (SDP)
    Runner->>Bot: bot(runner_args)
    Bot->>WebRTC: Initialize(runner_args)
    WebRTC-->>Client: SDP Answer
```

The sequence diagram illustrates how the development runner orchestrates the initial WebRTC handshake and spawns the bot instance. Sources: [src/pipecat/runner/run.py:465-490](src/pipecat/runner/run.py#L465-L490), [src/pipecat/runner/run.py:560-580](src/pipecat/runner/run.py#L560-L580)

### Behavioral Evaluation
The `EvalTransport` is a specialized WebRTC-compatible transport used for headless testing. It acts as an RTVI (Real-Time Voice Interface) client, allowing the `pipecat eval` harness to drive scripted turns through the bot's pipeline without a browser or live audio device. Sources: [src/pipecat/cli/agent_templates/AGENTS.md:454-465](src/pipecat/cli/agent_templates/AGENTS.md#L454-L465), [AGENTS.md:148-155](AGENTS.md#L148-L155)

## Conclusion
WebRTC Transports serve as the critical bridge between AI logic and real-time human interaction. By abstracting provider-specific signaling into the Pipecat Frame system, they allow developers to build multimodal agents that are portable across different communication platforms like Daily and LiveKit, while maintaining robust local development workflows. Sources: [src/pipecat/runner/run.py:20-25](src/pipecat/runner/run.py#L20-L25), [AGENTS.md:52-54](AGENTS.md#L52-L54)
