# Notification System

The codexAW notification system emits JSON events for agent lifecycle, enabling external integrations like desktop notifications, logging, and automation.

## Configuration

Add to `~/.codex/config.toml`:

```toml
notify = ["python3", "/path/to/your/notify.py"]
```

The specified program receives each notification as a JSON string argument.

## Event Types

### agent-turn-start

Emitted when a user submission begins processing.

```json
{
  "type": "agent-turn-start",
  "thread-id": "b5f6c1c2-1111-2222-3333-444455556666",
  "turn-id": "12345",
  "cwd": "/Users/alice/projects/example",
  "input-messages": ["Rename `foo` to `bar` and update the callsites."]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Always `"agent-turn-start"` |
| `thread-id` | string | Session identifier for correlating turns |
| `turn-id` | string | Unique identifier for this turn |
| `cwd` | string | Working directory path |
| `input-messages` | string[] | User messages that initiated the turn |

### agent-turn-user-prompt

Emitted when the agent is waiting for user approval.

```json
{
  "type": "agent-turn-user-prompt",
  "thread-id": "b5f6c1c2-1111-2222-3333-444455556666",
  "turn-id": "12345",
  "cwd": "/Users/alice/projects/example",
  "prompt": {
    "prompt-type": "exec-approval",
    "command": ["bash", "-lc", "git push origin main"],
    "reason": "Command needs approval"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Always `"agent-turn-user-prompt"` |
| `thread-id` | string | Session identifier |
| `turn-id` | string | Turn identifier |
| `cwd` | string | Working directory |
| `prompt` | object | Approval request details |

#### Prompt Types

**exec-approval** - Command execution approval:
```json
{
  "prompt-type": "exec-approval",
  "command": ["bash", "-lc", "rm -rf node_modules"],
  "reason": "Potentially destructive command"
}
```

**apply-patch-approval** - File modification approval:
```json
{
  "prompt-type": "apply-patch-approval",
  "files": ["/path/to/file1.rs", "/path/to/file2.rs"],
  "reason": "Modifying multiple files"
}
```

### agent-turn-complete

Emitted when the agent finishes responding.

```json
{
  "type": "agent-turn-complete",
  "thread-id": "b5f6c1c2-1111-2222-3333-444455556666",
  "turn-id": "12345",
  "cwd": "/Users/alice/projects/example",
  "input-messages": ["Rename `foo` to `bar` and update the callsites."],
  "last-assistant-message": "Rename complete and verified `cargo build` succeeds."
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Always `"agent-turn-complete"` |
| `thread-id` | string | Session identifier |
| `turn-id` | string | Turn identifier |
| `cwd` | string | Working directory |
| `input-messages` | string[] | Original user messages |
| `last-assistant-message` | string? | Final assistant response (may be null) |

### agent-turn-stop

Emitted when a running turn is cancelled (e.g., user pressed Esc).

```json
{
  "type": "agent-turn-stop",
  "thread-id": "b5f6c1c2-1111-2222-3333-444455556666",
  "turn-id": "54321",
  "cwd": "/Users/alice/projects/example",
  "input-messages": ["hello world"]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Always `"agent-turn-stop"` |
| `thread-id` | string | Session identifier |
| `turn-id` | string | Turn identifier |
| `cwd` | string | Working directory |
| `input-messages` | string[] | Messages from the interrupted turn |

## Example Handler Script

Here's a Python script that sends desktop notifications using `terminal-notifier` on macOS:

```python
#!/usr/bin/env python3

import json
import subprocess
import sys


def main() -> int:
    if len(sys.argv) != 2:
        print("Usage: notify.py <NOTIFICATION_JSON>")
        return 1

    try:
        notification = json.loads(sys.argv[1])
    except json.JSONDecodeError:
        return 1

    match notification_type := notification.get("type"):
        case "agent-turn-start":
            title = "Codex: Turn Started"
            input_messages = notification.get("input-messages", [])
            message = " ".join(input_messages)[:100]
        case "agent-turn-complete":
            assistant_message = notification.get("last-assistant-message")
            if assistant_message:
                title = f"Codex: {assistant_message[:50]}"
            else:
                title = "Codex: Turn Complete!"
            input_messages = notification.get("input-messages", [])
            message = " ".join(input_messages)[:100]
        case "agent-turn-stop":
            title = "Codex: Turn Stopped"
            input_messages = notification.get("input-messages", [])
            message = " ".join(input_messages)[:100]
        case "agent-turn-user-prompt":
            prompt = notification.get("prompt", {})
            prompt_type = prompt.get("prompt-type", "action")
            title = "Codex: Approval Requested"
            message = f"Awaiting your response for {prompt_type}"
        case _:
            print(f"Unknown notification type: {notification_type}")
            return 0

    thread_id = notification.get("thread-id", "")

    subprocess.run(
        [
            "terminal-notifier",
            "-title", title,
            "-message", message,
            "-group", f"codex-{thread_id}",
            "-ignoreDnD",
        ],
        check=False
    )

    return 0


if __name__ == "__main__":
    sys.exit(main())
```

## Use Cases

### Desktop Notifications

Alert when tasks complete or need approval:
- macOS: `terminal-notifier`, `osascript`
- Linux: `notify-send`
- Windows: PowerShell toast notifications

### Logging

Append events to a log file for debugging or auditing:

```python
#!/usr/bin/env python3
import json
import sys
from datetime import datetime

notification = json.loads(sys.argv[1])
with open("/var/log/codex-events.jsonl", "a") as f:
    f.write(json.dumps({
        "timestamp": datetime.utcnow().isoformat(),
        **notification
    }) + "\n")
```

### Automation

Trigger actions based on events:
- Send Slack messages on completion
- Update a dashboard
- Trigger CI/CD pipelines
- Play sounds

### Integration with Agent Watch

codexAW integrates with external monitoring systems via the notify hook:

```toml
notify = ["/usr/bin/env", "python3", "/home/vscode/.agent-watch-hooks/agent_watch_event_bridge.py", "--source-app", "CodexCLI"]
```

## Implementation Details

### Architecture

```
User Action → Session → UserNotifier → External Program
                ↓
            JSON payload
```

### Code Locations

| Component | File | Purpose |
|-----------|------|---------|
| `UserNotifier` | `user_notification.rs` | Serializes and sends notifications |
| `UserNotification` | `user_notification.rs` | Enum defining event types |
| `UserPromptNotification` | `user_notification.rs` | Enum for approval prompt types |
| Session methods | `codex.rs` | `notify_turn_start_*`, `notify_turn_user_prompt` |
| Task abort | `tasks/mod.rs` | `notify_turn_stopped` |

### Serialization

All notifications use:
- `#[serde(tag = "type", rename_all = "kebab-case")]` for the type field
- `#[serde(rename_all = "kebab-case")]` for field names
- JSON output via `serde_json::to_string`

## TUI Notifications

Separate from the `notify` hook, the TUI has built-in notifications using terminal escape codes:

```toml
[tui]
notifications = ["agent-turn-complete", "approval-requested"]
```

This uses OSC 9 escape sequences and doesn't require an external program. Not all terminals support this feature.

## Comparison

| Feature | `notify` | `tui.notifications` |
|---------|----------|---------------------|
| Mechanism | External program | Terminal escape codes |
| Events | All 4 types | `agent-turn-complete`, `approval-requested` |
| Customization | Full (any program) | Limited (terminal support) |
| Use case | Automation, logging | Quick desktop alerts |

Both can be enabled simultaneously.
