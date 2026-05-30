# chaibrain

Claude Code skills I actually use, plus the memory they build up over time.

## paper-office-hours

An interactive, office-hours-style walkthrough of a research paper, blog post, or article.
Instead of a summary, it teaches: it starts from the primitives, builds up to the method, finds
the one assumption the whole result rests on, finds the weak link, then grounds the idea against
what people are actually building. It ends by suggesting papers, companies, and ideas to explore
next, and it stores what you learned in a local memory folder so each new paper connects to what
you've already read.

### Install

Copy the skill into your Claude Code skills directory:

```bash
cp -r skills/paper-office-hours ~/.claude/skills/paper-office-hours
```

### Use

From a folder where you keep notes (not inside this repo), start Claude Code and paste a paper
link or PDF with something like "walk me through this paper." The skill creates a
`paper-memory/` folder in that directory and grows it over time.

### How the memory works

Every session writes a structured entry (core contribution, primitives, load-bearing
assumption, weak link, practical grounding, your own take, connections, next steps) and updates
an index that groups entries into topic threads. That index is a lightweight knowledge graph: it
lets the skill say "this connects to the paper you read last week, same core constraint" instead
of treating each paper in isolation. Your `paper-memory/` is yours and local; it is never part
of this repo.

## License

MIT
