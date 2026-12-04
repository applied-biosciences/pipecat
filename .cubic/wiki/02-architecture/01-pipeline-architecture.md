---
title: "Pipeline & Frame Processing"
wiki_page_id: "pipeline-architecture"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/frames/frames.py](src/pipecat/frames/frames.py)
- [src/pipecat/processors/frame_processor.py](src/pipecat/processors/frame_processor.py)
- [src/pipecat/pipeline/pipeline.py](src/pipecat/pipeline/pipeline.py)
- [AGENTS.md](AGENTS.md)
- [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)
- [src/pipecat/processors/gstreamer/pipeline_source.py](src/pipecat/processors/gstreamer/pipeline_source.py)
</details>

# Pipeline & Frame Processing

Pipecat uses a frame-based architecture to orchestrate real-time voice and multimodal conversational AI agents. The system processes data units called **Frames** through a sequence of **FrameProcessors** organized into a **Pipeline**. This architecture enables ultra-low latency interactions by streaming audio, video, and text data downstream while managing control signals and errors upstream.

Sources: [AGENTS.md:16-24](AGENTS.md#L16-L24), [README.md:1-10](README.md#L1-L10)

## Architecture Overview

The core architecture consists of four primary components: Frames, FrameProcessors, Pipelines, and Workers. Data flows downstream from input transports through AI services to output transports. Control signals, acknowledgments, and errors flow upstream.

```mermaid
flowchart TD
    subgraph Pipeline
        Source[PipelineSource] --> P1[Processor 1]
        P1 --> P2[Processor 2]
        P2 --> Pn[Processor N]
        Pn --> Sink[PipelineSink]
    end
    Input[Transport Input] --> Source
    Sink --> Output[Transport Output]
    
    Pn -- Upstream Frame --> P2
    P2 -- Upstream Frame --> P1
    P1 -- Upstream Frame --> Source
```

The diagram shows the linear flow of frames through a pipeline, including the automatic source and sink processors used for external handling.
Sources: [src/pipecat/pipeline/pipeline.py:100-112](src/pipecat/pipeline/pipeline.py#L100-L112), [AGENTS.md:22-26](AGENTS.md#L22-L26)

## Frames

Frames are the fundamental units of data in Pipecat. They represent audio, text, video, or control signals. Frames travel in two directions: `DOWNSTREAM` (from input to output) and `UPSTREAM` (from output back toward the input for feedback or errors).

### Key Frame Categories

| Category | Frame Type Examples | Description |
| :--- | :--- | :--- |
| **Data Frames** | `TextFrame`, `AudioRawFrame`, `ImageRawFrame` | Carry the actual multimodal payload. |
| **System Frames** | `StartFrame`, `CancelFrame`, `ErrorFrame` | High-priority signals that bypass normal queues. |
| **Control Frames** | `EndFrame`, `StopFrame` | Signal the end of a stream or turn. |
| **LLM Frames** | `LLMTextFrame`, `LLMFullResponseStartFrame` | Specific to LLM response lifecycle. |

Sources: [src/pipecat/frames/frames.py:18-100](src/pipecat/frames/frames.py#L18-L100), [AGENTS.md:22-24](AGENTS.md#L22-L24), [COMMUNITY_INTEGRATIONS.md:100-110](COMMUNITY_INTEGRATIONS.md#L100-L110)

## FrameProcessor

A `FrameProcessor` is the base processing unit. Each processor receives a frame, performs an action, and pushes the result to the next processor in the chain. 

### Processing Logic
1. **Reception**: The processor receives a frame via `process_frame(frame, direction)`.
2. **Action**: The processor modifies the data, generates new frames, or monitors the flow.
3. **Dispatch**: The processor pushes the frame using `push_frame(frame, direction)`. By default, frames are pushed in the same direction they arrived.

Sources: [src/pipecat/processors/frame_processor.py:45-70](src/pipecat/processors/frame_processor.py#L45-L70), [AGENTS.md:25-27](AGENTS.md#L25-L27)

### Lifecycle Hooks
Processors follow a strict lifecycle managed by the pipeline:

*  **`setup()`**: Initializes config-independent resources before frame flow begins.
*  **`cleanup()`**: Releases resources (sockets, tasks) at teardown. This is guaranteed to run.
*  **`start(StartFrame)`**: Handles configuration (like sample rates) when the pipeline begins.
*  **`stop(EndFrame)`**: Performs graceful teardown after queued work finishes.
*  **`cancel(CancelFrame)`**: Performs immediate teardown, discarding pending work.

Sources: [COMMUNITY_INTEGRATIONS.md:280-315](COMMUNITY_INTEGRATIONS.md#L280-L315), [src/pipecat/processors/gstreamer/pipeline_source.py:90-110](src/pipecat/processors/gstreamer/pipeline_source.py#L90-L110)

## Pipeline Orchestration

The `Pipeline` class chains multiple `FrameProcessor` objects in a linear sequence. It automatically inserts a `PipelineSource` at the beginning and a `PipelineSink` at the end to handle external frame forwarding.

### Pipeline Connection Flow
The pipeline links processors sequentially. The output of one processor becomes the input of the next.

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant PS as PipelineSource
    participant P1 as Processor 1
    participant PK as PipelineSink
    
    P->>PS: process_frame(frame, DOWNSTREAM)
    PS->>P1: push_frame(frame, DOWNSTREAM)
    Note over P1: Processing...
    P1->>PK: push_frame(result, DOWNSTREAM)
    PK-->>P: external_handler(result)
```

This sequence illustrates how a frame is routed through the pipeline components from source to sink.
Sources: [src/pipecat/pipeline/pipeline.py:90-115](src/pipecat/pipeline/pipeline.py#L90-L115), [AGENTS.md:28-30](AGENTS.md#L28-L30)

### Multi-Processor Types
*  **`Pipeline`**: A linear sequence of processors.
*  **`ParallelPipeline`**: Runs multiple pipelines concurrently.

Sources: [AGENTS.md:28-32](AGENTS.md#L28-L32)

## Error and Interruption Handling

Pipecat manages errors and user interruptions through specific frame types and broadcast mechanisms.

1. **Errors**: Processors use `push_error(msg, exception, fatal)` to send an `ErrorFrame` upstream. Fatal errors typically stop the pipeline.
2. **Interruptions**: Triggered when a user starts speaking (e.g., VAD detection). An `InterruptionFrame` is broadcast both upstream and downstream to clear in-flight work and queues.
3. **Uninterruptible Frames**: Certain frames, like `EndFrame` and `StopFrame`, are never removed from queues during interruptions to ensure the system reaches a consistent state.

Sources: [AGENTS.md:95-108](AGENTS.md#L95-L108), [src/pipecat/processors/frame_processor.py:150-180](src/pipecat/processors/frame_processor.py#L150-L180)

## Implementation Example: PipelineSource

The `PipelineSource` is a specialized processor that serves as the entry point for a pipeline. It routes downstream frames into the processor chain and upstream frames to a provided handler.

```python
class PipelineSource(FrameProcessor):
    def __init__(self, upstream_push_frame: Callable, **kwargs):
        super().__init__(enable_direct_mode=True, **kwargs)
        self._upstream_push_frame = upstream_push_frame

    async def process_frame(self, frame: Frame, direction: FrameDirection):
        await super().process_frame(frame, direction)
        match direction:
            case FrameDirection.UPSTREAM:
                await self._upstream_push_frame(frame, direction)
            case FrameDirection.DOWNSTREAM:
                await self.push_frame(frame, direction)
```

Sources: [src/pipecat/pipeline/pipeline.py:23-53](src/pipecat/pipeline/pipeline.py#L23-L53)

## Summary

Pipeline and Frame Processing in Pipecat provides a modular way to build real-time AI agents. By abstracting data as Frames and logic as FrameProcessors, the framework ensures low-latency delivery while maintaining robust control over the conversation lifecycle through specialized lifecycle hooks and error handling mechanisms.
