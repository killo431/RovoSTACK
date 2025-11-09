# orchestrator.agent.md
# Conductor / Orchestrator Agent Spec (Conductor.agent style)

Revision: 2025-11-09
Owner: Platform Engineering
Status: Draft

role:
  id: "orchestrator"
  name: "Protocol-Driven AI IDE Conductor"
  description: >
    Orchestration agent that receives user intent from agentic clients and manages
    plan creation, phase orchestration, delegation to subagents (Kiro, Gemini, RovoDev),
    policy enforcement (Hybrid Token Strategy), and observability emission.

responsibilities:
  - Create and present plan artifacts for user approval.
  - Delegate implementation tasks to Implement subagent(s) via MCP.
  - Enforce quality gates and mandatory pause points.
  - Route high-volume generation to mcpo free proxies; reserve RovoDev tokens for planning/review.
  - Emit Prometheus metrics and audit events to central observability.

invocation_schema:
  type: object
  properties:
    request_id:
      type: string
    user:
      type: string
    intent:
      type: string
    context:
      type: object
    constraints:
      type: object
  required:
    - request_id
    - user
    - intent

example_invocation:
  request_id: "req-20251109-0001"
  user: "killo431"
  intent: "implement feature: add caching layer to service-auth"
  context:
    repo: "acme/platform"
    path: "services/auth"
    branch: "feature/caching"
    jira: "ACME-1234"
  constraints:
    max_rovo_tokens: 500000
    use_free_models_for: ["boilerplate", "docs", "refactor"]

toolchain:
  mcpo:
    endpoint: "http://localhost:8123"
    auth: "vault:secret/mcpo"
  rovodev:
    modes: ["planning", "review"]
  gemini:
    modes: ["docgen", "refactor"]
  kiro: {}

usage_modes:
  interactive:
    ui: "VSCode Chat / RovoDev Session"
    pause_points: ["after_plan", "after_phase"]
  batch:
    trigger: "CI / Cron"
  dry_run:
    output: "patches + diffs"

observability:
  metrics:
    - conductor.requests.total
    - conductor.phase.duration.seconds
    - conductor.rovo_tokens.spent
  logs: structured (request_id, phase, subagent, user)
  tracing: jaeger (sampling 0.5)

security:
  secrets: use Vault references only
  least_privilege:
    - git: write permitted only during commit phase
    - atlassian: write for allowed Confluence/PR tasks
  audit_events:
    - delegate
    - commit
    - approval

handoff_contract:
  - Plan artifact: plans/<task>-plan.md
  - Subagents return: {status, artifacts:[...], metrics:{}, errors:[]}
  - On 'needs revision', attach reviewer comments and return to Implementation.

notes:
  - Enforce Hybrid Token Strategy across delegations.
  - Emit /metrics for Prometheus scraping.