---
title: "Building Custom Frame Processors"
wiki_page_id: "custom-processors"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)
- [src/pipecat/pipeline/pipeline.py](src/pipecat/pipeline/pipeline.py)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
</details>

# Building Custom Frame Processors

Custom Frame Processors are the modular building blocks of a Pipecat pipeline. They receive data units called **Frames**, perform specific logic, and push the results to the next component in the chain. Every processing unit in Pipecat—from AI services like LLMs to simple audio filters—derives from the base `FrameProcessor` class.

Sources: [AGENTS.md](AGENTS.md), [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)

## Processor Architecture and Data Flow

Pipecat operates on a frame-based architecture where processors are connected in sequence. Data primarily flows **downstream** from input transports toward output transports. Some control signals and error messages flow **upstream** to previous processors.

```mermaid
flowchart TD
    A[Input Transport] -->|Downstream| B[Processor 1]
    B -->|Downstream| C[Processor 2]
    C -->|Downstream| D[Output Transport]
    D -.->|Upstream| C
    C -.->|Upstream| B
    B -.->|Upstream| A
```

This diagram shows the bidirectional flow of frames through a standard pipeline.

### Core Processing Logic
To build a custom processor, you must implement the `process_frame` method. By default, a processor should push frames in the direction they were received to maintain pipeline integrity. 

*  **Downstream Flow**: Typically contains audio, video, or text data.
*  **Upstream Flow**: Typically contains acknowledgments, errors, or control signals.

Sources: [AGENTS.md](AGENTS.md), [src/pipecat/pipeline/pipeline.py:38-51](src/pipecat/pipeline/pipeline.py#L38-L51)

## Key Components and Classes

When developing processors, you interact with several foundational classes that manage lifecycle and task execution.

| Class | Purpose |
| :--- | :--- |
| `FrameProcessor` | The base class for all processing units. Handles linking and basic frame routing. |
| `Pipeline` | Orchestrates a linear sequence of processors. |
| `PipelineSource` | Entry point for a pipeline; routes downstream frames to the first processor. |
| `PipelineSink` | Exit point for a pipeline; routes upstream frames back into the chain. |
| `BaseObject` | The root class for most Pipecat entities, providing event support. |

Sources: [src/pipecat/pipeline/pipeline.py:20-65](src/pipecat/pipeline/pipeline.py#L20-L65), [AGENTS.md](AGENTS.md)

## Implementation Patterns

### Async Task Management
Custom processors must manage background tasks carefully to prevent resource leaks. Always use `self.create_task(coroutine, name)` instead of the standard library `asyncio.create_task()`. This ensures the `TaskManager` can automatically track and clean up tasks during processor shutdown.

*  **Task Creation**: Use `self.create_task`.
*  **Task Cancellation**: Use `await self.cancel_task(task, timeout)`.

Sources: [AGENTS.md](AGENTS.md), [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)

### Error Handling
Processors report failures by pushing an `ErrorFrame` upstream. Use the internal helper method `await self.push_error(msg, exception, fatal)`. Setting `fatal=False` (the default) allows application code to attempt recovery, such as switching to an alternative AI service.

Sources: [AGENTS.md](AGENTS.md)

### Lifecycle Hooks
Processors follow a strict lifecycle involving setup and cleanup phases.
1.  **`setup()`**: Called before the pipeline starts. Use this to acquire resources that do not depend on runtime configuration.
2.  **`start(frame)`**: Triggered when a `StartFrame` arrives. This frame contains negotiated settings like sample rates.
3.  **`cleanup()`**: Guaranteed to run during shutdown. Use this to release all acquired resources and cancel background tasks.

Sources: [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant FP as FrameProcessor
    P->>FP: setup()
    P->>FP: process_frame(StartFrame)
    Note over FP: start() logic executes
    P->>FP: process_frame(DataFrame)
    Note over FP: Custom logic here
    P->>FP: cleanup()
```

The sequence diagram illustrates the lifecycle of a processor within a running pipeline.

## Extending AI Services

If your custom processor integrates with a specific AI provider, you should extend specialized base classes instead of the raw `FrameProcessor`.

*  **`STTService`**: For Speech-to-Text, requiring `InterimTranscriptionFrames` and `TranscriptionFrames` output.
*  **`TTSService`**: For Text-to-Speech, requiring `TTSAudioRawFrame` and `TTSTextFrame` output.
*  **`LLMService`**: For Large Language Models, requiring a sequence of `LLMFullResponseStartFrame`, `LLMTextFrame`, and `LLMFullResponseEndFrame`.

Sources: [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md), [AGENTS.md](AGENTS.md)

## Summary

Building custom frame processors involves extending the `FrameProcessor` class and implementing `process_frame` for data handling. Developers must utilize the framework's task management and error reporting utilities to ensure stability. By following the standard lifecycle hooks and frame-routing conventions, custom processors can seamlessly integrate with the broader Pipecat ecosystem of AI services and transports.
