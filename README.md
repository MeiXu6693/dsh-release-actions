# dsh-release-actions

Shared GitHub Actions for the DSH Deck plugin repositories.

`publish-npm` publishes an npm package with provenance, retries the transient Sigstore Rekor
transparency-log errors (`TLOG_CREATE_ENTRY_ERROR` / `error creating tlog entry`) with backoff,
checks npm after a failed response to avoid duplicate publishes, and creates the GitHub release.

It is a composite action rather than a reusable workflow on purpose: npm Trusted Publishing
binds the OIDC identity to the calling workflow, so keeping the publish steps inside the caller
(`.github/workflows/release.yml`) preserves the existing trusted-publisher configuration.

## Caller

```yaml
name: release

on:
  push:
    tags: ['v*']
  workflow_dispatch:
    inputs:
      tag:
        description: Existing tag to publish
        required: true

permissions:
  contents: write
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - uses: MeiXu6693/dsh-release-actions/publish-npm@v1
        with:
          package: dsh-deck-bridge
          tag: ${{ inputs.tag || github.ref_name }}
```

No npm token secret is needed; the action relies on npm Trusted Publishing (OIDC).
