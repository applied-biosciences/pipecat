---
title: "Telephony Serializers"
wiki_page_id: "telephony-serializers"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/serializers/base_serializer.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/serializers/base_serializer.py)
- [src/pipecat/serializers/twilio.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/serializers/twilio.py)
- [src/pipecat/serializers/vonage.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/serializers/vonage.py)
- [src/pipecat/serializers/telnyx.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/serializers/telnyx.py)
- [AGENTS.md](https://github.com/pipecat-ai/pipecat/blob/main/AGENTS.md)
- [COMMUNITY_INTEGRATIONS.md](https://github.com/pipecat-ai/pipecat/blob/main/COMMUNITY_INTEGRATIONS.md)

</details>

# Telephony Serializers

Telephony Serializers are specialized components that convert Pipecat frames to and from the wire formats required by telephony providers. These providers typically use WebSocket connections to exchange MediaStreams, requiring specific protocols for audio encoding (such as μ-law) and metadata handling. Sources: [AGENTS.md](AGENTS.md), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

Within a Pipecat pipeline, serializers act as the bridge between a `FastAPIWebsocketTransport` and the telephony provider's specific API. They handle the conversion of raw audio data into provider-specific JSON messages and deserialize incoming telephony events—including Dual-Tone Multi-Frequency (DTMF) tones—into internal Pipecat frames. Sources: [AGENTS.md](AGENTS.md), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Architecture and Base Implementation

All telephony serializers inherit from a base `FrameSerializer` class. This abstract base defines the contract for serializing downstream frames for the provider and deserializing upstream messages from the provider. Sources: [src/pipecat/serializers/base_serializer.py:12-32](src/pipecat/serializers/base_serializer.py#L12-L32)

### Data Flow Overview

The following diagram illustrates how the serializer manages data between the Pipecat transport layer and the external telephony provider.

```mermaid
flowchart TD
    subgraph Pipecat_Pipeline
        A[FastAPI Transport]
    end
    subgraph Serializer_Logic
        B[Deserialize Message]
        C[Serialize Frame]
    end
    subgraph Telephony_Provider
        D[WebSocket MediaStream]
    end

    D -- JSON/Audio --> B
    B -- InputAudioFrame --> A
    B -- InputDTMFFrame --> A
    A -- AudioRawFrame --> C
    C -- JSON/Audio --> D
```

The serializer handles bidirectional conversion of audio and control signals. Sources: [src/pipecat/serializers/base_serializer.py](src/pipecat/serializers/base_serializer.py), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

### Key Classes and Methods

| Component | Description |
| :--- | :--- |
| `FrameSerializer` | Abstract base class for all serialization logic. |
| `serialize()` | Converts a Pipecat `Frame` into a string or bytes for transmission. |
| `deserialize()` | Converts raw data received from a WebSocket into a Pipecat `Frame`. |

Sources: [src/pipecat/serializers/base_serializer.py:12-32](src/pipecat/serializers/base_serializer.py#L12-L32)

## Provider-Specific Serializers

Pipecat includes built-in support for major telephony platforms. Each implementation handles specific message structures, such as Twilio's "media" events or Telnyx's "media" packets. Sources: [AGENTS.md](AGENTS.md)

### Twilio Serializer

The `TwilioFrameSerializer` manages the Twilio Media Streams protocol. It expects a "stream_sid" to route audio correctly and handles μ-law audio encoding. Sources: [src/pipecat/serializers/twilio.py:16-104](src/pipecat/serializers/twilio.py#L16-L104)

- **Audio Handling**: It base64 encodes/decodes 8000Hz μ-law audio.
- **DTMF Support**: It deserializes Twilio "dtmf" messages into `InputDTMFFrame` using the `KeypadEntry` enum.
- **Session Control**: It tracks the `stream_sid` from the initial "start" message to include in subsequent "media" messages.

Sources: [src/pipecat/serializers/twilio.py:44-91](src/pipecat/serializers/twilio.py#L44-L91)

### Telnyx Serializer

The `TelnyxFrameSerializer` implements the Telnyx WebRTC/WebSocket media protocol. Sources: [src/pipecat/serializers/telnyx.py:16-103](src/pipecat/serializers/telnyx.py#L16-L103)

```mermaid
sequenceDiagram
    participant T as Telnyx Provider
    participant S as TelnyxFrameSerializer
    participant P as Pipecat Transport
    
    T->>S: WebSocket "media" message (base64 audio)
    S->>P: InputAudioFrame
    Note right of P: Pipeline Processing
    P->>S: AudioRawFrame
    S->>T: WebSocket "media" message
```

The sequence shows the standard audio exchange for Telnyx. Sources: [src/pipecat/serializers/telnyx.py:53-91](src/pipecat/serializers/telnyx.py#L53-L91)

### Vonage Serializer

The `VonageFrameSerializer` handles the Vonage Voice API WebSocket integration. Unlike Twilio or Telnyx which primarily use JSON wrappers for audio, Vonage can send raw binary audio data over the WebSocket. Sources: [src/pipecat/serializers/vonage.py:12-42](src/pipecat/serializers/vonage.py#L12-L42)

## DTMF Handling

Telephony serializers convert keypad entries into `InputDTMFFrame` objects. These frames use the `KeypadEntry` enum to represent digits 0-9, the star (*), and the pound (#) symbols. Sources: [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md), [src/pipecat/serializers/twilio.py:84-91](src/pipecat/serializers/twilio.py#L84-L91)

### DTMF Deserialization Logic

When a provider sends a DTMF event, the serializer:
1. Identifies the "dtmf" or "keypad" event type in the JSON payload.
2. Extracts the digit string.
3. Maps the string to a `KeypadEntry` value.
4. Yields an `InputDTMFFrame`.

Sources: [src/pipecat/serializers/twilio.py:84-91](src/pipecat/serializers/twilio.py#L84-L91), [src/pipecat/serializers/telnyx.py:82-90](src/pipecat/serializers/telnyx.py#L82-L90)

## Implementation Requirements for Custom Serializers

When creating a new telephony serializer, several technical requirements must be met to ensure compatibility with Pipecat transports. Sources: [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

*  **Audio Encoding**: Most telephony systems require 8-bit μ-law (PCMU) audio at an 8000Hz sample rate.
*  **Hang-up Functionality**: Serializers should support triggering a hang-up using the provider's native REST API, typically via `aiohttp`.
*  **Graceful Degradation**: Deserializers must handle invalid DTMF digits or unexpected message types by returning `None` rather than raising exceptions.
*  **Start/Stop Events**: Implementations must handle provider-specific "start" and "stop" lifecycle messages to manage internal state like session IDs.

Sources: [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md), [src/pipecat/serializers/twilio.py:44-60](src/pipecat/serializers/twilio.py#L44-L60)

## Conclusion

Telephony Serializers provide the necessary translation layer to bring real-time voice AI to traditional phone networks. By abstracting provider-specific JSON structures and audio encodings, they allow the core Pipecat pipeline to remain modality-agnostic while interacting with services like Twilio, Telnyx, and Vonage.
