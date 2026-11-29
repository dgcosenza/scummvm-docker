# Changelog

All notable changes to this image are documented in this file.
Maintainer: **Daniel G. Cosenza from FNX Labs**.

<!-- changelog:auto -->

## [2.9.0] — 2026-11-29

### Automated Daily Build
- Verified components: ScummVM `2.9.0`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (48 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/scummvm@sha256:81bfb308513bcf5b7e2236e127994bc0f80450b132f7544119012b3c325a777b` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2.9.0] — 2026-11-28

### Automated Daily Build
- Verified components: ScummVM `2.9.0`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (48 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/scummvm@sha256:3f52037c162775639744f4240de45990d0ce390eaa28e43a45e3ad9a3cbc69b7` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [2.9.0] — 2026-11-28

### Added
- Initial hardened multi-arch (`linux/amd64`, `linux/arm64`) Debian 13 (`trixie-slim`) ScummVM `2.9.0` web desktop image with TigerVNC, Openbox, static noVNC `1.7.0`, NGINX HTTP/HTTPS proxy, live `HEALTHCHECK`, Cosign OIDC signing, SPDX/CycloneDX SBOMs, and SLSA Build L3 provenance.
