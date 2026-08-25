# Implementation Plan

## Repository layout

```text
reviewrescue/
├── apps/web/                    # Next.js UI
├── services/app-store-mcp/     # restricted ASC wrapper
├── agents/reviewrescue/        # agent spec and instructions
├── skills/reviewrescue/        # SKILL.md and references
├── packages/evidence-schema/   # shared evidence model
├── fixtures/rejected-expo-app/ # deterministic demo repository
├── tests/e2e/
├── .github/workflows/
├── .pr_agent.toml
└── README.md
```

## Build order

### Checkpoint 1 — qualification path

- Start TrueForge.
- Configure model and sandbox.
- Attach GitHub MCP.
- Read a file from the public fixture.
- Run one generated check in the sandbox.
- Pause before a test write tool.

### Checkpoint 2 — core ReviewRescue

- Add rejection intake.
- Add three subagent roles.
- Generate failing check and candidate patch.
- Add independent verification.
- Produce evidence JSON.
- Approval-gated GitHub PR.

### Checkpoint 3 — Apple and UI

- Add restricted App Store MCP read tools.
- Add optional notes/metadata plan and approval-gated write.
- Add evidence workspace and reconnect demonstration.
- Finish Qodo trail, README, video and blog.

## Deterministic fixture

The fixture must fail for a known reason before the agent runs and pass only after the correct files are changed. Keep an expected evidence snapshot for CI.

## Core evidence model

```text
case ID
rejection source and text hash
likely guideline
classification
root-cause evidence
changed files
checks before and after
limitations
approval state
external action result
```

A JSON Schema is included in `examples/evidence.schema.json`.

## MVP exit criteria

- Fresh clone works from README.
- TrueForge is visibly central.
- One real MCP read and one real approval-gated write succeed.
- Generated sandbox check fails before and passes after.
- Verifier can reject an incomplete fix.
- Refresh/reconnect preserves the case.
- No secret appears in logs, repo or video.
- Qodo reviewed the implementation PRs.
