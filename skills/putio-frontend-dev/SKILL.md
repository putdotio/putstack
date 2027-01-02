---
name: putio-frontend-dev
description: "Guide changes to put.io apps (web, TV, mobile, browser extension) and shared frontend packages. Use when planning, fixing, building, reviewing or shipping playback, played state, UI, Paper designs, DESIGN.md, test harnesses, docs or delivery changes. Skip SDK work, machine setup, and CLI-only or browser-only inspection."
---

# put.io frontend development

Find owners and paths in [repos.json](repos.json) under `owns`. Include SDKs only on request.
Check `visibility` before linking across repos. Keep private content out of public repos.
The target’s `AGENTS.md`, docs and code take precedence.
Check review findings against the contract and observed behavior.

- Apps: [played state and `start_from`](references/played-state.md), [credentials and media](#credentials-and-media).
- Design: [Paper](references/design.md#loop) and [design contracts](references/design.md).
- Tests: [harness and captures](references/test-harness.md), [sign-in](playbooks/sign-in.md), [CLI](playbooks/cli-harness.md).
- Shipping: [delivery limits](#delivery), [CI, releases and secrets](playbooks/delivery.md), [top-level docs](references/docs.md).

Shared work covers `frontend-*` workflows, `actions/*` and Renovate presets in `putdotio/.github`, plus this plugin’s four skills.

## App changes and Notion

Confirm the put.io workspace and account before reading the [Frontend hub](https://app.notion.com/p/dd26f70efbfb4eb0ba4dce43e3e12d01), [Engineering defaults](https://app.notion.com/p/3fdd546ba2f58118ae24c5b5de65cb26) or other guides.
If access fails, stay on that account and pause only work that needs the page.
Request only necessary access. Edit only Frontend pages on request.

Use the engineering defaults for parsing external data, modeling states and handling errors.
Keep effects in adapters and leaf components. The server decides playability.

## Credentials and media

- Enter usernames, passwords and current OTPs only on official put.io websites. Keep TOTP seeds in the secret provider.
- CLI, mobile, TV, extension and harness clients receive only OAuth tokens or linking codes.
- Never run `op`, store plaintext secrets or put tokens in arguments or logs.
- Media URLs take the account download token by query parameter or `Authorization: Token`. Never use the API access token. See Notion’s File URL token contract.

## Analytics and captures

Before shipping new events or values, check permission to edit Notion’s Analytics event contract.
If requested and authorized, update it in this task and verify the saved entries.
Otherwise report the gap and ask before editing or shipping the affected change.
Keep contract links and quotes out of public repos.
Use [demo data](references/test-harness.md#demo-library) for public captures.

## Delivery

- Follow the target’s checks and PR template for affected consumers, hardware, live services and captures.
- Report verification gaps. Stop only runtimes you started.
- Update PRs by merging in the base. Merges and pushes to `main` deliver the change, including triggered deployments.
- Ask before manual deployment or publication, secret or provider changes and force-pushes.
- Ask before destructive, costly, irreversible or out-of-scope writes.
  Reversible fixtures needed on the test account are in scope.
- Fix broken post-merge CI in a follow-up PR. Offer an immediate revert if production or others are blocked.
