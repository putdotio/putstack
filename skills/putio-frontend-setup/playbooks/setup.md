# Check and report

Choose the [profile](../SKILL.md#profiles).
During an audit, write only the requested report.

## Steps

Run the command from the [skill root](../) with the Node version required by [package.json](../../../package.json).
If no suitable Node is installed, report the prerequisite and continue with the available read-only checks.

```bash
node scripts/setup.ts <workstation|sandbox> check
```

## Read the result

The script prints `item`, `status` and `fix`.
It exits nonzero while any row is `missing` or `unprovisioned`.
For `agent:` entries in the `fix` column, [run the read-only connection probes](#finish-the-audit) even after a nonzero exit.
Report all other suggested fixes without applying them.

| Status          | Next step                                     |
| --------------- | --------------------------------------------- |
| `ok`            | The check passed.                             |
| `n/a`           | The item is outside this profile.             |
| `missing`       | Report the fix and who can apply it.          |
| `unprovisioned` | A human must grant access.                    |
| `manual`        | Separate `agent:` probes from `human:` tasks. |

## Finish the audit

1. For each `agent:` row, look for the put.io connection in your tools or their gateway, such as Executor.
   If absent, mark it `missing` and continue to the next row.
2. On a confirmed connection, make the [read-only call](../catalog/mcps.json) named in the row.
3. Mark the row `ok` only after a successful probe.
   If the probe fails, mark the row `missing` and report the cause.
4. Return the final table and hand `human:` and `unprovisioned` rows to the user.

Finish when every row is `ok` or `n/a`, or each remaining row names its fix and owner.
