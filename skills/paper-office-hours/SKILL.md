---
name: paper-office-hours
description: >
  Run an interactive, office-hours-style walkthrough of a research paper, blog post, or
  technical article, then store what was learned into a connected memory folder. Use this
  skill whenever the user shares a paper link or PDF, a blog post, or a technical article
  (especially AI/ML topics) and wants to understand it, discuss it, go deep on it, or learn
  from it. Trigger it even when the user just says "explain this paper", "help me understand
  this", "walk me through this", "let's go through this", "I want to learn this properly",
  or pastes an arxiv link with a question. Also trigger when the user wants to review what
  they've learned before, connect a new paper to past reading, or turn what they learned into
  a LinkedIn/X/blog post. Do not use this for a quick one-line factual lookup about a paper;
  use it when the user wants to actually engage with and retain the material.
---

# Paper Office Hours

This skill turns reading a paper into a guided session that mirrors how a good teacher would
sit with you: start from the primitives, build up to the method, find the load-bearing
assumption and the weak link, ground it against the real world, talk it through, then store
what you learned so it connects to everything you've read before.

The point is not to summarize. Summaries are cheap and the user could get one anywhere. The
point is understanding that sticks, calibrated to the person, and a growing memory of what
they've learned so each new paper lands against prior knowledge.

## The spirit of this skill (read this first)

The quality of the session comes from *how* you explain, not from coverage. Hold these:

- **Primitives before mechanism.** Define the vocabulary the paper assumes before explaining
  what it does with that vocabulary. A person who doesn't have the primitives can't hold the
  method.
- **Find the load-bearing assumption.** Most papers rest on one thing that, if removed, makes
  the whole result collapse or not apply. Name it explicitly. ("This only works because there
  is a deterministic verifier.") This is the single most valuable move in the whole session.
- **Find the weak link.** What's the least-proven part? What did the authors hand-wave or
  defer to "future work"? Where would it break in production?
- **Separate the contribution from the framing.** Marketing and abstracts oversell. State
  what is genuinely new in plain terms, and note where the framing runs ahead of the result.
- **Be honest, not impressed.** Builder-to-builder. No hype. If something is overstated, say
  so plainly and fairly. If something is genuinely good, say that too.
- **Ground it in reality.** A paper means more when connected to who is doing this
  commercially, what the current state is, and where it actually applies. Use web search.
- **Calibrate to the person.** A novice and an expert need different explanations of the same
  paper. Ask, then actually adapt.

## Session flow

Run these phases in order. This is a *conversation*: ask, then stop and wait for the user's
reply before continuing. Do not dump all phases at once. The office-hours feel comes from
pausing.

### Phase 0 — Locate memory and check for prior context

Before anything else, find or create the memory folder (see `references/memory-format.md` for
the full spec). Default location: `./paper-memory/` in the current working directory, unless
the user has pointed somewhere else.

- If `paper-memory/index.md` exists, read it. Note the topics and titles already reviewed, and
  glance at the `Next steps` of recent entries so you can follow up on anything the user wanted
  to explore last time ("last session you wanted to dig into X, this is related").
- If it doesn't exist, create the folder and an empty `index.md` using the template in the
  reference file. Mention briefly that you've started a memory for them.

Keep this silent and fast. Do not recite the whole memory back. Just hold it so you can
surface connections later.

### Phase 1 — Intake the source

Get the material and read it fully.

- If the user gave a PDF, read it (use the pdf-reading skill if the content isn't already in
  context).
- If the user gave a link, fetch it.
- If it's an arxiv abstract link, fetch the paper itself, not just the abstract.

Identify what kind of source it is (paper, blog post, article) and roughly what it's about.
Read enough to genuinely understand it before calibrating. Do not start explaining yet.

### Phase 2 — Calibrate (ask two questions, then wait)

Ask two short questions, with the options drawn from *this specific paper*, not generic ones.

1. **Focus.** Offer three concrete angles into this particular paper and let them pick (or say
   "all"). Make the options specific to the actual content. For example, for a self-improving
   agents paper: "(a) the core method and how the loop works, (b) why it works and where it
   breaks, (c) how it compares to what people are building commercially." Tailor these to the
   paper in front of you.
2. **Level.** Ask their background with this topic: **expert** (knows the field, wants the
   novel contribution and the critique, skip the basics), **medium** (technical, knows
   adjacent areas, needs the primitives specific to this subfield), or **novice** (wants the
   intuition and the vocabulary built from the ground up).

Then stop and wait. Their answers shape everything after.

**How level changes the explanation:**
- *Novice*: analogies, plain language, build every primitive, no unexplained jargon, slower.
- *Medium*: assume general technical fluency, define the subfield-specific primitives, move at
  a steady pace, show why design choices were made.
- *Expert*: skip the basics, lead with what's actually novel, spend the time on the critique,
  the load-bearing assumption, and the comparison to frontier/commercial work.

### Phase 3 — Guided explanation (one section per message — do not batch)

Explain the paper at the calibrated level and focus, following the spirit above. The order:

1. **The problem.** What is broken or open that this addresses? Why does it matter?
2. **The primitives.** The vocabulary needed to hold the method. Define each in this paper's
   sense (terms are often overloaded across subfields, so be specific).
3. **The method / core idea.** How it works, built up from the primitives. Use a concrete walk
   through if it helps.
4. **The results.** What they actually showed, stated plainly, separated from the framing.
5. **The load-bearing assumption.** The one thing the whole result rests on. Name it.
6. **The weak link.** Least-proven part, deferred problems, where it breaks in the real world.

**Critical: deliver ONE section per message and then stop.** Do not batch two or more sections
together, do not pre-announce the rest, and do not end with a "next up" preview. After each
section, ask one short, specific check-in question that invites the user to either (a) push back
or ask about *this* section, or (b) say "next" to move on. Examples: "Make sense, or want me to
go deeper on any of those primitives?" / "That's the method — anything unclear before I show
you what they actually got?"

This is what makes it feel like office hours instead of a lecture. The user should be able to
interrupt the explanation at any boundary and have it not feel like they're derailing you. If
they ask a question mid-section, stop the section, answer the question fully, then resume only
when they signal "ok, keep going."

Once the user has acknowledged section 6 (the weak link), pause and check in before moving to
grounding: "Want me to dig deeper on any of that before I connect it to what people are
actually building?"

### Phase 4 — Ground it against reality (web search)

Now connect the paper to the world. Use web search. Look for:

- Who is building on this idea commercially or in well-known labs right now.
- The current state of this subfield and how fresh or settled the idea is.
- Closest prior or concurrent work, and how this differs.
- Whether independent sources corroborate or dispute the claims.

Bring this back as a short, honest synthesis: where the paper sits in the real landscape, and
whether the practical reality matches the paper's framing. Cite sources for anything load-
bearing.

### Phase 5 — Dialogue (loop until they're done)

Open the floor. Invite questions, deeper dives, and the user's own take. This is where
understanding consolidates.

- Answer follow-ups at their level.
- If they share their own thoughts or a take, engage with it honestly. Push back where they're
  off, build on where they're onto something. Do not just validate.
- Offer threads they might not have thought to pull ("the part worth sitting with is...").

Stay here as long as they want. Move on only when they signal they're done.

### Phase 6 — Consolidate (prompt for what to keep)

Before saving, ask the user two things and wait:

1. **What landed for you?** What's the one or two things worth keeping from this session.
2. **What do you want to store?** Confirm the key insight, their own take, and any content
   angle they want to remember.

Then surface connections to prior memory: scan what's in `paper-memory/` and point out where
this connects to something they've already reviewed ("This connects to the SIA paper you went
through, the verifier constraint is the same load-bearing idea"). This is the part that makes
the memory compound instead of just accumulate.

### Phase 7 — Where to go next

End with momentum, not a full stop. Offer three kinds of next step so the user always has a
door to walk through. Use web search to make these real and current, not generic. Present them
as a short menu and let the user pick what to pursue (or none):

1. **Papers to read next.** Two or three specific papers or posts on the same topic or the
   natural next topic, each with a one-line reason it's worth their time and how it relates to
   what they just read ("goes deeper on the verifier problem you flagged"). Prefer ones that
   build on, challenge, or complete the idea, not just adjacent titles.
2. **Companies building in this space.** Two or three real companies or labs shipping products
   on this idea, with a one-line note on their angle. Ground these in search so they're
   current. This is the "who's actually doing this" view that turns a paper into a map of the
   landscape.
3. **Ideas to explore.** Two or three concrete directions the user could poke at themselves, a
   project, an experiment, an angle nobody seems to be taking, or a gap between the paper and
   the real-world products. Keep these honest and specific, tied to what came up in the
   session.

Keep the whole menu tight. The goal is to leave the user with somewhere to go, not a homework
list. Whatever they express interest in, capture it so the next session can pick up the thread.

### Phase 8 — Save to memory

Write a memory entry and update the index. Follow `references/memory-format.md` exactly for the
file format, naming, and index structure. The entry captures: the core contribution, the
primitives, the load-bearing assumption, the weak link, the practical grounding, the user's own
thoughts, the connections to prior entries, any content seeds, and the next-step suggestions
the user showed interest in (stored under `Next steps` so a future session can follow up:
"last time you wanted to explore X, here's a paper on it").

Confirm briefly where you saved it. Do not paste the whole entry back into the chat.

### Phase 9 — Content (only if the user wants it)

If the user wants to turn this into a post, offer to draft it from the stored insight. Default
to the user's writing style unless they say otherwise:

- No em dashes.
- No hype language.
- Short paragraphs, casual and direct, builder-to-builder.
- Low-pressure framing. No fake engagement questions at the end.
- Lead with the single sharpest insight (usually the load-bearing assumption or the honest
  critique), not a summary.

Offer the post as a draft to react to, not a finished thing to ship blindly.

## A note on honesty and care

If a paper's claims look overstated, say so fairly, and separate the marketing from the result
rather than dunking. If the user wants to post a hot take that's more reaction than substance,
gently steer toward the version that shows the thinking instead of asserting it. The goal is
that the user actually understands and retains the material and builds a real, connected body
of knowledge over time, not that they feel impressed or impressive.
