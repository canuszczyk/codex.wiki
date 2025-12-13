# Port Release Guide

This guide explains how to port codexAW features to a new upstream OpenAI Codex release.

## Overview

When OpenAI releases a new version of Codex (e.g., `rust-v0.73.0`), we need to:

1. Backup the current `codexaw` branch
2. Create a fresh branch from the new release tag
3. Re-implement all codexAW customizations
4. Verify the build

## Prerequisites

- On the `codexaw` branch
- Clean working tree (no uncommitted changes)
- Target release tag exists (e.g., `rust-v0.73.0`)

## Quick Start

Use the port-release prompt:

```
/project:port-release rust-v0.73.0
```

This runs the automated porting process defined in `codexreserved/port-release.md`.

## Manual Process

If you need to port manually, follow these steps:

### Step 1: Backup Current Branch

```bash
git branch -m codexaw codexaw-pre-rust-v0.73.0
```

### Step 2: Create New Branch

```bash
git checkout -b codexaw rust-v0.73.0
```

### Step 3: Restore Reserved Files

```bash
git checkout codexaw-pre-rust-v0.73.0 -- .devcontainer/
git checkout codexaw-pre-rust-v0.73.0 -- codexreserved/
git checkout codexaw-pre-rust-v0.73.0 -- release_codexaw.sh
git checkout codexaw-pre-rust-v0.73.0 -- build_dist.sh
git commit -m "feat: restore devcontainer, release scripts, and reserved files"
```

### Step 4: Implement Features

Re-implement each feature category. See [[CodexAW Features]] for the complete list.

#### Notification System

1. Replace `codex-rs/core/src/user_notification.rs` with full implementation
2. Add notification methods to `codex-rs/core/src/codex.rs`
3. Add `notify_turn_stopped` to `codex-rs/core/src/tasks/mod.rs`

#### Branding

1. Add `PRODUCT_NAME` constant to `footer.rs`
2. Update `context_window_line` to use `PRODUCT_NAME`
3. Change "OpenAI Codex" to "codexAW" in `card.rs`

#### Update System

1. Replace `update_action.rs` with canuszczyk URLs
2. Update constants in `updates.rs`
3. Update release notes link in `update_prompt.rs`

#### Package

1. Add "codexaw" to bin section in `package.json`

### Step 5: Commit

```bash
git add -A
git commit -m "feat: port all codexaw customizations from codexaw-pre-rust-v0.73.0"
```

### Step 6: Build and Verify

```bash
cargo build --workspace --manifest-path codex-rs/Cargo.toml
```

If snapshot tests fail:
```bash
cargo insta review --manifest-path codex-rs/Cargo.toml
```

## Troubleshooting

### Merge Conflicts

If upstream made changes to files we modify:

1. Check the backup branch for our implementation
2. Understand the upstream changes
3. Merge our customizations with their changes
4. Test thoroughly

### Build Failures

Common issues:

| Error | Solution |
|-------|----------|
| Missing imports | Check backup branch for required `use` statements |
| Type mismatches | Upstream may have changed types; adapt our code |
| Missing methods | Upstream may have refactored; find equivalent |

### Snapshot Test Failures

After branding changes, snapshots will fail:

```bash
cargo insta review --manifest-path codex-rs/Cargo.toml
```

Review each change and accept if it shows "codexAW" branding.

## Verification Checklist

After porting, verify:

- [ ] `cargo build --workspace` succeeds
- [ ] `cargo test --workspace` passes (after snapshot updates)
- [ ] Footer shows "codexAW (version)"
- [ ] Status card shows "codexAW"
- [ ] `codexaw` command works after npm install
- [ ] Notifications work with configured handler

## Post-Port Tasks

1. **Push the new branch:**
   ```bash
   git push -u origin codexaw
   ```

2. **Create a release:**
   ```bash
   ./release_codexaw.sh
   ```

3. **Update documentation** if any features changed

4. **Close the port issue** on GitHub

## Backup Branch Naming

Backup branches follow the pattern: `codexaw-pre-{RELEASE_TAG}`

Examples:
- `codexaw-pre-rust-v0.72.0`
- `codexaw-pre-rust-v0.73.0`

These branches preserve the complete feature implementation for reference.

## Feature Reference Location

The complete implementation code is embedded in:

```
codexreserved/port-release.md
```

This file contains all code snippets needed to re-implement features without referencing the backup branch.
