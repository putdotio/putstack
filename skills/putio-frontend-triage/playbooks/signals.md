# Find the user's signals

Get the put.io user ID from the support tool’s contact record.
Sentry and PostHog omit personal identifiers such as email and username.

## PostHog

- Match `distinct_id` to the put.io user ID.
- Check `app`, `app_version`, `runtime`, `os_version` and `video_player`.
- Expect only `app_opened` from `putio-tv-legacy`.
- For `putio-web` `apps/tv`, look for `app: "tv"`, `playback_started` and the signed-in user ID as `distinct_id`.

## Sentry

- Search `user.id:<id>` and filter by the reported release.
- For `putio-android` 3.x and `putio-web` `apps/tv`, match by time window, release and OS.
- Android 3.x uses a random install ID for `user.id`. Web TV omits the field.

Stalls and buffering often leave no error.
If you find none, say so and recommend that support suggest another player or playback method.
