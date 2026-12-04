---
title: "Context Hub & MCP"
wiki_page_id: "context-hub-mcp"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/cli/agent_templates/GETTING_STARTED.md](src/pipecat/cli/agent_templates/GETTING_STARTED.md)
- [src/pipecat/cli/agent_templates/AGENTS.md](src/pipecat/cli/agent_templates/AGENTS.md)
- [README.md](README.md)
- [pyproject.toml](pyproject.toml)
- [AGENTS.md](AGENTS.md)
</details>

# Context Hub & MCP

The Pipecat Context Hub is a local indexing system that serves as a live source of truth for AI coding agents. It provides agents with access to Pipecat source code, examples, and documentation to prevent the generation of outdated API code. The Context Hub operates via the Model Context Protocol (MCP), allowing tools like Claude Code and Codex to query the framework's current state directly during a coding session.

Sources: [src/pipecat/cli/agent_templates/GETTING_STARTED.md:8-12](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L8-L12), [src/pipecat/cli/agent_templates/AGENTS.md:104-108](src/pipecat/cli/agent_templates/AGENTS.md#L104-L108)

## System Architecture

The Context Hub architecture consists of a local index built from the Pipecat package and an MCP server that exposes this index to AI agents. Developers use the `pipecat-ai-context-hub` utility to refresh the index and serve the data.

### Interaction Flow

The following diagram illustrates how a coding agent interacts with the Context Hub through the MCP server to verify APIs.

```mermaid
flowchart TD
    subgraph Local_Machine
        Index[(Local Index)]
        CLI[pipecat-ai-context-hub CLI]
        MCPServer[MCP Server Instance]
    end
    
    subgraph AI_Agent_Interface
        Agent[Coding Agent: Claude/Codex]
    end

    CLI -->|refresh| Index
    MCPServer -->|queries| Index
    Agent -->|JSON-RPC| MCPServer
    MCPServer -->|Context/Source| Agent
```

The diagram shows the CLI building the index, which the MCP server then queries to provide primary source data to the AI agent.
Sources: [src/pipecat/cli/agent_templates/GETTING_STARTED.md:14-20](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L14-L20), [src/pipecat/cli/agent_templates/AGENTS.md:118-126](src/pipecat/cli/agent_templates/AGENTS.md#L118-L126)

## Core Capabilities

The Context Hub provides specific intents to help agents understand concepts and verify implementation details.

### Learning and Verification Tools

| Tool | Purpose | Primary Use Case |
| :--- | :--- | :--- |
| `search_docs` | Concept learning | Understanding VAD, turn detection, or recording. |
| `get_doc` | Full reference | Reading a specific guide page in full. |
| `search_examples` | Implementation patterns | Finding working code for specific transports (e.g., Twilio). |
| `check_deprecation` | API Validation | Checking if a symbol like `PipelineTask` is deprecated. |
| `search_api` | Signature verification | Getting exact current function signatures. |
| `get_code_snippet` | Code reference | Retrieving exact usage examples from source. |

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:109-117](src/pipecat/cli/agent_templates/AGENTS.md#L109-L117)

### Status and Health
Developers can check the index health using the `status` command. This reports the `last_refresh_at` timestamp. Re-running the refresh command is necessary after bumping the Pipecat version or periodically to stay current with framework changes.

Sources: [src/pipecat/cli/agent_templates/GETTING_STARTED.md:22-23](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L22-L23), [src/pipecat/cli/agent_templates/AGENTS.md:123](src/pipecat/cli/agent_templates/AGENTS.md#L123)

## Installation and Setup

The Context Hub is distributed as a separate package but is also integrated into the Pipecat ecosystem via the `mcp` extra in `pyproject.toml`.

### Component Setup
To set up the Context Hub for a coding agent:

1.  **Build the Index**: Run the one-time index build using `uvx`.

```bash
    uvx pipecat-ai-context-hub@latest refresh
    ```

2.  **Add MCP Server**: Add the server to your specific agent configuration.
  *  **Claude Code**: `claude mcp add pipecat-context-hub -- uvx pipecat-ai-context-hub serve`
  *  **Codex**: `codex mcp add pipecat-context-hub -- uvx pipecat-ai-context-hub serve`

Sources: [src/pipecat/cli/agent_templates/GETTING_STARTED.md:14-20](src/pipecat/cli/agent_templates/GETTING_STARTED.md#L14-L20), [pyproject.toml:137](pyproject.toml#L137)

### Dependency Configuration
The `mcp` optional dependency in `pyproject.toml` ensures that necessary CLI tools are available for the protocol.

```toml
[project.optional-dependencies]
mcp = [ "mcp[cli]>=1.11.0,<2" ]
```

Sources: [pyproject.toml:137](pyproject.toml#L137)

## Operational Workflow

The Context Hub operates as a "warm path" for agents. When an agent is asked to implement a feature, it follows a hierarchy of truth to ensure accuracy.

### Verification Hierarchy
1.  **MCP Server**: Queries the local index for primary source.
2.  **CLI Queries**: Direct shell queries if the MCP is not active (e.g., `uvx pipecat-ai-context-hub search-api "EvalTransportParams"`).
3.  **Installed Source**: Reading the pinned version directly from the disk.
4.  **Remote Docs**: Accessing `llms.txt` from the official documentation site.

Sources: [src/pipecat/cli/agent_templates/AGENTS.md:104-135](src/pipecat/cli/agent_templates/AGENTS.md#L104-L135)

```mermaid
sequenceDiagram
    participant Agent as Coding Agent
    participant MCP as Context Hub (MCP)
    participant Source as Pipecat Source Code
    
    Agent->>MCP: check_deprecation(PipelineTask)
    MCP->>Source: Inspects current metadata
    Source-->>MCP: Deprecated since 1.3.0
    MCP-->>Agent: Use PipelineWorker instead
    Note over Agent, Source: Prevents "Confidently Wrong" AI responses
```

The sequence shows the agent validating a class name against the source code via MCP before writing any code.
Sources: [src/pipecat/cli/agent_templates/AGENTS.md:113-115](src/pipecat/cli/agent_templates/AGENTS.md#L113-L115), [AGENTS.md:46-48](AGENTS.md#L46-L48)

## Summary

The Context Hub and MCP integration provides a bridge between static AI training data and the rapidly evolving Pipecat codebase. By providing local, indexed access to source code and documentation, it enables AI agents to verify API signatures, check for deprecations, and reference current implementation patterns. This system significantly reduces the "failure mode" where agents invent non-existent parameters or use outdated classes.
