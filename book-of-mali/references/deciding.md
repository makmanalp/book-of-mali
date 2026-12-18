# Deciding what to do

Use this when there are too many problems and it's unclear which to tackle, when someone is stuck choosing between options, when a plan is forming ("first I'll rewrite X, then..."), or when an agent is about to go off and do a big thing.

The thread: find the biggest problem you can fix for the least effort, fix it, and repeat. Prefer small, reversible steps that teach you something. And if you can't decide, either you're missing information or it doesn't matter.

## Contents

1. Biggest problem, smallest effort, repeat
2. Can't decide? Missing information, or it doesn't matter
2b. For a real choice, list four or five options, then lay them on a spectrum
3. When you don't know what you want, say what you definitely don't want
4. Size the effort to the impact
5. Doing nothing is a valid answer
6. Turn doubts into pass/fail checks, and timebox them
7. Get the smallest whole thing working, then ship something
8. Do it by hand before you automate it
9. Climb the maturity ladder one rung at a time
10. Decide late, once the cheap version has taught you something
11. Say what's out of scope
12. Write down what your favorite option costs
13. Ask what problem the request is for
14. Prevention never gets a convenient week
15. Define "done" as something you can measure
16. Rules of thumb come with preconditions

---

## 1. Biggest problem, smallest effort, repeat

- **Rank the problems by how much they hurt against how much it takes to fix them. Fix the best ratio. Then look again, because the list has changed.** Don't pick at random, and don't start with the hardest, most interesting one.
  - When it bites: a messy codebase with a hundred things wrong, a backlog, a review with twenty findings.
  - Check: list the problems. For each, a rough guess at pain (how often, how bad, how many people) and effort (an hour, a day, a week). Do the top one or two.
  - Check: after fixing, re-rank. Fixing one problem often shrinks or reveals others.
  - Mali's version: "Think about the work to impact ratio". On a list of fixes: "I'd start from the end of this list... and work my way backwards - it's roughly in order of low hanging fruit -> diminishing returns". And the way his team got out of constant firefighting: "We picked the most obvious, repetitive toil, tackle it, repeat over and over".
  - For a mathematician: it's the greedy algorithm on benefit over cost, like the fractional knapsack. Not optimal in general, but very good when you can re-rank after each pick.
  - Review note: this is why a review from this book names the one to three things that matter most. A list of twenty equal-looking findings gives no sense of priority. The review procedure is in `review.md`.

## 2. Can't decide? Missing information, or it doesn't matter

- **Stuck between options? Either you're missing information (find out what, and get it), or it doesn't matter (pick one and try it).**
  - Check: what would make this obvious? Can you find that out cheaply: a quick test, a measurement, a question?
  - Check: can this decision be backed out? If you can undo it instantly, don't deliberate, just try it. If undoing it is costly, or makes things harder when it goes wrong, that's when to think harder. When the future is vague, Mali's default pick is "something I understand well, is flexible, well supported and easy to migrate out of".
  - Mali's version: after two days "stuck in decision hell", he wrote the options out with pros and cons for comment, and that broke the logjam. When an argument about a threshold went in circles: "Or we could just bump it to a higher threshold and see what it does." On low-stakes calls: "Not the hill I'd die on but I kinda prefer 2 maybe?"
  - Check: a design that self-corrects (adjusts a setting based on what it sees) makes the exact starting value matter much less.

## 2b. For a real choice, list four or five options, then lay them on a spectrum

- **When choosing between designs, tools, libraries or approaches, come up with at least four or five options before judging any.** That's more than usually needed, on purpose: it forces your thinking wider than the two options you walked in with, even if some are obviously silly.
  - How:
    1. Brainstorm, then search: the web, docs, papers and how others solved it. Include the silly option and the "do nothing" option.
    2. Make a table: options down the side, factors across the top (cost, effort, risk, reversibility, how well it fits, what it teaches you), with pros and cons in the cells.
    3. Decide which factors you care about more, less, or not at all for this situation. The weighting is the actual decision.
    4. Often better: see the options as points on a spectrum, not a menu. Typical stops are the silly option, the cheap option, the cost/benefit sweet spot, and "throw money at it to make it go away right now". Then the question becomes where on the line you want to be today, and that can change later.
    5. Write it up the way Mali would: "Try a design, say why you did each thing this way, say what you like and don't like about it, say what you're uncertain about, what a few alternatives would look like, what you don't like about those, and what you'd change if you had a bit more information."
  - Check: did the agent (or human) propose just one approach, or two where one is a straw man? Ask for the wider set before committing.
  - Mali's version: his write-up on detecting whether an upgrade made things worse compared several methods in a table (simple distance, dynamic time warping, distribution tests, causal impact), each with what it catches and misses. His conference talk walked a whole spectrum for one problem, from doing everything by hand for every team ("white glove"), through "not our problem" and "go read the manual", to tooling and guardrails, with what worked and what didn't for each. And from his database talk: data structures aren't fixed things to memorize but "a continuous surface of adjustable tradeoffs".
  - For a mathematician: the table is a crude multi-criteria decision; the spectrum is noticing the options lie on a Pareto frontier, so the choice is a point on the curve given your weights.

## 3. When you don't know what you want, say what you definitely don't want

- **If the goal is fuzzy, list what must never happen instead. Everything else is allowed.** It's often much easier to agree on, and it rules out more than a vague goal does.
  - When it bites: vague requirements, "make it good", a test whose correct output is hard to specify, a prompt to an agent.
  - Check: what outcomes would be unacceptable? Lost data, a wrong total, a page taking 10 seconds, a user seeing someone else's data. Write those down as the hard constraints.
  - Mali's version, designing a test for data replicated between machines: rather than spelling out exactly what's correct, "maybe we define it based on what we don't want: 'replica should not be behind master but anything else is fine'". (See `tests-and-agents.md`: this is how good checks are written.)
  - For a mathematician: defining a set by its complement. Often the complement is the small, easy-to-state one.

## 4. Size the effort to the impact

- **A small, rare problem doesn't deserve a big investigation.** Match the effort to how much it actually hurts.
  - Check: how often does this happen, to how many people, and how bad is it? Has it happened more than once?
  - Check: one report is not a pattern. Waiting for a second occurrence is often the right call, if the first wasn't serious.
  - Mali's version: "this is <1% increase in server errors for <1 minute that hasn't repeated in the last week so I'm not sure this justifies a deeper multiple hour investigation unless it keeps repeating - not to say that it isn't important". On chasing rare slow cases: "Not every slow query is important - fixing long tail issues is generally a waste of time". And: "We're going to wait till the next run to see if we get more complaints / cases, so far we've had only this one case".

## 5. Doing nothing is a valid answer

- **Sometimes the right move is to leave it alone.** So is "good enough, we're done".
  - Check: is the problem still happening? Is it getting worse? If not, and nothing is hurt, it may need no action at all.
  - Check: is the remaining improvement worth the remaining effort? If not, stop and say so.
  - Mali's version, in a warning he wrote for teams whose data was growing: "If this was a temporary growth and queries are no longer increasing, and there aren't any ongoing problems, you can choose to do nothing!" And on data that grows slowly in proportion to something fixed: "'Don't even worry about it'". And closing out a long investigation: "we've decided we've done enough here at this point."

## 6. Turn doubts into pass/fail checks, and timebox them

- **When a plan rests on something you're not sure will work, turn each worry into a small experiment with a clear yes or no, and give it a fixed amount of time.**
  - Check: what are the risky assumptions in this plan? For each: what's the quickest test that would prove or disprove it?
  - Check: set a time limit (an hour, half a day) before starting. If it runs over, stop and rethink rather than grind. Debugging hypotheses get the same treatment (`debugging.md`, section 6).
  - Check: if you can't break a task into steps, it isn't defined yet. Mali: "If you're having a hard time breaking the task down, it's probably because the task isn't well defined enough, so go back to stakeholders." Research-y tasks "get a fixed timebox after which you have to re-decide".
  - Mali's version, from a plan for a risky database change: "Research: [timebox 2-3 hrs] test [the dump-and-reload] speed on a busy replica, prove it's viable or not" and "Let's try and see before committing to a result." On a prototype: "Cons: What does this help us learn??" A prototype that teaches nothing isn't worth building.

## 7. Get the smallest whole thing working, then ship something

- **Make the thinnest possible version that works all the way through, end to end, before polishing any one part.** Then ship something that actually helps, even if it's not everything.
  - Check: is there a working path from input to output yet, however crude? If not, that's the next step, not perfecting one piece.
  - Check: does each increment leave things better than before on its own? Then it can ship.
  - Mali's version: "Basically just the smallest possible working subset of all the MVP features, working all in one go". "Ship /something/ this quarter that actually improves the situation". "even if we skip 2 or 3 it's a meaningful improvement over what we have now." And on a fix: "if this fixed 50% of our... problems I'd be a happy camper".
  - Also his: a simple first piece is valuable because it lets you "nail down more painful / unknown / expensive things" early, like how it integrates and how people react.

## 8. Do it by hand before you automate it

- **Before building the system that does a thing automatically, do it manually a few times and see what happens.** You'll learn what actually matters, and sometimes that you don't need the system.
  - Check: has anyone done this by hand yet? Did it work? What did the people on the other end do with it? When you do automate, keep a human in the loop for the scary cases (`changing-live.md`, section 13).
  - Mali's version: before building early warnings for teams, "Manually send a few teams some messages, seeing how they are able to respond and iterate based on that." Before building a code checker: "perhaps there's a hacky way … manually comment on those threads saying 'Hey, did you consider what index this query will use?'" His sequence: "Runbooks -> Runbook generation / templating -> Automation".

## 9. Climb the maturity ladder one rung at a time

- **A process (a deploy, a backup, a data refresh) grows up in stages, and skipping stages automates something you don't understand yet.** Mali's version of the ladder:
  - **Ad hoc:** done from memory, differently each time.
  - **Repeatable:** written down well enough that someone else could try the same steps.
  - **Defined:** well understood and done for real many times, still by hand.
  - **Automated:** the steps are scripted, but a person still has to notice problems and step in.
  - **Hands off:** nobody gets paged, and it "works without any user intervention or checking-everything-is-fine."
  - Check: which rung is this process on? The next rung up is usually the right goal, not the top.
  - Check: be honest about the last rung. A script that someone still has to babysit is "automated", not "hands off".
  - For a vibe coder: most things only need to reach "repeatable" (a README with the exact commands) or "automated" (one script). That's already a big step up from ad hoc.

## 10. Decide late, once the cheap version has taught you something

- **Put off the expensive, hard-to-reverse design decision until a cheap version has shown you how big the problem really is.** And don't build guards against things that can't or won't happen.
  - Check: is this a big architecture decision made before anything has run? Could a small version run first and inform it?
  - Check: is this protecting against a failure that has never happened and wouldn't matter much if it did?
  - Mali's version, on whether to build a big shared library: start with a small wrapper "for our current use case which we can start building up as we go, look at how big and complex that might get, learn from that, then revisit this at a more appropriate time." On a proposed safety check: "In my 2 years I've seen [this] exactly once... I honestly think adding a check would be over-zealous in this case".

## 11. Say what's out of scope

- **Write down what you're not doing and why.** It keeps the work small and tells others you thought about it.
  - Check: does the plan say what's deliberately excluded? Are there edge cases you can show won't matter, so you can safely ignore them?
  - Mali's version: "we want to gain a foothold on the problem space before we attempt something more complex and harder to roll out." On a known gap in measuring something: "that's acceptable given that most people use [the main tool]... and not sure it'll bias the results in any meaningful way." And, wary of drifting: "I'm hesitant to roll my sleeves and get into that partially because of scope creep from what I'm actually trying to do".

## 12. Write down what your favorite option costs

- **Put the downsides of the option you prefer right next to it.** If you can't name any, you haven't looked hard enough.
  - Check: for the chosen approach, what does it give up? What are the risks, and is there a mitigation for each? If not, say "none" out loud.
  - Mali's version: "So the tradeoff in my mind is: do we have a more operationally complex setup where we handle the edge cases, or do we avoid all that and eat the dollar cost". In a risk list: "Mitigations: none." On his own proposal: "A drawback is … it doesn't have quotas?" And "(this is overly pessimistic and mostly probably solvable given time and resources but I'm trying to provide full disclosure)".
  - Also his: even if you don't build it, writing down "here's how we'd do this, here's the tradeoffs" pays off later.

## 13. Ask what problem the request is for

- **When someone asks for a specific solution, find out what problem they think it solves.** Often there's a simpler fix for the real problem.
  - Check: what's the underlying goal behind "add a cache", "rewrite it in Rust", "add microservices"? Is there evidence the proposed fix addresses it?
  - Mali's version: when a team asked for a heavy re-architecture, he "told them not this quarter and asked them why they think [they] need it". And before asking others to change anything: "before we make you do more work we added some debug logging and let's follow up on that".
  - Breadcrumb: this is the "XY problem": asking about your attempted solution Y instead of your actual problem X. Agents fall into it constantly. When the human asks for Y, it's worth one question about X.

## 14. Prevention never gets a convenient week

- **Tests, cleanup and guardrails always lose to the urgent thing, so they only happen if you schedule them on purpose.** A crisis is a good moment to get them done.
  - Check: is the plan "fix it now, add tests later"? Later rarely comes. Add the test with the fix (see `tests-and-agents.md`).
  - Mali's version, objecting to deferring testing: "IMHO that's not a great plan - it's a bit like 'let's fix the code and we can do tests later'... every quarter there is always /something/ seemingly more important than testing, and there will always be." And "Never waste a good crisis": right after something breaks is when everyone agrees the prevention is worth it.

## 15. Define "done" as something you can measure

- **Say what "done" means as an observable outcome, and pick a success measure that goes down when you're winning, not one you can pump up by being busy.**
  - Check: how will you know this worked? A number that changes, a symptom that's gone, a task that now takes five minutes instead of an hour?
  - Check: is the measure the outcome you want, or activity standing in for it (tickets filed, lines written, alerts sent)? More on choosing metrics people actually feel in `observability.md`, section 16.
  - Mali's version: success criteria for a diagnosis tool were "It takes 5 minutes or less to complete an initial investigation" and the right cause shows up among its suggestions "at least 50% of the time". For a warning system: "We should see the number of [warnings] we send reduce over the medium / long term as people fix the mentioned issues". And: "in the end what we want is not the ticket but the actual action the user took."

## 16. Rules of thumb come with preconditions

- **Every rule, including those in this book, was made for a situation. Before applying it, check whether it's wrong in principle for you, or only wrong at a scale or with tools you don't have.**
  - Check: where did this rule come from? Does that context match this one? Mali's broader take on weighing advice by its source is in `watercooler.md`, section 4.
  - Mali's version, generally: "think about /why/. Don't use things because they're 'good practice', look at what problem they solve, see if they solve your problem, adopt or adapt accordingly". Rules outlive their premises: musket lines made sense "until someone got better weapons and suddenly the 'rules' of the battlefield... made no sense to follow anymore because the original principles that dictated those rules to be good were not valid anymore."
  - Mali's version, on why his team avoided database foreign keys even though they're generally good: "In theory, FKs are a good idea to enforce cross-table consistency for most normal mysql users. In practice, for us, there's a confluence of problems... mostly not theoretical but practical reasons caused by a combination of the scale at which we run things and the limitations of the software we use."
  - Worth noticing: for a small app, foreign keys are probably exactly right. The same person would give the opposite advice there, because the situation is different. See "where this advice comes from" in `SKILL.md`.
