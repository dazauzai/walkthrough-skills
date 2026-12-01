---
name: walkthrough-skill
description: Write or review a "walkthrough" skill, the kind a product ships with itself so that any agent can take an end user who cannot read code through a multi-step task in that product (connect a service, switch a provider, update, set a voice). Use when asked to write a skill for a product's users, to document a feature "for the agent", or to check a product's bundled skills. Not for skills aimed at developers calling a library.
---

# Writing a walkthrough skill

A walkthrough skill is the path from "I want X" to "X is done and verified", for an agent sitting next to an end user. It is not feature documentation. One skill per thing a user asks for by name; a thing one tool call does gets a line in the product's must-read paragraph instead.

## The shape

```
---
name: <thing>            kebab-case, the thing done, not the feature
description: <when to use it, in the user's words, and when NOT to>
---
# <The thing>
One line: why a user wants it, what the default/free option is, what it costs to leave it.

| the user says | you call |
|---|---|
| "<phrase>" | `tool` arg → `tool` arg |        every phrase maps to real tools with real arguments

## Lay it out
| route | network | prerequisites | what you end up holding |
How to say it aloud in two sentences. Which route is closed to whom, and what to say then.

## Choose
One question, asked once.

## Walk it through
1. 【user】 ...   ← the agent stops and waits: logging in, pasting a key, paying, confirming
2. 【you】 `tool` argument   ← exact call
...

## Verify
The read-only call that proves it worked, and its answer when it did.

## Pitfalls
One line per thing that went wrong on a real machine, with the way round.
```

## Rules

1. **Lay it out once, ask once.** All routes and all costs in one breath, then one question. Five questions in a row and the user stops answering.
2. **The table is a contract.** Every phrase maps to a tool the product really has, with the real argument names. When the tool changes, the table changes in the same change.
3. **Stop where the user must act.** Never type a password, paste a key or pay. Say what to do and where, then wait. Tag those steps 【user】.
4. **Verify by asking the product, not the user.** A read-only status call (`x_ready`, `x_status`) with its expected answer. "Did it work?" is not verification.
5. **Quote the product's own sentences.** Each tool answers with a sentence the agent can read aloud; the skill shows those sentences so the agent recognises success and failure without interpreting.
6. **Pitfalls come from machines.** Add a line when it failed for a real user; name the fix. Delete the line when the product fixes it.
7. **Closed routes are said, not hidden.** "No card that pays in USD → this route is closed; the others are …" is part of laying it out.
8. **Match the medium.** For a voice product every sentence must be sayable; for a chat product it can be longer. Never make the user read a list they are meant to hear.

## Reviewing an existing walkthrough skill

Check, in this order, and report each as pass/fail with the line in question:

- Does the description say when **not** to use it?
- Does every row of the table name a tool that exists, with its real arguments?
- Is there exactly one question to the user before the walk?
- Is every step tagged 【user】 or 【you】, and does every 【you】 step name a call?
- Is verification a read-only call with its expected answer quoted?
- Do the pitfalls read like incident notes (what happened, on what, the way round), not advice?
- Could another model follow it without the author's habits? (Read it as a stranger: anything that assumes a tool's undocumented behaviour fails.)

## Shipping the skills with a product

- Put them in the product's folder (`skills/<name>/SKILL.md`, plus one must-read paragraph in `skills/README.md`), version them with the product, load them from there (Claude Code: `--plugin-dir`; agents without a skill mechanism: the path and the list in the system prompt). Never install into the user's home from the product.
- Add a check to CI: frontmatter present, sections present, every tool named exists.
- Keep code and skills with different owners when you can: the one who used the tool on a real machine writes the skill; the one who wrote the tool reads it and fixes the tool, not the skill.
