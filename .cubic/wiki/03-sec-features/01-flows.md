---
title: "Pipecat Flows & State Management"
wiki_page_id: "flows"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/flows/manager.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/flows/manager.py)
- [src/pipecat/flows/actions.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/flows/actions.py)
- [src/pipecat/flows/adapters.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/flows/adapters.py)
- [examples/flows/README.md](https://github.com/pipecat-ai/pipecat/blob/main/examples/flows/README.md)
- [examples/flows/podcast_interview.py](https://github.com/pipecat-ai/pipecat/blob/main/examples/flows/podcast_interview.py)
- [AGENTS.md](https://github.com/pipecat-ai/pipecat/blob/main/AGENTS.md)
</details>

# Pipecat Flows & State Management

Pipecat Flows is a structured-conversation framework integrated into the Pipecat ecosystem. It enables developers to build predefined or dynamic conversation paths by managing state and Large Language Model (LLM) interactions through a directed graph of nodes and transitions.

The system handles the complexities of context aggregation, function registration, and state transitions, allowing for complex dialog systems like medical intake, food ordering, or structured interviews. Sources: [examples/flows/README.md](examples/flows/README.md), [AGENTS.md:329-335](AGENTS.md#L329-L335)

## Architecture and Core Components

Pipecat Flows operates as a state machine layered over the standard frame-based pipeline. It uses a `FlowManager` to coordinate between the running `PipelineWorker`, the LLM service, and the conversation context. Sources: [src/pipecat/flows/manager.py](src/pipecat/flows/manager.py), [AGENTS.md:329-331](AGENTS.md#L329-L331)

### Flow Components

| Component | Description |
| :--- | :--- |
| **Node** | A discrete state in the conversation represented by `NodeConfig`. Each node has its own system instructions, task messages, and available tools. |
| **FlowManager** | The central orchestrator that manages transitions, initializes nodes, and updates the LLM context. |
| **Actions** | Predefined behaviors (e.g., ending a conversation) triggered after node transitions or function calls. |
| **Adapters** | Translation layers that convert Pipecat flow definitions into provider-specific formats (e.g., OpenAI or Anthropic). |

Sources: [src/pipecat/flows/manager.py:27-50](src/pipecat/flows/manager.py#L27-L50), [src/pipecat/flows/actions.py](src/pipecat/flows/actions.py), [examples/flows/README.md](examples/flows/README.md)

### Node Configuration Logic
A `NodeConfig` defines the environment for a specific conversation state. When a node becomes active, the `FlowManager` pushes a `LLMSetToolsFrame` to update the available functions and modifies the `LLMContext` with the node's specific `role_message` and `task_messages`. Sources: [src/pipecat/flows/manager.py:110-143](src/pipecat/flows/manager.py#L110-L143), [AGENTS.md:289-291](AGENTS.md#L289-L291)

```mermaid
graph TD
    A[Start Node] -->|Function Call| B(FlowManager)
    B --> C{Transition?}
    C -->|Yes| D[New NodeConfig]
    D --> E[Update LLM Tools]
    D --> F[Update System Instructions]
    F --> G[Trigger LLM Response]
```

The diagram shows the transition flow where a function call triggers the `FlowManager` to switch states, updating tools and instructions for the LLM. Sources: [src/pipecat/flows/manager.py:110-150](src/pipecat/flows/manager.py#L110-L150), [examples/flows/podcast_interview.py:100-150](examples/flows/podcast_interview.py#L100-L150)

## State Management and Transitions

Transitions occur primarily through "direct functions"—async functions where the schema is derived from signatures and docstrings. These functions return a result and the next `NodeConfig` to the `FlowManager`. Sources: [examples/flows/README.md](examples/flows/README.md), [examples/flows/podcast_interview.py:65-90](examples/flows/podcast_interview.py#L65-L90)

### Interaction Sequence
1. **User Input:** User speech is transcribed and aggregated into the context.
2. **Function Execution:** The LLM selects a tool defined in the current node.
3. **Manager Intervention:** The `FlowManager` intercepts the tool result. If the tool returns a new `NodeConfig`, the manager performs a transition.
4. **Context Refresh:** The manager clears current tools and applies the new node's configuration.

```mermaid
sequenceDiagram
    participant LLM as LLM Service
    participant FM as FlowManager
    participant PW as PipelineWorker
    
    LLM->>FM: Tool Call (Function)
    FM->>FM: Execute Transition Function
    FM->>PW: Push LLMSetToolsFrame (New Tools)
    FM->>FM: Update Context (New Instructions)
    FM->>LLM: Trigger Response (New State)
```

The sequence illustrates how the `FlowManager` mediates between the LLM and the worker to shift conversation state. Sources: [src/pipecat/flows/manager.py:145-185](src/pipecat/flows/manager.py#L145-L185), [AGENTS.md:289-293](AGENTS.md#L289-L293)

## Actions and Post-Processing

Actions provide automated behaviors that execute after a node transition. These are defined in `NodeConfig.post_actions`. Sources: [src/pipecat/flows/actions.py](src/pipecat/flows/actions.py), [src/pipecat/flows/manager.py:187-200](src/pipecat/flows/manager.py#L187-L200)

### Supported Actions
*  **end_conversation:** Pushes an `EndWorkerFrame` to gracefully terminate the session after the current response.
*  **switch_node:** Triggers a transition to a specified node.

Sources: [src/pipecat/flows/actions.py:12-25](src/pipecat/flows/actions.py#L12-L25), [examples/flows/podcast_interview.py:157-163](examples/flows/podcast_interview.py#L157-L163)

```python
# Example of a terminal node with a post-action
def create_final_node() -> NodeConfig:
    return NodeConfig(
        name="final",
        task_messages=[
            {
                "role": "developer",
                "content": "Thank the guest and end the conversation.",
            }
        ],
        post_actions=[{"type": "end_conversation"}],
    )
```

Sources: [examples/flows/podcast_interview.py:153-164](examples/flows/podcast_interview.py#L153-L164)

## Implementation Example

Integrating Flows into a Pipecat pipeline requires initializing a `FlowManager` with a worker and an LLM service. Sources: [examples/flows/podcast_interview.py:195-215](examples/flows/podcast_interview.py#L195-L215)

```python
# Initialization in a Pipecat bot
flow_manager = FlowManager(
    worker=worker,
    llm=llm,
    context_aggregator=context_aggregator,
    transport=transport,
)

@transport.event_handler("on_client_connected")
async def on_client_connected(transport, client):
    # Initialize the flow at the first node
    await flow_manager.initialize(create_introduction_node())
```

Sources: [examples/flows/podcast_interview.py:207-215](examples/flows/podcast_interview.py#L207-L215)

## Summary

Pipecat Flows & State Management provides a high-level abstraction for building non-linear, multi-stage AI agents. By utilizing `FlowManager` and `NodeConfig`, developers can enforce specific dialog paths while maintaining the flexibility of LLM-driven interactions. The system effectively manages the lifecycle of tools, instructions, and automated actions across different conversation states. Sources: [examples/flows/README.md](examples/flows/README.md), [src/pipecat/flows/manager.py](src/pipecat/flows/manager.py)
