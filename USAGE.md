# Catenator Usage Reference

Catenator turns a project directory into one Markdown-style document: an automatic project overview, a directory tree, and source files. With a token limit it fits structural summaries and selected source into the budget. It is available as the `catenator` command and as the Python class `catenator.Catenator`.

## Quick Start

```sh
pip install -e '.[token_counting]'
catenator /path/to/project --token-limit 6000
```

The document is written to stdout. Status messages go to stderr, so redirecting stdout (`> context.md`) captures only the document.

## Installation

Requires Python 3.9 or later. From a checkout:

```sh
pip install -e .
```

Core dependencies (installed automatically): `pyperclip`, `watchdog`, `pyyaml`, `tomli>=2.0`, `requests`, `python-dotenv`.

Optional extras:

| Extra | Installs | Needed for |
|-------|----------|------------|
| `token_counting` | `tiktoken` | `--token-limit`, `--count-tokens`, Jev scoring (token counts use the `cl100k_base` encoding) |
| `jev` | `tiktoken` | Luna file scoring (`--jev`, `--prompt`, `--full-source`) |
| `summarize` | `tiktoken`, `openai` | `--llm` AI summaries |
| `dev` | `pytest`, `tiktoken`, `black`, `flake8` | development |

Combine extras with `pip install -e '.[jev,summarize]'`. `--count-tokens` raises an ImportError asking you to install `tiktoken` if it is missing.

## Command Reference

```
catenator DIRECTORY [options]
```

`DIRECTORY` (positional, required) is the project root to process.

| Option | Argument | Description |
|--------|----------|-------------|
| `--output` | FILE | Write the document to FILE instead of stdout. The file is excluded from discovery. |
| `--clipboard` | none | Copy the document to the clipboard. Ignored when `--output` is given. |
| `--title` | TEXT | Title of the document. Defaults to the directory name. |
| `--no-tree` | none | Omit the directory tree. |
| `--no-readme` | none | Exclude README files (`README`, `README.md`, `README.txt`, `README.rst`, case-insensitive). |
| `--no-overview` | none | Omit the automatic project overview. |
| `--include` | EXT,EXT | Comma-separated extensions to include, for example `py,js,ts`. Replaces the default extension list and also turns off automatic selection of manifest files such as `Makefile` or `requirements*.txt`. |
| `--ignore` | EXT,EXT | Comma-separated extensions to exclude. Applies in build mode too. |
| `--count-tokens` | none | Print `Token count: N` to stderr after output. |
| `--watch` | none | Keep running and regenerate the output file when files change. Requires `--output`. Updates are debounced with a 15 second cooldown; stop with Ctrl+C. |
| `--ignore-tests` | none | Skip test directories and test files. |
| `--include-hidden` | none | Include dotfiles and dot-directories, still subject to ignore rules. |
| `--include-minified` | none | Include files with any line longer than 2000 characters (skipped by default as minified or generated). |
| `--build` | NAME | Use the named build from `.catconfig.yaml` in the project root. |
| `--token-limit` | N | Maximum tokens in the output document. Must be positive. |
| `--llm` | none | Use an OpenAI-compatible model to write file summaries when summarizing for `--token-limit`. |
| `--jev` | none | Score each file with Luna from outlines and docstrings to decide verbatim, summary or ignore. |
| `--full-source` | none | Send full source instead of outlines to Luna. Enables `--jev`. |
| `--prompt` | TEXT | Rank files for a task or question. Must be non-empty. Enables `--jev`. |
| `--jev-token-limit` | N | Maximum estimated Luna input tokens per run. Default 500000; `0` removes the limit. Must be non-negative. |
| `--refresh-scores` | none | Recompute cached scores. Requires `--jev`, `--prompt` or `--full-source`. |

Argument errors that stop the command: non-positive `--token-limit`, negative `--jev-token-limit`, `--watch` without `--output`, an empty `--prompt`, and `--refresh-scores` without scoring enabled. A scoring failure (`JevError`) or value error prints `catenator: <message>` and exits with status 1.

### Examples

Budgeted document on stdout:

```sh
catenator ~/projects/webapp --token-limit 6000
```

Write to a file, only some languages:

```sh
catenator ~/projects/webapp --output context.md --include py,js,ts
```

Without a tree, README or overview, and without tests:

```sh
catenator ~/projects/webapp --no-tree --no-readme --no-overview --ignore-tests
```

Copy to clipboard and report the token count:

```sh
catenator ~/projects/webapp --clipboard --count-tokens
```

Keep a file up to date while editing:

```sh
catenator ~/projects/webapp --output context.md --token-limit 10000 --watch
```

Rank files for a specific task:

```sh
catenator ~/projects/webapp --prompt "Explain how authentication works" --token-limit 12000
```

## What Goes Into the Output

1. A title, then an automatic project overview (unless `--no-overview`). The overview is built statically from READMEs, manifests, CI configuration and Python source: language counts, project description, declared commands and entry points, dependencies and a Python module map. Project code and discovered commands are never executed.
2. A directory tree (unless `--no-tree`).
3. Source files. With `--token-limit`, files are reduced to structural summaries or outlines, labeled `(summary)` or `(outline)`, and a coverage report counts full files, summaries, outlines, omitted, unreadable and minified files. Very small budgets may produce only a title or no text.

Without `--token-limit`, all selected files are included in full, in stable path order.

### File selection

- Default extensions: py, js, java, c, cpp, h, cs, rb, go, php, ts, swift, html, css, sql, sh, bash, ps1, R, scala, kt, rs, dart, md, rst, jsx, tsx, mjs, cjs, mts, cts, vue, svelte, astro, json, yaml, yml, toml, ini, cfg.
- Also selected unless `--include` is used: `Makefile`, `GNUmakefile`, `Dockerfile`, `Containerfile`, `Dockerfile.*`, `CMakeLists.txt`, `go.mod`, `Gemfile`, `Rakefile`, `Procfile`, `justfile`, `Pipfile`, `requirements*.txt`, `requirements*.in`.
- Hidden files and directories are skipped unless `--include-hidden`, except `.github/workflows/` and `.gitlab-ci.yml`.
- These directories are skipped at any depth in every mode: `__pycache__`, `node_modules`, `.git`, `venv`, `.venv`, `.tox`, `.mypy_cache`, `.pytest_cache`, `.ruff_cache`.
- Files that cannot be read as UTF-8 are counted as unreadable and skipped.

## .catignore

A bundled `default.catignore` always applies (build artifacts, vendored libraries, lockfiles, media and similar). A `.catignore` in the project root adds patterns on top. Syntax is gitignore-like:

- `#` starts a comment; blank lines are ignored.
- A pattern without a slash matches a file or directory name at any depth: `node_modules/` also excludes `frontend/node_modules/`.
- A pattern containing a slash is matched against the path relative to the project root.
- A trailing slash marks a directory and everything inside it.
- Wildcards `*`, `?`, `[...]` use `fnmatch` rules.

```
# Ignore all JavaScript files
*.js

# Ignore a specific file
ignored_file.txt

# Ignore a directory at any depth
ignored_dir/
```

## Builds (.catconfig.yaml)

A build is a named whitelist and blacklist stored in `.catconfig.yaml` in the project root:

```yaml
builds:
  frontend:
    whitelist:
      - "src/frontend/"
      - "README.md"
    blacklist:
      - "src/frontend/node_modules/"
  backend:
    whitelist:
      - "src/backend/"
      - "requirements.txt"
    blacklist:
      - "*.log"
```

```sh
catenator . --build frontend
```

In build mode, any file matching the whitelist is selected whatever its extension, `.catignore` and the hidden-file rule are not applied, and the blacklist is checked first. Always-ignored directories, `--ignore`, `--no-readme` and the minified-file check still apply. If the config file is missing, the build name is not found, or the YAML is invalid, a warning or error is printed to stderr and the run continues with no build.

## Token Budgets

`--token-limit N` bounds the whole document, including title, overview, tree and fences. Files are ranked by project metadata, entry points, package wiring and incoming Python imports, with path order breaking ties. Compact outlines cover the main directories first, then important files are expanded into structural summaries or full source as space permits.

`--token-limit` limits only the output. It does not limit the cost of Luna scoring; that is `--jev-token-limit`.

Structural summaries keep Python signatures, decorators, imports, selected constants and docstrings with line references. JavaScript and TypeScript declarations, document headings, JSON keys and configuration sections have lightweight extractors; unsupported formats are identified as such.

### AI summaries (`--llm`)

Requires the `summarize` extra. Summaries come from an OpenAI-compatible endpoint and are cached under `~/.catenator/summaries/`. A cached summary is reused only while the file contents, endpoint and model are unchanged.

## Luna Scoring (`--jev`, `--prompt`, `--full-source`)

Scoring asks a remote model (Luna) to rate each eligible file so the budget goes to the most relevant files.

- `--jev` rates files for general architectural importance from an outline (signatures, imports, constants, and first-line Python docstrings; at most 80 lines and 12,000 characters per file).
- `--prompt TEXT` rates files against your task. With outlines it skips general scoring; with `--full-source` it first obtains or reuses general ratings.
- `--full-source` sends complete file contents to the scoring endpoint instead of outlines.

Scores: 0 ignore, 1 summarize, 2 verbatim. Below 0.5 omits the file body, 0.5 up to 1.5 caps it at a summary, 1.5 and above allows full source. Final output always uses the actual source.

Requests are packed in states of at most 24,000 estimated tokens, with at most 400 questions per request. When the endpoint reports a context-limit error (HTTP 413, or 400/422 with a context error), the request is split and retried, up to 12 subdivisions along a failing branch.

Before each fresh pass, Catenator prints the number of eligible files, uncached requests and estimated input tokens to stderr; afterwards it prints the input mode, request count, API-reported input tokens and an estimated cost.

### Caching

Scores are cached in `~/.catenator/jev/`. General ratings are keyed by relative path plus a 16-character SHA-256 prefix of the content that was rated, and are kept when a file is edited; only new paths are scored. Prompt caches also track the query, scoring instructions and backend settings, and completed batches are cached individually, so repeating a query on unchanged input makes no API requests. Use `--refresh-scores` to recompute.

### Input budget

`--jev-token-limit` defaults to 500000 estimated input tokens per run, counted with `cl100k_base`. Catenator stops before dispatching a pass that would exceed the remaining allowance and raises: "Jev input budget exceeded ... Narrow the directory, --include, or .catignore; or explicitly raise --jev-token-limit (0 disables it)". Cache hits spend nothing.

## Configuration

### Environment variables

Luna scoring variables are read from the process environment, then the target project's `.env`, then `~/.env`, in that order of precedence (the process environment is not modified).

| Variable | Purpose |
|----------|---------|
| `CATENATOR_DECISION_API_KEY` | Gateway key for Luna scoring. Required for `--jev`, `--prompt` and `--full-source`. |
| `CATENATOR_DECISION_URL` | Scoring endpoint. A default is built in; set this to point at your own gateway. |
| `CATENATOR_DECISION_MODEL` | Scoring model. Default `openai/gpt-6-luna`. |
| `CATENATOR_DECISION_INPUT_PRICE` | Optional USD price per million input tokens, used for the cost estimate. Must be a finite non-negative number or an error is raised. Without it, costs are reported as unknown. |

`--llm` variables (read from the environment; the target project's `.env` is also loaded without overriding variables already set):

| Variable | Purpose |
|----------|---------|
| `CATENATOR_SUMMARIZER_API_KEY` | API key for summaries. Takes precedence over `LLM_API_KEY`. |
| `LLM_API_KEY` | Generic API key used when the dedicated one is unset. |
| `CATENATOR_SUMMARIZER_BASE_URL` | Endpoint override. Takes precedence over `LLM_BASE_URL`. |
| `LLM_BASE_URL` | Generic endpoint; a built-in default is used when neither is set. |
| `CATENATOR_SUMMARIZER_MODEL` | Model override. Default `muse-code/muse-spark-1.3`. |

Scoring requests time out after 60 seconds and are not retried automatically.

### Files and directories

| Path | Role |
|------|------|
| `<project>/.catignore` | Extra ignore patterns |
| `<project>/.catconfig.yaml` | Named builds |
| `~/.catenator/summaries/` | Cached `--llm` summaries |
| `~/.catenator/jev/` | Cached Luna scores |

## Python API

```python
from catenator import Catenator
```

### `Catenator(directory, include_extensions=None, ignore_extensions=None, include_tree=True, include_readme=True, title=None, ignore_tests=False, include_hidden=False, build_config=None, include_minified=False, include_overview=True, exclude_paths=None)`

Parameters mirror the CLI options. `include_extensions` and `ignore_extensions` are lists such as `["py", "js"]`; `build_config` is the dict for one build (`{"whitelist": [...], "blacklist": [...]}`); `exclude_paths` is a list of files to leave out. After a run, `last_report` holds `{"unreadable": n, "minified": n}`, `last_jev_scores` the raw scores, and `last_jev_report` the per-pass usage.

### `catenate(file_overrides=None, token_limit=None, use_llm=False, use_jev=False, prompt=None, refresh_scores=False, jev_full_source=False, jev_token_limit=500000) -> str`

Takes a fresh filesystem snapshot and returns the document. `file_overrides` maps relative paths to replacement text or a `(text, label)` tuple; a value of `None` skips the file. A non-empty `prompt` or `jev_full_source=True` enables Jev scoring. Raises `ValueError` for a non-positive `token_limit`, an empty `prompt`, a negative or non-integer `jev_token_limit` (`0` or `None` disables the limit), or `refresh_scores` without scoring. Scoring failures raise `catenator.jev_client.JevError`.

### `count_tokens(s) -> int`

Returns the `cl100k_base` token count of a string. Requires `tiktoken`.

### Example

```python
from catenator import Catenator

cat = Catenator("/path/to/project", include_extensions=["py", "md"], title="My Project")
text = cat.catenate(token_limit=6000)
print(cat.count_tokens(text))
print(cat.last_report)
```

Task-specific ranking and cost inspection:

```python
from catenator import Catenator

cat = Catenator("/path/to/project")
context = cat.catenate(prompt="Explain authentication", token_limit=6000)
print(cat.last_jev_scores["prompt"])
print(cat.last_jev_report)

context = cat.catenate(
    prompt="Explain authentication", token_limit=6000, jev_full_source=True
)
```

## Troubleshooting

- `Missing gateway API key: set CATENATOR_DECISION_API_KEY in environment or ~/.env`: scoring was requested without the key. Set the variable in the environment, the project's `.env`, or `~/.env`.
- `Jev input budget exceeded ...`: the estimated scoring input exceeds `--jev-token-limit`. Narrow the directory, use `--include`, add `.catignore` entries, or raise the limit deliberately (`0` disables it).
- `Jev request network error: <ExceptionName>`: the scoring endpoint could not be reached; check `CATENATOR_DECISION_URL`.
- `Jev request failed with HTTP <code>`: the endpoint rejected the request. 400 means an invalid request, 422 a validation failure; 413 and context-limit errors trigger automatic splitting.
- `--watch requires --output`: watch mode regenerates a file, so give `--output FILE`.
- `--token-limit must be positive`, `--jev-token-limit must be non-negative`, `--prompt requires non-empty text`, `--refresh-scores requires --jev, --prompt, or --full-source`: invalid option combinations; adjust the arguments.
- `Warning: Config file ... not found.` or `Warning: Build '<name>' not found in ...`: `--build` needs `.catconfig.yaml` in the project root with that build name under `builds`. The run continues without a build.
- `Error parsing ...`: `.catconfig.yaml` is not valid YAML.
- `Please install the tiktoken package to count tokens`: install the `token_counting` extra.
- A file is missing from the output: it may match `default.catignore` or `.catignore`, be hidden, have an unlisted extension, be unreadable as UTF-8, or contain a line over 2000 characters (use `--include-minified`). The coverage report counts unreadable and minified files.
- During `--watch`, a failed update prints `Catenator update failed: <error>` to stderr and keeps the previous output file.
