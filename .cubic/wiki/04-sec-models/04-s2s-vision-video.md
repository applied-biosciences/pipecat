---
title: "Speech-to-Speech, Vision & Video Avatars"
wiki_page_id: "s2s-vision-video"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/services/openai/realtime/llm.py](src/pipecat/services/openai/realtime/llm.py)
- [src/pipecat/services/google/gemini_live/llm.py](src/pipecat/services/google/gemini_live/llm.py)
- [src/pipecat/services/heygen/video.py](src/pipecat/services/heygen/video.py)
- [src/pipecat/services/moondream/vision.py](src/pipecat/services/moondream/vision.py)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [README.md](README.md)
</details>

# Speech-to-Speech, Vision & Video Avatars

Pipecat provides a unified framework for building real-time multimodal AI agents. These agents utilize **Speech-to-Speech (S2S)** for low-latency voice interactions, **Vision** for image analysis and visual grounding, and **Video Avatars** for lifelike visual representation. This multimodal architecture allows agents to process audio and visual inputs while generating synchronized audio and video outputs.

Sources: [README.md](README.md), [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)

## Speech-to-Speech (S2S) Architecture

Speech-to-Speech services combine Speech-to-Text (STT), Large Language Models (LLM), and Text-to-Speech (TTS) into a single, integrated processing loop. This integration reduces latency by eliminating the need for separate STT and TTS components in the pipeline. In an S2S pipeline, the transport input flows directly into a user context aggregator and then to the S2S service, which generates audio frames for the transport output.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:214-222](src/pipecat/cli/agent_templates/AGENTS.md#L214-L222), [README.md:143-149](README.md#L143-L149)

### S2S Data Flow

The following diagram illustrates the simplified pipeline for Speech-to-Speech services compared to traditional cascade loops.

```mermaid
graph TD
    A[Transport Input] --> B[User Context Aggregator]
    B --> C[S2S LLM Service]
    C --> D[Transport Output]
    D --> E[Assistant Context Aggregator]
    
    subgraph "S2S LLM Service Internal"
    C1[Audio Analysis] --> C2[LLM Inference]
    C2 --> C3[Audio Synthesis]
    end
```

*The S2S service internally handles audio processing and synthesis, bypassing external STT and TTS processors.*
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:214-222](src/pipecat/cli/agent_templates/AGENTS.md#L214-L222)

### Key S2S Services

| Service | Category | Implementation Class |
| :--- | :--- | :--- |
| OpenAI Realtime | S2S | `OpenAIRealtimeLLMService` |
| Gemini Multimodal Live | S2S | `GeminiMultimodalLiveLLMService` |
| AWS Nova Sonic | S2S | (Listed in README) |

Sources: [README.md:144-149](README.md#L144-L149), [src/pipecat/services/openai/realtime/llm.py](src/pipecat/services/openai/realtime/llm.py), [src/pipecat/services/google/gemini_live/llm.py](src/pipecat/services/google/gemini_live/llm.py)

## Vision Services

Vision services allow agents to describe images, detect objects, or perform visual question answering. These services implement the `VisionService` base class and process `UserImageRawFrame` objects. The output sequence for a vision request consists of a `VisionFullResponseStartFrame`, followed by one or more `VisionTextFrame` objects containing the analysis, and concluding with a `VisionFullResponseEndFrame`.

Sources: [src/pipecat/services/moondream/vision.py](src/pipecat/services/moondream/vision.py), [COMMUNITY_INTEGRATIONS.md:210-221](COMMUNITY_INTEGRATIONS.md#L210-L221)

### Vision Processing Flow

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant V as VisionService
    P->>V: UserImageRawFrame
    activate V
    V->>P: VisionFullResponseStartFrame
    loop Analysis
        V->>P: VisionTextFrame (tokens)
    end
    V->>P: VisionFullResponseEndFrame
    deactivate V
```

*Vision services process raw image frames and yield a structured sequence of text frames representing the visual analysis.*
Sources: [src/pipecat/services/moondream/vision.py:53-85](src/pipecat/services/moondream/vision.py#L53-L85), [COMMUNITY_INTEGRATIONS.md:218-221](COMMUNITY_INTEGRATIONS.md#L218-L221)

## Video Avatars

Video avatar integrations provide a visual front-end for AI agents, allowing them to appear as lifelike characters. These services typically interface with WebRTC transports to stream synchronized video alongside generated audio. Services like HeyGen utilize the LiveKit protocol to manage real-time video sessions.

Sources: [src/pipecat/services/heygen/video.py](src/pipecat/services/heygen/video.py), [README.md:158-161](README.md#L158-L161)

### Avatar Service Implementation

The `HeyGenVideoService` manages the connection to avatar providers. It requires an API key and a specific `avatar_id` to initialize the visual representation. The service coordinates with the transport layer to ensure the video stream is correctly mapped to the agent's session.

Sources: [src/pipecat/services/heygen/video.py:34-70](src/pipecat/services/heygen/video.py#L34-L70)

### Supported Video Avatar Providers

| Provider | Service Class | Description |
| :--- | :--- | :--- |
| HeyGen | `HeyGenVideoService` | Real-time interactive avatars via LiveKit. |
| Tavus | (N/A) | Video avatar integration (Daily based). |
| Simli | (N/A) | Visual avatar streaming. |
| LemonSlice | (N/A) | Specialized video transport. |

Sources: [README.md:158-161](README.md#L158-L161), [src/pipecat/services/heygen/video.py](src/pipecat/services/heygen/video.py)

## Service Configuration

Multimodal services are configured through dedicated `Settings` dataclasses. These settings allow for runtime updates (e.g., changing models or visual parameters) via update frames.

### Configuration Options

| Service Type | Key Settings / Parameters | Source File |
| :--- | :--- | :--- |
| **OpenAI Realtime** | `model`, `voice`, `instructions`, `modalities` | `openai/realtime/llm.py` |
| **Gemini Live** | `model`, `voice`, `system_instruction` | `google/gemini_live/llm.py` |
| **Moondream** | `model`, `device` (CPU/GPU) | `moondream/vision.py` |
| **HeyGen** | `api_key`, `avatar_id` | `heygen/video.py` |

Sources: [src/pipecat/services/openai/realtime/llm.py:46-65](src/pipecat/services/openai/realtime/llm.py#L46-L65), [src/pipecat/services/google/gemini_live/llm.py:40-54](src/pipecat/services/google/gemini_live/llm.py#L40-L54), [src/pipecat/services/moondream/vision.py:27-46](src/pipecat/services/moondream/vision.py#L27-L46), [src/pipecat/services/heygen/video.py:34-58](src/pipecat/services/heygen/video.py#L34-L58)

## Summary

The multimodal capabilities of Pipecat enable a seamless transition between audio, text, and visual data. By utilizing Speech-to-Speech services, developers achieve ultra-low latency voice interaction. Vision services provide the agent with environmental awareness through image analysis, while Video Avatars deliver a human-like interface for end-users. These components are orchestrated within the standard Pipecat pipeline using frame-based processing.

Sources: [README.md](README.md), [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
