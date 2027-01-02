---
name: putio-frontend-triage
description: "Find which put.io repo, branch and build a bug report, Sentry alert or QA finding belongs to, and which users it affects. Use when the owner or the affected users are not known yet. Not for planning or writing a fix, code review, or backend bugs."
---

# put.io frontend triage

Route bugs and Sentry alerts by [build](references/builds.md) before [checking affected users](#affected-users) or [filing](#filing).
The repository’s `AGENTS.md` and current tags take precedence.

## Route a report

1. Get app, platform, install source, build or version and failure time.
2. Match the [surface](references/builds.md#surface-to-repo) and [Sentry prefix](references/builds.md#sentry-project-to-repo).
3. Check each candidate with `git ls-remote --tags https://github.com/putdotio/<repo>.git '*<build>*'`.
4. A substring match alone cannot confirm ownership. If lookup fails, finds nothing or leaves multiple owners, report a provisional route until other build evidence confirms it.
5. Confirm the [branch](references/builds.md#branch-lines) and live code path.
6. Look through recent merged PRs and closed issues. It may already be fixed or declined.
7. Before suggesting a fix, check [rejected approaches](references/rejected.md).

## Affected users

Get the put.io user ID from the support contact. Neither service includes email or username.

- PostHog: match `distinct_id` and check `app`, `app_version`, `runtime`, `os_version` and `video_player`.
- `putio-tv-legacy` sends only `app_opened`. Web TV (`putio-web` `apps/tv`) sends `app: "tv"`, `playback_started` and the signed-in ID.
- Sentry: filter `user.id:<id>` by release. Match by time, release and OS for Android builds with `io.put.putio@3.*` (random install ID) and Web TV (no ID).
- If a stall leaves no error, tell support and suggest trying another player or playback method.

## Filing

File only on request under “How frontend work is tracked” in the confirmed put.io Notion account.
If access fails, stay on that account, report the route and say nothing was filed.
Keep customer details and private links out of public issues and PRs.
