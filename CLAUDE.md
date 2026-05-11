# Sam's Workspace

This repo is a collection of tools and automations built with Claude Code.

## Contents

### `tictactoe.html`
A self-contained browser-based Tic Tac Toe game. Open directly in any browser — no server needed.
- 2-player (X vs O, same screen)
- Win detection with animation
- Persistent scoreboard across rounds

### Granola → Notion Automation
A scheduled routine that watches for new Granola meetings, extracts action items from transcripts using AI, and creates tasks in the "Sam's Tasks" Notion database.

**How it works:**
1. Every hour a remote Claude Code agent runs in Anthropic's cloud
2. It lists recent Granola meetings and compares against `~/.claude/granola_seen.json` (tracks already-processed meetings)
3. For each new meeting it fetches the transcript and extracts to-dos
4. Each to-do is created as a page in the Notion database with Name, Status, Priority, and Due date populated
5. The seen-meetings file is updated so meetings aren't processed twice

**Notion database:** Sam's Tasks (`2f44dc24-82cd-80af-9a21-cc856d47d9e5`)
**State file:** `~/.claude/granola_seen.json`

**MCP connectors required:**
- Granola
- Notion

## Conventions
- Keep tools self-contained where possible
- New automations should update `~/.claude/granola_seen.json` pattern for idempotent state tracking
