---
name: putio-frontend-dev
description: "Plan, fix, build, review or ship a change in a put.io app (web, TV, mobile, browser extension) or shared frontend package. Covers playback, played state, UI, Paper designs, DESIGN.md, test harnesses, docs and delivery. Not for SDKs, machine setup, or only using the putio CLI or a browser."
---

# put.io frontend development

The target repository’s `AGENTS.md`, documentation and established code take precedence.
Check its guidance and PR template for the affected surface, required checks and delivery target.
Request access only for steps that need it.

## Start

| Task                                    | Reference                                    |
| --------------------------------------- | -------------------------------------------- |
| UI, Paper or `DESIGN.md`                | [Design](./references/design.md)             |
| CI, verification, releases or secrets   | [Delivery](./references/delivery.md)         |
| Top-level docs or agent guides          | [Documentation](./references/docs.md)        |
| App, browser, TV or device verification | [Test harness](./references/test-harness.md) |
| `start_from` or played state            | [Played state](./references/played-state.md) |
| Harness using the `putio` CLI           | [CLI harness](./references/cli-harness.md)   |

## Repositories

- Use `owns` in [repos.json](./repos.json) to find the affected frontend repositories and their paths.
- Include SDKs only on request.
- Check `visibility` before linking across repositories.
- Keep private content in private repositories.

Frontend work in shared repositories covers:

- `putdotio/.github`: `frontend-*` workflows, shared `actions/*` and Renovate presets.
- This plugin: `putio-frontend-dev`, `putio-frontend-setup`, `putio-frontend-triage` and `putio-sdk-dev`.

## Notion access

- Confirm the put.io workspace and account before reading through Notion MCP.
- If access fails, stay on that account and continue with repository evidence and this guide.
- Pause only the step that needs the missing page.
- Edit only Frontend pages, and only on request.

Start with the [Frontend hub](https://app.notion.com/p/dd26f70efbfb4eb0ba4dce43e3e12d01), [Engineering defaults](https://app.notion.com/p/3fdd546ba2f58118ae24c5b5de65cb26) or [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228).

## Implementation and review

- Parse external input at each boundary and avoid unsafe casts.
- Model failure-prone flows as exhaustive states.
- Give expected errors a type and a localized message.
- Contain unexpected failures.
- Keep effects in adapters and leaf components.
- Leave backend decisions such as playability on the server.
- Check review findings against the contract and observed behavior.

### Credentials and media

- Enter a username, password or current OTP only on official put.io websites.
- Keep TOTP seeds in the secret provider.
- CLI, mobile, TV, extension and harness clients use OAuth or device linking and receive only codes or tokens.
- Authorize media URLs with the account download token in a query parameter or `Authorization: Token`.
- Never use the API access token for media URLs. See the File URL token contract in Notion.

### Analytics and captures

- Record new events and values in Notion’s Analytics event contract during this task, before shipping.
- Keep links and quotes from that contract out of public repositories.
- Use [public-safe demo data](./references/test-harness.md#demo-library) in captures intended for publication.

## Verification

1. Run the repository’s required checks for the change and affected consumers.
2. Choose additional checks for the behavior at risk.
3. Follow the app’s guides and PR template for hardware, live services and captures.
4. Report what you tested and any gaps.
5. Stop only runtimes you started.

## Delivery

- Update a PR branch by merging the base into it.
- Treat merges and pushes to `main` as delivery, including any triggered deployments.
- Ask first for manual deployment or publication, secret or provider changes, writes outside the forge and force-pushes.
- If a merge breaks CI, fix it in a follow-up PR.
- Offer a revert immediately if production or other people are blocked.
