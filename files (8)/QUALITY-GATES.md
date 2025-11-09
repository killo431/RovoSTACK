# QUALITY GATES — Enforcement & Automation (Phase VI)

## Implementation Phase
- Tests written first (TDD).
- Tests must initially fail (Red).
- Minimal code to pass tests (Green).
- Linting and formatting must pass.
- CI pipeline green before review.

## Review Phase
- QA coverage ≥ 80% (doc/test coverage).
- Documentation updated for changes.
- PR summary generated and validated (RovoDev + Review subagent).
- Automated security & lint checks pass.

## Commit Phase
- Human approval recorded (RovoDev).
- All tests pass in CI.
- No unrelated changes in commit.
- Commit message matches template.

## Automations to implement
- Doc coverage check (fail gate if < 80%).
- Token audit logging per request and alerting.
- PR compliance job (.github/workflows/pr-compliance.yml).

## Metrics & Alerts
- Proxy latency (p95) > 3s → page Platform Eng
- RovoDev token spend > 5M/day → notify DevOps
- LLM fallback rate > 10% → notify AI Ops