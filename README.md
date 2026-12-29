# claude-environments

A factory that turns an idea into a working SaaS product, and does the work on its own between
conversations.

You give it a class of app, a couple of example products, and a scope. It looks around at
competitors and what their customers say, brings back a map, and talks it through with you.
Then it builds in rounds, fixes its own mistakes, and comes back each time it has something
worth your look.

Every product it builds runs on Cloudflare Workers.

## Status

**Design only. Nothing is built yet.** This branch is the start of v4.

## Read these, in this order

1. [`GOAL.md`](GOAL.md) — the fixed thing. The hill, the direction, what's off the map, and the
   seven ways of working. One page.
2. [`DESIGN.md`](DESIGN.md) — the working draft of how to get there. It is a first guess and it
   says where it is thin.
3. [`CLAUDE.md`](CLAUDE.md) — the rules for anyone, person or agent, working in this repo.

For reference: [`PLATFORM.md`](PLATFORM.md) has the Cloudflare platform, the settled policy, and
what carries over from v3.

[`archive/`](archive/) holds the previous version (v3) for reference. Nothing imports from it.

## The short version

1. **Seed.** One paragraph from you.
2. **Look around.** Competitors, every feature they have, how they each do the common things,
   and what customers say.
3. **Map.** The table-stakes features every product in this class has, the candidates for
   innovation features, and features against microsegments.
4. **Conversation.** A back-and-forth over the map: who to serve, what to build now, what to
   hold for later.
5. **Rounds.** Build, check against the bar, fix, check again, all without you. Then a preview
   link and a short report. Your notes start the next round.

The bar a round has to clear before it reaches you: it runs, it works in a real browser, the
table-stakes features feel familiar, it's fast, every action traces through to the data, it's safe,
it's clean, and it fits the goal.

## What comes next

See "How we build the factory itself" at the end of `DESIGN.md`.
