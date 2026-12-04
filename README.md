# Probe: lockfile-format-registry-source

| Field | Value |
|---|---|
| Pattern | `lockfile-format-registry-source` |
| PM | uv |
| uv version under test | 0.13.13 |
| Generated | 2026-12-04T15:38:31Z |
| Schema version | 1.2 |
| Target | local |

## Purpose

This probe exercises two categories of features introduced in uv 0.13.13
that are relevant to Mend SCA detection quality:

### Category 1: `lockfile_format`

uv 0.13.13 (preview mode) introduced changes to the lockfile schema:

**`lock-without-metadata` mode**
Omits full package metadata (description, author, classifiers, homepage)
from `uv.lock`. Only name, version, source, hashes, wheel URLs, and
dependency edges are stored. The probe represents this via a top-level
comment in `uv.lock` (the actual on-disk flag is `lock-without-metadata =
true` at the top of the lockfile in real uv 0.13.13 output).

Mend failure mode: if Mend's parser expects full per-package metadata
sections and finds none, it may fail to parse the lockfile or drop
packages entirely.

**`wheel-variants` requirements**
The `charset-normalizer` package entry includes a `wheel-variants`
inline array capturing platform-specific wheel tag criteria. uv uses
this to record which wheels are eligible for which platforms without
requiring full per-platform lockfile branches.

Mend failure mode: an unknown top-level key in a `[[package]]` block
may cause Mend's TOML parser to skip or drop the entire package entry.

### Category 2: `registry_source`

**`proxy-for` URL selection**
`[[tool.uv.index]]` in `pyproject.toml` declares `"pypi-mirror"` as a
proxy for `"https://pypi.org/simple"`. uv treats packages resolved from
the mirror as equivalent to PyPI packages.

Mend failure mode: at scan time Mend will try to reach the literal
mirror URL `https://my-pypi-mirror.example.com/simple`. If Mend does
not expand or follow the `proxy-for` relationship it may:
- Attribute packages to `private-index` instead of `registry`
- Fail to download metadata from the unreachable mirror URL
- Fall back to the Pip resolver without a lockfile path

**Proxy index environment variables**
A second index entry uses `url = "${MY_PRIVATE_INDEX_URL}"`, exercising
uv's support for env-var-driven index URL configuration. At scan time
this variable is typically unset, so Mend sees a literal `${...}` URL.

Mend failure mode: the unexpanded URL is not a valid HTTP URL; Mend
will fail to reach it.  The probe expects Mend to skip this index and
resolve all packages via the proxy mirror (or PyPI directly), producing
the correct dependency tree despite the unresolvable second index.

**PEP 832 redirect handling**
PEP 832 specifies how index redirects (HTTP 301/302) during package
resolution should be handled. This is a resolver-level behavior that
does not manifest in the lockfile or manifest directly. The probe's
expected tree records the canonical packages; a downstream comparator
should verify Mend does not erroneously attribute redirected packages
to the wrong source URL.

## Dependency graph

```
lockfile-format-registry-source-probe 0.1.0
  requests 2.32.3
    certifi 2024.12.14
    charset-normalizer 3.4.0   <-- has wheel-variants section
    idna 3.7
    urllib3 2.2.3
  urllib3 2.2.3                <-- also a direct dep (shared with requests)
```

## Python version detection

- Highest-precedence file: `.python-version` -> `3.11`
- Also present (lower precedence): `pyproject.toml` `[project]`
  `requires-python = ">=3.11"` (PIP chain, precedence 3)
- Mend will use: `3.11` from `.python-version`
- Cross-tool agreement: yes (`>=3.11` covers `3.11`)

## Mend config

Bucket B — no `.whitesource` (dynamic Python version detection from
`.python-version` and `requires-python` covers it; the uv tool itself
is NOT in the `install-tool` list and cannot be pinned via
`scanSettings.versioning`).

The uv-specific features (`proxy-for`, `wheel-variants`,
`lock-without-metadata`) are tested by inspecting what Mend's resolver
emits against `expected-tree.json`. They do not require a `.whitesource`
override for the scan to run.

## Resolver notes (UA python.md)

Mend's UA Python resolver has no dedicated uv path. Projects with a
`pyproject.toml` lacking `[tool.poetry]` / a poetry build-backend are
processed by the **Pip resolver** (`## 1. Pip Resolver` in
`python.md`). The `### UV Project Filtering` section notes that the
env var `MEND_SCA_UV_PROJECTS` can be used to remove uv-managed
manifests from the scan scope, but the resolver otherwise parses
`pyproject.toml` and delegates to pip.

Consequence: Mend does NOT parse `uv.lock` natively. The expected tree
is derived from the lockfile's resolved package set (what
`uv lock` would have produced), but Mend arrives at the same set
through a pip-based resolution at scan time — not by reading the
lockfile. The `wheel-variants` and `lock-without-metadata` lockfile
sections are therefore invisible to Mend's current resolver; their
probe value is to verify no parser crash occurs when these sections are
present.

The `proxy-for` and `${MY_PRIVATE_INDEX_URL}` index entries in
`pyproject.toml` ARE visible to uv but NOT to Mend's pip-based
resolver. Mend will use `python.indexUrl` (from whitesource.config) or
the default PyPI endpoint — not the uv-specific `[[tool.uv.index]]`
table.

## Known limitations

- `wheel-variants` is a uv 0.13.13 preview feature not documented in
  the UA resolver file. This probe is **exploratory** — no regression
  baseline exists yet.
- The literal `${MY_PRIVATE_INDEX_URL}` URL will cause a Mend index
  fetch failure. Expected behavior: Mend falls back to PyPI and still
  detects all packages.
- PEP 832 redirect behavior is not testable from a static probe alone;
  it requires a live index that emits redirects.
