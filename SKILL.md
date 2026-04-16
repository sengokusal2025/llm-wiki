---
name: llm-wiki
description: "Build and maintain a persistent, compounding wiki knowledge base using LLMs. Use when the user wants to: (1) set up a new wiki/knowledge base project for a topic (research, personal notes, book notes, competitive analysis, etc.), (2) ingest a new source document into an existing wiki, (3) query or synthesize knowledge from the wiki, (4) lint/health-check an existing wiki, or (5) ask how to structure or evolve their wiki schema. Triggers on phrases like 'add this to my wiki', 'ingest this source', 'query my knowledge base', 'update my wiki', 'set up a wiki for X', 'build a knowledge base about X'."
---

# LLM Wiki

The LLM maintains a persistent wiki — a structured, interlinked collection of markdown files — that compounds over time. The LLM writes the wiki; the user reads it and provides sources.

## Architecture

```
project-wiki/
├── CLAUDE.md          # Wiki schema and conventions (LLM instructions)
├── raw/               # Immutable source documents (never modified)
│   └── assets/        # Locally downloaded images
├── wiki/              # LLM-maintained markdown pages
│   ├── index.md       # Master catalog of all wiki pages
│   ├── log.md         # Append-only chronological log
│   ├── overview.md    # High-level synthesis
│   ├── entities/      # Named entities (people, orgs, products, etc.)
│   ├── concepts/      # Key ideas, themes, topics
│   └── sources/       # Summary page per ingested source
└── output/            # Generated outputs (slides, charts, reports)
```

## Operations

### Setup — New Wiki

1. Ask the user: what topic/domain, what are the key entities and concepts, what output formats do they need
2. Create the directory structure above
3. Write `CLAUDE.md` using `assets/CLAUDE_template.md` as a base, tailored to the domain
4. Create empty `wiki/index.md` and `wiki/log.md`
5. Create `wiki/overview.md` as a placeholder
6. Log the initialization in `log.md`

### Ingest — Add a Source

1. Read the source file from `raw/`
2. Discuss key takeaways with the user (what's important, what to emphasize)
3. Write a summary page to `wiki/sources/<slug>.md`
4. Update or create entity pages in `wiki/entities/` for named entities mentioned
5. Update or create concept pages in `wiki/concepts/` for key ideas
6. Update `wiki/overview.md` if the source changes the overall picture
7. Update `wiki/index.md` — add the new source and any new pages
8. Append an entry to `wiki/log.md`: `## [YYYY-MM-DD] ingest | <Title>`
9. Note any contradictions with existing pages

### Query — Answer from the Wiki

1. Read `wiki/index.md` to find relevant pages
2. Read the relevant pages
3. Synthesize an answer with citations to wiki pages
4. If the answer is substantial and reusable, offer to file it as a new wiki page
5. If filed, update `wiki/index.md` and append to `wiki/log.md`

### Lint — Health Check

Review the wiki for:
- Contradictions between pages (flag with `> [!WARNING]`)
- Stale claims superseded by newer sources
- Orphan pages (no inbound links from other pages)
- Important concepts mentioned but lacking their own page
- Missing cross-references between related pages
- Data gaps that could be filled with a web search

Report findings and ask the user which to address.

## Page Conventions

**All wiki pages** include YAML frontmatter:
```yaml
---
tags: [entity|concept|source|synthesis]
sources: [list of source slugs that informed this page]
updated: YYYY-MM-DD
---
```

**Cross-references** use standard markdown links: `[Entity Name](../entities/entity-name.md)`

**Contradictions** are flagged inline: `> [!WARNING] Contradicts: [Source A](../sources/source-a.md) says X`

**index.md** structure:
```markdown
# Wiki Index
## Sources
- [Title](sources/slug.md) — one-line summary
## Entities
- [Name](entities/name.md) — one-line description
## Concepts
- [Concept](concepts/concept.md) — one-line description
## Synthesis
- [Overview](overview.md) — current synthesis
```

**log.md** entries:
```markdown
## [2026-04-15] ingest | Article Title
- Added: sources/article-title.md
- Updated: entities/person-name.md, concepts/key-idea.md
- Note: contradicts previous claim in sources/earlier-article.md
```

## CLAUDE.md Schema

Each wiki project has a `CLAUDE.md` that the LLM reads at the start of each session. It defines:
- Domain and scope
- Key entities and concepts for this wiki
- Conventions and page format preferences
- What to emphasize when ingesting sources
- Output format preferences

Use `assets/CLAUDE_template.md` as the starting template. Evolve it with the user as the wiki grows.

## Tips

- Ingest sources one at a time and stay engaged — read summaries, guide emphasis
- Good answers to queries can be filed back as wiki pages; they compound just like ingested sources
- The wiki is a git repo — version history is free; initialize git at setup
- `wiki/index.md` is the LLM's navigation tool; keep it accurate and complete
- For large wikis (100+ pages), consider adding a local search tool like [qmd](https://github.com/tobi/qmd)
- See `references/wiki-schema.md` for detailed CLAUDE.md templates and page format examples
