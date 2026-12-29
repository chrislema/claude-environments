# Archive

Reference only. Nothing in the root imports from here, and nothing here is being maintained.

## What's in it

`v3/` is the whole repo as it stood at commit `f0c5059` (2026-07-09), moved here with `git mv`
so each file keeps its history. That is the v3 "Evidence Engine": a Claude Code plugin that took
a vision and a spec and delivered a Cloudflare Worker through a judged, role-based pipeline.

v1, v2 and v3 were never separate trees. They were one codebase that changed over time, so there
is one folder. `v3/spec-v3.md` covers what v3 added over v2.

## How to use it

- **Read it** to see how something was solved: the evidence chain, gate synthesis, the deploy
  report, the settled-policy registry, the scaffold, the SaaS architecture skills.
- **Carry a piece forward on purpose.** When v4 needs something from here, copy it into the
  root and adapt it there, in its own commit. Do not import from `archive/`.
- **Do not copy its shape.** The role hand-offs, the real-time judging of each document, the
  per-task file boundaries and the vanilla-JS default are the parts v4 left behind. `DESIGN.md`
  in the root says why.

## Running the old plugin

The plugin manifest moved with everything else (`v3/.claude-plugin/`), so the plugin does not
load from this branch. To use v3 as it was, check out commit `f0c5059`, which is where `main`
pointed when this archive was made.

v3's own test gates still pass from inside the archive:

```
node archive/v3/checks/run-all.mjs
node archive/v3/scripts/aggregate.test.mjs
node archive/v3/scripts/deterministic-path.test.mjs
node archive/v3/scripts/boundary-hook.test.mjs
node archive/v3/scripts/scaffold.test.mjs
node archive/v3/scripts/synthesize-gate.test.mjs
node archive/v3/scripts/deploy-report.test.mjs
node archive/v3/scripts/classify-failure.test.mjs
```

They apply to the archive only. They are not gates for v4 work.

## When this goes away

Once the carry-over is done, this folder gets deleted. Git history keeps it.
