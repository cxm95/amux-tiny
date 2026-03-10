# Task Progress Files

Each kanban task has a progress log file at `~/.amux/tasks/<task-id>.md`. The amux server automatically appends LLM-generated summaries from session output every ~10 minutes.

## Base URL

```
http://localhost:8822
```

## Read task progress

```
GET /api/tasks/<task-id>
```

Response:
```json
{
  "id": "fix-auth-a3f2b1c4",
  "content": "# fix-auth-a3f2b1c4: Fix authentication bug\n\n## Progress Log\n\n### 2026-03-10 14:30 · claude-1\nFixed OAuth callback handler..."
}
```

The `content` field is the raw markdown of the progress file.

## Trigger LLM snapshot (manual)

```
POST /api/tasks/<task-id>/snapshot
```

Immediately triggers LLM summarization for all sessions bound to this task. The amux server:
1. Captures the last 100 lines from each bound tmux session
2. Calls Claude Haiku to generate a 2-4 sentence Chinese summary
3. Appends the summary to `~/.amux/tasks/<task-id>.md`

Response:
```json
{"ok": true, "results": [{"session": "claude-1", "ok": true}, {"session": "claude-2", "ok": true}]}
```

## Progress file format

```markdown
# fix-auth-a3f2b1c4: Fix authentication bug

## Progress Log

### 2026-03-10 14:30 · claude-1
修复了OAuth回调处理器。修改了`auth/oauth.py`中的token刷新逻辑，
处理了edge case。下一步：测试Google登录流程。

### 2026-03-10 14:45 · claude-2
编写认证流程的单元测试。创建了`tests/test_auth.py`，
包含15个测试用例，覆盖正常和异常路径。
```

## Workflow Example

```bash
# Get current progress on a task
curl -s http://localhost:8822/api/tasks/fix-auth-a3f2b1c4 | python3 -c "
import sys, json
data = json.load(sys.stdin)
print(data['content'])
"

# Trigger manual snapshot
curl -s -X POST http://localhost:8822/api/tasks/fix-auth-a3f2b1c4/snapshot | python3 -m json.tool

# Read the progress file directly
cat ~/.amux/tasks/fix-auth-a3f2b1c4.md
```

## Using progress for coordination

When managing multiple sessions working on the same task, read the progress file before sending new instructions to avoid duplicate work:

```bash
# Before sending a new task to a session, check what's been done
PROGRESS=$(curl -s http://localhost:8822/api/tasks/$TASK_ID | python3 -c "import sys,json; print(json.load(sys.stdin)['content'])")

# Then send targeted instructions based on current state
curl -s -X POST http://localhost:8822/api/sessions/$SESSION/send \
  -H "Content-Type: application/json" \
  -d "{\"text\":\"Based on progress so far, please now focus on testing. See: $TASK_ID\"}"
```
