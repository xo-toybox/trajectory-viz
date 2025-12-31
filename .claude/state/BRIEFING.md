# Briefing

## Status
v1.5 — Session summary, bug fixes.

## Recent Changes
- **Session summary**: Displays title from `summary` events (e.g., "Trajectory-viz tree view implementation")
- **Script tag fix**: Fixed `</script>` in template literal breaking browser parsing
- **Confirmed todo data**: Found logs with real todos data - feature works

## Previous (v1.3)
- Session context (cwd, git branch, Claude Code version)
- Schema validation (tested what fields have real data)

## Previous (v1.2)
- Removed cost estimates (pricing varies by model)
- Token summary with cache hit % (factual data)

## Previous (v1.1)
- Configurable pricing (removed in v1.2)
- Platform log path hints

## Previous (v1.0)
- **Compare mode**: Purple "Compare" button enables side-by-side view
- Comparison stats bar with diffs, sync scrolling

## Previous (v0.9)
- **Export HTML**: Blue "Export HTML" button generates standalone shareable file
- Self-contained — works offline, can be shared via Gist or email

## Previous (v0.8)
- **Virtual scrolling**: Renders only visible events + buffer for 5k+ event logs

## Previous (v0.7)
- **Conversation tree view**: Toggle with 't' key or checkbox

## Features Complete
- Load NDJSON/JSONL trajectory files (Claude Code format)
- Timeline view with color-coded event types
- Type filters (user, assistant, tool_use, tool_result, tool_error)
- Search by content or tool name
- Tool usage breakdown with clickable chips
- Slow operation detection (>5s gaps) with jump navigation
- Tool use ↔ result linking by tool_use_id
- Compact mode (press 'c') to hide tool internals
- Content truncation with expand toggle
- Export filtered events to JSON
- Keyboard navigation (j/k/e/c/t//)
- Token breakdown by model with cost estimation
- Error highlighting — red border, ✗ icon, count in stats
- Thinking blocks — collapsible extended thinking display
- Subagent highlighting — visual distinction for subagent events
- Conversation tree view — depth indentation via parentUuid (press 't')
- **Virtual scrolling** — smooth performance for 5k+ events

## Testing
Tested with real Claude Code logs including:
- Main sessions (27-1468 events)
- Large generated logs (6000 events)
- Subagent sessions (agent-*.jsonl)
- Logs with tool errors, thinking blocks

## Shipping
Ready for use. Single HTML file, no dependencies.

Files:
- `viz.html` — The visualizer (~700 lines)
- `sample_logs.ndjson` — Real Claude Code format example
- `.data/` — Private test logs (gitignored)
