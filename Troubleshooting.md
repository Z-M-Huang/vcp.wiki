# Troubleshooting

Common errors and how to fix them.

## VCP Issues

### "Run /vcp-init first"

**Symptoms:** A VCP skill says to run `/vcp-init` and stops.

**Cause:** The skill requires `.vcp/config.json` with a valid `pluginRoot` field.

**Fix:**
```
/vcp-init
```

If you already have `.vcp/config.json` but it's missing `pluginRoot`, running `/vcp-init` again patches it in without changing your other settings.

### Security Gate Blocks Legitimate Code

**Symptoms:** The security gate blocks a Write/Edit/Bash call with a CWE warning, but the code is safe.

**Cause:** The security gate uses regex pattern matching. It can produce false positives — for example, a variable named `password` in a test file might trigger CWE-798 (hardcoded secret).

**Fix options:**
1. **Restructure the code** to avoid the pattern (preferred)
2. **Add a CWE ignore** if the pattern is genuinely not applicable:
   ```
   /vcp-config ignore CWE-798
   ```
3. **Report the false positive** as a [GitHub issue](https://github.com/Z-M-Huang/vcp/issues) to improve the pattern

### Context Not Injected at Session Start

**Symptoms:** The AI writes code that ignores VCP rules despite the plugin being installed.

**Cause:** Known upstream Claude Code bugs can prevent the SessionStart hook output from reaching the model context (see [[Known Limitations]]).

**Fix:**
```
/vcp-context
```

This manually injects the rules. It works reliably because skills use a different execution path than hooks.

### "pluginRoot" Validation Fails

**Symptoms:** Skills report that `pluginRoot` is invalid.

**Cause:** The `pluginRoot` path must:
- Be an absolute path
- Contain `/.claude/` (or `\.claude\` on Windows)
- Not contain shell metacharacters
- Contain the marker file `lib/vcp-context-core.ts`

**Fix:** Run `/vcp-init` to re-detect and set the correct path. The path changes if the plugin is reinstalled or updated.

### Audit Shows No Standards

**Symptoms:** `/vcp-audit` reports 0 standards loaded.

**Cause:** The standards manifest fetch failed (no internet, custom URL unreachable). Note that core standards with `applies: "always"` still load even with all scopes disabled — zero standards typically means a fetch failure.

**Fix:**
1. Check your internet connection
2. Verify the `standards_url` in `~/.vcp/config.json` is accessible:
   ```
   /vcp-config global show
   ```
3. Verify at least one scope is enabled:
   ```
   /vcp-config show
   ```

---

## Dev Buddy Issues

### Pipeline Stuck — No Progress

**Symptoms:** The pipeline doesn't advance to the next stage.

**Diagnosis:**
1. Check task state:
   ```
   Read .vcp/task/pipeline-tasks.json to see task IDs and current state
   ```
2. Look for the most recent artifact file — it tells you which stage completed last
3. Check if a review returned `needs_changes` and the fix cycle is running

**Fix options:**
- **Wait** — Fix cycles run automatically
- **Reset the pipeline:**
  ```bash
  bun "${CLAUDE_PLUGIN_ROOT}/scripts/orchestrator.ts" reset --cwd "${CLAUDE_PROJECT_DIR}"
  ```
- **Delete and restart:**
  ```bash
  rm -rf .vcp/task/
  ```
  Then run the pipeline command again.

### "Team not found" or TaskList Fails

**Symptoms:** Errors about missing team or task tools not available.

**Cause:** The pipeline team was cleaned up or never created successfully.

**Fix:** Start a fresh pipeline run. The orchestrator creates a new team automatically. If it persists, delete `.vcp/task/` first.

### API Preset Timeout

**Symptoms:** An API stage fails with a timeout error.

**Cause:** The task exceeded `timeout_ms` (default 5 minutes for API, 20 minutes for CLI).

**Fix options:**
1. **Increase the timeout** — In the web portal, edit the preset and set a longer Task Timeout
2. **Use a faster model** — Switch to a smaller/faster model for that stage
3. **Simplify the task** — Break a large feature into smaller pieces

### CLI Preset "Command Not Found"

**Symptoms:** A CLI stage fails because the command binary isn't found.

**Cause:** The CLI tool isn't installed or isn't on `$PATH`.

**Fix:**
1. Verify the tool is installed: `which codex`
2. If using Docker, ensure the tool is installed inside the container
3. In the web portal, click **Test Command** on the CLI preset to verify
4. Check that your shell profile exports the tool's path

### API Preset "Model Not Found" or Authentication Error

**Symptoms:** API test or stage fails with a 401/404 error.

**Cause:** Wrong API key, wrong model name, or wrong base URL.

**Fix:**
1. **Verify the API key** — In the web portal, click Reveal on the preset to check the full key
2. **Check model names** — Model names are case-sensitive and must match the provider's API exactly (e.g., `MiniMax-M2.5`, not `minimax-m2.5`)
3. **Check the base URL** — The portal strips trailing `/v1` when saving (the runner adds it back automatically). If a saved URL looks wrong, this is expected behavior
4. **Test connectivity** — In the web portal, click Test on the preset to see per-model results

### RCA Analysts Disagree

**Symptoms:** The bug-fix pipeline asks you to choose between conflicting diagnoses.

This is normal. When RCA agents identify different root causes, the orchestrator asks you to decide:
- **Select one diagnosis** — If you know which is correct
- **"All may be contributing factors"** — If both might be valid

Your choice determines the fix plan.

### Review Validator Blocks a Review

**Symptoms:** A review is blocked by the `review-validator.ts` hook.

**Cause:** The validator checks several conditions:
- Reviewer output didn't verify all acceptance criteria
- Reviewer approved with unimplemented ACs
- Output file is missing or unreadable
- Phased-review schema is invalid
- CLI/Codex review didn't actually run `cli-executor.ts` or lacks `_codex_verification`

This is working as intended. The reviewer will retry with a more complete analysis.

### Pipeline Config Changed Between Runs

**Symptoms:** The orchestrator warns about config drift when resuming.

**Cause:** You edited `~/.vcp/dev-buddy.json` between pipeline runs. The orchestrator compares the current config hash against the hash stored in `pipeline-tasks.json`.

**Options:**
- **Continue with old config** — Resume using the config that started the pipeline
- **Restart fresh** — Start over with the new config (loses progress)

---

## Debug Mode

Turn on verbose logging:

```
/vcp-config global set debug true
```

VCP hooks write to `.vcp/vcp.log` and Dev Buddy writes to `.vcp/dev-buddy.log` in your project root. VCP hook logs record:
- What files they checked
- What patterns matched
- What decisions they made (allow/block)

For API task runner debugging (in `.vcp/dev-buddy.log`), entries include:
- Session environment (with masked API keys)
- Protocol and model configuration
- Full system prompt
- Full task text

Turn it off when done:
```
/vcp-config global set debug false
```

---

## Reading Diagnostic Files

### `.vcp/task/pipeline-tasks.json`

The pipeline state file. Key fields:

```json
{
  "team_name": "pipeline-myproject-a1b2c3",    // Active team name
  "pipeline_type": "feature-implement",         // Pipeline type
  "config_hash": "sha256...",                   // For resume drift detection
  "resolved_config": { ... },                   // Full config snapshot
  "stages": [
    {
      "type": "plan-review",
      "task_id": "task-abc-123",                // Claude Code task ID
      "current_version": 2,                     // v2 = after one fix cycle
      "output_file": "plan-review-...-v2.json"  // Current artifact file
    }
  ]
}
```

### Review Artifacts (`*-v{V}.json`)

**Plan review** files contain:

```json
{
  "status": "needs_changes",
  "summary": "Missing error handling in...",
  "issues": [{ "severity": "high", ... }],
  "requirements_coverage": {
    "mapping": [{ "ac_id": "AC-1", "steps": ["step-1", "step-3"] }],
    "missing": ["AC-4"]
  }
}
```

**Code review** files contain:

```json
{
  "status": "approved",
  "summary": "All acceptance criteria verified.",
  "issues": [],
  "acceptance_criteria_verification": {
    "details": [{ "ac_id": "AC-1", "status": "IMPLEMENTED", "evidence": "..." }]
  }
}
```

Version numbers (`v1`, `v2`, ...) show the review history. All versions are preserved.

### RCA Artifacts (`rca-*-v{V}.json`)

```json
{
  "root_cause": {
    "summary": "The email regex rejects plus signs...",
    "root_file": "src/validators/email.ts",
    "confidence": "high",
    "category": "missing_validation"
  },
  "impact_analysis": { ... },
  "recommended_approach": "..."
}
```

---

## Emergency Recovery

If everything is broken:

1. **Delete pipeline state:**
   ```bash
   rm -rf .vcp/task/
   ```

2. **Verify VCP config:**
   ```
   /vcp-config show
   ```

3. **Verify Dev Buddy config:**
   ```
   /dev-buddy-manage-presets list
   ```

4. **Re-run from scratch:**
   ```
   /dev-buddy-feature-implement <your description>
   ```

The pipeline creates fresh state on every new run. Deleting `.vcp/task/` is always safe — it only contains ephemeral pipeline artifacts.

---

## See Also

- [[FAQ]] — Common questions and answers
- [[Known Limitations]] — What VCP and Dev Buddy can't do
- [[Running Your First Pipeline]] — Normal pipeline flow
- [[How Configuration Works]] — Understanding config effects
