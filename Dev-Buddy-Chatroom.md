# Dev Buddy Chatroom (PK Stage)

## What is the Chatroom?

The chatroom is a **standalone orchestration skill** for multi-AI competitive debate. It sends a topic to all configured AI participants + Claude simultaneously, synthesizes the best approach, then iterates until consensus or max rounds.

Unlike the feature and bug-fix pipelines, the chatroom manages its own multi-round deliberation loop directly — no pipeline-driver, no task infrastructure, no staged execution.

**Use cases:**
- Architecture and design decisions
- Trade-off analysis across approaches
- Getting diverse perspectives on technical strategy
- Validating plans before implementation

## Usage

```
/dev-buddy-chatroom <topic>
```

### Examples

```
/dev-buddy-chatroom How should we architect a caching layer for the API?
/dev-buddy-chatroom Design a retry strategy for the payment service
/dev-buddy-chatroom What's the best approach for migrating from REST to GraphQL?
```

## How It Works

The chatroom follows a 6-step flow:

1. **Parse & Load Config** — Extract topic, load `~/.vcp/dev-buddy-chatroom.json`, validate participants against presets, generate session ID
2. **Opening Round (Fan-Out)** — Dispatch topic to all participants in parallel + Claude generates its own position inline
3. **Collect Responses** — Poll each participant's response **one at a time** sequentially (noting any failures)
4. **Synthesize & Check Consensus** — Combine best ideas, check for AGREE/DISAGREE/PARTIAL keywords
5. **Subsequent Rounds** — If disagreement remains, refine synthesis and repeat fan-out (back to step 2 pattern)
6. **Present Results & Cleanup** — Show final synthesis with participant positions, clean up session files

### Claude as Participant

Claude is **always a participant** in the debate. While external participants are dispatched as background tasks, Claude generates its own opening position inline during the fan-out step. This means every debate has at least Claude's analysis plus external responses.

### Participant Types

Participants can be any preset type supported by Dev Buddy:

| Type | How It Runs |
|------|------------|
| **Subscription** | Claude Code subagent (Task tool) — runs in-process |
| **API** | One-shot runner → API task runner — spawns external process |
| **CLI** | One-shot runner → CLI tool (e.g., Codex) — spawns external process |

All participants are **launched** in parallel within each round. However, responses are **collected sequentially** — one participant at a time — due to a Claude Code limitation (see [Response Collection](#response-collection) below).

## Session Management

Each chatroom session generates a unique session ID: `{PROJHASH}-{timestamp}-{random}`, where:
- `{PROJHASH}` — first 8 chars of SHA-256 hash of the project directory
- `{timestamp}` — `Date.now()` at session start
- `{random}` — 4 hex chars from `crypto.randomBytes(2)`

Participants are assigned zero-based indices (`p0`, `p1`, `p2`, ...).

### Output ID Mechanism

API/CLI participant results are captured via the `--output-id` flag on `one-shot-runner.ts`. Each dispatch gets a unique output ID:

```
cr-{SESSION_ID}-p{index}-r{round}
```

The one-shot runner writes result JSON to `{TMPDIR}/.vcp/oneshot/{output-id}.json` using `O_CREAT | O_EXCL | O_WRONLY` with mode `0o600` — ensuring atomic, non-clobbering, permission-safe file creation.

### Heredoc Delimiter Safety

Each dispatch round generates a random heredoc delimiter (`VCPTASK_{8-hex-chars}`) to prevent injection from task content. A fixed delimiter like `TASK_EOF` would break if the prompt text contained the same string.

## Response Collection

**Responses must be polled one at a time.** Claude Code cascades `TaskOutput` failures to all sibling tool calls in the same message ("Sibling tool call errored"). If multiple `TaskOutput` calls are made in a single message and one fails, all fail.

The chatroom uses a two-phase retrieval pattern for API/CLI participants:

1. **Wait for completion** — Call `TaskOutput(task_id, block: true, timeout: ...)` with the preset's timeout (not the default 30s)
2. **Read the output file** — Read `{TMPDIR}/.vcp/oneshot/cr-{SESSION_ID}-p{i}-r{round}.json` for the actual result

**Fallback:** If `TaskOutput` itself errors (e.g., task already cleaned up), the output file is read directly — the task may have already completed and written its result.

Subscription participants don't need polling — their results are returned directly by the Task tool.

### CLI Output Normalization

CLI tools (e.g., Codex) may emit ANSI escape sequences, banners, and progress output alongside the actual response. The chatroom strips ANSI sequences using the pattern `/\x1b\[[0-9;]*[a-zA-Z]/g` and searches for consensus keywords **anywhere** in the response, not just at the start.

### Quorum Rule

The chatroom needs at least **1 external response + Claude's own** to proceed. If ALL external participants fail, it reports the error and stops.

## Configuration

The chatroom is configured via `~/.vcp/dev-buddy-chatroom.json`. Use the `/dev-buddy-config` web portal (Chatroom tab) or edit the file manually.

```json
{
  "participants": [
    { "preset": "minimax", "model": "MiniMax-M2.5" },
    { "preset": "Bailian", "model": "qwen3.5-plus" },
    { "preset": "Bailian", "model": "kimi-k2.5" }
  ],
  "max_rounds": 3
}
```

### Fields

| Field | Type | Required | Default | Constraints |
|-------|------|----------|---------|-------------|
| `participants` | array | yes | `[]` | 0–10 objects |
| `max_rounds` | integer | yes | `3` | 1–10 |

### Participant Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `preset` | string | yes | Name of an AI preset from `~/.vcp/ai-presets.json` |
| `model` | string | yes | Model identifier (must match `/^[a-zA-Z0-9._-]+$/`) |

CLI presets used as chatroom participants must have `one_shot_args_template` configured.

See [[Dev Buddy Configuration|Dev-Buddy-Configuration]] for full config details and [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]] for preset setup.

## Deliberation Rounds

Each round follows this pattern:

1. Claude presents a synthesis (or generates its own analysis in Round 1)
2. All participants receive the topic/synthesis with a deliberation prompt
3. Each participant responds with **AGREE**, **DISAGREE**, or **PARTIAL**, followed by analysis
4. If all agree → consensus reached, proceed to results
5. If any disagree and rounds remain → Claude refines the synthesis and starts the next round
6. If max rounds reached → proceed to results regardless

### Consensus Detection

The chatroom searches for consensus keywords **anywhere** in each response (not just at the start):

- **AGREE** — participant accepts the synthesis
- **DISAGREE: `<reason>`** — participant rejects with specific reason
- **PARTIAL: `<accepted>` / `<contested>`** — partial agreement

If no keyword is found, overall sentiment is interpreted to classify as agree/disagree/partial.

### Round Prompts

**Round 1** asks participants to provide their analysis, recommendations, and reasoning on the topic.

**Subsequent rounds** include the original topic, debate history summary, current synthesis, and ask participants to respond with AGREE/DISAGREE/PARTIAL.

## Error Handling

| Scenario | Behavior |
|----------|----------|
| No config file | Error — suggests editing `~/.vcp/dev-buddy-chatroom.json` |
| 0 participants | Error — requires at least 1 participant |
| Config validation fails | Reports the specific error |
| Preset not found | Error — reports which preset is missing |
| Model not in preset | Error — lists available models for that preset |
| Participant timeout | Notes timeout, continues with other responses |
| Participant error | Notes error, continues with other responses |
| All participants failed | Reports all failures (quorum not met) |

Failed or timed-out participants do not block the deliberation — the chatroom continues with whatever responses were collected, as long as the quorum rule is met.

## Known Limitations

1. **Participant repo mutation:** The chatroom does not pass `--allowed-tools` to participants, so API participants retain full tool access (Write/Edit/Bash) and CLI participants have full native shell access (e.g., Codex `--full-auto`). This is prompt-level enforcement only. In contrast, Ralph loop stages structurally restrict API executors via `--allowed-tools`.

2. **CLI output noise:** CLI tools may emit banners, ANSI sequences, progress output, or debug text alongside the actual response. The chatroom strips ANSI and searches for consensus keywords anywhere in the response, but noisy output may still confuse synthesis.

3. **Web portal:** Configuration is available via `/dev-buddy-config` web portal (Chatroom tab) or manual editing of `~/.vcp/dev-buddy-chatroom.json`.

## Differences from the Ralph Loop

| Aspect | Chatroom | Ralph Loop |
|--------|----------|------------|
| **Orchestration** | Self-managed deliberation loop | Ralph orchestrator with 2 nested loops (build inner, UAT outer) |
| **Task tracking** | None — no TaskCreate/TaskUpdate | Full task infrastructure with `blockedBy` dependencies |
| **Tool enforcement** | None — participants have full access | `--allowed-tools` structural enforcement for API executors |
| **Output** | Conversational synthesis | Structured artifacts (plan files, unit plans, reviews) |
| **Rounds** | Multi-round consensus seeking | Stage-based execution with loop-back on failure |
| **Purpose** | Ideation, design discussion, plan validation | Feature implementation, bug fixing |
