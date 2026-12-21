---
layout: post
title: "Orchestrating AI Coding Agents with Herdr: Parallel Workers and Resumable State"
description: "Turning an interactive AI coding-agent session into a single-contact Orchestrator using Herdr, isolated parallel workers, deterministic shell tooling, and resumable tasks.md state."
categories: ai
tags: [ai, open-source, devops]
---

## Talk to One Agent, Let It Run the Rest

- Juggling multiple AI CLI terminals and constantly checking which ones finished or got stuck is cumbersome.
- Just talking to one **Orchestrator** agent—and letting it spin up and manage background workers—makes life much easier.
- Built on [Herdr Desktop](https://github.com/herdrdev/herdr-app) and [herdr-core](https://github.com/herdr-sh/herdr), this setup works with all major—and even minor—interactive AI coding agents: Antigravity (agy), Claude Code (claude), Codex (codex), and other interactive CLIs.
- All templates, scripts, and setup docs live at [nobudev7/ai-orchestration](https://github.com/nobudev7/ai-orchestration).

![Orchestrator–worker interaction in Herdr Desktop: the user submits tasks to the Orchestrator, which delegates to parallel workers, receives their reports, and consolidates responses](/images/2026-12-13/Herdr-Orchestration.png){: style="max-height: 550px;"}

---

## How Orchestrator–Worker Delegation Works

The diagram above shows the four-step loop inside Herdr Desktop:

1. **Submit a task:** You send instructions only to the **Orchestrator** tab.
2. **Delegate tasks:** The Orchestrator routes each request to a new or existing parallel worker—repo tasks under ~/ghq (via `ghq list -p`), non-repo tasks in per-task subfolders under ~/orchestrator/worker (or ~/orchestrator/worker itself for quick queries).
3. **Report results:** Workers run independently and send asynchronous summaries back via `hc send "$ORCHESTRATOR_ID"` with `[worker:<slug> session:<id> status:<done|blocked|error>]` (writing long output to a file and sending the path).
4. **Consolidate and respond:** The Orchestrator checks `hc get` and recent terminal output, updates tasks.md and the tab badge, and replies concisely.

Two rules keep this responsive: **keep the Orchestrator thin** (meta-commands, routing, confirmations, and summaries—all coding, tests, research, and user-confirmed git/PR work happen in workers) and **finish turns fast** (no polling or sleeping), so you can queue your next task right away while `<hc from="...">` callbacks arrive.

### Interactive Multi-Agent Support

Workers always run **interactively** (never print modes like `-p` or `--print`) so you can step in directly on any tab:

- **agy** *(default)*: `agy -i` / `agy -r <id> -i` (tracks its Conversation ID).
- **claude** *(Claude Code)*: `claude "<prompt>"` / `claude --resume <id>`, auto-loaded via 1-line `@AGENTS.md` shims in CLAUDE.md and worker/CLAUDE.md.
- **codex**: `codex --no-daemon` / `codex --no-daemon resume <id>` (stays attached inside hc).
- **Other interactive CLIs**: generic launch followed by `hc wait` and `hc send`.

---

## Isolation, Tab Status, and Safe Authorization

To prevent workers from inheriting parent AGENTS.md rules and recursively acting as orchestrators, three layers enforce isolation:

1. **Activation scope gate (AGENTS.md):** Orchestrator mode activates only when the starting working directory directly contains AGENTS.md, `ORCHESTRATOR_ROLE=worker` is not set, `ORCHESTRATOR_ID` is unset, and `$HC_TERMINAL_ID` lacks `orchestrator.worker=true`.
2. **Worker-folder guard (worker/AGENTS.md and worker/CLAUDE.md):** Explicitly overrides inherited rules for non-repo workers under ./worker and defines the `hc send` reporting contract.
3. **Prompt & space scoping:** Every spawned prompt repeats the worker boundary, `<hc from="...">` messages are treated strictly as worker data, and mutations stay scoped to `orchestrator.worker=true` terminals inside `$ORCH_SPACE_ID`.

### Tab Status Indicators

Herdr shows terminal state via OSC 7501, and `orch-ctl.sh tab-status` keeps each worker tab title synced:

| Prefix | Status | Meaning | Auto-Close Eligible |
| :--- | :--- | :--- | :--- |
| ▶ *topic* | running | Actively working | No |
| ✓ *topic* | idle | Finished or idle | Yes (under TTL / tab limit) |
| ⚠ *topic* | blocked | Needs decision or console auth | Never |
| ✕ *topic* | error | Failed | After triage and idle |

### Safe Authorization Policy

Workers **proceed by default** on routine in-scope work (reads, edits, builds, tests) and pause for you only when:

1. **Console blocked prompts** (trust dialogs, permissions, OAuth, sudo/SSH): never bypassed with `hc send --force` or `hc keys`. The tab flips to ⚠ *topic* and offers `herdr-app do agent.focus --terminal <slug>` so you authorize directly on the worker's screen.
2. **Global git/gh confirmation rules** (commits, pushes, merges, state-changing gh commands, or sequences of local state-changing git commands): confirm first, then forward execution back to the worker.
3. **High-impact or irreversible decisions** (deletes, production deploys, credentials, ambiguous tradeoffs).

---

## Deterministic Tooling & Worker Lifecycle

Instead of stuffing fragile shell snippets into AGENTS.md, deterministic operations live in templates/herdr/scripts/orch-ctl.sh (Bash + stdlib-only Python 3.9+). That keeps AGENTS.md compact (~10 KB), makes tasks.md updates atomic, and handles startup initialization, worker discovery, tab status updates, spawning, and cleanup. An offline suite (tests/test-orch-ctl.sh) tests spawn, space isolation, cleanup policy, and install.sh against mocked hc and herdr-app binaries.

- **Outlive-parent durability & reattach:** Workers launch with `hc run --bg --outlive-parent --keep`, surviving Herdr or Orchestrator restarts. On startup, the Orchestrator reconciles live workers, re-adopts missing tabs into `$ORCH_SPACE_ID`, updates `orchestrator.parent`, and surfaces offline completions without waking idle workers.
- **Configurable tab limit & idle auto-archive:** To keep many running agents tidy without losing context, cleanup enforces a configurable tab limit and idle TTL (defaulting to 24 hours). It counts only managed worker tabs in `$ORCH_SPACE_ID`, archives only idle, done, or finished workers marked `Waiting For User: no` (evicting least-recently-used eligible tabs first), and asks you instead of force-closing if every open tab is still active.

---

## Persistent Resumable State with tasks.md

![Persistent state with tasks.md bridging the Orchestrator and Herdr worker sessions—recording active workers, session IDs and topics, running/done/blocked statuses, and archived workers](/images/2026-12-13/Persistent-State.png){: style="max-height: 550px;"}

Auto-closing idle tabs works because ~/orchestrator/tasks.md (local and gitignored) bridges the Orchestrator and every worker session across restarts. It tracks Active Workers and never-deleted Archived / Resumable Workers, storing terminal/tab/space IDs, agent, session ID, working directory, status, timestamps, summary, and an append-only activity log.

When a follow-up refers to a closed or terminated worker, restoration uses two tiers:

1. **Native resume:** If the session ID is known and supported (`agy -r`, `claude --resume`, `codex --no-daemon resume`), relaunch via `orch-ctl.sh spawn --resume <id>`.
2. **Context reconstruction:** If the session was pruned or unsupported, spawn a fresh worker seeded with the guard, reporting contract, recorded summary, activity log, and your follow-up.

---

## Key Takeaways

- **One thin Orchestrator, fast turns:** Delegate execution to isolated workers and end turns quickly so parallel work and async reports stay fluid.
- **Put mechanics in tested scripts:** orch-ctl.sh plus offline mocked tests keep orchestration rules small and reliable.
- **Isolate deeply and respect console prompts:** Combine scope gates, worker guards, and space/label filtering—never bypass interactive auth prompts.
- **Resumable state unlocks tab hygiene:** With tasks.md backing native resume and context reconstruction, closing idle tabs stays painless.

For installation, Orchestration.md customization, and full template details, see [nobudev7/ai-orchestration](https://github.com/nobudev7/ai-orchestration).
