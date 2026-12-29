# Top-level docs

Use [Frontend repo docs](https://app.notion.com/p/3fdd546ba2f581a69d8ff6c5fc6e1c79) for section order and templates.

## Choose the file

| File                   | What belongs here                                                                                                    |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `README.md`            | What the project does, how to install it and how to use it                                                           |
| `CONTRIBUTING.md`      | Setup, run commands, checks and a summary of the review checklist                                                    |
| PR and issue templates | The full checklist and media commands: `gh pr create --attach` or `gh pr comment --attach` (gh 2.99+)                |
| `LICENSE`              | The license for every repository                                                                                     |
| `SECURITY.md`          | Only a policy that differs from the [organization policy](https://github.com/putdotio/.github/blob/main/SECURITY.md) |
| `CLAUDE.md`            | When `AGENTS.md` exists, a regular file containing only `@AGENTS.md`                                                 |

Omit the root `CONTRIBUTING.md` in `putdotio/.github` because GitHub would use it across the organization.

## Explain checks and releases

- Link to the tests that enforce rules and the workflows that deliver changes.
- Document hazards the checks miss in `CONTRIBUTING.md` or `AGENTS.md`.
- Keep release procedures out of both files.
- Keep private store and signing procedures in the Notion [release guides](https://app.notion.com/p/3dfd546ba2f581c18810ebd08a42553d#444d546ba2f581e6a32afe703611b76b).
- Add `docs/releasing.md` only for other steps a person must perform.

## Keep docs current

- Limit existing architecture maps to module boundaries and data flow.
- Reserve additional docs for shipped packages, licenses and manual release steps.
- Skip separate overviews, behavior specs and testing or harness catalogs.
- Name docs in kebab case, such as `docs/migrating-v12.md`.
- Use repository-relative links and check every command, path, link and badge you write.
- Omit volatile metrics such as test or coverage counts.
- Mask user PII.
- Call third-party apps “ecosystem apps”.

## Verify required files

```bash
test -e README.md && test -e LICENSE
test "$(basename "$(git remote get-url origin 2>/dev/null)" .git)" = ".github" || test -e CONTRIBUTING.md
test ! -e AGENTS.md || { test -f CLAUDE.md && ! test -L CLAUDE.md && test "$(cat CLAUDE.md)" = "@AGENTS.md"; }
```
