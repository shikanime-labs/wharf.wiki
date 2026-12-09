<!-- owner: Automata | zone: technical | purpose: How wharf turns a Nix flake into pushed OCI images; canonical doc lives in-repo -->
# Build Pipeline

`wharf` turns a Nix flake into pushed OCI images. The canonical,
code-grounded description is the in-repo document:
[`docs/build-pipeline.md`](https://github.com/shikanime-labs/wharf/blob/main/docs/build-pipeline.md).

## Shape

- `cmd/wharf/nix.go` inspects the flake and classifies the image package
  as streamable (`streamLayeredImage`, stdout streamed) or tar.gz
  (`tarball.Image` reads the built path; no docker daemon).
- Multi-platform builds run as ONE batched `nix-fast-build` invocation
  (`BatchBuildPlatformImages`): a single shared evaluation feeds parallel
  builds internally, so per-platform nix processes cannot race the shared
  eval-cache SQLite database (issue #98).
- The `errgroup` covers the per-platform push/cache pipeline, not the
  builds: probe the `{repo}/cache/{image-name}:{nix-store-hash}` tag with
  a registry `HEAD` (`CheckHead`), retag on hit, push and seed the cache
  tag on miss.
- The stream wrapper's stdout pipe is closed before waiting on the child:
  a wrapper still writing fails with EPIPE, and a kill timer after a
  configurable grace (`WithExitGrace`) reaps it, so a first layer above
  the 64 KiB pipe buffer no longer deadlocks the push (issue #155).
- `PushManifest` then assembles the multi-arch OCI index from the pushed
  manifests.

Full walkthrough — single-platform path, cache-tag hit/miss/seed,
tracing, skaffold mode, configuration:
[`docs/build-pipeline.md`](https://github.com/shikanime-labs/wharf/blob/main/docs/build-pipeline.md).
See [CLI](CLI.md) for flags and environment variables.
