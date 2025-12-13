# codexAW

**codexAW** is a customized fork of [OpenAI Codex CLI](https://github.com/openai/codex) with enhanced notification capabilities and custom branding.

## Quick Links

- [[CodexAW Features]] - Complete list of customizations
- [[Port Release Guide]] - How to port features to new upstream releases
- [[Notification System]] - Detailed notification event documentation
- [[Devcontainer Files]] - Backup of devcontainer configuration files

## Installation

```bash
npm install -g https://github.com/canuszczyk/codex/releases/latest/download/codexaw.tgz
```

Or with bun:
```bash
bun install -g https://github.com/canuszczyk/codex/releases/latest/download/codexaw.tgz
```

## Key Differences from Upstream

| Feature | Upstream Codex | codexAW |
|---------|---------------|---------|
| Notification Events | None | Full lifecycle events |
| Product Name | "OpenAI Codex" | "codexAW" |
| Update Source | openai/codex | canuszczyk/codex |
| Release Tags | `rust-v*` | `codexaw-v*`, `rust-v*` |

## Repository Structure

```
codex/
├── codex-rs/              # Rust CLI source
│   ├── core/src/          # Core library
│   │   ├── user_notification.rs  # Notification system
│   │   ├── codex.rs              # Session with notifications
│   │   └── tasks/mod.rs          # Task abort notifications
│   └── tui/src/           # Terminal UI
│       ├── bottom_pane/footer.rs # Branding
│       ├── status/card.rs        # Branding
│       ├── update_action.rs      # Update URLs
│       ├── updates.rs            # Version checking
│       └── update_prompt.rs      # Release notes link
├── codex-cli/             # Node.js wrapper
│   └── package.json       # codexaw bin entry
├── .devcontainer/         # Development environment
├── release_codexaw.sh     # Release automation
└── build_dist.sh          # Build script

~/.claude/commands/        # Claude Code user commands (persistent volume)
└── port-release.md        # Porting prompt (bootstrapped from wiki)
```

## Prompt Storage Architecture

The port-release prompt lives **outside the repo** to survive branch operations:

1. **Source of truth:** [[Port-Release-Prompt]] wiki page
2. **Runtime location:** `~/.claude/commands/port-release.md`
3. **Persistence:** Docker volume `claude-code-config` mounted to `~/.claude`
4. **Bootstrap:** `post-create-command.sh` downloads from wiki on first setup

## Releases

Releases are tagged as `codexaw-v{VERSION}` (e.g., `codexaw-v0.1.0`).

To create a new release:
```bash
./release_codexaw.sh
```

## Porting to New Upstream Releases

When a new upstream release is available (e.g., `rust-v0.73.0`), use the port-release prompt:

```
/project:port-release rust-v0.73.0
```

See [[Port Release Guide]] for detailed instructions.
