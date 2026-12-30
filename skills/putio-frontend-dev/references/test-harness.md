# Test harness

See the [Test harness guide](https://app.notion.com/p/3fdd546ba2f581b5b682c1f78d73848b) for layers, platform notes and examples.

## Commands and checks

- Extend the repository’s existing harness commands and auth entry points first.
- Expose deterministic, typed commands with structured output in the repository.
- Separate platform actions (`install`, `launch`, `screenshot`) from scenarios (`play-video`).
- Keep product journeys and fixtures in the app repository.
- Connect the harness to `verify`, `smoke` or `live-test`.
- Fail early on missing hardware or configuration and name the exact setup required.
- Wait for observable state.
- For Sentry verification, enable diagnostics on the test profile if needed and restore the prior setting afterward.

### Fixtures and artifacts

- Upload a fresh file for a test that needs a file without an MP4. A `files.copy` result shares the source’s conversion.
- Write screenshots, logs, state dumps and recordings to an ignored working directory.
- Keep device IPs, passwords, certificates, signing material, tokens, account identifiers, personal paths and private content IDs out of Git.

For account-backed tests, follow [test account access](../playbooks/sign-in.md) and the [device-code budget](../playbooks/sign-in.md#device-code-budget).

## Demo library

Seeded files, folders and people appear in screenshots and store listings.
Use plain, invented names that are safe to publish without attribution.

| Item       | Example or convention                                                  |
| ---------- | ---------------------------------------------------------------------- |
| Titles     | Low Tide, Northbound, Paper Satellites, Quiet Hours, The Glass Orchard |
| Films      | Include a year, as in `Northbound (2019).mkv`.                         |
| Episodes   | `Low Tide – Episode 1.mkv`                                             |
| Subtitles  | Use the video’s name plus `.en.srt`.                                   |
| Music      | `Static Bloom – Main Theme.flac`                                       |
| Long names | `Paper Satellites – The Complete Director's Commentary Edition.mkv`    |
| People     | Fictional first names                                                  |

- Keep resolution, codec, release group and `SxxEyy` inputs inside the parser test that needs them.
- Use `PUTIO` as the release group.
- After a rename, regenerate snapshots and visual baselines that still show the old names.
