# Delivery

Check [delivery authority](../SKILL.md#delivery) before making changes.
Read the repository’s workflows and release configuration for its targets, triggers and gates.
Use the put.io Notion guides for shared policy:

| Guide                                                                           | When to consult it                                          |
| ------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [Delivery model](https://app.notion.com/p/3ded546ba2f58103ae8ce55b0f7a7f9d)     | Targets, trusted refs, release identities and workflow YAML |
| [Release security](https://app.notion.com/p/3ded546ba2f581a39ec9e28f38e6d3fc)   | Rulesets, runners, CI cost and incident response            |
| [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228) | Vault layout, repository setup and test accounts            |

## Verify

- Keep build, verification, deployment and smoke checks in repository commands.
- Have CI call one repository-local `verify` from a thin workflow.
- Preserve the lanes of an existing task graph.
- End CI verification with the shared `actions/links` and `actions/scan` from [putdotio/.github](https://github.com/putdotio/.github), pinned to a release commit.
- Use those actions exclusively for link checks and scans.
- Get `verify` passing locally before editing publication or deployment automation.

## Release

### npm and pnpm

- After `verify` passes, release npm packages exclusively through the shared [`frontend-release-npm.yml`](https://github.com/putdotio/.github#frontend-release-npmyml).
- For pnpm’s `minimumReleaseAge`, list trusted publisher exceptions by name in `minimumReleaseAgeExclude`.
- This covers `@putdotio/*` and official vendor packages such as `@effect/tsgo`.
- Leave `vite-plus` entries to Renovate and keep manual version pins out of the list.

### Trust and artifact handoff

1. Check the trusted ref, release identity and artifact handoff against the Delivery model.
2. Stop if PR code could reach secrets or a privileged trigger.
3. In new pipelines, build without secrets.
   Sign and publish in a separate job that runs no repository code.
4. Check the repository’s live Environment restrictions before dispatch.
5. After a delivery change, run the artifact or app smoke check.
   Record a missing check as a repository gap.

## Secrets

- Keep default `verify` free of secrets.
- Give secret-dependent flows their own targets, such as `live-test`, `deploy` or `release`.
- Follow Secrets management for profile selection and process injection.
- Agents must never run `op` or write credentials to a plaintext file.
- If a tool cannot read the process environment, stop and report the gap.
- Preserve the existing setup for native Xcode builds, repositories holding signing material and `.env.example` files with plain device or runtime values.
- In CI, use Environment secrets or OIDC. Never decrypt the vault or call `op` from CI.

### Public documentation

- Limit public setup instructions to the input variable, commands and output path.
- Keep vault names, payload paths, recipients and account identifiers private.
- Non-secret OIDC federation IDs used as shared workflow or action defaults are exempt, as in `actions/beta-notes` in `putdotio/.github`.
- This plugin also retains its Notion hub links and `repos.json` inventory.
