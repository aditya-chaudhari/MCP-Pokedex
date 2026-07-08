# 🎮 MCP Pokedex

> A research repository and private self-hosted MCP (Model Context Protocol) Registry — your Pokédex for AI tools.

---

## What Is This?

**MCP Pokedex** is a research-first project exploring how to build a **private, self-hosted MCP Registry** — a discovery and metadata directory for [Model Context Protocol](https://modelcontextprotocol.io) servers within an organization.

Think of it like:
- **MCP Registry** = Pokédex (catalogues every tool/server that exists)
- **MCP Servers** = Pokémon (the actual tools AI agents can use)
- **AI Agents** = Trainers (discover and use tools from the registry)

---

## What Is MCP?

The **Model Context Protocol (MCP)** is an open standard introduced by Anthropic in November 2024 — often called the "USB-C for AI" — that lets AI models connect to external tools, data, and services in a standardized way.

An **MCP Registry** is the discovery layer: a metadata directory (not a host) that tells AI clients *what servers exist*, *where to find them*, and *how to install/connect to them*.

---

## Research Docs

All research is in the [`docs/`](./docs) folder:

| File | Contents |
|------|----------|
| [01-mcp-registry-overview.md](./docs/01-mcp-registry-overview.md) | Ecosystem overview, open-source tools, best practices, security threats, research papers |
| [02-mcp-registry-api-spec.md](./docs/02-mcp-registry-api-spec.md) | Official API endpoints, `server.json` schema, auth flows, `curl` examples |
| [03-company-implementations.md](./docs/03-company-implementations.md) | How GitHub, Microsoft, AWS, Cloudflare, Kong, TrueFoundry, and others implement MCP registries |
| [04-litellm-mcp.md](./docs/04-litellm-mcp.md) | How LiteLLM acts as an MCP gateway + internal registry, config examples, RBAC |

---

## Key Concepts

### Registry vs. Marketplace

| | MCP Registry | MCP Marketplace |
|---|---|---|
| **Goal** | Machine-readable discovery | User-facing curation |
| **Content** | Raw `server.json` metadata | Ratings, guides, screenshots |
| **Analogy** | DNS / phone book | App Store |
| **Example** | registry.modelcontextprotocol.io | Smithery.ai |

### `server.json` — The Core Metadata Format

Every MCP server is described by a `server.json` file:

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.github.username/server-name",
  "title": "My MCP Server",
  "description": "What this server does",
  "version": "1.0.0",
  "repository": {
    "url": "https://github.com/username/server-name",
    "source": "github"
  },
  "packages": [
    {
      "registryType": "npm",
      "identifier": "@username/server-name",
      "transport": { "type": "stdio" }
    }
  ]
}
```

### Official API (GET endpoints are public, no auth required)

```bash
# List servers
curl "https://registry.modelcontextprotocol.io/v0/servers?limit=10&search=github"

# Get a specific server
curl "https://registry.modelcontextprotocol.io/v0/servers/{id}"

# Get versions
curl "https://registry.modelcontextprotocol.io/v0/servers/io.github.user%2Fserver/versions/latest"
```

---

## Notable Open Source Tools

| Tool | Description |
|------|-------------|
| [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry) | Official registry (Go + PostgreSQL) |
| [stacklok/toolhive](https://github.com/stacklok/toolhive) | Self-hosted registry + container isolation + K8s operator |
| [mcpjungle/MCPJungle](https://github.com/mcpjungle/MCPJungle) | Single-binary self-hosted gateway + registry |
| [HelpCode-ai/anythingmcp](https://github.com/HelpCode-ai/anythingmcp) | Bridges REST/GraphQL/SQL → MCP tools |
| [agentic-community/mcp-gateway-registry](https://github.com/agentic-community/mcp-gateway-registry) | AWS-backed gateway with OAuth + audit logging |
| [Smithery](https://smithery.ai) | "Docker Hub of MCP" — hosted marketplace |

---

## Resources

- **Official Registry:** https://registry.modelcontextprotocol.io
- **MCP Spec:** https://modelcontextprotocol.io
- **MCP SDKs:** https://github.com/modelcontextprotocol
- **LiteLLM MCP Docs:** https://docs.litellm.ai/docs/mcp
- **Azure API Center MCP:** https://learn.microsoft.com/en-us/azure/api-center/register-discover-mcp-server
- **Awesome MCP Servers:** https://github.com/punkpeye/awesome-mcp-servers

---

## Status

> 📖 **Research phase** — reading through docs and planning the implementation.
