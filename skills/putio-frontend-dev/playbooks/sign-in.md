# Test account access

1. Use the repo’s test profile (`<test-profile>` in public examples). Exclude personal accounts, developer cookies and ambient CLI auth.
2. If missing, import a pre-authorized token via verification profiles in [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228). Stop if approved credentials are missing or invalid.
3. Before driving sign-in, look for a debug launch variable such as `PUTIO_E2E_*`.
   Pass the test profile’s OAuth token through the environment (`SIMCTL_CHILD_<NAME>` for `simctl launch`).
4. Recheck the profile before every write. Follow [CLI harness](cli-harness.md) for `putio`.

## Credentials

- Use OAuth or web app device linking for CLI, TV and harness tokens. Standard OAuth refresh is allowed.
- Harnesses must never exchange credentials, generate TOTP or call credential-login APIs.
- Only browser automation on the official login page may use the current one-time code from the secret provider, and only for that process.
- Keep credentials and tokens out of logs, dumps, transcripts, artifacts, arguments and uploads.
- Use only non-account fixtures in harness payloads and dedicated machine identities for unattended runs.

## Device-code budget

All lanes, harnesses and devices on a network share a small per-IP budget.
Requests during a limit still count and extend the ban.

- Test signed-out and sign-in screens with a seeded API. Only dedicated live sign-in tests may request real codes or prove sign-in works.
- Start other live checks signed in. Reuse the installation or cache the app token per host outside the repository.
- Encrypt cached tokens with the `age` identity that unlocks fnox. Never store them in plaintext.
- Check `age` and the identity before requesting a code.
- Serialize requests across lanes. Never request one per run or device.
- Never sign out reused sessions. That revokes access for every run.
- On 429, stop and report `X-RateLimit-Reset`. Never retry or poll.
- `captcha-needed` requires a person on the same network.
