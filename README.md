# Walkthrough skills

Two [Agent Skills](https://agentskills.io) (`SKILL.md`, the open format Claude Code, Codex, Cursor, Gemini CLI and others read), and the method behind them.

| Skill | What it does |
|---|---|
| [`product-review`](skills/product-review/SKILL.md) | Reviews a piece of software **as a product**: from the first thirty seconds on its README to uninstalling it, with evidence for every finding and a verdict on whether it is a product yet. Built from ISO/IEC 25010, Nielsen's heuristics, Google's production readiness reviews, the OpenSSF Best Practices criteria, Diátaxis and the Joel Test, cut down to what a one-person or small-team tool actually needs. |
| [`walkthrough-skill`](skills/walkthrough-skill/SKILL.md) | Teaches an agent to write *walkthrough* skills: skills a product ships with itself so that any agent can take an end user through a multi-step task in that product (set up a voice, switch a provider, update) without reading its source code. |

Install either into your agent:

```
npx skills add dazauzai/walkthrough-skills
```

or copy a folder under `skills/` into `~/.claude/skills/` (Claude Code), `.codex/skills/`, or wherever your agent looks.

## Why "walkthrough"

Most skills that products ship today are written for *developers*: "here is how to call my library". The skills in [voice-claude](https://github.com/dazauzai/voice-claude) are written for the agent that sits next to an *end user* who cannot read code: the agent lays out the options and their costs once, lets the user choose once, then carries the task through, stopping only where the user must act in person (log in, paste a key), and verifies the result before saying "done". That shape came from watching a non-developer use a voice assistant for a week: every multi-step thing went wrong in the same three places, and a skill written in this shape fixed each of them.

The method, in one page: [METHOD.md](METHOD.md) ([中文](METHOD.zh.md)).

## License

MIT.
