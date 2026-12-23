# hook-matrix

[![Latest Release](https://img.shields.io/github/v/release/SemRels/hook-matrix?label=version&color=blue)](https://github.com/SemRels/hook-matrix/releases/latest)
[![CI](https://github.com/SemRels/hook-matrix/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/hook-matrix/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/hook-matrix)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/hook-matrix/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/hook-matrix)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/hook-matrix)](https://api.reuse.software/info/github.com/SemRels/hook-matrix)

Posts a release notification message to a Matrix room.

This plugin is distributed as the standalone Go binary
`semrel-plugin-hook-matrix`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/hook-matrix
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/hook-matrix/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/hook-matrix:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/hook-matrix:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/hook-matrix/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/hook-matrix"
    phase: release
    args:
      homeserver_url: "https://matrix.org"
      token: "${MATRIX_TOKEN}"
      room_id: "!abcdef:matrix.org"
      max_retries: "3"
      retry_delay: "2s"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes the `args` to the plugin in the release context of the gRPC call.
Alternatively, set the environment variable shown in the table in the
environment semrel runs in (for example a CI secret). `args` take precedence
over the environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `homeserver_url` | `SEMREL_PLUGIN_HOMESERVER_URL` | Required | Matrix homeserver base URL. | None |
| `token` | `SEMREL_PLUGIN_TOKEN` | Required | Matrix access token. | None |
| `room_id` | `SEMREL_PLUGIN_ROOM_ID` | Required | Matrix room ID to post into. | None |
| `max_retries` | `SEMREL_PLUGIN_MAX_RETRIES` | Optional | Retries on transient network failures and HTTP 5xx responses. | `3` |
| `retry_delay` | `SEMREL_PLUGIN_RETRY_DELAY` | Optional | Delay between retry attempts. | `2s` |

## Retry behavior

The plugin retries transient failures caused by network errors or HTTP `5xx`
responses. HTTP `2xx` and `4xx` responses are not retried. Each retry attempt is
logged to standard error.

## Release context used

The plugin reads these fields of the release context semrel sends with the
gRPC call. They are never read from the process environment.

| Field | Description |
| --- | --- |
| `version` | Resolved release version for the current run. |
| `tag_name` | Git tag name semrel creates; used when `version` is empty. |
| `next_version` | Next version computed by semrel; used as the last fallback. |
| `changelog` | Generated changelog text for the release. |
| `dry_run` | Whether semrel is running in dry-run mode. |

## Example behavior

The plugin renders a Matrix message containing the release details and posts it
to the configured room. In dry-run mode it prints the rendered message instead
of sending it.

## Protocol

hook-matrix speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin). It requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). It is a
`hooks` plugin: semrel calls `OnSuccess` after a successful release; `OnFail`
is a no-op.

The legacy protocol (release context in `SEMREL_*` environment variables,
output on stdout, result as exit code) is no longer supported. Running the
binary directly prints a hint and exits with code 2; `--version` and `--info`
still work.

## Try it locally

Use `semrel plugin call` to run the plugin like a release would, without
releasing anything:

```sh
semrel plugin call @semrel/hook-matrix --phase release --version 1.2.3 --dry-run \
  --arg homeserver_url=https://matrix.org --arg room_id='!abcdef:matrix.org' --arg token="$MATRIX_TOKEN"
```

`--dry-run` prints the payload (with the token masked) without sending it. Add
`--json` to print the full gRPC response, including the dry-run summary.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/hooks/hook-matrix/
