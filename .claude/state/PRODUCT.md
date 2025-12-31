# Product: Trajectory Viz

## Seed Intent
Visualization for trajectory logs — read NDJSON, show timeline of events, filter by type.

## Current Hypothesis
A zero-dependency, privacy-first debugging tool for Claude Code agent logs. Optimized for individual developers who need to understand what an agent did, why it made decisions, and where costs went.

## Delivered (v1.5)
Single HTML file (~1330 lines) that:
- Loads Claude Code trajectory logs (NDJSON/JSONL)
- Shows color-coded timeline with type filters
- Links tool calls to results
- Token breakdown by model with cache hit % (factual, no cost estimates)
- Session context display (cwd, git branch, Claude Code version)
- Session summary from summary events
- Todo tracking panel (agent's task list when present)
- Platform-specific log path hints (visible in drop zone)
- Conversation tree view (parentUuid threading)
- Virtual scrolling for 5k+ event logs
- Export shareable HTML (standalone, self-contained)
- Side-by-side run comparison (diff stats, sync scroll)
- Thinking block display
- Subagent highlighting
- Error highlighting
- Keyboard navigation throughout
- Works offline, zero dependencies

## Usage
```bash
open trajectory-viz/viz.html
# Drop any .jsonl file from ~/.claude/projects/
```

## Keyboard
`j`/`k` navigate, `e` expand, `c` compact, `t` tree, `/` search

## Validated Assumptions
- Timeline view works for understanding agent flow
- Tool linking is valuable for debugging
- Compact mode solves information overload
- Cost estimation is immediately useful
- Tree view helps trace conversation threading
- Virtual scrolling enables large log analysis

## Key Learnings

### Market Research (Dec 2025)
- Market is fragmented — no dominant Claude Code viz tool yet
- Competitors: claude-code-log (598★), clog, claude-code-viewer, claude-code-reverse
- Enterprise tools (Langfuse, LangSmith) are overkill for individual debugging
- Sharing/export is underserved (Simon Willison's Gist approach validates this)
- Privacy-first positioning is differentiated — competitors don't emphasize

### Implementation Learnings
- Zero-dependency single-file approach differentiates from enterprise tools
- Performance matters — users hit 1500+ event logs regularly
- Conversation threading (tree view) reveals agent decision patterns
- Shareable HTML export enables documentation/collaboration use case
- Schema fields may exist but be empty in real logs — validate before building

## Open Questions
- Assertion checking: "agent should have called X" for automated testing

## Blocked Features (schema exists, data empty)
- File change timeline: `file-history-snapshot.trackedFileBackups` always empty
- Todo tracking: `todos` array always empty in user events
