# Plan & Task Flow — Protocol-Driven AI IDE (Cost-Optimized, Agentic Stack)

Revision: 2025-11-09 | Owner: Platform Engineering | Status: Draft

## 1. Overview

### 1.1 Purpose
This plan defines the architectural and operational blueprint for a Protocol-Driven AI IDE, integrating Atlassian RovoDev, Amazon Kiro, and Google Gemini within a unified, cost-optimized, agentic stack. It follows a three-layer decoupled model:

Layer | Function | Core Components
---|---:|---
1 | Agentic Clients (Brain) | RovoDev CLI/VSCode, Amazon Kiro IDE, Gemini CLI
2 | MCP Context Layer (Nervous System) | Model Context Protocol (MCP), standard JSON-RPC transport
3 | Pluggable LLM Backend (Fuel) | Free-tier generative models via a generic proxy (mcpo)

---

## 2. Architectural Phases

### 2.1 Phase I — Foundation and Design
#### 2.1.1 Objectives
- Establish the base 3-layer architecture.
- Document roles, dependencies, and context flow.
- Implement cost controls via “Hybrid Token Strategy.”

#### 2.1.2 Tasks
- Map existing development environments (VS Code, Kiro, Gemini) to the 3-layer model.
- Define the “Hybrid Token Strategy”:
  - RovoDev tokens reserved for Atlassian ecosystem tasks.
  - Free models (Groq, Gemini 2.5 Pro) handle boilerplate, docgen, refactoring.
- Approve provider list (Groq, Google AI Studio, Together AI) and API key provisioning via Vault.
- Draft baseline diagram and flow artifacts.

#### 2.1.3 Deliverables
- System diagram (ai-ide-stack.drawio)
- Token routing logic document
- MCP client-server matrix
- Security policy draft

---

### 2.2 Phase II — MCP Infrastructure Setup
#### 2.2.1 Objectives
Deploy and configure the Model Context Protocol (MCP) as the unified tool discovery and routing layer.

#### 2.2.2 Tasks
- Install and configure generic MCP Proxy (mcpo):
  - pip install mcpo
  - Configure stdio transport for local execution (mcpo --stdio).
- Define Environment Variables:
  - MCPO_PROVIDER_URL=https://api.groq.com/openai/v1
  - MCPO_PROVIDER_KEY (Vault secret)
  - MCPO_DEFAULT_MODEL=llama3-70b
- Configure MCP Clients:
  - .vscode/mcp.json
  - ~/.gemini/settings.json
  - Kiro IDE → MCP settings panel
- Enable Atlassian and GitHub MCP Servers:
  - Atlassian (https://mcp.atlassian.com/v1/sse)
  - GitHub (npx @github/mcp-server)

#### 2.2.3 Deliverables
- MCP proxy configuration file
- Service registration manifest
- Sample workspace configs (mcp.json, settings.json)

#### 2.2.4 Dependencies
- Vault secrets established; network allowlist approved.

---

### 2.3 Phase III — Agentic Client Integration
#### 2.3.1 Objectives
Connect all agentic clients through MCP, ensuring context-aware routing and minimal token spend.

#### 2.3.2 Tasks
- VS Code Integration:
  - Install Atlassian, Gemini Code Assist, Amazon Q Developer extensions.
  - Verify MCP connection via .vscode/mcp.json.
  - Create workspace Chat Modes: @freecode_mode, @jpm_mode, @aws_mode.
- Gemini CLI Integration: modify ~/.gemini/settings.json to add MCP servers.
- Kiro IDE Integration: Configure MCP GUI settings to align with VS Code.
- RovoDev CLI Integration: add proxy via acli rovodev mcp and validate local discovery.

#### 2.3.3 Deliverables
- Verified IDE interop matrix
- Screenshots/logs of successful tool discovery
- RovoDev CLI dual-mode validation report

---

### 2.4 Phase IV — Proxy & Free LLM Abstraction Layer
#### 2.4.1 Objectives
Enable free, pluggable model routing to Groq or Gemini APIs through a single MCP proxy.

#### 2.4.2 Tasks
- Deploy mcpo as a local service (systemd or containerized).
- Configure fallback chain: Gemini → Groq → Together → OpenRouter.
- Integrate observability (Prometheus metrics, Grafana dashboards).
- Add redaction filter for secrets before prompt dispatch.
- Validate token accounting and fallback routing under simulated rate-limit.

#### 2.4.3 Deliverables
- /etc/mcpo/config.yaml
- Prometheus metrics endpoint
- Security validation logs

#### 2.4.4 Dependencies
- Vault keys, monitoring stack, and CI test runners ready.

---

### 2.5 Phase V — Workflow Implementation
#### 2.5.1 Objectives
Deploy event-driven and manual workflows to showcase stack capabilities.

#### 2.5.2 Core Workflows
- Spec-to-Implementation (Kiro): product.md, structure.md, tech.md → Kiro → MCP → Free LLM Proxy → Codegen → Commit.
- Pull Request Review (RovoDev): JIRA key + PR URL → RovoDev → Atlassian MCP → Free LLM Proxy → PR summary & compliance.
- Doc Automation (Gemini CLI): file save event → generate docstrings → publish via Confluence.

#### 2.5.3 Deliverables
- Automation scripts (gemini, acli rovodev, kiro hook)
- CI job templates (.github/workflows/ai-ide.yml)
- Demo logs

---

### 2.6 Phase VI — Observability & Quality Gates
#### 2.6.1 Objectives
Track performance, cost, and quality.

#### 2.6.2 Metrics
Metric | Target | Owner
---|---:|---
Proxy latency (p95) | <3s | Platform Eng
RovoDev token spend | ≤ 5M/day | DevOps
LLM fallback rate | <10% | AI Ops
Doc coverage (auto-gen) | ≥ 80% | QA Lead

#### 2.6.3 Tasks
- Integrate Prometheus metrics into mcpo.
- Build Grafana dashboard for token usage and request rate.
- Implement QUALITY-GATES.md automation: doc coverage, PR review compliance, token audit.

---

## 3. Deliverable Artifacts

Artifact | Description | Location
---|---|---
ARCHITECTURE-PLANNING.md | Master plan | /docs/architecture/
DEPLOYMENT-GUIDE.md | Deployment steps | /docs/deployment/
QUALITY-GATES.md | QA gates & thresholds | /docs/quality/
agents/ | Agent specs | /agents/
.vscode/mcp.json | IDE MCP config | Workspace root
~/.gemini/settings.json | CLI MCP config | Developer home

---

## 4. Implementation Dependencies
- Python 3.11+ / 3.12 recommended
- mcpo
- VS Code + Gemini Code Assist + Kiro IDE
- Atlassian Cloud (Jira/Confluence), GitHub API
- Prometheus, Grafana, Loki
- HashiCorp Vault

---

## 5. Expected Outcomes
- Seamless protocol-driven stack across RovoDev, Kiro, Gemini.
- 90% generative workload offloaded to free LLMs.
- ≤ 10% token consumption on RovoDev for high-context planning.
- Fully auditable, low-cost AI dev pipeline.