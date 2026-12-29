---
name: putio-sdk-dev
description: "put.io SDK and API client packages in TypeScript, Swift, Kotlin, and similar languages: build, review, or release them. Use in a put.io SDK repository or for put.io SDK conventions. End-user app code, putio CLI operations, browser-only put.io inspection, and non-put.io SDKs belong elsewhere."
---

# put.io SDK development

Follow the target repository’s `AGENTS.md`, documentation and release policy first.
For details, see the [SDK engineering guide](https://app.notion.com/p/3fdd546ba2f5817a9a06fc5f5f99db7b) and [SDKs and tools](https://app.notion.com/p/3ded546ba2f5817497d9dd07f094446e).

## Public API

- Organize each public package by domain and use native language conventions.
- Keep TypeScript’s Effect-first client as the canonical full client.
- Use `async throws` in Swift and coroutines in Kotlin.
- Expand Swift and Kotlin only for verified backend behavior that first-party apps use.
- Parse data at the boundary. Parsed types and typed errors are public API.
- Keep parallel clients such as Promise and Effect aligned.

## Endpoint changes

Check sources in this order:

1. Backend behavior and tests
2. Current first-party app usage
3. Maintained SDKs
4. Archived clients
5. Published documentation

Verify backend behavior and app usage before changing an endpoint.
Update these together:

- Request model and response parser
- Error mapping for each operation
- Public method in its domain namespace
- README and API documentation

## Verification & delivery

- Follow the SDK repository’s verification and PR guidance.
- Use deterministic tests for the request sent, parsing, each mapped error and the public client.
- Check affected consumers when the public contract changes.
- Add a non-destructive live test when local checks cannot establish the behavior.
- Report which checks ran and what remains unverified.

### Live tests

- Use the SDK profile in [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228).
- Validate provisioned tokens before writing fixtures.
- Never sign in with a password, print a token or write a local credentials file.

### Release authority

- Treat merging to `main` as delivery, including releases triggered by CI.
- Ask first for manual publication or release, coverage-threshold changes and irreversible live writes.
- For releases and publication, follow the [release procedure](./references/release.md).
