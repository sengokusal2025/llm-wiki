# Wiki Schema Reference

Detailed templates and examples for wiki project configuration.

## Table of Contents

- [CLAUDE.md Template](#claudemd-template)
- [Source Summary Page Template](#source-summary-page-template)
- [Entity Page Template](#entity-page-template)
- [Concept Page Template](#concept-page-template)
- [Domain-Specific Examples](#domain-specific-examples)

---

## CLAUDE.md Template

```markdown
# Wiki: <Domain Name>

## Purpose

<1-2 sentences: what this wiki tracks and why>

## Scope

**In scope:** <what sources to include>
**Out of scope:** <what to exclude>

## Key Entities

The following entity types get their own pages in `wiki/entities/`:
- <Entity type 1> (e.g., People, Companies, Products)
- <Entity type 2>

## Key Concepts

The following concept categories get their own pages in `wiki/concepts/`:
- <Concept category 1> (e.g., Themes, Techniques, Arguments)
- <Concept category 2>

## Ingest Guidelines

When processing a new source:
1. <Domain-specific emphasis, e.g., "Note publication date and author affiliation">
2. <What to highlight, e.g., "Flag any quantitative claims with source citation">
3. <How to handle contradictions>

## Page Format

Use standard frontmatter on all pages:
```yaml
---
tags: [entity|concept|source|synthesis]
sources: []
updated: YYYY-MM-DD
---
```

## Output Formats

Preferred formats for query answers:
- Short answers: inline markdown
- Comparisons: markdown table
- Reports: new wiki page in `wiki/synthesis/`
- Presentations: Marp slides in `output/`

## Conventions

- Link to entity/concept pages on first mention in each source summary
- Flag contradictions with `> [!WARNING]`
- Use `> [!NOTE]` for open questions and data gaps
- Date format: YYYY-MM-DD
```

---

## Source Summary Page Template

`wiki/sources/<slug>.md`

```markdown
---
tags: [source]
sources: [<slug>]
updated: YYYY-MM-DD
---

# <Title>

**Author:** <Author(s)>
**Date:** YYYY-MM-DD
**Type:** article | paper | book-chapter | podcast | video | report
**Original:** `raw/<filename>`

## Summary

<2-4 sentence overview of the source's main argument or content>

## Key Points

- <Key point 1>
- <Key point 2>
- <Key point 3>

## Entities Mentioned

- [[entities/person-name|Person Name]] — <brief role in this source>
- [[entities/org-name|Org Name]] — <brief role>

## Concepts

- [[concepts/concept-name|Concept Name]] — <how this source treats it>

## Quotes

> "<Significant quote>" (p. X)

## Contradictions / Open Questions

> [!WARNING] Contradicts: [[sources/other-source|Other Source]] which claims Y

> [!NOTE] Open question: <unanswered question raised by this source>
```

---

## Entity Page Template

`wiki/entities/<slug>.md`

```markdown
---
tags: [entity]
entity_type: person | organization | product | place
sources: []
updated: YYYY-MM-DD
---

# <Entity Name>

**Type:** person | organization | product | place
**Also known as:** <aliases if any>

## Overview

<2-3 sentence description>

## Key Facts

| Attribute | Value |
|-----------|-------|
| <attr>    | <val> |

## Appearances in Sources

- [[sources/source-1|Source 1]] — <role/context in that source>
- [[sources/source-2|Source 2]] — <role/context>

## Related Entities

- [[entities/related|Related Entity]] — <relationship>

## Related Concepts

- [[concepts/concept|Concept]] — <connection>
```

---

## Concept Page Template

`wiki/concepts/<slug>.md`

```markdown
---
tags: [concept]
sources: []
updated: YYYY-MM-DD
---

# <Concept Name>

## Definition

<Clear 1-2 sentence definition>

## How It Appears in Sources

| Source | Treatment |
|--------|-----------|
| [[sources/s1|S1]] | <how this source uses/discusses the concept> |

## Relationships

- Related to: [[concepts/related|Related Concept]]
- Contrasts with: [[concepts/opposite|Opposite Concept]]

## Open Questions

> [!NOTE] <Unresolved question about this concept>
```

---

## Domain-Specific Examples

### Personal Journal / Self-Improvement Wiki

**Key Entities:** Goals, Habits, People (mentors, influences), Books
**Key Concepts:** Themes (productivity, health, relationships), Patterns, Lessons

CLAUDE.md ingest emphasis:
```
When processing journal entries:
1. Extract named goals and track progress over time
2. Note mood/energy signals for pattern analysis
3. Flag recurring themes across multiple entries
4. Update the "Current Focus" section in overview.md
```

### Research Wiki (Papers / Articles)

**Key Entities:** Authors, Institutions, Datasets, Methods
**Key Concepts:** Arguments, Findings, Methodologies, Debates

CLAUDE.md ingest emphasis:
```
When processing academic sources:
1. Note publication venue and date (affects recency weighting)
2. Extract specific quantitative claims with units
3. Identify methodological limitations
4. Map to ongoing debates tracked in concepts/debates/
```

### Book Notes Wiki

**Key Entities:** Characters, Locations, Organizations, Events
**Key Concepts:** Themes, Symbols, Plot Threads, Arcs

CLAUDE.md ingest emphasis:
```
When processing a chapter:
1. Update character pages with new developments
2. Track plot threads — open vs. resolved
3. Note foreshadowing with > [!NOTE] Foreshadowing: ...
4. Flag timeline inconsistencies as contradictions
```

### Competitive Intelligence Wiki

**Key Entities:** Companies, Products, People (executives, founders)
**Key Concepts:** Market Segments, Strategies, Technologies, Pricing Models

CLAUDE.md ingest emphasis:
```
When processing competitive sources:
1. Always note source date — competitive info goes stale fast
2. Flag pricing/feature claims for verification
3. Note the source's potential bias (company blog vs. analyst report)
4. Cross-reference with existing company pages for changes
```
