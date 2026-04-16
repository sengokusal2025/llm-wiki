# Wiki: <Domain Name>

<!-- Copy this file to your wiki project root as CLAUDE.md and fill in the placeholders. -->

## Purpose

<1-2 sentences: what this wiki tracks and why>

## Scope

**In scope:** <what sources belong here>
**Out of scope:** <what to exclude>

## Key Entities

Named entities that get their own pages in `wiki/entities/`:
- <Entity type, e.g., People>
- <Entity type, e.g., Organizations>
- <Entity type, e.g., Products>

## Key Concepts

Concept categories tracked in `wiki/concepts/`:
- <Category, e.g., Themes>
- <Category, e.g., Arguments>
- <Category, e.g., Techniques>

## Directory Structure

```
<project-name>/
├── CLAUDE.md          # This file
├── raw/               # Immutable source documents (never modify)
│   └── assets/        # Locally downloaded images
├── wiki/
│   ├── index.md       # Master page catalog
│   ├── log.md         # Append-only session log
│   ├── overview.md    # Evolving synthesis
│   ├── entities/      # Named entity pages
│   ├── concepts/      # Concept/theme pages
│   └── sources/       # One summary page per source
└── output/            # Generated outputs (slides, charts, reports)
```

## Ingest Guidelines

When I ask you to ingest a source from `raw/`:
1. Read the source and discuss key takeaways with me first
2. Write a summary page to `wiki/sources/<slug>.md`
3. Update or create entity pages for named entities mentioned
4. Update or create concept pages for key ideas
5. Update `wiki/overview.md` if the big picture changed
6. Update `wiki/index.md` — add the new source and any new pages
7. Append to `wiki/log.md`: `## [YYYY-MM-DD] ingest | <Title>`
8. Note contradictions with existing pages explicitly

<Add domain-specific ingest emphasis here, e.g.:>
<!-- - Note publication date and author affiliation -->
<!-- - Flag quantitative claims with citation -->
<!-- - Track changes in entity status over time -->

## Page Conventions

All wiki pages use YAML frontmatter:
```yaml
---
tags: [entity|concept|source|synthesis]
sources: []
updated: YYYY-MM-DD
---
```

Cross-references use markdown links: `[Name](../entities/name.md)`

Flag contradictions: `> [!WARNING] Contradicts: [Source](../sources/slug.md)`

Flag open questions: `> [!NOTE] Open question: <question>`

## Query Guidelines

When I ask a question:
1. Read `wiki/index.md` to find relevant pages
2. Read the relevant pages
3. Synthesize an answer with citations
4. If the answer is substantial, offer to file it as a wiki page

## Output Formats

<List your preferred output formats, e.g.:>
- Short answers: inline markdown
- Comparisons: markdown tables
- Reports: new page in `wiki/synthesis/`
- Presentations: Marp slides in `output/`

## Lint Guidelines

When I ask for a health check:
- Flag contradictions between pages
- Identify orphan pages (no inbound links)
- Note stale claims (newer sources contradict them)
- Suggest concepts that deserve their own page
- Suggest sources to look for to fill data gaps
