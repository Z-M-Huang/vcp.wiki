# MCP Doc Quick Start

## What is MCP Doc?

MCP Doc is a Claude Code plugin that indexes your project's existing documentation and serves it through an MCP server powered by [git-doc-mcp](https://github.com/Z-M-Huang/git-doc-mcp). It scans for READMEs, architecture docs, ADRs, and other markdown files, then creates a searchable manifest so AI assistants can find, search, and read your docs without manual file hunting.

Key capabilities:
- **Documentation indexing** — scans your project and creates `.mcp/manifest.yml` with resource entries for every doc file
- **Embedded search tools** — generates `search_docs`, `get_applicable_docs`, and `get_doc_tree` tools with embedded indexes
- **Coverage analysis** — identifies undocumented directories with prioritized recommendations
- **AI-written READMEs** — generates structured documentation for undocumented areas with sequential review
- **Custom tools** — create project-specific MCP tools that filter docs by tags, scope, team, or custom logic

## Prerequisites

- **[Claude Code](https://code.claude.com/)** — Anthropic's CLI for Claude
- **[git-doc-mcp](https://github.com/Z-M-Huang/git-doc-mcp)** v0.2.2+ — the MCP server that serves the manifest (installed automatically via `npx` when the server starts). Requires Node.js >= 20.11.0.

## Step 1: Install the Plugin

```bash
# 1. Add the VCP marketplace (if not already added)
/plugin marketplace add Z-M-Huang/vcp

# 2. Install the MCP Doc plugin
/plugin install vcp@mcp-doc
```

## Step 2: Initialize

Run the initialization skill to scan your project and create the manifest:

```
/mcp-doc-init
```

The init process will:
1. Scan your project for documentation files (`*.md`, `*.rst`, prioritized files like READMEs and ADRs)
2. Exclude build artifacts and dependencies automatically (node_modules, dist, __pycache__, etc.)
3. Present a summary of what was found and ask for your project name
4. Generate `.mcp/manifest.yml` with resource entries for each doc file
5. Generate action scripts in `.mcp/actions/` with embedded search indexes
6. Create or update `.mcp.json` with the git-doc-mcp server entry

After initialization, your project will have:

```
your-project/
├── .mcp/
│   ├── manifest.yml          # git-doc-mcp manifest
│   └── actions/
│       ├── search-docs.js    # Keyword + section-level search
│       ├── get-doc-tree.js   # Filterable documentation tree
│       └── get-applicable-docs.js  # Path -> relevant docs lookup
└── .mcp.json                 # MCP server config
```

For large projects (50+ doc files), the init skill will ask how you want to scope the scan — you can index everything, specify include roots, or filter by CODEOWNERS.

## Step 3: Generate Docs for Undocumented Directories

Check coverage and generate documentation where it is missing:

```
# See what directories lack documentation
/mcp-doc-scan

# Generate a README for a specific directory
/mcp-doc-generate src/api

# Generate READMEs for all undocumented directories (with sequential review)
/mcp-doc-generate all
```

Each generated README is presented for your review before being written. You can accept, edit, or skip each one.

## Step 4: Verify

After initialization, verify the MCP server works:

1. **Restart Claude Code** (or restart the MCP server) so it picks up the new `.mcp.json` entry
2. **Test the search tool** — ask the AI to search your docs:
   ```
   Search my project docs for "authentication"
   ```
3. **Test path lookup** — ask which docs apply to a file:
   ```
   What documentation applies to src/api/routes/users.ts?
   ```
4. **Test the doc tree** — ask for coverage status:
   ```
   Show me the documentation tree for this project
   ```

If the tools are working, the AI will return results from your indexed documentation.

## What's Next

- **[[MCP Doc Skills Reference|MCP-Doc-Skills-Reference]]** — detailed documentation for all 5 skills with arguments, output formats, and examples
- Run `/mcp-doc-sync` after adding or changing documentation files to keep the manifest current
- Run `/mcp-doc-add-tool` to create custom MCP tools tailored to your project (filter by tags, scope, team, etc.)
