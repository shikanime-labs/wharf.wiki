<!-- owner: Automata | zone: technical | purpose: wharf commands, flags, environment variables, and Skaffold usage -->
# CLI

Two entry points exist: `wharf build [BUILD_CONTEXT]` and `wharf skaffold build`.
The latter reads `BUILD_CONTEXT` from the environment instead of an
argument. Both configure through env vars or flags.

## Flags

| Flag | Purpose |
| --- | --- |
| `--flake` | Explicit flake URL such as `github:org/repo`; overrides the build-context path. Also via `FLAKE`. |
| `--option key=value` | Extra `--option key value` forwarded to the underlying nix command; repeatable. For `accept-flake-config`, `pure-eval`, etc. |
| `--platforms` | Comma-separated `os/arch` list such as `linux/amd64,linux/arm64`; overrides `PLATFORMS`. |
| `--debug` | Enable debug logging; equivalent to `LOG_LEVEL=debug`. |

## Environment variables

| Variable | Purpose | Default |
| --- | --- | --- |
| `IMAGE` | Target image reference such as `ghcr.io/you/app:latest` | required |
| `PLATFORMS` | Comma-separated platforms | host arch |
| `BUILD_CONTEXT` | Path to the flake; `skaffold build` reads it from here | — |
| `PUSH_IMAGE` | `true\|false\|1\|yes\|on` — push after build | false |
| `LOG_LEVEL` | `info\|debug\|warn\|error` | `info` |
| `DEBUG` | `true` enables debug logging, same as `--debug` | false |
| `FLAKE` | Explicit flake URL | — |

## Examples

```sh
# Single platform, no push
IMAGE=ghcr.io/you/app:latest ./wharf build .

# Multi-platform build and push
IMAGE=ghcr.io/you/app:latest PLATFORMS=linux/amd64,linux/arm64 PUSH_IMAGE=true ./wharf build .
```

## Skaffold custom builder

```yaml
build:
  artifacts:
    - image: ghcr.io/you/app:latest
      custom:
        buildCommand: ./wharf skaffold build --option accept-flake-config=true
```

Set `IMAGE`, `BUILD_CONTEXT`, `PLATFORMS`, `PUSH_IMAGE` in the builder
environment. Registry authentication uses Docker credential helpers through the
default keychain.
