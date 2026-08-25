# Source Register

**Checked:** 25 August 2026. Official organizer pages override all planning documents.

## Binding hackathon sources

| Source | Used for |
|---|---|
| https://www.wemakedevs.org/hackathons/trueforge/rules | Dates, eligibility, build window, deliverables, Qodo requirement and disqualification |
| https://www.wemakedevs.org/hackathons/trueforge | Prizes, judging, TrueForge expectations, Qodo workflow and UI track |
| https://www.wemakedevs.org/blogs/agent-harness-hackathon-kick-off | Supporting kickoff guidance |

## TrueForge sources

| Source | Used for |
|---|---|
| https://github.com/truefoundry/trueforge | Product overview and supported interfaces |
| https://github.com/truefoundry/trueforge/blob/main/docs/create-agent/overview.mdx | Agent spec, approvals, sandbox, subagents and Generative UI |
| https://github.com/truefoundry/trueforge/blob/main/docs/mcp-servers.mdx | MCP auth and connector model |
| https://github.com/truefoundry/trueforge/blob/main/docs/sandbox.mdx | Sandbox isolation and credential boundary |
| https://github.com/truefoundry/trueforge/blob/main/docs/key-features/subagents.mdx | Subagent behavior |
| https://github.com/truefoundry/trueforge/blob/main/docs/chat-ui.mdx | Bundled and embeddable UI |
| https://github.com/truefoundry/trueforge/blob/main/docs/skills.mdx | Git-backed `SKILL.md` model |

## Qodo sources

| Source | Used for |
|---|---|
| https://docs.qodo.ai/qodo-documentation/code-review/get-started/configuration-overview/configuration-file | Repository `.pr_agent.toml` configuration |
| https://docs.qodo.ai/v1/tools/tools-list/describe | `/describe` behavior |
| https://github.com/The-PR-Agent/pr-agent/blob/main/pr_agent/settings/configuration.toml | Current configuration keys and automatic PR commands |

## Apple and Expo sources

| Source | Used for |
|---|---|
| https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/reply-to-app-review-messages | Rejection messages, replies and attachments |
| https://developer.apple.com/app-store/review/ | Common rejection issues and App Review workflow |
| https://developer.apple.com/app-store/review/guidelines/ | Current guidelines |
| https://docs.expo.dev/guides/permissions/ | iOS permission configuration and rejection risk |
| https://docs.expo.dev/guides/apple-privacy/ | Privacy manifests |
| https://docs.expo.dev/versions/latest/config/app/ | `ios.infoPlist` and `ios.privacyManifests` |

## ASC CLI sources — community, not Apple official

| Source | Used for |
|---|---|
| https://github.com/rorkai/App-Store-Connect-CLI | CLI capabilities, JSON output and authentication |
| https://github.com/rorkai/App-Store-Connect-CLI/blob/main/commands/review.mdx | Review status, doctor, details and submissions |
| https://github.com/rorkai/App-Store-Connect-CLI/blob/main/commands/web.mdx | Optional web-session review and privacy workflows |
| https://github.com/rorkai/App-Store-Connect-CLI/blob/main/LICENSE | MIT license |
| https://github.com/rorkai/app-store-connect-cli-skills | Reusable agent procedures |

## Confidence labels

- **Verified rule:** stated on current organizer rules page.
- **Verified capability:** documented by the relevant official project.
- **Implementation recommendation:** our architecture decision, not a hackathon requirement.
- **Optional/unstable:** community integration or private web-session endpoint; never critical path.
