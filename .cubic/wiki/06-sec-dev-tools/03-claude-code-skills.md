---
title: "AI Coding Agent Skills"
wiki_page_id: "claude-code-skills"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [src/pipecat/cli/agent_templates/GETTING_STARTED.md](src/pipecat/cli/agent_templates/GETTING_STARTED.md)
- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [src/pipecat/cli/generators/project.py](src/pipecat/cli/generators/project.py)
- [tests/cli/test_init_agent_ready.py](tests/cli/test_init_agent_ready.py)
</details>

# AI Coding Agent Skills

AI Coding Agent Skills are a set of specialized instructions, local context tools, and scaffolding capabilities designed to enable AI agents (such as Claude Code or Codex) to build, test, and deploy Pipecat applications accurately. These skills address the "stale-training" problem by providing agents with live access to the current Pipecat API, documentation, and examples through a Context Hub.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:1-15](src/pipecat/cli/agent_templates/AGENTS.md#L1-L15), [src/pipecat/cli/agent_templates/GETTING_STARTED.md:4-10](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L4-L10)

## Project Scaffolding and Initialization

The Pipecat CLI provides a deterministic scaffolding system that creates runnable bot structures. AI agents are instructed to use `pipecat init` to generate a known-good project layout instead of hand-writing boilerplate code.

### The Initialization Flow
When an agent or user runs `pipecat init`, the CLI performs several operations to prepare the environment for agent-led development.

```mermaid
flowchart TD
    Start[pipecat init command] --> DirCheck{Target Directory?}
    DirCheck -- Already exists --> Rename[Prompt for new name]
    DirCheck -- Empty/New --> CreateDir[Create project structure]
    
    CreateDir --> WriteAgentDocs[Write AGENTS.md & CLAUDE.md]
    WriteAgentDocs --> ScaffoldChoice{Scaffold Bot?}
    
    ScaffoldChoice -- Yes --> Generator[ProjectGenerator]
    Generator --> RenderFiles[Render Jinja2 Templates]
    RenderFiles --> PythonFormat[Format with Ruff]
    
    ScaffoldChoice -- No --> DevGuide[Write GETTING_STARTED.md]
    
    PythonFormat --> Success[Project Ready for Agent]
    DevGuide --> Success
```

This diagram shows how the CLI manages directory creation and documentation placement to ensure the AI agent has the necessary instructions immediately.
Sources: [src/pipecat/cli/generators/project.py:82-140](src/pipecat/cli/generators/project.py#L82-L140), [tests/cli/test_init_agent_ready.py:175-200](tests/cli/test_init_agent_ready.py#L175-L200)

### Scaffolded Project Structure
A standard scaffolded project contains the following components:
*  **server/bot.py**: The entry point containing the pipeline logic and runner wiring.
*  **server/evals/**: Starter behavioral evaluation scenarios.
*  **AGENTS.md**: Specific instructions for the AI agent regarding Pipecat development.
*  **CLAUDE.md**: A pointer file (usually `@AGENTS.md`) that configures the agent's behavior for the repository.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:52-65](src/pipecat/cli/agent_templates/AGENTS.md#L52-L65), [src/pipecat/cli/generators/project.py:146-180](src/pipecat/cli/generators/project.py#L146-L180)

## Pipecat Context Hub

The Context Hub is a Model Context Protocol (MCP) server that provides agents with a live source of Pipecat truth. It prevents agents from writing outdated APIs based on their internal training data.

### Hub Intents and Tools
The hub provides several key tools that agents use to verify information:

| Tool Name | Purpose |
| :--- | :--- |
| `search_docs` | Learns concepts like turn detection, recording, or metrics. |
| `check_deprecation` | Verifies if a specific class or function name is outdated. |
| `search_api` | Retrieves exact current method signatures and parameters. |
| `search_examples` | Finds working implementations of specific features (e.g., "twilio bot"). |

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:95-115](src/pipecat/cli/agent_templates/AGENTS.md#L95-L115), [src/pipecat/cli/agent_templates/GETTING_STARTED.md:12-25](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L12-L25)

## Behavioral Evaluation Skills

AI agents use the Pipecat Eval harness to verify their work without needing a live voice call. The harness drives a running bot using scripted YAML scenarios and asserts on its behavior.

### Evaluation Sequence
The agent follows a specific sequence to test a bot:

```mermaid
sequenceDiagram
    participant Agent as AI Coding Agent
    participant Bot as Running Bot (-t eval)
    participant Eval as Pipecat Eval Harness
    
    Agent->>Bot: Start bot in Headless/Eval mode
    Agent->>Eval: Run scenario (YAML)
    
    rect rgb(240, 240, 240)
    Note over Bot,Eval: Evaluation Loop
    Eval->>Bot: Connect via WebSocket
    Eval->>Bot: Send User Turn (Text or Audio)
    Bot-->>Eval: Return Bot Response
    Eval->>Eval: Match Response against Expectation
    end
    
    Eval-->>Agent: Pass/Fail Results
```

This diagram illustrates the separation between the running bot process and the evaluation script.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:235-265](src/pipecat/cli/agent_templates/AGENTS.md#L235-L265), [AGENTS.md:128-140](AGENTS.md#L128-L140)

### Evaluation Modalities
Agents must choose the correct testing modality based on what they are verifying:
*  **Text Mode**: Tests logic, system prompts, and function calls. It is fast and cheap.
*  **Audio Mode**: Tests Speech-to-Text (STT), Voice Activity Detection (VAD), and Text-to-Speech (TTS) using local models (Kokoro/Moonshine).

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:278-305](src/pipecat/cli/agent_templates/AGENTS.md#L278-L305)

## Core Development Patterns

The `AGENTS.md` guide instructs robots in several non-negotiable development patterns:

1.  **Pipeline Order**: In a cascade bot, the order must be `transport.input()` → `STT` → `User Aggregator` → `LLM` → `TTS` → `transport.output()` → `Assistant Aggregator`.
2.  **State Changes**: Agents must push **Frames** into the pipeline rather than calling methods on objects to ensure changes are processed in-order with real-time data.
3.  **Function Calling**: Tools are defined as plain async functions. Their docstrings and type hints automatically generate the LLM schema.
4.  **Task Management**: Within Pipecat objects, agents must use `self.create_task` instead of `asyncio.create_task` to ensure the framework can manage and clean up resources automatically.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:150-185](src/pipecat/cli/agent_templates/AGENTS.md#L150-L185), [AGENTS.md:78-100](AGENTS.md#L78-L100), [src/pipecat/cli/agent_templates/AGENTS.md:200-215](src/pipecat/cli/agent_templates/AGENTS.md#L200-L215)

## Deployment with Pipecat Cloud

If the user selects cloud deployment, the coding agent generates specific configuration files: `Dockerfile` and `pcc-deploy.toml`.

### Deployment Commands
Agents are trained to use the `pipecat cloud` CLI plugin for deployment:

```bash
# Set secrets from local .env
pipecat cloud secrets set my-secrets --file .env --skip
# Deploy the project
pipecat cloud deploy --yes
```

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:320-335](src/pipecat/cli/agent_templates/AGENTS.md#L320-L335), [src/pipecat/cli/generators/project.py:175-185](src/pipecat/cli/generators/project.py#L175-L185)

## Summary
AI Coding Agent Skills center on the use of deterministic CLI scaffolding, live API verification via the Context Hub, and headless behavioral testing. By following the "Golden Rules" defined in the project's agent templates, agents can maintain high technical accuracy and implement complex multimodal behaviors while avoiding the pitfalls of stale training data.
