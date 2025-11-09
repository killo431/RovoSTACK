# IDE — Phase 1 Plan: Environment & Foundation Setup

Revision: 2025-11-09 | Owner: Platform Engineering | Status: Draft

## Objective
Establish local and protocol-level development base: Agents (VS Code, Kiro, Gemini, RovoDev) and mcpo prototype.

## Tasks
1. Install client tooling: VS Code + Gemini Code Assist, Amazon Kiro IDE, Atlassian RovoDev CLI.
2. Install Python and mcpo: python -m pip install --user mcpo
3. Add .vscode/mcp.json and ~/.gemini/settings.json samples to developer machines.
4. Validate:
   - gemini --version
   - acli rovodev --help
   - kiro --info
5. Run baseline test:
   - Start local mcpo: mcpo --stdio
   - Run a "hello world" MCP call and confirm handshake.

## Deliverables
- Confirmation logs from each client.
- .vscode/mcp.json and ~/.gemini/settings.json committed to templates/.
- plans/ide-phase1-plan.md (this file).

## Handoff
- On approval, proceed to Phase 2: Free LLM Proxy Integration.