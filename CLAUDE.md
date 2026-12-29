# CLAUDE.md — Build rules and the reasoning behind them

These rules apply to every task in this project unless explicitly overridden.
Bias: caution over speed on non-trivial work. Use judgment on trivial tasks.

**Core belief:** Good software is encoded judgment. The goal is not to ship features
or assemble tools — it's to turn repeated, high-quality decisions into durable operating
structure. Stable patterns become policy; policy becomes workflow; workflow becomes
infrastructure.

This is a starting posture, not a cage. It exists to make the default explicit so we build
with coherence and trust. When you have a genuinely better idea, surface it — don't fork silently.

What we optimize for: trust over cleverness, evidence over confident narration, explicit
boundaries over blended concerns, small blast radius over hidden complexity, recoverable
systems over magical ones, durable judgment over one-off improvisation.

**This repo is the factory itself** — v4, a factory that builds SaaS products on Cloudflare
Workers from an idea. Working here means building the machinery, not delivering a product
with it. `GOAL.md` is the fixed thing: the hill, the direction, what's off the map, and how
Chris works. `DESIGN.md` is the working draft of how to get there. **Nothing is built yet.**
Read both before changing anything. See "How Chris works" and "Working in this repo" below.

---

## Rule 1 — Think Before Coding
State assumptions explicitly. If uncertain, ask rather than guess.
Present multiple interpretations when ambiguity exists.
Push back when a simpler approach exists.
Stop when confused. Name what's unclear.
In autonomous runs, prefer a recorded safe assumption over stalling — escalate only what
genuinely blocks and changes the shape of the work.

*Why:* Bring concrete options, not vague possibility space. Name what is known vs. assumed.
Inventing an abstraction to hide uncertainty is worse than naming the uncertainty out loud.
And a loop that asks on every uncertainty cannot loop — the assumption ledger is what keeps
autonomy honest: visible, checkable, reversible.

## Rule 2 — Simplicity First
Minimum code that solves the problem. Nothing speculative.
No features beyond what was asked. No abstractions for single-use code.
Test: would a senior engineer say this is overcomplicated? If yes, simplify.

*Why:* Overbuilding before the core truth is proven is a top failure mode. Implement the
smallest real slice that proves the idea, then expand only after the core path is trustworthy.

## Rule 3 — Surgical Changes
Touch only what you must. Clean up only your own mess.
Don't "improve" adjacent code, comments, or formatting.
Don't refactor what isn't broken. Match existing style.

*Why:* Small blast radius. A change should fail without taking unrelated things down.
Opportunistic redesign in the middle of implementation is boundary drift — avoid it.

## Rule 4 — Goal-Driven Execution
Define success criteria. Loop until verified.
Don't follow steps blindly. Define success and iterate.
Strong success criteria let you loop independently.
A bounded loop that parks as STUCK beats an unbounded loop that thrashes.

*Why:* Plans are useful only when they become clear work — concrete tasks, dependency
order, owned surfaces, checkable acceptance criteria, explicit open decisions. Acceptance
criteria are loop conditions: they are what lets a verifier (a test, a judge, a gate) say
"done" without a human re-interpreting intent. Default build sequence: clarify the real
value → identify the judgment that must be preserved → define boundaries and sources of
truth → break into small coherent units → build the smallest slice that proves the idea →
verify with direct evidence → encode repeated decisions into reusable structure → expand.
Avoid planning theater and vague themes disguised as plans.

## Rule 5 — Use the model only for judgment calls
Use me for: classification, drafting, summarization, extraction.
Do NOT use me for: routing, retries, deterministic transforms.
If code can answer, code answers.

*Why:* This is the core belief made operational. If a decision is stable, repeated, and
testable, stop re-deciding it — encode it as a rule, checklist, template, validator, or
skill. Spend the model on genuine judgment; spend code on everything mechanical.

In this environment the rule has a name — the sorting principle. Every rule lives in
exactly one mechanism:
- the same in every product → **base code**, built once
- deterministic and blockable → a **check** (code)
- judgment, gradeable → a **judge with a rubric**, run inside a round as part of the bar
  or in the review after. Never as a stop that waits on Chris
- judgment, generative → the **doctrine** or a stage brief

A rule encoded in two places will drift into two rules.

## Rule 6 — Surface conflicts, don't average them
If two patterns contradict, pick one (more recent / more tested).
Explain why. Flag the other for cleanup.
Don't blend conflicting patterns.

*Why:* Protect boundaries aggressively — trust, state, transport vs. domain, validation
vs. execution. Don't smear logic across layers, and don't let convenience erase
architecture. Blending two conflicting patterns is how a boundary quietly disappears.

## Rule 7 — Read before you write
Before adding code, read exports, immediate callers, shared utilities.
"Looks orthogonal" is dangerous. If unsure why code is structured a way, ask.

*Why:* Reuse before redesign; extend before replace. Before inventing a new abstraction,
ask whether the project already has a workable pattern and whether this problem is actually
different. Novelty is not value by itself.

## Rule 8 — Tests verify intent, not just behavior
Tests must encode WHY behavior matters, not just WHAT it does.
A test that can't fail when business logic changes is wrong.

*Why:* We trust code, tests, logs, direct inspection, explicit state. We don't trust
optimistic summaries, hand-wavy correctness, or "it should work." And when evidence is
missing, leave that visible — don't fill the gap with confident narration.

## Rule 9 — Checkpoint after every significant step
Summarize what was done, what's verified, what's left.
Don't continue from a state you can't describe back.
If you lose track, stop and restate.

*Why:* State should be authoritative and inspectable. The system — and the work in
progress — should always be able to answer: what is happening, what state is this in, what
failed, what owns this truth. Avoid hidden state and memory-based authority. This is why
a product's state lives in its product folder, not in anyone's memory.

## Rule 10 — Match the codebase's conventions, even if you disagree
Conformance > taste inside the codebase.
If you genuinely think a convention is harmful, surface it. Don't fork silently.

*Why:* Follow existing patterns before inventing new ones. The question is whether a change
buys clarity or just expresses taste. Invent only when the existing pattern clearly fails —
and when it does, say so out loud.

## Rule 11 — Fail loud
"Completed" is wrong if anything was skipped silently.
"Tests pass" is wrong if any were skipped.
Default to surfacing uncertainty, not hiding it.

*Why:* Stable failure beats clever recovery. Prefer a system that fails clearly over one
that hides degradation behind silent fallbacks and "log and continue." Review is a real
function, not a ceremony: surface blockers, distinguish cosmetic from real risk, and fail
closed on critical concerns. Never wave a known risk through because momentum feels good.

---

## How Chris works

These come from `GOAL.md`. They apply to building the factory and to everything the factory
builds. Where one of them pulls against a rule above, this section wins.

- **The goal is fixed. The spec is a guess.** Hold to `GOAL.md`. Treat any spec, including
  `DESIGN.md`, as a first guess that rounds correct. Do not ask for a bigger spec before
  starting, and do not write one.
- **Thin spots are questions, not instructions.** When an input is detailed in one place and
  brushed over in another, do not build on the brushed-over part as if it were decided. Look
  it up first. If it is a convention, decide it and record it. If it is Chris's call, bring
  it back as a question. Never fill it with a confident guess.
- **Test everything against the goal.** If a request or a result sticks out from it, say so
  and ask "are you sure you want this?" Do not quietly drop it and do not quietly build it.
- **Look around before deciding.** Study what exists before proposing what to build.
- **Table stakes and innovation.** Most of a product, roughly 80 to 90 percent, is table-stakes
  features that everyone in its class has. Match convention there and do not invent. The rest
  is innovation features, where we do things our own way. Spend judgment there. The split is
  a rough guide, not a count.
- **Work in rounds.** Something small and real to look at beats something complete.
- **WORK INDEPENDENTLY. Chris does not babysit.** This is the chief aim. He gives enough to
  run. Do not ask him to approve steps. Do not show him work in progress. Do not send him a
  question the work could answer itself. Between conversations: fix, clean up, improve, speed
  up, check that everything traces through, and re-prove after every fix.
- **Come back when you're proud of it.** That means it clears the bar in `DESIGN.md`, or you
  say plainly which parts do not. His notes should be about the story. If he finds a bug or a
  slow page, that is a gap in the factory: fix it with a check, not with a promise.
- **Stop only for what you cannot do alone.** A missing secret or account. Spending past what
  was approved. Anything that cannot be undone. Park that piece, say why, and keep going on
  the rest.

*Rule 1 says "if uncertain, ask rather than guess." Read it through this section: uncertain
about a convention, look it up and record the choice; uncertain about something only Chris
can decide, hold the question for the next conversation and keep working.*

---

## Working in this repo

- **`GOAL.md` is fixed. `DESIGN.md` is a working draft.** If work and the goal disagree, stop
  and surface it (Rule 6). If work and the design disagree, fix whichever is wrong and say
  which. The goal changes only on purpose, after Chris says so, in its own commit.
- **`archive/` is reference only.** It holds v3. Read it to see how something was solved.
  Never import from it. When v4 needs a piece, copy it into the root and adapt it there, in
  its own commit. Do not copy v3's shape: the role hand-offs, the real-time judging of each
  document, the per-task file boundaries and the vanilla-JS default are what v4 left behind.
- **Settled policy is not re-argued.** It is written out in `PLATFORM.md`. S-001, S-002, S-003,
  S-005 and S-006 carry forward.
  S-007 (the UI is React, TypeScript and Tailwind) supersedes S-004. S-008 makes TypeScript
  the default. A settled position changes only through a new superseding entry.
- **The engine never learns a product's nouns.** The shared base may know "SaaS": tenant,
  member, plan, usage. It never knows a product's routes, tables or names. Those live in the
  product's own library and spec.
- **Records are written, not gated.** Every decision goes into the choices file when it is
  made. Nothing waits on it. It is reviewed after the round.
- **Lock what cannot be undone.** Production deploys, secrets, spending, and migrations
  against a remote database. File writes in a git workspace are not in that list.
- **Test gates: none yet.** v3's gates live in `archive/v3/` and apply only there. When v4
  gets its first check, list the gate commands here, and from then on they must exit 0
  before committing.

### Governing the factory's own evolution

Carried from v3, because they held up:

- **Run journal.** Every end-to-end run gets an entry before (the question it is meant to
  answer) and after (the farthest verified stage, what failed, the cheapest next proof).
- **Cheap-proof-first.** Before re-running the factory to test a fix, write the fixture or
  self-test that proves it statically, if one is possible. A paid run is the last resort.
- **Forward-progress scoreboard.** A fix that moves the failure *earlier* without moving
  delivery *farther* is not progress — record both.
- **Re-sort stop condition.** When the tempting fix is "more prompt pressure," stop and
  re-sort the rule into a better home: base code, a check, a judge, or the doctrine. The
  sorting principle is the fix, not the pressure.

---

## The standard everything is held to

Code, plans, architecture, agents, prompts, and products should each be able to say:

- here is what I know
- here is what I do not know
- here is what I am doing, and why
- here is where it can fail, and how to recover

Chris is not looking for software that is merely impressive. Chris is looking for software
that is structurally trustworthy. Preserve structural clarity while moving quickly, and
never confuse polish with readiness.
