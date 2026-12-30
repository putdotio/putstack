---
name: putio-frontend-triage
description: "Find which put.io repo, branch and build a bug report, Sentry alert or QA finding belongs to, and which users it affects. Use when the owner or the affected users are not known yet. Not for planning or writing a fix, code review, or backend bugs."
---

# put.io frontend triage

The target repository’s `AGENTS.md` and current tags take precedence.

## Choose the task

| Request                                        | Start here                                                                                                           |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Route a bug or QA finding                      | [Confirm ownership](#route-a-report) using the [surface and branch tables](references/builds.md)                     |
| Identify a Sentry release                      | [Project and release prefix](references/builds.md#sentry-project-to-repo), then [confirm the build](#route-a-report) |
| Identify affected users or investigate a stall | [PostHog and Sentry signals](playbooks/signals.md)                                                                   |
| File the finding                               | [Filing permissions](#file-a-report)                                                                                 |

## Route a report

1. Get the app, platform, install source, version or build, and failure time.
2. Shortlist repositories by [surface](references/builds.md#surface-to-repo) and [release prefix](references/builds.md#sentry-project-to-repo).
3. Check each candidate with `git ls-remote --tags https://github.com/putdotio/<repo>.git '*<build>*'`.
4. Treat substring matches as candidates only.
   If the lookup fails, returns no tags or leaves multiple possible owners, keep the route provisional until other build evidence confirms it.
5. Identify the [branch](references/builds.md#branch-lines) and confirm the bug on the live code path.
6. Read the repository’s `AGENTS.md`, recent merged PRs and closed issues.
7. Check [rejected approaches](./references/rejected.md) before suggesting a fix.

## File a report

- File only on request.
- Confirm the put.io Notion account and follow “How frontend work is tracked”.
- If access fails, keep the same account, give the routing answer and say that nothing was filed.
- Keep customer details and links to private sources out of public issues and PRs.
