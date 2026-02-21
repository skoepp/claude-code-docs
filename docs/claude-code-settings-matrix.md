# Claude Code — User-Level vs Project-Level Settings Matrix

> Based on official Claude Code documentation at code.claude.com

---

## Configuration Files

| File / Directory | User-Level (`~/.claude/`) | Project-Level (`.claude/`) | Notes |
|---|---|---|---|
| `settings.json` | ✅ `~/.claude/settings.json` | ✅ `.claude/settings.json` | Shared with team, committed to source control |
| `settings.local.json` | ✗ | ✅ `.claude/settings.local.json` | Personal overrides, git-ignored, NOT committed |
| `CLAUDE.md` | ✅ `~/.claude/CLAUDE.md` | ✅ `CLAUDE.md` (project root) + subdirectories | Additive — all levels load simultaneously |
| `commands/` | ✅ `~/.claude/commands/` | ✅ `.claude/commands/` | Simple `.md` files; project commands show "(project)" |
| `agents/` | ✅ `~/.claude/agents/` | ✅ `.claude/agents/` | Shared with team at project level |
| `skills/` | ✅ `~/.claude/skills/` | ✅ `.claude/skills/` | Priority: managed > user > project |
| `keybindings.json` | ✅ `~/.claude/keybindings.json` | ✗ | User-only |
| `.mcp.json` | ✗ | ✅ `.mcp.json` (project root) | Project-scoped MCP servers |
| `~/.claude.json` | ✅ (root of home dir) | ✗ | Preferences, OAuth session, user-scope MCP configs, per-project state, caches. Auto-managed. |

---

## settings.json Keys — Scope Availability

| Key | User | Project | Project Local | Notes |
|---|---|---|---|---|
| `permissions.allow` | ✅ | ✅ | ✅ | |
| `permissions.ask` | ✅ | ✅ | ✅ | |
| `permissions.deny` | ✅ | ✅ | ✅ | |
| `permissions.additionalDirectories` | ✅ | ✅ | ✅ | |
| `permissions.defaultMode` | ✅ | ✅ | ✅ | |
| `permissions.disableBypassPermissionsMode` | ✅ | ✅ | ✅ | |
| `env` | ✅ | ✅ | ✅ | |
| `hooks` | ✅ | ✅ | ✅ | |
| `disableAllHooks` | ✅ | ✅ | ✅ | |
| `model` | ✅ | ✅ | ✅ | |
| `apiKeyHelper` | ✅ | ✗ | ✗ | User/managed only |
| `cleanupPeriodDays` | ✅ | ✗ | ✗ | User/managed only |
| `includeCoAuthoredBy` | ✅ | ✅ | ✅ | |
| `statusLine` | ✅ | ✅ | ✅ | |
| `outputStyle` | ✅ | ✅ | ✅ | |
| `forceLoginMethod` | ✅ | ✗ | ✗ | Managed/user only |
| `forceLoginOrgUUID` | ✅ | ✗ | ✗ | Managed/user only |
| `enableAllProjectMcpServers` | ✅ | ✗ | ✗ | User/managed only |
| `enabledMcpjsonServers` | ✅ | ✗ | ✗ | User/managed only |
| `disabledMcpjsonServers` | ✅ | ✗ | ✗ | User/managed only |
| `allowedMcpServers` | ✗ | ✗ | ✗ | **Managed-only** |
| `deniedMcpServers` | ✗ | ✗ | ✗ | **Managed-only** |
| `awsAuthRefresh` | ✅ | ✗ | ✗ | User/managed only |
| `awsCredentialExport` | ✅ | ✗ | ✗ | User/managed only |
| `enabledPlugins` | ✅ | ✅ | ✅ | |
| `extraKnownMarketplaces` | ✅ | ✅ | ✗ | Typically defined at project level for teams |
| `companyAnnouncements` | ✅ | ✗ | ✗ | Managed/user only |
| `sandbox.*` | ✅ | ✅ | ✅ | Full sandbox sub-config block |

---

## Notes

- **`~/.claude/commands/` vs `~/.claude/skills/`** — Custom slash commands have been merged into skills. A file at `.claude/commands/review.md` and a skill at `.claude/skills/review/SKILL.md` both create `/review` and work the same way. Existing `.claude/commands/` files keep working — skills just add optional features on top.

- **`~/.claude.json`** is distinct from `~/.claude/settings.json` — it's auto-managed by Claude Code and stores OAuth session, user-scope MCP server configs, per-project trust state, and caches. You don't normally edit it manually.

- **MCP server scope priority**: local > project > user (opposite direction from settings).

- **Settings precedence** (highest to lowest):
  1. Enterprise managed policies (`managed-settings.json`)
  2. Command line arguments
  3. Local project settings (`.claude/settings.local.json`)
  4. Shared project settings (`.claude/settings.json`)
  5. User settings (`~/.claude/settings.json`)
