# Changelog

## [0.2.0] - 2026-12-11

### Added

- Report strengths and weaknesses summary with best and weakest keywords,
  refined in the report highlights.

### Fixed

- Brand term detection includes alphanumeric terms; the most-linked page is
  restricted to indexable pages.
- Nested testdata keeps LF line endings on Windows.

### Security

- Dependencies and Go toolchain updated: golang.org/x/net v0.65.0,
  golang.org/x/text v0.45.0, spf13/pflag v1.1.0, toolchain go1.27.5; pinned
  CI security tools (govulncheck v1.11.0, osv-scanner v2.7.1, staticcheck
  v0.8.2, gosec v2.30.0, cosign v3.1.6, download-syft v0.24.4).
  govulncheck and OSV-Scanner report no vulnerabilities.

## [0.1.0] - 2026-09-22

- Bounded technical SEO crawler with guarded DNS/dialing, robots.txt,
  sitemaps, deterministic traversal and private-network opt-in.
- Metadata, hreflang, images, structured data, content, duplicate, weighted
  term and internal link analyses connected to the audit pipeline.
- Terminal, JSON and standalone HTML reports, separate technical and passive
  hygiene scores, saved-report comparison and explicit CLI exit codes.
- Functional/golden tests, fuzz targets, cross-platform CI, reproducible
  release archives, SBOM generation and signing/provenance workflows.
