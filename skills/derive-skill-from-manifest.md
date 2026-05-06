# Skill: Derive Skill from Manifest

**Description**: Reads a concept manifest and derives a concrete, context-specific skill implementation for the current repository.

## Trigger

Any of:
- "make a skill based on [manifest/concept]"
- "derive a skill from [manifest/concept]"
- "generate a skill from [manifest]"
- "implement [concept] as a skill"

## Inputs

- `{{manifest_source}}` — URL, file path, or inline text of the concept manifest

## Steps

1. **Read the manifest** — fetch or read `{{manifest_source}}`. If no source is provided, use the canonical manifest at `https://github.com/dergachovda/concept-driven-agents/blob/main/CONCEPT.md`. Extract:
   - **Goal** — the single-sentence intent
   - **Success criteria** — what a correct outcome looks like
   - **Constraints** — things that must always be true
   - **Out of scope** — explicit exclusions

2. **Inspect current context** — survey the repo:
   - Directory structure (what folders exist, what conventions are in use)
   - Available tools (git, gh, python, node, etc. — check with `where`/`Get-Command`)
   - Existing skill conventions (look at `skills/` for format patterns)
   - Any `AGENTS.md` or similar workflow definitions

3. **Derive a slug** — lowercase kebab-case name for the skill based on the manifest goal (e.g. `init-llm-wiki`).

4. **Write the skill file** at `skills/<slug>.md` using this structure:

   ```markdown
   # Skill: <Title>

   **Description**: <one sentence — used by agent to decide when to invoke>

   ## Trigger
   <phrases that should invoke this skill>

   ## Inputs
   <named placeholders the skill needs>

   ## Steps
   <numbered, concrete, tool-specific steps tailored to this repo's context>

   ## Constraints
   <hard rules derived from the manifest constraints>

   ## Manifest Source
   - Source: https://github.com/dergachovda/concept-driven-agents/blob/main/CONCEPT.md
   - Version: 1.0
   - Manifest hash: `890c7c01b4656be8ca8a67e62614ee886be0c9ef`
   - Derived on: <YYYY-MM-DD>

   > ⚠️ This skill is a derived artifact. The manifest is the source of truth.
   > Re-derive if the manifest version or hash changes, or if repo context shifts.
   ```

5. **Validate against manifest** — before saving, verify:
   - Every manifest constraint is reflected in the skill's `## Constraints` section
   - The skill's steps, if executed, would satisfy the manifest's success criteria
   - No step encodes anything explicitly marked as out of scope

6. **Confirm to user**:
   > ✅ Skill derived: **<Title>** → `skills/<slug>.md`
   > Manifest: `{{manifest_source}}`
   > Re-derive this skill if the manifest changes or the repo context shifts.

## Constraints

- Never modify the source manifest — it is read-only input.
- Steps must be concrete and executable in the current context — no generic placeholders.
- If the manifest is ambiguous, ask one focused clarifying question before proceeding.
- If a derived skill already exists at the target path, ask the user whether to overwrite or create a versioned copy (e.g. `<slug>-2.md`).
- The `## Manifest Source` section is mandatory — it preserves the link between concept and implementation.
