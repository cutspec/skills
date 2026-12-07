# CutSpec Agent Skills

Official Agent Skills for AI-native declarative video editing with [CutSpec](https://cutspec.dev).

## Install

### Using `npx skills` (Claude Code, Cursor, Codex, OpenClaw, Antigravity, etc.)

```bash
npx skills add cutspec/skills
```

### Using the `cutspec` CLI

```bash
cutspec skill add                  # Auto-detect installed agents
cutspec skill add --target claude  # Or specify: claude, cursor, codex, openclaw, antigravity, project, all
```

## Included Skills

- **`skills/cutspec/`** — Complete declarative video editing workflow, capability matrix (P0/P1/P2 pure-CPU editing, dynamic ASS & CJK/Emoji pill-box captions, split-screen, widgets, BGM auto-ducking, privacy blur, Ken Burns, plus Modal GPU RIFE & Lip-Sync), JSON recipes, and CLI/MCP/REST reference.

## Quick Links

- Website & Docs: https://cutspec.dev
- Remote HTTP MCP: `https://api.cutspec.dev/mcp`
- Public Timeline Schema: https://api.cutspec.dev/v1/schema
