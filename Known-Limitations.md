# Known Limitations

## Security Gate

### Regex cannot do taint tracking

The security gate uses regex pattern matching. It checks the content of individual tool calls but cannot follow data flow across variables.

**Example it misses:** A SQL query built in a variable on line 10, then passed to `.query()` on line 50. The regex sees `.query(variable)` but doesn't know the variable contains concatenated SQL.

**Mitigation:** Use `/vcp-audit` or `/vcp-pre-commit-review` for AI-driven analysis that can trace data flow.

### Bash obfuscation via uncommon techniques

The Bash obfuscation check (CWE-116) catches decode-to-execution patterns:
- Base64/xxd decoded content piped to sh/bash
- `sh -c` combined with decode subshells
- `$SHELL` with decoded input

**What it misses:**
- `python -c "..."` with encoded payloads
- `perl -e "..."` with encoded payloads
- Variable indirection (`${!var}`)
- `$'\x...'` hex escaping
- Multi-stage obfuscation across multiple commands

### Prisma tagged templates intentionally not flagged

Prisma's `$queryRaw` with tagged template literals is parameterized and safe. Only `$queryRawUnsafe()` and `$executeRawUnsafe()` with parentheses are flagged. This is by design, not a limitation.

## Standards

### Fetched from mutable main branch

By default, skills fetch standards from `https://raw.githubusercontent.com/.../main/...`, which is mutable. A force-push or repository compromise could change what all users receive.

**Mitigation:** At v1.0, standards will be pinned to tagged releases. Organizations using custom rule repositories (`~/.vcp/config.json` → `standards_url`) can point to tagged releases or internal mirrors for stability.

**Current risk:** Low — the repository is maintained by the VCP author, and force-pushes to main are not part of the workflow.

## Hooks

### SessionStart hook may not inject context

Three upstream Claude Code bugs may prevent the SessionStart hook's output from being injected into the model context:

| Bug | Impact |
|-----|--------|
| [#10373](https://github.com/anthropics/claude-code/issues/10373) | Hook output silently dropped for new sessions |
| [#11509](https://github.com/anthropics/claude-code/issues/11509) | Plugin hooks not discovered when installed from local path |
| [#12151](https://github.com/anthropics/claude-code/issues/12151) | Plugin hook stdout silently dropped even when discovered |

**Mitigation:** Run `/vcp-context` manually to inject rules. This skill bypasses all three bugs because skills use a different execution path than hooks.

## Skills

### AI-driven analysis is non-deterministic

Scanning skills use AI analysis, not static rules. The same code may produce slightly different findings across runs. This is inherent to AI-driven analysis — the AI may notice different patterns depending on context.

**Mitigation:** Use `/vcp-pre-commit-review` as a gate — its PASS/BLOCK verdict provides a clear go/no-go decision. Run it multiple times if you want higher confidence.

### Skills require Bun for config resolution

All scanning skills call `resolve-config.ts` via Bash, which requires Bun. If Bun is not installed, the Bash command will fail and the skill will not be able to resolve the project configuration.

### pluginRoot is a repo-controlled execution path

The `pluginRoot` field in `.vcp/config.json` is committed to the repository. A malicious PR could theoretically change it to redirect execution to unintended scripts.

**Mitigations applied:**
1. Skills validate `pluginRoot` is an absolute path under `~/.claude/`
2. Skills reject paths containing shell metacharacters
3. Skills verify the marker file `lib/vcp-context-core.ts` exists at the path
4. Shell commands use double-quoted arguments

## Configuration

### No auto-detection fallback for scanning skills

Before Issue #34, scanning skills would auto-detect scopes if `.vcp/config.json` was missing. Now they require `.vcp/config.json` with a `pluginRoot` field. This is a deliberate "fail fast" design — unclear configuration should surface immediately rather than silently degrading.

### pluginRoot differs per machine

The `pluginRoot` field contains an absolute path that differs between machines. While `.vcp/config.json` should be committed to version control, the `pluginRoot` value will need to be updated per machine by running `/vcp-init`.

## Dev Buddy

### Subscription executors cannot be structurally restricted to read-only tools

Subscription executors run via the Claude Code Agent tool (in-process subagent). The Agent tool does not support `--allowed-tools` filtering, so read-only stages (discovery, requirements, decomposition, code review) rely on prompt-level enforcement for subscription executors.

**Mitigation:** API executors dispatched via `api-task-runner.ts` ARE structurally restricted via `--allowed-tools`. Use API executors for stages where tool restriction is critical.

### CLI executors have full native access

CLI executors (e.g., Codex `--full-auto`) run as external processes with full shell access. There is no structural mechanism to restrict their tools.

**Mitigation:** Prompt-level enforcement only. Use CLI executors for trusted tools in non-sensitive stages.

### Stage gate hook fails open

The `ralph-stage-gate.ts` hook allows actions when no plan file, no status, or unparseable input is found. This means:
- Stale plan files from previous runs may block standalone stage skills
- If the plan file is corrupted, the hook silently allows everything

**Mitigation:** Delete stale `ralph-*.md` plan files from `.vcp/plan/` when starting fresh work. The hook is designed to fail open to avoid blocking unrelated work.

### `--allowed-tools` only enforces for API executors

The `--allowed-tools` flag is passed to `api-task-runner.ts` which structurally filters tool calls. Subscription executors and CLI executors are not covered.

**Mitigation:** For maximum enforcement, use API executors for all stages. Subscription and CLI executors rely on prompt-level tool guidance in stage definitions.

### Mechanical failure context: may contain sensitive output

On a non-zero exit from dispatch or backpressure, the build-loop runner captures stdout+stderr head+tail excerpts (≤1000 chars each) and carries them in-memory into the next attempt's dispatch prompt as a `--- PRIOR MECHANICAL FAILURE ---` block. Excerpts are passed **verbatim** — there is no redaction. If a build tool echoes a bearer token, JWT, PEM private key, DSN URI, or environment-variable value to stdout/stderr, that value is interpolated into the next attempt's prompt.

**Mitigation:** configure build tools to avoid echoing secrets. The excerpt is not persisted to disk (lives only inside `runSingleUnit` for the duration of retries), so it is not a long-term sensitive-file concern — but it is sent to whichever executor processes the retry.

### Mechanical failure context: does not survive process restart

The mechanical excerpt flows via an in-memory `previousAttempt` variable inside `runSingleUnit`'s retry loop. If the process is killed mid-unit and restarted, the next invocation's first attempt is effectively "pristine" — there is no `--- PRIOR MECHANICAL FAILURE ---` block even though the prior run failed. Review feedback, which persists via the unit-file `<!-- RUNNER_TAIL_START -->` tail, does survive.

**Mitigation:** documented trade-off. If a process crash interrupts the retry loop, rerun `build-loop-runner.ts --unit N`; the attempt counter in the tail still increments and the max-attempts budget is respected, but the first post-restart attempt lacks diagnostic excerpts until it runs and fails again.

### Mechanical failure context: head+tail may miss middle-of-stream failures

Tools that dump 50KB of setup output before the real error may have the actual failure line fall between the 1000-char head and 1000-char tail slices. The dispatch prompt will include banners and summaries but lose the critical middle.

**Mitigation:** documented trade-off. Workarounds: (a) reduce test runner verbosity so the real error is near either edge, (b) pipe through a filter that extracts `error:` / `FAIL` lines before the runner captures.

### Claude Code TaskOutput sibling cascade

When multiple `TaskOutput` calls are made in the same message, if one fails (timeout, task not found, etc.), Claude Code cascades the failure to all other `TaskOutput` calls in that message with "Sibling tool call errored". This affects the chatroom and any workflow that polls multiple background tasks.

**Mitigation:** The chatroom skill polls participants **one at a time** (one `TaskOutput` per message turn). API/CLI task results are written to output files (`/tmp/.vcp/oneshot/<id>.json`), so even if `TaskOutput` fails, the result can be read from the file directly.

## Platform

### Windows path handling

VCP runs on Windows via WSL or native Bun. The `pluginRoot` validation accepts both `/` and `\` path separators and checks for `/.claude/` or `\.claude\`. However, edge cases with mixed path separators in Windows environments may exist.

### No support for non-Claude tools (yet)

VCP currently targets Claude Code only. Support for OpenAI Codex CLI ([#19](https://github.com/Z-M-Huang/vcp/issues/19)) and Google Gemini CLI ([#20](https://github.com/Z-M-Huang/vcp/issues/20)) is planned but not yet implemented.
