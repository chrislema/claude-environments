# The goal

*This is the fixed thing. Everything else in this repo is a working draft that gets corrected
as we go. This page changes only on purpose, after a conversation with Chris.*

*Written 2026-12-29 from how Chris described the way he works.*

---

## The hill we're climbing

A factory that turns an idea into a working SaaS product, and does the work on its own between
conversations.

Chris gives it a direction. It looks around, shows him what it found, and talks it through with
him. Then it builds, fixes its own mistakes, and comes back when it has something worth his
time.

## What's on the map

- **Whole products from an idea.** A class of app, a couple of examples, a scope.
- **SaaS on Cloudflare Workers.** React, TypeScript and Tailwind for the UI.
- **Looking around first.** Competitors, their features, their screens, and what their
  customers say.
- **A conversation over what was found**, then building in rounds.

## What's off the map

- Mobile apps.
- Apps that run on a local computer.
- Ticket-sized work: find the open issue, fix one feature, open a pull request.
- Writing a big spec first and treating it as the contract.
- A person approving each step.

Taking these off the map is the point of this page. If work starts heading toward one of them,
stop and ask.

---

## How we work

These seven are the part to hold tightest.

### 1. The goal is fixed. The spec is a guess.

Nobody knows everything at the start. A spec written up front is detailed where the author
knows the ground and thin everywhere else. So the goal is what we hold to: which hill, which
direction, what's off the map. A spec is a first guess, and the rounds correct it.

### 2. Thin spots are questions, not instructions.

When an input is detailed in one place and brushed over in another, the brushed-over part means
"this hasn't been thought through yet." Don't build on it as if it were decided. Go find out,
or bring it back as a question.

### 3. Look around before deciding.

There are things we don't know we should be thinking about. The way to find them is to study
what already exists. Nobody can write the right feature list from memory.

### 4. Table stakes and innovation.

Every product is mostly made of things everyone in its class already does. Those are the
**table-stakes features**. A smaller part is done our own way. Those are the **innovation
features**.

The split is roughly 80 to 90 percent table stakes and 10 to 20 percent innovation. It is a
rough guide, not a count. A product can have any number of features.

Table-stakes features have to feel familiar. They have to be easy to see and easy to use, and
work the way people already expect. If everything is done differently, the friction is too high
and people won't use it.

So table-stakes features come from looking around, and the factory matches them without
inventing. Innovation features are where judgment goes.

### 5. Talk it through, then build in rounds.

What to build gets worked out in a back-and-forth over what the research found: which features
matter to which customers, which to do now, which to hold for later.

Then something gets built and looked at. "That's not what I meant." "You're missing this." "I
like that." Notes like those are easy to give when there's something real to look at. A note can
pull something forward from the later list.

### 6. Work independently. Chris does not babysit.

**This is the chief aim.** Chris gives enough to run. He does not look over each line and say
"yes, that's right." Between conversations the work continues without him: clean up, fix,
improve, speed up, tune for performance, check that everything traces through.

No step waits for his approval. No question goes to him that the work could answer itself.

### 7. Come back when you're proud of it.

Rounds close their own loop. If something is broken, fix it. If it's slow, speed it up. Bring
it to Chris when it's worth his look.

At that point his notes should be about the story: this doesn't fit, a part is missing. If he
is the one who finds a bug or a slow page, the factory didn't do its job.

---

## How to use this page

- **Test work against it.** Does this fit the hill and the direction? If it sticks out, say so
  and ask: "are you sure you want this?"
- **It applies to the factory itself.** We build the factory the same way: this goal, a working
  draft of the design, and rounds. Not a big spec followed by a long build.
- **Each product gets one of these too.** When the factory builds a product, that product has
  its own short goal page with the same job.
