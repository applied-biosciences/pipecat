---
title: "Tracing & OpenTelemetry"
wiki_page_id: "tracing-opentelemetry"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/utils/tracing/setup.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/utils/tracing/setup.py)
- [src/pipecat/utils/tracing/langfuse_helpers.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/utils/tracing/langfuse_helpers.py)
- [src/pipecat/utils/tracing/turn_trace_observer.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/utils/tracing/turn_trace_observer.py)
- [src/pipecat/processors/metrics/sentry.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/processors/metrics/sentry.py)
- [AGENTS.md](https://github.com/pipecat-ai/pipecat/blob/main/AGENTS.md)
- [pyproject.toml](https://github.com/pipecat-ai/pipecat/blob/main/pyproject.toml)
- [COMMUNITY_INTEGRATIONS.md](https://github.com/pipecat-ai/pipecat/blob/main/COMMUNITY_INTEGRATIONS.md)

</details>

# Tracing & OpenTelemetry

Tracing and OpenTelemetry in Pipecat provide the infrastructure to monitor, profile, and debug the flow of [Frames](#architecture) through conversational pipelines. This system captures fine-grained metrics and lifecycle events from AI services (STT, LLM, TTS) and transports, allowing developers to analyze latency, service performance, and conversation turns.

The framework supports multiple observability backends, including OpenTelemetry-compatible collectors, Langfuse for LLM-specific tracing, and Sentry for error tracking and performance metrics. These tools are integrated via specialized observers and processors that intercept frame flow without modifying pipeline logic.

Sources: [src/pipecat/utils/tracing/setup.py](src/pipecat/utils/tracing/setup.py), [AGENTS.md:120-123](AGENTS.md#L120-L123), [README.md:170-175](README.md#L170-L175)

## Core Observability Architecture

The observability stack is built on a modular design where metrics collection and tracing are decoupled from core processing. Data collection occurs through three primary mechanisms:

1.  **Traced Decorators**: Specialized decorators (`@traced_stt`, `@traced_llm`, `@traced_tts`) wrap service methods to capture execution timing and metadata.
2.  **Pipeline Observers**: Classes like `TurnTraceObserver` monitor frame events (e.g., user speaking starts/stops) to measure conversation-level metrics.
3.  **Metrics Processors**: Processors like `SentryMetricsProcessor` receive `MetricsFrame` objects to report data to external analytics platforms.

### Observability Data Flow

The following diagram shows how metrics and traces originate from pipeline components and flow to external collectors.

```mermaid
flowchart TD
    A[AIService/Transport] -->|Traced Decorators| B[OpenTelemetry SDK]
    A -->|MetricsFrames| C[Metrics Processors]
    D[PipelineWorker] -->|Frame Events| E[Pipeline Observers]
    B --> F[OTLP Collector/Langfuse]
    C --> G[Sentry/External Analytics]
    E --> B
```

This diagram illustrates the separation between automated tracing via decorators and explicit reporting via metrics frames.
Sources: [src/pipecat/utils/tracing/setup.py](src/pipecat/utils/tracing/setup.py), [src/pipecat/processors/metrics/sentry.py](src/pipecat/processors/metrics/sentry.py), [COMMUNITY_INTEGRATIONS.md:364-370](COMMUNITY_INTEGRATIONS.md#L364-L370)

## OpenTelemetry Integration

Pipecat uses the OpenTelemetry SDK to provide standardized tracing. The system is initialized using `setup_tracing()`, which configures the global tracer provider and resource attributes.

### Configuration and Setup

The `setup_tracing` function initializes the environment. It requires the `opentelemetry-sdk` and `opentelemetry-exporter-otlp` packages, which are included in the `tracing` extra.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `service_name` | `str` | Name of the service appearing in traces (default: "pipecat"). |
| `uri` | `str` | The OTLP collector endpoint URI. |
| `headers` | `dict` | Optional authentication or metadata headers for the collector. |

Sources: [src/pipecat/utils/tracing/setup.py:20-55](src/pipecat/utils/tracing/setup.py#L20-L55), [pyproject.toml:139](pyproject.toml#L139)

## Service Tracing Decorators

Pipecat provides specific decorators to automate the tracing of AI services. These decorators handle span creation, attribute tagging (e.g., model name, voice ID), and error recording.

| Decorator | Target Method | Captured Metadata |
| :--- | :--- | :--- |
| `@traced_stt` | `_handle_transcription` | Transcript, finality, language. |
| `@traced_llm` | `_process_context` | Model, prompt tokens, completion tokens. |
| `@traced_tts` | `run_tts` | Text, voice, audio duration. |

Sources: [COMMUNITY_INTEGRATIONS.md:364-370](COMMUNITY_INTEGRATIONS.md#L364-L370)

## Langfuse Support

For LLM-specific observability, Pipecat includes helpers to integrate with Langfuse. This integration allows for detailed tracing of prompts, completions, and tool calls.

### Langfuse Utility Functions

The `langfuse_helpers.py` file provides utilities to manage Langfuse trace IDs within the OpenTelemetry context.

*  **`get_langfuse_trace_id(span)`**: Extracts the trace ID from an active OpenTelemetry span. It prioritizes the `langfuse_trace_id` attribute if set, otherwise falls back to the standard OpenTelemetry `trace_id`.
*  **`get_langfuse_url(trace_id, base_url)`**: Constructs a direct link to the Langfuse dashboard for a specific trace.

Sources: [src/pipecat/utils/tracing/langfuse_helpers.py:10-33](src/pipecat/utils/tracing/langfuse_helpers.py#L10-L33)

## Turn Trace Observer

The `TurnTraceObserver` is a specialized observer that tracks conversation turns. It listens for specific frames to calculate the latency between user input and bot response.

### Turn Tracing Logic

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant O as TurnTraceObserver
    participant T as OpenTelemetry
    P->>O: UserStartedSpeakingFrame
    O->>T: Start "user_turn" span
    P->>O: UserStoppedSpeakingFrame
    O->>T: Record "end_of_speech" marker
    P->>O: BotStartedSpeakingFrame
    O->>T: End "user_turn" span (TTFT)
```

The observer measures the time from the moment the user starts speaking until the bot begins its response.
Sources: [src/pipecat/utils/tracing/turn_trace_observer.py:15-50](src/pipecat/utils/tracing/turn_trace_observer.py#L15-L50)

## Sentry Metrics

The `SentryMetricsProcessor` integrates Pipecat with Sentry's performance monitoring. It processes `MetricsFrame` objects, which contain data such as Time to First Token (TTFT) and processing durations.

### Implementation Details
The processor extracts data from the `MetricsData` models. It uses Sentry's `set_measurement` API to record specific pipeline timings.

*  **File Path**: `src/pipecat/processors/metrics/sentry.py`
*  **Key Action**: Intercepts frames of type `MetricsFrame` and maps their attributes to Sentry measurements.

Sources: [src/pipecat/processors/metrics/sentry.py:12-35](src/pipecat/processors/metrics/sentry.py#L12-L35), [AGENTS.md:123](AGENTS.md#L123)

## Summary

Tracing and OpenTelemetry in Pipecat enable comprehensive visibility into real-time multimodal agents. By combining standard OpenTelemetry spans with specialized observers like `TurnTraceObserver` and backend-specific processors like `SentryMetricsProcessor`, the framework provides actionable data on latency and service reliability. This observability stack is critical for tuning performance and ensuring low-latency user interactions.
