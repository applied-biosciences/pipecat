---
title: "Pipeline & Frame Processing Architecture"
wiki_page_id: "pipeline-architecture"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/frames/frames.py](src/pipecat/frames/frames.py)
- [src/pipecat/processors/frame_processor.py](src/pipecat/processors/frame_processor.py)
- [src/pipecat/pipeline/pipeline.py](src/pipecat/pipeline/pipeline.py)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/processors/gstreamer/pipeline_source.py](src/pipecat/processors/gstreamer/pipeline_source.py)
</details>

# Pipeline & Frame Processing Architecture

Pipecat uses a frame-based architecture to orchestrate real-time conversational AI agents. All data and control signals flow as **Frame** objects through a directed sequence of **FrameProcessors**. This architecture enables modular construction of complex multimodal behaviors by chaining specialized components like Speech-to-Text (STT), Large Language Models (LLM), and Text-to-Speech (TTS) services.

Sources: [AGENTS.md:21-25](AGENTS.md#L21-L25), [src/pipecat/processors/frame_processor.py](src/pipecat/processors/frame_processor.py)

## Core Architecture Components

The architecture relies on three primary building blocks to manage data flow and logic: Frames, FrameProcessors, and Pipelines.

### Frames
Frames are the fundamental units of data in Pipecat. They contain media (audio, text, video) or control signals. Frames move in two directions: **Downstream** (from input to output) and **Upstream** (for acknowledgments, errors, or flow control).

Sources: [src/pipecat/frames/frames.py](src/pipecat/frames/frames.py), [AGENTS.md:32-34](AGENTS.md#L32-L34)

### FrameProcessors
A `FrameProcessor` is the base processing unit. It receives frames, performs operations, and pushes results to the next processor in the chain. Processors manage their own lifecycle through `setup()`, `start()`, `stop()`, and `cleanup()` methods.

Sources: [src/pipecat/processors/frame_processor.py:46-52](src/pipecat/processors/frame_processor.py#L46-L52), [AGENTS.md:36-37](AGENTS.md#L36-L37)

### Pipeline
A `Pipeline` connects multiple processors into a linear chain. It automatically manages the linking of processors and provides `PipelineSource` and `PipelineSink` components to handle external frame entry and exit.

Sources: [src/pipecat/pipeline/pipeline.py:75-84](src/pipecat/pipeline/pipeline.py#L75-L84), [AGENTS.md:39](AGENTS.md#L39)

## Data Flow and Directionality

Frames typically follow a downstream path in a standard conversational loop. However, the architecture supports bidirectional flow for complex coordination.

```mermaid
flowchart TD
    Input[Transport Input] --> P1[Processor 1: STT]
    P1 --> P2[Processor 2: LLM]
    P2 --> P3[Processor 3: TTS]
    P3 --> Output[Transport Output]
    
    Output -.->|Upstream Error/Ack| P3
    P3 -.-> P2
    P2 -.-> P1
    P1 -.-> Input
```

This diagram illustrates the standard downstream flow of media frames and the upstream flow of control or error signals.

Sources: [src/pipecat/processors/frame_processor.py:34-43](src/pipecat/processors/frame_processor.py#L34-L43), [src/pipecat/pipeline/pipeline.py:171-176](src/pipecat/pipeline/pipeline.py#L171-L176)

### Frame Directions
| Direction | Value | Description |
| :--- | :--- | :--- |
| `DOWNSTREAM` | 1 | Standard data flow from input sources toward output sinks. |
| `UPSTREAM` | 2 | Flow from output sinks back toward input sources for control signals. |

Sources: [src/pipecat/processors/frame_processor.py:34-43](src/pipecat/processors/frame_processor.py#L34-L43)

## Lifecycle Management

Processors follow a strict lifecycle to ensure resources are acquired and released correctly.

### Setup and Cleanup
`setup()` and `cleanup()` are framework-driven and guaranteed to run. `setup()` acquires resources before frames flow, while `cleanup()` ensures all resources (like network connections or file handles) are released.

Sources: [src/pipecat/processors/frame_processor.py:270-285](src/pipecat/processors/frame_processor.py#L270-L285), [COMMUNITY_INTEGRATIONS.md:330-345](COMMUNITY_INTEGRATIONS.md#L330-L345)

### Start, Stop, and Cancel
These are frame-driven hooks triggered by specific `SystemFrame` types:
*  **StartFrame**: Triggered when the pipeline begins, allowing processors to initialize with negotiated parameters like sample rates.
*  **EndFrame**: Requests a graceful shutdown; processors finish queued work before stopping.
*  **CancelFrame**: Requests an immediate shutdown; processors discard pending work.

Sources: [src/pipecat/processors/frame_processor.py:317-340](src/pipecat/processors/frame_processor.py#L317-L340), [src/pipecat/processors/gstreamer/pipeline_source.py:84-106](src/pipecat/processors/gstreamer/pipeline_source.py#L84-L106)

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant FP as FrameProcessor
    
    P->>FP: setup(FrameProcessorSetup)
    P->>FP: process_frame(StartFrame)
    activate FP
    FP-->>FP: _start(StartFrame)
    deactivate FP
    
    Note over FP: Active Processing
    
    P->>FP: process_frame(EndFrame)
    activate FP
    FP-->>FP: _stop(EndFrame)
    deactivate FP
    
    P->>FP: cleanup()
```

This sequence shows the progression from framework setup to frame-triggered initialization and eventual teardown.

Sources: [src/pipecat/pipeline/pipeline.py:155-168](src/pipecat/pipeline/pipeline.py#L155-L168), [src/pipecat/processors/gstreamer/pipeline_source.py:84-106](src/pipecat/processors/gstreamer/pipeline_source.py#L84-L106)

## Internal Pipeline Mechanics

The `Pipeline` class coordinates a sequence of processors by linking them and managing their parent-child relationships.

### Processor Linking
The pipeline iterates through its list of processors and calls `prev.link(curr)`. This establishes the chain used for `push_frame()` operations.

```python
def _link_processors(self):
    """Link all processors in sequence and set their parent."""
    prev = self._processors[0]
    for curr in self._processors[1:]:
        prev.link(curr)
        prev = curr
```

Sources: [src/pipecat/pipeline/pipeline.py:178-184](src/pipecat/pipeline/pipeline.py#L178-L184)

### Source and Sink Processors
Every pipeline is wrapped in a `PipelineSource` and a `PipelineSink`.
*  **PipelineSource**: Acts as the entry point. It forwards downstream frames into the chain and routes upstream frames to the external handler.
*  **PipelineSink**: Acts as the exit point. It forwards upstream frames back into the chain and routes downstream frames to the external handler.

Sources: [src/pipecat/pipeline/pipeline.py:25-72](src/pipecat/pipeline/pipeline.py#L25-L72)

## Error Handling and Interruptions

The architecture supports asynchronous error propagation and turn-based interruptions.

### Error Propagation
Processors use `self.push_error()` to send an `ErrorFrame` upstream. Fatal errors typically lead to pipeline cancellation, while non-fatal errors allow for service switching or recovery logic.

Sources: [src/pipecat/processors/frame_processor.py:539-550](src/pipecat/processors/frame_processor.py#L539-L550), [AGENTS.md:144-147](AGENTS.md#L144-L147)

### Interruptions
Interruptions are triggered by user turn start strategies or specific processors calling `broadcast_interruption()`. This sends an `InterruptionFrame` in both directions to clear internal queues of interruptible frames.

Sources: [src/pipecat/processors/frame_processor.py:516-528](src/pipecat/processors/frame_processor.py#L516-L528), [AGENTS.md:129-132](AGENTS.md#L129-L132)

## Summary

The Pipeline and Frame Processing architecture provides a robust, asynchronous foundation for real-time AI agents. By strictly separating data (Frames) from logic (FrameProcessors) and providing a managed container (Pipeline), the system ensures predictable lifecycle management and flexible multimodal data orchestration.

Sources: [src/pipecat/pipeline/pipeline.py](src/pipecat/pipeline/pipeline.py), [src/pipecat/processors/frame_processor.py](src/pipecat/processors/frame_processor.py)
