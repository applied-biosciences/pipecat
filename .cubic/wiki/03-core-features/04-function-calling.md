---
title: "Function Calling & Tool Execution"
wiki_page_id: "function-calling"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [examples/multi-worker/ui-worker/document-review/bot.py](examples/multi-worker/ui-worker/document-review/bot.py)
- [examples/flows/README.md](examples/flows/README.md)
- [src/pipecat/cli/agent_templates/GETTING_STARTED.md](src/pipecat/cli/agent_templates/GETTING_STARTED.md)

</details>

# Function Calling & Tool Execution

Function calling in Pipecat allows Large Language Models (LLMs) to interact with external systems, perform actions, and retrieve data during a conversation. This system treats tools as plain asynchronous Python functions where the name, typed signature, and docstrings automatically define the tool schema for the LLM.

Tools execute as part of the pipeline flow, enabling agents to perform tasks like checking stock, adding notes to a UI, or navigating documents based on user requests. The framework handles the registration of these tools with LLM services and manages the lifecycle of their execution, including result reporting back to the conversation context.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:158-164](src/pipecat/cli/agent_templates/AGENTS.md#L158-L164), [AGENTS.md:73-75](AGENTS.md#L73-L75)

## Architecture and Tool Definition

Pipecat uses a decorator-based and registry-based approach to tool definition. Tools are primarily defined as asynchronous functions that accept a `FunctionCallParams` object as their first argument.

### Tool Definition Pattern

A standard tool includes:
- **Asynchronous Definition**: All tools must be `async`.
- **Signature-based Schema**: The function name and parameter types define the LLM tool schema.
- **Docstring Documentation**: The docstring provides the description the LLM uses to understand when to call the tool.
- **Result Callback**: Tools report their findings or success status back to the LLM via `params.result_callback`.

```mermaid
flowchart TD
    A[Define Async Function] --> B[Add FunctionCallParams]
    B --> C[Write Google-style Docstring]
    C --> D[Implement Logic]
    D --> E[Invoke result_callback]
    E --> F[Optional: Push Pipeline Frames]
```

The flow above describes the implementation steps for a standard Pipecat tool.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:164-173](src/pipecat/cli/agent_templates/AGENTS.md#L164-L173), [examples/multi-worker/ui-worker/document-review/bot.py:160-176](examples/multi-worker/ui-worker/document-review/bot.py#L160-L176)

### Key Components

| Component | Description |
| :--- | :--- |
| `FunctionCallParams` | Context object passed to every tool call. Contains the `result_callback`, a reference to the `llm` service, and `app_resources`. |
| `@tool` | Decorator used within `LLMWorker` subclasses to auto-collect and register methods as LLM tools. |
| `LLMContext` | Object that holds the `tools` list. Tools passed here are automatically registered with the LLM service. |
| `result_callback` | An async method on `FunctionCallParams` used to feed the tool output back into the conversation context. |

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:164-177](src/pipecat/cli/agent_templates/AGENTS.md#L164-L177), [AGENTS.md:73-75](AGENTS.md#L73-L75)

## Execution Flow and Lifecycle

When an LLM decides to use a tool, it emits a function call that the `LLMService` intercepts. The service then executes the corresponding Python function.

### Sequence of Tool Execution

```mermaid
sequenceDiagram
    participant LLM as LLM Service
    participant Tool as Tool Function
    participant Context as LLMContext
    participant Worker as PipelineWorker

    LLM->>Tool: Execute with Arguments
    activate Tool
    Tool->>Tool: Process Logic
    Tool->>LLM: result_callback(data)
    Note right of Tool: Feeds data to Assistant Context
    Tool->>Worker: Optional: push_frame(EndWorkerFrame)
    deactivate Tool
    LLM-->>LLM: Generate response based on tool result
```

This diagram shows how a tool interacts with the LLM service and the broader pipeline.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:164-180](src/pipecat/cli/agent_templates/AGENTS.md#L164-L180), [examples/multi-worker/ui-worker/document-review/bot.py:317-328](examples/multi-worker/ui-worker/document-review/bot.py#L317-L328)

### Lifecycle Features
- **Auto-Registration**: Methods marked with `@tool` in an `LLMWorker` or functions added to an `LLMContext` require no manual schema registration step.
- **Interruption Management**: Tools can be configured to cancel if the user interrupts the bot during execution using `@tool_options(cancel_on_interruption=True)`.
- **Timeouts**: Tool execution can be limited using the `timeout_secs` parameter in tool options.
- **Resource Access**: Tools access per-session state or shared handles via `params.app_resources`, avoiding the use of global variables.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:174-177](src/pipecat/cli/agent_templates/AGENTS.md#L174-L177), [AGENTS.md:73-75](AGENTS.md#L73-L75), [examples/multi-worker/ui-worker/document-review/bot.py:316-320](examples/multi-worker/ui-worker/document-review/bot.py#L316-L320)

## Specialized Tooling Patterns

Pipecat supports specific patterns for UI interaction, conversation flow control, and multi-worker coordination.

### UI Interaction (UIWorker)
`UIWorker` subclasses use tools to bridge voice and visual interfaces. These workers often utilize a `ReplyToolMixin` which provides a standard `reply` tool capable of:
- **Text Selection**: Navigating the UI by selecting specific elements via snapshot references.
- **Form Filling**: Automatically populating text areas or clicking buttons on behalf of the user.
- **Deixis**: Grounding LLM responses in the current visual state of the application.

Sources: [examples/multi-worker/ui-worker/document-review/bot.py:126-155](examples/multi-worker/ui-worker/document-review/bot.py#L126-L155), [examples/multi-worker/ui-worker/document-review/README.md:11-20](examples/multi-worker/ui-worker/document-review/README.md#L11-L20)

### Conversation Termination
To end a conversation gracefully from a tool (e.g., a "goodbye" function), you must push an `EndWorkerFrame` to the pipeline. This ensures that the bot finishes speaking any queued audio before the pipeline shuts down.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:181-189](src/pipecat/cli/agent_templates/AGENTS.md#L181-L189), [examples/multi-worker/ui-worker/document-review/bot.py:173-176](examples/multi-worker/ui-worker/document-review/bot.py#L173-L176)

### Structured Flows
In complex scenarios involving distinct stages (e.g., intake, payment, confirmation), Pipecat Flows allows different prompts and toolsets to be active per conversation node. This prevents a single toolset from becoming overly large and difficult for the LLM to manage.

Sources: [examples/flows/README.md:1-10](examples/flows/README.md#L1-L10), [src/pipecat/cli/agent_templates/AGENTS.md:200-205](src/pipecat/cli/agent_templates/AGENTS.md#L200-L205)

## Multi-Worker Job Execution

In multi-worker architectures, tools can act as proxies to request work from other specialized workers over a shared bus. This is managed through **Jobs**.

```mermaid
graph TD
    A[Main Worker Tool] -- params.pipeline_worker.job --> B[Worker Bus]
    B --> C[Specialized Worker]
    C -- send_job_update --> B
    B -- JobProgressFrame --> A
    C -- send_job_response --> B
    B -- JobResponseFrame --> A
```

This diagram illustrates the fan-out pattern where a tool delegates work to another worker.
Sources: [AGENTS.md:68-71](AGENTS.md#L68-L71), [examples/multi-worker/ui-worker/document-review/bot.py:317-325](examples/multi-worker/ui-worker/document-review/bot.py#L317-L325)

| Feature | Description |
| :--- | :--- |
| `start_ui_job_group` | Utility to fan out requests to multiple peer workers in parallel. |
| `on_job_response` | A hook used to intercept results from peer workers and translate them into UI commands or conversation updates. |
| `JobStatus` | Enum tracking whether a delegated job is `PENDING`, `RUNNING`, `COMPLETED`, or `FAILED`. |

Sources: [examples/multi-worker/ui-worker/document-review/bot.py:164-169](examples/multi-worker/ui-worker/document-review/bot.py#L164-L169), [examples/multi-worker/ui-worker/document-review/README.md:25-30](examples/multi-worker/ui-worker/document-review/README.md#L25-L30), [AGENTS.md:68-71](AGENTS.md#L68-L71)

Function calling and tool execution provide the essential logic layer in Pipecat agents. By deriving schemas directly from Python code and managing execution within the frame-based pipeline, the system ensures that agents can perform complex, real-world tasks while maintaining low-latency conversational performance.
