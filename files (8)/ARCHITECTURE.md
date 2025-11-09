# Architecture and Workflow Visualization — Protocol-Driven AI IDE

This document visualizes the system architecture, workflow cycles, agent interactions, and phase logic for the cost-optimized, protocol-driven AI IDE stack.

## System Architecture

┌────────────────────────────────────────────────────────────────────────────┐
│                            USER INTERFACE LAYER                            │
│       (VS Code, Gemini CLI, Amazon Kiro IDE, Atlassian RovoDev)           │
└─────────────────────────────────┬──────────────────────────────────────────┘
                                  │
                                  │ User Input / Command
                                  ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                            ORCHESTRATION LAYER                             │
│                        (Protocol-Driven AI Conductor)                      │
│                                                                            │
│  ┌────────────────────────────────────────────────────────────────────┐   │
│  │ Workflow Control:                                                   │   │
│  │ • Phase Planning (via RovoDev / Jira Context)                       │   │
│  │ • Implementation & Codegen (via Free LLM Proxy)                     │   │
│  │ • Documentation (via Gemini CLI)                                    │   │
│  │ • Review & Reporting (via Atlassian MCP)                            │   │
│  └────────────────────────────────────────────────────────────────────┘   │
└───────────────┬────────────────────────────┬───────────────────────────────┘
                │                            │
                │                            │
         Delegates via MCP             Observes Metrics
                │                            │
                ▼                            ▼
┌───────────────────────────┐     ┌───────────────────────────────┐
│   Model Context Protocol  │     │  Observability & Cost Control │
│   (MCP Fabric Layer)      │     │ (Prometheus + Grafana + Vault)│
└──────────┬────────────────┘     └───────────────────────────────┘
           │
           │ Routes requests, tool discovery, and key management
           ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                        MODEL BACKEND (FREE LLM LAYER)                      │
│                                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │ Groq Llama3  │  │ Gemini 2.5   │  │ Together AI  │  │ OpenRouter   │   │
│  │ (Primary)    │  │ (Fallback)   │  │ (Optional)   │  │ (Backup)     │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                                            │
│  Routes through: `mcpo` Proxy → Token Budgeting → LLM Response Cache       │
└────────────────────────────────────────────────────────────────────────────┘

---

## Complete Workflow Cycle

                 ╔══════════════════════╗
                 ║  START: User Input   ║
                 ╚══════════════════════╝
                           │
                           ▼
             ┌──────────────────────────────┐
             │ PHASE 1: CONTEXT PLANNING    │
             └──────────────────────────────┘
                           │
     ┌─────────────────────┼─────────────────────┐
     │                     │                     │
     ▼                     ▼                     ▼
┌────────────┐      ┌────────────┐       ┌──────────────┐
│ Retrieve   │      │ Generate   │       │  User Review │
│ Context    │─────▶│   Plan     │──────▶│  & Approval  │
│ (Jira/FS)  │      │ (Kiro +    │       │  (RovoDev)   │
│             │      │  Gemini)  │       │              │
└────────────┘      └────────────┘       └──────┬───────┘
                                                 │
                                                 ▼
                                          Plan Approved
                                                 │
                                                 ▼
                     ╔════════════════════════════════════╗
                     ║   PHASE 2: IMPLEMENTATION (TDD)    ║
                     ╚════════════════════════════════════╝
                                                 │
                ┌────────────────────────────────┴────────────────────────────┐
                │                                                            │
                ▼                                                            ▼
        ┌─────────────┐                                             ┌─────────────┐
        │ Write Tests │                                             │ Implement   │
        │   (Fail)    │──────▶ TDD Loop ───────▶│ Run Tests (Pass) ││ Refactor   │
        └─────────────┘                                             └─────────────┘
                                                 │
                                                 ▼
                                         ┌────────────┐
                                         │ Lint/Format│
                                         └─────┬──────┘
                                               │
                                               ▼
                        ╔════════════════════════════════════╗
                        ║   PHASE 3: REVIEW & COMMIT         ║
                        ╚════════════════════════════════════╝
                                               │
                                               ▼
                           ┌────────────────────────────────┐
                           │ Review Results (MCP → RovoDev) │
                           ├────────────────────────────────┤
                           │ Approved?                      │
                           └───────┬───────────────┬────────┘
                                   │               │
                                  YES             NO
                                   │               │
                                   ▼               ▼
                         ┌────────────────┐  ┌───────────────┐
                         │  Generate Commit│  │ Send Feedback │
                         │  & Push Code   │  │  to Agent     │
                         └────────┬───────┘  └───────────────┘
                                   │
                                   ▼
                         ╔══════════════════════╗
                         ║   PHASE 4: COMPLETE  ║
                         ╚══════════════════════╝

---

## Agent Interaction Sequence

Time ─────────────────────────────────────────────────────────────▶

User       VSCode/Gemini      MCP Proxy        LLM Backend     RovoDev/Jira
 │              │                 │                 │                 │
 │  Request     │                 │                 │                 │
 ├─────────────▶│                 │                 │                 │
 │              │  Register MCP   │                 │                 │
 │              ├────────────────▶│                 │                 │
 │              │                 │  Route Prompt   │                 │
 │              │                 ├────────────────▶│                 │
 │              │                 │                 │ Process Prompt  │
 │              │                 │◀────────────────┤                 │
 │              │ Receive Result  │                 │                 │
 │◀─────────────┤                 │                 │                 │
 │  Show Plan   │                 │                 │                 │
 │ Approve Plan │                 │                 │                 │
 ├─────────────▶│                 │                 │                 │
 │              │ Implementation  │                 │                 │
 │              ├────────────────▶│                 │                 │
 │              │                 │ Call Free LLM   │                 │
 │              │                 ├────────────────▶│                 │
 │              │                 │                 │  Generate Code  │
 │              │                 │◀────────────────┤                 │
 │              │ Review Phase    │                 │                 │
 │              ├────────────────▶│                 │                 │
 │              │                 │ Forward Summary │                 │
 │              │                 ├────────────────▶│                 │
 │              │                 │                 │                 │
 │◀─────────────┤◀────────────────┴────────────────┴─────────────────┘
 │  Commit Msg  │
 │  & Completion│

---

## File Structure During Workflow

project-root/
│
├── agents/
│   ├── orchestrator.agent.md
│   ├── kiro-subagent.agent.md
│   ├── gemini-subagent.agent.md
│   ├── rovodev-subagent.agent.md
│   └── review-subagent.agent.md
│
├── plans/
│   ├── ide-phase1-plan.md
│   ├── ide-phase2-implementation.md
│   ├── ide-phase3-review.md
│   └── ide-complete.md
│
├── src/
│   ├── code/
│   ├── utils/
│   └── main.py
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
└── .vscode/mcp.json

---

## State Machine: Project Lifecycle

┌──────────────┐
│   PLANNED    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│IMPLEMENTING  │
└──────┬───────┘
       │ Done
       ▼
┌──────────────┐
│  REVIEWING   │
└──────┬───────┘
   Approved│  Rework
           ▼
┌──────────────┐
│ COMMITTING   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  COMPLETE    │
└──────────────┘

---

## Quality Gates

Implementation Phase
  ✓ Tests written first
  ✓ Tests fail initially
  ✓ Code passes tests
  ✓ Lint/Format clean
  ✓ CI green

Review Phase
  ✓ QA coverage ≥ 80%
  ✓ Docs updated
  ✓ Commit message formatted

Commit Phase
  ✓ All tests pass
  ✓ RovoDev approval recorded
  ✓ No drift from plan

---

## Communication Pattern

Synchronous Calls:      User ↔ VS Code / CLI ↔ MCP Proxy ↔ LLM  
Asynchronous Events:    Proxy → Observability → Prometheus/Grafana  
Pause Points:           After Plan Creation, Review Approval, Final Commit

---

## Legend

┌─────────┐  Process or Agent  
│ Agent   │  
└─────────┘  
╔═════════╗  Mandatory User Step  
║ Approve ║  
╚═════════╝  
▶ Flow Direction  
✓ Pass / Success  
❌ Fail / Rework