---
title: "RTVI (Real-Time Voice Interface) Protocol"
wiki_page_id: "rtvi-protocol"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/processors/frameworks/rtvi/processor.py](src/pipecat/processors/frameworks/rtvi/processor.py)
- [src/pipecat/processors/frameworks/rtvi/observer.py](src/pipecat/processors/frameworks/rtvi/observer.py)
- [src/pipecat/processors/frameworks/rtvi/frames.py](src/pipecat/processors/frameworks/rtvi/frames.py)
- [AGENTS.md](AGENTS.md)
- [examples/multi-worker/ui-worker/document-review/bot.py](examples/multi-worker/ui-worker/document-review/bot.py)
- [examples/multi-worker/ui-worker/document-review/client/main.js](examples/multi-worker/ui-worker/document-review/client/main.js)
</details>

# RTVI (Real-Time Voice Interface) Protocol

RTVI is a standardized communication protocol within Pipecat that bridges the gap between client applications and the backend conversation pipeline. It enables real-time interaction by handling bidirectional messages, including voice, text, audio levels, and complex UI actions.

The protocol provides a high-level interface for clients to observe the internal state of a voice agent (such as speaking status or transcriptions) and to control the agent's behavior through actions like text input, DTMF keypresses, and function call results.

Sources: [AGENTS.md:58-61](AGENTS.md#L58-L61), [src/pipecat/processors/frameworks/rtvi/processor.py](src/pipecat/processors/frameworks/rtvi/processor.py)

## Core Architecture

The RTVI implementation in Pipecat relies on two primary components: the `RTVIProcessor` and the `RTVIObserver`. These components reside within the pipeline to intercept and generate protocol-compliant frames.

### RTVI Components

| Component | Role | Description |
| :--- | :--- | :--- |
| `RTVIProcessor` | Input Handling | Processes incoming client messages such as text input, audio, and function call results. |
| `RTVIObserver` | Output Observation | Converts internal pipeline frames into outgoing protocol messages for the client. |
| `RTVIFrame` | Data Container | Represents protocol-specific data units moving through the pipeline. |

Sources: [AGENTS.md:58-61](AGENTS.md#L58-L61), [src/pipecat/processors/frameworks/rtvi/processor.py](src/pipecat/processors/frameworks/rtvi/processor.py), [src/pipecat/processors/frameworks/rtvi/observer.py](src/pipecat/processors/frameworks/rtvi/observer.py)

### Data Flow

The following diagram illustrates how RTVI components interact with the standard Pipecat pipeline to facilitate client communication.

```mermaid
flowchart TD
    Client[Client Interface] -- RTVI Messages --> TransportIn[Transport Input]
    TransportIn -- RTVI Frames --> RTVIProc[RTVIProcessor]
    RTVIProc --> Pipeline[Processing Pipeline]
    Pipeline --> RTVIObs[RTVIObserver]
    RTVIObs -- Protocol Events --> TransportOut[Transport Output]
    TransportOut -- WebSocket/WebRTC --> Client
    RTVIObs --> PipelineTail[Remaining Pipeline]
```

RTVI messages typically travel over WebSockets or WebRTC data channels. The `RTVIProcessor` handles incoming control signals, while the `RTVIObserver` monitors frames like `UserStartedSpeakingFrame` or `TranscriptionFrame` to notify the client of the agent's state.

Sources: [AGENTS.md:58-61](AGENTS.md#L58-L61), [src/pipecat/processors/frameworks/rtvi/observer.py](src/pipecat/processors/frameworks/rtvi/observer.py)

## Observer and Event Handling

The `RTVIObserver` monitors the pipeline and translates internal frames into events that the client can understand. This allows the client to update UIs in real-time, such as showing "Agent is speaking" or displaying live transcripts.

### Monitored Events

The observer converts specific Pipecat frames into outgoing RTVI messages:
- **Speaking Events**: Triggered by `UserStartedSpeakingFrame`, `UserStoppedSpeakingFrame`, `BotStartedSpeakingFrame`, and `BotStoppedSpeakingFrame`.
- **Transcriptions**: Derived from `TranscriptionFrame` and `InterimTranscriptionFrame`.
- **Lifecycle Events**: Monitors LLM and TTS status via frames like `LLMFullResponseStartFrame` and `TTSStoppedFrame`.
- **Metrics and Audio**: Reports audio levels and performance metrics to the client.

Sources: [AGENTS.md:58-61](AGENTS.md#L58-L61), [src/pipecat/processors/frameworks/rtvi/observer.py](src/pipecat/processors/frameworks/rtvi/observer.py)

## UI Interaction and Actions

RTVI supports complex UI interactions beyond simple voice. This is often implemented using specialized workers like the `UIWorker` and the `RTVIProcessor`.

### UI Commands and Events

In advanced use cases, RTVI facilitates bidirectional UI control. The client can emit events that the backend processes, and the backend can send commands that the client executes.

```mermaid
sequenceDiagram
    participant C as Client (JavaScript)
    participant P as RTVIProcessor
    participant W as UIWorker
    C->>P: sendUIEvent("note_click", {ref})
    P->>W: Process UI Event Frame
    W->>W: @ui_event("note_click") handler
    W->>C: sendCommand("select_text", {ref})
    Note over C: Client scrolls and selects text
```

In the `document-review` example, the client sends a `note_click` event. The `ReviewWorker` (a `UIWorker` subclass) handles this via the `@ui_event` decorator and responds with a `select_text` command.

Sources: [examples/multi-worker/ui-worker/document-review/bot.py:207-217](examples/multi-worker/ui-worker/document-review/bot.py#L207-L217), [examples/multi-worker/ui-worker/document-review/client/main.js:146-150](examples/multi-worker/ui-worker/document-review/client/main.js#L146-L150)

### Interaction Tools

The protocol enables the LLM to drive the UI through tools. Common commands include:
- `scroll_to`: Moves the client view to a specific element reference.
- `select_text`: Programmatically selects text in the client browser.
- `add_note`: A custom command to append information to a UI panel.

Sources: [examples/multi-worker/ui-worker/document-review/bot.py:165-177](examples/multi-worker/ui-worker/document-review/bot.py#L165-L177), [examples/multi-worker/ui-worker/document-review/client/main.js:94-118](examples/multi-worker/ui-worker/document-review/client/main.js#L94-L118)

## Implementation Details

The `RTVIProcessor` is typically placed early in the pipeline to catch incoming control frames from the transport.

### RTVI Processor Setup

```python
# RTVI is often enabled by default for PipelineWorker
worker = PipelineWorker(
    pipeline,
    params=PipelineParams(enable_metrics=True)
)
```

The `PipelineWorker` handles the orchestration of the RTVI protocol, bridging client messages to the internal `RTVIProcessor` logic. 

Sources: [AGENTS.md:58-61](AGENTS.md#L58-L61), [examples/multi-worker/ui-worker/document-review/bot.py:270-275](examples/multi-worker/ui-worker/document-review/bot.py#L270-L275)

## Summary

The RTVI Protocol provides the essential infrastructure for building interactive, real-time voice applications. By standardizing how clients observe agent states and how agents control client interfaces, it allows developers to focus on high-level logic rather than low-level message serialization. The protocol effectively synchronizes voice, text, and UI states across the client-server boundary.
