# axio

Minimal, streaming-first, protocol-driven foundation for LLM-powered agents.

[axio-agent.com](https://axio-agent.com)

| Package | Description |
|---|---|
| [axio](https://github.com/axio-agent/axio) | Core agent loop |
| [axio-transport-openai](https://github.com/axio-agent/axio-transport-openai) | OpenAI-compatible transport |
| [axio-transport-nebius](https://github.com/axio-agent/axio-transport-nebius) | Nebius AI Studio transport |
| [axio-transport-codex](https://github.com/axio-agent/axio-transport-codex) | ChatGPT OAuth transport |
| [axio-tools-local](https://github.com/axio-agent/axio-tools-local) | Shell / file / Python tools |
| [axio-tools-mcp](https://github.com/axio-agent/axio-tools-mcp) | MCP server bridge |
| [axio-tools-docker](https://github.com/axio-agent/axio-tools-docker) | Docker sandbox tools |
| [axio-tui](https://github.com/axio-agent/axio-tui) | Terminal UI |

## Development

Clone all packages into a shared [uv workspace](https://github.com/axio-agent/workspace):

```bash
git clone https://github.com/axio-agent/workspace
cd workspace
make clone && make sync
```

Docs: [axio-agent/docs](https://github.com/axio-agent/docs)
