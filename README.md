# llm-wiki-assistant

A personal LLM-powered wiki and assistant — your second brain, maintained by a Copilot CLI agent.

Based on [Andrej Karpathy's llm-wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## What is this?

A structured knowledge base where **you drop raw notes** and a **Copilot CLI agent** synthesizes, organizes, and maintains the wiki for you. The agent owns `wiki/`, you own `raw/`.

Think of it as: **LLM as CPU, your knowledge as RAM, this repo as the hard drive.**

## Quick Start

```bash
# 1. Fork or use this template
# 2. Open in VS Code / terminal with GitHub Copilot CLI
# 3. Tell the agent:
#    "ingest raw/my-notes.md"
#    "add idea: <your idea>"
#    "find everything about <topic>"
```

## Structure

```
raw/           ← you drop files here (agent reads, never modifies)
wiki/          ← agent writes and maintains all pages here
wiki/index.md  ← content catalog
wiki/log.md    ← append-only operation log
skills/        ← Copilot CLI skill definitions
artifacts/     ← demos, plans, presentations
tmp/           ← gitignored scratch workspace
AGENTS.md      ← agent instructions (the "OS" of this repo)
```

## Built-in Skills

| Skill | How to invoke |
|-------|--------------|
| Capture idea | "new idea: ..." |
| Export session | "export session" |
| Derive skill | "make a skill from [concept]" |

## Philosophy

- **You** capture raw thoughts → drop into `raw/`
- **Agent** synthesizes → writes `wiki/`
- **Wiki** = external memory across sessions
- **Skills** = reusable workflows (apps on the AI platform)

Inspired by [Karpathy's Software 3.0](https://www.youtube.com/watch?v=LCEmiRjPEtQ) — LLM as the new OS, prompts as programs.
