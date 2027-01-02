# Test harness

Extend the repo’s existing commands and auth entry points.
See the [Test harness guide](https://app.notion.com/p/3fdd546ba2f581b5b682c1f78d73848b) for platform examples.

- Keep journeys and fixtures in the app repo. Separate platform actions from scenarios.
- Wait for observable state before advancing.
- Connect deterministic, typed commands with structured output to `verify`, `smoke` or `live-test`.
- Stop on missing hardware or configuration and name the required setup.
- If Sentry checks need diagnostics, enable them on the test profile and restore the prior setting afterward.
- Upload a fresh file to test without an MP4. `files.copy` shares the source conversion.
- Save captures, logs and dumps in an ignored directory. Keep device IPs, credentials, certificates, signing material, tokens, account IDs, personal paths and private content IDs out of Git.

## Device-code budget

For account tests, follow [test profile setup](../playbooks/sign-in.md) and the [shared network limit](../playbooks/sign-in.md#device-code-budget).

## Demo library

Seeded names appear in store screenshots. Invent plain file and folder names that need no attribution.
Use fictional first names for people.
Include film years (`Northbound (2019).mkv`), number episodes (`Low Tide – Episode 1.mkv`) and match subtitle names with `.en.srt`.
For truncation tests, try `Paper Satellites – The Complete Director's Commentary Edition.mkv`.
Reserve resolution, codec, release group (`PUTIO`) and `SxxEyy` for parser tests that need them.
Regenerate affected snapshots and visual baselines after renames.
