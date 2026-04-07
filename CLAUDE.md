# LLM Wiki — Schema & Conventions

This is an LLM-generated personal knowledge base following the LLM Wiki pattern.
Domain: AI tools, coding techniques, developer workflows (Claude Code, MCPs, agentic coding, prompt engineering, libraries, ML concepts).

---

## Architecture

```
raw/           # Immutable source documents. User adds these. Never modify.
wiki/          # LLM-generated markdown. LLM owns this entirely.
CLAUDE.md      # This file. Schema, conventions, workflows.
```

## Wiki Structure

Flat by default. Create subfolders only when a topic accumulates 5+ pages.

### Reserved files
- `wiki/index.md` — Master topic index. Every wiki page is listed here.
- `wiki/log.md` — Append-only activity log (ingests, major edits, queries filed back).

### Page conventions
- One concept per page. Filename: `kebab-case.md` (e.g., `claude-code-mcp-setup.md`).
- Pages are **not dated**. Sources referenced within them are.
- Every factual claim cites source + publish date inline: `"Use claude mcp add (Anthropic docs, 2026-03)"`.
- Version-pin tool-specific claims when possible: `"Works with Claude Code v1.2+"`.
- **IMPORTANT — Use Obsidian `[[wikilinks]]` for all cross-references** between wiki pages. Use `[[page-name]]` or `[[page-name|display text]]` syntax. Link the first mention of another wiki topic on each page. This powers Obsidian's graph view and backlinks. **Every page you create or update must link to all relevant existing wiki pages.** Missing wikilinks break the knowledge graph — treat this as a hard requirement, not a nice-to-have.

### Page template

```markdown
# Page Title

Brief description of the topic.

---

<content organized with ## and ### headings>

Every claim cites (source, date).

### Previously

Superseded info moves here, oldest at bottom. Never delete.

---

**Sources**
- Source Title (published YYYY-MM) — brief description of what it contributed
```

The `### Previously` section and `**Sources**` footer appear only when relevant. Don't add empty placeholders.

## Staleness Rules

One rule: **date the sources, not the pages.**

- Inline parenthetical citations on claims: `(Source Name, YYYY-MM)`.
- When new info supersedes old on a page: new info goes first, old moves under `### Previously`.
- Contradictions: show both with dates and a brief note on why they might differ. Don't resolve — let the user decide.
- Never delete old info. Append-only evolution.
- No status fields, freshness scores, or automated expiry.

## Workflows

### Ingest

Triggered when user adds a file to `raw/`, pastes content, or shares a URL.

0. Save the source to `raw/`:
   - **YouTube videos**: Fetch transcript, save to `raw/youtube-<kebab-title>-<YYYY-MM-DD>.md` with YAML frontmatter (url, video_id, publish_date). Write the file directly — do not pass the full transcript through chat context.
   - **Articles/other**: Save the original text to `raw/` with a descriptive filename.
1. Read the source. For YouTube transcripts: extract signal, ignore filler/sponsors/repeated content.
2. Determine the source's original publish date:
   - **YouTube videos**: Run `curl -s "VIDEO_URL" | grep -oE '"publishDate":"[^"]*"' | head -1` to extract the exact publish date from page metadata. This is reliable and needs no API key.
   - **Other sources**: Use metadata, filename, context clues, or ask user.
3. Identify topics covered. For each topic:
   - If a wiki page exists: update it. New info first, old info to `### Previously` if superseded. Add source to footer.
   - If no page exists: create one following the page template.
4. Update `wiki/index.md` with any new pages.
5. Append to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] ingest | Source Title (published: YYYY-MM)
   - Created: page-name.md
   - Updated: other-page.md — added section on X
   ```

### Query

User asks a question. Answer using wiki pages + raw sources.

- Cite which wiki pages / raw sources informed the answer.
- If the answer is substantial and reusable, ask: "Want me to file this into the wiki?"
- If filed, follow the ingest update flow and log it.

### Lint

Periodic consistency check (run on request or when things feel off):

- Every wiki page is listed in `wiki/index.md`.
- Every wiki page has at least one source citation.
- No orphan raw files (every raw file has been ingested and logged).
- `### Previously` sections are ordered newest-first.
- Flag any claims missing source citations.

## Source Types & Handling

| Type | Notes |
|---|---|
| YouTube transcript | Messy auto-captions. Extract signal, ignore filler/sponsors. Often the richest source. Fetch publish date via `curl` + grep (see Ingest step 2). Fix common misheard terms (e.g., "cloud code" → "Claude Code"). |
| Article / blog post | Usually clean. Watch for outdated tool versions. |
| Tweet thread | Terse. Expand abbreviations, preserve key insight. |
| Documentation excerpt | Authoritative but version-specific. Always note the version. |

## Session Continuity

Any future session should:
1. Read this file first.
2. Read `wiki/index.md` to understand current coverage.
3. Read `wiki/log.md` to understand recent activity.
4. Then proceed with whatever the user needs.
