---
name: Port Release Features
description: Backs up current codexaw, creates new branch from release tag, re-implements all custom features
argument-hint: <release-tag> (e.g., rust-v0.72.0)
---

# Port codexaw Features to Release: $ARGUMENTS

This prompt contains ALL implementation details needed to port codexaw custom features to a new upstream release. All code is embedded so this works on a fresh branch without referencing the backup.

---

## Pre-flight Checks

1. **Verify release tag exists:**
   ```bash
   git tag -l "$ARGUMENTS"
   ```
   If empty, the tag may exist on upstream but not locally. Add the upstream remote (if not already added) and fetch tags:
   ```bash
   git remote add upstream https://github.com/openai/codex.git 2>/dev/null || true
   git fetch upstream --tags
   ```
   Then verify again:
   ```bash
   git tag -l "$ARGUMENTS"
   ```
   If still empty, STOP and report the tag does not exist.

2. **Verify on codexaw branch:**
   ```bash
   git branch --show-current
   ```
   Must be on `codexaw` branch to proceed.

3. **Verify clean working tree:**
   ```bash
   git status --porcelain
   ```
   Commit or stash any changes before proceeding.

---

## Step 1: Backup Current Branch

```bash
git branch -m codexaw codexaw-pre-$ARGUMENTS
```

## Step 2: Create New Branch from Release Tag

```bash
git checkout -b codexaw $ARGUMENTS
```

## Step 3: Restore Files from Backup

Restore these directories/files from the backup branch:

```bash
git checkout codexaw-pre-$ARGUMENTS -- .devcontainer/
git checkout codexaw-pre-$ARGUMENTS -- release_codexaw.sh
git checkout codexaw-pre-$ARGUMENTS -- build_dist.sh
git commit -m "feat: restore devcontainer and release scripts"
```

**Note:** This prompt lives in `~/.claude/commands/port-release.md` (outside the repo) and is bootstrapped from the wiki by the devcontainer setup. It does not need to be restored from the backup branch.

**Fallback:** If the backup branch is lost, devcontainer files can be recreated from the wiki:
- See [[Devcontainer Files]] for full copies of `devcontainer.json` and `post-create-command.sh`

---

## Step 3.5: Modify Build Script for Fork

The restored `build_dist.sh` tries to download prebuilt binaries from `openai/codex` GitHub Actions, which requires authentication we don't have. Modify it to build locally instead.

### Edit `build_dist.sh`

1. **Remove** the `INSTALL_NATIVE_SCRIPT` variable (around line 7):
```bash
# DELETE this line:
INSTALL_NATIVE_SCRIPT="$ROOT_DIR/codex-cli/scripts/install_native_deps.py"
```

2. **Remove** the python install_native_deps.py block and replace with a comment:
```bash
# REMOVE this entire block:
if command -v python3 >/dev/null 2>&1; then
  python3 "$INSTALL_NATIVE_SCRIPT" --component codex "$ROOT_DIR/codex-cli"
else
  echo "python3 is required to install native dependencies" >&2
  exit 1
fi

# REPLACE with:
# Skip downloading prebuilt binaries from GitHub Actions (requires auth to openai/codex).
# Instead, build locally for Linux and create stub directories for other platforms.
# Users on macOS/Windows should build from source or use official releases.
```

3. **Replace** the vendor directory setup (after cargo build) with full structure:
```bash
# REPLACE the simple mkdir/cp with:

# Create vendor directory structure
VENDOR_DIR="$ROOT_DIR/codex-cli/vendor"
rm -rf "$VENDOR_DIR"
mkdir -p "$VENDOR_DIR"

# Linux x86_64
LINUX_VENDOR="$VENDOR_DIR/x86_64-unknown-linux-musl/codex"
mkdir -p "$LINUX_VENDOR"
cp "$CARGO_TARGET_DIR_OVERRIDE/release/codex" "$LINUX_VENDOR/codex"
chmod +x "$LINUX_VENDOR/codex"

# Create placeholder directories for other platforms (binary not included)
mkdir -p "$VENDOR_DIR/aarch64-unknown-linux-musl/codex"
mkdir -p "$VENDOR_DIR/x86_64-apple-darwin/codex"
mkdir -p "$VENDOR_DIR/aarch64-apple-darwin/codex"
mkdir -p "$VENDOR_DIR/x86_64-pc-windows-msvc/codex"
mkdir -p "$VENDOR_DIR/aarch64-pc-windows-msvc/codex"
```

**Note:** This release will only include a working binary for Linux x86_64. macOS/Windows users need to build from source.

---

## Step 4: Implement Notification System

### 4.1 Replace `codex-rs/core/src/user_notification.rs`

Replace the entire file with:

```rust
use serde::Serialize;
use std::path::PathBuf;
use tracing::error;
use tracing::warn;

#[derive(Debug, Default)]
pub(crate) struct UserNotifier {
    notify_command: Option<Vec<String>>,
}

impl UserNotifier {
    pub(crate) fn notify(&self, notification: &UserNotification) {
        if let Some(notify_command) = &self.notify_command
            && !notify_command.is_empty()
        {
            self.invoke_notify(notify_command, notification)
        }
    }

    fn invoke_notify(&self, notify_command: &[String], notification: &UserNotification) {
        let Ok(json) = serde_json::to_string(&notification) else {
            error!("failed to serialise notification payload");
            return;
        };

        let mut command = std::process::Command::new(&notify_command[0]);
        if notify_command.len() > 1 {
            command.args(&notify_command[1..]);
        }
        command.arg(json);

        // Fire-and-forget – we do not wait for completion.
        if let Err(e) = command.spawn() {
            warn!("failed to spawn notifier '{}': {e}", notify_command[0]);
        }
    }

    pub(crate) fn new(notify: Option<Vec<String>>) -> Self {
        Self {
            notify_command: notify,
        }
    }
}

/// User can configure a program that will receive notifications. Each
/// notification is serialized as JSON and passed as an argument to the
/// program.
#[derive(Debug, Clone, PartialEq, Serialize)]
#[serde(tag = "type", rename_all = "kebab-case")]
#[allow(clippy::enum_variant_names)]
pub(crate) enum UserNotification {
    #[serde(rename_all = "kebab-case")]
    AgentTurnStart {
        thread_id: String,
        turn_id: String,
        cwd: String,
        /// Messages that the user sent to the agent to initiate the turn.
        input_messages: Vec<String>,
    },
    #[serde(rename_all = "kebab-case")]
    AgentTurnUserPrompt {
        thread_id: String,
        turn_id: String,
        cwd: String,
        prompt: UserPromptNotification,
    },
    #[serde(rename_all = "kebab-case")]
    AgentTurnComplete {
        thread_id: String,
        turn_id: String,
        cwd: String,
        /// Messages that the user sent to the agent to initiate the turn.
        input_messages: Vec<String>,
        /// The last message sent by the assistant in the turn.
        last_assistant_message: Option<String>,
    },
    #[serde(rename_all = "kebab-case")]
    AgentTurnStop {
        thread_id: String,
        turn_id: String,
        cwd: String,
        /// Messages that the user sent to the agent to initiate the turn.
        input_messages: Vec<String>,
    },
}

#[derive(Debug, Clone, PartialEq, Serialize)]
#[serde(tag = "prompt-type", rename_all = "kebab-case")]
pub(crate) enum UserPromptNotification {
    ExecApproval {
        command: Vec<String>,
        #[serde(skip_serializing_if = "Option::is_none")]
        reason: Option<String>,
    },
    ApplyPatchApproval {
        files: Vec<PathBuf>,
        #[serde(skip_serializing_if = "Option::is_none")]
        reason: Option<String>,
    },
}
```

### 4.2 Edit `codex-rs/core/src/codex.rs`

Add these methods to the `Session` impl block:

```rust
fn notify_turn_start_with_messages(
    &self,
    turn_context: &TurnContext,
    input_messages: Vec<String>,
) {
    self.notifier().notify(&UserNotification::AgentTurnStart {
        thread_id: self.conversation_id.to_string(),
        turn_id: turn_context.sub_id.clone(),
        cwd: turn_context.cwd.display().to_string(),
        input_messages,
    });
}

async fn notify_turn_start_from_history(&self, turn_context: Arc<TurnContext>) {
    let mut history = self.clone_history().await;
    let turn_input = history.get_history_for_prompt();
    let input_messages = collect_user_messages(&turn_input);
    self.notify_turn_start_with_messages(turn_context.as_ref(), input_messages);
}

fn notify_turn_user_prompt(&self, turn_context: &TurnContext, prompt: UserPromptNotification) {
    self.notifier()
        .notify(&UserNotification::AgentTurnUserPrompt {
            thread_id: self.conversation_id.to_string(),
            turn_id: turn_context.sub_id.clone(),
            cwd: turn_context.cwd.display().to_string(),
            prompt,
        });
}
```

**Call sites to add in codex.rs:**

1. In `request_command_approval`:
   ```rust
   self.notify_turn_user_prompt(
       turn_context,
       UserPromptNotification::ExecApproval {
           command: command.clone(),
           reason: reason.clone(),
       },
   );
   ```

2. In `request_patch_approval`:
   ```rust
   let prompt_files = changes.keys().cloned().collect::<Vec<PathBuf>>();
   self.notify_turn_user_prompt(
       turn_context,
       UserPromptNotification::ApplyPatchApproval {
           files: prompt_files,
           reason: reason.clone(),
       },
   );
   ```

3. In `resolve_approval`, after approval is handled:
   ```rust
   self.notify_turn_start_from_history(ctx).await;
   ```

4. In `run_task` loop, before processing:
   ```rust
   if !turn_start_notified {
       sess.notify_turn_start_with_messages(
           turn_context.as_ref(),
           turn_input_messages.clone(),
       );
       turn_start_notified = true;
   }
   ```

5. When turn completes (responses.is_empty()):
   ```rust
   sess.notifier()
       .notify(&UserNotification::AgentTurnComplete {
           thread_id: sess.conversation_id.to_string(),
           turn_id: turn_context.sub_id.clone(),
           cwd: turn_context.cwd.display().to_string(),
           input_messages: turn_input_messages,
           last_assistant_message: last_agent_message.clone(),
       });
   ```

### 4.3 Edit `codex-rs/core/src/tasks/mod.rs`

Add imports:
```rust
use crate::compact::collect_user_messages;
use crate::user_notification::UserNotification;
```

Add method to Session impl:
```rust
async fn notify_turn_stopped(self: &Arc<Self>, turn_context: Arc<TurnContext>) {
    let mut history = self.clone_history().await;
    let turn_input = history.get_history_for_prompt();
    let input_messages = collect_user_messages(&turn_input);

    self.notifier().notify(&UserNotification::AgentTurnStop {
        thread_id: self.conversation_id().to_string(),
        turn_id: turn_context.sub_id.clone(),
        cwd: turn_context.cwd.display().to_string(),
        input_messages,
    });
}
```

In `handle_task_abort`, after handling abort:
```rust
if matches!(reason, TurnAbortReason::Interrupted) {
    self.notify_turn_stopped(Arc::clone(&task.turn_context))
        .await;
}
```

---

## Step 5: Implement Branding Changes

### 5.1 Edit `codex-rs/tui/src/bottom_pane/footer.rs`

Add constant after imports:
```rust
const PRODUCT_NAME: &str = "codexAW";
```

Update `context_window_line` function to use PRODUCT_NAME:
```rust
fn context_window_line(percent: Option<i64>, used_tokens: Option<i64>) -> Line<'static> {
    let mut spans = vec![
        PRODUCT_NAME.cyan(),
        format!(" ({CODEX_CLI_VERSION})").dim(),
        " ".into(),
    ];
    // ... rest of function
}
```

### 5.2 Edit `codex-rs/tui/src/status/card.rs`

Find the line with "OpenAI Codex" and change to "codexAW":
```rust
Span::from("codexAW").bold(),
```

---

## Step 6: Implement Update/Release System Changes

### 6.1 Replace `codex-rs/tui/src/update_action.rs`

Replace the entire file with:

```rust
/// Update action the CLI should perform after the TUI exits.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum UpdateAction {
    /// Update via `npm install -g https://github.com/canuszczyk/codex/releases/latest/download/codexaw.tgz`.
    NpmGlobalLatest,
    /// Update via `bun install -g https://github.com/canuszczyk/codex/releases/latest/download/codexaw.tgz`.
    BunGlobalLatest,
    /// Update via `brew upgrade codex`.
    BrewUpgrade,
}

impl UpdateAction {
    /// Returns the list of command-line arguments for invoking the update.
    pub fn command_args(self) -> (&'static str, &'static [&'static str]) {
        match self {
            UpdateAction::NpmGlobalLatest => (
                "npm",
                &[
                    "install",
                    "-g",
                    "https://github.com/canuszczyk/codex/releases/latest/download/codexaw.tgz",
                ],
            ),
            UpdateAction::BunGlobalLatest => (
                "bun",
                &[
                    "install",
                    "-g",
                    "https://github.com/canuszczyk/codex/releases/latest/download/codexaw.tgz",
                ],
            ),
            UpdateAction::BrewUpgrade => ("brew", &["upgrade", "codex"]),
        }
    }

    /// Returns string representation of the command-line arguments for invoking the update.
    pub fn command_str(self) -> String {
        let (command, args) = self.command_args();
        shlex::try_join(std::iter::once(command).chain(args.iter().copied()))
            .unwrap_or_else(|_| format!("{command} {}", args.join(" ")))
    }
}

#[cfg(not(debug_assertions))]
pub(crate) fn get_update_action() -> Option<UpdateAction> {
    let _ = std::env::current_exe();
    let _managed_by_npm = std::env::var_os("CODEX_MANAGED_BY_NPM").is_some();
    let _managed_by_bun = std::env::var_os("CODEX_MANAGED_BY_BUN").is_some();

    // Custom fork does not perform automatic updates; always instruct users
    // to install via the published tarball instead.
    None
}

#[cfg(any(not(debug_assertions), test))]
fn detect_update_action(
    is_macos: bool,
    current_exe: &std::path::Path,
    managed_by_npm: bool,
    managed_by_bun: bool,
) -> Option<UpdateAction> {
    if managed_by_npm {
        Some(UpdateAction::NpmGlobalLatest)
    } else if managed_by_bun {
        Some(UpdateAction::BunGlobalLatest)
    } else if is_macos
        && (current_exe.starts_with("/opt/homebrew") || current_exe.starts_with("/usr/local"))
    {
        Some(UpdateAction::BrewUpgrade)
    } else {
        None
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn detects_update_action_without_env_mutation() {
        assert_eq!(
            detect_update_action(false, std::path::Path::new("/any/path"), false, false),
            None
        );
        assert_eq!(
            detect_update_action(false, std::path::Path::new("/any/path"), true, false),
            Some(UpdateAction::NpmGlobalLatest)
        );
        assert_eq!(
            detect_update_action(false, std::path::Path::new("/any/path"), false, true),
            Some(UpdateAction::BunGlobalLatest)
        );
        assert_eq!(
            detect_update_action(
                true,
                std::path::Path::new("/opt/homebrew/bin/codex"),
                false,
                false
            ),
            Some(UpdateAction::BrewUpgrade)
        );
        assert_eq!(
            detect_update_action(
                true,
                std::path::Path::new("/usr/local/bin/codex"),
                false,
                false
            ),
            Some(UpdateAction::BrewUpgrade)
        );
    }
}
```

### 6.2 Edit `codex-rs/tui/src/updates.rs`

Update these constants:
```rust
const LATEST_RELEASES_URL: &str =
    "https://api.github.com/repos/canuszczyk/codex/releases?per_page=20";
const RELEASE_TAG_PREFIXES: [&str; 2] = ["codexaw-v", "rust-v"];
```

### 6.3 Edit `codex-rs/tui/src/update_prompt.rs`

Find the release notes URL and update:
```rust
"https://github.com/canuszczyk/codex/releases"
```

---

## Step 7: Update Package Configuration

### Edit `codex-cli/package.json`

Add "codexaw" to the bin section:
```json
"bin": {
  "codex": "bin/codex.js",
  "codexaw": "bin/codex.js"
},
```

---

## Step 8: Update Documentation

### Edit `docs/config.md`

Add the notify section documentation (see backup branch for full content with examples).

---

## Step 9: Commit All Features

```bash
git add -A
git commit -m "feat: port all codexaw customizations from codexaw-pre-$ARGUMENTS

Features ported:
- Notification system (AgentTurnStart, AgentTurnUserPrompt, AgentTurnComplete, AgentTurnStop)
- Footer branding (codexAW)
- Status card branding (codexAW)
- Update URLs (canuszczyk/codex)
- Release tag prefixes (codexaw-v, rust-v)
- Package bin entry (codexaw)
- Release scripts (release_codexaw.sh, build_dist.sh)
- Devcontainer configuration"
```

## Step 10: Build and Verify

```bash
cargo build --workspace --manifest-path codex-rs/Cargo.toml
```

If there are test failures related to snapshots:
```bash
cargo insta review --manifest-path codex-rs/Cargo.toml
```

## Step 11: Report Results

- If build succeeds: Report success and list all features ported
- If build fails: Report errors and attempt to fix compilation issues

---

## Complete Feature Inventory

| Category | Feature | Files |
|----------|---------|-------|
| **Notifications** | AgentTurn events | user_notification.rs, codex.rs, tasks/mod.rs |
| **Branding** | Footer "codexAW" | footer.rs |
| **Branding** | Status card "codexAW" | status/card.rs |
| **Updates** | GitHub URLs | update_action.rs, updates.rs, update_prompt.rs |
| **Updates** | Tag prefixes | updates.rs |
| **Updates** | Disable auto-update | update_action.rs |
| **Package** | codexaw bin | package.json |
| **Release** | Build script | build_dist.sh |
| **Release** | Skip openai/codex download | build_dist.sh |
| **Release** | Release script | release_codexaw.sh |
| **DevEnv** | Container setup | .devcontainer/* |
| **Docs** | notify config | docs/config.md |
