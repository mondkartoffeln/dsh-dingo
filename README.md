# dsh-dingo 2.0

**English** | [中文](README.zh.md)

**Ding + Go** — a DSH plugin for session cards, auto-naming, sounds, and deep links.

## Features

- 1:1 persistent session cards
- Multiple statuses with colors and priority ordering
- Compact summary pill + hover detail panel
- Cross-session draft detection
- Background job / subagent / swarm waiting state
- Current workspace label
- Background task count display
- Auto-naming (button / natural language / command)
- Sounds + system notifications + deep-link (kept from 1.x)

## Status Priority

![Status Priority](docs/assets/priority-en.svg)

| Priority | Status | Meaning | Color |
|---|---|---|---|
| 1 | Error | task failed / abnormal end | red |
| 2 | Question | needs your answer | orange |
| 3 | Draft | another session has unsent input | purple |
| 4 | To Read | completed and needs reading | green |
| 5 | Waiting | main done, background/subtasks/swarm still running | teal |
| 6 | Intermediate | running with partial output | cyan |
| 7 | Running | running | blue spinner |
| 8 | Normal | completed and seen | grey |

> Typing in the current session is a normal state and does not trigger the draft reminder; after switching away, the previous session's draft becomes a purple reminder again.

## Usage

> Position: DSH is a three-column layout — **left sidebar** (workspaces / session list, settings) | **center conversation column** | **right details column**.
> The summary bar sits at the **bottom of the left sidebar**, as the topmost row of the footer area: **above the footer action buttons** (e.g. the Cordis panel icon) and **above the Settings (gear) button**.

- At the bottom of the left sidebar you will see a **full-width status bar** (the summary pill) on **its own row**, above the footer action buttons (Cordis panel etc., which wrap to the next line) and above the Settings (gear) button:
  - red error dot + count / orange question dot + count / running spinner + count / intermediate / waiting / normal counts (icon sits tight against its number, units spaced apart);
  - when something needs attention the whole bar breathes and glows (error pulses fastest) — **it only plays 3 times, then stops by itself** (no clicking required). The static priority colour, glow and dot stay; a new round of attention (priority or count changes) replays the 3 cycles;
  - the right side shows "N active sessions".
  - **Empty state**: with no active sessions (e.g. right after a restart, before any event) the bar stays visible showing a grey dot + `0`; opening it shows "暂无活跃会话" — it never silently disappears.
  - **Visible on load**: no need to wait for new events — running / awaiting-reply / completed-unread / draft / background-work states are derived client-side from the session snapshot and merged with host cards once they arrive.
  - The session header keeps the workspace label and the `Rename` (auto-name) button.
- Hover or click the bar to open the detailed panel **upward**:
  - First line: workspace name (with a small spinner + unfinished background task count if any).
  - Second line: session name.
  - Different colors per status.
  - Click a card to open that session.
  - `×` removes the card for this round.
- The panel auto-closes after 5 seconds, or you can click the bar to toggle it.
- The bar is always visible at the sidebar foot, including the hero / new-session screen; when the sidebar collapses to the 56px rail it becomes a compact icon.
- Subagent / Worker sessions do not appear in the card list.

![Stats Pill](docs/assets/stats-pill.svg)

![Card Panel](docs/assets/card-panel-en.svg)

## Auto Naming

| Entry | Method |
|---|---|
| `Rename` button | independent DeepSeek-V4.1-Flash call (`autoNameModel`, default `deepseek-flash`) |
| Natural language in chat | main LLM generates title, then calls `rename_current_session` tool |
| `/dingo rename` | fallback command using the independent Flash path |

## TaskSwarm Integration

dsh-dingo can work with [dsh-taskswarm](https://github.com/february2015/dsh-taskswarm):

- TaskSwarm exposes a standard Cordis service via `ctx.get('taskswarm')`.
- dsh-dingo reads active batches from it.
- If a session started a swarm batch that is still running, its card shows the **waiting / swarm** state even after the main conversation has finished.

Both plugins can be used independently or together.

## Commands

```
/dingo on|off
/dingo status
/dingo dnd [on|off]
/dingo rename
```

## Install

```bash
dsh plugin --profile web add /path/to/dsh-dingo
# or
dsh plugin --profile web add dsh-dingo
```

Restart DSH after building/updating.

## Development

```bash
# --legacy-peer-deps: the DSH plugin peer graph has rc-version conflicts
npm install --legacy-peer-deps
npm run typecheck
npm test
npm run verify
```

See [docs/v2-features.md](docs/v2-features.md) and [docs/dsh-plugin-dev-tips.md](docs/dsh-plugin-dev-tips.md).

## License

MIT
