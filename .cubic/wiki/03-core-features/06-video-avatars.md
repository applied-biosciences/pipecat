---
title: "Video & Avatar Integration"
wiki_page_id: "video-avatars"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/services/heygen/video.py](src/pipecat/services/heygen/video.py)
- [src/pipecat/services/tavus/video.py](src/pipecat/services/tavus/video.py)
- [src/pipecat/processors/gstreamer/pipeline_source.py](src/pipecat/processors/gstreamer/pipeline_source.py)
- [README.md](README.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
- [AGENTS.md](AGENTS.md)
</details>

# Video & Avatar Integration

Pipecat provides a framework for integrating real-time video and AI-generated avatars into multimodal conversational pipelines. This system enables agents to interact with users through visual interfaces, using third-party services like HeyGen and Tavus for lip-synced avatars or GStreamer for custom video processing.

The integration architecture uses a frame-based pipeline where video data, metadata, and control signals flow between processors and transports. This allows developers to orchestrate audio and video synchronization, manage avatar states, and deploy multimodal interfaces across various platforms including WebRTC and specialized video processing units.
Sources: [README.md:16-25](README.md#L16-L25), [AGENTS.md:27-35](AGENTS.md#L27-L35)

## Video Pipeline Architecture

Video integration in Pipecat follows the standard `FrameProcessor` pattern. Data units, known as Frames, flow downstream from inputs (such as a camera or an avatar service) to outputs (such as a WebRTC transport).

```mermaid
flowchart TD
    subgraph Input_Layer
        A[Camera/Stream] --> B[GStreamer Source]
        C[Avatar Service] --> D[HeyGen/Tavus]
    end
    subgraph Processing_Layer
        B --> E[Video Processor]
        D --> E
        F[LLM/Context] -.-> D
    end
    subgraph Output_Layer
        E --> G[Daily/WebRTC Transport]
        E --> H[Video Capture/Record]
    end
```

The diagram above illustrates how video sources integrate into the Pipecat pipeline, moving from specialized input processors through general processing units to final output transports.
Sources: [AGENTS.md:27-45](AGENTS.md#L27-L45), [src/pipecat/processors/gstreamer/pipeline_source.py:12-25](src/pipecat/processors/gstreamer/pipeline_source.py#L12-L25)

## Supported Video Services

Pipecat supports multiple third-party video avatar services and local video processing utilities. These services are categorized by their primary function:

| Category | Services | Description |
| :--- | :--- | :--- |
| **Video Avatars** | HeyGen, Tavus, Simli | Real-time AI avatar generation with lip-syncing. |
| **Video Processing** | GStreamer, LemonSlice | Custom video track management and GStreamer pipeline integration. |
| **Transports** | Daily (WebRTC), LiveKit | Delivery of video streams to client applications. |

Sources: [README.md:120-130](README.md#L120-L130), [src/pipecat/cli/generators/project.py:270-285](src/pipecat/cli/generators/project.py#L270-L285)

## Avatar Service Integration

Avatar services like HeyGen and Tavus integrate as specialized `AIService` components. They typically require an API key and a specific configuration to map the agent's spoken audio to the avatar's visual lip-syncing.

### Configuration and Setup
When generating a project using the Pipecat CLI, developers select a `video_service`. The project generator then scaffolds the necessary service objects and wires them into the pipeline.

```python
# Example of service configuration in generated projects
if self.config.video_service:
    services["video"] = self.config.video_service
```

Sources: [src/pipecat/cli/generators/project.py:270-280](src/pipecat/cli/generators/project.py#L270-L280), [AGENTS.md:130-140](AGENTS.md#L130-L140)

### HeyGen Integration
The HeyGen integration utilizes the LiveKit infrastructure to stream avatar video. It maps AI service frames to visual updates.

### Tavus Integration
Tavus integration relies on Daily (WebRTC) infrastructure. It is often used for high-fidelity avatar streaming where low latency is critical for real-time conversation.
Sources: [src/pipecat/services/heygen/video.py](src/pipecat/services/heygen/video.py), [src/pipecat/services/tavus/video.py](src/pipecat/services/tavus/video.py), [src/pipecat/cli/generators/project.py:465-470](src/pipecat/cli/generators/project.py#L465-L470)

## GStreamer Video Processing

Pipecat allows the use of GStreamer pipelines as a source for video data. The `GStreamerPipelineSource` class acts as a bridge, pulling raw video frames from a GStreamer pipeline into the Pipecat `FrameProcessor` architecture.

### GStreamer Flow Control
The `GStreamerPipelineSource` manages the lifecycle of the GStreamer pipeline, including starting and stopping the underlying `Gst` elements.

```mermaid
sequenceDiagram
    participant P as Pipecat Pipeline
    participant G as GStreamer Source
    participant GS as GStreamer Engine
    P->>G: Start()
    G->>GS: gst_element_set_state(PLAYING)
    loop Every Frame
        GS->>G: emit-sample
        G->>P: VideoRawFrame
    end
    P->>G: Stop()
    G->>GS: gst_element_set_state(NULL)
```

The sequence diagram shows the lifecycle management and frame delivery mechanism for GStreamer-based video sources.
Sources: [src/pipecat/processors/gstreamer/pipeline_source.py:40-100](src/pipecat/processors/gstreamer/pipeline_source.py#L40-L100)

## Configuration Options

The Pipecat CLI (`pipecat init`) allows developers to configure video inputs and outputs during project scaffolding.

| Configuration Field | Type | Description |
| :--- | :--- | :--- |
| `video_service` | String | The selected avatar or video provider (e.g., "heygen", "tavus"). |
| `video_input` | Boolean | Enables or disables video input capabilities for the bot. |
| `video_output` | Boolean | Enables or disables video output capabilities for the bot. |

Sources: [src/pipecat/cli/generators/project.py:280-300](src/pipecat/cli/generators/project.py#L280-L300), [src/pipecat/cli/generators/project.py:470-480](src/pipecat/cli/generators/project.py#L470-L480)

## Summary

Video & Avatar Integration in Pipecat enables multimodal agents by extending the frame-based pipeline to handle visual data. By supporting external AI avatar services like HeyGen and Tavus alongside flexible processing tools like GStreamer, the framework allows for the creation of lifelike, lip-synced conversational partners and custom video processing workflows.
Sources: [README.md:12-25](README.md#L12-L25), [AGENTS.md:27-35](AGENTS.md#L27-L35)
