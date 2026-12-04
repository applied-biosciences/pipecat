---
title: "Metrics & Latency"
wiki_page_id: "metrics-latency"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/metrics/metrics.py](src/pipecat/metrics/metrics.py)
- [src/pipecat/observers/user_bot_latency_observer.py](src/pipecat/observers/user_bot_latency_observer.py)
- [src/pipecat/processors/metrics/frame_processor_metrics.py](src/pipecat/processors/metrics/frame_processor_metrics.py)
- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [examples/features/features-custom-frame-processor.py](examples/features/features-custom-frame-processor.py)
</details>

# Metrics & Latency

Metrics & Latency in Pipecat provide the infrastructure for monitoring, measuring, and reporting the performance of AI conversational pipelines. The system tracks technical performance data such as Time-to-First-Byte (TTFB), processing duration, and user-to-bot latency to ensure real-time interaction quality.

This module allows developers to observe frame flow through `Observers` and collect structured performance data via specialized `FrameProcessors`. These metrics are essential for identifying bottlenecks in Speech-to-Text (STT), Large Language Model (LLM), and Text-to-Speech (TTS) services.

Sources: [AGENTS.md](AGENTS.md), [README.md](README.md), [src/pipecat/metrics/metrics.py](src/pipecat/metrics/metrics.py)

## Metrics Data Architecture

Pipecat utilizes a structured data model to represent different types of performance metrics. The base unit is the `MetricsData` Pydantic model, which provides a common schema for all collected measurements.

### Core Metrics Models

The system categorizes metrics into three primary types:
*  **TTFBMetricsData**: Tracks the time between a request and the first byte of response.
*  **ProcessingMetricsData**: Measures the total time taken to process a specific unit of data.
*  **UsageMetricsData**: Records resource consumption, such as token counts for LLMs or character counts for TTS.

```mermaid
classDiagram
    class MetricsData {
        +str processor
        +str name
    }
    class TTFBMetricsData {
        +float ttfb
    }
    class ProcessingMetricsData {
        +float duration
    }
    class UsageMetricsData {
        +int prompt_tokens
        +int completion_tokens
        +int total_tokens
        +int characters
    }
    MetricsData <|-- TTFBMetricsData
    MetricsData <|-- ProcessingMetricsData
    MetricsData <|-- UsageMetricsData
```

Diagram shows the inheritance hierarchy of metrics data structures. Sources: [src/pipecat/metrics/metrics.py:16-56](src/pipecat/metrics/metrics.py#L16-L56)

### Metrics Fields Summary

| Model | Field | Type | Description |
| :--- | :--- | :--- | :--- |
| `MetricsData` | `processor` | `str` | Name of the processor generating the metric. |
| `MetricsData` | `name` | `str` | Specific name of the metric (e.g., "ttfb"). |
| `TTFBMetricsData` | `ttfb` | `float` | Time to first byte in seconds. |
| `ProcessingMetricsData` | `duration` | `float` | Total processing duration in seconds. |
| `UsageMetricsData` | `prompt_tokens` | `int` | Number of tokens in the input prompt. |

Sources: [src/pipecat/metrics/metrics.py:16-56](src/pipecat/metrics/metrics.py#L16-L56)

## Latency Observation

Latency monitoring is achieved through `Observers` that hook into the pipeline without modifying the frame data. The `UserBotLatencyObserver` specifically tracks the round-trip time from when a user stops speaking to when the bot begins its audio response.

### User-to-Bot Latency Flow

The observer monitors specific frame types to calculate latency:
1.  **UserStoppedSpeakingFrame**: Sets the start timestamp for a latency measurement.
2.  **BotStartedSpeakingFrame**: Calculates the delta from the start timestamp and reports the latency.

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant O as UserBotLatencyObserver
    participant C as Callback
    P->>O: UserStoppedSpeakingFrame
    Note over O: Record Start Time
    P->>O: BotStartedSpeakingFrame
    Note over O: Calculate Latency
    O->>C: on_latency(latency)
```

Diagram illustrates the sequence of events required to measure user-to-bot latency. Sources: [src/pipecat/observers/user_bot_latency_observer.py:15-46](src/pipecat/observers/user_bot_latency_observer.py#L15-L46)

## Pipeline Metrics Integration

Metrics are propagated through the pipeline using `MetricsFrame` objects. Processors like `FrameProcessorMetrics` handle these frames to aggregate and log data.

### Metric Collection Process

*  **Enabling Metrics**: You enable metrics collection by setting `enable_metrics=True` in `PipelineParams` when creating a `PipelineWorker`.
*  **Frame Processing**: The `MetricsFrameLogger` (a custom `FrameProcessor`) receives `MetricsFrame` objects and logs the internal `MetricsData`.
*  **Service Tracking**: AI services (STT, LLM, TTS) generate metrics internally and push them downstream within `MetricsFrame` objects.

Sources: [examples/features/features-custom-frame-processor.py:46-65](examples/features/features-custom-frame-processor.py#L46-L65), [AGENTS.md](AGENTS.md)

```mermaid
flowchart TD
    A[AI Service] -->|Generates| B[MetricsData]
    B -->|Wrapped in| C[MetricsFrame]
    C -->|Pushed to| D[Pipeline]
    D --> E[MetricsFrameLogger]
    E -->|Logs| F[Console/External Analytics]
```

Diagram shows the flow of metrics from a service integration to the final logging output. Sources: [src/pipecat/processors/metrics/frame_processor_metrics.py](src/pipecat/processors/metrics/frame_processor_metrics.py), [examples/features/features-custom-frame-processor.py:46-65](examples/features/features-custom-frame-processor.py#L46-L65)

## Usage and Implementation

To implement metrics logging in a Pipecat bot, you must define a processor that reacts to `MetricsFrame`.

```python
class MetricsFrameLogger(FrameProcessor):
    async def process_frame(self, frame: Frame, direction: FrameDirection):
        await super().process_frame(frame, direction)
        if isinstance(frame, MetricsFrame):
            logger.info(f"Metric Received: {frame.name}")
            # Access internal data
            for metric in frame.data:
                logger.info(f"Value: {metric}")
        await self.push_frame(frame, direction)
```

Sources: [examples/features/features-custom-frame-processor.py:46-65](examples/features/features-custom-frame-processor.py#L46-L65)

The `PipelineWorker` must be configured to emit these frames:

```python
worker = PipelineWorker(
    pipeline,
    params=PipelineParams(
        enable_metrics=True,
        enable_usage_metrics=True,
    )
)
```

Sources: [examples/features/features-custom-frame-processor.py:126-133](examples/features/features-custom-frame-processor.py#L126-L133)

## Summary

The Metrics & Latency system provides a standardized way to measure real-time performance across diverse AI services. By using a combination of Pydantic data models for structured reporting and non-intrusive observers for latency tracking, Pipecat enables detailed performance tuning of conversational agents. Measurement focuses on key interaction milestones: when the user stops, when the bot starts, and how much time and resources each individual component consumes.
