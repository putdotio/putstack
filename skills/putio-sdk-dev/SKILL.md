---
name: putio-sdk-dev
description: "put.io SDK and API client packages in TypeScript, Swift, Kotlin, and similar languages: build, review, or release them. Use in a put.io SDK repository or for put.io SDK conventions. End-user app code, putio CLI operations, browser-only put.io inspection, and non-put.io SDKs belong elsewhere."
---

# put.io SDK development

Follow the target repository’s `AGENTS.md`, documentation and release policy first.
For details, see the [SDK engineering guide](https://app.notion.com/p/3fdd546ba2f5817a9a06fc5f5f99db7b) and [SDKs and tools](https://app.notion.com/p/3ded546ba2f5817497d9dd07f094446e).

## Choose the task

| Request                      | Start here                                                                                                                                |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Review a client              | [Public API and evidence order](references/contract.md)                                                                                   |
| Add or change an endpoint    | [Check the contract and update the client](playbooks/endpoint.md)                                                                         |
| Verify a change              | [Tests and affected consumers](playbooks/endpoint.md#verification), including [live tests](playbooks/endpoint.md#live-tests) where needed |
| Publish or promote a release | Check [release authority](#release-authority), then follow the [release procedure](playbooks/release.md).                                 |

## Verification

- Check the [client contract](references/contract.md) for the target language.
- Follow the SDK repository’s verification and PR guidance.
- Report the checks you ran and what remains unverified.

## Release authority

- Treat merging to `main` as delivery, including releases triggered by CI.
- Ask first for manual publication or release, coverage-threshold changes and irreversible live writes.
