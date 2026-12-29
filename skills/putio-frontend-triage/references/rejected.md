# Rejected approaches

Reopen these decisions only with new evidence of user impact.

## Apps and telemetry

- `putio-tv-legacy` S3 website loader: reject upload-lag reports and requests for UI or upload automation.
- For noise from installed builds, use a Sentry fingerprint or grouping rule and leave app code unchanged.
- Preserve minified vendor frames in stack traces sent by the client.
- Leave layouts below 320px and enlarged default fonts out of scope.
- Keep `putio-web` `apps/tv` loader entrypoints unhashed as required by their contract.

## Checks and CI

- Run link checks offline only.
- Exclude blanket comment bans, grep or source-regex lint rules, and meta-tests.
- Exclude cross-repository copy and fixture consistency tests.
- Keep WebKit browser matrices out of auth CI.
