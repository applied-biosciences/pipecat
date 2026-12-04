---
title: "Audio & Media Processing"
wiki_page_id: "audio-media-processing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [src/pipecat/audio/vad/silero.py](src/pipecat/audio/vad/silero.py)
- [examples/multi-worker/ui-worker/document-review/bot.py](examples/multi-worker/ui-worker/document-review/bot.py)
- [pyproject.toml](pyproject.toml)
</details>

# Audio & Media Processing

Audio and Media Processing in Pipecat refers to the orchestration of real-time audio/video streams, AI services, and conversation pipelines using a frame-based architecture. This system manages the transformation of raw signals into structured data for AI consumption and the synthesis of AI responses back into media formats for human interaction.

The processing layer integrates various utilities including Voice Activity Detection (VAD), audio filters (e.g., RNNoise), resamplers, and mixers. These components operate as **FrameProcessors** within a linear or parallel pipeline, ensuring low-latency multimodal interactions.

Sources: [AGENTS.md](AGENTS.md), [README.md](README.md)

## Core Architecture and Data Flow

Pipecat utilizes a frame-based pipeline where all data flows as **Frame** objects through a series of **FrameProcessors**. Audio data specifically moves through these processors to be filtered, analyzed for speech, and eventually passed to Speech-to-Text (STT) services or output devices.

```mermaid
flowchart TD
    In[Transport Input] --> VAD[VAD Analyzer]
    VAD --> STT[STT Service]
    STT --> Agg[User Context Aggregator]
    Agg --> LLM[LLM Service]
    LLM --> TTS[TTS Service]
    TTS --> Out[Transport Output]
    Out --> AsstAgg[Assistant Context Aggregator]
```

The diagram shows the canonical "cascade" voice loop where audio enters through a transport and flows through processing stages.
Sources: [AGENTS.md](AGENTS.md), [examples/multi-worker/ui-worker/document-review/bot.py:350-360](examples/multi-worker/ui-worker/document-review/bot.py#L350-L360)

## Audio Processing Components

### Voice Activity Detection (VAD)
VAD is critical for identifying when a user starts and stops speaking. Pipecat primarily uses the `SileroVADAnalyzer` for this purpose. The analyzer pushes `UserStartedSpeakingFrame` and `UserStoppedSpeakingFrame` signals to manage turn-taking and interruptions.

*  **VAD Strategies**: Strategies like `VADUserTurnStartStrategy` trigger interruptions by broadcasting an `InterruptionFrame` upstream and downstream.
*  **Implementation**: VAD is typically integrated into the `LLMUserAggregator` via the `LLMContextAggregatorPair`.

Sources: [AGENTS.md](AGENTS.md), [src/pipecat/audio/vad/silero.py](src/pipecat/audio/vad/silero.py), [examples/multi-worker/ui-worker/document-review/bot.py:346-348](examples/multi-worker/ui-worker/document-review/bot.py#L346-L348)

### Filters and Utilities
Pipecat supports several third-party and internal utilities for audio enhancement. These are integrated as optional dependencies in the framework.

| Category | Supported Services / Libraries |
| :--- | :--- |
| **VAD** | Silero VAD |
| **Filters** | Krisp Viva, Koala, ai-coustics, RNNoise |
| **Resampling** | Soxr |
| **Telephony** | μ-law encoding (via serializers) |

Sources: [README.md](README.md), [pyproject.toml:68-124](pyproject.toml#L68-L124)

## Media Service Categories

The media processing system supports a wide range of AI services grouped by modality.

### Speech Services
*  **Speech-to-Text (STT)**: Providers like Deepgram, AssemblyAI, and OpenAI Whisper convert audio frames into text frames.
*  **Text-to-Speech (TTS)**: Providers like Cartesia, ElevenLabs, and AWS Polly convert text responses back into audio buffers.
*  **Speech-to-Speech (S2S)**: Real-time multimodal models (e.g., OpenAI Realtime, Gemini Multimodal Live) combine these steps into a single service, removing the need for separate STT/TTS processors in the pipeline.

Sources: [README.md](README.md), [AGENTS.md](AGENTS.md)

### Video and Vision
*  **Vision**: Models like Moondream or Google Imagen process video/image frames to provide descriptions.
*  **Video Generation**: Integration with HeyGen, Tavus, and Simli allows for generating video avatars in response to AI-generated speech.

Sources: [README.md](README.md)

## Implementation Example: Voice Bot Pipeline

A standard voice bot implementation wires audio processing components within the `run_bot` function. The example below demonstrates setting up a transport with Silero VAD, Deepgram STT, and Cartesia TTS.

```python
async def run_bot(transport: BaseTransport, runner_args: RunnerArguments):
    stt = DeepgramSTTService(api_key=os.environ["DEEPGRAM_API_KEY"])
    tts = CartesiaTTSService(api_key=os.environ["CARTESIA_API_KEY"])
    
    # Initialize Context and VAD
    context = LLMContext(tools=[])
    aggregators = LLMContextAggregatorPair(
        context,
        user_params=LLMUserAggregatorParams(vad_analyzer=SileroVADAnalyzer()),
    )

    pipeline = Pipeline([
        transport.input(),
        stt,
        aggregators.user(),
        llm,
        tts,
        transport.output(),
        aggregators.assistant(),
    ])
```

Sources: [examples/multi-worker/ui-worker/document-review/bot.py:335-365](examples/multi-worker/ui-worker/document-review/bot.py#L335-L365)

## Advanced Processing Patterns

### Interruption Handling
Interruptions occur when any processor calls `await self.broadcast_interruption()`. This broadcasts an `InterruptionFrame` which clears internal queues of non-critical frames, allowing the bot to stop speaking and listen to new user input immediately.

### Context Aggregation
Turn management is handled by the `LLMUserAggregator` and `LLMAssistantAggregator`. These components ensure that the conversation context is updated correctly based on what the user said (STT output) and what the bot actually spoke (TTS output pushed to transport).

Sources: [AGENTS.md](AGENTS.md)

## Summary
Audio & Media Processing in Pipecat provides a modular, low-latency framework for building multimodal agents. By leveraging a frame-based pipeline, developers can easily swap VAD analyzers, audio filters, and AI services to suit specific application needs, ranging from simple voice assistants to complex multi-agent systems with video avatars.
