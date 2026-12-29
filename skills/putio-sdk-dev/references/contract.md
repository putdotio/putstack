# SDK contract

## Public API

- Organize each public package by domain and use native language conventions.
- Keep TypeScript’s Effect-first client as the canonical full client.
- Use `async throws` in Swift and coroutines in Kotlin.
- Expand Swift and Kotlin only for verified backend behavior that first-party apps use.
- Parse data at the boundary. Parsed types and typed errors are public API.
- Keep parallel clients such as Promise and Effect aligned.

## Evidence order

1. Backend behavior and tests
2. Current first-party app usage
3. Maintained SDKs
4. Archived clients
5. Published documentation
