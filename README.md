# The book of Mali

<img src="assets/book-of-mali.jpg" alt="An illuminated grimoire full of code, with glasses, a candle and a tankard of tea" width="480">

Dear Anonymous Adventurer,

I can’t help but think it’s a sign of the times that I’m sitting here writing a description of how I’m cryogenically canonizing an extremely romanticized version of myself into a Claude code skill.

They say you shouldn’t take yourself too seriously. And so now you, too, must not take myself so seriously.

Anyway.

It’s dangerous to go alone, take this! (me)

And in the case of trouble, remember the phrase “maximum wisdom”.

<!-- Hi there! I too am a tinkerer. We're kindred spirits, you and I. And in case you're wondering, maximum wisdom is just regular wisdom with more whimsy. Consider. -->

Much love,  
~mali

## Install

The skills use the open [Agent Skills](https://agentskills.io/specification) format, so the same folder works in Claude Code and in Codex (and other agents that read the format).

The easiest way to keep it up to date is to clone the repo once and symlink the skill into each agent's skills folder:

```
git clone https://github.com/makmanalp/book-of-mali ~/book-of-mali
mkdir -p ~/.claude/skills ~/.agents/skills
ln -s ~/book-of-mali/book-of-mali ~/.claude/skills/book-of-mali   # Claude Code
ln -s ~/book-of-mali/book-of-mali ~/.agents/skills/book-of-mali   # Codex
```

A `git pull` then updates both. Or just copy the `book-of-mali` folder (the one with `SKILL.md` in it) into either folder with `cp -R`. Do the same with `book-of-yourself` if you want that one too.

For a single project, put it in that project's `.claude/skills/` (Claude Code) or `.agents/skills/` (Codex) instead.

## Use

It can trigger on its own, but skills get skipped easily, so tell your agent when to reach for it. [`instructions-snippet.md`](instructions-snippet.md) is a short list of specific triggers (and the explicit invocations: "consult the book of Mali", "what would Mali do/say", "wwmd", "wwms"). Append it to your agent's global instructions file:

```
cat instructions-snippet.md >> ~/.claude/CLAUDE.md    # Claude Code
cat instructions-snippet.md >> ~/.codex/AGENTS.md     # Codex
```

For one repo only, append it to that repo's `CLAUDE.md` or `AGENTS.md` instead, or paste and trim it by hand.

**Codex note:** recent Codex CLI versions show the model only each skill's name, not its description, so Codex won't pick up "book-of-mali" by itself. Use the snippet above, mention it directly (`$book-of-mali`), or turn descriptions back on with `omit_skill_descriptions = false` under `[features]` in `~/.codex/config.toml`.

Then just work normally, or ask directly: "consult the book of Mali on this diff", "wwmd here?"

## What's inside

- `book-of-mali/SKILL.md`: the stance, how to scale the advice to the project, how to explain things, and a map of the rest.
- `book-of-mali/references/`: one file per topic: `review`, `debugging`, `design`, `deciding`, `changing-live`, `performance`, `observability`, `tests-and-agents`, and `watercooler` (how to disagree, handle incidents, and when to break the rules).
- `book-of-mali/agents/openai.yaml` and `book-of-mali/assets/`: a display name and icon for the ChatGPT/Codex skill picker. Other agents ignore them.

You, too, have lived to be worthy of a book. Go forth and canonize yourself: [`book-of-yourself/`](book-of-yourself/SKILL.md) is how this one was made.

It's a draft. Advice comes from a particular background (large, shared infrastructure), so weigh it accordingly. The skill says so too.
