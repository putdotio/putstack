# Top-level docs

Section order and templates for README, CONTRIBUTING, and PR and issue
templates live in Notion:
[Frontend repo docs](https://app.notion.com/p/3fdd546ba2f581a69d8ff6c5fc6e1c79).

- `README.md` is for users (what, install, use); `CONTRIBUTING.md` is for
  contributors (setup, run, checks), except `putdotio/.github` (a root
  `CONTRIBUTING.md` there becomes the org-wide fallback). Every repo has a
  `LICENSE`.
- Security reporting follows the
  [org-wide policy](https://github.com/putdotio/.github/blob/main/SECURITY.md);
  a repo adds `SECURITY.md` only when its policy differs.
- Link to tests for the rules they enforce and workflows for delivery. Keep
  private store and signing procedures in the Notion
  [release guides](https://app.notion.com/p/3dfd546ba2f581c18810ebd08a42553d#444d546ba2f581e6a32afe703611b76b).
  Put other manual release steps in `docs/releasing.md`, and only when a
  release needs a person.
  Keep release steps out of `CONTRIBUTING.md` and `AGENTS.md`; put unchecked
  hazards for changing code there.
- Keep existing architecture maps to module boundaries and data flow. Skip
  separate overviews, behavior specs and testing or harness catalogs. Other
  docs cover shipped packages, licenses, and manual release steps
  (`docs/releasing.md`).
- Docs use kebab-case names, such as `docs/migrating-v12.md`.
- PR and issue templates hold the review checklist; `CONTRIBUTING.md`
  summarizes it. Templates name the media route: `gh pr create --attach` or
  `gh pr comment --attach` (gh 2.99+).
- With `AGENTS.md`, `CLAUDE.md` is a regular file containing only `@AGENTS.md`.
- Use repo-relative links, and check every command, path, link, and badge you
  write. Leave out volatile metrics such as test or coverage counts.
- Mask user PII, and call third-party apps "ecosystem apps".

Verify required files (`putdotio/.github` omits `CONTRIBUTING.md`):

```bash
test -e README.md && test -e LICENSE
test "$(basename "$(git remote get-url origin 2>/dev/null)" .git)" = ".github" || test -e CONTRIBUTING.md
test ! -e AGENTS.md || { test -f CLAUDE.md && ! test -L CLAUDE.md && test "$(cat CLAUDE.md)" = "@AGENTS.md"; }
```
