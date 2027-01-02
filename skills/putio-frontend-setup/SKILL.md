---
name: putio-frontend-setup
description: "put.io frontend machine setup: check or converge tools, repo clones, brand fonts, MCP connections, and vault access on a workstation or a sandbox such as Capy. Use when setting up or auditing a machine for put.io frontend or Paper design work. App code, SDK-only machines, and secret provisioning belong elsewhere."
---

# put.io frontend setup

For a single repository, follow its contributor guide and pinned tool versions.
For machine setup, choose [check](#check) or [install](#install) and use the requested [profile](catalog).
See [profile checks](references/checks.md) for tool, clone, font and vault requirements.
Infer a profile only when the environment is certain. If in doubt, ask before running anything.

- `workstation` is a supervised macOS or Linux machine.
- `sandbox` is unattended and gets software only. GitHub auth and vault rows show `n/a`.

Humans provision access. Never request, install or print secrets on a sandbox.
Never run `op` or put secrets in plaintext files, arguments or logs.
Run commands from the skill root with the Node version required by [package.json](package.json).

## Check

Questions and audits, including Paper readiness, are read-only. Write only the requested report.
Never run `converge` to diagnose a gap or preview a fix. It installs software and clones repositories.

```bash
node scripts/setup.ts <workstation|sandbox> check
```

If Node is missing or unsuitable, report it and continue available read-only checks.
Finish with the [connection checks and report](#report). Apply no fixes.

## Install

Install on a workstation only on request.
On a sandbox, run `converge` before requested Paper work because Paper silently substitutes missing fonts.
Install the required Node first if missing and authorized.

```bash
node scripts/setup.ts <workstation|sandbox> converge
```

For a missing system package, use the package manager within the approved scope and rerun once.
Skip manual builds and unpacking. Report any remaining failure and fix.
Repeating `converge` should leave the setup unchanged. Finish with the [connection checks and report](#report).

Use the harness’s native worktree tool and default location. Ask before choosing another location.
Run `mise trust` before commands in each new clone or worktree with a mise config.

## Report

`missing` and `unprovisioned` cause a nonzero exit. Still check every `agent:` row.

1. Find the put.io connection in your tools or gateway. Stay on the put.io account.
2. On confirmed connections, run the row’s [read-only probe](catalog/mcps.json).
3. Mark only successful probes `ok`. Mark absent connections and failed probes `missing`, explain why and continue.
4. Return the table with a fix and owner for every row except `ok` and `n/a`.
   Leave `human:` tasks and `unprovisioned` access to the user.
