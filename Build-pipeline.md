<!-- owner: Automata | zone: technical | purpose: How wharf turns a Nix flake into pushed OCI images -->
# Build Pipeline

## From flake to image

`cmd/wharf/nix.go` shells out to `nix` through `exec.CommandContext` and inspects the
flake's packages, classifying each as:

- `StreamBuilderType` — streamable image package, or
- `TarGzBuilderType` — tar.gz image package.

The fixed nix options `accept-flake-config` and `no-pure-eval` are pre-seeded.
`--option` pairs add more. Output is parsed from the nix command's stream to
produce image layers.

## Multi-platform fan-out

`cmd/wharf/builder.go` defines the two client surfaces:

- `nixBuilderClient` — `BuildPlatformImage` and `BatchBuildPlatformImages`
  for a flake + `name.Reference` + `*v1.Platform`.
- `containerBuilderClient` — registry-side operations: push and index assembly.

Per-platform builds run concurrently through `errgroup`. With `PUSH_IMAGE` enabled,
each platform image is pushed first. A multi-arch OCI index is then written
from the pushed manifests.

## Registry cache tags

Every built platform image is content-addressed by its nix store path:
`formatCacheTag` in `cmd/wharf/utils.go` derives a cache tag of the form
`{repo}/cache/{image-name}:{nix-store-hash}` from the 32-character base-32
store hash. Before uploading, the builder probes the cache tag with a registry
`HEAD` (`CheckHead` in `cmd/wharf/container.go`):

- **Cache hit** — the store hash fully determines the tarball bytes, so the
  cached image is byte-identical to a fresh build. `RetagImage` /
  `RetagPlatformImage` re-point the manifest onto the target tag with no layer
  upload.
- **Cache miss** — the image is pushed normally, and the same manifest is
  seeded onto the cache tag in the same pass (`PushPlatformImage` writes it as
  one extra PUT, no re-fetch).

A failed `HEAD` probe is never fatal: it falls through to a normal push.
Pushing itself reads the nix-built tarball directly (`tarball.Image` +
`remote.Write`) and never touches a docker daemon; executable
`streamLayeredImage` outputs are run and their stdout streamed.

## Tracing

`cmd/wharf/tracing.go` sets up OpenTelemetry. Both command variants wrap their
run in `setupTracing(ctx)` and shut down on exit.

## Skaffold mode

`cmd/wharf/skaffold.go` provides `wharf skaffold build`, the variant Skaffold
custom builders invoke. The pipeline is identical, and `BUILD_CONTEXT` comes from the
environment.

## Configuration

`cmd/wharf/config.go` resolves `IMAGE`, `PLATFORMS`, `PUSH_IMAGE`,
`LOG_LEVEL`, `FLAKE`, and extra nix options from env vars and flags, backed by
viper. See [CLI](CLI.md) for the full table.
