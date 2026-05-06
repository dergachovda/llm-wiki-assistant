# Skill: Capture Idea

## Description

Captures a new idea from the user, saves a raw note, and creates a structured wiki entry in `wiki/ideas/`.

## Trigger

Any of:
- "add idea"
- "new idea"
- "capture idea"
- "I have an idea"

## Inputs

- `{{idea_concept}}` — the idea as described by the user (free text, short or long)

## Steps

1. **Clarify if needed** — if `{{idea_concept}}` is vague (fewer than ~10 words), ask one focused follow-up question to get enough detail to write a useful entry. Otherwise proceed immediately.

2. **Derive a slug** — convert the idea title to lowercase kebab-case (e.g. `modular-plugin-loader`).

3. **Write raw capture** — create `{{raw_dir}}/ideas/<slug>.md` with this template:

```markdown
# <Title>

> Captured: <YYYY-MM-DD>

## Raw Idea

<Verbatim or lightly cleaned version of what the user said>
```

4. **Write wiki entry** — create `{{wiki_dir}}/ideas/<slug>.md` with this template:

```markdown
# <Title>

> Status: `seed` | Captured: <YYYY-MM-DD>

## One-Line Summary

<Single sentence: what this idea does or solves>

## Concept

<2–4 sentences synthesizing the core idea. First-principles, no fluff.>

## Motivation

<Why this is worth exploring. What problem or gap does it address?>

## Open Questions

- <Question 1>
- <Question 2>

## Possible Next Steps

- <Action or experiment to validate/develop the idea>

## Sources

- `raw/ideas/<slug>.md`
```

5. **Update `{{wiki_dir}}/ideas/index.md`** — add a row:

```
| [<slug>.md](<slug>.md) | <Title> | <one-line summary> | seed | <YYYY-MM-DD> |
```

   If `wiki/ideas/index.md` does not exist yet, create it first:

```markdown
# Ideas Index

| Page | Title | Summary | Status | Captured |
|------|-------|---------|--------|----------|
```

6. **Append to `{{wiki_dir}}/log.md`**:

```
| <YYYY-MM-DD> | idea | Captured: <Title> → wiki/ideas/<slug>.md |
```

7. **Confirm to user** — reply with a one-line confirmation:
   > ✅ Idea captured: **<Title>** → `wiki/ideas/<slug>.md`

## Constraints

- Never overwrite an existing `wiki/ideas/<slug>.md`. If a slug collision occurs, append `-2`, `-3`, etc.
- `raw/ideas/` files are read-only after creation — never modify them.
- Keep the `Concept` section synthesis, not a copy-paste of the user's words.
- Status starts as `seed` for all new ideas. It can be updated later via the update workflow.
