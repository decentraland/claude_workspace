# Model selection cheatsheet

Claude comes in three tiers. In the claude.ai model picker you'll see them as
**Opus**, **Sonnet**, and **Haiku**. The version numbers (Opus 4.7, Sonnet 4.6,
Haiku 4.5, etc.) bump over time — the mental model below stays the same.

## The one-line rule

> Start with **Sonnet**. Reach for **Opus** when the task is genuinely hard.
> Reach for **Haiku** when you need speed and the task is simple.

## Three-tier breakdown

### Sonnet — your default (use ~80% of the time)

The everyday workhorse. Fast enough to feel responsive, smart enough for nearly
all knowledge work.

**Use Sonnet for:**
- Writing drafts — emails, docs, proposals, spec reviews
- Everyday coding — reading a file, writing a function, debugging a stack trace
- Data analysis on modest-sized inputs
- Summarizing a meeting transcript or a single long document
- Research across 3–10 web sources
- Rewriting, editing, tightening prose
- Almost anything where you're not sure which tier to pick

### Opus — the heavy lifter (use when Sonnet isn't enough)

Slower and burns more of your usage quota. Worth it when the task has real depth.

**Use Opus for:**
- Multi-step reasoning where each step depends on the last
- Architecting a system, not just writing a component
- Long agentic tasks (Claude Code sessions that span hours, Cowork jobs)
- Tricky refactors across many files
- Synthesizing across 20+ sources or a very long document (100+ pages)
- Hard problems in math, logic, or formal reasoning
- Strategy docs where the quality of the thinking matters more than the speed
- Anything where you caught yourself thinking "this is going to take me the rest
  of the day" — the extra latency is worth it

### Haiku — the sprinter (use when you're doing the same thing a lot)

Fastest and cheapest. Less capable on nuanced work, but excellent at narrow,
well-defined jobs.

**Use Haiku for:**
- Classification ("is this ticket a bug, a feature request, or a question?")
- Simple rewrites and tone adjustments
- Short lookups against a known context
- High-volume batch work where you're running the same prompt 100+ times
- Extracting structured data from a predictable format

## Rule of thumb

If you'd give the task to…

- …a **senior person** → Opus
- …a **capable generalist** → Sonnet
- …a **script** → Haiku

## Signs you picked wrong

- **Sonnet is giving shallow answers on a complex question** → retry with Opus.
- **Opus is taking forever on something simple** → you didn't need Opus.
- **Haiku is getting things subtly wrong or missing nuance** → bump to Sonnet.

## What about Claude Code, Cowork, API?

The same three tiers exist everywhere. In Claude Code and the API, pick the
model explicitly per session or per request. In Cowork, longer agentic jobs
benefit from Opus; quick interactive edits are fine on Sonnet.

## A note on cost and quota

Your claude.ai plan has usage limits that reset periodically. Opus counts more
heavily against those limits than Sonnet, and Haiku counts less. If you're
bumping into caps, the cheapest fix is usually "am I using Opus for things
Sonnet could handle?" — the answer is often yes.
