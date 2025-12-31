# Design

## Architecture
Single self-contained HTML file (~700 lines). Zero dependencies. Works offline.

## Key Decisions
1. **Self-contained HTML** — Zero friction to use
2. **Client-side only** — Privacy (logs may contain sensitive data)
3. **Format normalization** — Adapter pattern for different log formats
4. **Progressive disclosure** — Compact mode, expandable content, collapsible breakdowns

## Claude Code Log Format (Full Schema)

### Event Types
| Type | Description |
|------|-------------|
| `user` | User messages |
| `assistant` | Assistant responses (may stream as multiple events with same `id`) |
| `file-history-snapshot` | File state tracking for undo |
| `queue-operation` | User input queue management |

### Common Fields (all events)
```
type: "user" | "assistant" | "file-history-snapshot" | "queue-operation"
timestamp: ISO string
uuid: unique event ID
sessionId: session identifier
```

### Message Events (user/assistant)
```
parentUuid: string | null    # conversation threading
isSidechain: boolean         # true for subagent sessions
agentId: string?             # subagent identifier (when isSidechain)
userType: "external"
cwd: string                  # working directory
version: string              # Claude Code version
gitBranch: string            # current git branch (may be empty)

message:
  role: "user" | "assistant"
  content: string | array    # see Content Blocks below
  model: string?             # e.g. "claude-opus-4-5-20251101"
  usage:
    input_tokens: number
    output_tokens: number
    cache_creation_input_tokens: number
    cache_read_input_tokens: number
    cache_creation:
      ephemeral_5m_input_tokens: number
      ephemeral_1h_input_tokens: number

# User messages only:
thinkingMetadata:
  level: "high" | "medium" | "low"
  disabled: boolean
  triggers: array
todos: array                 # current todo list state
```

### Content Blocks (in message.content array)
```
# Text block
{ type: "text", text: string }

# Thinking block (extended thinking)
{ type: "thinking", thinking: string, signature: string }

# Tool use (in assistant messages)
{ type: "tool_use", id: string, name: string, input: object }

# Tool result (in user messages, response to tool_use)
{ type: "tool_result", tool_use_id: string, content: string, is_error: boolean }
```

### File History Snapshot
```
type: "file-history-snapshot"
messageId: string
isSnapshotUpdate: boolean
snapshot:
  messageId: string
  trackedFileBackups: object
  timestamp: ISO string
```

### Queue Operation
```
type: "queue-operation"
operation: "enqueue" | "remove" | "popAll"
content: string              # e.g. "/exit"
sessionId: string
```

## Data Flow
```
NDJSON → parse → normalizeEvent() → normalizedEvents[]
                      ↓
                 toolUseMap{} (id → name/input)
                      ↓
              renderTimeline() → DOM
```

## Features Breakdown

| Feature | Implementation |
|---------|---------------|
| Type filters | CSS class toggle on filter buttons |
| Search | Client-side filter on normalized events |
| Compact mode | CSS `.compact` hides tool_use/tool_result |
| Tool linking | Build map during normalize, lookup during render |
| Slow ops | Calculate gaps during updateStats, store indices |
| Cost estimate | Configurable $/M rates, localStorage persistence |
| Virtual scroll | Render visible window + spacers, scroll handler |
| Tree view | Calculate depth via parentUuid chain, CSS indent |
| Export HTML | Generate self-contained HTML with embedded JSON data |

## Potential Enhancements (leveraging full schema)

| Feature | Source Field | Status |
|---------|-------------|--------|
| Thinking toggle | `content[].type === "thinking"` | ✓ Implemented |
| Conversation tree view | `parentUuid` threading | ✓ Implemented |
| Subagent highlighting | `isSidechain`, `agentId` | ✓ Implemented |
| Session context | `cwd`, `gitBranch`, `version` | ✓ Implemented |
| Cache efficiency | `cache_read_input_tokens` vs `input_tokens` | ✓ Tracked |
| Todo tracking | `todos` array | ✓ Implemented (shows when present) |
| File change timeline | `file-history-snapshot` events | Unverified (needs data) |

## Virtual Scrolling

Enabled when filtered events > 500. Only renders visible items + buffer.

```
Constants:
- VIRTUAL_THRESHOLD = 500 (events to trigger)
- ITEM_HEIGHT_ESTIMATE = 120px (for scroll calculations)
- BUFFER_COUNT = 20 (items above/below viewport)

Flow:
1. Filter events → check if > threshold
2. If virtualized: calculate visible range from scrollTop
3. Render only items in range with spacer divs
4. On scroll: recalculate range, re-render if changed
5. Keyboard nav: scroll to target, then highlight

State:
- filteredEvents[] — all events matching current filters
- visibleRange: {start, end} — indices currently rendered
- isVirtualized: boolean — controls rendering mode
```

## HTML Export

Generates a standalone shareable HTML file with embedded data.

```
Structure:
- CSS styles (subset of main viewer)
- Stats bar (events, duration, tokens)
- Controls (search, filters)
- Embedded EVENTS array as JSON
- Minimal render/filter JS code

Features preserved:
- Type filters
- Search
- Event rendering (tool blocks, thinking, errors)
- Stats display

Not included (to reduce size):
- Virtual scrolling
- Tree view
- Keyboard navigation
- Token breakdown details
```

## Compare Mode

Side-by-side comparison of two trajectory files.

```
UI:
- Purple "Compare" button toggles mode
- Left panel: Run A (current file)
- Right panel: Run B (drop second file)
- Stats bar: A vs B with diffs (events, duration, tools, tokens)

Features:
- Sync scroll (percentage-based)
- Diff highlighting (green = less, red = more)
- Simplified event rendering (no virtualization)
- Exit returns to normal single-file view

State:
- compareMode: boolean
- eventsB, normalizedEventsB, toolUseMapB: Run B data
```

## Performance Notes
- Standard mode: works well up to ~500 events
- Virtual mode: tested with 6000 events, smooth scrolling
- Compare mode: no virtualization, best for <1000 events each
- Content truncated to 2000 chars to prevent DOM bloat
