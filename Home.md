<!-- owner: Automata | zone: technical | purpose: Index of the wharf wiki -->
# wharf

CLI that builds OCI images from Nix flakes, with optional multi-platform
output and push to registries. Designed as a Skaffold custom builder, usable
directly too.

- Upstream: <https://github.com/shikanime-labs/wharf>
- Language: Go
- License: Apache-2.0

## Pages

### Reference

- [CLI](CLI.md) — commands, flags, environment variables, and the Skaffold wiring.
- [Build pipeline](Build-pipeline.md) — how a flake becomes an image: nix streaming, multi-platform fan-out, registry push.
