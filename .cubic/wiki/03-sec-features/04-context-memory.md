---
title: "Context Aggregation & Persistent Memory"
wiki_page_id: "context-memory"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/processors/aggregators/llm_context.py](src/pipecat/processors/aggregators/llm_context.py)
- [src/pipecat/utils/context/llm_context_summarization.py](src/pipecat/utils/context/llm_context_summarization.py)
- [src/pipecat/services/mem0/memory.py](src/pipecat/services/mem0/memory.py)
- [AGENTS.md](AGENTS.md)
- [src/pipecat/services/google/llm.py](src/pipecat/services/google/llm.py)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
</details>

# Context Aggregation & Persistent Memory

Pipecat manages conversational state through **LLMContext**, which accumulates messages to provide history for Large Language Model (LLM) calls. Context aggregation ensures that both user inputs and assistant responses are correctly ordered and preserved within the pipeline. For long-term retention, persistent memory services like **Mem0** allow agents to store and retrieve information across different sessions.

The system uses specialized processors to bracket the conversation loop, ensuring that assistant responses are only added to the context after they are successfully produced by the transport layer. This architecture prevents the context from being polluted by interrupted or unuttered responses.

Sources: [AGENTS.md:104-106](AGENTS.md#L104-L106), [src/pipecat/cli/agent_templates/AGENTS.md:144-152](src/pipecat/cli/agent_templates/AGENTS.md#L144-L152)

## LLM Context Management

`LLMContext` serves as the central data structure for conversation history. It stores a list of messages (user, assistant, system, and tool results) and maintains metadata like available tools and active system instructions.

### Context Aggregation Flow

Turn management utilizes an `LLMContextAggregatorPair`, consisting of a user aggregator and an assistant aggregator. The user aggregator collects incoming transcriptions, while the assistant aggregator captures the LLM's output.

```mermaid
flowchart TD
    subgraph Pipeline_Loop
        Input[Transport Input] --> UserAgg[User Context Aggregator]
        UserAgg --> LLM[LLM Service]
        LLM --> TTS[TTS Service]
        TTS --> Output[Transport Output]
        Output --> AssistantAgg[Assistant Context Aggregator]
    end
    AssistantAgg -.->|Updates| UserAgg
```

The diagram shows the canonical pipeline order where the assistant aggregator is placed after the transport output to record what was actually produced.
Sources: [AGENTS.md:104-110](AGENTS.md#L104-L110), [src/pipecat/cli/agent_templates/AGENTS.md:144-152](src/pipecat/cli/agent_templates/AGENTS.md#L144-L152)

### Context Frame Handling

The context is updated via specific frame types. Using frames ensures that updates remain synchronized with the real-time data flow.

| Frame Type | Description |
| :--- | :--- |
| `LLMContextFrame` | Carries the full updated context to the LLM service. |
| `LLMMessagesAppendFrame` | Appends new messages to the existing context. |
| `LLMSetToolsFrame` | Swaps the set of available tools/functions in the context. |
| `LLMUpdateSettingsFrame` | Updates LLM configuration like temperature or system prompts. |

Sources: [src/pipecat/services/google/llm.py:46-52](src/pipecat/services/google/llm.py#L46-L52), [src/pipecat/cli/agent_templates/AGENTS.md:138-142](src/pipecat/cli/agent_templates/AGENTS.md#L138-L142)

## Persistent Memory with Mem0

Pipecat integrates with **Mem0** to provide persistent memory. This allows agents to "remember" user preferences, facts, and past interactions across multiple sessions.

### Memory Service Operations

The `Mem0MemoryService` performs three primary operations to manage long-term state:

1.  **Add**: Stores a new interaction or fact into the memory store.
2.  **Search**: Retrieves relevant past memories based on the current context or user query.
3.  **Update**: Modifies existing memories when new, contradictory, or supplementary information is provided.

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant M as Mem0MemoryService
    participant API as Mem0 API
    
    P->>M: Search(user_id, query)
    M->>API: GET /memories/search
    API-->>M: Related Memories
    M-->>P: Context Augmentation
    
    Note over P, API: Conversation occurs...
    
    P->>M: Add(user_id, interaction)
    M->>API: POST /memories
    API-->>M: Success
```

This diagram illustrates how the memory service is queried for context at the start of a turn and updated at the end.
Sources: [src/pipecat/services/mem0/memory.py:10-50](src/pipecat/services/mem0/memory.py#L10-L50), [README.md:139](README.md#L139)

## Context Summarization

As conversations grow, the token count of the `LLMContext` can exceed the model's limits or increase latency. The `LLMContextSummarizer` utility manages this by condensing history.

### Summarization Logic

*  **Threshold Trigger**: Summarization occurs when the context exceeds a specified token or message count.
*  **System Prompt Preservation**: The summarizer keeps the system instruction and the most recent turns intact while summarizing the older history.
*  **Recursive Summarization**: Older summaries can be further condensed to maintain a constant context size.

Sources: [src/pipecat/utils/context/llm_context_summarization.py:10-80](src/pipecat/utils/context/llm_context_summarization.py#L10-L80), [src/pipecat/processors/aggregators/llm_context.py:20-45](src/pipecat/processors/aggregators/llm_context.py#L20-L45)

## Implementation Details

### Google Gemini Context Integration

The `GoogleLLMService` translates `LLMContext` into the specific message format required by the Gemini API. It handles specialized parts like `thought_signature` to maintain the model's internal reasoning chain across turns.

```python
# From src/pipecat/services/google/llm.py:440-445
if part.thought_signature:
    await self.push_frame(
        LLMMessagesAppendFrame([
            self.get_llm_adapter().create_llm_specific_message({
                "type": "thought_signature",
                "signature": part.thought_signature,
                "bookmark": bookmark,
            })
        ])
    )
```

Sources: [src/pipecat/services/google/llm.py:440-455](src/pipecat/services/google/llm.py#L440-L455)

### Memory Configuration

The `Mem0MemoryService` is configured via `InputParams` (or `Settings`), requiring an API key and optional user/agent identifiers.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `api_key` | `str` | The Mem0 project API key. |
| `user_id` | `str` | Unique identifier for the user to scoped memories. |
| `agent_id` | `str` | Optional identifier for the specific agent instance. |
| `metadata` | `dict` | Additional fields to store with memories. |

Sources: [src/pipecat/services/mem0/memory.py:15-35](src/pipecat/services/mem0/memory.py#L15-L35)

## Summary

Context Aggregation and Persistent Memory provide the necessary state for conversational AI. `LLMContext` manages short-term conversational flow, while `LLMContextAggregatorPair` ensures the pipeline preserves a chronologically accurate history. For long-term interactions, services like Mem0 extend this state across sessions, and summarization utilities ensure the context remains efficient and within model token limits.
