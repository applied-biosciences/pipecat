---
title: "Turn Management & Interruption Handling"
wiki_page_id: "turn-management"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/turns/user\_turn\_controller.py](src/pipecat/turns/user_turn_controller.py)
- [src/pipecat/turns/user\_mute/base\_user\_mute\_strategy.py](src/pipecat/turns/user_mute/base_user_mute_strategy.py)
- [src/pipecat/turns/user\_start/base\_user\_turn\_start\_strategy.py](src/pipecat/turns/user_start/base_user_turn_start_strategy.py)
- [src/pipecat/turns/user\_stop/base\_user\_turn\_stop\_strategy.py](src/pipecat/turns/user_stop/base_user_turn_stop_strategy.py)
- [src/pipecat/audio/turn/smart\_turn/base\_smart\_turn.py](src/pipecat/audio/turn/smart_turn/base_smart_turn.py)
- [AGENTS.md](AGENTS.md)
</details>

# Turn Management & Interruption Handling

Turn management in Pipecat orchestrates the flow of conversation between a user and an AI agent. It detects when a user begins and finishes speaking and manages interruptions by broadcasting signals to clear in-flight processing. This system ensures natural turn-taking by coordinating Voice Activity Detection (VAD), transcription analysis, and smart-turn strategies.

Sources: [AGENTS.md](AGENTS.md), [src/pipecat/turns/user_turn_controller.py](src/pipecat/turns/user_turn_controller.py)

## Architecture Overview

The system relies on a modular architecture of strategies and a central controller. Strategies determine "when" a turn state changes, while the `UserTurnController` manages the state of the user's turn (e.g., IDLE, SPEAKING) and handles transitions.

### Key Components

| Component | Description |
| :--- | :--- |
| **UserTurnController** | Manages the current user turn state and coordinates start/stop strategies. |
| **UserTurnStartStrategy** | Detects the beginning of a user turn (e.g., via VAD or transcription). |
| **UserTurnStopStrategy** | Detects the end of a user turn (e.g., via silence or completion of thought). |
| **UserMuteStrategy** | Determines if user input should be ignored based on bot state. |
| **Interruption Handling** | Broadcasts `InterruptionFrame` to stop downstream/upstream work when a barge-in occurs. |

Sources: [src/pipecat/turns/user_turn_controller.py](src/pipecat/turns/user_turn_controller.py), [AGENTS.md](AGENTS.md)

## Turn Detection Strategies

Pipecat uses distinct strategies for starting and stopping turns. These strategies push `UserStartedSpeakingFrame` and `UserStoppedSpeakingFrame` respectively.

### Turn Start Detection
The `BaseUserTurnStartStrategy` provides an interface for detecting user speech. Strategies often leverage VAD (Voice Activity Detection). When a start is detected, the system triggers an interruption if the bot is currently speaking.

Sources: [src/pipecat/turns/user_start/base_user_turn_start_strategy.py](src/pipecat/turns/user_start/base_user_turn_start_strategy.py), [AGENTS.md](AGENTS.md)

### Turn Stop Detection
The `BaseUserTurnStopStrategy` determines when the user has finished their turn. A common implementation is the `SmartTurn` analyzer, which uses transcripts to detect if a user has finished a sentence or is merely pausing.

```mermaid
graph TD
    A[Audio/Transcript Input] --> B{User Speaking?}
    B -- Yes --> C[Wait for Stop Strategy]
    C --> D{Stop Detected?}
    D -- No --> C
    D -- Yes --> E[Push UserStoppedSpeakingFrame]
    E --> F[Trigger LLM Response]
```

The diagram shows the logic flow for detecting the end of a user turn.
Sources: [src/pipecat/turns/user_stop/base_user_turn_stop_strategy.py](src/pipecat/turns/user_stop/base_user_turn_stop_strategy.py), [src/pipecat/audio/turn/smart_turn/base_smart_turn.py](src/pipecat/audio/turn/smart_turn/base_smart_turn.py)

## Interruption Handling

Interruptions occur when a user starts speaking while the bot is still processing or outputting audio (barge-in). Any processor can trigger an interruption by calling `broadcast_interruption()`.

### Interruption Flow
1. **Detection**: A `UserTurnStartStrategy` (e.g., `VADUserTurnStartStrategy`) detects user speech.
2. **Signal**: An `InterruptionFrame` is broadcasted both upstream and downstream.
3. **Queue Clearing**: Frame processors remove in-flight frames from internal queues.
4. **Uninterruptible Frames**: Certain frames, such as `EndFrame` and `StopFrame`, are preserved during interruptions to maintain pipeline integrity.

```mermaid
sequenceDiagram
    participant U as User
    participant V as StartStrategy
    participant P as Pipeline
    participant B as Bot Output
    Note over U, B: Bot is currently speaking
    U->>V: Starts Speaking
    V->>P: broadcast_interruption()
    P->>B: InterruptionFrame (Downstream)
    B--x B: Stop Audio Output
    P->>P: Clear Queues (Upstream/Downstream)
```

The sequence diagram illustrates how a user start event triggers a broadcast that halts bot output.
Sources: [AGENTS.md](AGENTS.md), [src/pipecat/turns/user_turn_controller.py](src/pipecat/turns/user_turn_controller.py)

## State Management

The `UserTurnController` tracks the conversation state using the `UserTurnState` enumeration. It ensures that turn events occur in a logical sequence and prevents redundant triggers.

### User Turn States
*  **IDLE**: No user activity detected.
*  **SPEAKING**: User is currently speaking; bot should listen or be interrupted.

The controller facilitates "Mute" strategies to ignore user input under specific conditions, such as when the bot is performing a critical uninterruptible task.

Sources: [src/pipecat/turns/user_turn_controller.py:17-25](src/pipecat/turns/user_turn_controller.py#L17-L25), [src/pipecat/turns/user_mute/base_user_mute_strategy.py](src/pipecat/turns/user_mute/base_user_mute_strategy.py)

## Summary

Turn Management in Pipecat is a frame-driven system coordinated by the `UserTurnController`. By separating start and stop logic into pluggable strategies, the framework supports various modalities including simple VAD and complex transcript-based smart-turn detection. Interruption handling is integrated directly into the turn-start phase, allowing the agent to react instantly to user barge-ins by broadcasting control frames that clear the processing pipeline.

Sources: [AGENTS.md](AGENTS.md), [src/pipecat/turns/user_turn_controller.py](src/pipecat/turns/user_turn_controller.py)
