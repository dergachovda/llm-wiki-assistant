# skill: export-session

**Description**: Exports the current session context — key decisions, captured ideas, file changes, and next steps — into a human-readable `wiki/sessions/<date>-<slug>.md` file so future sessions can restore context without relying on the SQL session store.

## Trigger

Any of:
- "export session"
- "save session"
- "зафіксуй сесію"
- "збережи контекст сесії"

## When to Use

Use at the end of a working session, or when the user wants to ensure context survives into future sessions across different agents or environments.

## Steps

### 1. Gather session data

Query the session store for the current session's latest checkpoint:

```sql
SELECT checkpoint_number, title, overview, work_done, technical_details, important_files, next_steps
FROM checkpoints
WHERE session_id = '<current_session_id>'
ORDER BY checkpoint_number DESC
LIMIT 1
```

Also query recent turns for key decisions:

```sql
SELECT turn_index, user_message, assistant_response
FROM turns
WHERE session_id = '<current_session_id>'
ORDER BY turn_index DESC
LIMIT 20
```

> Note: If session_id is unknown, use `SELECT id FROM sessions ORDER BY created_at DESC LIMIT 1` to find it.

### 2. Derive a slug

Ask the user (or infer from checkpoint title): what was the main theme of this session?  
Convert to kebab-case slug, e.g. `meetup-demo-prep`, `llm-from-scratch-kickoff`.

### 3. Write the session export file

Create `wiki/sessions/<YYYY-MM-DD>-<slug>.md`:

```markdown
# Session: <Title>

> Date: <YYYY-MM-DD> | Session ID: <session_id>

## Overview

<2–4 sentences: what was the goal, what was accomplished>

## Key Decisions

- <Decision 1 — what was decided and why>
- <Decision 2>
- ...

## Ideas Captured

| Slug | Title | Status |
|------|-------|--------|
| [<slug>](../ideas/<slug>.md) | <Title> | <seed/enrich/review> |

## Files Changed

| File | Operation |
|------|-----------|
| `wiki/ideas/<slug>.md` | created |
| `artifacts/.../demo.html` | updated |

## Open Questions / Blockers

- <Question or blocker left unresolved>

## Next Steps

- <Next action item>

## How to Resume

In a new session, say:
> "Read wiki/sessions/<date>-<slug>.md and continue from where we left off"
```

### 4. Update wiki/sessions/index.md

Add a row to the sessions index (create if not exists):

```markdown
# Sessions Index

| Date | File | Summary |
|------|------|---------|
```

Row to add:
```
| <YYYY-MM-DD> | [<date>-<slug>.md](<date>-<slug>.md) | <one-line summary> |
```

### 5. Append to wiki/log.md

```
| <YYYY-MM-DD> | session-export | Session exported → wiki/sessions/<date>-<slug>.md |
```

### 6. Confirm to user

Reply:
> ✅ Session exported: `wiki/sessions/<date>-<slug>.md`  
> In a new session, say: *"Read wiki/sessions/<date>-<slug>.md and continue"*

## Constraints

- Never overwrite an existing session export. If file exists, append `-2`, etc.
- Extract key decisions from the conversation, not just file lists.
- Keep "How to Resume" section — it's the most important part for future sessions.
- `wiki/sessions/` is LLM-owned (same as `wiki/`).
