# App Store MCP Tool Contracts

| Tool | Class | Approval | ASC mapping |
|---|---|---:|---|
| `get_review_status` | Read | No | `asc review status ... --output json` |
| `get_submission_diagnostics` | Read | No | `asc review doctor ... --output json` |
| `get_review_details` | Read | No | review details commands |
| `get_app_metadata` | Read | No | metadata/localization read commands |
| `get_rejection_thread_optional` | Read/unstable | No | `asc web review show ...` |
| `plan_review_notes_update` | Plan | No | produce validated diff only |
| `plan_metadata_patch` | Plan | No | ASC dry-run only |
| `apply_review_notes_update` | Write | **Yes** | fixed `review details-update` invocation |
| `apply_metadata_patch` | Write | **Yes** | fixed metadata apply invocation |

All inputs must be validated. The service must not expose a raw command or arbitrary argument tool.
