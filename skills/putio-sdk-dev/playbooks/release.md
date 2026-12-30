# SDK release supply chain

Check [release authority](../SKILL.md#release-authority) and the target repository’s release policy first.
For promotion alone, start with the published artifact and its original inspection record.
Skip building and publishing and go to [Verify and promote](#verify-and-promote).

Follow the frontend release policy in put.io Notion under Frontend / Engineering / Releases and access.

| Decision                                                | Reference                                                                       |
| ------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Trusted refs and release identities                     | [Delivery model](https://app.notion.com/p/3ded546ba2f58103ae8ce55b0f7a7f9d)     |
| Rulesets, runners and the supply-chain incident runbook | [Release security](https://app.notion.com/p/3ded546ba2f581a39ec9e28f38e6d3fc)   |
| CI credentials                                          | [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228) |

## Before publishing

- Check live provider settings before making security claims.
- Publish only from a trusted ref.
- Stop if pull request code can reach credentials or the release artifact.
- Pin release actions to full commit SHAs.
- Install from the frozen lockfile with cache restoration disabled.
- Use the registry’s trusted publisher where available.
- For npm, call the shared [`frontend-release-npm.yml`](https://github.com/putdotio/.github#frontend-release-npmyml).

## Build and publish

For npm, verify that the shared workflow performs these steps.
Do not run a second publication by hand.

1. For versioned releases, build from the release tag.
2. Check that the manifest version, tag, package metadata and public repository URL agree.
3. Run the repository’s full verification.
4. Inspect the packed package or built artifact.
5. Load credentials only after inspection, then publish.

## Verify and promote

- Verify that the published package has provenance.
- Verify that the published package or GitHub Release asset matches what you inspected.
- Stop if the artifact identity is missing or differs from the inspection record.
- When promotion is requested, promote that exact published artifact without rebuilding it.
- Never promote an Actions artifact.
- Record the commit SHA, tag, package version, artifact digest, workflow run and published artifact identity.
