# Build ownership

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
