# Test account access

## Select the account

1. Use the repository’s configured test profile. Public examples use `<test-profile>`.
2. Exclude developer cookies, personal accounts and ambient CLI auth.
3. If the profile is missing, follow the verification profiles link in [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228) to import a pre-authorized test token.
4. Recheck the selected profile before any write.
5. Stop if approved credentials are missing or invalid.

## Start signed in

- Before driving a sign-in page, check for a debug switch that accepts an access token, such as a `PUTIO_E2E_*` launch variable.
- Pass the test profile’s OAuth token in the process environment (`SIMCTL_CHILD_<NAME>` for `simctl launch`).
- Use OAuth or a device link on the web app for CLI, TV and harness tokens.
- Standard OAuth refresh is allowed.
- Harnesses must never exchange credentials, generate TOTP or call a credential-login API.
- Browser automation on the official login page may use the current one-time code from the secret provider for that process only.
- For `putio` CLI operations, follow the [CLI harness](cli-harness.md) contract.

## Protect test data

- Keep credentials and tokens out of logs, state dumps, transcripts, artifacts, command arguments and uploads.
- Limit harness payloads to non-account fixtures.
- Use dedicated machine identities for unattended runs.

## Device-code budget

Every lane, harness and device on a network shares a small per-IP request budget.
Requests during a limit still count and extend the ban.

- Use a seeded API to check sign-in and signed-out screens.
- Only a dedicated live sign-in journey may request a real code or establish that real sign-in works.
- Start other live checks signed in. Reuse the installation or cache the app token per host outside the repository.
- Encrypt cached tokens with the `age` identity that unlocks fnox. Never store them in plaintext.
- Check that `age` and the identity work before requesting a code.
- Never request a fresh code for each run or device.
- Preserve reused sessions during teardown. Signing out revokes the session for every run.
- Serialize code requests across parallel lanes.
- On a 429, stop and report `X-RateLimit-Reset`. Never retry or poll.
- A `captcha-needed` ban requires a person on the same network.
