---
name: putio-frontend-setup
description: "put.io frontend machine setup: check or converge tools, repo clones, brand fonts, MCP connections, and vault access on a workstation or a sandbox such as Capy. Use when setting up or auditing a machine for put.io frontend or Paper design work. App code, SDK-only machines, and secret provisioning belong elsewhere."
---

# put.io frontend setup

Questions about readiness, missing items or what could be installed are read-only audits.
Run `check` only, report the gaps and stop.
Never run `converge` to diagnose a gap or preview a fix: it installs software and clones repositories.

Use a profile for a full macOS or Linux environment.
For a single repository, follow its contributor guide and pinned tool versions.

## Choose the task

| Request                                          | Start here                                                                                   |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Audit a machine                                  | [Check and report](playbooks/setup.md)                                                       |
| Install missing tools, fonts or managed clones   | Check [installation limits](#installation-limits) before [installing](playbooks/install.md). |
| Explain a result                                 | [Status and next step](playbooks/setup.md#read-the-result)                                   |
| Look up a tool, clone, font or vault requirement | [Profile checks](references/checks.md)                                                       |

## Profiles

Use the profile the user names. Ask if they leave it unspecified.
Each [profile catalog](./catalog) lists tools, fonts, MCP connections and human steps.

| Profile       | Environment                                                            | Access                                                                        |
| ------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `workstation` | A person’s machine with supervised agents                              | Check GitHub membership, the age identity and vault access with `fnox check`. |
| `sandbox`     | An unattended machine, such as a Capy VM run from Slack or automations | Software only. GitHub auth and vault rows show `n/a`.                         |

Humans provision access.
Never request, install or print secrets on a `sandbox`.

## Installation limits

- On `workstation`, run `converge` only on request.
- On `sandbox`, run `converge` before requested Paper work because Paper silently substitutes missing brand fonts.
  An audit of Paper readiness alone stays read-only.
- A second `converge` on the same setup should leave it unchanged.

## Clones and worktrees

- Use the coding harness’s native worktree tool and default location.
  If unavailable, ask before choosing another location.
- In every new clone or worktree with a mise config, run `mise trust` before its commands.
