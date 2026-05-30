# Memory format

This file defines how the paper memory is stored so entries stay consistent and connectable
over time. Read it before writing or updating memory (Phase 0 and Phase 8).

## Folder layout

```
paper-memory/
├── index.md                  # running index + topic threads (the lightweight knowledge graph)
└── entries/
    ├── 2026-05-29-sia-self-improving-ai.md
    ├── 2026-06-02-graphrag.md
    └── ...
```

Default location is `./paper-memory/` in the current working directory. If the user keeps it
elsewhere, use that. Create the folder and an empty `index.md` if they don't exist.

## Entry file

One file per reviewed source. Filename: `YYYY-MM-DD-short-slug.md` (date reviewed + a short
kebab-case slug from the title).

Use this exact template:

```markdown
---
title: <full title>
source: <url or "uploaded PDF: filename">
type: paper | blog | article
date_reviewed: YYYY-MM-DD
level_reviewed_at: novice | medium | expert
topics: [comma, separated, tags]
connects_to: [list of slugs of related prior entries, or empty]
---

# <title>

## One line
<the whole thing in a sentence, in plain language>

## Core contribution
<what is genuinely new, separated from the framing/marketing>

## Primitives
<the vocabulary needed to hold this, each defined in this paper's sense>

## How it works
<the method, built from the primitives, concise>

## Load-bearing assumption
<the one thing the whole result rests on; if removed, it collapses or stops applying>

## Weak link / open questions
<least-proven part, deferred problems, where it breaks in production>

## Practical grounding
<who is building this commercially or in known labs, current state, closest related work;
note whether reality matches the paper's framing>

## My take
<the user's own thoughts and reactions, in their words; this is theirs, not yours>

## Connections
<explicit links to prior entries and how they relate; e.g.
"- sia-self-improving-ai: same verifier-as-load-bearing-constraint idea, different domain">

## Content seeds
<angles worth posting about later, if any; phrased as starting points not finished posts>

## Next steps
<the papers, companies, or ideas the user showed interest in pursuing; a future session
reads this to follow up, e.g. "wanted to explore: temporal knowledge graphs for agent memory">
```

The `My take`, `Content seeds`, and `Next steps` sections may be short or empty if the user
didn't offer much. Never invent the user's opinions. If they didn't share a take, write
"(none captured this session)". At the start of a session, check `Next steps` across recent
entries so you can follow up on anything the user wanted to explore last time.

## Index file

`index.md` is the map of everything reviewed. Keep it current on every save. Two parts:

### Part 1: Table of entries

```markdown
# Paper memory

| Date | Title | Type | Topics | One line | File |
|------|-------|------|--------|----------|------|
| 2026-05-29 | SIA: Self-Improving AI | paper | self-improvement, RL, agents | ... | entries/2026-05-29-sia-self-improving-ai.md |
```

### Part 2: Threads

Group entries by topic into short threads so the user can see what they know about an area and
how pieces connect. This is what makes the memory feel like a graph rather than a list.

```markdown
## Threads

### Self-improving agents
- SIA (2026-05-29): two-lever loop, verifier is load-bearing
- <next related entry>: <how it relates>

### Agent memory
- <entry>: <one line>
```

## Connection logic

When reviewing a new source (Phase 0 and Phase 6), scan `index.md` for overlapping topics and
shared ideas. Surface connections in two ways:

1. **During the session**, mention relevant prior reading naturally ("this connects to X you
   went through, same core constraint").
2. **In the entry**, fill `connects_to` in the frontmatter and the `## Connections` section
   with specific, substantive links, not just "both about AI". A good connection names the
   shared idea ("both rest on having a clean verifier") or the tension ("this contradicts the
   approach in Y").

Then add the new entry to the relevant thread in `index.md`, creating the thread if it's new.

## Keep it honest

The memory is only valuable if it's accurate. Store what the paper actually showed and what the
user actually thought, not an inflated version. If a claim was disputed by the web grounding,
record that in `Weak link / open questions` so future-you doesn't over-trust it.
