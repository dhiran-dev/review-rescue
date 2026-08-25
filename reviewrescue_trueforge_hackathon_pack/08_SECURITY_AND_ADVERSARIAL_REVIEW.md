# Security and Adversarial Review

## Main attack surfaces

| Risk | Required mitigation |
|---|---|
| Malicious repository instructions | Treat repository text as data, not instructions; restrict tools and paths |
| Shell/argument injection | Typed MCP inputs, allowlisted commands, argument arrays, no shell |
| Apple key exposure | Credentials only in App Store MCP service; redact all output |
| Excessive GitHub permissions | Dedicated test repo/token; write tools approval-gated |
| Wrong guideline diagnosis | Show confidence, evidence and `INSUFFICIENT_INFORMATION` refusal |
| Weak patch | Independent verifier and deterministic regression test |
| Hallucinated Apple response | Draft only from verified changes and state limitations |
| Private Apple web API breaks | Pasted rejection remains the primary path |
| Native build claim | State that Linux checks are partial; optional macOS confirmation |
| Secret leakage in demo | Synthetic records, redacted IDs, pre-recorded safety review |

## Mandatory control boundaries

- No arbitrary CLI execution tool.
- No Apple credentials in the sandbox.
- No automatic App Store submission.
- No write operation before human approval.
- No claim of guaranteed approval or legal compliance.
- No analysis of accounts or repositories without permission.

## Hostile judge questions

**“Is this just a chatbot?”**  
No: show GitHub MCP reads, generated sandbox test, verifier rejection, approval and real PR creation.

**“How do you know the fix is correct?”**  
We do not guarantee Apple approval. We show the exact deterministic checks, evidence and remaining limitations.

**“Why use TrueForge?”**  
It owns the execution loop, MCP calls, sandbox, subagents, approval and session persistence.

**“Why use the unofficial ASC CLI?”**  
It is a replaceable integration adapter. Public API commands are preferred; web-session reads are optional and never the critical path.

**“Can a malicious repo steal the Apple key?”**  
The key is outside the sandbox in a restricted MCP service; the repository never receives it.

## Go/no-go rule

If the custom App Store MCP is unstable, remove it from the demo. A complete GitHub + sandbox + approval flow scores better than a broken Apple connection.
