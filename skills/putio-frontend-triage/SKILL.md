---
name: putio-frontend-triage
description: "Find which put.io repo, branch and build a bug report, Sentry alert or QA finding belongs to, and which users it affects. Use when the owner or the affected users are not known yet. Not for planning or writing a fix, code review, or backend bugs."
---

# put.io frontend triage

The target repository’s `AGENTS.md` and current tags take precedence.

## Route a report

1. Get the app, platform, install source, version or build, and failure time.
2. Shortlist repositories by [surface](#surface-to-repo) and [release prefix](#sentry-project-to-repo).
3. Check each candidate with `git ls-remote --tags https://github.com/putdotio/<repo>.git '*<build>*'`.
4. If the lookup fails, mark the build unverified.
5. Identify the [branch](#branch-lines) and confirm the bug on the live code path.
6. Read the repository’s `AGENTS.md`, recent merged PRs and closed issues.
7. Check [rejected approaches](./references/rejected.md) before suggesting a fix.

## Surface to repo

| Surface                                                              | Repository                                                                                                                    |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `app.put.io`, `auth.put.io`, `put.io` marketing site, TV web rewrite | `putio-web`                                                                                                                   |
| `tv.put.io`, packaged Tizen and webOS legacy shells                  | `putio-tv-legacy`                                                                                                             |
| iPhone, iPad, Apple TV, Android, Fire TV                             | See [Branch lines](#branch-lines)                                                                                             |
| Browser extension                                                    | `putio-webextension`                                                                                                          |
| Roku                                                                 | `putio-roku`                                                                                                                  |
| `static.put.io`                                                      | `putio-static`                                                                                                                |
| Raycast                                                              | `putio-raycast`                                                                                                               |
| CLI, sync apps and SDKs                                              | Check `owns` in the [frontend registry](https://github.com/putdotio/putstack/blob/main/skills/putio-frontend-dev/repos.json). |

## Branch lines

| Repository               | Build or branch            | Scope                                                        |
| ------------------------ | -------------------------- | ------------------------------------------------------------ |
| `putio-ios`              | `main`                     | SwiftUI rewrite for iOS, watchOS and tvOS. TestFlight betas. |
| `putio-ios`              | `legacy`, tags `v3.*`      | UIKit 3.x App Store app. Bundle ID `com.putio.tvOS`.         |
| `putio-tv-native-legacy` | `apple-tv-v2.*`            | Apple TV 2.x                                                 |
| `putio-tv-native-legacy` | Last tag `android-tv-v2.*` | Retired Android TV app                                       |
| `putio-android`          | `v3.*`, `io.put.putio`     | Phones, Android TV and Fire TV                               |

- For an Apple TV build missing an `apple-tv-v2.*` tag, investigate `Apps/tvOS` on `putio-ios` `main`.
- Treat that path as a lead. Confirm ownership from the build or release before any patch.
- Confirm the installed Fire TV build before routing a sideload.
- Check the default branch of each other frontend repository. For example, `putio-sync-desktop` ships from `master`.

## Sentry project to repo

| Project      | Release prefix       | Route                                                           |
| ------------ | -------------------- | --------------------------------------------------------------- |
| `web-app`    | `app@`               | `putio-web`                                                     |
| `web-www`    | `www@`               | `putio-web`                                                     |
| `web-auth`   | `auth-app@`          | `putio-web`                                                     |
| `web-tv`     | `tv@1.*`             | `putio-tv-legacy`                                               |
| `web-tv`     | `tv@0.0.0`           | `putio-web` `apps/tv`                                           |
| `tvos`       | `com.putio.tvOS@2.*` | `putio-tv-native-legacy`                                        |
| `ios`        | `com.putio.tvOS@3.*` | `putio-ios` `legacy`                                            |
| `ios`        | `io.put.putio@4.*`   | `putio-ios` `main`                                              |
| `ios`        | `com.putio.tvOS@2.*` | Old untagged App Store build. Check the release before routing. |
| `android-tv` | `io.put.putio@3.*`   | `putio-android`                                                 |
| `android-tv` | `io.put.putio@2.*`   | Retired `putio-tv-native-legacy` Android build. No code fix.    |
| `roku`       | `putio-roku@*`       | `putio-roku`                                                    |

A `+<sha>` release suffix identifies a commit.
Find its repository with `git cat-file -e <sha>` in a fetched, non-shallow clone.

## Find the user's signals

Get the put.io user ID from the support tool’s contact record.
Sentry and PostHog omit personal identifiers such as email and username.

### PostHog

- Match `distinct_id` to the put.io user ID.
- Check `app`, `app_version`, `runtime`, `os_version` and `video_player`.
- Expect only `app_opened` from `putio-tv-legacy`.
- For `putio-web` `apps/tv`, look for `app: "tv"`, `playback_started` and the signed-in user ID as `distinct_id`.

### Sentry

- Search `user.id:<id>` and filter by the reported release.
- For `putio-android` 3.x and `putio-web` `apps/tv`, match by time window, release and OS.
- Android 3.x uses a random install ID for `user.id`. Web TV omits the field.

Stalls and buffering often leave no error.
If you find none, say so and recommend that support suggest another player or playback method.

## File a report

- File only on request.
- Confirm the put.io Notion account and follow “How frontend work is tracked”.
- If access fails, keep the same account, give the routing answer and say that nothing was filed.
- Keep customer details and links to private sources out of public issues and PRs.
