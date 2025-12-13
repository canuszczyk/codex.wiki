# CodexAW Features

Complete inventory of all customizations in codexAW that differ from upstream OpenAI Codex.

## Feature Categories

1. [Notification System](#notification-system) - Agent lifecycle events
2. [Branding](#branding) - Product name and UI changes
3. [Update System](#update-system) - Version checking and update URLs
4. [Package Configuration](#package-configuration) - npm/CLI setup
5. [Release Infrastructure](#release-infrastructure) - Build and release scripts
6. [Development Environment](#development-environment) - Devcontainer setup

---

## Notification System

**Purpose:** Emit JSON events for agent lifecycle, enabling external integrations (desktop notifications, logging, automation).

### Files Modified

| File | Changes |
|------|---------|
| `codex-rs/core/src/user_notification.rs` | New file with `UserNotification` enum and `UserNotifier` |
| `codex-rs/core/src/codex.rs` | Added notification methods and call sites |
| `codex-rs/core/src/tasks/mod.rs` | Added `notify_turn_stopped` for interrupted tasks |
| `codex-rs/core/src/config/mod.rs` | Added `notify` configuration option |
| `docs/config.md` | Documentation for notification system |

### Event Types

| Event | When Emitted | Key Fields |
|-------|--------------|------------|
| `agent-turn-start` | User submission begins processing | `thread-id`, `turn-id`, `cwd`, `input-messages` |
| `agent-turn-user-prompt` | Awaiting user approval | `thread-id`, `turn-id`, `cwd`, `prompt` |
| `agent-turn-complete` | Agent finishes responding | `thread-id`, `turn-id`, `cwd`, `input-messages`, `last-assistant-message` |
| `agent-turn-stop` | Turn cancelled (e.g., Esc pressed) | `thread-id`, `turn-id`, `cwd`, `input-messages` |

### Configuration

```toml
# ~/.codex/config.toml
notify = ["python3", "/path/to/notify.py"]
```

See [[Notification System]] for detailed documentation.

---

## Branding

**Purpose:** Display "codexAW" instead of "OpenAI Codex" throughout the UI.

### Files Modified

| File | Line | Change |
|------|------|--------|
| `codex-rs/tui/src/bottom_pane/footer.rs` | 16 | `const PRODUCT_NAME: &str = "codexAW";` |
| `codex-rs/tui/src/bottom_pane/footer.rs` | 237 | Uses `PRODUCT_NAME.cyan()` in footer |
| `codex-rs/tui/src/status/card.rs` | ~290 | Changed "OpenAI Codex" to "codexAW" |

### Visual Result

Footer displays: `codexAW (0.65.0) 100% context left · ? for shortcuts`

---

## Update System

**Purpose:** Check for updates from canuszczyk/codex instead of openai/codex.

### Files Modified

| File | Changes |
|------|---------|
| `codex-rs/tui/src/update_action.rs` | URLs point to `canuszczyk/codex`, auto-update disabled |
| `codex-rs/tui/src/updates.rs` | `LATEST_RELEASES_URL` and `RELEASE_TAG_PREFIXES` |
| `codex-rs/tui/src/update_prompt.rs` | Release notes link to `canuszczyk/codex` |

### Key Constants

```rust
// updates.rs
const LATEST_RELEASES_URL: &str =
    "https://api.github.com/repos/canuszczyk/codex/releases?per_page=20";
const RELEASE_TAG_PREFIXES: [&str; 2] = ["codexaw-v", "rust-v"];
```

```rust
// update_action.rs - URLs
"https://github.com/canuszczyk/codex/releases/latest/download/codexaw.tgz"
```

### Auto-Update Behavior

Auto-update is **disabled** for the custom fork. The `get_update_action()` function returns `None` in release builds, instructing users to manually install via the tarball.

---

## Package Configuration

**Purpose:** Provide `codexaw` command in addition to `codex`.

### Files Modified

| File | Change |
|------|--------|
| `codex-cli/package.json` | Added `"codexaw": "bin/codex.js"` to bin |

### package.json bin section

```json
"bin": {
  "codex": "bin/codex.js",
  "codexaw": "bin/codex.js"
}
```

---

## Release Infrastructure

**Purpose:** Automate building and releasing codexAW versions.

### Files

| File | Purpose |
|------|---------|
| `release_codexaw.sh` | Creates GitHub releases with `codexaw-v*` tags |
| `build_dist.sh` | Builds the distribution tarball as `codexaw.tgz` |

### Release Process

1. Run `./release_codexaw.sh`
2. Enter version number (auto-increments patch by default)
3. Script builds, tags, and creates GitHub release
4. Artifact: `codex-cli/dist/codexaw.tgz`

### Build Script Details

- Uses custom cargo target directory: `target-codexaw`
- Supports `VERSION_OVERRIDE` for custom versioning
- Outputs `codexaw.tgz` (not `openai-codex-*.tgz`)

---

## Development Environment

**Purpose:** Pre-configured development container with all dependencies.

### Files

| File | Purpose |
|------|---------|
| `.devcontainer/Dockerfile` | Container image with Rust, Node.js, .NET, CLI tools |
| `.devcontainer/devcontainer.json` | VSCode devcontainer configuration |
| `.devcontainer/post-create-command.sh` | Setup script (gh default repo, tool installation) |
| `.devcontainer/.env` | Environment variables template |

### Key Customizations

```bash
# post-create-command.sh
gh repo set-default canuszczyk/codex
```

```dockerfile
# Dockerfile - installs codexaw from custom repo
npm install -g https://github.com/canuszczyk/codex/releases/latest/download/codexaw.tgz
```

---

## Reserved Files

The `codexreserved/` directory contains files that must survive branch operations:

| File | Purpose |
|------|---------|
| `port-release.md` | Custom prompt for porting features to new releases |

These files are restored from the backup branch during the port process.

---

## Summary Table

| Category | Feature | Primary File(s) |
|----------|---------|-----------------|
| Notifications | Event system | `user_notification.rs` |
| Notifications | Session integration | `codex.rs` |
| Notifications | Task abort events | `tasks/mod.rs` |
| Notifications | Config option | `config/mod.rs` |
| Branding | Footer | `footer.rs` |
| Branding | Status card | `card.rs` |
| Updates | Release URL | `update_action.rs` |
| Updates | Version check | `updates.rs` |
| Updates | Release notes | `update_prompt.rs` |
| Package | CLI command | `package.json` |
| Release | Build script | `build_dist.sh` |
| Release | Release script | `release_codexaw.sh` |
| DevEnv | Container | `.devcontainer/*` |
