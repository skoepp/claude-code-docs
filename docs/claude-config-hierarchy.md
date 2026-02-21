# Claude Code Configuration File Hierarchy

Here's the hierarchy of configuration files for Claude Code, from highest to lowest precedence:

```
┌─────────────────────────────────────────────────────┐
│                  ENTERPRISE POLICY                  │  <- Highest precedence
│         /Library/Application Support/Claude/        │
│            managed-settings.json (macOS)            │
│     /etc/claude/managed-settings.json (Linux)       │
└──────────────────────┬──────────────────────────────┘
                       │ overrides
┌──────────────────────▼──────────────────────────────┐
│               CLI FLAGS / ENV VARS                  │
│   --model, --permission-mode, ANTHROPIC_API_KEY,    │
│   CLAUDE_CONFIG_DIR, etc.                           │
└──────────────────────┬──────────────────────────────┘
                       │ overrides
┌──────────────────────▼──────────────────────────────┐
│          PROJECT-LEVEL LOCAL SETTINGS               │
│        .claude/settings.local.json                  │
│        (personal overrides, git-ignored)            │
└──────────────────────┬──────────────────────────────┘
                       │ overrides
┌──────────────────────▼──────────────────────────────┐
│          PROJECT-LEVEL SHARED SETTINGS              │
│           .claude/settings.json                     │
│           .claude/commands/               (skills)  │
│           .claude/skills/                           │
│           .claude/agents/                           │
│           .mcp.json                  (MCP servers)  │
└──────────────────────┬──────────────────────────────┘
                       │ overrides
┌──────────────────────▼──────────────────────────────┐
│               USER-LEVEL SETTINGS                   │
│              ~/.claude/settings.json                │
│              ~/.claude/keybindings.json             │
│              ~/.claude/commands/         (skills)   │
│              ~/.claude/skills/                      │
│              ~/.claude/agents/                      │
│              ~/.claude.json       (auto-managed)    │
└──────────────────────┬──────────────────────────────┘
                       │ additive (all levels loaded)
┌──────────────────────▼──────────────────────────────┐
│              CLAUDE.md  (instructions)              │  <- Lowest precedence
│   ~/.claude/CLAUDE.md         (user-level)          │
│   ./CLAUDE.md                 (project root)        │
│   <subdir>/CLAUDE.md          (sub-directory)       │
└─────────────────────────────────────────────────────┘
```

## File Reference

| File | Purpose |
|------|---------|
| `managed-settings.json` | Admin-enforced rules, cannot be overridden by users |
| `~/.claude/settings.json` | Personal defaults (model, permissions, themes) |
| `.claude/settings.json` | Per-project settings, checked into repo |
| `.claude/settings.local.json` | Personal project overrides, git-ignored, NOT committed |
| `~/.claude/keybindings.json` | Custom keyboard shortcuts (user-only) |
| `~/.claude/commands/` | User-level custom skills/slash commands |
| `.claude/commands/` | Project-level custom skills |
| `~/.claude/skills/` | User-level skills (priority: managed > user > project) |
| `.claude/skills/` | Project-level skills |
| `~/.claude/agents/` | User-level agents |
| `.claude/agents/` | Project-level agents, shared with team |
| `.mcp.json` | Project-scoped MCP servers |
| `~/.claude.json` | Auto-managed: OAuth session, user-scope MCP configs, caches |
| `CLAUDE.md` | Natural language instructions injected into context |
| CLI flags / env vars | Runtime overrides |

## CLAUDE.md Loading Order

All matching files are loaded and merged (additive):

1. `~/.claude/CLAUDE.md` (always loaded)
2. Project root `./CLAUDE.md`
3. Any `CLAUDE.md` found in parent directories up to repo root
4. `CLAUDE.md` in the current subdirectory

## Notes

- **MCP server scope priority** is the reverse of settings: local > project > user.
- **`~/.claude.json`** is distinct from `~/.claude/settings.json` — it's auto-managed and stores OAuth session, user-scope MCP server configs, per-project trust state, and caches.
- **`commands/` vs `skills/`** — Custom slash commands have been merged into skills. Existing `commands/` files keep working; skills add optional features on top.
