---
title: "Audio Processing, VAD & Filters"
wiki_page_id: "audio-processing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/audio/vad/vad_analyzer.py](src/pipecat/audio/vad/vad_analyzer.py)
- [src/pipecat/audio/filters/krisp_viva_filter.py](src/pipecat/audio/filters/krisp_viva_filter.py)
- [src/pipecat/audio/filters/rnnoise_filter.py](src/pipecat/audio/filters/rnnoise_filter.py)
- [src/pipecat/audio/resamplers/base_audio_resampler.py](src/pipecat/audio/resamplers/base_audio_resampler.py)
- [src/pipecat/audio/turn/krisp_viva_turn.py](src/pipecat/audio/turn/krisp_viva_turn.py)
- [scripts/krisp/test_krisp_viva_filter_audiofile.py](scripts/krisp/test_krisp_viva_filter_audiofile.py)
</details>

# Audio Processing, VAD & Filters

Pipecat provides a robust suite of audio processing utilities to handle real-time voice interactions. The system includes Voice Activity Detection (VAD) for identifying human speech, audio filters for noise suppression, and resamplers for sample rate conversion. These components ensure high-quality audio input for downstream services like Speech-to-Text (STT) and Large Language Models (LLMs).

## Voice Activity Detection (VAD)

Voice Activity Detection (VAD) identifies periods of human speech in an audio stream. The `VADAnalyzer` class serves as the base for implementing specific VAD algorithms. It processes audio frames and maintains internal state to determine if a user has started or stopped speaking.

### VAD State Management
The `VADAnalyzer` uses a state machine to track speech activity, transitioning between `QUIET`, `STARTING`, `SPEAKING`, and `STOPPING` states based on confidence levels and configured duration thresholds.

```mermaid
stateDiagram-v2
    [*] --> QUIET
    QUIET --> STARTING: confidence > threshold
    STARTING --> SPEAKING: start_secs reached
    STARTING --> QUIET: confidence < threshold
    SPEAKING --> STOPPING: confidence < threshold
    STOPPING --> QUIET: stop_secs reached
    STOPPING --> SPEAKING: confidence > threshold
```

*This diagram illustrates the state transitions within the VAD analyzer based on confidence scores and timing parameters.*
Sources: [src/pipecat/audio/vad/vad_analyzer.py:12-19](src/pipecat/audio/vad/vad_analyzer.py#L12-L19)

### Key VAD Configuration
VAD behavior is controlled by `VADParams`, which define the sensitivity and timing for turn detection.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `confidence` | float | Probability threshold (0.0 to 1.0) to consider audio as speech. |
| `start_secs` | float | Seconds of continuous speech required to trigger a "started speaking" event. |
| `stop_secs` | float | Seconds of continuous silence required to trigger a "stopped speaking" event. |

Sources: [src/pipecat/audio/vad/vad_analyzer.py:27-33](src/pipecat/audio/vad/vad_analyzer.py#L27-L33)

## Audio Filters

Audio filters enhance the input signal by removing background noise or performing advanced processing like Text-to-Speech (TTS) detection.

### RNNoise Filter
The `RNNoiseFilter` provides deep learning-based noise suppression. It requires input audio to be 16-bit PCM at a 48kHz sample rate.

*  **Sample Rate:** Strictly 48,000 Hz.
*  **Frame Size:** Processes audio in 480-sample chunks (10ms).
Sources: [src/pipecat/audio/filters/rnnoise_filter.py:17-25](src/pipecat/audio/filters/rnnoise_filter.py#L17-L25)

### Krisp VIVA Filter
`KrispVivaFilter` implements advanced noise cancellation and optional TTS detection. It allows the system to delay noise cancellation until it confirms the audio is not synthetic speech.

```mermaid
flowchart TD
    In[Audio Input] --> TTS_Check{TTS Model Set?}
    TTS_Check -- Yes --> Detect[Detect TTS Prob]
    Detect --> Threshold{Prob > Threshold?}
    Threshold -- Yes --> Bypass[Bypass Filter]
    Threshold -- No --> Timeout{Timeout Reached?}
    Timeout -- No --> Bypass
    Timeout -- Yes --> NC[Apply Noise Cancellation]
    TTS_Check -- No --> NC
    NC --> Out[Audio Output]
    Bypass --> Out
```

*This flow diagram shows how the Krisp VIVA filter handles audio when TTS detection is enabled.*
Sources: [src/pipecat/audio/filters/krisp_viva_filter.py:108-161](src/pipecat/audio/filters/krisp_viva_filter.py#L108-L161), [scripts/krisp/test_krisp_viva_filter_audiofile.py:145-170](scripts/krisp/test_krisp_viva_filter_audiofile.py#L145-L170)

### Krisp VIVA Configuration

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `noise_suppression_level` | int | Level of suppression from 0 to 100. |
| `tts_model_path` | str | Path to the `.kef` model for detecting synthetic speech. |
| `tts_threshold` | float | Probability threshold for TTS detection. |
| `tts_detection_timeout` | float | Maximum seconds to wait for TTS detection before enabling NC. |

Sources: [src/pipecat/audio/filters/krisp_viva_filter.py:33-54](src/pipecat/audio/filters/krisp_viva_filter.py#L33-L54)

## Turn Detection

Turn detection determines when a user has finished their conversational turn. The `KrispVivaTurn` analyzer uses specialized models to predict turn completion probabilities.

### Krisp VIVA Turn Analyzer
This component analyzes audio frames to emit turn states. It tracks if speech has been triggered and calculates the probability that a turn is complete.

*  **States:** `STILL_SPEAKING` (0) or `COMPLETE` (1).
*  **Audio Appending:** `append_audio(audio, is_speech)` takes raw bytes and a VAD flag.
Sources: [src/pipecat/audio/turn/krisp_viva_turn.py:15-30](src/pipecat/audio/turn/krisp_viva_turn.py#L15-L30), [src/pipecat/audio/turn/krisp_viva_turn.py:75-90](src/pipecat/audio/turn/krisp_viva_turn.py#L75-L90)

## Audio Resampling

The `BaseAudioResampler` provides the interface for sample rate conversion, which is necessary when services (like RNNoise) require specific frequencies. Subclasses implement the `resample(audio, num_frames)` method to transform audio buffers between `input_sample_rate` and `output_sample_rate`.

Sources: [src/pipecat/audio/resamplers/base_audio_resampler.py:10-25](src/pipecat/audio/resamplers/base_audio_resampler.py#L10-L25)

## Summary

The audio processing layer in Pipecat orchestrates VAD, noise filtering, and turn detection to provide clean, actionable speech data. By utilizing components like `VADAnalyzer`, `KrispVivaFilter`, and `RNNoiseFilter`, the framework handles environmental noise and conversational timing effectively. The use of state machines and specific duration thresholds allows for high precision in real-time voice applications.
