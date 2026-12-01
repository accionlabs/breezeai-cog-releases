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
  Coming to the same release: macOS (Apple Silicon and Intel), Windows x64 and Linux ARM64. The command below
  doesn't change; uv picks the build for your OS and CPU, and says "no compatible distribution" where there is none
  yet. Not planned: Alpine (musl) or older Linux.

## Run

```bash
COG="uvx --python 3.12 --find-links https://github.com/accionlabs/breezeai-cog-releases/releases/expanded_assets/v2026.11.2 breezeai-cog==2026.11.2"

# What the parser supports
$COG capabilities

# Parse a repository (writes <repo>-project-analysis.ndjson.gz to the output folder)
$COG repo-to-json-tree --repo <repo-path> --out <output-dir> --capture-templates
```

No git, GitHub access or compiler is needed. Always pin the version (`breezeai-cog==…`) and point
`--find-links` at that release.

Upload the `.ndjson.gz` in BreezeAI (Code Ontology → New Ontology → upload), or add
`--upload --uuid <projectUuid> --baseurl <api-base>` with your API key in the `API_KEY` environment variable.

## Verify a download

Each release has a `SHA256SUMS` file: `sha256sum -c SHA256SUMS`.

## Third-party components

Each wheel bundles [toon-format](https://pypi.org/project/toon-format/) 0.9.0b1 (MIT) and a prebuilt Groovy grammar
([dekobon-tree-sitter-groovy](https://github.com/dekobon/tree-sitter-groovy), MIT / Apache-2.0, from the
[accionlabs fork](https://github.com/accionlabs/tree-sitter-groovy)). Its licence files are inside the wheel
under `breezeai_cog-*.dist-info/licenses/third_party/`.
