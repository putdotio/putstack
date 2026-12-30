# Profile checks

## Tools and repositories

- Check `mise` first. The installer uses `mise use -g` for the profile’s tools.
- Check every entry in the frontend registry, `repos.json` from `putdotio/putstack` on `main`.
- Set `PUTIO_REPOS_JSON` to select a local registry file.

| Profile       | GitHub and clones                                                                                                                                                              |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `workstation` | Check that `gh` is signed in as an active `putdotio` member. That account also uploads PR media. Check canonical clone paths and private repo access.                          |
| `sandbox`     | Git and `gh` use the platform’s GitHub proxy. Keep GitHub tokens off the machine. The platform manages clones (Capy project config). Check private repos with `git ls-remote`. |

## Fonts

- Paper renders only Google Fonts and locally installed fonts.
- `converge` installs GT America Standard from thin to black, including italics, and the single Berkeley Mono variable TTF from `static.put.io`.
- `converge` checks each file’s pinned SHA-256 and OpenType header before installation.
- The destination is `~/Library/Fonts` on macOS or `~/.local/share/fonts/putio` on Linux.
- Check the exact family names `GT America` and `Berkeley Mono Variable`.
- Paper tokens name one family, and Chromium finds the variable file by that exact name.
- Files shared with the `putio-ios` and `putio-android` brand-font manifests use the same SHA-256.
- Keep licensed font binaries on the machine and out of every repository.

## Workstation vault

- Check for `oathtool` for provider-issued codes.
- Look for the age identity at `~/.config/fnox/age.txt` or `FNOX_AGE_KEY_FILE`.
- Verify that `fnox -P <profile> --no-defaults check --all --strict` resolves the [verification profiles](../scripts/setup.ts) without printing values.
