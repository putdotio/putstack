<div align="center">
  <p>
    <img src="https://static.put.io/images/putio-boncuk.png" width="72" alt="put.io logo">
  </p>

  <h1>putdotio/putstack</h1>

  <p>
    Standalone skills for put.io development.
    <br />
    <a href="#skills"><b>Skills</b></a> · <a href="#install">Install</a> · <a href="CONTRIBUTING.md">Contributing</a>
  </p>
</div>

## Skills

| Skill                                                            | Use it for                                                                      |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [`putio-frontend-dev`](skills/putio-frontend-dev/SKILL.md)       | End-user apps, shared frontend packages, test harnesses, and frontend delivery. |
| [`putio-sdk-dev`](skills/putio-sdk-dev/SKILL.md)                 | Typed API clients and SDK packages.                                             |
| [`putio-frontend-triage`](skills/putio-frontend-triage/SKILL.md) | Routing frontend bug reports, Sentry alerts, and QA findings.                   |
| [`putio-frontend-setup`](skills/putio-frontend-setup/SKILL.md)   | Checking or converging a workstation or sandbox for frontend work.              |

## Install

Choose your client below. Other clients that support [Agent Plugins](https://agent-plugins.org/)
can use this repository’s [plugin.json](plugin.json).

### OpenCode

OpenCode [scans skill directories](https://opencode.ai/docs/skills#discovery)
including `~/.claude/skills`, but skips Claude Code’s plugin cache.

```sh
git clone https://github.com/putdotio/putstack.git ~/.config/opencode/skills/putstack
```

### Claude Code

```text
/plugin marketplace add putdotio/putstack
/plugin install putstack@putdotio
```

### Codex CLI

```sh
codex plugin marketplace add putdotio/putstack
codex plugin add putstack@putdotio
```

### Install one skill

Pick a name from [Skills](#skills). Omit `-g` to install it in the current project.

```sh
pnpm dlx skills add putdotio/putstack -g -s putio-frontend-dev
```

## Security

Report security or privacy issues through the [put.io security policy](https://github.com/putdotio/.github/blob/main/SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
