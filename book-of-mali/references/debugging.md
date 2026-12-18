# Debugging and investigation

Use this when something is broken, flaky, slow for unknown reasons, or behaving "weirdly", and when someone (or an agent) is about to start changing code to see if the problem goes away.

The thread: debugging is mostly confirming hunches and ruling things out. Write the hunches down, make each step eliminate something, and trust measurements over theories. Capture evidence before you destroy it.

## The workflow

Walk through this in order, skipping steps that obviously don't apply. Tell the human which step you're on and why; that's how they learn to do it themselves.

1. **Is it hurting people right now?** If yes, stop the pain first (roll back, restart, add capacity, turn the feature off), and investigate after. But first ask: is there evidence I'm about to destroy? (A restart wipes the state you need to see.) Grab it if you can. For the emergency itself, see "in an emergency, ship the smallest fix" in `changing-live.md` and how Mali behaves in an incident in `watercooler.md`.
2. **Say exactly what the symptom is.** What happens, since when, how often, for whom, and what "normal" looks like. A label like "it's flaky" or "network blip" is not a description (section 1).
3. **What changed?** Line the symptom's start time up against deploys, config changes, data changes and traffic (section 2). A few numbers checked after every deploy make this step easy (`observability.md`, "catch degradation right after a deploy").
4. **Find the scope.** Is it every request or some? Which users, inputs, machines, times? Slice the data until one grouping explains it (section 4). This only works if your metrics and logs can be broken down that way (`observability.md`, sections 7 and 8).
5. **Write down hypotheses.** For each: how likely, how to test it, how much the test costs. Start with cheap tests, then the most likely causes (section 6).
6. **Narrow down.** Make each step rule something out. Split the problem in half. Change one thing at a time. Run your own experiment rather than waiting for the problem to happen again (sections 5 and 7).
7. **If it won't reproduce, make it reproduce.** Build a probe that keeps poking, or add instrumentation so the next occurrence answers the question (section 8).
8. **Fix, then prove the fix.** Show the symptom is gone using the same measurement that showed it. Add a regression test (see `tests-and-agents.md`). Write down what you learned. If the bug turns out to be "it's slow", switch to `performance.md`.

Agent note: the most common agent failure in debugging is skipping to step 8: changing code until the error message goes away. That often hides the bug rather than fixing it. Push back on that, gently, with this list.

## Contents

1. A label is not an explanation
2. "I see something bad, what changed?"
3. Correlation gives suspects, not culprits
4. Slice the data until one grouping explains it
5. Narrow by elimination
6. Keep a written log of hypotheses
7. Run your own experiments, with a control
8. For a bug that won't reproduce, build a probe
9. Shorten the loop and make resets cheap
10. Capture evidence at the time
11. Silence is not good news
12. Believe the measurement over the theory
13. Read other people's evidence critically too
14. Check the setting you assumed
15. Check each hop in the chain
16. Stop the pain first, explain later
17. Reading code you don't know

---

## 1. A label is not an explanation

- **"Network blip", "race condition", "it's flaky", "the cache" are names for "we don't know yet".** Treat them as open questions, not answers.
  - Check: when someone (or an agent) names a cause, ask what evidence points to it, and what would be different if it were something else.
  - Check: a safety mechanism tripping (a timeout, a circuit breaker, a retry limit) is the symptom, not the cause. Scroll back to the first error.
  - Mali's version: "Circuit breakers are never /the/ problem - they trip because of /a/ problem. 'We're getting circuit breakers' is not a helpful description. What you want is to scroll earlier and find the original error." And on a vague diagnosis his team had slipped into: "we've been vaguely attributing the root cause... to 'query plan change' or 'statistics' based on a couple examples". What hid behind the label was "a tangle of not-exactly-the-same issues that we can't distinguish well because we lack proper visibility."

## 2. "I see something bad, what changed?"

- **Most problems start right after something changed.** Line up the symptom's start against everything that moved.
  - Check: when did it start, to the minute if possible? What deployed, what config changed, what data arrived, what traffic shifted around then?
  - Check: if the same symptom started at different times in different places (staging vs production), what happened at different times in those places?
  - Mali's version: "If another chart has the same distinctive spike, what are the chances that was coincidence? Very low. TLDR: find distinctive squiggly lines and match across charts!"
  - Also his: he once dreamed of a single timeline view of every config change, deploy, failover and alert, all interleaved. For a small app, `git log`, deploy history and the app's own logs on one timeline get you most of the way.

## 3. Correlation gives suspects, not culprits

- **Two things happening together doesn't tell you which caused which, or whether a third thing caused both.**
  - Check: could the cause run the other way? Could something else drive both? Is the sample clean, or did something unusual happen during it?
  - Check: does the pattern hold across many occurrences, or did you look at one?
  - Mali's version, during an investigation: "Another option is that the causation is backwards: perhaps these... dives are making these queries a lot more dependent on [disk] and so more vulnerable to any type of slowdown, I don't know yet." And choosing his sample: "I'm zooming on the second for now since the first had a [failover] during that time and I don't want that to affect our data."
  - Also his: do the analysis "not just for 1 small time period manually" but for every relevant period. "This also helps eliminate spurious correlations."
  - For a mathematician: confounders and reverse causation, applied with the same rigor you'd want in a paper.

## 4. Slice the data until one grouping explains it

- **Break the problem down by different dimensions (user, input, endpoint, machine, time, version) until one grouping lines up with the anomaly.** The dimension that explains it points at the cause.
  - Check: does it happen for all users or some? All endpoints or one? All machines or one? Since a version? Only for big inputs?
  - Mali's version, his favorite story: John Snow during the 1854 London cholera outbreak. Deaths by street were "Interesting, but not an innovation. He wanted to figure out /WHY/". By nearest water pump, they clustered around one. By water source, the pumps drawing from downstream of the sewage were the sick ones. "Find dimensions that best fit the anomaly."
  - His worked example: errors on two app instances. Are they the same app (bad code)? The same database (server problem)? Or different apps that share one big customer (a bad input)? Relabel the same chart each way and see which story fits.
  - Breadcrumb: a slice can also reverse the story (Simpson's paradox). Check the aggregate and the slices.

## 5. Narrow by elimination

- **Make every step rule something out.** Halve the search space, attack from both ends, and know what each test would eliminate before you run it.
  - Check: is this test chosen to split the possibilities, or just to "see what happens"? What will you know after it that you don't know now?
  - Check: for "it worked before", bisect. Find a good version and a bad version, test the middle, repeat. (`git bisect` automates this.)
  - Mali's version: "Chop the problem in half." "Don't randomly try 5 things, deliberately try 5 things. that way you know what you're narrowing down". "Differential diagnosis: For each step: what options am I eliminating by looking at this?" And "Don't push a problem in 1 single direction, narrow down on various ends. E.g. on a network related thing try some stuff on the server, then on the client, then back on the server again."
  - Mali's version, from a 2021 write-up on narrowing down a problem when you don't know where it is. First, the picture: "many of our systems are like embarking on travel from one city in one country to a different city in another. And somewhere in the middle we get waylaid by gremlins or dragons." Then the method:
    - "When attacking your problem, start on one end, start on the other end, narrow down on either side."
    - "Focus on easier / faster evidence-gathering first"
    - "Reevaluate on each step"
    - "Remain diligent: Trying 5 things and none of them being the answer is NORMAL and GOOD: you've eliminated a lot of things. It often feels like you're not about to figure it out when you find the clue that helps you figure it out"
    - "I don't know how to check that or narrow down: go read / ask help"
  - Agent note: when the human is discouraged after several dead ends, tell them the "NORMAL and GOOD" part. Each ruled-out cause is progress, and it often feels hopeless right before the clue turns up.
  - Mali's version of the first split for a slow request: is it slow on the server, or slow on the client waiting? If the server looks fine, it's the client side; then which part of the client? Each answer prunes the tree.

## 6. Keep a written log of hypotheses

- **Write down every theory, what would confirm or kill it, and what you found.** You'll forget, especially several layers deep.
  - Check: is there a running notes file (or issue, or comment thread) with hypotheses and results? Start one.
  - Check: rank theories by likelihood against the cost of testing them. Do cheap checks first, then chase the likely ones. Same idea as ranking problems in `deciding.md`, section 1; timebox the expensive ones (`deciding.md`, section 6).
  - Mali's version: "Debugging is mostly confirmation of hunches and process of elimination. Write down most of your theories and update / amend as you work through them one by one. This helps a lot when you're n layers deep into a problem and forgot where you started." His recipe for a hard one: "What's a hypothesis, What's the likelihood, How can we test this? (Existing data vs collecting more), Cost: time, effort, viability. Start with lowest effort, then move to highest likelihood". And from his on-call guide: "If I don't write it down, I forget things in the heat of the moment."
  - Check: when reporting status, separate what you know, what you suspect and what you can't see. Mali: "We can't reliably reproduce this... but we have evidence that it sometimes does... and we managed to trigger it once."
  - Agent note: agents lose track across long sessions too. Keeping a hypotheses file in the repo helps the agent as much as the human.

## 7. Run your own experiments, with a control

- **Don't wait for the problem to happen again. Cause the suspected factor to change yourself, with everything else held still, and compare against an unchanged copy.**
  - Check: can you reproduce it on purpose? Change one variable, keep a control, and watch.
  - Check: remove anything that muddies the experiment. Hidden retries, caches and background jobs all distort results.
  - Mali's version: "You can actively run your own experiments Instead of relying on 'natural' experiments in the data. Manually cause an ambiguous factor to change." His questions: what happens if you run it again? With an index? With one instance? With a different batch size? Did it happen an hour ago, a week ago? And while setting up a load test he caught that "There's a 3 times retry on failure... which I need to disable I think because it's screwing with our expected qps".
  - Also his: when unsure how a system behaves, "It's easier to run the test and see what it does" than to argue about it.

## 8. For a bug that won't reproduce, build a probe

- **If a bug is rare, make it common: build something that keeps poking the suspected path until it fails, and instrument that path so the failure, when it comes, tells you why.**
  - Check: can you write a loop or test that exercises the suspect code thousands of times, with varied inputs?
  - Check: add logging or a counter exactly where you suspect the problem: "when X happens, log the inputs and a stack trace." Then wait for the probe, not for a user.
  - Check: if the evidence dies with the crash (memory state, the request that triggered it), build a flight recorder: something that captures that state automatically when the warning signs appear.
  - Mali's version: for a rare hang, he built a test that changes its input "continually... to catch this bug when it happens". "Add instrumentation into your code! when condition X happens: log data and dump a stack trace, increment a counter". And when the evidence kept vanishing: "maybe we do need to build a flight recorder thing that takes a heap dump when we see memory high."
  - Also his, on a rare restart: "It's almost easier to say if it reboots at all, count it as a bug and fix it." Rare isn't the same as acceptable.

## 9. Shorten the loop and make resets cheap

- **The time from "change something" to "see the result" sets the pace of debugging. Shrink it. And make it trivial to start fresh, so wild experiments are safe.**
  - Check: how long does one try take? If it's minutes, find a way to make it seconds: a smaller reproduction, a local run, a test that targets just this.
  - Check: can you reset to a clean state in one command? Then you can afford to break things.
  - Mali's version: "Set up your testing / debugging environment well so it's easy to 'start from scratch' and re-reproduce something... you'll be less afraid of trying more drastic things like switching code versions back and forth". On a ten-minute build-and-deploy cycle: it "kills my momentum and gets me distracted (which, if you know me, means I'll be spending the next 2 hours on some [Slack] post or something)." He built a tool that took the loop under ten seconds: "You can do edit -> reload -> edit -> reload really fast."
  - Also his: a debugger attached to the running process answers the question you forgot to log: "If you didn't happen to print out exactly the piece of info you need, you have to wait for another build + deploy cycle... So much time wasted."

## 10. Capture evidence at the time

- **What you inspect after the fact isn't what happened.** State changes, restarts wipe clues, and the copy you look at may differ from the one that misbehaved.
  - Check: before restarting, rolling back or killing something, is there state worth saving first (logs, a stack trace, a memory dump, the failing input)?
  - Check: is the thing you're inspecting the same thing that failed (same machine, same data, same version)?
  - Mali's version, from his on-call guide: "Is there any evidence / information I need to collect right now before taking action that I can't later? (e.g. taking a stack trace / heap dump before killing a process) Does this outweigh the pain?" And: "if we're observing some weird and elusive state, then perhaps rebooting is gonna wipe it - we want to see what it's doing /now/." On re-running analysis later: "either the underlying structure of the table or the statistics at the time can be different."
  - Also: when a system fails, its logging can fail with it. "perhaps we just failed to log because of disk being full. What are some other sources for this info?"

## 11. Silence is not good news

- **A missing error, a quiet alert or an empty log might mean everything's fine, or that something is swallowing the signal.** The same goes for users: no complaints isn't no pain (`observability.md`, section 3).
  - Check: if you expect a signal and there isn't one, find out why before concluding all is well. Is the error caught and discarded somewhere?
  - Check: does a filter or a condition quietly exclude the case you care about? Run the check without the filter and see what turns up.
  - Mali's version: an error in the logs is proof, but "lack thereof doesn't confirm it wasn't rejected (e.g .something swallows it)". And a ticket he once filed on his own system: "Last... item we sent out was over a month ago, which seems unlikely - figure out why."
  - Also: missing data can fake a signal. He once guarded a growth alert with "checks for missing data because we've had trouble with this before making it look like there's been 1000% growth".

## 12. Believe the measurement over the theory

- **When the theory says one thing and the measurement says another, the measurement wins, and the theory has a gap to find.**
  - Check: did anyone actually time or test the "obviously better" option?
  - Mali's version: "so the query with the order by id (theoretically the 'bad' query plan...) runs faster for me - 0.5 sec vs 1 sec". And testing a handful of examples by hand can't stand in for real traffic: "there's gonna be a lot more variation naturally... than we can possibly hope to find sample queries for".

## 13. Read other people's evidence critically too

- **Benchmarks, docs, vendor claims, blog posts and papers are evidence, not truth.** Check how they were produced. Mali's general stance on vendors and textbooks is in `watercooler.md`, section 12.
  - Check: did the benchmark warm up, repeat, and test something like your workload? Does the doc's absolute promise ("this will never happen") match your experience?
  - Mali's version, on a published benchmark: "I'd take it with a grain of salt. Firstly looking at the code there's some flaws in the benchmarking like they're not doing a warmup round which makes their results... VERY sus". On a doc's promise: "from experience, the promise... will keep exactly to [the limit] accurately is just false, and I don't know why exactly". And his shorthand: "never believe the vendor".
  - His signature question for any claim: "'because it scales better'... compared to what, why, under what conditions".

## 14. Check the setting you assumed

- **Many surprises are a default or a setting nobody looked at.** Check the actual value, don't assume it.
  - Check: what are the real limits, timeouts, pool sizes, memory caps, thread counts and environment variables in the environment where it fails?
  - Mali's version: mid-investigation, he found a thread limit set one higher than the CPU limit, on a setting he'd worked on for another service: "I had never paid attention to that".

## 15. Check each hop in the chain

- **When data passes through several stages (source, collector, dashboard, alert), ask each one directly to find where the story changes.**
  - Check: query the source directly. Does it agree with the log? With the dashboard? The first disagreement is where to look.
  - Check: a gap or slowdown that hits every kind of request at once points at something shared (the machine, the network, a lock), not at one request.
  - Mali's version: "write loop to query [the source] every second so we can distinguish between what [the system] is saying vs what [the collector] is saying vs what [the dashboard] is saying". And "a big gap of a few seconds in the middle that cuts across every query... indicates a server stall".

## 16. Stop the pain first, explain later

- **If users are hurting, make it stop (more resources, a rollback, a narrow workaround) and then investigate.** A targeted fix you can justify is fine to ship before you fully understand the root cause.
  - Check: is the goal right now to understand, or to make it go away? Mali: "Is your goal to figure out the root cause or to make the problem go away? Judge: Chance of re-occurrence and risk of re-occurrence".
  - Check: is the workaround narrow (one query, one setting, one user), and can you say why it's safe?
  - Mali's version, from his on-call guide: "we'd rather give it more resources to make the pain go away immediately and THEN launch into a detailed investigation, rather than the other way round." And "It's easy to say 'well just fix the issue', but figuring out root cause, testing things and rolling them out takes a lot of time, while manual interventions and workarounds are easy and can work ASAP".
  - Then actually do the investigation. The workaround is a bandage; write down that it's there and why.

## 17. Reading code you don't know

- **Start from something the code does that you can see from the outside, find where it happens in the code, and work backwards from there.** Reading files top to bottom is, as Mali put it, like "reading a math paper straight down: memorize a ton of definitions without knowing why".
  - Check: pick one feature or bug you can trigger, and trace it through the code end to end before reading anything else.
  - Check: draw the data flow. Mali: "make a big diagram / graph of how data is flowing through your code, each stage of computation, and what the data looks like before and after".
  - Most work on an inherited or agent-built codebase starts here. See also "think in end-to-end paths" in `design.md`.
