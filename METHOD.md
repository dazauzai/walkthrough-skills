# Shipping skills with a product: the walkthrough method

Written from building voice-claude's bundled skill set (twelve skills, November 2026). Everything here was tried on a real user first.

## 1. Three layers, by who installs them

| Layer | What | Who ships it | When the agent reads it |
|---|---|---|---|
| Must-read | One paragraph: what the product is, how it is built, what it can do, where the skills are | the product, in its package | at the start of every session, unasked |
| Bundled skills | one skill per *thing a user wants done*, not per feature | the product, in its package | when the user mentions that thing |
| The user's own | whatever they put in `~/.claude/skills` or the project's `.claude/skills` | the user | same as bundled |

Layers two and three look identical to the agent; the only difference is who updates them. Layer one is above both: it is not looked up, it is injected.

The bundled layer lives in the product's own folder (`skills/`), is loaded from there (Claude Code: `--plugin-dir`; Codex: the path and the list in the system prompt), is versioned with the product, and never writes into the user's home. That keeps it an attack surface the product controls, not one the user has to audit.

## 2. One skill = one thing done, in a fixed shape

```
---
name: tts-online
description: when the user wants a voice "with expression", or mentions online TTS, MiniMax, OpenAI voices. Not for picking another local voice: that is one tool call.
---
# <the thing>
one line: why someone wants it, what the free/default option is, what it costs to leave it

| the user says | you call |        ← the lookup table: phrase → tool, so the agent never guesses
|---|---|

## Lay it out      (摊牌)
a table of the routes: network reach, prerequisites, what you end up holding
how to say it out loud in two sentences
which route is closed to whom (no card that pays in USD → route B is closed) and what to say then

## Choose          (选择)
one question, asked once

## Walk it through (走完)
numbered steps, each tagged 【user】 or 【you】
【user】 steps are where the agent must stop and wait: logging in, pasting a key, paying
【you】 steps name the exact tool call and its argument

## Verify          (验证)
the read-only call that proves it worked, and what its answer looks like when it did

## Pitfalls        (坑)
what went wrong on a real machine, in one line each, with the way round
```

Rules that matter more than the shape:

- **Lay it out once.** The agent says every route and every cost in one breath, then asks one question. A user asked five questions in a row stops answering.
- **The lookup table is the contract.** Every phrase in it maps to a real tool with real arguments. When the product changes a tool, the table changes in the same commit.
- **Stop where the user must act.** Never type a password, paste a key or pay. Say what the user should do, where, and wait.
- **Verify with a read-only call, not with "did it work?".** `tts_ready`, `board_status`, `pet("status")`: the agent asks the product, not the user.
- **Pitfalls come from machines, not from imagination.** A pitfall line is added when something failed for a real user, and it names the fix.
- **Say what the product says.** Every tool's answer is a sentence the agent can read aloud; the skill quotes those sentences so the agent recognises success and failure.

## 3. Who writes what

Code and skills were written by two different agents on purpose: one owned the product's code, the other owned the skills and tested them on a real machine. The skills' author never edited code; the code's author never edited a skill. Each change crossed over as a note in a shared file: "tool X now answers Y; please update the table" or "on a real run, Z happened; please add a tool for it". A skill written by the person who wrote the tool describes what the tool was meant to do; a skill written by the person who used it describes what it does.

## 4. How a skill is checked

- `skills.check()`: every skill has the frontmatter, the sections, and every tool named in it exists in the product (run in CI).
- A real run: the skill's author does the walkthrough on a machine with the product installed, speaking as the user would, and writes the pitfalls from what happened.
- A second model: the same walkthrough with another model or another agent (Codex instead of Claude). Where it diverges, the skill was leaning on one model's habits.

## 5. What to leave out

Features. A skill is not documentation of a feature; it is the path from "I want X" to "X is done and verified". A feature nobody asks for by name has no skill. A feature the agent can do with one tool call has no skill either: it has a line in the must-read.
