# Delivery

Check [delivery limits](../SKILL.md#delivery) and the repo’s triggers, targets and gates.
Use [Delivery model](https://app.notion.com/p/3ded546ba2f58103ae8ce55b0f7a7f9d) for trusted refs, identities and artifact handoff, and [Release security](https://app.notion.com/p/3ded546ba2f581a39ec9e28f38e6d3fc) for rulesets, runners, costs and incidents.

## CI

- Keep build, verification, deployment and smoke commands in the repo.
- CI calls one local, secret-free `verify`. Preserve existing task lanes.
- Finish with `actions/links` and `actions/scan` from `putdotio/.github`, pinned to a release commit. Use only these for links and scans.
- Pass `verify` locally before editing deployment or publishing automation.

## Release

1. Verify the trusted ref, identity and artifact handoff. Stop if PR code could reach secrets or a privileged trigger.
2. In new pipelines, build without secrets. Sign and publish separately in a job running no repository code.
3. Check live Environment restrictions before dispatch.
4. Smoke-test the artifact or app after delivery changes. Report missing checks.

After `verify` passes, publish npm packages only through Wax as described under “Publishing npm packages” in [putdotio/.github](https://github.com/putdotio/.github).
For pnpm’s `minimumReleaseAge`, name trusted exceptions (`@putdotio/*` and official vendors like `@effect/tsgo`) in `minimumReleaseAgeExclude`.
Leave `vite-plus` to Renovate. Exclude manual version pins.

## Secrets

- Use separate targets for secret-dependent work. Follow [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228) for profiles and process injection.
- Stop and report tools that cannot read the process environment.
- Preserve native Xcode setups, signing repositories and non-secret device or runtime examples in `.env.example`.
- CI uses Environment secrets or OIDC. Never decrypt the vault or run `op` in CI.
- Public setup docs may show only input variables, commands and output paths. Keep vault names, payload paths, recipients and account IDs private.
- Exceptions: non-secret OIDC federation IDs in shared workflow or action defaults, and this plugin’s Notion links and `repos.json`.
