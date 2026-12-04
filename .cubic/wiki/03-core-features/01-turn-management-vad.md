---
title: "Turn Management & VAD"
wiki_page_id: "turn-management-vad"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/audio/vad/vad_analyzer.py](src/pipecat/audio/vad/vad_analyzer.py)
- [src/pipecat/turns/user_turn_controller.py](src/pipecat/turns/user_turn_controller.py)
- [src/pipecat/turns/user_start/vad_user_turn_start_strategy.py](src/pipecat/turns/user_start/vad_user_turn_start_strategy.py)
- [src/pipecat/turns/user_stop/speech_timeout_user_turn_stop_strategy.py](src/pipecat/turns/user_stop/speech_timeout_user_turn_stop_strategy.py)
- [AGENTS.md](AGENTS.md)
</details>

# Turn Management & VAD

Turn Management and Voice Activity Detection (VAD) coordinate how a Pipecat agent detects when a user starts and stops speaking. This system manages the transition between user and assistant turns, ensuring natural conversational timing and handling interruptions.

The system uses specialized strategies and a central controller to monitor audio frames and transcriptions. When these components detect speech patterns, they emit control frames that trigger pipeline actions, such as clearing the assistant's speech queue when a user interrupts.
Sources: [AGENTS.md](AGENTS.md), [src/pipecat/turns/user_turn_controller.py](src/pipecat/turns/user_turn_controller.py)

## Voice Activity Detection (VAD)

VAD serves as the primary mechanism for identifying human speech within an audio stream. The `VADAnalyzer` abstract base class defines the interface for different VAD implementations. It processes audio frames and maintains a state representing whether speech is currently detected.

### VAD States and Logic
The VAD system tracks speech state using the `VADState` enumeration:
- **STARTING**: Speech detection has just begun.
- **SPEAKING**: Continuous speech is being detected.
- **STOPPING**: Speech detection has just ended.
- **QUIET**: No speech is currently detected.

The analyzer calculates speech probability for each audio frame. If the probability exceeds a configured threshold, the system transitions to a speaking state.
Sources: [src/pipecat/audio/vad/vad_analyzer.py:12-45](src/pipecat/audio/vad/vad_analyzer.py#L12-L45)

```mermaid
flowchart TD
    A[Audio Frame] --> B[VAD Analyzer]
    B --> C{Speech Prob > Threshold?}
    C -- Yes --> D[State: SPEAKING]
    C -- No --> E[State: QUIET]
    D --> F[Push UserStartedSpeakingFrame]
    E --> G[Push UserStoppedSpeakingFrame]
```

The diagram shows the logic flow from raw audio input to the emission of turn-taking control frames.
Sources: [src/pipecat/audio/vad/vad_analyzer.py](src/pipecat/audio/vad/vad_analyzer.py), [AGENTS.md](AGENTS.md)

## Turn Strategies

Pipecat separates turn detection into two distinct phases: detecting the start of a turn and detecting the end of a turn. Each phase uses a specific strategy class.

### User Turn Start Strategy
The `VADUserTurnStartStrategy` monitors the VAD state. When the VAD transitions to `STARTING` or `SPEAKING`, the strategy triggers a turn start. This action typically broadcasts an `InterruptionFrame` to stop any current assistant output.
Sources: [src/pipecat/turns/user_start/vad_user_turn_start_strategy.py:15-30](src/pipecat/turns/user_start/vad_user_turn_start_strategy.py#L15-L30)

### User Turn Stop Strategy
The `SpeechTimeoutUserTurnStopStrategy` determines when a user has finished speaking based on silence duration. It uses a timeout value to distinguish between brief pauses and the end of a turn. 
Sources: [src/pipecat/turns/user_stop/speech_timeout_user_turn_stop_strategy.py:15-45](src/pipecat/turns/user_stop/speech_timeout_user_turn_stop_strategy.py#L15-L45)

| Component | Description | Default Trigger |
| :--- | :--- | :--- |
| **Start Strategy** | Detects when the user begins speaking. | VAD state change to SPEAKING. |
| **Stop Strategy** | Detects when the user has finished their turn. | Silence duration exceeding timeout. |
Sources: [AGENTS.md](AGENTS.md), [src/pipecat/turns/user_turn_controller.py](src/pipecat/turns/user_turn_controller.py)

## User Turn Controller

The `UserTurnController` coordinates the start and stop strategies within the pipeline. It acts as a `FrameProcessor` that listens for VAD events and transcription updates to manage the conversation flow.

### Interaction Flow
1. **Start Detection**: The controller receives a notification from the VAD analyzer that speech has started. It calls the `UserTurnStartStrategy`.
2. **Interruption**: If speech is detected while the assistant is speaking, the controller broadcasts an `InterruptionFrame` both upstream and downstream to clear queues.
3. **Stop Detection**: The controller monitors silence. Once the `UserTurnStopStrategy` confirms the turn is over, it pushes a `UserStoppedSpeakingFrame`.

```mermaid
sequenceDiagram
    participant VAD as VAD Analyzer
    participant UTC as UserTurnController
    participant Pipe as Pipeline
    VAD->>UTC: VADState.SPEAKING
    UTC->>Pipe: InterruptionFrame (Broadcast)
    Note over UTC: User is speaking...
    VAD->>UTC: VADState.QUIET
    UTC->>UTC: Wait for Timeout
    UTC->>Pipe: UserStoppedSpeakingFrame
```

The sequence diagram illustrates how the `UserTurnController` manages the lifecycle of a user turn and triggers interruptions.
Sources: [src/pipecat/turns/user_turn_controller.py](src/pipecat/turns/user_turn_controller.py), [AGENTS.md](AGENTS.md)

## Configuration Parameters

Turn management behavior is customized through parameter objects passed to the strategies and analyzers.

### VAD Parameters
- **confidence**: Threshold for speech detection (0.0 to 1.0).
- **sample_rate**: The sample rate of the audio being analyzed.

### Turn Stop Parameters
The `SpeechTimeoutUserTurnStopStrategy` uses the following configuration:
- **min_speech_secs**: Minimum duration of speech required to consider it a valid turn.
- **speech_timeout_secs**: Duration of silence required after speech to trigger a turn stop.
Sources: [src/pipecat/audio/vad/vad_analyzer.py:48-60](src/pipecat/audio/vad/vad_analyzer.py#L48-L60), [src/pipecat/turns/user_stop/speech_timeout_user_turn_stop_strategy.py:20-30](src/pipecat/turns/user_stop/speech_timeout_user_turn_stop_strategy.py#L20-L30)

## Conclusion

Turn Management and VAD provide the sensory and logic layers required for real-time interaction. By using modular strategies for starting and stopping turns, the system allows developers to tune the "snappiness" or patience of the agent. The integration of VAD with the `UserTurnController` ensures that interruptions are handled gracefully, preventing the agent from speaking over the user.
Sources: [AGENTS.md](AGENTS.md), [src/pipecat/turns/user_turn_controller.py](src/pipecat/turns/user_turn_controller.py)
