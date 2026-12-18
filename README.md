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

Copy the `book-of-mali` folder (the one with `SKILL.md` in it) into your Claude Code skills folder:

```
cp -R book-of-mali ~/.claude/skills/
```

That makes it available in all your projects. Copy `book-of-yourself` the same way if you want that one too. For a single project, copy it into that project's `.claude/skills/` instead.

## Use

It can trigger on its own, but skills get skipped easily, so tell your agent when to reach for it. This appends a short list of specific triggers (and the explicit invocations: "consult the book of Mali", "what would Mali do/say", "wwmd", "wwms") to your global `CLAUDE.md`:

```
cat claude-md-snippet.md >> ~/.claude/CLAUDE.md
```

For one repo only, append it to that repo's `CLAUDE.md` instead. The snippet is in [`claude-md-snippet.md`](claude-md-snippet.md) if you'd rather paste it by hand or trim it.

Then just work normally, or ask directly: "consult the book of Mali on this diff", "wwmd here?"

## What's inside

- `book-of-mali/SKILL.md`: the stance, how to scale the advice to the project, how to explain things, and a map of the rest.
- `book-of-mali/references/`: one file per topic: `review`, `debugging`, `design`, `deciding`, `changing-live`, `performance`, `observability`, `tests-and-agents`, and `watercooler` (how to disagree, handle incidents, and when to break the rules).

You, too, have lived to be worthy of a book. Go forth and canonize yourself: [`book-of-yourself/`](book-of-yourself/SKILL.md) is how this one was made.

It's a draft. Advice comes from a particular background (large, shared infrastructure), so weigh it accordingly. The skill says so too.
