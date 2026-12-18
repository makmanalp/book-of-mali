# Lessons from making the book of Mali

Practical notes, roughly in the order you'll need them.

## Research

- **Use cheap models for collection.** Haiku or Sonnet subagents, one per source or per chunk. Ask each for verbatim quotes, links and dates, written to its own file, so later passes and the aggregator can read them. Spot-check a sample of quotes against the source with a script before trusting a pass.
- **Big corpora need chunking.** Dump the person's issues and comments to JSON, then rebuild them into chunks of about 250KB, with an `===== #N title` header and link on every item. Without the headers the quotes can't be cited.
- **Aim later passes at gaps.** After the first pass, compare the material against the seed ideas. Thin topics get their own targeted search, with keyword lists per theme.
- **Follow the best threads one hop.** The first pass finds them; a second pass reads them in full.
- **Verify quotes mechanically.** Normalize quote characters and whitespace, split on `...` and `[...]`, and check each fragment is in the raw files. Most "misses" are the agent's own phrasing in quotation marks. The real misquotes are where wording got tidied: restore the original.
- **Watch for AI-era writing.** Promo docs and summaries may contain lines that sound like the person but aren't. One "quote" in the book of Mali existed only in a summary; the talk transcript said something plainer.

## Privacy

- Public channels by default. The person named each private channel they were fine with, and those were searched only for their own messages, never DMs.
- Tag every private-channel quote in the draft so the person can clear them in one sweep.
- Replace real figures (counts, sizes, durations from real systems) with made-up ones, in brackets where they sit inside quotes.

## The interview

Things the person corrected, which a fresh attempt should ask about up front:

- **How general each principle is.** Principles must be general software wisdom that applies to any project, with the specific incident as a one-line illustration. "A filter written for the common case dropped the one case it should have kept" was too specific; "understand what a metric actually means before you rely on it" was right.
- **Named concepts.** Folksy wording carries the point; the formal name (Goodhart, McNamara, Chesterton) goes in passing, unless explaining the concept is the point.
- **Stance.** Mali is a pragmatist, not a rule zealot: containment, harm reduction, one thing at a time, fix behavior going forward first. The word "judgment" read as judgy; "nuance and context" was better.
- **How they teach.** His motto, Lehr und Kunst (theory and craft): start from a practical problem, learn just enough to be dangerous, then the theory, then apply it again.
- **Voice.** Don't write *as* the person. Their signature words ("druthers", "bonkers", "quibble") each appeared exactly once in about a megabyte of their writing.
- **Don't over-flatter.** Drop lines that paint the person as a saint. "Being kind by default is cheap" beats "he selflessly gives away credit".
- **Their workflow evolves.** A 2025 quote ("pair programming, not vibe coding") no longer matched how he worked by 2026. Keep the old quote as the earlier stage and describe the current practice.

## Writing

- Bullets that each make sense alone, with detail in sub-bullets; prose only where every sentence earns its place.
- No em-dashes, no marketing phrasing, if those are the person's rules. Check by script.
- Give every principle a "check" an agent can actually run against code or a system.

## Evaluating

- **Scratch project:** install the skill into a scratch git repo with no remote, plus a fixture of messy code. Keep a copy of the fixture outside the repo: `git checkout -- .` to undo an agent's edits also wipes the fixture.
- **Routing results** for the book of Mali: the first round missed "make this endpoint faster" and "Postgres or SQLite?", because the description only said "mysteriously slow" and didn't name databases. Naming both fixed it (8 of 8). A `CLAUDE.md` snippet made no difference when the description already covered the case.
- **Full runs** each opened the matching reference file, and the answers followed the book's review format and habits.
- **If an AI judge scores the answers,** phrase criteria as plain checks. "Uses playful flourishes such as..." was read as a penalty.
- **Don't pipe a long eval run through `| tail`:** progress goes to stderr and gets held until it exits. Write to a log file instead.

## Packaging

- On macOS, a `.gitignore` line like `REVIEW.md` also ignores `references/review.md`, because the filesystem is case-insensitive. Anchor root-only patterns (`/REVIEW.md`).
- Keep images and other repo-only files outside the skill folder so copies of the skill don't carry them.
