---
title: "Core Extensions (IVR & Voicemail)"
wiki_page_id: "core-extensions"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [src/pipecat/cli/agent_templates/GETTING_STARTED.md](src/pipecat/cli/agent_templates/GETTING_STARTED.md)
- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
</details>

# Core Extensions (IVR & Voicemail)

Core Extensions in Pipecat provide specialized logic for handling common telephony and interactive voice scenarios. These include Interactive Voice Response (IVR) navigation and Voicemail detection, which are fundamental components for building business-ready phone assistants. Within the Pipecat framework, these extensions integrate as [FrameProcessors](#architecture) or specialized strategies within a conversation [Pipeline](#mental-model).

These extensions allow agents to handle complex dial systems, navigate menus using DTMF (Dual-Tone Multi-Frequency) tones, and manage the transition between live conversation and recorded messaging systems. They utilize the framework's voice-first architecture to manage speech recognition, text-to-speech, and low-latency interactions across various transports such as Twilio, Telnyx, and Daily PSTN.

Sources: [README.md:16-24](README.md#L16-L24), [src/pipecat/cli/agent_templates/AGENTS.md:52-59](src/pipecat/cli/agent_templates/AGENTS.md#L52-L59)

## Telephony and IVR Architecture

Telephony agents in Pipecat often require IVR capabilities to interact with legacy phone systems. The system uses serializers to convert frames to wire formats suitable for telephony providers. IVR functionality specifically relies on the handling of DTMF keypresses and structured menu navigation.

### Telephony Data Flow
Telephony interactions involve a specific pipeline order where the transport layer manages the input and output of audio and signaling data.

```mermaid
flowchart TD
    In[Transport Input] --> STT[Speech-to-Text]
    STT --> UA[User Context Aggregator]
    UA --> IVR[IVR / DTMF Handler]
    IVR --> LLM[LLM Service]
    LLM --> TTS[Text-to-Speech]
    TTS --> Out[Transport Output]
    Out --> AA[Assistant Context Aggregator]
```

The diagram above shows the standard cascade voice loop enhanced with an IVR/DTMF handling layer. 
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:143-156](src/pipecat/cli/agent_templates/AGENTS.md#L143-L156), [AGENTS.md:68-75](AGENTS.md#L68-L75)

### Key Telephony Components
Telephony extensions leverage specific serializers and transport parameters to interact with external providers.

| Component | Description | Relevant Providers |
| :--- | :--- | :--- |
| **Serializers** | Convert frames to wire formats like $\mu$-law audio. | Twilio, Telnyx, Plivo, Vonage |
| **DTMF Aggregator** | Collects and processes keypad tones into text frames. | All Telephony Transports |
| **Daily PSTN/SIP** | Handles direct dial-in and dial-out via Daily. | Daily |
| **FastAPI Websocket** | Standard transport for Twilio/Telnyx WebSocket streams. | Twilio, Telnyx |

Sources: [README.md:92-97](README.md#L92-L97), [AGENTS.md:77-80](AGENTS.md#L77-L80)

## Voicemail and Turn Detection

Managing the transition between a human caller and a voicemail system requires sophisticated turn-taking strategies. Pipecat uses `LLMUserAggregator` and `LLMAssistantAggregator` to manage these turns. Extensions for voicemail detection typically analyze the incoming audio stream for specific patterns or duration signatures indicative of an automated recording.

### Interaction States
The interaction between the bot and a phone system moves through several states managed by turn strategies.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> UserSpeaking: VAD Detection
    UserSpeaking --> Processing: UserStoppedSpeakingFrame
    Processing --> AssistantSpeaking: LLM/TTS Response
    AssistantSpeaking --> Idle: AssistantStoppedSpeakingFrame
    Processing --> VoicemailDetected: Detection Extension
    VoicemailDetected --> [*]: EndWorkerFrame
```

This state machine illustrates how a voicemail detection extension can interrupt the standard turn-taking flow to terminate a call or leave a message.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:204-209](src/pipecat/cli/agent_templates/AGENTS.md#L204-L209), [AGENTS.md:100-107](AGENTS.md#L100-L107)

### Configuration for Telephony Bots
Telephony-specific bots are scaffolded with unique configurations to handle dial-in and dial-out modes, which are critical for voicemail and IVR setups.

- **Dial-in Mode**: The bot waits for an incoming connection (e.g., a customer calling a support line).
- **Dial-out Mode**: The bot initiates a call (e.g., outbound sales or reminders), where voicemail detection is most frequently required.

Sources: [src/pipecat/cli/generators/project.py:175-190](src/pipecat/cli/generators/project.py#L175-L190), [src/pipecat/cli/agent_templates/GETTING_STARTED.md:30-45](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L30-L45)

## Implementation and Deployment

Core extensions are integrated into the `bot.py` entry point. When scaffolding a project for telephony, the Pipecat CLI generates specific `server_utils.py` and `server.py` files to manage the overhead of SIP domains or provider webhooks.

### Telephony Project Structure

```
my_telephony_bot/
├── server/
│   ├── bot.py           # Logic for IVR/Voicemail handling
│   ├── server.py        # Webhook/SIP management
│   ├── server_utils.py  # Telephony helper functions
│   └── .env             # Provider API keys (Twilio, etc.)
```

Sources: [src/pipecat/cli/generators/project.py:126-140](src/pipecat/cli/generators/project.py#L126-L140), [src/pipecat/cli/agent_templates/AGENTS.md:65-75](src/pipecat/cli/agent_templates/AGENTS.md#L65-L75)

### Termination Logic
IVR and voicemail systems often require the bot to terminate the call programmatically. This is achieved by pushing an `EndWorkerFrame` into the pipeline.

```python
async def end_call(params: FunctionCallParams):
    """End the call once the user has said goodbye or voicemail is left."""
    await params.result_callback({"success": True})
    # Pushing the frame downstream ensures queued audio flushes first
    await params.llm.push_frame(EndWorkerFrame())
```

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:191-201](src/pipecat/cli/agent_templates/AGENTS.md#L191-L201), [AGENTS.md:52-59](AGENTS.md#L52-L59)

## Summary

The Core Extensions for IVR and Voicemail enable Pipecat agents to function effectively within traditional telephony environments. By leveraging DTMF handling, specialized turn-taking strategies, and provider-specific serializers, these extensions bridge the gap between real-time multimodal AI and legacy phone systems. They are primarily implemented through the framework's `FrameProcessor` architecture and are supported by robust scaffolding in the Pipecat CLI to ensure correct deployment to both local and cloud environments.

Sources: [README.md:1-12](README.md#L1-L12), [src/pipecat/cli/agent_templates/AGENTS.md:13-25](src/pipecat/cli/agent_templates/AGENTS.md#L13-L25)
