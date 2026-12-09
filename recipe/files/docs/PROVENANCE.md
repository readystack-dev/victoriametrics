# Provenance — VictoriaMetrics (`v1.157.0-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/VictoriaMetrics/VictoriaMetrics
- Revision built: `v1.157.0` (commit `1cc50e8a514bb5bd8d4486a7c26a1ca5d539cafc`)
- Source tree: `861bc16a01df14f9247cffb4602980fbd65c28d9073684350b114692ca231371` over 8939 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796797388` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/victoriametrics:v1.157.0-CE-ubuntu24.04-r2` — index digest `sha256:36a23d0e08e13a58f30429bfa55280f12fb8ca8db5f9b968ef4157f23f13356c` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:203c9f1090e01fe02f1eacd42db81782727c259fb51775ae88d47b057ccc1b9e` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/victoriametrics:v1.157.0-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 29 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 7, pins in the kit's dockerfiles 8, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-victoriametrics-v1.157.0-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-victoriametrics-v1.157.0-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/victoriametrics/trail/v1.157.0-CE-ubuntu24.04-r2.

