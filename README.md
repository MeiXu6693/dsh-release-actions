# dsh-release-actions

Shared GitHub Actions for the DSH / yimu npm repositories.

`publish-npm` publishes an npm package with provenance, retries the transient Sigstore Rekor
transparency-log errors (`TLOG_CREATE_ENTRY_ERROR` / `error creating tlog entry`) with backoff,
checks npm after a failed response to avoid duplicate publishes, and creates the GitHub release.

It is a composite action rather than a reusable workflow on purpose: npm Trusted Publishing
binds the OIDC identity to the calling workflow, so keeping the publish steps inside the caller
(`.github/workflows/release.yml`) preserves the existing trusted-publisher configuration.

## Inputs

| input | default | purpose |
| --- | --- | --- |
| `package` | required | npm package name |
| `tag` | required | Git tag to publish |
| `dist-tag` | `latest` | npm dist-tag |
| `node-version` | `22` | Node.js version |
| `npm-version` | `11` | npm CLI version |
| `install-command` | `auto` | `auto` = `npm ci` when a lockfile exists; otherwise a custom command such as `npm ci` |
| `pack-check` | `true` | run `npm pack --dry-run` before publishing |
| `run-tests` | `true` | run `npm test` before publishing |
| `max-attempts` | `4` | publish attempts for transient tlog failures |
| `backoff-seconds` | `20` | base backoff (20/40/60s) |
| `access` | `public` | npm access level |

If `release-notes/<tag>.md` exists it is used as the GitHub release body; otherwise notes are generated.

## Caller

```yaml
name: release

on:
  push:
    tags: ['v*.*.*']
  workflow_dispatch:
    inputs:
      tag:
        description: Existing tag to publish
        required: true

permissions:
  contents: write
  id-token: write

jobs:
  release:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - uses: MeiXu6693/dsh-release-actions/publish-npm@v1
        with:
          package: dsh-yimu-bill
          tag: ${{ inputs.tag || github.ref_name }}
          install-command: npm ci
```

No npm token secret is needed; the action relies on npm Trusted Publishing (OIDC).
