# Kanban Board Management

The amux board is backed by `~/.amux/kanban.md`. Use these HTTP endpoints to manage tasks.

## Base URL

```
http://localhost:8822
```

## List all tasks

```
GET /api/board
```

Response: array of task objects

```json
[
  {
    "id": "fix-auth-a3f2b1c4",
    "title": "Fix authentication bug",
    "status": "doing",
    "priority": "P0",
    "sessions": ["claude-1", "claude-2"],
    "desc": ""
  }
]
```

Status values: `doing`, `todo`, `backlog`, `done`, `discarded`
Priority values: `P0` (highest), `P1`, `P2`, `P3` (lowest)

## Create a task

```
POST /api/board
Content-Type: application/json

{
  "title": "Fix authentication bug",
  "status": "todo",
  "priority": "P1"
}
```

Response (201):
```json
{"id": "fix-auth-a3f2b1c4", "title": "Fix authentication bug", "status": "todo", ...}
```

## Move or update a task

```
PATCH /api/board/<id>
Content-Type: application/json

{"status": "doing"}
```

Fields you can update: `title`, `status`, `priority`, `sessions`

Examples:
- Move to doing: `{"status": "doing"}`
- Change priority: `{"priority": "P0"}`
- Update title: `{"title": "New title"}`
- Bind sessions: `{"sessions": ["claude-1", "claude-2"]}`

## Delete (discard) a task

```
DELETE /api/board/<id>
```

Response: `{"ok": true, "deleted": "<id>"}`

## Claim a task for a session

```
POST /api/board/<id>/claim
Content-Type: application/json

{"session": "my-session-name"}
```

Atomically moves task to `doing` and adds the session. Returns 409 if already claimed.

## List board statuses/columns

```
GET /api/board/statuses
```

Response: `[{"id": "backlog", "label": "Backlog"}, {"id": "todo", ...}, ...]`

## Clear all done tasks

```
POST /api/board/clear-done
```

Moves all `done` tasks to `discarded`.

## Workflow Example

```bash
# Create a task
TASK=$(curl -s -X POST http://localhost:8822/api/board \
  -H "Content-Type: application/json" \
  -d '{"title":"Write tank battle game","status":"todo","priority":"P1"}')
ID=$(echo $TASK | python3 -c "import sys,json; print(json.load(sys.stdin)['id'])")

# Move to doing
curl -s -X PATCH http://localhost:8822/api/board/$ID \
  -H "Content-Type: application/json" \
  -d '{"status":"doing"}'

# Mark done
curl -s -X PATCH http://localhost:8822/api/board/$ID \
  -H "Content-Type: application/json" \
  -d '{"status":"done"}'
```
