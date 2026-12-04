---
title: "Telephony & Serializers"
wiki_page_id: "telephony-serializers"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/serializers/twilio.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/serializers/twilio.py)
- [src/pipecat/serializers/vonage.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/serializers/vonage.py)
- [src/pipecat/serializers/asterisk.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/serializers/asterisk.py)
- [src/pipecat/serializers/base_serializer.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/serializers/base_serializer.py)
- [AGENTS.md](https://github.com/pipecat-ai/pipecat/blob/main/AGENTS.md)
- [README.md](https://github.com/pipecat-ai/pipecat/blob/main/README.md)
- [COMMUNITY_INTEGRATIONS.md](https://github.com/pipecat-ai/pipecat/blob/main/COMMUNITY_INTEGRATIONS.md)
</details>

# Telephony & Serializers

Telephony in Pipecat enables AI agents to interact with traditional phone systems via providers like Twilio, Vonage, and Telnyx. The framework uses **Serializers** to bridge the gap between Pipecat's internal frame-based architecture and the specific wire protocols (usually WebSockets) required by telephony providers. Sources: [README.md:129](README.md#L129), [AGENTS.md:104](AGENTS.md#L104)

Serializers convert audio and control signals—such as DTMF (Dual-Tone Multi-Frequency) tones—into provider-specific formats like μ-law or A-law. This allows developers to build bots that answer calls, handle keypad input, and respond with low-latency audio. Sources: [AGENTS.md:104](AGENTS.md#L104), [COMMUNITY_INTEGRATIONS.md:126](COMMUNITY_INTEGRATIONS.md#L126)

## Architecture and Data Flow

Pipecat telephony integration relies on a WebSocket transport (e.g., `FastAPIWebsocketTransport`) paired with a specific `FrameSerializer`. The transport handles the network connection, while the serializer manages data translation. Sources: [AGENTS.md:104](AGENTS.md#L104), [COMMUNITY_INTEGRATIONS.md:126](COMMUNITY_INTEGRATIONS.md#L126)

### Data Processing Flow

1.  **Ingress**: The telephony provider sends a WebSocket message containing encoded audio (e.g., base64 μ-law). The serializer's `deserialize()` method converts this into an internal `AudioRawFrame` or `InputDTMFFrame`.
2.  **Processing**: Frames flow through the Pipecat pipeline (STT, LLM, TTS).
3.  **Egress**: When the bot responds, the pipeline pushes a `TTSAudioRawFrame`. The serializer's `serialize()` method encodes this audio into the provider's expected format (e.g., a Twilio "media" message) for transmission back to the caller.

Sources: [src/pipecat/serializers/base_serializer.py](src/pipecat/serializers/base_serializer.py), [src/pipecat/serializers/twilio.py:100-140](src/pipecat/serializers/twilio.py#L100-L140), [COMMUNITY_INTEGRATIONS.md:131-135](COMMUNITY_INTEGRATIONS.md#L131-L135)

### Telephony Data Flow Diagram

The following diagram illustrates how a serializer facilitates communication between an external telephony provider and the internal Pipecat pipeline.

```mermaid
flowchart TD
    Provider[Telephony Provider] <--> WS[WebSocket Transport]
    WS <--> Serializer[Frame Serializer]
    Serializer <--> Pipeline[Pipecat Pipeline]
    
    subgraph Serializer Logic
        direction TB
        D[deserialize: Bytes to Frames]
        S[serialize: Frames to Bytes]
    end
```

Sources: [src/pipecat/serializers/base_serializer.py](src/pipecat/serializers/base_serializer.py), [AGENTS.md:104](AGENTS.md#L104)

## Core Components

### Base Serializer
The `FrameSerializer` is an abstract base class that defines the interface for all telephony integrations. It requires the implementation of two primary methods:
- `serialize(frame)`: Converts a Pipecat frame into a string or bytes for the network.
- `deserialize(data)`: Converts incoming network data into Pipecat frames.

Sources: [src/pipecat/serializers/base_serializer.py:20-40](src/pipecat/serializers/base_serializer.py#L20-L40), [AGENTS.md:104](AGENTS.md#L104)

### Supported Providers
Pipecat includes several built-in serializers for major telephony platforms:

| Provider | Serializer Class | Description |
| :--- | :--- | :--- |
| **Twilio** | `TwilioFrameSerializer` | Supports Twilio Media Streams with μ-law encoding and DTMF events. |
| **Vonage** | `VonageFrameSerializer` | Handles Vonage Voice API WebSocket connects with L16 audio. |
| **Asterisk** | `AsteriskFrameSerializer` | Integrated for AudioSocket connections to Asterisk PBX systems. |
| **Telnyx** | `TelnyxFrameSerializer` | Serializes for Telnyx Media Streams. |

Sources: [src/pipecat/serializers/twilio.py](src/pipecat/serializers/twilio.py), [src/pipecat/serializers/vonage.py](src/pipecat/serializers/vonage.py), [src/pipecat/serializers/asterisk.py](src/pipecat/serializers/asterisk.py), [AGENTS.md:104](AGENTS.md#L104)

## DTMF Handling

Dual-Tone Multi-Frequency (DTMF) allows bots to receive keypad input from users. Telephony serializers must map provider-specific digits to the Pipecat `InputDTMFFrame`. Sources: [COMMUNITY_INTEGRATIONS.md:144-148](COMMUNITY_INTEGRATIONS.md#L144-L148)

### Keypad Mapping Logic
Serializers use a standard set of valid keypad entries: `0-9`, `*`, `#`, and `A-D`. If a provider sends an invalid character, the serializer must handle it gracefully (typically by returning `None`). Sources: [COMMUNITY_INTEGRATIONS.md:146-148](COMMUNITY_INTEGRATIONS.md#L146-L148)

```python
# Example: Twilio DTMF deserialization
if msg["event"] == "dtmf":
    digit = msg["dtmf"]["digit"]
    return [InputDTMFFrame(digit=digit)]
```

Sources: [src/pipecat/serializers/twilio.py:118-120](src/pipecat/serializers/twilio.py#L118-L120)

## Implementation Details: Twilio

The `TwilioFrameSerializer` handles the Twilio Media Stream protocol. It specifically manages the "start", "media", and "mark" events required for proper audio synchronization and playback control. Sources: [src/pipecat/serializers/twilio.py:44-140](src/pipecat/serializers/twilio.py#L44-L140)

### Twilio Event Sequence
Twilio interactions follow a strict state-based message exchange:

```mermaid
sequenceDiagram
    participant T as Twilio
    participant S as TwilioFrameSerializer
    participant P as Pipeline
    
    T->>S: "start" (Session Metadata)
    Note over S: Stores streamSid
    T->>S: "media" (Audio Payload)
    S->>P: AudioRawFrame
    P->>S: TTSAudioRawFrame
    S->>T: "media" (Encoded Audio)
    P->>S: EndFrame
    S->>T: "mark" (Flush Signal)
```

Sources: [src/pipecat/serializers/twilio.py:65-140](src/pipecat/serializers/twilio.py#L65-L140)

### Hang-up Functionality
Telephony integrations should include a mechanism to terminate calls using the provider's native API. This is typically implemented as a utility function using `aiohttp` to send a POST request to the provider's end-call endpoint. Sources: [COMMUNITY_INTEGRATIONS.md:143](COMMUNITY_INTEGRATIONS.md#L143)

## Summary
Telephony and Serializers form the critical I/O layer for voice-based AI bots in Pipecat. By abstracting provider-specific logic into `FrameSerializer` implementations, the framework maintains a consistent internal pipeline while supporting diverse protocols like μ-law and L16. This architecture enables features such as keypad navigation (DTMF) and graceful call termination across multiple telephony platforms. Sources: [AGENTS.md:104](AGENTS.md#L104), [COMMUNITY_INTEGRATIONS.md:144](COMMUNITY_INTEGRATIONS.md#L144)
