# Trajectory Viz

Visual timeline for AI agent trajectory logs. Drop a file, see what happened.

Dev: Vibe-coded. Testing out new autonomous dev strategy with some meta-tooling. 

## Usage

```bash
open viz.html
# Drag any .jsonl/.ndjson file onto the page
```

## Finding Claude Code Logs

Session logs are stored locally as JSONL files:

| Platform | Path |
|----------|------|
| macOS/Linux | `~/.claude/projects/<encoded-path>/*.jsonl` |
| Windows | `C:\Users\%USERNAME%\.claude\projects\<encoded-path>\*.jsonl` |

Folder names encode the project path with dashes:
```
~/.claude/projects/-Users-you-myproject/   # /Users/you/myproject
```

Each session is a UUID-named `.jsonl` file. Resume with `claude --resume <session-id>`.

**Warning:** Claude Code auto-deletes logs after 30 days. Prevent this:
```json
// ~/.claude/settings.json
{ "cleanupPeriodDays": 99999 }
```

## Features

- **Timeline view** — Color-coded events (user, assistant, tool_use, tool_result)
- **Tree view** — Press `t` to visualize conversation hierarchy
- **Type filters** — Toggle event types on/off
- **Search** — Filter by content or tool name
- **Tool linking** — Results show which tool call they came from
- **Slow op detection** — Highlights gaps >5s, click to jump through them
- **Token breakdown** — Click token count to see usage by model
- **Compact mode** — Press `c` to hide tool internals, see just conversation
- **Export JSON** — Download filtered events as JSON
- **Export HTML** — Generate standalone shareable HTML file
- **Compare mode** — Load two trajectory files side by side with synced scrolling
- **Thinking blocks** — View extended thinking (collapsible)
- **Subagent highlighting** — Dashed border + agent ID badge for subagent calls
- **Error highlighting** — Red border + ✗ icon for failed tool calls, error count in stats
- **Session context** — Shows working directory, git branch, version from logs
- **Todo panel** — Displays task progress if present in logs
- **Virtual scrolling** — Handles 500+ events without lag

## Keyboard

| Key | Action |
|-----|--------|
| `j`/`k` | Navigate events |
| `e` | Expand/collapse selected |
| `c` | Toggle compact mode |
| `t` | Toggle tree view |
| `/` | Focus search |
| `Esc` | Exit search |

## Design Decisions

**Single HTML file** — No build step, no server, no dependencies. Open the file, it works.

**Client-side only** — Logs may contain sensitive data. Nothing leaves your browser.

**Format normalization** — Adapts to different log formats. Currently supports Claude Code; extensible to others.

**Progressive disclosure** — Start with timeline overview, drill down with expand/search/filters.

## Claude Code Log Format

```
type: "user" | "assistant" | "file-history-snapshot" | "queue-operation"
timestamp: ISO string
message.content: [{type: "text"|"tool_use"|"tool_result"|"thinking", ...}]
message.usage: {input_tokens, output_tokens, cache_read_input_tokens, ...}
isSidechain: boolean  # true for subagent sessions
agentId: string?      # subagent identifier
```

Tool calls embed in assistant messages as `tool_use`. Results come back in user messages as `tool_result` with matching `tool_use_id`. Extended thinking appears as `thinking` blocks.

See `.claude/state/DESIGN.md` for full schema documentation.

## Limitations

- No virtualization — may lag with 5k+ events
- Cost estimates use rough Claude pricing ($3/M in, $15/M out)
- Only Claude Code format tested; other frameworks may need adapters
