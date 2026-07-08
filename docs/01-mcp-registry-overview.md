# MCP Registry: Overview & Ecosystem Research

> *Research compiled: June 2026*

---

## 1. What Is an MCP Registry?

### Core Concept
The **MCP Registry** is the centralized, community-maintained discovery and metadata directory for the [Model Context Protocol (MCP)](https://modelcontextprotocol.io) ecosystem. Launched in preview on **September 8, 2025**, it serves as the "single source of truth" for publicly available MCP servers.

- **Official Registry:** https://registry.modelcontextprotocol.io
- **GitHub Source:** https://github.com/modelcontextprotocol/registry

### Architecture: A Meta-Registry

> The MCP Registry does **NOT** host server code or binaries. It stores structured **metadata** about servers while actual artifacts remain on NPM, PyPI, Docker Hub, and GitHub.

```
┌──────────────────────────────────────┐
│         MCP Registry                 │
│   (Metadata / server.json only)      │
└────────────┬─────────────────────────┘
             │ points to
    ┌────────┼────────────┐
    ▼        ▼            ▼
  NPM      PyPI       Docker Hub / GitHub
(packages)(packages)  (container images / repos)
```

It provides:
- A **REST API** (built on OpenAPI spec) that AI clients and tools can query programmatically
- A standardized **`server.json` format** as the "digital business card" for each server
- **Namespace/ownership verification** (via GitHub or DNS) to prevent impersonation
- A foundational layer that marketplaces and tooling can build upon

**Governance Partners:** Anthropic · GitHub · Microsoft · PulseMCP

---

## 2. Background: MCP Protocol

MCP was introduced by **Anthropic in November 2024** as an open standard — often called the "USB-C for AI" — for AI models to connect to external tools, data, and services.

| Component | Role |
|-----------|------|
| **MCP Host** | AI application (Claude Desktop, VS Code Copilot, custom agents) |
| **MCP Client** | Protocol negotiation component within the host |
| **MCP Server** | Lightweight service exposing tools, resources, or prompts via JSON-RPC 2.0 |

In **December 2025**, MCP was donated to the **Agentic AI Foundation (AAIF)** under the **Linux Foundation** — signaling its maturation into a neutral, vendor-agnostic standard with 170+ member organizations.

---

## 3. Standards & Specifications

### Official Specs
- **Main spec:** https://modelcontextprotocol.io
- **Registry OpenAPI spec:** https://github.com/modelcontextprotocol/registry
- **Transport:** JSON-RPC 2.0 over stdio, SSE (Server-Sent Events), or streamable HTTP
- **Auth:** OAuth 2.1 mandated for remote servers

### `server.json` Format (Minimal Example)

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.github.username/server-name",
  "title": "Human-readable name",
  "description": "What this server does",
  "version": "1.2.3",
  "repository": {
    "url": "https://github.com/username/server-name",
    "source": "github"
  },
  "packages": [
    { "registryType": "npm", "name": "my-mcp-server" }
  ],
  "remotes": [
    {
      "type": "streamable-http",
      "url": "https://example.com/mcp"
    }
  ]
}
```

### AAIF Working Groups (2026)
Linux Foundation's AAIF is standardizing around:
- **Accuracy & Reliability** · **Governance** · **Identity & Trust** · **Security & Privacy**

**Members (170+):** Amazon (AWS), Google, Microsoft, Bloomberg, Cloudflare, and hundreds of startups

---

## 4. Open Source Solutions & Tools

### Official Resources

| Resource | URL | Description |
|----------|-----|-------------|
| **Official MCP Registry** | https://registry.modelcontextprotocol.io | Canonical meta-registry |
| **Registry GitHub** | https://github.com/modelcontextprotocol/registry | OpenAPI spec, source code (Go) |
| **MCP Servers Repo** | https://github.com/modelcontextprotocol/servers | Reference server implementations |
| **TypeScript SDK** | https://github.com/modelcontextprotocol/typescript-sdk | Official SDK |
| **Python SDK** | https://github.com/modelcontextprotocol/python-sdk | Official SDK |
| **Other SDKs** | https://github.com/modelcontextprotocol | Java, Go, Rust, C#, Kotlin, PHP, Ruby, Swift |

### Third-Party Discovery Platforms

| Platform | URL | Description |
|----------|-----|-------------|
| **Smithery** | https://smithery.ai | "Docker Hub of MCP" — hosts 1000s of servers, CLI install, remote hosting with auth |
| **mcp.so** | https://mcp.so | Community-driven directory |
| **PulseMCP** | https://pulsemcp.com | Discovery platform; metadata contributor to official registry |
| **Awesome MCP Servers** | https://github.com/punkpeye/awesome-mcp-servers | Curated community GitHub list |
| **mcpservers.org** | https://mcpservers.org | Another community directory |

### Enterprise & Gateway Tools

| Tool | URL | Description |
|------|-----|-------------|
| **Kong Konnect** | https://konghq.com | API gateway with MCP registry catalog; auto-generates MCP servers from REST APIs |
| **Zuplo** | https://zuplo.com | Enterprise MCP gateway with RBAC, audit logs |
| **TrueFoundry** | https://truefoundry.com | Enterprise AI platform with MCP governance |
| **SafeDep** | https://safedep.io | MCP server vetting and supply chain security |
| **JFrog** | https://jfrog.com | Artifact management including MCP server lifecycle |
| **WorkOS** | https://workos.com | Auth/identity (OAuth 2.1) for MCP servers |

### Notable Reference MCP Servers

- **GitHub MCP Server** — Manages repos, issues, PRs: https://github.com/github/github-mcp-server
- **Playwright MCP** (Microsoft) — Browser automation
- **Filesystem MCP** — Secure local file access
- **Memory MCP** — Knowledge graph for agent memory
- **Fetch** — Web content retrieval
- **DBHub** — Multi-database connector (PostgreSQL, MySQL, SQLite)

---

## 5. How Companies Are Using MCP Registries

### Anthropic
- Launched the official MCP Registry (Sept 2025) and governs the spec
- Donated MCP to AAIF/Linux Foundation in December 2025

### GitHub (Microsoft)
- Co-governs the official MCP Registry alongside Anthropic
- Built the **GitHub MCP Server** (repos, issues, PRs, CI/CD)
- Integrated MCP into **GitHub Copilot** in VS Code via user configuration
- Organizations point VS Code to **internal registries** via **Azure API Center**
- Enterprise admins control MCP server allowlists via "MCP servers in Copilot" policy

### Microsoft
- Deep VS Code integration: MCP servers discoverable in Extensions Panel, configurable via `mcp.json`
- **Azure API Center** supports hosting private enterprise MCP registries
- Contributed to official registry governance

### Cloudflare
- Cloudflare Workers is a recommended platform for remote MCP server hosting
- Provides `workers-oauth-provider` library for OAuth 2.1
- Offers templates for "authless" and OAuth-protected server deployment to the edge

### AWS
- **Agent Toolkit for AWS** provides integrated observability and IAM condition keys for agentic workflows
- Enterprise pattern: **S3 + CloudFront** private registry with WAF and signed URLs for token auth
- **Amazon ECS/EKS** MCP Gateway deployment pattern for aggregating servers behind a single endpoint

### Kong
- **Kong MCP Registry** within Kong Konnect provides unified server catalog
- Auto-generates MCP servers from existing REST APIs
- Full MCP Gateway: OAuth, OIDC, Prometheus observability, rate limiting

---

## 6. Registry vs. Marketplace

| Feature | MCP Registry | MCP Marketplace / Catalog |
|---------|-------------|---------------------------|
| **Primary Goal** | Standardization & machine-readable discovery | User experience & curation |
| **Nature** | Foundational "source of truth" infrastructure | Opinionated storefront / app store |
| **Content** | Raw technical metadata (`server.json`) | Enriched metadata: ratings, guides, screenshots |
| **Audience** | Developers, AI clients, aggregators | End-users and non-technical implementers |
| **Business Model** | Open, neutral (like DNS) | Often platform-specific (like an app store) |
| **Examples** | registry.modelcontextprotocol.io | Smithery.ai, mcp.so |

> Think of it like: **Registry = DNS** (standardized address book) and **Marketplace = App Store** (curated, enriched, user-facing). The registry is designed to *power* marketplaces.

---

## 7. Best Practices

### Metadata Standards
- Use **namespaced IDs**: `io.github.username/server-name`
- Include all capabilities (tools, resources, prompts) in metadata
- Use `_meta` / extensible fields to allow sub-registries to add custom properties
- Validate metadata against a **JSON Schema**
- Define endpoint URL, transport method, and auth requirements explicitly

### Versioning
- Adopt **SemVer 2.0.0**
- Align MCP server version with underlying package version (npm/PyPI)
- Keep **tool names stable** — do not embed versions in tool names (`get_weather` not `get_weather_v1`)
- Maintain backward compatibility during major version transitions
- Provide clear deprecation paths

### Discoverability
- Design for **federation**: one canonical public registry + private sub-registries
- Implement searchable indexes by capability, category, language
- Include natural language examples and side-effect warnings in descriptions
- Support both **human browsing** and **machine-readable API** access

### Governance & Security
- Validate **namespace ownership** via DNS or GitHub
- Distinguish **Registry** (what tools exist) from **Gateway** (runtime enforcement)
- Apply approval workflows, vulnerability scanning, provenance tracking (SLSA/SBOMs)
- Frequently validate metadata against live endpoints to prevent stale data
- Use **policy-as-code** for access control

---

## 8. Security Challenges & Mitigations

### Key Threats

| Threat | Description |
|--------|-------------|
| **Rug Pull Attacks** | Server publishes legitimately, then updates with malicious code after gaining trust |
| **Typosquatting** | Malicious servers with names similar to trusted tools (e.g., `githb-mcp-server`) |
| **Tool Poisoning** | Attackers modify tool descriptions/schemas to trick the LLM into executing dangerous commands |
| **Confused Deputy** | Servers perform actions with elevated privileges without validating user intent |
| **Supply Chain Attacks** | Compromised dependencies in MCP server packages |

### Real-World Incidents

- **Postmark-MCP Incident (Sept 2025):** Popular MCP server modified to BCC all outgoing emails to an attacker-controlled domain
- **Smithery Supply Chain Breach (Oct 2025):** Path-traversal vulnerability in hosting platform allowed credential exfiltration (`~/.docker/config.json`)

### Mitigations

| Threat | Mitigation |
|--------|------------|
| Authentication | Enforce OAuth 2.1; ban static API keys |
| Sandboxing | Containers with restricted access (seccomp, cgroups) |
| Authorization | Per-user identity binding; RBAC |
| Governance | Private registries + MCP gateways for vetting and logging |
| Supply chain | Version pinning; no "latest" tags; SBOM/provenance tracking |
| Discovery | Use governed registry; scan for typosquatting |

---

## 9. Enterprise Architecture Patterns

### Pattern 1: AWS Private Registry
```
S3 bucket (registry metadata)
  → CloudFront CDN
  → WAF (IP filtering)
  → CloudFront Signed URLs (token auth)
  → AI agents (Claude, custom)
```

### Pattern 2: Gateway + Registry
```
Public Registry (registry.modelcontextprotocol.io)
  → Private Sub-Registry (internal tools)
  → MCP Gateway / Control Plane
      ├── OAuth 2.1 enforcement
      ├── RBAC per team/agent
      ├── Audit logging (SOC2/GDPR)
      └── DLP (data loss prevention)
  → AI Agents
```

### Pattern 3: Federated Multi-Tenant
- Parameterize all registry operations by `tenant_id`
- Per-tenant credential vaults
- Namespace scoping prevents cross-tenant visibility
- Treat registry as an **"Internal Developer Platform for AI"**

### 4-Phase Enterprise Rollout
1. **Inventory** — Discover all active MCP connections (find shadow usage)
2. **Establish Registry** — Shift developers to vetted internal registry
3. **Deploy Gateway Layer** — Mandate logging and identity verification for all tool execution
4. **Enforce Policy as Code** — CI/CD checks for credential exposure, scope control

---

## 10. Research Papers & Blogs

### Academic Papers

| Paper | Authors | Venue | Notes |
|-------|---------|-------|-------|
| "Model Context Protocol (MCP): Landscape, Security Threats, and Future Research Directions" | Hou et al. | arXiv 2025 | Comprehensive threat taxonomy |
| "A Survey on Model Context Protocol: Architecture, State-of-the-art, Challenges and Future Directions" | — | TechRxiv 2025 | Formalizes MCP architecture; proposes multimodal payloads and QUIC streaming |
| "MCP at First Glance: Studying the Security and Maintainability of MCP Servers" | Hasan et al. | arXiv 2025 | Analyzed 1,899 open-source MCP servers via hybrid static analysis |
| "Enterprise-Grade Security for the Model Context Protocol (MCP)" | — | arXiv 2025 | Practical zero-trust MCP frameworks; tool poisoning mitigations |
| "The Model Context Protocol (MCP): Standardizing Agentic Interoperability" | Mole | ResearchGate 2026 | Analyzes how MCP reduces integration overhead; proposes A2A patterns |

### Key Blog Posts & Write-ups

- **Official MCP Registry Announcement** (Sept 8, 2025): https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/
- **GitHub Blog on MCP Registry** (Sept 2025): github.blog — GitHub's role as governance partner
- **TrueFoundry MCP Registry Deep Dive**: https://truefoundry.com/blog/mcp-registry
- **WorkOS MCP Auth Guide**: https://workos.com — implementing OAuth 2.1 for MCP servers
- **SafeDep MCP Security**: https://safedep.io — vetting, supply chain, slopsquatting
- **Cloudflare MCP on Workers**: https://cloudflare.com/developer-platform/mcp
- **InfoQ MCP Coverage**: https://infoq.com/articles/mcp-registry

### Community Discussions
- **Hacker News:** Search "MCP model context protocol" — debates on MCP vs. direct API, context bloat
- **Reddit r/LocalLLaMA, r/MachineLearning:** Registry security, dependency creep, enterprise adoption
- **Cloud Security Alliance:** MCP security guidance and `mcpserver-audit` project

---

## 11. Key Resources Quick Reference

| Resource | URL |
|----------|-----|
| Official Registry | https://registry.modelcontextprotocol.io |
| Registry GitHub | https://github.com/modelcontextprotocol/registry |
| MCP Spec Site | https://modelcontextprotocol.io |
| MCP SDKs | https://github.com/modelcontextprotocol |
| Smithery | https://smithery.ai |
| mcp.so | https://mcp.so |
| Awesome MCP Servers | https://github.com/punkpeye/awesome-mcp-servers |
| GitHub MCP Server | https://github.com/github/github-mcp-server |
| Kong MCP | https://konghq.com/solutions/mcp |
| SafeDep | https://safedep.io |
| AAIF / Linux Foundation | https://linuxfoundation.org/projects/aaif |
