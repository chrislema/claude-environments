# v4 — The SaaS Factory

*Status: design. Nothing here is built yet. Written 2026-12-27 from a working session with Chris.
v1–v3 stay in the repo root as reference. Everything new goes in `v4/`.*

---

## What this is

v3 is a delivery engine. You hand it a vision and a spec, and it builds a Cloudflare Worker.

v4 is a factory. You hand it an idea, like "something like Kayak or Expedia, but only for
comparing flight prices." It researches the market, shows you who the customers are and what
they care about, waits for you to pick who to serve, and then builds the app.

You show up once, to pick. Everything before that is legwork. Everything after that runs to a
working app on a preview link.

Most agent tooling today works on small jobs: find the open ticket, fix the one feature, open a
pull request. That is not what this is. This builds a product from an idea.

---

## Target platform

This does not change from v3. Every product the factory builds is a SaaS that runs on
Cloudflare.

- **Deployment model:** standalone Cloudflare Workers with Static Assets, always (settled
  policy S-001). The shared SaaS base is built on it.
- **Services available to every product:** D1, KV, R2, Durable Objects (SQLite-backed), Queues,
  Workflows, Workers AI, the rate-limiting binding, Cron Triggers, Service Bindings, and
  Hyperdrive when a spec names an existing Postgres.
- **How services get chosen:** the factory knows the whole platform and picks per feature, by
  the rules already settled. Workflows only when one step's output feeds the next. Every queue
  consumer has a dead-letter queue. KV never holds relational truth. A product does not get a
  Durable Object or a Workflow unless one of its features needs it.
- **Frontend:** vanilla HTML, CSS and JS, served from the Worker's Static Assets binding
  (S-004).
- **Models inside a product:** the cheap, fast model for rule work; Claude for judgment (S-002).
- **Deploys:** the Wrangler versioned path, upload → verify → promote (S-005). A run ends at a
  preview URL.

---

## What changed since v3, and why it needs a new folder

| | v3 | v4 |
|---|---|---|
| Starts from | A vision and a spec you wrote | An idea, a couple of examples, a scope |
| Who decides what to build | You, before the run | Research proposes, you pick, the factory writes the spec |
| Who builds | Six roles handing work to each other | One worker that owns the whole build |
| Written records | Judged in real time as gates | Written at the time, reviewed after the run |
| SaaS architecture thinking | 17 skills a worker re-reads each run | Built once as code, plus checks, plus one short doctrine |
| Proof | HTTP probes | HTTP probes and journeys in a real browser |
| Human stops | Plan problems, stuck tasks, production approval | One: the pick |

v3 was written in July 2026 for Sonnet-class builders, and it says so. The roles, the hand-offs
and the real-time judging of each document were there to keep weaker models from drifting.
Models today can hold a whole build. So the method gets looser. The facts do not.

**What carries over from v3 unchanged:**

- Facts are computed, judgments are judged.
- No model sits between a check running and the file a gate reads.
- Evidence is executed. Every item is `executed_pass`, `executed_fail`, `not_executed`, or
  `not_applicable` with a reason. Nothing is ever inferred as passing.
- Settled policy is versioned data (`policy/settled.json`), changed only by a superseding entry.
- The engine never learns a product's nouns.
- Deploys are versioned, with the rollback recorded before promotion.
- The engine doctrine: cheap proof first, and when the tempting fix is more prompt pressure,
  move the rule into a check instead.

---

## The run

| # | Stage | Done by | Produces |
|---|---|---|---|
| 0 | **Seed** | You | One paragraph: class of app, example products, scope |
| 1 | **Research** | Many workers in parallel | Competitors found, sites and pricing read, screenshots, customer comments. Every finding keeps its source |
| 2 | **Map** | Model, checked by code | Features, microsegments, and how each segment feels about each feature |
| 3 | **Pick** | **You** | Which segments to serve. The only stop |
| 4 | **Definitions** | Model | For each chosen feature: what it is, and what "delivered" means |
| 5 | **Journeys** | A separate prover | The steps a real user takes, written before any code exists |
| 6 | **Parts** | Builder | The product library: components, screens, interfaces, product logic |
| 7 | **Spec** | Builder, gap-checked by code | Each feature written as an assembly of base pieces and product parts |
| 8 | **Build** | Builder | The app |
| 9 | **Proof** | Code | The evidence chain and the journeys, run against the live app |
| 10 | **Preview** | Code | A link you can click, and a report of what was and wasn't proven |

After stage 10 there is a run review. It is not part of the run and nothing waits on it.

---

## The one stop

Because nothing is reviewed after the pick, the pick has to carry everything that is yours to
decide. So the map is the most important thing the factory makes. It has to show:

1. **The segments.** Who they are, in plain words, with real quotes from real people and where
   each quote came from.
2. **The features.** What each competitor has, with screenshots where we could get them.
3. **The grid.** Segments down the side, features across the top. Each cell says how that
   segment feels about that feature, and links to the comments behind it.
4. **What each choice costs.** If serving a segment means buying a data feed, opening an account
   with a third party, or paying for an API, the map says so with options and prices. In the
   flights example, picking the bargain-hunter segment means paying for a fare data source.
5. **What we couldn't find out.** Gaps are shown, not smoothed over.

You pick segments. The features that matter to those segments fall out of the grid. You can
strike one or add one. Any spending or access the choice needs is approved right there.

Then it goes. The spec is not shown to you before the build.

**The only things that can stop a run after the pick:**

- A secret or account the run needs does not exist.
- The run would spend more than you approved at the pick.

In those cases the run parks and says why. It does not guess, and it does not ask about anything
else. Every other decision gets made and written down.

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
- The app shell and the visual rules: two-tier navigation, the header, one font family, no
  modals, no gradients, vanilla HTML, CSS and JS

Rules for the base:

- A worker can use it but cannot edit it during a run.
- It carries its own tests. A product never re-proves the base.
- It changes only between runs, on purpose, with a version.
- Nothing goes into it on a guess (see graduation below).

### The product library — built per project

Everything specific to this one product, built as parts **before** the spec is written:

- The screens and UI components
- The interfaces between them
- The product's own logic and its adapters to outside data

In the flights example: the search form, the results list, the fare card, the price-feed adapter
and the comparison logic.

Rules for the product library:

- It is built after the pick, because the chosen segments and features decide what is needed.
- Competitor screenshots are the reference for what a part must **do**. We take the function,
  not the look. The look comes from the shared visual rules.
- Each part is shown on its own page with its states (loading, empty, error, full), so it can be
  checked alone and looked at later.

### Graduation

When a second product needs a part the first one built, it moves into the base. That is the only
way the base grows.

### The spec is an assembly

With both libraries in place, the spec has a simple job. For each feature it names the base
pieces and the product parts it is assembled from. If a feature needs something neither library
has, code catches that when the spec is written, not halfway through the build.

---

## Where the v3 architecture thinking goes

The 17 skills in v3 hold a real position on how a SaaS should be built. That thinking is the
asset. The form, 17 procedure files each tagged to a role, is what aged. Using the repo's own
sorting principle, each idea gets one home:

| Thinking | v4 home |
|---|---|
| Verify identity once at entry; check permission at the capability boundary; logic assumes permission | **Base code** (middleware) + **check** (no auth calls inside services) |
| Root layer does session and context; API layer does subscription, usage, limits | **Base code** |
| Handlers only extract, call, log usage, return | **Base code** (the handler wrapper) + **check** |
| Company as tenant root; every tenant table scoped | **Base code** (schema) + **check** (every product table has the tenant key and every query filters on it) |
| UUID text keys, CHECK-constrained statuses, timestamps, indexed foreign keys, soft delete | **Check** on every migration |
| Billing in its own table; signature first; idempotent webhooks; explicit status mapping | **Base code** |
| Database is the truth; caches are derived; invalidate on write | **Doctrine** + **check** where provable |
| Logic throws, boundaries catch, recovery is separate; stuck instead of guessing | **Base code** (boundary handler) + **doctrine** |
| Denials carry usage, limit, reset date, upgrade path | **Base code** (rich-error helper) |
| Workflows only for real dependency chains; queues always have a dead-letter queue | **Doctrine** (the choice) + **check** (the DLQ) |
| Cheap model for rule work, Claude for judgment | **Settled policy** (S-002, already there) |
| Visual rules and navigation | **Base code** (app shell) + **check** (already has teeth in v3) |

**Doctrine** is one short document, `v4/doctrine.md`. It holds the reasoning a worker needs for
the calls that are different in every product. It replaces the skills as reading material.

Most of the old skills are written as audits ("verify", "inspect", "flag"). They move to
`v4/review/` and become the lens for the review after a run.

---

## Records: decisions made and written down

The paperwork in v3 had a good purpose that got tangled up with a bad one. The good purpose:
look back at a run and see what could be improved. The bad one: stop the run to grade each
document. v4 keeps the first and drops the second.

**The choices file.** Every decision made during a run is written down when it is made, by
whoever made it. Nothing waits on it. It uses the shape v3 already has for a decision log, with
three additions:

```
id            C-014
stage         definitions
topic         How "price alert" is delivered
why_it_matters  Segment "deal watchers" named this as their main reason to switch
options       [email only, email + in-app, in-app only]
chosen        email + in-app
sources       [reddit:t3_abc123, screenshot:kayak-alerts-02]     <- added
affects       [feature:price-alerts, part:alert-form, journey:J-07] <- added
made_by       builder                                            <- added
```

It covers the front half too: why these competitors, why the segments were cut this way, why a
comment was read as positive or negative.

**Why `affects` matters.** When a journey fails or the app comes out wrong, you can walk back:
failed journey → feature → the choices behind it → the sources behind those. That is what makes a
run reviewable.

**The run folder.** One folder holds the whole run and nothing else does: seed, sources, map,
pick, definitions, journeys, parts list, spec, choices, evidence, deploy report. A run can be
rebuilt from that folder alone.

**The review after.** After each run: what went wrong, and was it a choice or a gap in the
factory? A factory gap gets fixed in the base, a check, or the doctrine, never by adding
pressure to a prompt. The run journal from v3 continues.

---

## What proves the app is done

1. **Every chosen feature has at least one journey.** A journey is the steps a real user takes
   and what they should see.
2. **The prover never sees the code.** It writes journeys from the feature definitions, before
   the build. The builder cannot grade its own work. The prover can be a different model.
3. **Each journey traces back.** Journey → definition → segment → the comments and screenshots
   it came from.
4. **The evidence chain runs.** Install, tests, config checks, dry-run deploy, local migrations,
   boot the app, run the probes. Same four statuses as v3.
5. **The journeys run in a real browser** against the running app. This is new in v4.
6. **The base tests still pass, untouched**, and the tenant checks pass on the product's tables.
7. **The gate fails closed.** A feature with no executed proof is reported as not proven.

"Done" is a preview link plus a report that lists every feature as proven, failed, or not
proven, with the reason. Pointing a real domain at it is a separate, deliberate act.

---

## Who does the work

No assembly line of roles. Three separations are kept, each because it buys independence:

- **Researchers** work in parallel and never build.
- **The builder** owns parts, spec and build as one job, start to finish.
- **The prover** writes journeys and never sees code.

Code runs the evidence, the gates, the deploy and the reports.

**What the builder may touch:** anything in the product's repo except the base and the journeys.
File writes inside a git workspace can be undone, so they are not locked down task by task the
way v3 did it.

**What stays locked:** production deploys, secrets, spending, and migrations against a remote
database. Those cannot be undone.

---

## What v4 leaves behind

- Roles as a chain of hand-offs (planner → architect → engineer → designer → tester → deployer)
- Judging each document in real time. The rubrics become tools for the review after a run. The
  one exception: whether the journeys cover the features is still judged before the build.
- Per-task file boundaries
- The 17 skills as procedures a worker reads
- Proof by HTTP probe only
- The spec as something you write and hand in

---

## Open questions

These are not settled. Each one changes the design.

1. **Research access.** Signing up for competitor products needs an identity and someone to
   create the accounts. Some sites block automated reading. Reddit and review sites are easy to
   read. Facebook groups mostly are not.
2. **How segments are cut.** The method needs to be fixed so two runs on the same market come
   out close to each other. Chris already has a segment method (goal pyramid, pain pyramid,
   four forces, hiring moments). Proposed: use it.
3. **The database after first release.** Code can be rebuilt. Customer data cannot. Schema has
   to come from the features in a repeatable way, with migrations kept as a history.
4. **How big the base is on day one.** Proposed: only what the v3 skills already settle, and
   nothing more.
5. **Where it runs.** v3 is a Claude Code plugin. v4 might be one too, or might not.
6. **Budget per run.** Time and money limits, and what happens when one is hit.
7. **The first product to run through it.**

---

## Proposed layout

```
v4/
  DESIGN.md        this file
  doctrine.md      the reasoning a worker needs; replaces the skills
  base/            the shared SaaS base, with its own tests
  policy/          settled.json, carried from v3
  engine/          run state, evidence, gates, deploy, reports (from v3 scripts)
  checks/          deterministic checks, including the new tenant and schema checks
  stages/          one short brief per stage: research, map, define, parts, spec, build
  prove/           the prover's brief and the browser journey runner
  review/          the audits, for after a run
```

## What to settle next

1. The format of the map. Everything before the pick exists to fill it, and everything after
   reads from it.
2. Open questions 5 and 7.
3. Pulling the base out of the v3 skills.
