# Run setup

Choose the [profile](../SKILL.md#profiles) and check [installation limits](../SKILL.md#installation-limits) before running the script.

## Steps

Run the command from the [skill root](../) with Node 24 or later.
If Node is unavailable, use `mise x node@24 -- node scripts/setup.ts …`.

```bash
node scripts/setup.ts <workstation|sandbox> [check|converge]
```

## Read the result

The script prints `item`, `status` and `fix`.
It exits nonzero while any row is `missing` or `unprovisioned`.

| Status          | Next step                                                     |
| --------------- | ------------------------------------------------------------- |
| `ok`            | The check passed.                                             |
| `n/a`           | The item is outside this profile.                             |
| `missing`       | Report the fix. Use `converge` for software within its scope. |
| `unprovisioned` | A human must grant access.                                    |
| `manual`        | Follow the `agent:` or `human:` instruction.                  |

## Resolve outstanding rows

1. If `converge` still needs a system package such as `fontconfig`, install it through the package manager.
2. After installing that package, run `converge` once more.
   If it fails, report the row and its fix. Skip manual unpacking and builds.
3. For each `agent:` row, look for the put.io connection in your tools or their gateway, such as Executor.
4. On a confirmed connection, make the [read-only call](../catalog/mcps.json) named in the row.
5. Mark each `agent:` row `ok` or `missing`. If the connection is absent, stop the search there.
6. Return the final table and hand `human:` and `unprovisioned` rows to the user.

Finish when every row is `ok` or `n/a`, or each remaining row names its fix and owner.
