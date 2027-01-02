# SDK releases

Check [release authority](../SKILL.md#release-authority) and repository policy.
Stop if PR code can reach credentials or the release artifact.
For promotion alone, take the published artifact and original inspection record straight to [Verify and promote](#verify-and-promote). Skip building and publishing.

## Publish

- Check live provider settings before making security claims.
- Follow [Delivery model](https://app.notion.com/p/3ded546ba2f58103ae8ce55b0f7a7f9d) for trusted refs and identities, [Release security](https://app.notion.com/p/3ded546ba2f581a39ec9e28f38e6d3fc) for runners, rulesets and incidents, and [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228) for CI credentials.
- Publish only from a trusted ref, using trusted publishing where available.
- Pin actions to full commit SHAs. Install from the frozen lockfile without restoring caches.

For npm, use the Wax publisher under “Publishing npm packages” in [putdotio/.github](https://github.com/putdotio/.github).
Verify the workflow performs these checks. Never publish again by hand.

1. Run full repository verification.
2. For npm, keep the source manifest at `0.0.0`. Wax chooses the version from tags and Conventional Commits, stamps it during packaging and creates the release tag. For other tag-based releases, build from the release tag.
3. Check the packaged manifest against the planned version, package metadata and public repository URL. If building from a tag, require its version to match the manifest before publishing.
4. Inspect the packed package or built artifact.
5. Only then load scoped credentials and publish.

## Verify and promote

Check package provenance.
Match the release tag to the published version.
Match the published package or GitHub Release asset against the inspection record.
Stop if its identity is missing or differs.
When asked to promote, use that exact published artifact.
Never rebuild it or promote an Actions artifact.
Record commit SHA, tag, package version, digest, workflow run and published identity.
