---
title: "Real-Time Voice Interface (RTVI)"
wiki_page_id: "rtvi-integration"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/processors/frameworks/rtvi/processor.py](src/pipecat/processors/frameworks/rtvi/processor.py)
- [src/pipecat/processors/frameworks/rtvi/observer.py](src/pipecat/processors/frameworks/rtvi/observer.py)
- [src/pipecat/processors/frameworks/rtvi/models.py](src/pipecat/processors/frameworks/rtvi/models.py)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
</details>

# Real-Time Voice Interface (RTVI)

The **Real-Time Voice Interface (RTVI)** is a protocol bridging client applications and Pipecat conversation pipelines. It standardizes how real-time multimodal agents communicate events such as user speech detection, bot speaking states, transcriptions, and function calls to external interfaces. RTVI ensures that clients can interact with a pipeline using a consistent message format regardless of the underlying AI services or transports used.

Within the Pipecat framework, the RTVI system consists of a processor that handles incoming client actions and an observer that monitors the pipeline to emit outgoing status updates. This bidirectional communication allows for features like remote function execution, dynamic LLM context updates, and granular performance metrics tracking.
Sources: [AGENTS.md:52-57](AGENTS.md#L52-L57), [src/pipecat/processors/frameworks/rtvi/processor.py](src/pipecat/processors/frameworks/rtvi/processor.py)

## Architecture and Core Components

RTVI operates as a specialized layer within the Pipecat `FrameProcessor` architecture. It utilizes two primary components to manage the state and flow of the conversation.

### RTVIProcessor
The `RTVIProcessor` handles incoming control signals from the client. It intercepts frames such as `LLMSetToolsFrame`, `LLMUpdateContextFrame`, and `InputDTMFFrame`. It also manages the registration and execution of service actions, allowing clients to trigger specific behaviors in the pipeline.
Sources: [src/pipecat/processors/frameworks/rtvi/processor.py:27-50](src/pipecat/processors/frameworks/rtvi/processor.py#L27-L50), [AGENTS.md:53-54](AGENTS.md#L53-L54)

### RTVIObserver
The `RTVIObserver` monitors the pipeline for state changes without modifying the frame flow. It converts internal Pipecat frames into outgoing RTVI messages. Key events observed include:
- **Speaking States**: Detection of when the user or bot starts and stops speaking.
- **Transcriptions**: Delivery of interim and final text from Speech-to-Text (STT) services.
- **Lifecycle Events**: LLM and TTS processing states, including the start and end of responses.
- **Metrics**: Collection of time-to-first-byte (TTFB) and processing duration data.
Sources: [src/pipecat/processors/frameworks/rtvi/observer.py:46-64](src/pipecat/processors/frameworks/rtvi/observer.py#L46-L64), [AGENTS.md:55-57](AGENTS.md#L55-L57)

### Data Flow Diagram
The following diagram illustrates how RTVI components interact with the transport layer and the internal AI services.

```mermaid
flowchart TD
    Client[Client Application] <--> Transport[Transport Layer]
    Transport <--> RTVI_P[RTVIProcessor]
    RTVI_P <--> Pipeline[AI Service Pipeline]
    Pipeline -.-> RTVI_O[RTVIObserver]
    RTVI_O -- RTVI Messages --> Transport
    Transport --> Client
```

The diagram shows the bidirectional flow: the processor handles control commands into the pipeline, while the observer emits status events back to the client.
Sources: [AGENTS.md:52-57](AGENTS.md#L52-L57), [src/pipecat/processors/frameworks/rtvi/processor.py](src/pipecat/processors/frameworks/rtvi/processor.py)

## RTVI Messaging and Models

RTVI uses structured data models to ensure type safety and consistency across the protocol. Most RTVI messages follow a standard format containing a message type and a payload.

### Message Types
RTVI categorizes messages based on their intent, ranging from simple events to complex action requests.

| Message Type Category | Description |
| :--- | :--- |
| **User Events** | `user-started-speaking`, `user-stopped-speaking`, `user-transcription` |
| **Bot Events** | `bot-started-speaking`, `bot-stopped-speaking`, `bot-transcription` |
| **LLM Events** | `llm-res-backchannel`, `llm-function-call`, `llm-started`, `llm-finished` |
| **TTS Events** | `tts-started`, `tts-stopped`, `tts-error` |
| **Infrastructure** | `metrics`, `error`, `action-result` |

Sources: [src/pipecat/processors/frameworks/rtvi/models.py:9-40](src/pipecat/processors/frameworks/rtvi/models.py#L9-L40), [src/pipecat/processors/frameworks/rtvi/observer.py:100-300](src/pipecat/processors/frameworks/rtvi/observer.py#L100-L300)

### Metrics Tracking
The `RTVIObserver` tracks performance metrics to help developers optimize latency. It records timestamps for various stages of the pipeline.

```mermaid
sequenceDiagram
    participant STT as STT Service
    participant LLM as LLM Service
    participant OBS as RTVIObserver
    participant Client as Client
    STT->>OBS: TranscriptionFrame (End of User Speech)
    OBS->>OBS: Mark Start Time
    LLM->>OBS: LLMFullResponseStartFrame
    OBS->>OBS: Calculate TTFB
    OBS->>Client: metrics message (ttfb)
```

This sequence shows how the observer calculates Time-to-First-Byte (TTFB) by monitoring frames between the end of user speech and the start of the LLM response.
Sources: [src/pipecat/processors/frameworks/rtvi/observer.py:537-565](src/pipecat/processors/frameworks/rtvi/observer.py#L537-L565)

## Service Actions and Tools

RTVI allows clients to interact with AI services through registered actions. This is often used for function calling or updating service parameters dynamically.

### Action Execution Flow
When a client sends an action, the `RTVIProcessor` identifies the target service and dispatches the request.

1. **Client Request**: The client sends an `action` message with a service name and action name.
2. **Processor Dispatch**: `RTVIProcessor` checks if the service is registered.
3. **Execution**: The processor executes the requested method on the service.
4. **Result Reporting**: The result is sent back to the client as an `action-result` message.

Sources: [src/pipecat/processors/frameworks/rtvi/processor.py:140-165](src/pipecat/processors/frameworks/rtvi/processor.py#L140-L165), [src/pipecat/processors/frameworks/rtvi/models.py:50-60](src/pipecat/processors/frameworks/rtvi/models.py#L50-L60)

### Tool and Context Updates
RTVI provides specific frames for updating LLM behavior without restarting the pipeline:
- **`LLMSetToolsFrame`**: Replaces the available function calling tools for the LLM.
- **`LLMUpdateContextFrame`**: Appends or replaces messages in the conversation history.

Sources: [src/pipecat/processors/frameworks/rtvi/processor.py:90-110](src/pipecat/processors/frameworks/rtvi/processor.py#L90-L110), [src/pipecat/cli/agent_templates/AGENTS.md:145-155](src/pipecat/cli/agent_templates/AGENTS.md#L145-L155)

## Implementation Details

### Frame Handling in RTVIProcessor
The processor inherits from `FrameProcessor` and overrides `process_frame` to handle RTVI-specific control frames.

```python
# src/pipecat/processors/frameworks/rtvi/processor.py:102-115
async def process_frame(self, frame: Frame, direction: FrameDirection):
    await super().process_frame(frame, direction)

    if isinstance(frame, LLMUpdateContextFrame):
        # Update internal context and notify services
        await self._handle_context_update(frame)
    elif isinstance(frame, LLMSetToolsFrame):
        # Update available tools
        await self._handle_set_tools(frame)

    await self.push_frame(frame, direction)
```

Sources: [src/pipecat/processors/frameworks/rtvi/processor.py:102-115](src/pipecat/processors/frameworks/rtvi/processor.py#L102-L115)

### Event Mapping in RTVIObserver
The observer maps internal frame types to RTVI event strings.

| Internal Frame | RTVI Event String |
| :--- | :--- |
| `UserStartedSpeakingFrame` | `"user-started-speaking"` |
| `UserStoppedSpeakingFrame` | `"user-stopped-speaking"` |
| `BotStartedSpeakingFrame` | `"bot-started-speaking"` |
| `BotStoppedSpeakingFrame` | `"bot-stopped-speaking"` |
| `TranscriptionFrame` | `"user-transcription"` |

Sources: [src/pipecat/processors/frameworks/rtvi/observer.py:150-250](src/pipecat/processors/frameworks/rtvi/observer.py#L150-L250)

## Conclusion
The Real-Time Voice Interface (RTVI) serves as a critical standardization layer in Pipecat. By decoupling the client interface from the pipeline implementation, it allows developers to build complex, low-latency voice applications that are easily observable and controllable. Through the `RTVIProcessor` and `RTVIObserver`, the system maintains a high-fidelity sync between the agent's internal state and the user interface.
Sources: [AGENTS.md:52-57](AGENTS.md#L52-L57), [src/pipecat/processors/frameworks/rtvi/processor.py](src/pipecat/processors/frameworks/rtvi/processor.py)
