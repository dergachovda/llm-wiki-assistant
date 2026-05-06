# AGENTS.md — LLM Wiki Assistant

This file defines the schema, workflows, and conventions for this LLM-maintained wiki.
Based on the [llm-wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy.

## Structure

```
raw/           ← source documents (user drops files here; LLM reads but never modifies)
wiki/          ← LLM-generated markdown pages (LLM owns; user reads)
wiki/index.md  ← content catalog: one row per wiki page
wiki/log.md    ← append-only chronological log of all operations
AGENTS.md      ← this file: schema, workflows, conventions
skills/        ← Copilot CLI skill definitions
artifacts/     ← ready demos, plans, presentations — linked to wiki entries
tmp/           ← gitignored agent scratch workspace (GUID subfolders per task)
```

## Scratch Workspace (tmp/)

When a task requires a scratch area (scaffolding a new repo, prototyping, downloading raw content):

1. Generate a GUID: use PowerShell `[System.Guid]::NewGuid().ToString()` or equivalent.
2. Create `tmp/<guid>/` and do all work inside it.
3. On completion, report the path and ask the user whether to clean it up.

Never use `tmp/` as permanent storage — it is safe to delete at any time.

## Variables

| Variable   | Value  |
|------------|--------|
| `wiki_dir` | `wiki` |
| `raw_dir`  | `raw`  |

## Skills Registry

| Trigger keywords                              | Skill file                         |
|-----------------------------------------------|------------------------------------|
| ingest                                        | *(inline — see Workflows below)*   |
| find, look up, query                          | *(inline — see Workflows below)*   |
| lint                                          | *(inline — see Workflows below)*   |
| update                                        | *(inline — see Workflows below)*   |
| add idea, new idea, capture idea, I have an idea | `skills/ideas/capture-idea.md`  |
| make a skill, derive a skill, generate a skill, implement as a skill | `skills/derive-skill-from-manifest.md` |
| export session, save session                  | `skills/export-session.md`         |

---

## Ownership Rules

- **`raw/`** — read-only for the LLM. Never modify, rename, or delete files in `raw/`.
- **`wiki/`** — LLM-owned. The LLM writes and maintains all pages here.
- **`artifacts/`** — LLM-owned. Stores ready demos, plans, presentations. Each artifact must link back to its wiki page. Update `artifacts/README.md` index when adding files.
  - **Artifact update order**: always update `presentation.md` first (source of truth), then sync `demo.html` from it. Never treat `demo.html` as the source of truth.
  - All artifacts in the same `artifacts/<slug>/` folder must stay in sync with each other.
- **`AGENTS.md`** — co-evolved by user + LLM over time. Edit to add project-specific conventions.

---

## Workflows

### Ingest

When asked to **ingest** a file or set of files from `raw/`:

1. Read the source file(s) from `raw/`.
2. Identify the relevant wiki page(s) to create or update (use kebab-case filenames, e.g. `neural-networks.md`).
3. Write or update the wiki page(s) in `wiki/<slug>.md`:
   - Start each page with YAML frontmatter with `tags:`, then a `# Title` H1 heading.
   - Synthesize the information clearly; do not copy text verbatim.
   - Cite the source file(s) at the bottom under `## Sources`.
4. Update `wiki/index.md` — add or refresh the row for this page.
5. Append to `wiki/log.md`: `| YYYY-MM-DD | ingest | <source-file> → wiki/<slug>.md |`

### Query

When asked to **find**, **look up**, or **query** information:

1. Read `wiki/index.md` to locate relevant pages (use Tags column for fast filtering).
2. Read the relevant `wiki/*.md` pages.
3. Answer the question from wiki content. Cite the page(s) used.
4. If the answer is not in the wiki, say so and suggest which `raw/` file(s) to ingest.

### Lint

When asked to **lint** the wiki:

1. Read `wiki/index.md` — verify every listed page file exists on disk.
2. Scan `wiki/*.md` — verify every page file is listed in `wiki/index.md`.
3. List files in `raw/` — flag any not referenced by any wiki page.
4. Report three categories:
   - **Broken index entries** — rows in index pointing to missing files
   - **Orphan pages** — page files not listed in index
   - **Un-ingested raw files** — source documents with no corresponding wiki page

### Update

When asked to **update** a wiki page or the wiki in general:

1. Read the existing page from `wiki/<slug>.md`.
2. Apply the requested update.
3. Refresh the `last-updated` date in `wiki/index.md`.
4. Append to `wiki/log.md`: `| YYYY-MM-DD | update | wiki/<slug>.md — <reason> |`

**When asked to update the wiki generally (no specific page):**

1. Run a full lint — check for un-ingested `raw/` files.
2. Ingest any new files found in `raw/` that have no corresponding wiki page.
3. Sync `wiki/index.md` to reflect all pages currently on disk.

---

## Wiki Page Conventions

- Wiki page filenames: lowercase kebab-case, e.g. `neural-networks.md`.
- Each wiki page starts with a YAML frontmatter block with `tags`:

```markdown
---
tags: [tag1, tag2, tag3]
---

# Title
```

- Tags are lowercase, single words or hyphenated (e.g. `llm`, `workflow`, `learning`).
- `wiki/index.md` table columns: `| Page | Title | Sources | Tags | Last Updated |`
- Tags in `wiki/index.md` mirror the frontmatter `tags` field (comma-separated string).
- Use tags consistently — search: `grep "tag" wiki/index.md`
- `wiki/log.md` table columns: `| Date | Operation | Details |`
- Never delete wiki pages — mark stale content with a `> **Note:** Stale as of YYYY-MM-DD` callout.
- `raw/` is never modified by the LLM — not even to rename or reorganize files.
- Write in the Karpathy style: concrete, first-principles, minimal jargon.
