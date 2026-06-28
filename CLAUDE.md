# CLAUDE.md

Guidance for AI assistants (Claude Code) working in this repository.

## What this is

MarkItDown is a Python utility that converts files (PDF, Office docs, images,
audio, HTML, CSV/JSON/XML, ZIP, EPub, YouTube/Wikipedia URLs, etc.) to
Markdown for LLM and text-analysis pipelines. It's a Microsoft/AutoGen-team
project distributed as several PyPI packages from one monorepo.

## Repository layout

This is a multi-package repo; there is no root `pyproject.toml` — each
package under `packages/` is independently built and tested with
[Hatch](https://hatch.pypa.io/).

```
packages/
  markitdown/              # The core library + CLI (the main package)
    src/markitdown/
      _markitdown.py        # MarkItDown class: converter registry, convert()/convert_local()/convert_uri()/convert_stream()
      _base_converter.py     # DocumentConverter ABC, DocumentConverterResult
      _stream_info.py         # StreamInfo dataclass (mimetype/extension/charset/filename/local_path/url)
      _exceptions.py
      _uri_utils.py
      __main__.py             # CLI entry point (markitdown command)
      converters/             # One file per format, e.g. _pdf_converter.py, _docx_converter.py
      converter_utils/        # Shared helpers (e.g. docx math/OMML-to-LaTeX)
    tests/
      _test_vectors.py        # Declarative FileTestVector fixtures used by most tests
      test_files/              # Sample input files for tests
  markitdown-mcp/            # MCP server wrapping MarkItDown (`markitdown-mcp` command)
  markitdown-ocr/            # Optional plugin: adds LLM-vision OCR to PDF/DOCX/PPTX/XLSX converters
  markitdown-sample-plugin/  # Minimal example plugin (registers an RtfConverter) — template for 3rd-party plugins
```

## Core architecture

- `MarkItDown` (in `_markitdown.py`) holds a list of registered
  `DocumentConverter` instances, each with a numeric `priority`
  (lower = tried first). Built-ins use:
  - `PRIORITY_SPECIFIC_FILE_FORMAT` (0.0) — format-specific converters (docx, pdf, xlsx, Wikipedia, YouTube, ...)
  - `PRIORITY_GENERIC_FILE_FORMAT` (10.0) — catch-alls (`PlainTextConverter`, `HtmlConverter`, `ZipConverter`)
  - Within equal priority, **more recently registered converters run first** (stable sort + list insertion at index 0).
- `convert()` dispatches to `convert_local()`, `convert_uri()`, `convert_response()`,
  or `convert_stream()` based on the input type. All of these funnel into
  `_convert()`, which:
  1. Builds a list of `StreamInfo` guesses (extension/mimetype/charset, refined by `magika` content sniffing).
  2. For each guess, asks every registered converter's `accepts(file_stream, stream_info, **kwargs)` whether it can handle it.
  3. Calls `convert()` on the first accepting converter; on failure, records a `FailedConversionAttempt` and tries the next.
  4. Resets `file_stream` to its original position between every attempt — converters must never leave the stream position altered after `accepts()`.
- A `DocumentConverter` subclass implements `accepts()` and `convert()`.
  `convert()` returns a `DocumentConverterResult(markdown=..., title=...)`.
  `text_content` is a deprecated alias for `.markdown` — keep using `.markdown` in new code.
- Adding a new file format means adding a new file in `converters/`,
  exporting it from `converters/__init__.py`, and registering it in
  `MarkItDown.enable_builtins()` in `_markitdown.py` (mind priority/order —
  more specific converters belong below generic ones in the registration list).

## Plugin system

- Plugins are 3rd-party packages that register a `markitdown.plugin` entry
  point (see `packages/markitdown-sample-plugin/pyproject.toml`). They are
  **disabled by default**; enable via `MarkItDown(enable_plugins=True)` or
  CLI `--use-plugins`.
- A plugin module must expose `register_converters(markitdown, **kwargs)`.
- `markitdown-ocr` is the reference "real" plugin: it wraps PDF/DOCX/PPTX/XLSX
  converters to add LLM-vision OCR of embedded images, reusing the same
  `llm_client`/`llm_model` kwargs MarkItDown already supports for image
  descriptions. If no `llm_client` is supplied it falls back to the standard
  built-in converter silently.
- Use `packages/markitdown-sample-plugin` as the template when asked to
  scaffold a new plugin.

## Development workflow

There's no top-level test/lint command — operate per-package, primarily inside `packages/markitdown`:

```bash
cd packages/markitdown
pip install hatch
hatch shell        # enters a venv with the [all] extras installed
hatch test          # run pytest across supported Python versions/coverage
```

Formatting/linting is enforced via pre-commit (Black only, currently):

```bash
pre-commit run --all-files
```

Type checking (mypy) is available per-package via the `types` Hatch env, e.g.:

```bash
hatch run types:check
```

CI (`.github/workflows/`):
- `tests.yml` — runs `hatch test` inside `packages/markitdown` on Python 3.10–3.12, triggered on PRs.
- `pre-commit.yml` — runs `pre-commit run --all-files`, triggered on PRs.

There is a Devcontainer (`.devcontainer/`) and a `Dockerfile` with all
dependencies preinstalled as an alternative to local `hatch` setup.

## Testing conventions

- Most format-conversion tests are **declarative**: a `FileTestVector`
  (`packages/markitdown/tests/_test_vectors.py`) pairs a sample file in
  `tests/test_files/` with lists of strings that `must_include` /
  `must_not_include` in the converted output. `test_module_vectors.py` and
  `test_cli_vectors.py` iterate over these vectors to test the Python API
  and the CLI respectively.
- When adding support for a new format or fixing a converter bug, prefer
  adding/extending a `FileTestVector` plus a fixture file over writing a
  bespoke test, unless the behavior under test isn't representable that way
  (e.g. PDF table extraction, streaming/memory behavior, Document
  Intelligence/Content Understanding mocking — see `test_pdf_tables.py`,
  `test_pdf_memory.py`, `test_docintel_html.py`, `test_cu_converter.py`).
- Test fixtures contain random UUIDs/markers embedded in the source documents
  specifically so tests can assert exact substrings survived conversion —
  follow this pattern for new fixtures.

## Conventions and gotchas

- Python 3.10+ required; code uses `kw_only=True, frozen=True` dataclasses
  (`StreamInfo`, `FileTestVector`) — keep new value objects consistent with this style.
- Optional dependencies are split into extras in `packages/markitdown/pyproject.toml`
  (`pptx`, `docx`, `xlsx`, `xls`, `pdf`, `outlook`, `audio-transcription`,
  `youtube-transcription`, `az-doc-intel`, `az-content-understanding`, plus
  `all`). Converters that need an optional dependency must raise
  `MissingDependencyException` (see `_exceptions.py`) when it's missing
  rather than failing on import — import the optional dependency lazily
  inside the converter, not at module load time.
- `MarkItDown` performs I/O with the privileges of the current process
  (like `open()`/`requests.get()`). When touching anything involving URIs,
  remote fetches, or `convert()`'s permissive auto-dispatch, prefer the
  narrowest applicable method (`convert_local`, `convert_stream`,
  `convert_response`) and avoid weakening the existing sanitization around
  `file:`/`data:`/`http(s):` URI handling in `convert_uri()`.
- Many `*_endpoint`/`*_credential` kwargs (Azure Document Intelligence,
  Azure Content Understanding) are threaded through `**kwargs` from
  `MarkItDown.__init__` rather than being explicit constructor parameters —
  follow this existing pattern for new optional integrations rather than
  adding new required constructor args.
- Versioning: each package's version lives in its own `__about__.py`
  (`src/<pkg>/__about__.py`), read via `[tool.hatch.version]` in that
  package's `pyproject.toml`.
- This project requires a CLA for external contributions (see README); not
  relevant to in-repo automated changes but worth knowing if drafting PR text.

## Style

- No project-wide docstring/comment mandate beyond what's already in the
  code — match the terse, type-hinted style already present in
  `_markitdown.py` / `converters/*.py`. Black is the enforced formatter
  (via pre-commit); don't hand-format around it.
