# Profile checks

Check `mise` first. The installer uses `mise use -g`.
Check all entries in `putdotio/putstack`’s `repos.json` on `main`, or set `PUTIO_REPOS_JSON` to a local copy.

- Workstation: `gh` needs active `putdotio` membership for private clones and PR media. Check canonical paths and private repo access.
- Sandbox: Git and `gh` use the platform proxy. Keep GitHub tokens off the machine. The platform manages clones. Check private access with `git ls-remote`.

## Fonts

Paper renders only Google Fonts and installed fonts.
Confirm `GT America` and `Berkeley Mono Variable` by exact family name. Paper tokens specify one family.
Keep licensed binaries on the machine and out of every repository.
Match shared font hashes in the catalog to the iOS and Android manifests.

## Workstation vault

- Check for `oathtool` for provider-issued codes.
- Look for the age identity at `~/.config/fnox/age.txt` or `FNOX_AGE_KEY_FILE`.
- Verify that `fnox -P <profile> --no-defaults check --all --strict` resolves the [verification profiles](../scripts/setup.ts) without printing values.
