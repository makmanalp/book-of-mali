# Design

Use this when someone is deciding how to structure code, data or a system: a new feature, a new table, a new service, "should I add a cache", "should I split this up", or a review of a diff that changes structure.

The thread through all of it: arrange things according to how they'll be used, keep the mess walled off, and make the wrong thing hard to do by accident. Small, boring and obvious beats clever.

## Contents

1. Work backwards from the use case
2. Shape the data to how it's used, and the API to the data
3. Start from the facts, not the fashionable tool
4. Every new component has to pay rent
5. Mess is fine if it's contained
6. ...but containment hides cost too
7. Correct by design beats "we covered every edge case"
8. One name, one meaning
9. Say it once (DRY, at every level)
10. Look for what you already have
11. Build for change, not for every future
12. Simple now, fast where the profiler says
13. Every design is a tradeoff: put the cost where you rarely go
14. Recast the problem as one that's already solved
15. Scope protection to the fault
16. Think in end-to-end paths
17. Leave a trail: decisions, history, context

---

## 1. Work backwards from the use case

- **Start from what the person using it needs to do, then derive the data, then the code.** Not the other way around. Most messes start as "I had this data lying around, so I built on it".
  - When it bites: a new feature, a new page, a new script. Anything where the first move was opening an editor.
  - Check: can you write down, in a sentence or two, who uses this and the three or four things they need to do with it? Does the design make those things easy and direct?
  - Check: for something new, make the outside rigid first: the tests and the interface that capture what its users need, then the inside (see "clay, not marble" in `tests-and-agents.md`).
  - Check: if the goal is fuzzy, write down what you definitely *don't* want (see `deciding.md`). That's often easier, and it rules out more.
  - Mali's version: he asks for problem statements of the form "I'm trying to solve specific problem X, therefore I want a load testing system that works like Y so it can tell me about Z", and he's suspicious of a tool chosen before the question is clear. Picking the tool is "10% of the problem. The rest is about what you're testing and why."

## 2. Shape the data to how it's used, and the API to the data

- **The way you arrange things should follow the way you'll use them.** This is the single most important design idea in this book, and it holds from a spreadsheet up to a database cluster.
  - When it bites: designing a table, a file layout, a JSON shape, a class. Also when something is slow and nobody knows why.
  - Check: list the questions the app will ask of this data most often ("all orders for this user, newest first"). Can each be answered by going straight to the answer, or does it have to scan everything and filter?
  - Check: things that change often and things that rarely change, or small things and huge things, usually want to live apart.
  - Check: then shape the API (the functions or endpoints) around those same questions, so the code reads like the use case. An API that mirrors the storage instead of the use leaks the storage into every caller.
  - Mali's version, from his library-of-Alexandria talk: every invention in a library (tags, rooms, alphabetical shelves, an index book, a shelf of popular books by the door) exists because of how people look things up. "The way you arrange things should be a function of the way you intend to use those things." And "even if you don't control how your underlying database works, you do control how your data is structured within it."
  - Also his, more bluntly: "design your data models first, specifically for your task, and then the rest of the code is pretty much pattern-matching around that".
  - Breadcrumb: a database index is just a second copy of the data, sorted for one particular question. That's why which index you add, and the order of its columns, matters more than how many (see `performance.md`).

## 3. Start from the facts, not the fashionable tool

- **Size, growth, traffic and how much staleness or delay you can tolerate decide the design.** Fashion doesn't.
  - When it bites: "should I use a real database / a queue / a vector store / microservices / Kubernetes for this?"
  - Check: write down the actual numbers. How many rows, how fast it grows, how many requests a second, what happens if it's an hour stale. Most small apps fit in one process and one ordinary database, and some fit in a file.
  - Mali's version, from his notes on design interviews: "We probably don't need a full "database" for this in the first place given the dataset is tiny. ... So really this decision isn't about choosing the most scalable system or such." What he's looking for is people who "make reasonable choices with the information they have, for specific and good reasons."
  - Check: for a real choice of tool or design, list four or five options and compare them in a table before picking (see "list four or five options" in `deciding.md`).
  - Also his: "Recognize your requirements and consider what will fulfill it." And never take a vendor's word that their product does everything: "'Can' doesn't mean 'optimal'."

## 4. Every new component has to pay rent

- **Each moving part you add costs something forever: it fails in its own ways, needs watching, and has to be understood by the next person.** Add it when the benefit clearly beats that, not because it sounds grown-up.
  - When it bites: adding a cache, a queue, a background worker, a second database, a new dependency.
  - Check, for a cache in particular: what happens when it's empty (after a restart)? When it's wrong (stale)? When it's down? How stale is acceptable, and how will you know if it gets worse than that?
  - Mali's version: "Is the benefit we get from adding a cache worth the operational complexity we're adding to our system?" And on hand-waving about delay: "'it's okay because something something eventual consistency' 'ok cool' ... No, it's not cool. There might be some level of tolerance for delay, but how are we going to control it?"
  - Also his: when building versus adopting something, he counts the maintenance bill, prefers a well-used standard with a real community behind it, and asks "If that changes, who eats the cost?"

## 5. Mess is fine if it's contained

- **Ugly, clever or hacky code is acceptable when it sits behind a clean, small interface, so the rest of the code never has to know.** Aim for containment: a mess you can see the edges of, and replace later in one place.
  - When it bites: a gnarly integration, a workaround for a broken library, performance tricks, vibe-coded sections that work but nobody understands.
  - Check: could you rewrite the ugly part from scratch without touching anything else? If yes, it's contained. If the mess leaks into callers (they have to know its quirks), wall it off before adding more.
  - Check: when reviewing a messy codebase, the first move is usually containment, not a rewrite. Put a clean function or module boundary around the worst part, then stop the mess spreading. Clean the inside later, as you touch it. The step-by-step version for a whole messy project is the last section of `review.md`.
  - Mali's version: in his performance talk he wrapped a hyper-optimized parser in builders, strategies and interfaces and it cost about 0.1 of 2.8 seconds: "the penalty for encapsulation isn't really that high... But even if you don't, it's really really worth it." And from an early proposal, the kind of interface he wants: "you shouldn't have to care that one thing requires a grpc call and parsing yaml, and another thing requires an http call and parsing json … Just get me the darned data."
  - He's also happy to write terrible code when it's walled off and not worth more: "I hacked it to do that, the code is terrible." (See "when Mali breaks his own rules" in `watercooler.md`.)

## 6. ...but containment hides cost too

- **A clean interface also hides how expensive the thing behind it is, and no abstraction is perfectly sealed.** One innocent-looking call can be ten database queries and two network requests.
  - When it bites: slow pages nobody can explain, a loop that calls a helper, an ORM, "it's just one function call".
  - Check: for code in a loop or on a busy path, find out what each call actually does underneath. Does it hit the database, the network, the disk? Once or per item?
  - Mali's version: "all abstractions are leaky, you can't pretend the layer below you doesn't exist." He reckons about a quarter of his job has been helping people whose tidy layers of classes hid "expensive operations like DB accesses and further service calls behind long request chains", without them realizing.
  - Breadcrumb: the classic case is the "N+1 query", where fetching a list then looping to fetch each item's details runs one query per item. Logging every query during a test run usually exposes it.

## 7. Correct by design beats "we covered every edge case"

- **A simple, limited design that can't get into a bad state is easier to live with than a flexible one you've tried to make safe by thinking of every case.** It's a little more annoying to use, and that's a cheap price.
  - When it bites: config options, free-form strings, "the caller has to remember to...", any checklist of things not to forget.
  - Check: can the bad state even be written down? If a field must be one of three values, make it an enum, not a string. If two things must change together, make one function that changes both. If a step is always forgotten, bake it into the helper.
  - Check: prefer fewer supported paths. "Only these versions, upgraded one step at a time" beats "pick any version". Tests that check invariants are the other half of this (`tests-and-agents.md`, section 14).
  - Mali's version: on testing before he had it: "Our current strategy is 'try to think of all the edge cases and hope you don't miss any'. We shouldn't keep doing this." On a deliberately narrow interface: "if we limit the avenues / "API" through which things normally interact with the cluster, it's easier to be confident in guardrails and checks without having to patch every layer." And he likes a check that "will yell at you for missing a required field".
  - For a mathematician: it's the difference between an invariant that holds by construction and a proof by cases where you hope you listed them all. Programmers call it "make illegal states unrepresentable".
  - Also his, on settings that are only safe if everyone configures them right: "'People will find and set all the configuration options correctly' is what got us into this mess." Ship safe presets instead. And design for the tired human: "it's only a matter of time one of us does something truly stupid :-) Even more so when under stress and pressure".

## 8. One name, one meaning

- **Each field, flag or number should mean exactly one thing.** If two situations need different handling, they need different values, not one value with a special case.
  - When it bites: "-1 means unknown", a status column that's sometimes a status and sometimes an error code, a "done" flag that means three things.
  - Check: are there any magic values (0, -1, empty string, null) that mean something special? Would a separate field or a proper enum make the meaning explicit?
  - Check: when you record "have I already done X for this thing?", the record must include everything that makes two X's different, or the second kind silently gets skipped.
  - Mali's version: "as a general rule of thumb you want all values within a metric to occur with the same units and scale... Dual-meaning metrics with 'special' values violate this rule." And on a state that meant both "broken" and "deliberately ignored": conflating them made a real problem "feel not as serious as every other... papercut".

## 9. Say it once (DRY, at every level)

- **Every rule, fact and repeated chunk of work should live in one place.** Not just "don't copy-paste functions": the same idea applies to config, names, schemas, docs and processes.
  - Levels, from small to large:
    - A rule (a price calculation, a validation) lives in one function, not in three handlers.
    - Boilerplate that every caller repeats becomes one helper. Mali: "every single time it's anywhere from 5-30 verbose lines of code which essentially contain no useful business logic, all to basically just fetch a string."
    - When many things differ only in a name or a parameter, write the shared part once and pass in what varies. Mali, on the database-access methods everyone writes: "all that varies is the name of the table."
    - One naming scheme for the same object everywhere (in code, logs, dashboards, config), so you never translate between them.
    - Don't copy someone else's code to tweak it if you can reuse it. Copies drift: Mali's upgrade post-mortem found crashes because a copied structure missed fields added upstream. "reuse stuff from main codebase as much as possible."
    - A process you've done by hand three times becomes a script (see the maturity ladder in `deciding.md`).
  - Check: grep for the same literal, the same block shape, the same SQL. If changing one rule means editing several files, that's the smell. Mali likes designs where "you need to change things in one place and one place only".
  - Counterweight: two things that look alike but change for different reasons are not duplication. Merging them couples things that should move separately. Wait until the third copy before abstracting, and don't build a framework for two cases.
  - Agent note: coding agents duplicate eagerly (they write a fresh helper rather than find the existing one). In review, look for near-copies of functions that already exist.

## 10. Look for what you already have

- **Before writing something new, look for the near-identical thing already in the codebase, the standard library, or a well-used package.**
  - Check: is there an existing function, table, job or data feed that gets you halfway? Mali, often: "perhaps there's some code to leverage there to get you to 50% done already", or "we already collect the data and have a weekly job, we'd just add some code".
  - Check: prefer the boring de facto standard with lots of users over the clever niche thing.
  - His rules of thumb for whether a library is mature enough to depend on: a few years old, several regular contributors, triaged issues, CI, releases, docs and real users. A launch post from a few weeks ago is a red flag. "Yes, the cutoffs are arbitrary (and flexible!), but this hasn't failed me yet." And before building your own: "What about joining in and improving what exists?"

## 11. Build for change, not for every future

- **Requirements will move, so keep things easy to change. That's different from building for every imagined requirement now.**
  - When it bites: "we might need multi-tenancy / plugins / other databases later".
  - Check: does the design make the likely next change easy (a new field, a new page, a second kind of thing)? Is anything built for a future nobody has asked for? Cut that (YAGNI: you aren't gonna need it). When the change does come to something that's running, see `changing-live.md`.
  - Also his: "architect and add abstraction layers to solve problems you have /today/... often the 'bad' solution will work for far longer than we expect, and the day that we're anticipating where we'll be having problem X might never even come."
  - Mali's version, from a talk he gave to non-programmers years ago: "whenever we start building a website we don't really know what we want... you'll build something and then you'll realize well oh no actually we have to change this... suddenly it's like growing... that's really what causes the mess." His job, as he put it: "I'm building for change... to make sure that we're not screwing ourselves over", so nobody has to rewrite everything a month or a year later.
  - Also his: spaghetti code isn't about the language, "it's that the person who was writing it didn't consider... other people". And rewriting from scratch: "it's kind of like the nuclear option, but sometimes you have to". Usually you don't: contain, then improve piece by piece.
  - Check: when something outgrows its original home (data that no longer fits a spreadsheet or a file), that's the moment to stop and rethink, not to bolt on more.

## 12. Simple now, fast where the profiler says

- **Write the clear version first. Optimize only where measurement shows the time goes, and keep the optimization contained so it can be undone.**
  - Check: is there clever code here with no measurement behind it? Is there an obvious structural waste (doing the same work repeatedly, loading everything to use one row) that's worth fixing now because it's cheap?
  - Mali's version: "Start with the simplest useful solution that works, but don't be afraid to discard and switch fast." "I'm gonna keep it simple for now unless we find it's slow." And "Don't get too smart."
  - Also his: "You don't have to 'study' clean code. You just have to overcome the tendency to write code in an overly smartypants way." And: "Deleting code is my favorite kind of programming."
  - The distinction that matters: premature *micro*-optimization is bad. A clean design that does the right amount of work is just a good design, and it makes later optimization easy. See `performance.md`.

## 13. Every design is a tradeoff: put the cost where you rarely go

- **Nothing is free. Say out loud which side you gave up, and arrange for the expensive side to land on the thing you do least often.**
  - Check: what got worse with this change? (An index speeds reads and slows writes. A cache speeds reads and adds staleness. Batching speeds throughput and adds delay.) Is the worse side on a rare path?
  - Mali's version: "it's always a tradeoff and the trick is to align the worse end of the tradeoff to something you don't need to do often." From his database talk: reads, updates, memory, pick two ("No free lunch!"). And "While improving one thing, we ruined another!"

## 14. Recast the problem as one that's already solved

- **Many new-looking problems are an old problem in disguise: a graph, a queue, a sort, a search, a scheduling problem.** Spot that, and decades of existing tools and theory apply.
  - Check: what is this, structurally? "Which things are used together" is a graph. "Requests piling up" is a queue. "Did this change make it worse?" is a before/after comparison with a control.
  - Mali's version: splitting a database by which tables get queried together: "if we get the data in the right structure, then any network analysis library will do the rest of the work for us." Overloaded request queues: borrowed the networking idea of bufferbloat, where "small, nimble requests get stuck behind a big queue of massive, slow ones."
  - For a mathematician this is familiar: reduce to a known problem. Encourage it.
  - This is why wide, odd reading pays off: the more fields you've dabbled in, the more solved problems you can recognize (`watercooler.md`, section 9c).

## 15. Scope protection to the fault

- **A safety mechanism (a timeout, a retry, a circuit breaker, a kill switch) must be scoped to the thing that failed, or it turns a small failure into a big one.**
  - Check: if one part of the thing fails, does the protection shut down only that part, or everything? Does one bad customer, file or request take down the rest?
  - Check: keep unrelated things in separate boxes (separate tables, processes, queues), so a problem in one can't spill into the other.
  - Mali's version: a breaker that tripped for a whole database split many ways when just one piece failed: "one shard down means all shards are down... This greatly amplifies what should have been a minor outage." The fix was giving the breaker enough information to tell the pieces apart.
  - Breadcrumb: "blast radius" is the word for how much breaks when one thing breaks. Small apps mostly need just the habit: ask it once per design.

## 16. Think in end-to-end paths

- **Picture every path a request can take through the system: from the screen, to the API handler, through the cache, to the query, to the data and back.** Some paths are fat (the busiest ones, hopefully the intended happy path), some are rare. Thinking in whole paths makes you see complexity across modules, not just inside one function.
  - When it bites: adding a feature, a cache, a special case or a new layer. Reviewing a change that touches several files.
  - Check: which paths did this change make longer or more complicated? Which did it simplify, or could it simplify by cutting something?
  - Check: is the fattest path also the simplest and fastest one? If the busy path winds through five layers and a special case, that's where to spend effort.
  - Check: a change that looks small in each file can add a hop, a lookup or a branch to a busy path. Follow one real request end to end before and after.
  - Breadcrumb: distributed tracing tools draw exactly these paths for a running system, with timings per hop. For a small app, logging a request ID at each step gets you a homemade version (`observability.md`, section 8). And the fat paths are where performance work pays off (`performance.md`, sections 1 and 2).

## 17. Leave a trail: decisions, history, context

- **Write down the design decisions and the high-level model ("this is how I think it should be laid out"), and recheck them when things change.** It gives continuity over years, and far fewer "why on earth did I (or they) do that?" moments.
  - Check: before changing something odd, `git blame` the lines and follow them to the pull request or commit. Its description and date carry the context and the design decisions behind it. Mali is a big fan of this.
  - Check: before starting work or filing a ticket, search past pull requests and issues, open and closed, for the same thing. You'll find history that changes the plan, or someone already working on it.
  - Check: is there a short note (a `DESIGN.md`, a decisions section in the README, or the pull request description) recording the model and the reasons? With agent-built code this matters more, because the agent won't remember next session. `CLAUDE.md` is a fine home for the essentials.
  - His own habits: a context file in the directory he's working in ("you were adding X to function Y and then debugging Z"), and a technical journal of what he worked on, figured out and got stuck on, because "the information that goes in here is hard-won details, and those are also the kind that are very easy to forget." Both work for agents too, which forget between sessions faster than people do.
  - Related: don't remove a fence before you know why it's there (`tests-and-agents.md`, section 8), and keep an idea pile to mine later (`watercooler.md`, section 9b).
