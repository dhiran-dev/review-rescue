# ASC CLI and App Store MCP Integration

## Decision

Use the existing **App Store Connect CLI (`asc`) as a pinned dependency behind a small custom MCP server**. Do not fork the entire CLI and do not let the model execute arbitrary commands.

The project is MIT licensed. Retain required attribution if code is copied or modified.

## Useful CLI capabilities

- Authentication and app lookup
- `review status` and `review doctor`
- Review details and notes
- Submission history
- Metadata read/plan/apply workflows
- JSON output suitable for automation
- Optional `asc web review show` for Resolution Center messages and attachments

## Critical boundary

`asc web` uses Apple web-session endpoints that are not a stable public API. It can expire or break. Therefore:

- Main demo input: pasted rejection text.
- Optional enhancement: read an owned rejection through `asc web review show`.
- Never make web-session access the critical path.

## MCP tool surface

### Read-only

```text
get_review_status
get_submission_diagnostics
get_review_details
get_app_metadata
get_rejection_thread_optional
```

### Plan-only

```text
plan_review_notes_update
plan_metadata_patch
```

### Approval-gated writes

```text
apply_review_notes_update
apply_metadata_patch
```

### Deliberately excluded

```text
submit_for_review
cancel_submission
publish_privacy_declaration
upload_build
publish_app
```

## Safe wrapper implementation

- TypeScript MCP server with Zod input validation.
- Spawn `asc` with an argument array; never `shell: true`.
- Fixed command allowlist; no raw command tool.
- Force JSON output and parse strictly.
- Add timeout, output-size limit and redaction.
- Pin an exact `asc` release and verify its checksum in the container build.
- Disable telemetry in CI/demo if desired with `ASC_TELEMETRY_DISABLED=1`.

## Credentials

Keep Apple credentials only in the MCP service environment or secret store. Never place the `.p8` key in the repository, TrueForge sandbox, prompt, tool result or demo video. Use a dedicated least-privileged key and an app/account you own.

## Why not run `asc` inside the sandbox?

The sandbox processes an untrusted repository and generated code. Apple credentials belong in a separate controlled service. TrueForge can call the typed MCP without exposing credentials to the sandbox.

Sources:

- https://github.com/rorkai/App-Store-Connect-CLI
- https://github.com/rorkai/App-Store-Connect-CLI/blob/main/commands/review.mdx
- https://github.com/rorkai/App-Store-Connect-CLI/blob/main/commands/web.mdx
- https://github.com/rorkai/App-Store-Connect-CLI/blob/main/LICENSE
