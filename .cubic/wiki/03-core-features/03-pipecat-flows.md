---
title: "Pipecat Flows"
wiki_page_id: "pipecat-flows"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/flows/manager.py](src/pipecat/flows/manager.py)
- [src/pipecat/flows/actions.py](src/pipecat/flows/actions.py)
- [src/pipecat/flows/types.py](src/pipecat/flows/types.py)
- [README.md](README.md)
- [examples/flows/README.md](examples/flows/README.md)
- [examples/flows/podcast_interview.py](examples/flows/podcast_interview.py)
- [tests/test_flows_direct_functions.py](tests/test_flows_direct_functions.py)

</details>

# Pipecat Flows

**Pipecat Flows** is a structured-conversation framework built into Pipecat that enables developers to build both predefined and dynamic conversation paths. It manages the complexities of state management and Large Language Model (LLM) interactions by representing conversations as a series of interconnected nodes, each with specific instructions and capabilities.

Sources: [examples/flows/README.md:1-5](examples/flows/README.md#L1-L5), [README.md:52-54](README.md#L52-L54)

## Core Architecture

Pipecat Flows uses a state-machine approach to orchestrate real-time voice agents. The architecture centers on the `FlowManager`, which coordinates the interaction between the LLM, context aggregators, and the conversation state represented by `NodeConfig` objects.

### Flow Components

The system relies on three primary building blocks to define conversation logic:

| Component | Description |
| :--- | :--- |
| **NodeConfig** | Defines the state of a conversation, including instructions, available tools, and post-actions. |
| **FlowManager** | Manages the current active node, handles transitions, and registers tools with the LLM service. |
| **Direct Functions** | Async Python functions whose schemas are automatically derived to serve as LLM tools. |

Sources: [src/pipecat/flows/types.py:155-207](src/pipecat/flows/types.py#L155-L207), [src/pipecat/flows/manager.py:27-50](src/pipecat/flows/manager.py#L27-L50), [examples/flows/README.md:37-40](examples/flows/README.md#L37-L40)

### Conversation State Flow

This diagram illustrates how the `FlowManager` processes a conversation turn and transitions between nodes.

```mermaid
flowchart TD
    Start([Initialize Flow]) --> SetNode[Set Active Node]
    SetNode --> RegTools[Register Node Tools]
    RegTools --> UserInput[Wait for User Input]
    UserInput --> ToolCall{LLM Calls Tool?}
    ToolCall -- Yes --> ExecFunc[Execute Direct Function]
    ExecFunc --> Transition{Result includes NodeConfig?}
    Transition -- Yes --> SetNode
    Transition -- No --> UserInput
    ToolCall -- No --> CheckPost{Post Actions?}
    CheckPost -- End Conversation --> End([Terminate Pipeline])
```

The `FlowManager` initializes the conversation by setting a starting node and registering its functions as LLM tools. When the LLM calls a function, the `FlowManager` executes it and checks if a transition to a new `NodeConfig` is required.

Sources: [src/pipecat/flows/manager.py:59-78](src/pipecat/flows/manager.py#L59-L78), [src/pipecat/flows/manager.py:202-225](src/pipecat/flows/manager.py#L202-L225)

## State Management and Transitions

Conversation logic is partitioned into nodes. Each node specifies how the LLM should behave and what it can do while in that state.

### Node Configuration

A `NodeConfig` contains the following elements:
*  **name**: A unique identifier for the node.
*  **role_message**: A system-level instruction defining the agent's persona for this node.
*  **task_messages**: Specific instructions for the LLM, often using the "developer" role.
*  **functions**: A list of available tools the LLM can invoke.
*  **post_actions**: Actions triggered after the node finishes, such as terminating the call.

Sources: [src/pipecat/flows/types.py:180-207](src/pipecat/flows/types.py#L180-L207), [examples/flows/podcast_interview.py:115-130](examples/flows/podcast_interview.py#L115-L130)

### Handling Transitions

Transitions occur when a flow function returns a new `NodeConfig`. The `FlowManager` performs the following steps during a transition:
1.  Executes the requested tool logic.
2.  Appends the tool result to the LLM context.
3.  Clears the tools registered from the previous node.
4.  Applies the instructions and tools of the new node to the current context.

Sources: [src/pipecat/flows/manager.py:202-230](src/pipecat/flows/manager.py#L202-L230), [src/pipecat/flows/types.py:55-60](src/pipecat/flows/types.py#L55-L60)

## Implementation Patterns

### Direct Functions

Direct functions are the recommended pattern for defining tools. These are standard async Python functions where the `FlowManager` is the first argument. Pipecat automatically extracts the JSON schema for the LLM from the function signature and docstrings.

```python
async def proceed_to_topic(
    flow_manager: FlowManager, guest_summary: str
) -> tuple[ProceedToTopicResult | None, NodeConfig]:
    """Use after the guest has introduced themselves.

    Args:
        guest_summary (str): A quick summary of who the guest is.
    """
    return ProceedToTopicResult(guest_summary=guest_summary), create_topic_node()
```

Sources: [examples/flows/podcast_interview.py:72-82](examples/flows/podcast_interview.py#L72-L82), [tests/test_flows_direct_functions.py:21-50](tests/test_flows_direct_functions.py#L21-L50)

### Flow Initialization

The `FlowManager` must be initialized within an `on_client_connected` event handler to set the starting node of the conversation.

```mermaid
sequenceDiagram
    participant Transport
    participant FlowManager
    participant LLM
    Transport->>FlowManager: on_client_connected
    FlowManager->>FlowManager: initialize(start_node)
    FlowManager->>LLM: update_settings(tools=node_tools)
    FlowManager->>LLM: push_frame(LLMContextFrame)
```

Sources: [examples/flows/podcast_interview.py:205-208](examples/flows/podcast_interview.py#L205-L208), [src/pipecat/flows/manager.py:59-80](src/pipecat/flows/manager.py#L59-L80)

## Tool Options

Functions can be customized using the `@flows_tool_options` decorator to control execution behavior.

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| **cancel_on_interruption** | bool | `False` | Determines if the tool execution should be canceled if the user interrupts. |
| **timeout_secs** | float | `None` | Specifies a maximum duration for the tool to run. |

Sources: [src/pipecat/flows/types.py:105-135](src/pipecat/flows/types.py#L105-L135), [tests/test_flows_direct_functions.py:207-235](tests/test_flows_direct_functions.py#L207-L235)

## Actions

Actions are used to handle special pipeline events outside of standard LLM turn-taking. For example, a `post_action` with type `"end_conversation"` triggers a graceful shutdown of the pipeline by pushing an `EndWorkerFrame`.

Sources: [src/pipecat/flows/actions.py:15-30](src/pipecat/flows/actions.py#L15-L30), [src/pipecat/flows/manager.py:192-200](src/pipecat/flows/manager.py#L192-L200)

## Summary

Pipecat Flows provides a robust framework for building complex conversational agents by combining the flexibility of LLMs with the predictability of state machines. By utilizing `NodeConfig` for state isolation and `FlowManager` for orchestration, developers can build reliable multimodal agents that handle transitions, tool calls, and post-actions seamlessly within the Pipecat pipeline.
