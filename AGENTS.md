# AGENTS.md

Contributor guidance for this public put.io skill catalog.

- Keep top-level docs short. Skills are quick references: the rules an agent
  needs to act, plus links. Detail, templates, and examples live in the put.io
  Notion Frontend hub. Include details in a skill only when they change an
  agent's decision.
- Skill frontmatter has `name` and `description` only. Descriptions must name
  the put.io target, the requests that activate the skill, and the nearest
  work that does not belong to it.
- Start each `SKILL.md` with a request map and shared constraints.
- Link to ordered procedures in `playbooks/` and lookup material in `references/`.
- Keep each skill package standalone. Do not require or sequence against a
  sibling package. State prerequisites and boundaries as capabilities.
- Keep public skills free of private repository content, credentials, account
  details, support cases, and machine-local paths. The frontend repository
  registry may carry repository names, repo slugs, canonical paths, owners,
  visibility, topics, and mode.
- Keep current commands and volatile implementation details with the repository
  that owns them. Link public upstream sources when a stable pointer is useful.
- Write skill scripts in TypeScript that Node runs directly, using Node
  built-ins only. `pnpm run verify` typechecks and tests them.
- Keep `agents/openai.yaml` picker metadata aligned with `SKILL.md`.
- Keep eval scenarios out of this repository: installing the plugin copies
  all of it.
- Setup, validation, and PR notes: [CONTRIBUTING.md](CONTRIBUTING.md).
