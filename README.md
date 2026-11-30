# BreezeAI code ontology parser (breezeai-cog): releases

Compiled releases of `breezeai-cog`, the parser that turns a source repository into the code graph
(files, classes, functions, routes, call chains and statements) that BreezeAI uses. Run it locally when
BreezeAI can't reach your git host, then upload its output.

This repository holds **releases only**. The source code is not public.

## Requirements

* [uv](https://docs.astral.sh/uv/) (`curl -LsSf https://astral.sh/uv/install.sh | sh`). `uvx` downloads the
  right Python by itself.
* **Platform:** Linux x86_64 with glibc 2.34 or newer: Ubuntu 22.04+, Debian 12+, RHEL / Rocky / Alma 9+,
  Amazon Linux 2023, Fedora 35+. On Windows, use WSL (Ubuntu 22.04 or newer).
  Not yet: macOS, Linux ARM64, native Windows, Alpine (musl), or older Linux. Those builds are coming.

## Run

```bash
COG=https://github.com/accionlabs/breezeai-cog-releases/releases/download/v2026.11.1/breezeai_cog-2026.11.1-cp312-cp312-linux_x86_64.whl

# What the parser supports
uvx --python 3.12 --from "$COG" breezeai-cog capabilities

# Parse a repository (writes <repo>-project-analysis.ndjson.gz to the output folder)
uvx --python 3.12 --from "$COG" breezeai-cog repo-to-json-tree --repo <repo-path> --out <output-dir> --capture-templates
```

Upload the `.ndjson.gz` in BreezeAI (Code Ontology → New Ontology → upload), or add
`--upload --uuid <projectUuid> --baseurl <api-base>` with your API key in the `API_KEY` environment variable.

## Verify a download

Each release has a `SHA256SUMS` file: `sha256sum -c SHA256SUMS`.

## Third-party components

Each wheel bundles a prebuilt Groovy grammar
([dekobon-tree-sitter-groovy](https://github.com/dekobon/tree-sitter-groovy), MIT / Apache-2.0, from the
[accionlabs fork](https://github.com/accionlabs/tree-sitter-groovy)). Its licence files are inside the wheel
under `breezeai_cog-*.dist-info/licenses/third_party/`.
