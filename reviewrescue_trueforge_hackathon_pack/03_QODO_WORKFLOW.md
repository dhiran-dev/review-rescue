# Qodo Workflow

Qodo is mandatory only for **Best Code Quality**, but should be treated as part of the build process.

## Truthful timing

The event began on 24 August. Install Qodo **immediately** and do not claim it was installed on day one if it was not. Judges inspect the PR history.

## Required operating pattern

1. Protect `main` from direct feature commits.
2. Open small pull requests from the first implementation change.
3. Let Qodo run `/describe`, `/review` and `/improve`.
4. Fix valid findings before merge.
5. Reply with technical reasoning when rejecting a finding.
6. Keep tests and documentation in the same PR as the relevant behavior.

## Suggested PR trail

1. Foundation, threat model, CI and Qodo config
2. Expo rejection fixture and deterministic failing check
3. TrueForge agent and GitHub read flow
4. Patch generation and independent verifier
5. Approval-gated GitHub PR creation
6. Restricted ASC CLI MCP adapter
7. UI, reconnect test, demo fixtures and README
8. Hardening, accessibility and final documentation

## Evidence to retain

- Qodo comments on every meaningful PR
- Commits that address findings
- Explanations for rejected findings
- Passing CI links
- No single giant final PR

## Configuration

A minimal `.pr_agent.toml` is included in `examples/`. Qodo states repository configuration applies to pull requests created after the file is merged, so merge it early.

Sources:

- https://www.wemakedevs.org/hackathons/trueforge
- https://docs.qodo.ai/qodo-documentation/code-review/get-started/configuration-overview/configuration-file
