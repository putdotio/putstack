---
name: putio-frontend-dev
description: "Plan, fix, build, review or ship a change in a put.io app (web, TV, mobile, browser extension) or shared frontend package. Covers playback, played state, UI, Paper designs, DESIGN.md, test harnesses, docs and delivery. Not for SDKs, machine setup, or only using the putio CLI or a browser."
---

# put.io frontend development

Target repo `AGENTS.md`, docs, and code precedent win over this skill.

## Start

1. Check the target repository's guidance and PR template for the affected surface, checks and delivery target. Request access only for steps that need it.
2. Open the matching reference or Notion page when needed:
   - UI / Paper / `DESIGN.md`: [design](./references/design.md)
   - CI / verify / release / secrets: [delivery](./references/delivery.md)
   - Top-level & agent docs: [docs](./references/docs.md)
   - App / browser / TV / device proof: [test harness](./references/test-harness.md)
   - `start_from` / played state: [played state](./references/played-state.md)
   - `putio` CLI harness: [CLI harness](./references/cli-harness.md)
   - Notion MCP: confirm the put.io workspace and account before reading. If unavailable or denied, never switch accounts: continue from the repo and these rules, and stop only at a step that needs the page. Edit only Frontend pages when asked. [Frontend hub](https://app.notion.com/p/dd26f70efbfb4eb0ba4dce43e3e12d01), [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228), [Engineering defaults](https://app.notion.com/p/3fdd546ba2f58118ae24c5b5de65cb26)

## Repositories

[repos.json](./repos.json) maps repos, paths, owning teams, and visibility.

- For cross-repo tasks, use `owns` to find the affected frontend repos. Include SDKs only when asked.
- Shared-repo frontend scope: `putdotio/.github` (`frontend-*` workflows, shared `actions/*`, Renovate presets) and this plugin (`putio-frontend-dev`, `putio-frontend-setup`, `putio-frontend-triage`, `putio-sdk-dev`).
- Check `visibility` before cross-referencing: private content stays in private repos.

## Rules

- **Boundaries & design:** Parse external input at boundaries without unsafe casts; model bug-sensitive flows as exhaustive states; surface typed, localized expected errors while containing unexpected failures; keep effects in adapters and leaf components.
- **Credentials:** Only official put.io websites take username, password, or current OTP; TOTP seeds stay in the secret provider. CLI, mobile, TV, extension, and harness clients use OAuth or device-link (codes/tokens only).
- **Media URLs:** Authorize with the account download token (query param or `Authorization: Token`), never the API access token (File URL token contract in Notion).
- **Analytics:** Record new events and values in Notion’s Analytics event contract before shipping, in the same task. Keep its links and quotes out of public repos.
- **Ownership & review:** Keep backend-owned decisions such as playability on the server. Check review findings against the contract and observed behavior.
- **Delivery:** Merging/pushing to `main` is delivery (including triggered deploys). If a merge breaks CI, fix it in a follow-up PR; offer a revert immediately when production or other people are blocked. Update a PR branch by merging the base in. Ask first for manual deploy/publish, secret/provider changes, writes outside the forge, or force-pushes.
- **Fixtures:** Use [public-safe demo data](./references/test-harness.md#demo-library) for captures intended for publication.

## Verification

Run the repository's required checks for the change and affected consumers.
Choose additional checks for the behavior at risk. The app's own guides and
PR template define when hardware, live services or captures are required.
Report what you tested and any remaining gaps. Stop only runtimes you started.
