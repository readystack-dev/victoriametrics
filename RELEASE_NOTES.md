# VictoriaMetrics v1.157.0 — ReadyStack release `v1.157.0-CE-ubuntu24.04-r4`

Generated 2026-12-26 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/victoriametrics:v1.157.0-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:e316dfec401f000db201fc72259ee1c4e3f319a36bb4f3ea8a5ab957fe6266d6` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:5cb576301de7c2731ca2797bc87afbeb538d9aa35d69e8807b8ac6518ef159dd` [`TARGET_DIGEST.txt`].
- **Upstream:** VictoriaMetrics v1.157.0 built from source at `v1.157.0` of https://github.com/VictoriaMetrics/VictoriaMetrics — upstream notes: https://github.com/VictoriaMetrics/VictoriaMetrics/releases/tag/v1.157.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `victoriametrics`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v1.157.0-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (v1.157.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `github.com/go-jose/go-jose/v4` at least `v4.1.6`: not raised, upstream already pins `v4.1.9` (shipped: `v4.1.9`)
  - `golang.org/x/net` raised from upstream's `v0.62.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `github.com/klauspost/compress` at least `v1.20.2`: not raised, upstream already pins `v1.20.3` (shipped: `v1.20.3`)
- VictoriaMetrics v1.157.0 is unchanged from the release this supersedes (v1.157.0-CE-ubuntu24.04-r3); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.13 to 2.39-0ubuntu8.14 (CVE-2026-146837, UBUNTU-CVE-2026-146837, UBUNTU-CVE-2026-146838, UBUNTU-CVE-2026-148716, ...). Settings, ports and data volumes are those of v1.157.0-CE-ubuntu24.04-r3: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-24)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `victoriametrics` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/victoriametrics:v1.157.0-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:5cb576301de7c2731ca2797bc87afbeb538d9aa35d69e8807b8ac6518ef159dd`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 6 of 6 use cases passed (6 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **low** (ReadyStack package): VERIFY.md: Claims a VSA attestation that no record shows [`RSD-victoriametrics-5f6e1ba451`] (carried from `v1.157.0-CE-ubuntu24.04-r1`, recorded there as `RSD-victoriametrics-4a1c60f802`)

## Defects fixed

- 5 problems found before release and fixed before it shipped (5 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/victoriametrics:v1.157.0-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

