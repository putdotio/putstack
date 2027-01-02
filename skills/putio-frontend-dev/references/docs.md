# Top-level docs

Use [Frontend repo docs](https://app.notion.com/p/3fdd546ba2f581a69d8ff6c5fc6e1c79) for templates and section order.

- Require `README.md` and `LICENSE` everywhere.
- Require `CONTRIBUTING.md` with a review summary except at `putdotio/.github` root. GitHub would apply it organization-wide.
- Put the full checklist and `gh pr create --attach` or `gh pr comment --attach` in PR and issue templates.
- Add `SECURITY.md` only for differences from [organization policy](https://github.com/putdotio/.github/blob/main/SECURITY.md).
- With `AGENTS.md`, require a regular `CLAUDE.md` containing only `@AGENTS.md`.

Check every command, path, link and badge you write.
Link to the tests that enforce rules and the workflows that ship changes.
Put hazards the checks miss in `CONTRIBUTING.md` or `AGENTS.md`. Keep release steps out of both.
Keep private store and signing steps in [release guides](https://app.notion.com/p/3dfd546ba2f581c18810ebd08a42553d#444d546ba2f581e6a32afe703611b76b). Use `docs/releasing.md` only for other manual steps.
Limit other docs to shipped packages and licenses. Keep existing architecture maps to module boundaries and data flow.

Use kebab-case filenames and repository-relative links.
Omit volatile counts, mask personal information and call third-party apps “ecosystem apps”.
