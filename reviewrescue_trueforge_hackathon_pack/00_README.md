# ReviewRescue — TrueForge Hackathon Pack

**Fact-checked:** 25 August 2026

## One-line architecture

**ReviewRescue** is the product; **TrueForge** runs the agent; **MCP servers** expose controlled tools; the **ASC CLI** supplies Apple integration; **Next.js** presents the workflow; **Qodo** reviews our pull requests.

## Recommended build

```text
ReviewRescue web workspace
        ↓
TrueForge session
        ├─ GitHub MCP
        ├─ restricted App Store MCP → pinned `asc` CLI
        ├─ parallel subagents
        ├─ isolated sandbox
        └─ approval before external writes
```

## Frozen MVP

One Expo rejection scenario, end to end:

1. Paste a clearly labelled synthetic Apple rejection.
2. Inspect a real public Expo fixture repository.
3. Create a deterministic failing check.
4. Generate a patch.
5. Independently verify it.
6. Show evidence and limitations.
7. Stop for approval.
8. Open a real GitHub pull request.
9. Draft an evidence-backed App Review response.

No payments, Android, ASO, automatic submission, or broad guideline coverage.

## Pack contents

| File | Purpose |
|---|---|
| `01_HACKATHON_RULES_FACTCHECK.md` | Binding rules, dates and corrections |
| `02_JUDGING_AND_PRIZE_STRATEGY.md` | How to target every prize pool |
| `03_QODO_WORKFLOW.md` | Review trail required for the Mac Mini track |
| `04_REVIEWRESCUE_SCOPE.md` | Exact product boundary and demo case |
| `05_TRUEFORGE_ARCHITECTURE.md` | Runtime, agents, tools and approval design |
| `06_ASC_CLI_MCP_INTEGRATION.md` | Safe Apple integration plan |
| `07_IMPLEMENTATION_PLAN.md` | Repository structure, PR sequence and exit criteria |
| `08_SECURITY_AND_ADVERSARIAL_REVIEW.md` | Failure modes and guardrails |
| `09_DEMO_AND_SUBMISSION_CHECKLIST.md` | Three-minute demo and final submission list |
| `10_SOURCE_REGISTER.md` | Source-of-truth register |
| `examples/` | Starter configurations and templates |

## Immediate order

1. Create the public repository and install Qodo immediately.
2. Open the foundation PR instead of committing directly to `main`.
3. Run TrueForge locally and prove one GitHub read tool, one sandbox command and one approval.
4. Build the fixture and deterministic rejection check.
5. Add the custom App Store MCP only after the core flow works.
