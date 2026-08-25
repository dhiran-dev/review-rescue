# ReviewRescue Product Scope

## Pitch

> Apple rejected your Expo app. ReviewRescue reproduces the likely issue, creates a tested patch, asks for approval, opens a pull request and drafts an evidence-backed response.

## Supported hackathon case

Use one polished privacy/configuration scenario:

- The fixture uses a sensitive Expo capability.
- The purpose string is missing or inadequate.
- A required privacy declaration is missing.
- The first candidate fix is intentionally incomplete.
- The verifier rejects it, the agent revises it, and checks pass.

The Apple rejection must be an owned historical rejection or clearly labelled synthetic fixture.

## User flow

1. Paste rejection text and select a GitHub repository.
2. Policy subagent identifies the likely guideline and evidence needed.
3. Repository subagent inspects Expo configuration and related code.
4. Verifier defines deterministic pass/fail conditions.
5. Sandbox creates a failing regression check.
6. Agent creates a candidate patch.
7. Independent verification accepts or rejects it.
8. UI shows evidence, changed files, checks and limitations.
9. TrueForge pauses before branch/PR or Apple metadata writes.
10. After approval, GitHub MCP opens the PR and the agent drafts the reply.

## Required classifications

```text
CODE_FIXABLE
METADATA_FIXABLE
CODE_AND_METADATA_FIXABLE
EVIDENCE_REQUIRED
PRODUCT_DECISION_REQUIRED
LEGAL_OR_POLICY_REVIEW
INSUFFICIENT_INFORMATION
```

The agent must refuse automatic remediation when evidence is insufficient.

## Non-goals

- Payments
- Android
- ASO or keyword research
- Customer review responses
- Review monitoring
- Automatic App Store submission
- Legal or medical compliance decisions
- Guaranteeing Apple approval
- Supporting every rejection guideline

## Safe product claim

Use **“evidence-backed remediation”**, never “guaranteed approval” or “reviewer-safe.”

Supporting sources:

- https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/reply-to-app-review-messages
- https://developer.apple.com/app-store/review/
- https://docs.expo.dev/guides/permissions/
- https://docs.expo.dev/guides/apple-privacy/
