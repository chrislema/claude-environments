# claude-environments

A factory that builds SaaS products from an idea.

You give it a class of app, a couple of example products, and a scope. It researches the
market, shows you who the customers are and what they care about, and waits for you to pick who
to serve. Then it builds the app and hands you a preview link.

Every product it builds runs on Cloudflare Workers.

## Status

**Design only. Nothing is built yet.** This branch is the start of v4.

- [`DESIGN.md`](DESIGN.md) is the whole design: the run, the one human stop, the two libraries,
  the choices file, what proves an app is done, and the open questions.
- [`CLAUDE.md`](CLAUDE.md) is the build rules for anyone, person or agent, working in this repo.
- [`archive/`](archive/) holds the previous version (v3) for reference. Nothing imports from it.

## The short version

1. **Seed.** One paragraph from you.
2. **Research.** Competitors, their features, and what customers say about them.
3. **Map.** Features against microsegments, with the comments behind each cell.
4. **Pick.** You choose the segments. This is the only stop.
5. **Build.** Feature definitions, journeys, parts, spec, assembly.
6. **Proof.** The journeys run in a real browser against the running app.
7. **Preview.** A link, and a report of what was and wasn't proven.

Two libraries make this work. A shared SaaS base holds what is the same in every product:
tenancy, sessions, billing, the usage log, and a registry of UI components. A per-product
library holds what is specific to one app. The spec names which pieces each feature is
assembled from.

## What comes next

See "What to settle next" at the end of `DESIGN.md`.
