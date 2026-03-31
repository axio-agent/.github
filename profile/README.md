# axio

Minimal, streaming-first, protocol-driven foundation for LLM-powered agents.

One dependency. Three protocols. An agent loop that just works.

```python
from axio import Agent
from axio_transport_openai import OpenAITransport

agent = Agent(
    system="You are helpful.",
    tools=[...],
    transport=OpenAITransport(api_key="...", model="gpt-4o-mini"),
)

async for event in agent.run_stream("Hello", ctx):
    print(event)
```

## Architecture

```mermaid
graph TD
    User([User message]) --> Agent

    Agent -->|stream| Transport["CompletionTransport\n(OpenAI / Nebius / Codex)"]
    Transport -->|StreamEvent| Agent

    Agent -->|tool_use?| Guard["PermissionGuard\n(path / LLM)"]
    Guard --> Tool["Tool handler"]
    Tool --> Context["ContextStore\nappend · get_history · fork · compact"]
```

## Ecosystem

```mermaid
graph LR
    axio["axio\ncore"]

    axio --> openai["axio-transport-openai"]
    axio --> nebius["axio-transport-nebius"]
    axio --> codex["axio-transport-codex"]
    axio --> local["axio-tools-local"]
    axio --> mcp["axio-tools-mcp"]
    axio --> docker["axio-tools-docker"]
    axio --> tui["axio-tui"]
    tui --> rag["axio-tui-rag"]
    tui --> guards["axio-tui-guards"]
```

| Package | Description | Install |
|---|---|---|
| [axio](https://github.com/axio-agent/axio) | Core agent loop | `pip install axio` |
| [axio-transport-openai](https://github.com/axio-agent/axio-transport-openai) | OpenAI-compatible transport | `pip install axio-transport-openai` |
| [axio-transport-nebius](https://github.com/axio-agent/axio-transport-nebius) | Nebius AI Studio | `pip install axio-transport-nebius` |
| [axio-transport-codex](https://github.com/axio-agent/axio-transport-codex) | ChatGPT OAuth transport | `pip install axio-transport-codex` |
| [axio-tools-local](https://github.com/axio-agent/axio-tools-local) | Shell / file / Python tools | `pip install axio-tools-local` |
| [axio-tools-mcp](https://github.com/axio-agent/axio-tools-mcp) | MCP server bridge | `pip install axio-tools-mcp` |
| [axio-tools-docker](https://github.com/axio-agent/axio-tools-docker) | Docker sandbox tools | `pip install axio-tools-docker` |
| [axio-tui](https://github.com/axio-agent/axio-tui) | Terminal UI | `pip install axio-tui[all]` |

## Links

- **Docs** — [axio-agent/docs](https://github.com/axio-agent/docs)
- **Dev workspace** — [axio-agent/workspace](https://github.com/axio-agent/workspace)
