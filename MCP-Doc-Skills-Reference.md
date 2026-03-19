# MCP Doc Skills Reference

MCP Doc provides **5 skills** — 1 for initialization, 1 for coverage scanning, 1 for documentation generation, 1 for manifest syncing, and 1 for custom tool creation.

---

## /mcp-doc-init

**Initialize documentation manifest for git-doc-mcp.**

### Usage

```
/mcp-doc-init
```

### What It Does

Scans the project for documentation files, creates `.mcp/manifest.yml` with resource entries and search tools, generates action scripts in `.mcp/actions/`, and configures `.mcp.json` with a git-doc-mcp server entry.

### Decision Table

| manifest.yml exists | .mcp.json has entry | Action |
|:---:|:---:|---|
| Yes | Yes | Shows current config (resource count, tool count, server name), asks if you want to reconfigure or keep |
| Yes | No | Skips to `.mcp.json` generation only |
| No | * | Full initialization (scan, index, generate) |

### Initialization Steps

1. **Check for existing config** — reads `.mcp/manifest.yml` and `.mcp.json`
2. **Scan project** — finds `**/*.md`, `**/*.rst`, doc-like `**/*.txt` with smart exclusion of build artifacts and dependencies
3. **Build documentation map** — extracts titles, section headers, content excerpts, scope, and tags for each file
4. **Confirm with user** — presents a summary (file counts by type, top-level directories, non-markdown docs) and asks for the project name
5. **Generate manifest** — writes `.mcp/manifest.yml` with resource entries (one per doc file)
6. **Generate tools** — creates three action scripts with embedded index data, computes SHA-256 hashes
7. **Configure MCP server** — creates or updates `.mcp.json` with the git-doc-mcp server entry
8. **Report** — shows final summary with resource/tool counts and next steps

### What Gets Created

```
your-project/
├── .mcp/
│   ├── manifest.yml              # git-doc-mcp manifest
│   └── actions/
│       ├── search-docs.js        # Keyword + section-level search
│       ├── get-doc-tree.js       # Filterable documentation tree
│       └── get-applicable-docs.js  # Path -> relevant docs lookup
└── .mcp.json                     # MCP server config
```

### Large Project Handling

If more than 50 documentation files are found or more than 100 directories are scanned, the skill asks how to scope:

| Option | Description |
|--------|-------------|
| Scan everything | Index all docs found (may produce a large manifest) |
| Specify include roots | User provides paths (e.g., `packages/my-team`, `src/api`) |
| Use CODEOWNERS | Filter by team pattern from CODEOWNERS file |
| Other | User describes custom scoping strategy |

### Exclude Patterns

**Base excludes (always applied):**

```
node_modules, .git, dist, build, coverage, __pycache__, .pytest_cache,
target, vendor, .venv, .next, .nuxt, .cache, .turbo, tmp, .output, out
```

**Ecosystem-specific excludes (detected from root files):**

| Root file detected | Additional excludes |
|---|---|
| `package.json` | `node_modules/**`, `.next/**`, `.nuxt/**`, `.turbo/**` |
| `pyproject.toml` or `requirements.txt` | `__pycache__/**`, `.pytest_cache/**`, `.venv/**`, `venv/**`, `.mypy_cache/**` |
| `Cargo.toml` | `target/**` |
| `go.mod` | `vendor/**` |
| `pom.xml` or `build.gradle` | `target/**`, `build/**`, `.gradle/**` |
| `Gemfile` | `vendor/bundle/**` |

### Allowed Tools

Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion

---

## /mcp-doc-scan

**Scan project and report documentation coverage.**

### Usage

```
/mcp-doc-scan [path]
```

### Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `[path]` | No | Subtree path to scope the scan (e.g., `src/api`). If omitted, scans the entire project. |

### What It Does

Compares the current file system against `.mcp/manifest.yml` to identify undocumented directories, stale entries, and missing index entries. Requires `/mcp-doc-init` to have been run first.

### Output Format

The report contains four sections:

**Summary:**

```
Documentation Coverage Report
==============================
Scope: {entire project | subtree path}

Total significant directories: N
Documented & indexed:          M  (X%)
Documented, not indexed:       K
Undocumented:                  J
Stale manifest entries:        S
```

**Coverage table** — sorted by status (stale first, then undocumented by priority, then documented):

| Directory | Status | Priority | Doc File | In Manifest |
|-----------|--------|----------|----------|-------------|
| src/legacy/ | Stale | -- | (deleted) | Yes (stale) |
| src/api/ | Undocumented | Critical | -- | -- |
| src/auth/ | Documented, not indexed | -- | src/auth/README.md | No |
| src/ | Documented & indexed | -- | src/README.md | Yes |

**Non-markdown docs** — lists detected but not indexed files (openapi.yaml, swagger.json, etc.)

**Recommendations** — prioritized next steps with quick action commands.

### Priority Levels

| Priority | Directory characteristics | Examples |
|---|---|---|
| **Critical** | API/route directories, entry point directories, main source directories, core modules | `src/api/`, `src/routes/`, `src/`, `app/`, `lib/`, `core/` |
| **High** | Business logic, shared utilities, auth/security modules, data models | `src/services/`, `src/utils/`, `src/auth/`, `src/models/` |
| **Medium** | Configuration, internal/private modules, middleware, helpers | `src/config/`, `src/middleware/`, `src/helpers/` |
| **Low** | Test directories, scripts, tooling, examples, fixtures | `tests/`, `scripts/`, `tools/`, `examples/` |

### Allowed Tools

Read, Glob, Grep, Bash

---

## /mcp-doc-generate

**Generate AI-written documentation for undocumented directories.**

### Usage

```
/mcp-doc-generate <path>
/mcp-doc-generate all
```

### Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `<path>` | Yes (or `all`) | Directory path to generate a README for (e.g., `src/api`). Use `all` to generate for all undocumented directories. |

### What It Does

Analyzes source files in the target directory, generates a structured README optimized for both humans and AI assistants, and updates the manifest and tool action scripts.

### Single Path Mode

When given a specific path:
1. Verifies the directory exists
2. Checks for existing README (asks to overwrite or skip if found)
3. Reads and analyzes source files (entry points first, then files with most imports/exports)
4. Generates a structured README
5. Updates `.mcp/manifest.yml` with a new resource entry
6. Regenerates the three default tool action scripts with updated indexes

### Sequential Bulk Mode (`all`)

When given `all`:
1. Scans for all undocumented significant directories (same logic as `/mcp-doc-scan`)
2. Presents the list grouped by priority (Critical, High, Medium, Low)
3. Asks whether to generate for all or a subset
4. Processes each directory **one at a time**:
   - Analyzes the directory
   - Generates the README
   - Shows the content for review
   - Asks: "Accept, edit, or skip?"
5. After all directories are processed, updates the manifest and regenerates tools once

### README Template

Generated READMEs follow this structure (sections are adapted based on directory contents):

```markdown
# {Directory Name}

{Purpose statement — what this directory does and why it exists.}

## Key Files

| File | Purpose |
|------|---------|
| handler.ts | HTTP request handlers for user endpoints |
| service.ts | Business logic for user CRUD operations |

## Architecture

{How components relate to each other and the rest of the project.}

## Patterns & Conventions

{Coding patterns specific to this directory.}

## Dependencies

**Depends on:** {internal modules imported}
**Used by:** {modules that import from here}
**External:** {key third-party packages}

## Usage

{Example imports and common operations.}
```

Sections are omitted when they have no meaningful content. Additional sections (`API`, `Configuration`, `Testing`, `Migration Notes`) are added when the directory warrants them.

### Allowed Tools

Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion

---

## /mcp-doc-sync

**Sync manifest with current project state.**

### Usage

```
/mcp-doc-sync
```

### What It Does

Compares `.mcp/manifest.yml` against the file system, detects changes, applies confirmed updates, and regenerates the default tool action scripts. Preserves all custom tools.

### Change Detection

The sync detects three types of changes:

| Type | Description | Action |
|------|-------------|--------|
| **NEW** | Doc file exists on disk but is not in the manifest | Add resource entry |
| **STALE** | Manifest entry references a file that no longer exists | Remove resource entry |
| **UPDATE** | File exists but title, sections, or description have changed | Refresh description and index data |

### Change Presentation

Changes are presented in a table for user review:

```
| # | Type   | Resource Name          | Path                        | Proposed Action          |
|---|--------|------------------------|-----------------------------|--------------------------|
| 1 | NEW    | src_auth_readme        | src/auth/README.md          | Add to manifest          |
| 2 | STALE  | src_legacy_readme      | src/legacy/README.md        | Remove from manifest     |
| 3 | UPDATE | src_api_readme         | src/api/README.md           | Refresh description      |
```

The user can apply all changes or deselect specific items by number.

### Custom Tool Preservation

Custom tools (any tool not named `search_docs`, `get_applicable_docs`, or `get_doc_tree`) are never modified during sync:

- Action files in `.mcp/actions/` are not overwritten
- Tool entries in the manifest are not modified or removed
- Hashes are not recalculated

Custom tools are listed by name in the sync report so you can verify they were preserved.

### Allowed Tools

Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion

---

## /mcp-doc-add-tool

**Create a custom MCP tool with guided workflow.**

### Usage

```
/mcp-doc-add-tool
```

### What It Does

Guides you through creating a custom MCP tool for your documentation manifest. The tool is added to `.mcp/manifest.yml` and its action script is written to `.mcp/actions/`. Custom tools are preserved during `/mcp-doc-sync`.

### Guided Workflow

1. **Load manifest** — reads existing resources and tools, shows what already exists
2. **Tool name** — asks for a snake_case name (validated for collisions and reserved names)
3. **Tool description** — one-sentence description shown to AI assistants
4. **Tool purpose** — choose from preset options or describe custom behavior
5. **Input parameters** — defines parameters based on the chosen purpose
6. **Generate action script** — creates `.mcp/actions/{tool-name}.js` with embedded data
7. **Compute hash** — SHA-256 hash of the action file
8. **Update manifest** — adds the tool entry to `.mcp/manifest.yml`

### Purpose Options

| Option | Description | Input Parameters |
|--------|-------------|------------------|
| Filter docs by tags | Return only docs matching specific tags (e.g., `standards`, `api`, `adr`) | None (tag filter baked in) |
| Filter docs by scope | Return only docs under a specific directory subtree | None (scope baked in) |
| Custom query | Accept input parameters and filter/transform docs (e.g., by team) | User-defined |
| Static curated list | Return a fixed set of docs chosen by the user (e.g., a reading list) | None |
| Other | User describes custom behavior | User-defined |

### Example Custom Tools

**Filter by tags** — a `get_coding_standards` tool that returns all docs tagged `standards`:

```
Tool name: get_coding_standards
Description: Returns all coding standards and conventions for this project.
Purpose: Filter docs by tags → tags: ["standards"]
```

**Custom query** — a `get_team_docs` tool that accepts a team name:

```
Tool name: get_team_docs
Description: Returns documentation owned by a specific team.
Purpose: Custom query → parameter: team (string, required)
```

**Static list** — a `get_onboarding_docs` tool with a curated reading order:

```
Tool name: get_onboarding_docs
Description: Recommended reading list for new team members.
Purpose: Static curated list → README.md, ARCHITECTURE.md, CONTRIBUTING.md
```

### Custom Tool Lifecycle

- **Preserved during sync** — `/mcp-doc-sync` never overwrites, modifies, or removes custom tools
- **Editable** — action files are marked as editable and can be modified directly
- **Hash update** — after editing an action file, recompute its hash with `sha256sum` and update `actionHash` in the manifest
- **Deletion** — remove the tool entry from `.mcp/manifest.yml` and delete the action file from `.mcp/actions/`

### Allowed Tools

Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion

---

## Manifest Format

The `.mcp/manifest.yml` follows the git-doc-mcp manifest schema:

```yaml
schemaVersion: "1.0"
name: {project-name}-docs
version: 1.0.0
description: "Documentation index for {project-name}"
instructions: |
  ALWAYS read relevant documentation before writing or modifying code.
  ALWAYS use search_docs when the user asks a question about the project.
  ALWAYS use get_applicable_docs before editing a file to check for applicable standards or conventions.
  NEVER guess at project conventions — search the docs first.

  Decision tree:
  - Need docs for a specific file? → get_applicable_docs
  - Looking for a topic or keyword? → search_docs
  - Want to see what's documented? → get_doc_tree

resources:
  - name: root_readme
    uri: ../README.md
    description: "Project overview and getting started"
    mimeType: text/markdown

tools:
  - name: search_docs
    title: Search Project Documentation
    description: |
      Search project documentation by keyword across titles, section headers, and content.

      USE THIS WHEN:
      - The user asks a question about the project and you need to find relevant docs
      - You need to discover what documentation exists on a topic
      - You want to search by keyword, tag, or path fragment

      DO NOT USE WHEN:
      - You already know the exact doc path (read the resource directly)
      - You need docs for a specific source file (use get_applicable_docs)
    inputSchema:
      type: object
      properties:
        query:
          type: string
          description: "Search keyword or phrase"
      required: [query]
    action: ./actions/search-docs.js
    actionHash: sha256:{hash}
    annotations:
      readOnlyHint: true

prompts:
  - name: welcome
    description: "Introduction to available documentation and tools"
```

### Resource Naming Convention

File paths are converted to resource names:
- Replace `/` with `_`
- Remove the file extension
- Lowercase everything

| File path | Resource name |
|-----------|---------------|
| `README.md` | `readme` |
| `src/api/README.md` | `src_api_readme` |
| `docs/coding-standards.md` | `docs_coding-standards` |
| `packages/auth/docs/guide.md` | `packages_auth_docs_guide` |

If two paths produce the same resource name, `-2`, `-3` suffixes are appended.

### Default Tools

| Tool | Action file | Description |
|------|-------------|-------------|
| `search_docs` | `search-docs.js` | Keyword search across titles, section headers, summaries, tags, and paths |
| `get_applicable_docs` | `get-applicable-docs.js` | Given a source file path, returns all applicable documentation (parent READMEs, scope-matched docs, global docs) |
| `get_doc_tree` | `get-doc-tree.js` | Filterable documentation tree with coverage status. Supports `root`, `maxDepth`, and `undocumentedOnly` parameters |
