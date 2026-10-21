<!-- owner: Automata | zone: technical | purpose: How wharf turns a Nix flake into pushed OCI images -->
# Build pipeline

## From flake to image

`cmd/wharf/nix.go` shells out to `nix` (`exec.CommandContext`) and inspects the
flake's packages, classifying each as:

- `StreamBuilderType` — streamable image package, or
- `TarGzBuilderType` — tar.gz image package.

The fixed nix options `accept-flake-config` and `no-pure-eval` are pre-seeded;
`--option` pairs add more. Output is parsed from the nix command's stream to
produce image layers.

## Multi-platform fan-out

`cmd/wharf/builder.go` defines the two client surfaces:

- `nixBuilderClient` — `BuildPlatformImage` and `BatchBuildPlatformImages`
  for a flake + `name.Reference` + `*v1.Platform`.
- `containerBuilderClient` — registry-side operations (push, index assembly).

Per-platform builds run concurrently (`errgroup`); with `PUSH_IMAGE` enabled
each platform image is pushed first, then a multi-arch OCI index is written
from the pushed manifests.

## Tracing

`cmd/wharf/tracing.go` sets up OpenTelemetry; both command variants wrap their
run in `setupTracing(ctx)` and shut down on exit.

## Skaffold mode

`cmd/wharf/skaffold.go` provides `wharf skaffold build`, the variant Skaffold
custom builders invoke — identical pipeline, `BUILD_CONTEXT` sourced from the
environment.

## Configuration

`cmd/wharf/config.go` resolves `IMAGE`, `PLATFORMS`, `PUSH_IMAGE`,
`LOG_LEVEL`, `FLAKE`, and extra nix options from env vars and flags
(viper-backed). See [CLI](CLI.md) for the full table.
