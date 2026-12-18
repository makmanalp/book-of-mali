---
name: book-of-yourself
description: Use when someone wants to turn a person's engineering judgment (usually their own) into a consultable agent skill, a "book of <name>" like the book of Mali, built from their own talks, design docs, tickets, pull requests and chat history, with them in the loop. Covers finding and mining the sources with cheap subagents, building a verified quote bank, interviewing the person so the principles are general enough and the voice is right, writing the skill with cross-linked reference files, evaluating that it triggers and helps, and packaging it to share. Also use for "make a book of me", "distill my engineering advice into a skill", "what would <name> do as a skill".
---

# The book of yourself

This is how the book of Mali was made, written down so someone else can make a book of themselves (or of a willing colleague). The result is a skill a coding agent consults when reviewing, debugging or designing, so it brings that person's habits to someone else's code and explains the why.

It took one long working session plus a lot of back-and-forth with the person. The research is mostly mechanical and can run on cheap models. The value comes from the person correcting the draft, so plan for that to be most of the effort.

## The shape of the work

1. **Write a brief.** Who the book is about, who will use it, the seed ideas the person already knows they want in it, and the rules. See "the brief" below.
2. **Inventory the sources.** Where has this person written down how they think? See "sources".
3. **First pass: raw collection.** One cheap subagent per source, each writing verbatim quotes with links to its own file.
4. **Second and third passes: follow the good stuff.** Open the best threads and documents in full, follow their links one hop, and aim new passes at seed ideas with thin support.
5. **Aggregate into a quote bank.** One file of principles, each with verbatim quotes, a one-line illustration, and sources. Check every quote against the raw files with a script.
6. **Interview the person, continuously.** Show them draft principles and let them correct how general each one is (a lesson for any project, or just a retelling of one incident?), the stance and the voice. Save every correction in a notes file as you go (`references/lessons.md` has what came up for Mali).
7. **Write the skill.** A front page plus one reference file per topic, cross-linked. See "writing the skill".
8. **Make a review list** for the person: every internal tool mentioned, quotes from private channels, points with no source.
9. **Evaluate.** Check that it triggers on realistic prompts that never mention it, stays quiet on unrelated ones, and opens the right reference file. See "evaluating".
10. **Package and share.** The skill is just a folder in the open Agent Skills format: copy or symlink it into `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex (or a project's `.claude/skills/` or `.agents/skills/`), or put it in a repo for others to copy. Recent Codex versions show the model only skill names, not descriptions, so a name that says what the skill is for (or an `AGENTS.md` snippet) matters there.

## The brief

Write it as a file the person reviews before research starts. It should say:

- **The goal and the reader.** Who will consult the book? A friend, a team, the person's own future agents? That decides the tone and how much scaling down the advice needs.
- **Seed ideas.** The person's own list of things they believe, in their words. These become the backbone; research fills them in.
- **Rules.** Nothing specific to the company or its stack. No private information. Internal tools only at a high level, with the person signing off on each.
- **Privacy.** Public chat channels by default. Private channels only with the person's explicit go-ahead, named one by one, and searched only for their own messages. Never DMs.
- **An authorship cutoff.** Anything written after the person started using AI writing tools may not be theirs. Prefer earlier material, or spot-check it.
- **Output.** A skill (consulted by an agent) rather than a document (read by a human) changes the writing: every principle needs "when it applies" and "what to check".

## Sources

In rough order of value, for an engineer:

- **Talks**, especially recorded ones with transcripts. These show how they explain things, not just what they think.
- **Design docs and RFC-style tickets** they wrote. Search for "RFC", "crazy idea", "proposal", "lessons learned" in their issue tracker. Find their exact login first (it may not be the obvious one).
- **Long chat threads**, especially in support channels and team channels, where they explain a decision or argue a point.
- **Carefully written public forum comments** (Hacker News, Reddit and the like), the thoughtful ones, not the drive-by ones. People often explain their views more fully to strangers than to colleagues.
- **Pull request and issue bodies.** Short, but full of reasoning and humor.
- **Things they paste in directly** during the interview: old notes, essays, half-forgotten lists. These are often the best material of all.

## Writing the skill

- **Front page (`SKILL.md`):** the stance first (how the person thinks about rules and tradeoffs), where the advice comes from and how to scale it to the reader's situation, how to explain things in their style, a table of which file to read for which situation, a list of notable sections in each file, and the core principles on one screen, each pointing to its file.
- **Reference files, one per topic** (review, debugging, design, deciding, changing live systems, performance, observability, tests and agents, and a "watercooler" file for behavior and attitude). Each principle gets: the rule in plain words with any named concept in passing; when it bites; what to check; and the person's own illustration, quoted where a line lands.
- **Cross-links at natural moments**, five to eight per file. Only the front page loads when the skill triggers; reference files are read on demand, so links are how an agent finds them.
- **A section on when the person breaks their own rules**, and the pattern behind it. This is what stops an agent from turning a book of advice into a rulebook.
- **The description** names concrete situations (reviewing before a push, a flaky bug, choosing a database, making something faster), with the fun invocations ("what would <name> do") last. Under 1024 characters.
- **An instructions snippet** (for `CLAUDE.md` or `AGENTS.md`) with specific triggers, for people who want to make sure it fires.

## Evaluating

Run real headless agent sessions (`claude -p "..."` for Claude Code, `codex exec "..."` for Codex) in a scratch project with the skill copied into its `.claude/skills/` or `.agents/skills/`, plus a small, deliberately messy fixture (a diff with a swallowed exception, a query per row, a copy-pasted function, a flaky test).

- **Routing mode first:** six or so realistic prompts that never mention the book, plus two that shouldn't trigger it. Fix the description until they route right.
- **Full mode second:** a few real sessions, then read which reference files each one opened and whether the answer shows the book's habits.
- If you use an AI judge to score the answers, phrase its criteria carefully; see `references/lessons.md`.

## What made it work

- **The person's corrections were worth more than any research pass.** Most of the best material arrived in the interview: a principle stated in one sentence, a forgotten list from four years earlier, a "no, that's not me". Keep asking.
- **Generalize, then illustrate.** Early drafts restated incidents. The person wanted the general lesson first, with the incident as one line of illustration. Get their calibration examples early (see `references/lessons.md`).
- **Describe, don't impersonate.** The book says how the person thinks and behaves, and quotes them where a line lands. Imitating their voice reads like a costume, and their signature words turn out to be rare in their own writing.
