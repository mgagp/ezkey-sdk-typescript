# OpenAPI Artifacts

This directory contains the versioned local OpenAPI contract used by `ezkey-sdk-typescript`.

## Canonical file

- `integration-api.json`

## Update workflow

Refresh the contract from a live Ezkey Integration API stack with:

```bash
npm run update:spec
```

By default, the script fetches:

- `https://exp1-integration-api.ezkey.org/api-docs` (EXP1)

Override the source URL with:

- `EZKEY_INTEGRATION_API_DOCS_URL` (e.g. `http://localhost:7080/api-docs` for a local stack)

The stored file is **host-neutral**: `update:spec` deletes top-level `servers` (LF only). Clients use `EZKEY_BASE_URL` at runtime.
