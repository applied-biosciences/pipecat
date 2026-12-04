---
title: "Creating Custom Frame Processors"
wiki_page_id: "custom-processors"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/processors/frame\_processor.py](src/pipecat/processors/frame_processor.py)
- [src/pipecat/processors/text\_transformer.py](src/pipecat/processors/text_transformer.py)
- [src/pipecat/processors/filters/identity\_filter.py](src/pipecat/processors/filters/identity_filter.py)
- [src/pipecat/utils/text/transforms/base\_text\_filter.py](src/pipecat/utils/text/transforms/base_text_filter.py)
- [src/pipecat/pipeline/pipeline.py](src/pipecat/pipeline/pipeline.py)
- [AGENTS.md](AGENTS.md)
</details>

# Creating Custom Frame Processors

Pipecat uses a frame-based architecture where data and control signals flow through a sequence of modular components called `FrameProcessor` objects. Custom frame processors allow you to intercept, modify, or generate new frames within a conversation pipeline, enabling features like text translation, data logging, or custom AI service integrations.

Processors receive `Frame` objects (such as audio, text, or video) from upstream or downstream sources, perform logic, and then push the results to the next component in the chain. This document details how to implement these custom components using the framework's base classes and lifecycle hooks.

Sources: [AGENTS.md](AGENTS.md), [src/pipecat/processors/frame_processor.py](src/pipecat/processors/frame_processor.py)

## Processor Architecture

The `FrameProcessor` class serves as the fundamental building block for all pipeline components. It defines how data moves through the system using a standardized directionality and task management system.

### Data Flow Directions

Frames move in two primary directions within a pipeline:
- **Downstream**: The standard flow from input sources (like a microphone) toward output sinks (like an LLM or speaker).
- **Upstream**: Control signals or acknowledgments moving backward through the pipeline (such as error reports or performance metrics).

```mermaid
flowchart LR
    A[Source] -- Downstream --> B[Custom Processor]
    B -- Downstream --> C[Sink]
    C -. Upstream .-> B
    B -. Upstream .-> A
```

The diagram shows the bidirectional flow of frames between processors. Downstream represents data flow, while Upstream represents control and feedback signals.

Sources: [src/pipecat/processors/frame_processor.py:27-31](src/pipecat/processors/frame_processor.py#L27-L31), [AGENTS.md](AGENTS.md)

### Task Management

Custom processors should use the `TaskManager` provided by `BaseObject` for handling asynchronous operations. Instead of using `asyncio.create_task()`, you must use `self.create_task(coroutine, name)` to ensure that the framework can track and clean up these tasks during processor shutdown.

Sources: [AGENTS.md](AGENTS.md)

## Implementing a Custom Processor

To create a custom processor, you inherit from `FrameProcessor` and override the `process_frame` method. By default, you should push all received frames in the direction they arrived unless your logic specifically requires filtering or redirection.

### Basic Implementation Structure

```python
from pipecat.processors.frame_processor import FrameProcessor, FrameDirection
from pipecat.frames.frames import Frame

class MyCustomProcessor(FrameProcessor):
    async def process_frame(self, frame: Frame, direction: FrameDirection):
        await super().process_frame(frame, direction)
        
        # Add custom logic here
        
        # Forward the frame to the next processor
        await self.push_frame(frame, direction)
```

Sources: [src/pipecat/processors/frame_processor.py](src/pipecat/processors/frame_processor.py), [AGENTS.md](AGENTS.md)

### Key Methods and Hooks

| Method | Description | Implementation Requirement |
| :--- | :--- | :--- |
| `process_frame()` | Receives frames for processing. | Core logic goes here; must call `super()`. |
| `push_frame()` | Sends a frame to the next processor. | Call this to move data downstream or upstream. |
| `setup()` | Runs once before the pipeline starts. | Initialize config-independent resources. |
| `cleanup()` | Runs once during pipeline shutdown. | Release resources and cancel internal tasks. |
| `start()` | Triggered by a `StartFrame`. | Initialize resources that require pipeline config (e.g., sample rate). |

Sources: [src/pipecat/processors/frame_processor.py:108-118](src/pipecat/processors/frame_processor.py#L108-L118), [src/pipecat/pipeline/pipeline.py:136-146](src/pipecat/pipeline/pipeline.py#L136-L146), [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

## Specialized Base Classes

The framework provides specialized base classes for common tasks, reducing boilerplate for specific use cases like text transformation or filtering.

### Text Transformation
The `TextTransformer` class simplifies processors that modify text content. Subclasses implement the `transform()` method to handle text strings directly.

```mermaid
classDiagram
    class FrameProcessor {
        +process_frame()
        +push_frame()
    }
    class TextTransformer {
        +transform(text)
    }
    FrameProcessor <|-- TextTransformer
    TextTransformer <|-- CustomTranslator
```

This diagram illustrates the inheritance hierarchy for text-based processors.

Sources: [src/pipecat/processors/text_transformer.py](src/pipecat/processors/text_transformer.py)

### Filtering
For components that selectively allow or block frames, the `IdentityFilter` or `BaseTextFilter` can be used. These ensure that control frames (like `EndFrame` or `StopFrame`) are preserved and handled correctly even if data frames are filtered.

Sources: [src/pipecat/processors/filters/identity_filter.py](src/pipecat/processors/filters/identity_filter.py), [src/pipecat/utils/text/transforms/base_text_filter.py](src/pipecat/utils/text/transforms/base_text_filter.py)

## Lifecycle Management

Properly managing the lifecycle of a processor prevents resource leaks and ensures graceful shutdowns.

1.  **Initialization**: Use `setup()` for static resources. Use `start()` for resources requiring data from the `StartFrame`, such as `sample_rate`.
2.  **Teardown**: Implement `cleanup()` to release all resources. This method is guaranteed to run regardless of how the pipeline ends.
3.  **Cancellation**: Use `cancel()` for time-sensitive teardown when a `CancelFrame` is received. This should stop active output immediately.

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant C as CustomProcessor
    P->>C: setup()
    P->>C: process_frame(StartFrame)
    Note over C: start() logic runs
    P->>C: process_frame(DataFrame)
    P->>C: process_frame(EndFrame)
    Note over C: stop() logic runs
    P->>C: cleanup()
```

The sequence diagram shows the order of lifecycle calls during a typical pipeline execution.

Sources: [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md), [src/pipecat/processors/frame_processor.py](src/pipecat/processors/frame_processor.py)

## Error Handling

When a custom processor encounters a failure, it should push an `ErrorFrame` upstream. This allows application code or other processors to react to the failure.

- Use `await self.push_error(msg, exception, fatal)` to report errors.
- Setting `fatal=False` (default) allows the pipeline to continue or attempt recovery.

Sources: [AGENTS.md](AGENTS.md)

## Summary

Creating custom frame processors in Pipecat involves extending the `FrameProcessor` class and implementing the `process_frame` logic. By adhering to the framework's lifecycle hooks (`setup`, `start`, `cleanup`) and using the internal `TaskManager`, developers can build robust, reusable components that integrate seamlessly into the multimodal conversation pipeline. Use specialized classes like `TextTransformer` for focused tasks and always ensure that frames are pushed in the appropriate direction to maintain pipeline continuity.
