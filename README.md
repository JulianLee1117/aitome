# LLM Wiki

A personal knowledge base that compounds over time, built and maintained by LLMs.

Inspired by [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — instead of re-deriving answers from raw documents every time (traditional RAG), an LLM incrementally builds a structured, interlinked wiki. Knowledge compounds with each source you add.

## How it works

```
raw/           # You add source documents here. Never modified after creation.
wiki/          # LLM-generated pages. The LLM owns this entirely.
CLAUDE.md      # Schema file — defines structure, conventions, and workflows.
```

**Three operations:**

- **Ingest** — Drop a source into `raw/` (or paste a URL). The LLM reads it, creates or updates wiki pages, cites sources inline, and logs the activity.
- **Query** — Ask a question. The LLM answers from the wiki, citing pages. Good answers get filed back as new pages.
- **Lint** — Consistency check: orphan pages, missing citations, broken cross-references.

Every claim cites its source and date. When new info supersedes old, the old moves to a `### Previously` section — nothing is ever deleted.

## Quick start

1. Clone this repo into an [Obsidian](https://obsidian.md/) vault (or any markdown editor)
2. Open `CLAUDE.md` — this is the schema file that tells your LLM how to operate the wiki
3. Start a session with your LLM (e.g. Claude Code) in this directory
4. Feed it sources: YouTube URLs, articles, docs, tweets
5. Ask questions, watch the wiki grow

The schema in `CLAUDE.md` is opinionated but fully customizable. Edit the domain, page template, source types, and workflows to fit your use case.

## Designed for Obsidian

Pages use `[[wikilinks]]` for cross-references, powering Obsidian's graph view and backlinks. Works with any markdown editor, but Obsidian makes the knowledge graph navigable.

## Customization

`CLAUDE.md` is the only file you need to edit. Change:

- **Domain** — swap "AI tools & developer workflows" for whatever you're tracking
- **Source types** — add/remove handlers (PDFs, podcasts, research papers, etc.)
- **Page template** — adjust the structure to your preference
- **Staleness rules** — the default is "date sources, not pages" with append-only history

## Credit

Based on [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy (April 2026).
