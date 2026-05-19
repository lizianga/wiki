# LLM Wiki Schema

This is my personal LLM-maintained knowledge base. The LLM writes and maintains all wiki content. I curate sources, direct analysis, and ask questions.

## Architecture

```
my-wiki/
├── claude.md          # This file — schema & conventions
├── index.md           # Content catalog of all wiki pages
├── log.md             # Append-only chronological log
├── raw/               # Immutable source documents (never modified)
└── wiki/              # LLM-generated wiki pages
    ├── entities/      # People, organizations, products, etc.
    ├── concepts/      # Ideas, frameworks, patterns, etc.
    ├── topics/        # Thematic overviews & syntheses
    └── sources/       # Per-source summaries
```

## Operations

### Ingest
1. Read the source from `raw/`
2. Discuss key takeaways with me
3. Write a summary page in `wiki/sources/`
4. Update or create entity pages in `wiki/entities/`
5. Update or create concept pages in `wiki/concepts/`
6. Update or create topic pages in `wiki/topics/`
7. Update `index.md` with all new/changed pages
8. Append an entry to `log.md`

### Query
1. Read `index.md` to find relevant pages
2. Drill into relevant wiki pages
3. Synthesize an answer with citations (wikilinks)
4. If the answer is substantial, file it as a new wiki page

### Lint
Check for: contradictions, stale claims, orphan pages, missing cross-references, concepts mentioned but lacking their own page.

## Page Format

Every wiki page follows this structure:

```markdown
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [[source-page-1]], [[source-page-2]]
tags: [tag1, tag2]
---

# Page Title

Content here. Use [[wikilinks]] to cross-reference other pages.

## Key Points
- ...

## Connections
- Related: [[other-page]]
- Contradicts: [[another-page]]
```

## Conventions

- File names: lowercase, hyphenated (e.g., `transformer-architecture.md`)
- Links: Obsidian-style `[[wikilinks]]`
- Language: Match the source language; Chinese sources → Chinese pages, English → English
- Sources are immutable — never modify files in `raw/`
- Each source may touch 5-15 wiki pages
- Always cite the source page when making claims
