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

## Dive in

The book is plain Markdown, so you can read it straight through without any agent. Each chapter opens with its own contents list. A good first page in each:

- **[Review](book-of-mali/references/review.md):** how to review a change: work out what stage it's at, name the one to three things that matter, and leave the rest. Start with [the checklist](book-of-mali/references/review.md#the-checklist), or [when the whole codebase is the problem](book-of-mali/references/review.md#when-the-whole-codebase-is-the-problem) if it's that kind of week.
- **[Debugging](book-of-mali/references/debugging.md):** debugging is ruling things out. An eight-step [workflow](book-of-mali/references/debugging.md#the-workflow), then the habits behind it: [a label is not an explanation](book-of-mali/references/debugging.md#1-a-label-is-not-an-explanation), [slice the data until one grouping explains it](book-of-mali/references/debugging.md#4-slice-the-data-until-one-grouping-explains-it), [silence is not good news](book-of-mali/references/debugging.md#11-silence-is-not-good-news).
- **[Design](book-of-mali/references/design.md):** work backwards from the use case and shape the data to how it's used. Start with [mess is fine if it's contained](book-of-mali/references/design.md#5-mess-is-fine-if-its-contained), [say it once](book-of-mali/references/design.md#9-say-it-once-dry-at-every-level), [think in end-to-end paths](book-of-mali/references/design.md#16-think-in-end-to-end-paths).
- **[Deciding](book-of-mali/references/deciding.md):** what to do next, and how to choose. [Biggest problem, smallest effort, repeat](book-of-mali/references/deciding.md#1-biggest-problem-smallest-effort-repeat), [list four or five options on a spectrum](book-of-mali/references/deciding.md#2b-for-a-real-choice-list-four-or-five-options-then-lay-them-on-a-spectrum), [do it by hand before you automate it](book-of-mali/references/deciding.md#8-do-it-by-hand-before-you-automate-it).
- **[Changing live systems](book-of-mali/references/changing-live.md):** migrations, refactors and rollouts without drama. [Prefer changes you can undo](book-of-mali/references/changing-live.md#1-prefer-changes-you-can-undo), [build the new beside the old](book-of-mali/references/changing-live.md#2-build-the-new-beside-the-old-then-cut-over), [rollout is most of the work](book-of-mali/references/changing-live.md#14-rollout-is-most-of-the-work).
- **[Performance](book-of-mali/references/performance.md):** measure, fix one thing, measure again. [The bottleneck moves](book-of-mali/references/performance.md#2-the-bottleneck-moves), [averages hide the spike](book-of-mali/references/performance.md#7-averages-hide-the-spike), [fix the work before you buy hardware](book-of-mali/references/performance.md#3-fix-the-work-before-you-buy-hardware).
- **[Observability](book-of-mali/references/observability.md):** how you'd know it broke. [Know what a number actually counts](book-of-mali/references/observability.md#1-know-what-a-number-actually-counts), [error messages are an interface](book-of-mali/references/observability.md#10-error-messages-are-an-interface), [think in failure modes](book-of-mali/references/observability.md#19-think-in-failure-modes-not-components).
- **[Tests and agents](book-of-mali/references/tests-and-agents.md):** building with an agent without losing the plot. Start with [clay, not marble](book-of-mali/references/tests-and-agents.md#clay-not-marble): make the outside rigid, keep the inside soft.
- **[Watercooler](book-of-mali/references/watercooler.md):** the people side. [Match the feedback to the stage](book-of-mali/references/watercooler.md#1b-match-the-feedback-to-the-stage-1-10-90), [calm in an incident](book-of-mali/references/watercooler.md#10-in-an-incident-calm-narrow-honest), and [when Mali breaks his own rules](book-of-mali/references/watercooler.md#13-when-mali-breaks-his-own-rules).

Short on time? [The core of it, on one screen](book-of-mali/SKILL.md#the-core-of-it-on-one-screen) is eighteen lines.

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
