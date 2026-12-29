# v4 — The SaaS Factory: working design

*This is a working draft, not a contract. `GOAL.md` is the fixed thing. This document is the
current best guess at how to reach it, and it gets corrected as we build. Where it is thin, it
says so (see "Where this design is thin").*

*Nothing here is built yet. First written 2026-12-27. Rewritten 2026-12-29 around how Chris
works: a fixed goal, a conversation over the research, rounds, and independent work.*

---

## What this is

A factory that builds SaaS products from an idea.

Chris hands it an idea, like "something like Kayak or Expedia, but only for comparing flight
prices." It looks around: competitors, their features, their screens, what customers say. It
brings back a map and talks it through with him. Then it builds in rounds, fixes its own
mistakes between rounds, and comes back each time it has something worth his look.

Most agent tooling works on small jobs: find the open ticket, fix the one feature, open a pull
request. This builds a product.

---

## How it runs

```
Seed ──► Goal page ──► Look around ──► Map ──► Conversation
                                                    │
                        ┌───────────────────────────┘
                        ▼
                  ┌── A round ─────────────────────────────────────┐
                  │  draft the spec  ►  build  ►  check against    │
                  │  the bar  ►  fix what failed  ►  check again   │
                  │        (repeats on its own until it clears)    │
                  └───────────────────────┬────────────────────────┘
                                          ▼
                              Round report + preview link
                                          │
                                   Chris's notes ──► next round
```

There are two loops.

- **The inner loop runs without Chris.** Build, check against the bar, fix, check again. It
  ends when the bar is cleared, or when it honestly can't be.
- **The outer loop is the rounds.** Chris looks at what came out and gives notes. The next
  round starts from those notes.

**Where Chris is involved:**

1. The seed.
2. The conversation over the map.
3. A look at each round's result.

**Where he is not:** everything else. No step waits for approval. He does not read the spec. He
does not review code.

*This replaces the 2026-12-27 design, which had one stop (the pick) and then a single run to the
end. What stays true from that version: he does not review the spec and nothing in the build
asks him for permission.*

---

## The goal page

Each product gets a short goal page, the same shape as `GOAL.md` in this repo.

- **The hill.** What this product is for, in a sentence or two.
- **On the map.** The class of app, the scope, who it serves (filled in after the conversation).
- **Off the map.** What it is not. In the flights example: no hotels, no rentals.

The factory drafts it from the seed. It gets settled in the conversation. After that it is the
fixed thing for the product, and it changes only on purpose, after Chris says so.

**Everything gets tested against it.** A feature, a choice, a note from a round. When something
doesn't fit, the factory does not quietly drop it and does not quietly build it. It lists it
under "this sticks out" in the next round report, with the question: are you sure you want
this?

**The spec is not the fixed thing.** It is a working draft the factory writes for itself and
rewrites every round. Chris never has to read it.

---

## Thin spots are questions

Any input can be detailed in one place and brushed over in another: the seed, Chris's notes in
the conversation, his notes on a round. The brushed-over part is not an instruction. It means
that part hasn't been thought through yet.

So before building on any input, the factory sorts what it was given:

- **Thick:** enough detail to build from.
- **Thin:** mentioned, but not enough to build from.
- **Missing:** something a product of this kind needs that nobody mentioned.

It knows what "a product of this kind needs" from the research. The feature inventory across
competitors is the checklist.

For anything thin or missing, in this order:

1. **Look it up.** Most gaps are answered by how everyone else already does it.
2. **If it's a table-stakes feature, decide and write it down.** The convention is the answer. It goes
   in the choices file and nobody is asked.
3. **If it's an innovation feature, or it's Chris's call** (money, access, who the product is for),
   hold it as a question for the next conversation or round report.

What it never does is fill a thin spot with a confident guess and build on it.

The same rule applies to the factory's own draft spec. Where the draft is thin, it says so in
the round report.

---

## Look around

Nobody can write the right feature list from memory. So every product starts by studying what
exists. This is where the table-stakes features come from.

The research produces four things. Every finding keeps its source.

1. **Competitors.** The ones named in the seed, plus the ones the research finds.
2. **A feature inventory.** Every feature each competitor has, itemized, with screenshots where
   we can get them.
3. **Conventions.** For each thing they all do, *how* they do it: the steps, the layout, the
   words on the buttons. In the flights example: where the search box sits, how results are
   sorted, how a price is shown.
4. **What customers say.** Comments from Reddit, review sites and wherever else they talk,
   sorted into microsegments. What each group likes, what they complain about, and what they
   keep asking for that nobody gives them.

---

## The map

The map is what Chris reacts to. It is the most important thing the factory makes, because the
conversation happens over it. It has two jobs.

**Job one: the table-stakes features.** The ones every product in this class has, each with its
convention. Expect these to be most of the product, roughly 80 to 90 percent.
These are not up for invention. The factory will match them, and the map shows what it plans to
match.

**Job two: the innovation features.** Candidates for what we do our own way, roughly 10 to 20
percent of the product. There can be several. These come out of the complaints and the
gaps: what a microsegment keeps asking for and nobody delivers. This is where Chris's judgment
goes.

The map also shows:

- **The segments.** Who they are, in plain words, with real quotes and where each came from.
- **The grid.** Segments down the side, features across the top. Each cell says how that
  segment feels about that feature and links to the comments behind it.
- **What each choice costs.** If serving a segment means buying a data feed or paying for an
  API, the map says so with options and prices. In the flights example, serving bargain hunters
  means paying for a fare data source.
- **What we couldn't find out.** Gaps are shown, not smoothed over.

---

## The conversation

Not a single yes or no. A back-and-forth over the map.

**What gets worked out:**

- Which microsegments this product serves first.
- Which features matter to them, and so which to build now.
- Which features go on the later list (the backlog), and why.
- Which innovation features this product has.
- Any spending or access the choices need.
- The goal page, settled.

**The factory's part in it** is to bring options, show the evidence, and push back. If a choice
doesn't fit the goal, it says so. If Chris describes how he's thinking about something and that
makes two backlog features more important, it says that too.

Everything decided here is written down. From this point the factory has enough to run.

---

## Rounds

A round is: draft the spec, build, clear the bar, bring it back.

**What Chris gives back** is notes on what he saw:

- "That's not what I meant."
- "You're missing this."
- "I like this."
- "Here's how I'm thinking about this part."

**What the factory does with them:**

- Rewrites the draft spec.
- Pulls features forward from the backlog when a note calls for it, and proposes others the
  note makes more important.
- Sorts each note as thick or thin, the same as any input.
- Tests each note against the goal page. A note that changes the goal is fine, but it is named
  as a goal change and the goal page is updated on purpose.

Then the next round runs.

**The first round should be small.** Something real to look at beats something complete. Notes
are easy to give once there is a thing on the screen.

---

## Working independently

**This is the chief aim of the whole design.** Chris gives enough to run. He does not babysit.

Between the conversation and a round report, and between one round's notes and the next report,
the factory works alone. On its own it:

- Fixes what's broken.
- Cleans up what it wrote.
- Speeds up what's slow.
- Checks that every button and form traces through to the data and back.
- Checks security.
- Re-runs the proof after every fix.

It does not ask Chris about any of this, and it does not show him work in progress.

**The only things that stop it:**

- A secret or an account it needs doesn't exist.
- It would have to spend more than was approved in the conversation.
- It needs an npm package that isn't on the allowed list.

Then it parks that piece, says why, and keeps going on everything else it can.

**When it can't clear the bar.** The inner loop is bounded. If the same thing keeps failing, the
factory stops trying the same fix and brings the round back with a plain account: what clears,
what doesn't, what it tried. It does not loop forever, and it does not dress up a miss as a
finish.

---

## The bar

"Proud of it" has to mean something Chris doesn't have to check. This is the list. A round does
not reach him until it clears, or until the factory says plainly which items it could not
clear.

| | What it means | How it's checked |
|---|---|---|
| **It runs** | Installs, type-checks, builds, migrates and boots | Code. The evidence chain, with four statuses and nothing inferred |
| **It works** | Every feature in the round does what its definition says | Code. Journeys run in a real browser against the running app |
| **It's familiar** | The table-stakes features work the way the research says everyone's do | Judged, against the convention records and screenshots |
| **It's fast** | Pages and API calls come in under a set budget | Code. *The budget numbers are not set yet* |
| **It traces** | Every action goes from the screen through the handler to the data and back, with names and shapes that agree | Code first (shared types won't compile otherwise), then the traceability audit |
| **It's safe** | Tenants can't see each other's data; auth and secrets are handled right | Code (tenant checks) plus the security audit |
| **It's clean** | No dead code, no leftover scaffolding, the base untouched | Code |
| **It fits the goal** | Nothing in the round sticks out from the goal page, or what does is listed | Judged |

**The test of the bar itself.** When a round comes back, Chris's notes should be about the
story: this doesn't fit, a part is missing. If he finds a bug, a slow page, or a button that
goes nowhere, that is a gap in the factory. The fix is a new check or a tighter one, so the
same kind of miss can't reach him again. It is never "try harder next time."

**Who checks.** The builder does not grade its own work. A separate prover writes the journeys
from the feature definitions without seeing the code, and can be a different model. The audits
are run by a reviewer that didn't write the code either.

---

## The round report

What Chris gets at the end of a round. Short, and written for a story-level look.

1. **The preview link.**
2. **What's in this round.** The features, in plain words.
3. **What I fixed on my own.** A count and a one-line summary, so he can see the loop closed
   without reading the details.
4. **What sticks out.** Anything that doesn't fit the goal page, with "are you sure?"
5. **Questions.** Thin spots the research couldn't answer and that are his to decide.
6. **Suggested moves.** Backlog features the factory thinks should come forward, and why.
7. **What didn't clear the bar,** if anything, stated plainly.

---

## Two libraries

### The SaaS base — shared by every product

Architecture and infrastructure. The parts that are the same in every SaaS:

- Tenant root (company), users scoped to it, roles
- Sessions and auth (PBKDF2, constant-time comparison, server-side logout)
- The two middleware layers: session and context at the root; subscription, usage and limits at
  the API layer
- The usage log (one table that serves monitoring, enforcement, billing and debugging)
- Billing state (its own table, webhook signature first, duplicate deliveries harmless)
- The rich-error helper (a denial tells the user their usage, limit, reset date and upgrade path)
- The Workers scaffold, config and environment mirroring
- **The UI registry.** Our own shadcn-compatible registry of React components: buttons, inputs,
  tables, tabs, forms, the app shell, the two-tier navigation and the header. Each one is
  already themed to the visual rules. Components the rules forbid, like dialogs, are not in it.
- **The design tokens.** One font family, the tinted neutral colors, spacing. Tailwind reads
  them, so a product cannot drift from the rules by accident.
- **The shared types.** The API contract types that both the Worker and the UI import.
- **The pinned toolchain.** React, Tailwind, Vite, the Cloudflare Vite plugin and Wrangler, at
  fixed versions, plus the list of packages a product is allowed to use.

Rules for the base:

- A worker can use it but cannot edit it during a round.
- It carries its own tests. A product never re-proves the base.
- It changes only between products, on purpose, with a version.
- Nothing goes into it on a guess (see graduation below).

The base covers the table-stakes features that every SaaS shares, whatever its class: sign-up,
sign-in, billing, settings and the app shell. A product gets them already matched to
convention.

### The product library — built per project

Everything specific to this one product, built as parts:

- The screens and UI components, as typed React components composed from the registry's
  primitives. The factory does not rebuild a button or a table. It builds the fare card out of
  them.
- The interfaces between them, as TypeScript types. A part's props are its contract.
- The product's own logic and its adapters to outside data

In the flights example: the search form, the results list, the fare card, the price-feed adapter
and the comparison logic.

Rules for the product library:

- It starts after the conversation, because the chosen segments and features decide what is
  needed. It grows each round.
- The convention records and competitor screenshots are the reference for what a part must
  **do**. We take the function, not the look. The look comes from the shared visual rules.
- Each part is shown on its own page with its states (loading, empty, error, full), so it can be
  checked alone and looked at later.
- Product parts live in the product's own repo as source.

### Graduation

When a second product needs a part the first one built, it moves into the base. For a UI part
that means publishing it to the registry. That is the only way the base grows.

### The draft spec is an assembly

With both libraries in place, the draft spec has a simple job. For each feature in the round it
names the base pieces and the product parts it is assembled from. If a feature needs something
neither library has, code catches that when the draft is written, not halfway through the
build.

Types do the second half of that job. A feature wired to a part the wrong way does not compile.

---

## Records

The paperwork in v3 had a good purpose tangled up with a bad one. The good one: look back and
see what could be improved. The bad one: stop the work to grade each document. v4 keeps the
first and drops the second.

**The choices file.** Every decision the factory makes is written down when it is made. Nothing
waits on it. This is what lets it decide table-stakes features without asking, and still be
accountable.

```
id            C-014
stage         round 2
topic         How "price alert" is delivered
why_it_matters  Segment "deal watchers" named this as their main reason to switch
options       [email only, email + in-app, in-app only]
chosen        email + in-app
basis         convention (4 of 5 competitors do both)
sources       [reddit:t3_abc123, screenshot:kayak-alerts-02]
affects       [feature:price-alerts, part:alert-form, journey:J-07]
made_by       builder
```

`basis` says why the factory was allowed to decide it alone: a convention, a settled policy,
the goal page, or something Chris said. `affects` lets you walk back from a failed journey to
the feature, to the choice, to the source.

**The product folder.** One folder holds everything about a product: the goal page, the
sources, the map, what was decided in the conversation, the backlog, and one folder per round
with its draft spec, journeys, choices, evidence and report.

**The review after.** After a round, and after a product: what went wrong, and was it a choice
or a gap in the factory? A factory gap gets fixed in the base, a check, or the doctrine. Never
by adding pressure to a prompt.

---

## Who does the work

No assembly line of roles. Four separations are kept, each because it buys independence:

- **Researchers** work in parallel and never build.
- **The builder** owns parts, draft spec and build as one job, and does its own fixing.
- **The prover** writes journeys from the definitions and never sees code.
- **The reviewer** runs the traceability, performance and security audits on code it didn't
  write.

Code runs the evidence, the checks, the deploy and the reports.

**What the builder may touch:** anything in the product's repo except the base and the journeys.

**What stays locked:** production deploys, secrets, spending, and migrations against a remote
database. Those cannot be undone. A round ends at a preview link. Pointing a real domain at it
is a separate, deliberate act.

---

## Platform and settled policy

Every product is a SaaS on Cloudflare Workers with a React, TypeScript and Tailwind UI. The
platform, the settled policy (including S-007 and S-008), what carries over from v3 and where
its architecture thinking goes are all in [`PLATFORM.md`](PLATFORM.md). Those parts are decided
and don't change round to round.

---

## Where this design is thin

This document follows its own rule. These parts are brushed over. Each is a question, not a
decision, and nothing should be built on them as if they were settled.

**Thin, and it blocks the first real round:**

1. **How research gets access.** Signing up for competitor products needs an identity and
   someone to create the accounts. Some sites block automated reading. Reddit and review sites
   are easy. Facebook groups mostly are not.
2. **How segments are cut.** Two runs on the same market should come out close. Chris has a
   segment method (goal pyramid, pain pyramid, four forces, hiring moments). Proposed: use it.
3. **Where the factory runs.** v3 was a Claude Code plugin. v4 has long independent stretches,
   which may need something else.
4. **How long it works alone.** The time and money limit on an inner loop, and how many tries
   before it brings back a miss.

**Thin, and it matters by the second or third round:**

5. **What "fast" means in numbers.** The bar needs a budget. None is set.
6. **How "familiar" is judged.** Comparing our version of a feature to a convention record is a
   judgment call. The rubric doesn't exist.
7. **How thin spots get detected reliably.** The method above is a sketch.
8. **The database across rounds.** Code can be rebuilt each round. Data can't once there are
   real users. Schema has to change through migrations that are kept as a history.
9. **How notes on a round get captured.** Typed, spoken, or marked on the screen.

**Thin, and it can wait:**

10. **How big the base is on day one.** Proposed: only what the v3 skills already settle.
11. **Where the private registry is served from.**
12. **The first product to run through it.**

---

## How we build the factory itself

The same way: `GOAL.md`, this working draft, and rounds. Not a build spec with phases followed
by a long build.

**Proposed first round** (a proposal, to talk through): take one real idea and do "look around
→ map → conversation" with the tools we already have, before writing factory code. The map is
the thing Chris reacts to, so it is the fastest way to find out what the factory actually has to
make. What that round teaches decides what gets built first.

### Layout

A guess. Only the first six entries exist today.

```
GOAL.md          the fixed thing
DESIGN.md        this working draft
PLATFORM.md      the platform, settled policy, and what carries from v3
CLAUDE.md        rules for working in this repo
README.md        what this is and where it stands
archive/         v3, for reference only; deleted once the carry-over is done
doctrine.md      the reasoning a worker needs; replaces the skills
base/            the shared SaaS base, with its own tests
  server/        tenant, sessions, middleware, usage, billing, errors
  ui/            our shadcn-compatible registry and the design tokens
  types/         the API contract types shared by Worker and UI
policy/          settled.json
engine/          product and round state, evidence, checks, deploy, reports
stages/          one short brief per stage: look around, map, define, build
prove/           the prover's brief and the browser journey runner
review/          the audits
```

**Carrying pieces from v3.** Nothing imports from `archive/`. When v4 needs a piece (the
evidence chain, the deploy report, settled policy, the scaffold, the audits), it is copied into
the root and adapted there, in its own commit.
