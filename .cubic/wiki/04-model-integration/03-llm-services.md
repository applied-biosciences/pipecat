---
title: "Large Language Models (LLM)"
wiki_page_id: "llm-services"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/services/llm_service.py](src/pipecat/services/llm_service.py)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/registry/service_metadata.py](src/pipecat/cli/registry/service_metadata.py)
- [src/pipecat/cli/registry/_configs.py](src/pipecat/cli/registry/_configs.py)
- [COMMUNITY_INTEGRATIONS.md](COMMUNITY_INTEGRATIONS.md)
</details>

# Large Language Models (LLM)

Large Language Models (LLM) in Pipecat provide the reasoning and text generation layer for conversational agents. They process conversation context and generate responses that are typically passed to a Text-to-Speech (TTS) service or a transport output. The framework integrates with over 25 LLM providers, including OpenAI, Anthropic, Google Gemini, and AWS Bedrock, through a modular service architecture.

LLM services operate as `FrameProcessors` within a pipeline. They receive `LLMContextFrame` objects, which contain the conversation history and available tools, and emit a sequence of response frames containing generated text or tool calls.

Sources: [README.md:104](README.md#L104), [AGENTS.md:144](AGENTS.md#L144), [src/pipecat/cli/registry/service_metadata.py:447-601](src/pipecat/cli/registry/service_metadata.py#L447-L601)

## Architecture and Data Flow

The LLM service sits in the middle of the conversational loop. In a standard cascade pipeline, it receives text from a Speech-to-Text (STT) service via a context aggregator and sends its output to a TTS service.

### Pipeline Sequence
The following diagram illustrates the flow of frames through a standard LLM-based pipeline.

```mermaid
graph TD
    A[Transport Input] --> B[STT Service]
    B --> C[User Context Aggregator]
    C --> D[LLM Service]
    D --> E[TTS Service]
    E --> F[Transport Output]
    F --> G[Assistant Context Aggregator]
```

The Assistant Aggregator is placed after the Transport Output to ensure it only records text that was successfully delivered to the user.
Sources: [AGENTS.md:154-170](AGENTS.md#L154-L170)

### Frame Sequence
When processing a request, LLM services must emit a specific sequence of frames to maintain pipeline state:
1.  **LLMFullResponseStartFrame**: Signals the beginning of a new response.
2.  **LLMTextFrame**: Contains tokens of generated text, typically streamed.
3.  **LLMFullResponseEndFrame**: Signals the completion of the response.

Reasoning models may also emit **LLMThoughtStartFrame**, **LLMThoughtTextFrame**, and **LLMThoughtEndFrame** for chain-of-thought content.
Sources: [COMMUNITY_INTEGRATIONS.md:118-130](COMMUNITY_INTEGRATIONS.md#L118-L130)

## Core Components

### LLMService Base Class
The `LLMService` is the abstract base for all provider integrations. It manages the processing of context and the execution of tools. Key methods include:
*  `_process_context(context: LLMContext)`: The primary method implemented by provider-specific services to handle LLM requests.
*  `process_frame(frame)`: Extracts context from `LLMContextFrame` and triggers `_process_context`.

Sources: [src/pipecat/services/llm_service.py:129](src/pipecat/services/llm_service.py#L129), [COMMUNITY_INTEGRATIONS.md:107-111](COMMUNITY_INTEGRATIONS.md#L107-L111)

### LLMContext and Aggregators
Conversation history is managed by `LLMContext`, which stores a list of messages. `LLMContextAggregatorPair` provides two specialized processors:
*  **User Aggregator**: Accumulates user turns (from STT) into the context.
*  **Assistant Aggregator**: Accumulates bot responses (from the LLM) into the context.

Sources: [AGENTS.md:171-174](AGENTS.md#L171-L174), [src/pipecat/cli/registry/service_metadata.py:114](src/pipecat/cli/registry/service_metadata.py#L114)

## Configuration and Settings

LLM services use a `Settings` dataclass to manage runtime-updatable parameters. This allows the pipeline to change model behavior mid-session without rebuilding the service.

### Common LLM Settings
| Parameter | Description | Default Source |
| :--- | :--- | :--- |
| `model` | The specific model identifier (e.g., `gpt-4o`) | `os.getenv` |
| `system_instruction` | Durable rules defining bot identity and constraints | `DEFAULT_SYSTEM_INSTRUCTION` |
| `temperature` | Controls randomness of output | Provider-specific |

Sources: [src/pipecat/cli/registry/service_metadata.py:447-601](src/pipecat/cli/registry/service_metadata.py#L447-L601), [COMMUNITY_INTEGRATIONS.md:204-219](COMMUNITY_INTEGRATIONS.md#L204-L219)

### System Instructions
Pipecat enforces a specific constraint for voice-based LLMs: instructions must avoid formatting that cannot be spoken, such as emojis or markdown bullet points. The default instruction is:
> "You are a helpful assistant in a voice conversation. Your responses will be spoken aloud, so avoid emojis, bullet points, or other formatting that can't be spoken. Respond to what the user said in a creative, helpful, and brief way."

Sources: [src/pipecat/cli/registry/service_metadata.py:18](src/pipecat/cli/registry/service_metadata.py#L18), [AGENTS.md:180-185](AGENTS.md#L180-L185)

## Function Calling (Tools)

Tools allow LLMs to interact with external systems. In Pipecat, a tool is a standard Python `async` function.

### Implementation Pattern
1.  **Define**: Annotate a function with the `@tool` decorator (in an `LLMWorker`) or pass it to the `LLMContext`.
2.  **Schema**: The function name, typed signature, and docstring automatically generate the tool schema for the LLM.
3.  **Execution**: When the LLM requests a tool call, the service executes the function and returns the result to the context via `params.result_callback`.

```python
async def get_weather(params: FunctionCallParams, location: str):
    """Get the current weather for a location.
    Args:
        location: The city and state, e.g. San Francisco, CA
    """
    await params.result_callback({"temp": 72, "unit": "F"})
```

Sources: [AGENTS.md:195-207](AGENTS.md#L195-L207), [src/pipecat/services/llm_service.py:47-68](src/pipecat/services/llm_service.py#L47-L68)

## Realtime LLM Services

Realtime services (Speech-to-Speech) consolidate STT, LLM reasoning, and TTS into a single provider-managed loop. These services bypass the standard STT/TTS pipeline components.

### Realtime Pipeline Flow

```mermaid
graph TD
    A[Transport Input] --> B[User Context Aggregator]
    B --> C[Realtime LLM Service]
    C --> D[Transport Output]
    D --> E[Assistant Context Aggregator]
```

Sources: [AGENTS.md:165-170](AGENTS.md#L165-L170), [src/pipecat/cli/registry/service_metadata.py:557-601](src/pipecat/cli/registry/service_metadata.py#L557-L601)

## Summary

The Large Language Model (LLM) system in Pipecat provides the intelligence for multimodal agents through a frame-based pipeline architecture. By utilizing `LLMContext` for memory management and a standardized tool-calling interface, it enables complex interactions across a wide variety of AI providers. Developers can configure models via `Settings` and control agent behavior through specialized `system_instruction` prompts tailored for voice-first interactions.
