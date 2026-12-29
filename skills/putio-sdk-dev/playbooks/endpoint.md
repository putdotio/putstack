# Change an SDK endpoint

## Check the contract

Follow the [SDK contract and evidence order](../references/contract.md).
Verify backend behavior and app usage before changing an endpoint.

## Update the client

Change these together:

- Request model and response parser
- Error mapping for each operation
- Public method in its domain namespace
- README and API documentation

## Verification

- Use deterministic tests for the request sent, parsing, each mapped error and the public client.
- Check affected consumers when the public contract changes.
- Add a non-destructive live test when local checks cannot establish the behavior.

## Live tests

- Use the SDK profile in [Secrets management](https://app.notion.com/p/3ded546ba2f581e19b74c6d119adb228).
- Validate provisioned tokens before writing fixtures.
- Never sign in with a password, print a token or write a local credentials file.

Check [approval requirements](../SKILL.md#release-authority) before irreversible writes or changes to coverage thresholds.
