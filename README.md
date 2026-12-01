# BreezeAI code ontology parser (breezeai-cog): releases

Compiled releases of `breezeai-cog`, the parser that turns a source repository into the code graph
(files, classes, functions, routes, call chains and statements) that BreezeAI uses. Run it locally when
BreezeAI can't reach your git host, then upload its output.

This repository holds **releases only**. The source code is not public.

## Requirements

* [uv](https://docs.astral.sh/uv/) (`curl -LsSf https://astral.sh/uv/install.sh | sh`, or see the uv docs for
  Windows). `uvx` downloads the right Python by itself.
* **Platforms:** Linux x86_64 and arm64 (glibc 2.17 or newer), macOS 11+ (Apple silicon and Intel), Windows x64,
  and WSL. uv picks the build for your OS and CPU. Not supported: Alpine (musl), Windows on ARM, 32-bit.

## Run

```bash
COG="uvx --python 3.12 --index https://accionlabs.github.io/breezeai-cog-releases/simple breezeai-cog@latest"

# What the parser supports
$COG capabilities

# Parse a repository (writes <repo>-project-analysis.ndjson.gz to the output folder)
$COG repo-to-json-tree --repo <repo-path> --out <output-dir> --capture-templates
```

No git, GitHub access or compiler is needed.

* `@latest` runs the newest release and makes `uvx` check for a newer one each time. To pin a release, use
  `breezeai-cog==2026.11.2` instead.
* Use `--index` as shown, not `--find-links`: with `--index`, uv only ever takes `breezeai-cog` from this
  repository's index, never a package of the same name from PyPI.
* The index at <https://accionlabs.github.io/breezeai-cog-releases/simple/> lists the wheels of every release and
  is rebuilt automatically after each one.

Upload the `.ndjson.gz` in BreezeAI (Code Ontology → New Ontology → upload), or add
`--upload --uuid <projectUuid> --baseurl <api-base>` with your API key in the `API_KEY` environment variable.

## Verify a download

Each release has a `SHA256SUMS` file: `sha256sum -c SHA256SUMS`.

## Third-party components

Each wheel bundles [toon-format](https://pypi.org/project/toon-format/) 0.9.0b1 (MIT) and a prebuilt Groovy grammar
([dekobon-tree-sitter-groovy](https://github.com/dekobon/tree-sitter-groovy), MIT / Apache-2.0, from the
[accionlabs fork](https://github.com/accionlabs/tree-sitter-groovy)). Its licence files are inside the wheel
under `breezeai_cog-*.dist-info/licenses/third_party/`.
