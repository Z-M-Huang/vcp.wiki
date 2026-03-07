# Dev Buddy Chatroom

## What is the Chatroom?

The chatroom is a **standalone orchestration skill** for multi-model deliberation. It sends a topic to N configured AI models for critique, iterates until consensus or max rounds, then presents a synthesis to the user.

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

The chatroom follows a 7-step flow:

1. **Parse topic** — Extract the deliberation topic from the user's message
2. **Load config** — Read `~/.vcp/dev-buddy-chatroom.json`, validate participants and presets
3. **Formulate draft** — Claude writes an initial approach/design/analysis
4. **Fan out** — Send the draft to all configured participants in parallel
5. **Collect** — Gather responses from all participants (noting any failures)
6. **Evaluate consensus** — Check for AGREE/DISAGREE; if disagreement and rounds remain, update draft and repeat from step 4
7. **Present** — Show the complete deliberation history and final synthesis

### Participant Types

Participants can be any preset type supported by Dev Buddy:

| Type | How It Runs |
|------|------------|
| **Subscription** | Claude Code subagent (Task tool) — runs in-process |
| **API** | One-shot runner → API task runner — spawns external process |
| **CLI** | One-shot runner → CLI tool (e.g., Codex) — spawns external process |

All participants run in parallel within each round.

## Configuration

The chatroom is configured via `~/.vcp/dev-buddy-chatroom.json`. Use `/dev-buddy-config` to manage it through the web portal's Chatroom tab.

```json
{
  "participants": [
    { "preset": "MiniMax-API", "model": "MiniMax-M2.5" },
    { "preset": "Qwen-API", "model": "qwen3.5-plus" },
    { "preset": "Kimi-API", "model": "kimi-k2.5" }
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

See [[Dev Buddy Configuration|Dev-Buddy-Configuration]] for full config details and the web portal.

## Deliberation Rounds

Each round follows this pattern:

1. Claude presents a draft (or updated draft based on prior feedback)
2. All participants receive the draft with a deliberation prompt
3. Each participant responds with **AGREE** or **DISAGREE** at the start, followed by analysis
4. If all agree → consensus reached, proceed to synthesis
5. If any disagree and rounds remain → Claude updates the draft and starts the next round
6. If max rounds reached → proceed to synthesis regardless

### Consensus Detection

The chatroom looks for explicit **AGREE** or **DISAGREE** statements at the start of each response. If ambiguous, overall sentiment is interpreted.

### Round Prompts

**Round 1** asks participants to:
- State AGREE or DISAGREE clearly
- Identify strengths
- Identify gaps or improvements
- Propose alternatives if they disagree

**Subsequent rounds** include the conversation history and ask whether the updated approach addresses prior concerns.

## Error Handling

| Scenario | Behavior |
|----------|----------|
| No config file | Error — suggests `/dev-buddy-config` |
| 0 participants | Error — requires at least 1 participant to execute |
| Preset not found | Error — reports which preset is missing |
| Model not in preset | Error — lists available models for that preset |
| Participant timeout | Notes timeout, continues with other responses |
| Participant error | Notes error, continues with other responses |
| All participants failed | Reports all failures, suggests checking preset configs |

Failed or timed-out participants do not block the deliberation — the chatroom continues with whatever responses were collected.

## Differences from Pipelines

| Aspect | Chatroom | Pipelines |
|--------|----------|-----------|
| **Orchestration** | Self-managed deliberation loop | Pipeline-driver state machine |
| **Task tracking** | None — no TaskCreate/TaskUpdate | Full task infrastructure with `blockedBy` dependencies |
| **Agent teams** | None — standalone skill | Team-based execution with named agents |
| **Output** | Conversational synthesis | Structured artifacts (user stories, plans, reviews) |
| **Rounds** | Multi-round consensus seeking | Stage-based sequential/parallel execution |
| **Purpose** | Ideation, design discussion, plan validation | Feature implementation, bug fixing |
