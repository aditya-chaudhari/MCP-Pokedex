# MCP Registry: Official API Spec & Technical Deep Dive

> *Research compiled: June 2026*  
> *Source: https://github.com/modelcontextprotocol/registry*

---

## 1. Registry Overview

| Detail | Value |
|--------|-------|
| **Official URL** | https://registry.modelcontextprotocol.io |
| **GitHub Repo** | https://github.com/modelcontextprotocol/registry |
| **OpenAPI Spec (live)** | https://registry.modelcontextprotocol.io/openapi.yaml |
| **OpenAPI Spec (in repo)** | `docs/reference/api/openapi.yaml` |
| **Extended spec** | `official-registry-openapi.yaml` — superset that adds publish/auth endpoints |

---

## 2. Complete API Endpoints

### Base URL: `https://registry.modelcontextprotocol.io`

| Method | Path | Auth Required | Description |
|--------|------|---------------|-------------|
| `GET` | `/health` | No | Health check |
| `GET` | `/openapi.yaml` | No | OpenAPI spec |
| `GET` | `/v0/servers` | No | List/search all servers (paginated) |
| `GET` | `/v0/servers/{id}` | No | Get full detail for a single server by UUID |
| `GET` | `/v0/servers/{serverName}/versions` | No | List all versions for a server |
| `GET` | `/v0/servers/{serverName}/versions/{version}` | No | Get specific version metadata (`latest` alias works) |
| `POST` | `/v0/servers` | **Yes** (Bearer token) | Publish/register a new server |

> **Key insight:** All read (GET) endpoints are unauthenticated. Only publishing requires auth.

---

## 3. GET /v0/servers — Query Parameters

| Param | Default | Max | Description |
|-------|---------|-----|-------------|
| `limit` | 30 | 100 | Max results per page |
| `cursor` | — | — | Opaque pagination cursor (base64) |
| `search` | — | — | Keyword filter |

### Response Shape

```json
{
  "servers": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "name": "io.github.username/example-server",
      "description": "An example MCP server providing useful tools.",
      "url": "https://example.com/mcp"
    }
  ],
  "metadata": {
    "nextCursor": "eyJsaW1pdCI6Miwib2Zmc2V0IjoyfQ=="
  }
}
```

Pagination: pass `metadata.nextCursor` as `?cursor=` on the next request.

---

## 4. server.json Schema — All Fields

**Schema URI:** `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json`

### Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `$schema` | string | ✓ | Points to versioned schema URI |
| `name` | string | ✓ | Globally unique reverse-DNS id, e.g. `io.github.user/server-name` |
| `title` | string | — | Human-readable display name |
| `description` | string | ✓ | What the server does |
| `version` | string | ✓ | Semantic version (e.g. `1.0.0`) |
| `repository` | object | ✓ | Source code info |
| `packages` | array | — | Installable package definitions (npm/pypi/docker) |
| `remotes` | array | — | Remote HTTP/SSE endpoint definitions |
| `_meta` | object | — | Extension/vendor metadata (reverse-DNS keyed) — added by registry, not authors |

---

### `repository` Object

```json
{
  "url": "https://github.com/username/example-server",
  "source": "github"
}
```

---

### `packages` Array — Each Element

| Field | Type | Description |
|-------|------|-------------|
| `registryType` | string | `"npm"`, `"pypi"`, or `"oci"` (docker) |
| `identifier` | string | Package name or image URL |
| `version` | string | Package version pin |
| `transport` | object | `{ "type": "stdio" }` |
| `runtimeArguments` | array | Args passed to runner (npx/uvx/docker) |
| `packageArguments` | array | Args passed to the server binary |
| `environmentVariables` | array | `{ "name": "KEY", "value": "VALUE" }` objects |

```json
{
  "packages": [
    {
      "registryType": "npm",
      "identifier": "@example/my-server",
      "version": "1.0.0",
      "transport": { "type": "stdio" },
      "runtimeArguments": [{ "type": "positional", "value": "-y" }],
      "packageArguments": [{ "type": "positional", "value": "start" }],
      "environmentVariables": [{ "name": "API_KEY", "value": "" }]
    }
  ]
}
```

---

### `remotes` Array — Each Element (HTTP/SSE servers)

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | `"sse"` or `"streamable-http"` |
| `url` | string | Full endpoint URL (can contain `{template_var}` tokens) |
| `variables` | object | Template variable descriptions for multi-tenant URLs |

```json
{
  "remotes": [
    {
      "type": "streamable-http",
      "url": "https://{tenant_id}.example.com/mcp",
      "variables": {
        "tenant_id": { "description": "Your unique tenant identifier" }
      }
    }
  ]
}
```

---

### `_meta` Object (Added by Registry — NOT authored by developer)

```json
"_meta": {
  "io.modelcontextprotocol.registry/official": {
    "status": "active",
    "isVerified": true,
    "publishedAt": "2025-09-16T16:43:44.243Z",
    "updatedAt": "2025-09-16T16:43:44.243Z",
    "isLatest": true
  }
}
```

---

### Complete Minimal Valid `server.json`

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.github.username/example-server",
  "title": "Example MCP Server",
  "description": "A brief description of the MCP server",
  "version": "1.0.0",
  "repository": {
    "url": "https://github.com/username/example-server",
    "source": "github"
  },
  "packages": [
    {
      "registryType": "npm",
      "identifier": "@username/example-server",
      "transport": { "type": "stdio" }
    }
  ]
}
```

---

## 5. Authentication & Ownership Verification

Publishing is done via the `mcp-publisher` CLI tool.

```bash
brew install mcp-publisher
```

### Step-by-Step Publish Workflow

1. **Init** — generate `server.json` in project root:
   ```bash
   mcp-publisher init
   ```

2. **Authenticate** — choose method based on your namespace:

| Namespace Pattern | Auth Method | Command |
|-------------------|-------------|---------|
| `io.github.username/*` | GitHub OAuth device flow | `mcp-publisher login github` |
| `io.github.org/*` (CI) | GitHub OIDC (GitHub Actions) | `mcp-publisher login github-oidc` (requires `id-token: write` permission) |
| `com.yourdomain/*` | DNS TXT record | `mcp-publisher login dns --domain "example.com"` |
| `com.yourdomain/*` | HTTP file at `/.well-known/mcp-registry-auth` | `mcp-publisher login http` |

3. **Link package** (npm) — add to `package.json`:
   ```json
   { "mcpName": "io.github.you/server" }
   ```

4. **Publish:**
   ```bash
   mcp-publisher publish
   ```

### Token Mechanism
- GitHub auth → OAuth Bearer token stored locally (e.g., `.mcpregistry_github_token`) — add to `.gitignore`
- Registry validates namespace ownership: if `io.github.X/...`, verifies your authenticated GitHub account is `X`
- Moving toward Registry JWT system to decouple provider-specific auth from publish endpoint

---

## 6. Tech Stack (Reference Implementation)

| Component | Technology |
|-----------|------------|
| **Language** | **Go (Golang)** |
| **Database** | **PostgreSQL** |
| **Container** | Docker (via `make dev-compose`) |
| **Image Build** | `ko` tool |
| **Linting** | `golangci-lint` |
| **Hosting** | `registry.modelcontextprotocol.io` (Anthropic-operated) |

### Source Code Structure

```
cmd/server/main.go           — entrypoint
internal/handler/            — HTTP request handlers / routing
internal/service/            — business logic (registry_service.go, etc.)
docs/reference/api/
  openapi.yaml               — generic MCP registry spec (reusable by anyone)
  official-registry-openapi.yaml — spec for the official hosted instance
```

> **Important:** The official implementation is **not designed for self-hosting**. For your own registry, implement the generic `openapi.yaml` spec yourself using any language/stack.

---

## 7. Two Distinct OpenAPI Specs

| File | Purpose | Who Uses It |
|------|---------|-------------|
| `openapi.yaml` | **Generic reusable MCP Registry spec** — any sub-registry implementation | Anyone building their own registry |
| `official-registry-openapi.yaml` | **Superset** for `registry.modelcontextprotocol.io` — includes publish/auth endpoints | Official Anthropic-run instance only |

---

## 8. Client-Side Registry Discovery

### How Major Clients Currently Discover Servers

| Client | Discovery Method |
|--------|-----------------|
| **VS Code** | `@mcp` search in Extensions view → queries official MCP Registry API; also reads `.vscode/mcp.json` |
| **Claude Desktop** | Manual config in `~/Library/Application Support/Claude/claude_desktop_config.json`; curated Extensions directory |
| **Enterprise** | Custom sub-registries implementing the `openapi.yaml` spec, enforced allowlists |

### Client Config Formats

**VS Code** (`.vscode/mcp.json`):
```json
{
  "servers": {
    "my-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@example/my-server"]
    }
  }
}
```

**Claude Desktop** (`claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "@example/my-server"],
      "env": { "API_KEY": "secret" }
    }
  }
}
```

### `/.well-known/` Standard (Proposed, Not Yet Universal)

| Path | Purpose | Status |
|------|---------|--------|
| `/.well-known/mcp.json` | Server auto-discovery | Proposed |
| `/.well-known/mcp-registry-auth` | HTTP-based ownership verification | In use by mcp-publisher |
| `/.well-known/oauth-protected-resource` | OAuth 2.0 discovery (RFC 9728) | Most mature |

---

## 9. Key Architectural Notes for Building Your Own Registry

1. **Metaregistry pattern** — Store metadata only; do NOT host server code. Code lives on npm/PyPI/Docker Hub/GitHub.
2. **No HA SLA** — Official docs recommend caching registry responses (~hourly polls) for production use.
3. **Versioned schemas** — Schema URIs are date-stamped: `2025-10-17`, `2025-12-11`, etc.
4. **Sub-registry model** — Enterprise/custom registries implement the open `openapi.yaml` spec and expose the same GET endpoints. AI clients can point at any compliant sub-registry URL.
5. **Read-only is unauthenticated** — GET endpoints need no auth token. Only publishing requires auth.
6. **Cursor-based pagination** — Use opaque base64 cursors, not page numbers, to match the spec.
7. **Namespace ownership** — The registry spec doesn't mandate *how* you verify namespace ownership for a private registry — you can simplify this for internal use.

---

## 10. Live API Examples

### List servers
```bash
curl "https://registry.modelcontextprotocol.io/v0/servers?limit=5"
```

### Search servers
```bash
curl "https://registry.modelcontextprotocol.io/v0/servers?search=github"
```

### Get server by ID
```bash
curl "https://registry.modelcontextprotocol.io/v0/servers/123e4567-e89b-12d3-a456-426614174000"
```

### Get versions
```bash
# URL-encode the slash in server name
curl "https://registry.modelcontextprotocol.io/v0/servers/io.github.username%2Fserver-name/versions"
```

### Get latest version
```bash
curl "https://registry.modelcontextprotocol.io/v0/servers/io.github.username%2Fserver-name/versions/latest"
```

### Publish (POST)
```bash
curl -X POST "https://registry.modelcontextprotocol.io/v0/servers" \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d @server.json
```
