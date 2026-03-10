# Session Management

amux manages Claude Code tmux sessions. Use these endpoints to start, import, stop, and interact with sessions.

## Base URL

```
http://localhost:8822
```

## List all sessions

```
GET /api/sessions
```

Response: array of session objects with `name`, `status`, `running`, `task_id`, `task_name`, etc.

## Start N new sessions bound to a task

```
POST /api/sessions/start
Content-Type: application/json

{
  "task_id": "fix-auth-a3f2b1c4",
  "count": 2,
  "dir": "/path/to/project",
  "desc": "Fix authentication module",
  "flags": "--dangerously-skip-permissions"
}
```

- `task_id` (required): The kanban task ID to bind these sessions to
- `count` (optional, default 1): Number of sessions to create (max 10)
- `dir` (optional): Working directory for the sessions
- `desc` (optional): Description shown in the dashboard
- `flags` (optional): Extra flags passed to Claude Code

Response:
```json
{"ok": true, "task_id": "fix-auth-a3f2b1c4", "sessions": ["fix-auth-a3-1", "fix-auth-a3-2"]}
```

This also moves the task to `doing` status and binds the sessions in kanban.md.

## Import an existing tmux session

```
POST /api/sessions/import
Content-Type: application/json

{
  "name": "my-existing-tmux-session",
  "task_id": "fix-auth-a3f2b1c4"
}
```

Or create a new task automatically:
```json
{
  "name": "my-existing-tmux-session",
  "title": "Work on authentication"
}
```

- `name` (required): Name of the existing tmux session
- `task_id` (optional): Bind to an existing task
- `title` (optional): If no `task_id`, creates a new `doing` task with this title

Response:
```json
{"ok": true, "name": "my-existing-tmux-session", "task_id": "fix-auth-a3f2b1c4"}
```

## Start a session (launch Claude Code)

```
POST /api/sessions/<name>/start
```

## Stop a session

```
POST /api/sessions/<name>/stop
```

## Send text/command to a session

```
POST /api/sessions/<name>/send
Content-Type: application/json

{"text": "Please fix the authentication bug in auth/oauth.py"}
```

## Peek at session output

```
GET /api/sessions/<name>/peek?lines=50
```

Returns last N lines of terminal output.

## Create a session (without starting Claude)

```
POST /api/sessions
Content-Type: application/json

{
  "name": "my-session",
  "dir": "/path/to/project",
  "desc": "Description"
}
```

## Workflow Example

```bash
# Create a task first
TASK=$(curl -s -X POST http://localhost:8822/api/board \
  -H "Content-Type: application/json" \
  -d '{"title":"Write tank battle game","status":"todo","priority":"P1"}')
TASK_ID=$(echo $TASK | python3 -c "import sys,json; print(json.load(sys.stdin)['id'])")

# Start 2 sessions bound to the task
curl -s -X POST http://localhost:8822/api/sessions/start \
  -H "Content-Type: application/json" \
  -d "{\"task_id\":\"$TASK_ID\",\"count\":2,\"dir\":\"/home/user/game\"}"

# List sessions to see them
curl -s http://localhost:8822/api/sessions | python3 -m json.tool

# Send a message to a session
curl -s -X POST http://localhost:8822/api/sessions/write-tank-battle-game-a3f2b1c4-1/send \
  -H "Content-Type: application/json" \
  -d '{"text":"Create index.html with a Tank Battle HTML5 game"}'
```
