# LiteLLM + MCP: Integration Guide & Research

> *Research compiled: June 2026*  
> *Docs: https://docs.litellm.ai/docs/mcp*

---

## Overview

LiteLLM is primarily an **LLM proxy/gateway** (OpenAI-compatible API that routes to any model provider), but since **v1.65.0** it also natively supports MCP — making it the only open-source tool that combines multi-LLM routing AND an MCP gateway in a single deployment.

### LiteLLM's Roles in MCP

| Role | Supported? | Notes |
|------|-----------|-------|
| **MCP Client** | ✅ | Connects to external MCP servers, calls `tools/list` and `tools/call` |
| **MCP Gateway/Proxy** | ✅ | Primary MCP role — sits between agents and upstream MCP servers |
| **MCP Server** | ✅ (partial) | Exposes `/mcp` endpoint that Claude Desktop / Cursor can connect to directly |
| **Internal MCP Registry** | ✅ (opt-in) | With `enable_mcp_registry: true`, exposes a discovery endpoint for clients |

---

## MCP Support Version History

| Version | Feature Added |
|---------|--------------|
| **v1.65.0** | Initial MCP support: add MCP servers, list/call MCP tools via proxy |
| **v1.72.6** | MCP permission management (controls for list + call operations) |
| **v1.74.0** | MCP Gateway Namespacing — specify MCP servers via `x-mcp-servers` header |
| **v1.80.18** | Protocol version bumped to `2025-11-25` spec; SEP-986 compliant naming |
| **v1.88.0** | MCP access-group authorization |
| **v1.89.0** | Per-server granular controls |

---

## How LiteLLM as MCP Gateway Works

```
AI Agent / LLM Client
        │
        ▼
┌───────────────────────────────────────────┐
│         LiteLLM Proxy (Gateway)           │
│                                           │
│  - Authenticates request (virtual key)    │
│  - Enforces RBAC / access groups          │
│  - Routes tool calls to right server      │
│  - Translates MCP ↔ OpenAI format         │
│  - Logs, tracks cost, applies guardrails  │
└──────────────┬──────────┬─────────────────┘
               │          │           │
               ▼          ▼           ▼
         MCP Server  MCP Server  MCP Server
         (Postgres)  (Web Search)  (CRM)
```

### Tool Discovery & Routing Flow

1. **Discovery:** Client calls `GET /v1/mcp/tools` → LiteLLM queries all registered MCP servers' `tools/list` endpoints
2. **RBAC Filtering:** Gateway strips out tools the caller's key/team isn't authorized to see
3. **Namespacing:** Tools are prefixed: `{server_name}{separator}{tool_name}` (e.g., `postgres-query_db`). Separator configurable via `MCP_TOOL_PREFIX_SEPARATOR` env var
4. **Routing:** When a tool call arrives, LiteLLM maps the namespaced tool name back to the correct upstream MCP server
5. **Response:** Result returned to the calling agent in standardized format

### Exposed Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/mcp/server` | List all registered MCP servers |
| `GET` | `/v1/mcp/tools` | List all available tools across servers (RBAC-filtered) |
| `POST` | `/v1/mcp/server` | Register a new MCP server dynamically |
| `GET` | `/v1/mcp/server/health` | Health check for all registered servers |
| `GET/POST` | `/mcp` | MCP-compliant endpoint for agent clients (Streamable HTTP or SSE) |

---

## Configuration: `config.yaml`

```yaml
model_list:
  - model_name: gpt-4o
    litellm_params:
      model: openai/gpt-4o
      api_key: os.environ/OPENAI_API_KEY

general_settings:
  store_model_in_db: true
  enable_mcp_registry: true          # Expose discovery endpoint for clients
  supported_db_objects: ["mcp"]      # Only persist MCP config to DB

mcp_servers:
  # Streamable HTTP transport (recommended for production)
  - server_name: web-search
    url: https://mcp.exa.ai/mcp
    transport: http
    available_on_public_internet: true

  # SSE transport (legacy/compatibility)
  - server_name: internal-db
    url: http://db-mcp.internal:8000/sse
    transport: sse
    available_on_public_internet: false

  # Stdio transport (local dev only)
  - server_name: local-tools
    transport: stdio
    command: python
    args: ["path/to/my_mcp_server.py"]

  # OpenAPI/Swagger spec auto-conversion (no MCP server code needed!)
  - server_name: petstore-api
    url: "https://petstore.swagger.io/v2"
    spec_path: "/path/to/openapi.json"
    auth_type: "api_key"
    auth_value: "your-api-key-here"
```

### Transport Types

| Transport | Use Case | Notes |
|-----------|----------|-------|
| `http` (Streamable HTTP) | Production / Enterprise | Modern standard (MCP spec March 2025+) |
| `sse` | Compatibility / Legacy | Persistent connection; less scalable |
| `stdio` | Local development only | Client manages process lifecycle |

---

## Format Translation: OpenAI ↔ MCP

LiteLLM performs bidirectional translation automatically:

**MCP → OpenAI** (for tool listing):
- MCP tool schema (`name`, `description`, `inputSchema`) → OpenAI `ChatCompletionToolParam` format
- Done automatically when listing tools for `/v1/chat/completions`

**OpenAI → MCP** (for tool execution):
- OpenAI `tool_calls` response → MCP `tools/call` JSON-RPC format
- Internal utility: `transform_openai_tool_call_request_to_mcp_tool_call_request()`

> **Key benefit:** Define tools once in MCP format, use with any LLM provider (OpenAI, Anthropic, Google, local models via Ollama) without rewriting adapters.

---

## Python SDK Examples

### Full Working Example (Stdio MCP Server)

```python
import asyncio
import litellm
from litellm import experimental_mcp_client
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def main():
    server_params = StdioServerParameters(
        command="python",
        args=["my_mcp_server.py"]
    )

    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()

            # Load MCP tools converted to OpenAI format
            tools = await experimental_mcp_client.load_mcp_tools(
                session=session,
                format="openai"   # "openai" or "mcp"
            )

            # First LLM call — model decides which tool to use
            response = await litellm.acompletion(
                model="gpt-4o",
                messages=[{"role": "user", "content": "Search for recent AI news"}],
                tools=tools
            )

            tool_calls = response.choices[0].message.tool_calls
            if tool_calls:
                for tool_call in tool_calls:
                    # Execute the MCP tool
                    result = await experimental_mcp_client.call_openai_tool(
                        tool_call=tool_call,
                        session=session
                    )

                    # Continue conversation with tool result
                    messages = [
                        {"role": "user", "content": "Search for recent AI news"},
                        response.choices[0].message,
                        {"role": "tool", "tool_call_id": tool_call.id, "content": str(result)}
                    ]
                    final = await litellm.acompletion(
                        model="gpt-4o",
                        messages=messages,
                        tools=tools
                    )
                    print(final.choices[0].message.content)

asyncio.run(main())
```

### Using LiteLLM Proxy via OpenAI SDK (Tool Auto-Execution)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:4000",
    api_key="sk-your-litellm-virtual-key"
)

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Search for AI news and summarize"}],
    tools=[{
        "type": "mcp",
        "server_label": "web-search",
        "server_url": "http://localhost:4000/mcp",
        "require_approval": "never",         # auto-execute without human approval
        "headers": {
            "x-litellm-api-key": "Bearer sk-your-key"
        }
    }]
)
print(response.choices[0].message.content)
```

---

## Auth & Security

### Three Layers of Auth

#### Layer 1: Inbound (Client → LiteLLM)
- Virtual keys (`sk-...`) issued per user/team/service
- RBAC: keys scoped to specific MCP servers and tools
- JWT/OIDC support for enterprise SSO

#### Layer 2: Outbound (LiteLLM → Upstream MCP Servers)

**OAuth2 M2M (machine-to-machine):**
```yaml
mcp_servers:
  - server_name: salesforce-crm
    url: https://crm.company.com/mcp
    transport: http
    auth_type: oauth2
    client_id: os.environ/SALESFORCE_CLIENT_ID
    client_secret: os.environ/SALESFORCE_CLIENT_SECRET
    token_url: https://login.salesforce.com/services/oauth2/token
```

**OAuth2 PKCE (delegate to upstream — user-interactive):**
```yaml
mcp_servers:
  - server_name: github-mcp
    url: https://api.githubcopilot.com/mcp/
    transport: http
    delegate_auth_to_upstream: true
```

**JWT Signing (Zero Trust):**
```yaml
guardrails:
  - guardrail_name: mcp-jwt-signer
    guardrail_mode: pre_call
    litellm_params:
      guardrail: mcp_jwt_signer
      signing_key: os.environ/MCP_JWT_SIGNING_KEY
```

#### Layer 3: RBAC (Keys + Teams + Orgs)

```json
POST /key/generate
{
  "key_alias": "analytics-team-key",
  "mcp_access_groups": ["analytics-tools"],
  "object_permission": {
    "mcp_servers": ["postgres-db", "bigquery"],
    "mcp_tool_permissions": {
      "postgres-db": ["query_table", "list_tables"]
    }
  }
}
```

### Permission Hierarchy
```
Organization (ceiling)
    └── Team (inherits from org)
         └── Key (intersection of key + team permissions)
```
Most-restrictive wins. If key allows tools A, B, C and team allows B, C, D → only B, C are accessible.

### Access Groups (v1.88.0+)
Reusable permission bundles assignable to keys and teams:
```json
POST /team/new
{
  "team_alias": "data-science",
  "mcp_access_groups": ["internal-databases", "ml-tools"]
}
```

### Debug Auth
Add header `x-mcp-debug: true` to get diagnostic response headers:
- `x-mcp-debug-oauth2-token` — resolved OAuth token info
- `x-mcp-debug-auth-resolution` — which auth method was used

---

## LiteLLM + External MCP Registries

### Does LiteLLM Auto-Sync with Public Registries?
**No.** LiteLLM does NOT automatically pull from `registry.modelcontextprotocol.io` or any external registry. You manually discover servers from external registries and configure them in `config.yaml` or via the Admin UI.

### LiteLLM AS an Internal Registry
With `enable_mcp_registry: true`, LiteLLM exposes its own discovery endpoint that is compliant with the MCP registry spec. Claude Desktop and Cursor can query it automatically:

```
GET http://your-litellm-host:4000/v1/mcp/server
```

### Recommended Architecture

```
registry.modelcontextprotocol.io
        │
        │  (1) Browse available servers
        │  (2) Copy connection details manually
        ▼
┌─────────────────────────────────┐
│  LiteLLM Proxy                  │
│  (MCP Gateway + Internal Registry)│
│                                 │
│  config.yaml:                   │
│  mcp_servers:                   │
│    - exa-search (from public    │
│      registry)                  │
│    - postgres (internal)        │
│    - crm-api (OpenAPI → MCP)    │
└─────────────────────────────────┘
        │
        ▼
  Claude Desktop / Cursor
  (reads from LiteLLM /mcp)
```

---

## Architecture Patterns

### Pattern 1: Simple LLM + MCP Gateway
```
Client App
  → LiteLLM Proxy /v1/chat/completions
      ├── LLM routing (OpenAI / Anthropic / Bedrock / Local)
      └── MCP tools auto-executed in tool call loop
```

### Pattern 2: Agent Framework + LiteLLM
```
LangChain / CrewAI / AutoGen
  → LiteLLM Proxy
      ├── /v1/chat/completions → multi-model routing
      └── /mcp → MCP Gateway
            ├── db-tools MCP server
            ├── web-search MCP server
            └── crm MCP server
```

### Pattern 3: Enterprise with Client Discovery
```
Claude Desktop / Cursor
  → LiteLLM Proxy (enable_mcp_registry: true)
      → Internal MCP Servers (RBAC + auth + audit logs)
```

### Pattern 4: OpenAPI → MCP (No Custom Server Code)
```
Existing REST API (with OpenAPI spec)
  ↓ (spec_path config in config.yaml)
LiteLLM auto-converts OpenAPI operations → MCP tools
  ↓
AI Agent uses REST API as MCP tools — zero boilerplate
```

---

## Cost Tracking & Observability

LiteLLM adds capabilities that pure MCP gateways lack:

- **Per-key/team/org spend tracking** — including MCP tool call costs
- **Tool call costing:**
  ```yaml
  mcp_servers:
    - server_name: paid-search-api
      url: https://api.example.com/mcp
      cost_per_call: 0.01      # $0.01 per tool invocation
  ```
- **Metadata tagging** for attribution:
  ```json
  { "metadata": { "job_id": "123", "team": "analytics" } }
  ```
- **Unified dashboard:** LLM token costs + MCP tool costs in one view
- **Rate limiting:** Per-key limits apply to both LLM calls and MCP tool calls

---

## LiteLLM vs Other MCP Gateways

| Feature | **LiteLLM** | Kong | Zuplo | TrueFoundry | AWS AgentCore |
|---------|------------|------|-------|-------------|---------------|
| **Multi-LLM Routing** | ✅ Core feature | ✅ AI plugin | ❌ | ✅ | ✅ Bedrock-focused |
| **MCP Gateway** | ✅ Native | ✅ Plugin | ✅ Native | ✅ Native | ✅ Native |
| **Internal MCP Registry** | ✅ opt-in | ✅ Konnect | ❌ | ✅ | ✅ Agent Registry |
| **Cost Tracking** | ✅ Rich (per key/team) | ✅ Basic | ❌ | ✅ | ✅ |
| **OpenAPI → MCP** | ✅ | ✅ | ✅ (core) | ✅ | ✅ |
| **RBAC (tool-level)** | ✅ keys/teams/orgs | ✅ policy-based | ✅ edge policies | ✅ fine-grained | ✅ Cedar policies |
| **OAuth2 upstream** | ✅ M2M + PKCE + JWT | ✅ | ✅ | ✅ | ✅ Cognito/OIDC |
| **Open Source** | ✅ Apache 2.0 | ✅ OSS + Enterprise | ❌ SaaS | ❌ Enterprise | ❌ AWS service |
| **Self-hostable** | ✅ | ✅ | ❌ | ✅ (VPC) | ❌ |
| **Best for** | Dev teams: LLM + MCP in one | Existing Kong users | Converting REST APIs | Strict compliance | AWS-native |

### What LiteLLM Adds That Pure MCP Gateways Don't
1. **Multi-provider LLM routing** — one endpoint, switch between OpenAI / Anthropic / Bedrock / local
2. **Unified cost tracking** — LLM token costs + MCP tool call costs in one dashboard
3. **Model fallbacks** — if GPT-4 fails, auto-retry with Claude
4. **Load balancing** across LLM providers
5. **Virtual keys** — single auth primitive covering both LLM and MCP access
6. **OpenAI-compatible API** — drop-in for existing OpenAI SDK integrations
7. **Toolsets** — group tools from multiple MCP servers to reduce context window overhead

---

## Known Limitations

| Limitation | Notes |
|-----------|-------|
| No auto-sync with public registries | Must manually configure servers from `registry.modelcontextprotocol.io` |
| MCP Elicitation & Sampling | Bidirectional interactive MCP features not yet fully supported (active development) |
| Complex JSON schemas | `$ref` pointers in tool schemas may have issues (version-dependent) |
| JWT signing | Only works with SSE/HTTP transport, not OpenAPI-backed servers |
| Security | Specific 1.82.x releases had known vulnerabilities — use latest stable |

---

## Key URLs

| Resource | URL |
|----------|-----|
| Official MCP Docs | https://docs.litellm.ai/docs/mcp |
| MCP Proxy Docs | https://docs.litellm.ai/docs/proxy/mcp |
| MCP Permissions | https://docs.litellm.ai/docs/mcp#mcp-permission-management |
| Python SDK MCP | https://docs.litellm.ai/docs/mcp#python-sdk-usage |
| GitHub Repo | https://github.com/BerriAI/litellm |
| Release Notes | https://docs.litellm.ai/docs/release_notes |
