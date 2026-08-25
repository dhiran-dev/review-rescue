# TrueForge Architecture

## What TrueForge does

TrueForge is the agent runtime: model loop, MCP tools, skills, isolated sandbox, approvals, context management, subagents and session state. It can be driven through its bundled UI, HTTP/TypeScript SDK or embeddable React UI.

## Recommended system

```text
Next.js ReviewRescue workspace
            │
            ▼
TrueForge root agent
├── Policy subagent
├── Repository subagent
├── Verification subagent
├── GitHub MCP
├── restricted App Store MCP
├── ReviewRescue Skill
└── TrueForge sandbox
            │
            ▼
Evidence panel → human approval → GitHub PR
```

## Responsibility boundaries

| Component | Responsibility |
|---|---|
| Next.js UI | Intake, live status, evidence and approval presentation |
| TrueForge | Agent loop, tool calls, subagents, approvals and session persistence |
| GitHub MCP | Read repository; approval-gated branch and PR writes |
| Sandbox | Clone/check fixture, generate tests, run TypeScript/Expo validations, produce diff |
| App Store MCP | Typed, restricted `asc` operations outside the sandbox |
| Skill | Apple/Expo remediation procedure and refusal rules |

## Subagents

- **Policy:** map rejection to guideline and required evidence.
- **Repository:** identify relevant files, packages and code path.
- **Verifier:** define checks independently and reject weak fixes.

Keep three subagents; more will add noise to a three-minute demo.

## Sandbox checks

```text
npm test
npx tsc --noEmit
npx expo-doctor
npx expo config --type public
custom permission/privacy checks
generated rejection regression test
```

Do not claim a Linux sandbox performs a complete signed Xcode build. An optional GitHub Actions macOS or Xcode Cloud check may provide final native confirmation.

## Approval policy

Approval is required before:

- Creating a branch
- Writing repository files
- Opening a pull request
- Updating App Store metadata or review notes

Do not expose submission, cancellation or publishing tools.

## UI fallback

Start with the bundled TrueForge UI. Add the custom Next.js evidence workspace only after the end-to-end agent flow works.

Sources:

- https://github.com/truefoundry/trueforge
- https://github.com/truefoundry/trueforge/blob/main/docs/create-agent/overview.mdx
- https://github.com/truefoundry/trueforge/blob/main/docs/sandbox.mdx
- https://github.com/truefoundry/trueforge/blob/main/docs/key-features/subagents.mdx
- https://github.com/truefoundry/trueforge/blob/main/docs/chat-ui.mdx
