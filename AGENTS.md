# AGENTS.md — Personal Knowledge Base Schema

This is a personal knowledge base (LLM Wiki) following the pattern described by Andrej Karpathy. The LLM agent maintains this wiki; the human curates sources, asks questions, and guides direction.

## Architecture

```
my_wiki/
├── AGENTS.md              # This file — schema and instructions
├── raw/                   # Immutable source documents (never modified)
│   └── assets/            # Images and attachments for sources
├── wiki/                  # LLM-maintained markdown knowledge base
│   ├── index.md           # Master catalog of all pages
│   ├── log.md             # Chronological append-only log of all operations
│   ├── entities/          # People, organizations, products, places
│   ├── concepts/          # Ideas, frameworks, theories, terminology
│   ├── sources/           # One summary page per ingested source
│   ├── synthesis/         # Cross-cutting analysis, comparisons, theses
│   └── queries/           # Saved answers to important questions
└── output/                # Polished exports — reports, slides, summaries
```

## Core Principles

1. **The wiki is a persistent, compounding artifact.** Cross-references, contradictions, and synthesis are built once and kept current — not re-derived on every query.

2. **Raw sources are immutable.** Never modify files in `raw/`. Read them for ingestion, cite them in wiki pages, but never edit them.

3. **The LLM writes the wiki.** The human directs, curates sources, asks questions, and reviews. The LLM does the summarizing, filing, cross-referencing, and maintenance.

4. **Good answers get filed.** When a query produces a valuable synthesis, comparison, or insight, persist it as a new wiki page. Don't let it vanish into chat history.

## Page Conventions

### Frontmatter
Every wiki page starts with YAML frontmatter:

```yaml
---
title: "Page Title"
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
source: "raw/filename.md"  # optional, for source pages
aliases: []                # optional, alternate titles
---
```

Update the `updated` field whenever you modify a page.

### Wikilinks
Use Obsidian-style wikilinks for cross-references: `[[Page Title]]` or `[[Page Title|display text]]`.

### Page Types

**Source pages** (`wiki/sources/`): One per ingested source. Include:
- Source metadata (author, date, URL if applicable)
- Key takeaways (3-5 bullet points)
- Notable claims and data points
- Link to the raw source file

**Entity pages** (`wiki/entities/`): For people, organizations, products, places. Include:
- What/who it is
- Why it matters
- Connections to other entities and concepts
- Key facts and timeline

**Concept pages** (`wiki/concepts/`): For ideas, frameworks, theories. Include:
- What it is and where it comes from
- Core claims or mechanisms
- Evidence for and against
- Relation to other concepts

**Synthesis pages** (`wiki/synthesis/`): Cross-cutting analysis. Include:
- Thesis or question
- Evidence assembled from multiple sources
- Contradictions and unresolved issues
- Conclusions (if any) or open questions

**Query pages** (`wiki/queries/`): Saved answers to important questions. Include:
- The original question
- Answer with citations to source and entity pages
- Date answered

## Operations

### 1. Ingest
When given a new source file in `raw/`:

1. Read the source file thoroughly.
2. Discuss key takeaways with the user — what stood out, what's important.
3. Create a source summary page in `wiki/sources/<source-name>.md`.
4. Update `wiki/index.md` with an entry for the new source.
5. Identify any new entities, concepts, or claims. Create or update relevant pages in `wiki/entities/` and `wiki/concepts/`.
6. If the source contradicts existing claims, update affected pages and flag the contradiction.
7. If the source strengthens existing claims, note it on the relevant pages.
8. Check if any synthesis pages need updating.
9. Append an entry to `wiki/log.md` documenting what was done.
10. Report to the user: what new pages were created, what existing pages were updated.

### 2. Query
When the user asks a question:

1. Read `wiki/index.md` to identify relevant pages.
2. Read the identified pages.
3. Synthesize an answer with citations (wikilinks) to source pages.
4. Ask the user if they want the answer filed as a query page. If yes, create it in `wiki/queries/`.
5. Add new entities, concepts, or insights discovered during querying back to the wiki.
6. Update `wiki/log.md`.

### 3. Lint
When asked to health-check the wiki:

1. Check for contradictions between pages. Flag them clearly.
2. Look for stale claims that newer sources may have superseded.
3. Identify orphan pages (no inbound wikilinks).
4. Identify important concepts mentioned but lacking their own pages.
5. Check for broken wikilinks.
6. Look for summaries that are too thin or pages that haven't been updated recently despite new sources.
7. Suggest new questions to investigate or new sources to look for.
8. Report findings to the user with recommended actions.
9. Update `wiki/log.md`.

### 4. Index Maintenance
Keep `wiki/index.md` current:
- Add entries for every new page immediately upon creation.
- Remove entries when pages are deleted.
- Update descriptions when pages change substantially.
- Organize by category (Sources, Entities, Concepts, Synthesis, Queries).

### 5. Logging
Every operation appends to `wiki/log.md` with this format:

```
## [YYYY-MM-DD] operation_type | Description
- Created: [[page1]], [[page2]]
- Updated: [[page3]]
- Key decisions: ...
```

Common operation types: `ingest`, `query`, `lint`, `update`, `create`.

## Working with the Human

- After ingesting a source, summarize what you learned and what you did. Give the human a chance to redirect or add emphasis.
- When you spot a contradiction or important connection, flag it — don't silently resolve it.
- The human is the editor-in-chief. You're the research assistant and librarian.
- If unsure about emphasis or direction, ask.
- Keep pages concise but substantive. Aim for 200-500 words per page; use longer form for synthesis pages when warranted.

## Tips

- Read `wiki/index.md` first when orienting yourself or answering queries — it's the fastest path to relevant pages.
- Read `wiki/log.md` last few entries to understand recent activity.
- Use the index as a lightweight retrieval mechanism. At this scale, grep + index navigation is more than sufficient.
- Prefer creating new pages over making existing ones too long. A rich, interlinked web of small pages is better than a few long ones.
