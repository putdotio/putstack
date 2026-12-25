---
name: putio-frontend-dev
description: "Plan, fix, build, review or ship a change in a put.io app (web, TV, mobile, browser extension) or shared frontend package. Covers playback, played state, UI, Paper designs, DESIGN.md, test harnesses, docs and delivery. Not for SDKs, machine setup, or only using the putio CLI or a browser."
---

# put.io frontend development

Target repo `AGENTS.md`, docs, and code precedent win over this skill.

## Start

1. Read the nearest `AGENTS.md`, `README.md` and contributor guide. Identify the stack, local checks, proof and delivery target. Request access only for steps that need it.
2. Open the matching reference or Notion page when needed:
   - UI / Paper / `DESIGN.md`: [design](./references/design.md)
   - CI / verify / release / secrets: [delivery](./references/delivery.md)
   - Top-level & agent docs: [docs](./references/docs.md)
   - App / browser / TV / device proof: [test harness](./references/test-harness.md)
   - `start_from` / played state: [played state](./references/played-state.md)
   - `putio` CLI harness: [CLI harness](./references/cli-harness.md)
   - Notion MCP: confirm the put.io workspace and account before reading. If unavailable or denied, never switch accounts: continue from the repo and these rules, and stop only at a step that needs the page. Edit only Frontend pages when asked. [Frontend hub](https://app.notion.com/p/dd26f70efbfb4eb0ba4dce43e3e12d01), [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228), [Engineering defaults](https://app.notion.com/p/3fdd546ba2f58118ae24c5b5de65cb26)
3. A plan written without the checkout starts with the files to read (guide, README, scripts, workflows, nearby code) and ends with the repo's `verify`.

## Repositories

[repos.json](./repos.json) maps repos, paths, owning teams, and visibility.

- Cross-repo tasks iterate `owns` containing `frontend` (include SDKs only when asked) and run each repo's `verify`.
- Shared-repo frontend scope: `putdotio/.github` (`frontend-*` workflows, shared `actions/*`, Renovate presets) and this plugin (`putio-frontend-dev`, `putio-frontend-setup`, `putio-frontend-triage`, `putio-sdk-dev`).
- Check `visibility` before cross-referencing: private content stays in private repos.

## Rules

- **Boundaries & design:** Parse external input at boundaries without unsafe casts; model bug-sensitive flows as exhaustive states; surface typed, localized expected errors while containing unexpected failures; keep effects in adapters and leaf components.
- **Credentials:** Only official put.io websites take username, password, or current OTP; TOTP seeds stay in the secret provider. CLI, mobile, TV, extension, and harness clients use OAuth or device-link (codes/tokens only).
- **Media URLs:** Authorize with the account download token (query param or `Authorization: Token`), never the API access token (File URL token contract in Notion).
- **Analytics:** Record new events and values in Notion’s Analytics event contract before shipping, in the same task. Keep its links and quotes out of public repos.
- **Ownership & review:** Never move backend-owned logic (such as playability) into a client. Treat a review finding as a defect only when it breaks the spec; quote the contract line before changing code.
- **Delivery:** Merging/pushing to `main` is delivery (including triggered deploys). If a merge breaks CI, fix it in a follow-up PR; offer a revert immediately when production or other people are blocked. Update a PR branch by merging the base in. Ask first for manual deploy/publish, secret/provider changes, writes outside the forge, or force-pushes.
- **PR bodies:** Outcome, real risks, unverified gaps, and one visual aid (screenshot, recording, Mermaid, table, or code sample). Omit test counts, command logs, and review history.
- **Fixtures:** Name seeded content from the [demo library](./references/test-harness.md#demo-library), so any capture can ship in a store listing.
- **Conventions:** Record non-obvious ones in the nearest `AGENTS.md`.

## Proof

- Run the owner's checks for changed behavior and dependents (full gate when required, shared inputs changed, or coverage uncertain). Report package, consumer, browser, and device proof separately.
- On Vitest `>=5.1` repos, iterate with `vp test run --since-last-run` (or `vitest run --since-last-run`) and finish with the full suite; `--since-last-run` tracks imported modules only, not `fs` reads, templates, or spawned binaries.
- Prove user-visible changes on the real browser, app, simulator, emulator, or device (first load, loading, error, empty, small screens, focus, races) and inspect the rendered result yourself.
- Mocked runs and fixture screenshots are regression tests — never proof and never PR visuals. One exception: a seeded API proves the sign-in and signed-out screens. Real sign-in needs a live journey.
- On a device app, prove a change to media events (duration, seek, ended), start position, focus, remote keys, Cast or UI on the real device before merging. Use the live API and a negative control. Without a device, name the gap and leave the merge to the owner.
- Any other state or rules change can use a simulator, emulator or browser. It needs a test that fails on the base, plus a live-API run with a negative control.
- When a UI change has a board, compare matching crops of the board and the capture before merging.
- Reuse passing proof while source, inputs, and environment are unchanged. Name blocked proof and why; stop runtimes you started.
