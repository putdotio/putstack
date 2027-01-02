---
name: putio-sdk-dev
description: "Guide put.io SDK and API client work in TypeScript, Swift, Kotlin and similar languages. Use when building, reviewing or releasing a client package or checking put.io SDK conventions. Skip end-user app code, putio CLI operations, browser-only inspection and unrelated repositories or packages."
---

# put.io SDK development

For changes and reviews, check the [client contract](#client-contract) and [endpoint tests](#endpoint-tests).
For publication or promotion, follow [Release](playbooks/release.md).
The repository’s `AGENTS.md`, docs and release policy come first.

Use only the put.io Notion account for the [SDK engineering guide](https://app.notion.com/p/3fdd546ba2f5817a9a06fc5f5f99db7b), [SDKs and tools](https://app.notion.com/p/3ded546ba2f5817497d9dd07f094446e) and release guides.
Keep private material out of public repositories.

## Client contract

- Check backend behavior and tests first, then first-party usage, maintained SDKs, archived clients and published docs, in that order.
- Organize each public package and its methods by domain. Follow the language’s native conventions.
- TypeScript’s Effect client defines the full API. Keep parallel clients like Promise aligned.
- Expand Swift (`async throws`) and Kotlin (coroutines) only for verified backend behavior first-party apps use.
- Parse at the boundary. Parsed types and typed errors are public API.

## Endpoint tests

Keep the request model, response parser and operation-specific errors in sync with the public method, README and API docs.
Test the outgoing request, parser, each mapped error and public client deterministically.
Run repository checks and test affected consumers when the public contract changes.

If local tests can’t prove live behavior, add a non-destructive live test and report what remains unverified.
Run live checks only with explicit opt-in.
Use the SDK profile in [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228) and validate its tokens before writing fixtures.
Never run `op`, sign in by password, put tokens in arguments or logs, print secrets or write local credential files.

## Release authority

Merging to `main` delivers the change, including automatic releases.
Ask before manual publication or release, secret changes, lowering coverage thresholds or irreversible live writes.
