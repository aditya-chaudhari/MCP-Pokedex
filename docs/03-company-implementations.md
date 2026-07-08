# MCP Registry: Company Implementations & Internal Hosting Patterns

> *Research compiled: June 2026*

---

## Quick Reference: Architecture Taxonomy

| Approach | Stack | Auth | Server Registration | Client Discovery |
|----------|-------|------|---------------------|-----------------|
| **Static JSON** | S3/CloudFront, GitHub Pages | WAF, Signed URLs, or open | Manual JSON edit | Client points to HTTPS URL |
| **GitHub Copilot + Azure API Center** | Azure, VS Code extension | OAuth 2.1 / Entra ID | Azure portal or APIM import | VS Code extension, Copilot IDE |
| **Kong Konnect** | Kong Gateway | OAuth 2.1, API Key, mTLS | API call to `/v0/mcp-registries` | AAIF spec REST API |
| **AWS AgentCore Gateway** | Bedrock, Lambda/ECS | OIDC (Cognito), Cedar policies | AWS Agent Registry with approval workflows | Agents query registry API |
| **TrueFoundry** | Customer VPC / K8s | JWT/OIDC OBO delegation | Dashboard UI + API | Virtual MCP server endpoint |
| **Zuplo** | Edge-deployed | OAuth 2.0 wrapping | GitOps, TypeScript | Virtual MCP server URL |
| **ToolHive** | Docker/K8s (self-hosted) | SPIFFE/IdP integration | CLI/Kubernetes Operator | Registry server API |
| **modelcontextprotocol/registry** | Go + PostgreSQL + Docker | Custom (you implement) | OpenAPI-spec REST API | Registry REST API |
| **Tyk** | Gateway platform | Tool-level granular policies | Admin dashboard | Tyk catalog |
| **Solo.io Agentic Mesh** | Rust (agentgateway) + Istio | SPIFFE identity + mTLS | agentregistry API | agentregistry API |

---

## 1. GitHub Copilot — Enterprise Internal Registry

**Sources:** github.blog (September–November 2025, February 2026)

### Timeline
- **September 2025** — GitHub launched MCP Registry capability + internal allowlist controls (VS Code Insiders)
- **October–November 2025** — Expanded to VS Code Stable, JetBrains, Eclipse, Xcode
- **November 10, 2025** — Sunset older App-based Copilot Extensions in favour of MCP standard

### How It Works
Enterprise admins configure a private registry URL in GitHub settings:

```
GitHub Enterprise → AI controls → MCP → [Enter your registry URL]
```

**Enforcement modes:**
- **Allow all (default):** Any server is usable; registry servers show as "recommended"
- **Registry only:** Only registry-listed servers run; others are blocked at runtime with a warning

### Hosting the Registry
Two options are supported:

1. **Azure API Center** (recommended) — see section 2 below
2. **Static HTTPS JSON endpoint** — any server returning spec-compliant JSON

### Azure API Center URL Format
```
https://SERVICE-NAME.data.REGION.azure-apicenter.ms/workspaces/WORKSPACE-NAME
```
> ⚠️ Copilot appends `/v0.1/servers` automatically — do NOT add it manually

### Client Scope
Works across: VS Code, JetBrains, Eclipse, Xcode, Copilot CLI

**Docs:** `github.com/settings` → Enterprise → AI controls → MCP → "Configuring MCP server access for your organization or enterprise"

---

## 2. Microsoft: Azure API Center as Private MCP Registry

**Sources:** `learn.microsoft.com/en-us/azure/api-center/register-discover-mcp-server`, `learn.microsoft.com/en-us/azure/api-management/mcp-server-overview`

### Two-Component Architecture

```
┌─────────────────────────────────────────────────────┐
│             Enterprise MCP Infrastructure           │
│                                                     │
│  ┌──────────────────────┐  ┌─────────────────────┐  │
│  │   Azure API Center   │  │  Azure API Mgmt     │  │
│  │   (REGISTRY layer)   │  │  (GATEWAY layer)    │  │
│  │                      │  │                     │  │
│  │  - Inventory/catalog │  │  - OAuth 2.1 enforce│  │
│  │  - Metadata tracking │  │  - Entra ID auth    │  │
│  │  - MCP spec v0.1 ✓  │  │  - Rate limiting    │  │
│  │  - CORS built-in     │  │  - Private Links    │  │
│  └──────────────────────┘  └─────────────────────┘  │
│               ↑                       ↑             │
│         VS Code Extension       AI Agents           │
└─────────────────────────────────────────────────────┘
```

### Azure API Center (Registry Layer)
- Acts as the inventory/catalog for MCP servers within the organization
- Tracks metadata, ownership, and lifecycle status
- Automatically meets the **MCP registry spec v0.1** (handles CORS requirements)
- Registration: import via Azure portal or APIM

### Azure API Management (Gateway Layer)
- Exposes REST APIs as MCP servers without rewriting backends
- Enforces **OAuth 2.1** via the `validate-jwt` policy
- Uses **Microsoft Entra ID** for client/backend app registration
- Handles inbound token validation and outbound credential management
- Supports **Azure Private Links** for air-gapped / no-public-internet environments

### VS Code Integration
1. Install **Azure API Center extension** for VS Code
2. Sign in to your Azure account within the extension
3. Browse registered MCP servers directly in the IDE
4. GitHub Copilot discovers and uses them automatically

### Auth Flow
```
Developer/Agent
    → OAuth 2.1 request
    → Entra ID (client + backend apps registered)
    → APIM validates JWT (validate-jwt policy)
    → APIM Credential Manager handles downstream secrets
    → Backend MCP Server
```

**Key URLs:**
- Live demo: `mcp.azure.com`
- AI Gateway lab: `aka.ms/ai-gateway`

---

## 3. Smithery — MCP Marketplace/Registry Architecture

**Sources:** smithery.ai, workos.com, nidhin.dev

### Architecture Overview

```
┌─────────────────────────────────────┐
│            Smithery Platform        │
│                                     │
│  ┌─────────┐   ┌──────────────────┐ │
│  │  Open   │   │  Auth Abstraction│ │
│  │ Catalog │   │  Layer           │ │
│  │(OpenAPI)│   │ - OAuth redirect │ │
│  └─────────┘   │ - Token exchange │ │
│                │ - Auto-refresh   │ │
│  ┌─────────────┴──────────────────┐ │
│  │         Gateway Layer          │ │
│  │ - MCP standard validation      │ │
│  │ - Metadata enrichment          │ │
│  │ - Protocol lifecycle mgmt      │ │
│  └────────────────────────────────┘ │
└─────────────────────────────────────┘
         ↕                    ↕
  Local/STDIO servers    Remote/HTTP servers
  (run on user's         (Smithery-hosted,
   machine)               managed lifecycle)
```

### Key Technical Details
- **Hybrid hosting:** Local/STDIO (data stays on user's machine) + Remote/HTTP (Smithery-hosted)
- **Auth abstraction:** For OAuth-required servers, Smithery manages redirect URIs, client IDs, and token exchange. Provides encrypted, write-only storage for API keys with auto-refresh
- **Protocol compliance:** Gateway validates MCP standard compliance + enriches metadata
- **MCPB bundles:** Servers published as packaged artifacts
- **Analytics:** Dashboard for publishers: tool call volumes, usage patterns, agent interactions
- **Limitation:** Production enterprise needs additional RBAC/compliance workflows on top of Smithery

---

## 4. Kong Konnect — MCP Registry Catalog

**Sources:** konghq.com, Kong official docs

> **Status:** Currently in **Tech Preview** via Konnect Labs

### How to Set Up

```bash
# 1. Enable via Konnect UI: Organization → Labs → Catalog - MCP Registry

# 2. Create a registry
curl -X POST "https://klabs.us.api.konghq.com/v0/mcp-registries" \
  -H "Authorization: Bearer $KONNECT_TOKEN" \
  --json '{
    "name": "internal-mcp-registry",
    "display_name": "Internal MCP Registry",
    "description": "Registry for approved internal AI agents"
  }'

# 3. Publish an MCP server to the registry
# POST /mcp-registries/{registryIdentifier}/v0.1/publish
```

### Architecture
- Extension of the existing Kong Konnect **Service Catalog** — links MCP servers to underlying APIs for unified ownership/dependency tracking
- Implements the REST API spec from the **Agentic AI Foundation (AAIF)**

### Gateway Capabilities
- **AI MCP Proxy Plugin:** Translates between MCP and HTTP; lets MCP-compatible clients interact with REST APIs
- **Security plugins:** OAuth 2.1, API Key auth, Prometheus metrics on MCP routes
- **Kong Konnect MCP Server:** Open-source MCP server for querying Kong Konnect configs/traffic (agents can "see" your API landscape)

---

## 5. AWS — Private MCP Registry Patterns

**Sources:** aws.amazon.com, GitHub (awslabs), kiro.dev

### Pattern 1: S3 + CloudFront Static Registry (Simplest)

```
┌─────────────────────────────────────────────────────┐
│  S3 Bucket (private)                                │
│  stores: mcp-registry.json                          │
│  all public access blocked                          │
│  only CloudFront reads via Origin Access Control    │
└──────────────────────────┬──────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────┐
│  CloudFront (HTTPS only, TLS 1.2+)                  │
│  globally cached                                    │
│                                                     │
│  Optional security layers:                          │
│  ├── AWS WAF (IP-based / corporate VPN only)        │
│  └── CloudFront Signed URLs (token-based access)   │
└──────────────────────────┬──────────────────────────┘
                           │
                    AI Agents / Clients
```

**IaC:** CloudFormation templates with 3 modes:
- `Public` — open access
- `Restricted` — WAF IP filtering
- `Signed` — cryptographic token-based auth

**GitHub:** `awslabs/mcp` (official AWS MCP servers repo)

---

### Pattern 2: Open Source `agentic-community/mcp-gateway-registry`

**GitHub:** `github.com/agentic-community/mcp-gateway-registry`  
**AWS Blog:** *"Governing AI Assets at Scale with MCP Gateway"* (AWS Open Source Blog)

**Features:**
- Centralized hub for managing multiple MCP servers
- **Dynamic tool discovery** with semantic search
- **Enterprise authentication:** OAuth 2LO/3LO via Keycloak or Entra ID
- **Audit logging** for all tool calls

**Deployment options:**
- Amazon ECS (via Terraform)
- Amazon EKS (via Helm)
- Local EC2 or MacBook

---

### Pattern 3: Amazon Bedrock AgentCore Gateway (Managed Service, GA 2026)

```
┌────────────────────────────────────────────────────────────┐
│              Amazon Bedrock AgentCore                      │
│                                                            │
│  ┌─────────────────────┐    ┌─────────────────────────┐   │
│  │   AgentCore Gateway │    │   AWS Agent Registry    │   │
│  │                     │    │                         │   │
│  │ - Single secure     │    │ - Managed catalog for   │   │
│  │   entry point       │    │   MCP servers + skills  │   │
│  │ - Converts APIs +   │    │ - Approval workflows    │   │
│  │   Lambdas → MCP     │    │ - Publish/discover      │   │
│  │ - OIDC auth         │    └─────────────────────────┘   │
│  │   (Cognito/OIDC)    │                                   │
│  │ - Cedar policies    │    ┌─────────────────────────┐   │
│  │   (tool + param     │    │   CloudWatch            │   │
│  │   level)            │    │ - Agent trajectory      │   │
│  └─────────────────────┘    │   tracing               │   │
│                             │ - Tool execution logs   │   │
│                             └─────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

**Cedar policies:** Tool-level and parameter-level access control (e.g., agent X can call `list_files` but not `delete_file`)

---

### Kiro IDE (AWS's own IDE) — Enterprise Governance Pattern

- Admins define vetted MCP servers in a JSON registry file in Settings > Shared settings
- Users (via IAM Identity Center) are restricted to the approved list
- Registry syncs periodically (e.g., every 24 hours) for version-pinned compliance

---

## 6. TrueFoundry — Enterprise MCP Gateway & Registry

**Sources:** truefoundry.com (multiple blog posts)

### Core Architecture

```
┌────────────────────────────────────────────────────┐
│              TrueFoundry Platform                  │
│                                                    │
│  AI Agent                                          │
│      ↓                                             │
│  ┌───────────────────────────────────────────┐    │
│  │           MCP Gateway (Proxy)             │    │
│  │ - Intercepts ALL agentic requests         │    │
│  │ - Real-time auth + authorization          │    │
│  │ - Rate limiting + policy enforcement      │    │
│  │ - Parameter validation (SQL injection etc)│    │
│  │ - Strips credentials from LLM context     │    │
│  └───────────────┬───────────────────────────┘    │
│                  ↓                                 │
│  ┌───────────────────────────────────────────┐    │
│  │     Centralized MCP Registry              │    │
│  │ - Single source of truth for all servers  │    │
│  │ - Manages metadata + access policies      │    │
│  │ - RBAC-filtered tool discovery            │    │
│  │ - Credential mapping                      │    │
│  └───────────────────────────────────────────┘    │
└────────────────────────────────────────────────────┘
```

### Enterprise Capabilities
- **On-Behalf-Of (OBO) Access:** Validates user JWT/OIDC identity and propagates downstream — agents only access data the specific user is authorized to see
- **Security Guardrails:** Prevents credentials from reaching the LLM context window; parameter validation prevents injection attacks
- **Observability:** Every tool invocation logged with agent identity, user context, response status — supports SOC 2, HIPAA, GDPR
- **Deployment:** Customer VPC, on-premise, or air-gapped environments for data sovereignty

---

## 7. Zuplo — MCP Gateway with Approved-Server Registry

**Sources:** zuplo.com (multiple blog posts)

### Key Blog Posts
1. **"Introducing the Zuplo MCP Gateway"** — overview of capabilities (public beta)
2. **"The Three Gates of AI Infrastructure"** — API gateway, AI gateway, and MCP gateway taxonomy
3. **"MCP Gateways: Buy or Build Your Own?"** — decision framework
4. **"Why Enterprises Need an MCP Gateway"** — security/compliance focus

### Technical Details
- **Virtual MCP Servers:** Creates curated "virtual" upstream MCP server versions — expose only specific tools a team/agent needs
- **Auth wrapping:** Wraps upstream servers in OAuth 2.0 even if they only support API keys
- **Policy enforcement:** Rate limiting, PII redaction, prompt injection protection
- **Audit trail:** Unified trail for all MCP tool calls
- **GitOps workflow:** TypeScript-programmable, edge-deployed — shares infrastructure with Zuplo's existing REST/GraphQL routes
- **"Shadow MCP" prevention:** Centralized approved-server registry prevents unauthorized tool use

---

## 8. Tyk API Gateway — Native MCP Registry + Gateway

**Sources:** tyk.io (multiple blog posts)

### Technical Differentiators
- **MCP as first-class citizen** (not a plugin) — understands semantic meaning of MCP traffic: specific tool invocations, not just generic JSON-RPC
- **Tool-Level Governance:** Granular per-tool rate limiting (e.g., `list_files` vs. `execute_sql` can have different limits)
- **Unified Control Plane:** MCP proxies alongside REST/GraphQL/gRPC in the same Tyk Dashboard, same auth methods (OAuth 2.1, JWT, mTLS)
- **Observability:** Emits MCP-specific signals including JSON-RPC method, primitive types, tool-level audit trails
- **Conversion tool:** `@tyk-technologies/api-to-mcp` — dynamically transforms OpenAPI/REST into MCP tools
- **Philosophy:** Treating MCP governance as "scope expansion" for existing API platform teams

---

## 9. Cloudflare — Edge-Native MCP Registry & Hosting

**Sources:** cloudflare.com (multiple blog posts), developers.cloudflare.com/agents/

### Timeline
- **April 2025:** Industry's first remote MCP server announced — build/deploy AI agents at edge scale
- **February 2026:** "Code Mode" — LLM writes code against a typed SDK executed in a Dynamic Worker (reduces token consumption by up to 99.9%)
- **June 2026:** AI agents can deploy projects via `wrangler deploy --temporary` without manual signup

### Architecture
- **GitHub:** `cloudflare/mcp-server` — includes Workers Bindings, AI Gateway, DNS Analytics MCP servers
- **Enterprise Reference Architecture:** Published pattern for enterprise MCP deployments using MCP Gateways for security, observability, and "Shadow MCP" detection
- **Web Bot Auth:** Cryptographic signing for a registry of bots/agents for discovery and security

---

## 10. HashiCorp / Terraform — Policy-as-Code Governance for MCP

**Sources:** hashicorp.com (multiple docs pages)

### Terraform MCP Server (GA)
- Bridges AI assistants (Claude Desktop, GitHub Copilot, IBM watsonx) to Terraform-specific data
- AI can search/retrieve Sentinel policies from the Terraform Registry
- Registry + HCP Terraform integration: AI understands org standards, accesses approved modules, generates compliant code
- New feature: `attach_policy_set_to_workspaces` — manage governance via natural language chat
- Security: MCP server enforces existing Terraform auth/authorization without exposing sensitive credentials to the AI

### Policy-as-Code Frameworks Comparison

| | Sentinel | OPA |
|---|---|---|
| **Origin** | HashiCorp-native | Open-source |
| **Language** | Sentinel language | Rego (declarative) |
| **Integration** | Tight HashiCorp ecosystem (TF, Vault, Consul) | Tool-agnostic (K8s, CI/CD) |
| **Data inputs** | Native `tfplan`, `tfstate`, `tfconfig` | JSON-based inputs |

---

## 11. Open Source Self-Hosted MCP Registry Projects

### A. Official: `modelcontextprotocol/registry`

| | |
|---|---|
| **GitHub** | https://github.com/modelcontextprotocol/registry |
| **Language** | Go (requires Go 1.24.x) |
| **Database** | PostgreSQL |
| **Deployment** | Docker, `make dev-compose` |
| **Image build** | `ko` tool |
| **Self-hostable** | Yes — fork and deploy with Docker |

Metaregistry — stores metadata only, does NOT host server code itself.

---

### B. ToolHive by Stacklok (Apache 2.0)

| | |
|---|---|
| **GitHub** | https://github.com/stacklok/toolhive + `stacklok/toolhive-registry-server` |
| **Docs** | https://docs.stacklok.com |

**Features:**
- Self-hosted Registry Server — private, vetted MCP server catalog
- Container isolation for all MCP servers
- Centralized secrets management
- Audit logging
- **Kubernetes Operator** — declarative (GitOps), IdP integration, performance monitoring
- Desktop app for local use; Registry Server + Gateway for enterprise
- **Stacklok Enterprise:** Commercial hardened distribution; Okta/Entra ID integrations, expert support

---

### C. MCPJungle

| | |
|---|---|
| **GitHub** | https://github.com/mcpjungle/MCPJungle |
| **Docs** | https://docs.mcpjungle.com |
| **Deployment** | Single binary + Docker Compose |

**Features:** Unified single endpoint, centralized registry, access control, Tool Groups (expose only subsets of tools), observability.

---

### D. AnythingMCP

| | |
|---|---|
| **GitHub** | https://github.com/HelpCode-ai/anythingmcp |
| **Deployment** | Docker Compose, Kubernetes (Helm), Railway, DigitalOcean |

**Features:** Bridges REST, SOAP, WSDL, GraphQL, SQL/NoSQL → MCP tools. Web dashboard, audit logs, marketplace. AES-256-GCM credential encryption in Postgres.

```bash
# Quickstart
git clone https://github.com/HelpCode-ai/anythingmcp
bash setup.sh
```

---

### E. Simplest Pattern: Static JSON Registry

Host a `mcp-registry.json` on any HTTPS endpoint:
- Private S3 bucket + CloudFront
- GitHub Pages (internal GitHub Enterprise)
- Internal Nginx/Caddy web server

The `/.well-known/mcp.json` endpoint pattern is also proposed for auto-discovery.

---

## 12. Speakeasy — Internal MCP Registry as "AI Control Plane"

**Sources:** speakeasy.com

- Treats MCP servers as first-class citizens alongside SDKs
- **Internal MCP Registry feature:** Add remote server by URL in dashboard; system verifies MCP protocol compliance, then brings it under the same governance umbrella
- **Governance:**
  - Network-level access controls on who can connect to which servers
  - Centralized audit trail for tool calls
  - Real-time dashboards for traffic, usage, "Shadow MCP" detection
- **SDK generation:** Auto-generates type-safe SDKs from OpenAPI; CI/CD native via GitHub Actions

---

## 13. Solo.io — "Agentic Mesh" (Istio + MCP Registry)

**Sources:** solo.io

### Products
- **agentgateway** — AI-native data plane (built in Rust) for agent-to-agent (A2A) and agent-to-tool connectivity. Supports MCP. Bridges legacy APIs via "Code Mode."
- **agentregistry** — Centralized registry and governance platform for AI artifacts (MCP servers, agent skills). Publish, deploy, discover MCP servers with compliance across distributed environments.

### Istio Integration
In Ambient Mesh environments, `agentgateway` replaces/augments the Envoy waypoint proxy to handle AI-specific traffic while Istio handles identity (SPIFFE) and transport (mTLS).

---

## 14. Docker — MCP Catalog & Gateway

**Sources:** Docker official docs, Docker blog

- **Docker MCP Gateway** (open-source) — Enterprise-ready proxy. Runs MCP servers in isolated Docker containers with security restrictions and resource limits
- **Docker MCP Catalog** — Centralized registry for discovering, sharing, and deploying verified MCP servers packaged as Docker images with:
  - Provenance tracking
  - Cryptographic signatures
  - SBOMs (Software Bill of Materials)
- **Docker Desktop:** MCP Toolkit provides one-click setup
- **Testcontainers integration:** `DockerMcpGatewayContainer` Java module for programmatically spinning up and testing MCP gateway environments

---

## 15. Portkey.ai — AI Gateway + MCP Registry

**Sources:** portkey.ai

- **Centralized MCP Registry:** Approved inventory of MCP servers and tools with RBAC
- **Unified Authentication:** Single auth layer. Supports OAuth, API keys, Okta, Entra ID
- **Observability:** Full context logging for every tool call (who called what, parameters, response, latency)
- **Deployment:** AWS, Azure, GCP, OpenShift, Kubernetes; SaaS, hybrid, or air-gapped
- **Compliance:** SOC2, ISO 27001, GDPR, HIPAA
- **Dashboard:** Server Overview, Capabilities, Setup, and Access Control sections

---

## 16. Arcade.dev — MCP Runtime & Registry Pattern

**Sources:** arcade.dev

### Tool Poisoning Prevention
- **Formal registration workflows** — tools must be vetted and assigned a namespace
- **Cryptographic signature verification** against trusted registry — detects "rug pull" (tool definition changes post-publish)
- **Tool description sanitization** — strips malicious directives / prompt injection before reaching LLM
- **RBAC** — fine-grained access so agents invoke only approved tools
- **Delegated user access:** Agent actions treated as delegated user access; every action tied to authenticated identity

---

## 17. Company-Specific MCP Servers (Notable Integrations)

These companies haven't published internal registry details, but their MCP server implementations show the breadth of adoption:

| Company | MCP Server | What It Does |
|---------|------------|--------------|
| **Stripe** | Official MCP server | Billing, subscription management, payment operations |
| **Shopify** | "MCP-native" environment | Storefront and Orders endpoints for AI agents |
| **Atlassian** | Jira + Confluence MCP | Create, search, transition issues via natural language |
| **Datadog** | Observability MCP server | Natural language queries: logs, traces, metrics |
| **PagerDuty** | Incident response MCP | On-call schedules, service dependencies, incident context |
| **Twilio** | Documentation MCP | AI-indexed access to OpenAPI specs across 30+ products |
| **Vercel** | `mcp.vercel.com` | `npx add-mcp https://mcp.vercel.com` |

**Datadog's philosophy:** Treat internal interfaces as machine-readable by default ("Bezos API Mandate" approach — every internal service must expose an MCP-compatible API).

---

## 18. Enterprise-Managed Authorization (EMA) — The New Standard

As of June 2026, **Enterprise-Managed Authorization (EMA)** has emerged as the industry standard for enterprise MCP auth:

- **"Zero-touch" OAuth:** Organizations provision access centrally via Okta/Entra ID
- Users don't manually authorize every server
- Every agent action is tied to a specific user identity
- Replaces ad-hoc static API keys and PATs

---

## 19. Discovery Mechanisms — Summary

Three patterns in use today:

| # | Mechanism | How It Works | Used By |
|---|-----------|-------------|---------|
| **1** | **Registry API** | Clients query a REST API (OpenAPI spec) for a list of servers | Smithery, Kong, Azure API Center, GitHub Copilot |
| **2** | **`/.well-known/mcp.json`** | Lightweight decentralized — servers expose this endpoint for auto-detect | Proposed standard, not yet universal |
| **3** | **Static JSON file** | Simplest — hosted on HTTPS endpoint, client polls it | AWS S3+CloudFront, GitHub Pages, internal Nginx |

---

## 20. Standards Referenced in MCP Registry Implementations

MCP registries are not an RFC themselves, but are built on:

| RFC | Description |
|-----|-------------|
| JSON-RPC 2.0 | Core messaging protocol |
| OAuth 2.1 | Authorization |
| RFC 6750 | Bearer Token Usage |
| RFC 8414 | Authorization Server Metadata |
| RFC 7591 | Dynamic Client Registration |
| RFC 9728 | Protected Resource Metadata |

---

## 21. Key Reference URLs

| Source | URL |
|--------|-----|
| GitHub Copilot MCP Registry docs | `github.com` → Enterprise → AI controls → MCP |
| Azure API Center MCP docs | https://learn.microsoft.com/en-us/azure/api-center/register-discover-mcp-server |
| Azure APIM MCP docs | https://learn.microsoft.com/en-us/azure/api-management/mcp-server-overview |
| Azure AI Gateway lab | https://aka.ms/ai-gateway |
| AWS open source MCP gateway | https://github.com/agentic-community/mcp-gateway-registry |
| AWS official MCP servers | https://github.com/awslabs/mcp |
| AWS Lambda MCP adapter | https://github.com/awslabs/run-model-context-protocol-servers-with-aws-lambda |
| Official MCP Registry (Go) | https://github.com/modelcontextprotocol/registry |
| ToolHive registry server | https://github.com/stacklok/toolhive-registry-server |
| MCPJungle | https://github.com/mcpjungle/MCPJungle |
| AnythingMCP | https://github.com/HelpCode-ai/anythingmcp |
| Cloudflare MCP server | https://github.com/cloudflare/mcp-server |
| Kong MCP registry API | https://klabs.us.api.konghq.com/v0/mcp-registries |
| Smithery | https://smithery.ai |
| Vercel MCP server | https://mcp.vercel.com |
| mcp.azure.com | Microsoft's demo environment |
