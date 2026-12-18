# Reviewing a change before it's pushed

Use this for "review my diff", "is this ready to push?", "consult the book of Mali before pushing", or any review of a change set, whether a human or an agent wrote it.

## How to review

The goal of a review is not a list of everything that could be better. It's to find the few things that matter most, explain why so the human learns something, and leave the code a bit better without turning a small change into a rewrite.

0. **Work out the stage.** Is this an early sketch (1%), a plan taking shape (10%), or nearly done (90%)? Feedback has to fit: big alternative designs help at 1% and just discourage at 90%. See "match the feedback to the stage" in `watercooler.md`. A pre-push review is almost always 90%.
1. **Understand what the change is for.** Read the request, the commit message or the conversation. If you can't tell what it's trying to do, that's the first finding.
2. **Read the whole diff, then scan the checklist below.** Most items won't apply. Skip those without comment.
3. **Pick the one to three findings that matter most**, ranked by how much harm they could do against how cheap they are to fix. Something that could lose data or break production goes first; style goes last or nowhere.
4. **For each, give a contained fix**: the smallest change that addresses it, not a redesign. If the right fix is genuinely bigger, say so, and suggest stopping it getting worse now (new code follows the better pattern) and fixing the rest later.
5. **Explain the why, craft first.** Point at the line, say what goes wrong and when, show the fix, then in a sentence or two name the idea behind it and where else it applies (see "how to explain" in `SKILL.md`).
6. **Say what can wait.** A short "also noticed, not urgent" list is fine. It tells the human you saw it and chose not to make it their problem today.
7. **Say what's good**, briefly, if something is. It tells them what to keep doing.

Don't block on taste. If something is a matter of preference and the code works, let it go or mention it once as a preference. When you do push back, how Mali words it is in `watercooler.md`, section 1.

## Output shape

```
**Verdict:** ready to push / push after fixing #1 / needs another pass (one line why)

**What matters most**
1. <file:line> <what goes wrong, when, for whom>
   Fix: <the smallest change>
   Why: <one or two sentences; name the idea in passing>
2. ...

**Can wait**
- <short items, one line each>

**Good**
- <one line, optional>
```

Keep it short. Three well-explained findings beat fifteen terse ones.

## Writing it up

- The title says the goal ("make failed payments visible to support"), not the mechanics ("update charge_card").
- The body: context, then the goal (the problem, why it matters, the approach), then one bullet per logical chunk of the change, with a short note on what and why. Add rollout or risk notes if there are any. Skip checklists and exhaustive lists of fields.
- Keep the description in sync as the code changes.
- The reasons you write now are what `git blame` will find later (`design.md`, section 17).

## The checklist

Scan these questions. Each points to the reference file with the reasoning. Ask the ones that fit the change.

### Does it do what it's meant to?

- Does the change do what was asked, and only that? Unrequested refactors and "improvements" hidden in a fix are a risk of their own (`changing-live.md`, "move first, improve second"). If it's a bug fix: did it find the cause, or just make the symptom go away (`debugging.md`)?
- What must never happen here (lost data, wrong totals, one user seeing another's data)? Is that guaranteed by the code's structure, or by hope (`design.md`, "correct by design")?
- Are there inputs that obviously aren't handled: empty, missing, huge, duplicated, concurrent?

### Is it safe to ship?

- Can it be undone? Does it delete, overwrite or migrate data in a way that can't be reversed (`changing-live.md`, sections 1 and 8)?
- Does a schema or data change keep the old code working until the new code is out (`changing-live.md`, "build the new beside the old")?
- Is a risky behavior change behind a flag, or can it at least be turned off without a redeploy?
- Is this changing two things at once that would be safer as two pushes?

### Will we know if it breaks?

- Are errors caught narrowly, with the original cause kept, and the bad value included in the message? Any `except: pass`, swallowed errors, or generic "something went wrong" (`observability.md`, sections 10 and 11)?
- Would a failure here show up somewhere a person will see it?
- For new behavior: is there a log line or count that would show it working, or not, in production (`observability.md`, "catch degradation after a deploy")?
- Is any number this code reports actually measuring what its name says (`observability.md`, "know what a number counts")?

### Will the next change be easy?

- Is the same logic, query or block now in more than one place? Does an existing helper already do this (`design.md`, "say it once" and "look for what you already have")?
- Is the messy or clever part contained behind a small interface, or does it leak into callers (`design.md`, "mess is fine if it's contained")?
- Does each field and value mean one thing? Magic values like -1 or empty string meaning "special" (`design.md`, "one name, one meaning")?
- Could a wrong value even be represented? A free-form string where a fixed set of options belongs, a "remember to also call X" (`design.md`, "correct by design")?
- Which end-to-end paths (screen to API to cache to query to data) did this make more complicated, and is one of them a busy one? Could it simplify a path instead (`design.md`, "think in end-to-end paths")?
- Did the change make a function much more tangled, or drop test coverage on the code it touches? The change is the smell, more than the absolute number (`tests-and-agents.md`, section 19).
- Is there machinery for a future nobody asked for (`design.md`, "build for change, not for every future")?

### Will it be fast enough?

- Any database call, network call or file read inside a loop? Any call that looks cheap but isn't (`design.md`, "containment hides cost too"; `performance.md`, "don't do the same work twice")?
- Does it load everything to use a little? Read a whole table to find one row?
- For new queries: does an index match how they filter and sort (`performance.md`, "which index matters")?
- Is anything slow (a network call) happening while a transaction, lock or connection is held (`performance.md`, section 13)?
- Is there clever optimization with no measurement behind it (`design.md`, "simple now, fast where the profiler says")?

### Tests

- If this fixes a bug, is there a test that fails without the fix (`tests-and-agents.md`, "add a test with every bug fix")?
- Do tests describe what the user needs, or just mirror the code? (Mirroring is still better than nothing in a codebase that has none.)
- Do mocks fake the very thing that could break?
- Were any tests weakened, skipped or deleted in this change? If so, is there a stated reason (`tests-and-agents.md`, "an agent optimizing 'tests pass' will delete the test")?
- Will a failure in these tests say what it found?

### Smells that are common in agent-written code

- A large diff for a small request. Ask whether it can be split, and whether all of it was wanted.
- New helper functions that duplicate ones already in the codebase.
- Broad `try/except` added to make an error go away, rather than fixing why it happens.
- Deleted or "simplified" code whose purpose wasn't understood (`tests-and-agents.md`, "fences").
- Calls to functions, options or APIs that don't exist, or don't behave as assumed. Check anything unfamiliar.
- Defensive checks for things that can't happen, piling up into noise.
- Long functions with deep nesting where a couple of small, named functions would read better.
- Comments that narrate the obvious, or describe what the code used to do.

## When the whole codebase is the problem

Sometimes the review question is really "this vibe-coded project is a mess, where do I start?" That's a 90% codebase with 1% design behind it, so resist 1% advice like "restructure everything". Don't produce a list of a hundred problems either. Instead:

1. **Find what hurts most.** What breaks most often, what's scariest to change, what's slowest? Ask the human; they know where the pain is.
2. **Build the mold before reshaping the clay.** Add a few tests around the parts that matter most, even tests that just pin down current behavior, plus a linter and type checker that run automatically. Now changes can't silently break things (`tests-and-agents.md`, "clay, not marble").
3. **Stop it getting worse.** Agree on the pattern for new code, and check it automatically where possible.
4. **Contain the worst part.** Put a clean boundary around the scariest module, so the rest of the code stops depending on its insides (`design.md`, "mess is fine if it's contained").
5. **Then improve one thing at a time**, biggest pain for least effort first, re-ranking after each (`deciding.md`, section 1).

A rewrite from scratch is the nuclear option. Occasionally it's right; usually containment plus steady improvement gets there with far less risk.
