---
name: putio-frontend-setup
description: "put.io frontend machine setup: check or converge tools, repo clones, brand fonts, MCP connections, and vault access on a workstation or a sandbox such as Capy. Use when setting up or auditing a machine for put.io frontend or Paper design work. App code, SDK-only machines, and secret provisioning belong elsewhere."
---

# put.io frontend setup

Use a profile for a full macOS or Linux environment.
For a single repository, follow its contributor guide and pinned tool versions.

## Profiles

Use the profile the user names. Ask if they leave it unspecified.
Each [profile catalog](./catalog) lists tools, fonts, MCP connections and human steps.

| Profile       | Environment                                                            | Access                                                                        |
| ------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `workstation` | A person’s machine with supervised agents                              | Check GitHub membership, the age identity and vault access with `fnox check`. |
| `sandbox`     | An unattended machine, such as a Capy VM run from Slack or automations | Software only. GitHub auth and vault rows show `n/a`.                         |

Humans provision access.
Never request, install or print secrets on a `sandbox`.

## Verbs

- `check` is the read-only default. Report the results.
- `converge` installs missing tools, fonts and clones where the profile manages them.
- A second `converge` on the same setup should leave it unchanged.
- On `workstation`, run `converge` only on request.
- On `sandbox`, run `converge` before Paper work. Paper silently substitutes missing brand fonts.

## Steps

Run the command from this skill’s directory with Node 24 or later.
If Node is unavailable, use `mise x node@24 -- node scripts/setup.ts …`.

```bash
node scripts/setup.ts <workstation|sandbox> [check|converge]
```

### Read the result

The script prints `item`, `status` and `fix`.
It exits nonzero while any row is `missing` or `unprovisioned`.

| Status          | Next step                                                     |
| --------------- | ------------------------------------------------------------- |
| `ok`            | The check passed.                                             |
| `n/a`           | The item is outside this profile.                             |
| `missing`       | Report the fix. Use `converge` for software within its scope. |
| `unprovisioned` | A human must grant access.                                    |
| `manual`        | Follow the `agent:` or `human:` instruction.                  |

### Resolve outstanding rows

1. If `converge` still needs a system package such as `fontconfig`, install it through the package manager.
2. After installing that package, run `converge` once more.
   If it fails, report the row and its fix. Skip manual unpacking and builds.
3. For each `agent:` row, look for the put.io connection in your tools or their gateway, such as Executor.
4. On a confirmed connection, make the [read-only call](./catalog/mcps.json) named in the row.
5. Mark each `agent:` row `ok` or `missing`. If the connection is absent, stop the search there.
6. Return the final table and hand `human:` and `unprovisioned` rows to the user.

Finish when every row is `ok` or `n/a`, or each remaining row names its fix and owner.

## What it checks

### Tools and repositories

- Check `mise` first. The installer uses `mise use -g` for the profile’s tools.
- Check every entry in the frontend registry, `repos.json` from `putdotio/putstack` on `main`.
- Set `PUTIO_REPOS_JSON` to select a local registry file.

| Profile       | GitHub and clones                                                                                                                                                              |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `workstation` | Check that `gh` is signed in as an active `putdotio` member. That account also uploads PR media. Check canonical clone paths and private repo access.                          |
| `sandbox`     | Git and `gh` use the platform’s GitHub proxy. Keep GitHub tokens off the machine. The platform manages clones (Capy project config). Check private repos with `git ls-remote`. |

### Fonts

- Paper renders only Google Fonts and locally installed fonts.
- `converge` installs GT America Standard from thin to black, including italics, and the single Berkeley Mono variable TTF from `static.put.io`.
- `converge` checks each file’s pinned SHA-256 and OpenType header before installation.
- The destination is `~/Library/Fonts` on macOS or `~/.local/share/fonts/putio` on Linux.
- Check the exact family names `GT America` and `Berkeley Mono Variable`.
- Paper tokens name one family, and Chromium finds the variable file by that exact name.
- Files shared with the `putio-ios` and `putio-android` brand-font manifests use the same SHA-256.
- Keep licensed font binaries on the machine and out of every repository.

### Workstation vault

- Check for `oathtool` for provider-issued codes.
- Look for the age identity at `~/.config/fnox/age.txt` or `FNOX_AGE_KEY_FILE`.
- Verify that `fnox -P <profile> --no-defaults check --all --strict` resolves the [verification profiles](./scripts/setup.ts) without printing values.

## Clones and worktrees

- Put agent worktrees in the coding harness’s worktree folder outside canonical checkouts.
- In every new clone or worktree with a mise config, run `mise trust` before its commands.
