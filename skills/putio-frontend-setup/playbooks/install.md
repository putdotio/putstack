# Install approved software

Check the [profile and installation limits](../SKILL.md#installation-limits) before changing the machine.
For a readiness question, use [Check and report](setup.md) and stop.

1. Run the command from the [skill root](../) with the Node version required by [package.json](../../../package.json).
   If Node is unavailable and installation is authorized, use `mise x node@$(tr -d '[:space:]' < ../../.node-version) -- node scripts/setup.ts …`.

   ```bash
   node scripts/setup.ts <workstation|sandbox> converge
   ```

2. If `converge` still needs a system package such as `fontconfig`, install it through the package manager within the approved scope.
3. After installing that package, run `converge` once more.
   If it fails, report the row and its fix.
   Skip manual unpacking and builds.
4. [Read the result](setup.md#read-the-result) and finish the connection checks and report.
