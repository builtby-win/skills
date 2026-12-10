---
name: orchestrate
description: >
  Orchestrate, manage, coordinate, or supervise other AI coding agents (such as OMP, Claude, Codex,
  Gemini, OpenCode, Cursor, Pi, Agy, etc.) using whichever terminal multiplexer is currently running
  (Rex, Herdr, Orca, or tmux). Use when the user asks to "orchestrate", "manage", "delegate",
  "supervise", "coordinate other agents", "run an agent in rex/herdr/tmux", or pair-program across
  multiple agents.
---

# Agent Orchestration (Runtime-Aware)

Use this skill to spawn, coordinate, and supervise secondary AI coding agents in whichever terminal multiplexer is currently active: **Rex**, **Herdr**, **Orca**, or **tmux**.

---

## Default: Supervisor + Cheap Workers

For substantial implementation, prefer a supervising primary agent with inexpensive implementation workers in dedicated unfocused tabs/windows. The user's preferred worker is **Spark 1.3** when available; honor any model they explicitly request instead. The supervisor owns interpretation, architecture, integration, and final verification—not the bulk of implementation.

1. **Scope before dispatch.** Inspect the current code and uncommitted changes. Divide the full request into independently runnable slices, with explicit file ownership, shared interfaces, dependencies, edge cases, and observable acceptance criteria. Keep trivial edits inline rather than paying orchestration overhead.
2. **Fan out independent slices together.** Give each worker its own labeled, unfocused tab or window. Serialize only a genuine dependency, such as a shared interface that must exist before its consumer can be implemented.
3. **Keep supervision lightweight.** The primary can supervise workers directly. For several substantial tracks, it may delegate one track supervisor per worker; each track supervisor launches the cheap worker, reads its result, requests corrections, and returns a concise handoff. Do not build layers of supervisors for small jobs.
4. **Make every assignment self-contained.** Include the goal, exact target files, required behavior, non-goals, shared contracts, user-owned changes to preserve, and acceptance criteria. Tell editing workers to **skip tests, builds, lint, and formatters**, and not to commit unless explicitly requested. Workers may write meaningful behavioral tests; the primary runs them.
5. **Supervise to completion, not just launch.** Inspect each worker's output and changed artifacts. A worker saying "done" is not proof. If it leaves required work unfinished, narrows the scope, or implements only a visual approximation, send a focused corrective prompt to the same worker. Do not silently take over substantial implementation.
6. **Integrate and verify centrally.** After all workers in a phase settle, the primary runs formatting and relevant gates once across their combined changes, then exercises the actual changed surface. Fix failures through focused worker corrections and re-verify before advancing. State any native/runtime validation that could not actually be performed.
7. **Stay accountable while the user is away.** An overnight request is permission to continue through implementation, corrections, integration, and verification—not permission to stop after dispatch or a phase summary. Stop only at a verified deliverable or a concrete blocker requiring the user.

### Optional Repo Config

If the repository contains `.orchestrate.json` (or an orchestration section in `AGENTS.md`), respect its overrides (for example `backend`, default worker CLI/model, or verification commands) unless the user explicitly overrides them in the prompt.

### Selecting the Worker Model

Discover available model IDs with `omp models spark` (or the requested model's search term). Pass the model explicitly to the worker process; do not change the supervisor's model or global settings.

For example, when `omp` and that exact provider/model are available:

```bash
omp --model muse-code/muse-spark-1.3 --thinking high
```

Use the discovered provider/model ID rather than assuming this example is installed. If the requested cheap model is unavailable or fails authentication, report the concrete failure; do not silently substitute an expensive model.

> [!IMPORTANT]
> **TAB/WINDOW ISOLATION RULE**:
> Always launch orchestrated agents in a **new unfocused tab or window** in the active multiplexer.
> **NEVER split panes** in the caller's active tab/window. Pane splits narrow the user's viewport and create clutter. Dedicated tabs/windows preserve screen geometry, allow full scrollback, and cleanly isolate agent processes.

---

## Step 0: Detect the Active Backend

Unless the user explicitly requests a backend (or `.orchestrate.json` pins one), detect the currently running multiplexer in this order—**preferring the environment this session is already running inside**, then probing running daemons:

```bash
detect_backend() {
  # 1. Active session environment
  if [ -n "${REX_BLOCK:-}" ] || [ -n "${REX_SERVER:-}" ] || [ "${TERM_PROGRAM:-}" = "rex" ]; then
    command -v rex >/dev/null 2>&1 && rex whoami --json >/dev/null 2>&1 && { echo rex; return; }
  fi
  if [ -n "${HERDR_PANE_ID:-}" ]; then
    command -v herdr >/dev/null 2>&1 && herdr status >/dev/null 2>&1 && { echo herdr; return; }
  fi
  if [ -n "${ORCA_CLI_COMMAND:-}" ] || [ -n "${ORCA_TERMINAL_HANDLE:-}" ] || [ -n "${ORCA_DEV_REPO_ROOT:-}" ]; then
    echo orca; return
  fi
  if [ -n "${TMUX:-}" ]; then
    echo tmux; return
  fi

  # 2. Fallback: probe running daemons
  if command -v rex >/dev/null 2>&1 && rex whoami --json >/dev/null 2>&1; then echo rex; return; fi
  if command -v herdr >/dev/null 2>&1 && herdr status >/dev/null 2>&1; then echo herdr; return; fi
  if command -v orca >/dev/null 2>&1 && orca status --json >/dev/null 2>&1; then echo orca; return; fi
  if command -v tmux >/dev/null 2>&1 && tmux list-sessions >/dev/null 2>&1; then echo tmux; return; fi

  echo none
}
```

If `detect_backend` returns `none`:
- If `tmux` is installed, you may start a detached tmux session (`tmux new-session -d -s orchestrate -c "$PWD"`) and use the **tmux** adapter.
- Otherwise, report that no supported multiplexer (`rex`, `herdr`, `orca`, `tmux`) is running and ask the user how they want to proceed.

---

## Backend Adapters

Use the section matching the detected backend for the lifecycle: **Create unfocused tab/window → Start worker → Dispatch prompt → Inspect output → Cleanup after verification**.

### Backend A: Rex

Run `rex __internal skill` if you need flags beyond the basics below.

1. **Create a dedicated unfocused tab** in the current session:
   ```bash
   rex window new "$AGENT_NAME" -c "$PWD" --focus=false --json
   ```
   Parse the returned `window_id` and `block_id` from JSON. (If `$REX_BLOCK` is unset, run `rex whoami --json` / `rex ls --json` and pass `-s "$SESSION_ID"`.)
2. **Start the worker agent** (either pass `-- <agent-cmd>` directly to `rex window new`, or send the launch command to the block):
   ```bash
   rex send -b "$BLOCK_ID" 'omp --model muse-code/muse-spark-1.3 --thinking high'
   ```
   Confirm the agent reaches its prompt via `rex capture -b "$BLOCK_ID" --trim --unwrap`.
3. **Dispatch the assignment**:
   ```bash
   rex send -b "$BLOCK_ID" "$PROMPT"
   ```
   (For long or multiline prompts, write to a temp file or send a short instruction pointing the worker to read the prompt file.)
4. **Inspect output & process state**:
   ```bash
   rex capture -b "$BLOCK_ID" --trim --unwrap
   rex block call -b "$BLOCK_ID" process
   ```
5. **Cleanup** (only after integrated verification succeeds):
   ```bash
   rex window close "$WINDOW_ID"
   ```
   Never kill or restart the Rex server.

---

### Backend B: Herdr

1. **Identify workspace**:
   ```bash
   herdr pane layout --pane "$HERDR_PANE_ID"
   ```
   Parse `.result.layout.workspace_id`. If `$HERDR_PANE_ID` is unset, use `herdr tab list` or `herdr status`.
2. **Create a dedicated unfocused tab**:
   ```bash
   herdr tab create --workspace "$WORKSPACE_ID" --cwd "$PWD" --label "$AGENT_NAME" --no-focus
   ```
   Parse `.result.root_pane.pane_id` and `.result.tab.tab_id`.
3. **Start the subordinate agent**:
   ```bash
   herdr agent start "$NAME" --kind "$KIND" --pane "$PANE_ID" -- --model muse-code/muse-spark-1.3 --thinking high
   ```
   Supported `--kind` values: `omp`, `claude`, `codex`, `gemini`, `cursor`, `opencode`, `pi`, `agy`.
4. **Dispatch tasks & prompts**:
   ```bash
   herdr agent prompt "$NAME" 'Task description and constraints...' --wait --timeout 120000
   ```
   Issue independent prompts concurrently for parallel workers.
5. **Inspect output & state**:
   ```bash
   herdr agent read "$NAME" --source recent-unwrapped --lines 100
   herdr agent get "$NAME"
   ```
   (`--source`: `recent-unwrapped` for diffs/logs, `recent`, or `visible`.)
6. **Cleanup** (only after integrated verification succeeds):
   ```bash
   herdr tab close "$TAB_ID"
   ```
   Never run `herdr server stop`. If an agent returns `agent_blocked`, read its terminal before sending input.

---

### Backend C: Orca

1. Resolve the CLI executable: use `$ORCA_CLI_COMMAND` if set, else `orca-dev` when `$ORCA_DEV_REPO_ROOT` is set, else `orca-ide` on Linux outside Orca terminals, else `orca`.
2. Load the version-matched guide:
   ```bash
   <ORCA> skills get orca-cli
   ```
3. Use Orca's worktree/terminal commands with `--json` to spawn workers, send prompts, wait for completion, inspect output, and tear down after verification.
4. Never run `<ORCA> open` just to retry a transient failure.

---

### Backend D: tmux

Prefer `tmux-cli` when available (`command -v tmux-cli`; check `tmux-cli --help`), using `send` + `wait_idle` + `capture` for agent chat (not `execute`, which is for shell commands only). Otherwise use `tmux` directly:

1. **Create a dedicated unfocused window**:
   ```bash
   tmux new-window -d -n "$AGENT_NAME" -c "$PWD" -P -F '#{window_id} #{pane_id}'
   ```
2. **Start the worker agent** in `$PANE_ID`:
   ```bash
   tmux send-keys -t "$PANE_ID" 'omp --model muse-code/muse-spark-1.3 --thinking high' Enter
   ```
3. **Dispatch the prompt**:
   - With `tmux-cli`:
     ```bash
     tmux-cli send "$PROMPT" --pane="$PANE_ID"
     tmux-cli wait_idle --pane="$PANE_ID"
     ```
   - With raw `tmux` (for multiline prompts, load a buffer to avoid quoting issues):
     ```bash
     tmux load-buffer -b "prompt-$AGENT_NAME" "$PROMPT_FILE"
     tmux paste-buffer -b "prompt-$AGENT_NAME" -t "$PANE_ID"
     tmux send-keys -t "$PANE_ID" Enter
     ```
4. **Inspect output**:
   ```bash
   tmux-cli capture --pane="$PANE_ID"
   # or:
   tmux capture-pane -t "$PANE_ID" -p -J -S -200
   ```
5. **Cleanup** (only after integrated verification succeeds):
   ```bash
   tmux kill-window -t "$WINDOW_ID"
   ```

---

## Safety & Coordination Rules

1. **Always keep worker tabs/windows unfocused** (`--focus=false`, `--no-focus`, `tmux new-window -d`).
2. **Never split panes in the caller's active tab/window** when delegating to another agent.
3. **Parse IDs from structured output** (`--json` or tmux `-F`) rather than guessing indices or titles.
4. **Never stop or restart the host multiplexer daemon** (`rex`, `herdr`, `orca`, or `tmux` server).
5. **Inspect before retrying or answering prompts**: A timeout is not proof a worker stopped, and a blocked worker may be waiting on an approval dialog. Capture/read its pane before sending input; never duplicate an assignment into a still-running worker.
6. **Keep workers alive until verification passes** so the same worker can handle focused corrections, then clean up their tabs/windows.
