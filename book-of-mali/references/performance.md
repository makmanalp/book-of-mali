# Performance

Use this when something is slow, uses too much memory, costs too much, or times out, or when someone wants to "make it faster", "add more RAM", "upgrade the server", or "add an index".

The thread: measure, fix the biggest thing, measure again. Fix the work before you buy hardware. And averages lie.

For a small app, performance problems almost always come from the app doing far more work than it needs to (the same query a hundred times, loading everything to use one row, no index), not from the language or the server being too small. Start there.

## Contents

1. Measure, fix one thing, measure again
2. The bottleneck moves
3. Fix the work before you buy hardware
4. Structure beats micro-tweaks
5. Physics: memory is fast, disk is slow, network is slower
6. Small data hides sins until it doesn't
7. Averages hide the spike
8. Don't do the same work twice
9. Precompute or batch the expensive part
10. Which index matters more than how many
11. A narrow job can beat the general tool
12. A queue that grows will overflow: fail fast
13. Don't hold something scarce while waiting on something slow
14. Find where the time actually goes before turning knobs
15. Sometimes "keep going" beats "go faster"

---

## 1. Measure, fix one thing, measure again

- **Don't guess what's slow. Measure it, fix the biggest piece, confirm the fix worked, and only then move on.** Throwing changes at the wall wastes time and you won't know which one helped.
  - When it bites: any "make it faster" request. Especially when an agent proposes five optimizations at once.
  - Check: is there a measurement (a timing, a profile, a count of queries) from before the change? Will there be one after? Change one thing between them. It's the same discipline as debugging: change one thing, measure, rule something out (`debugging.md`, sections 5 and 7). An agent can grind through the variants for you (`tests-and-agents.md`, section 5).
  - Check: a profiler (for Python, `cProfile` or `py-spy`; most languages have one) shows where time goes. A flame graph shows it at a glance: the widest bar is where to look.
  - Mali's version, from his talk on processing a billion rows: "profile guided optimization is the way to go. Don't throw stuff at the wall and see what sticks. Use the profiler. See what there is to improve. Improve it. Confirm that it actually got improved and then move on to the next thing." Reading a flame graph: "this function is taking around 80% of my time. So maybe I should be optimizing that."
  - Also his, for deciding whether something is a performance problem at all: "Does this problem go away if things were running faster?" Timeouts and errors often are performance problems in disguise.

## 2. The bottleneck moves

- **Fix the slowest part and something else becomes the slowest part.** Speeding up anything that isn't the current bottleneck barely helps.
  - Check: what fraction of total time does the thing you're optimizing take? Start with the busiest end-to-end paths (`design.md`, section 16). Making a 5% step twice as fast saves 2.5%, at most.
  - Check: after a fix, profile again. The next target is often something that didn't matter before.
  - Mali's version: "if there's heavy traffic on the way to work, making breakfast faster doesn't really help, but taking a helicopter to work, it does... you should be applying optimizations on the current bottleneck and that'll be creating new bottlenecks that are then worth fixing." In his billion-row example, parsing took 14% of the time and wasn't worth touching, until he made the file reading fast and parsing became the big one.
  - Breadcrumb: this is Amdahl's law. A mathematician will see it at once: total speedup is bounded by the fraction you didn't speed up.

## 3. Fix the work before you buy hardware

- **A wasteful query or loop will eat whatever hardware you give it.** More CPU or RAM buys a little time and a false sense of safety. Fixing the waste often buys orders of magnitude.
  - When it bites: "let's upgrade the database", "let's add more workers", "increase the pool size", "bump the memory limit".
  - Check: before scaling up, find the specific query or loop using the resources. Is it doing a lot more work than its result needs (scanning a million rows to return ten)?
  - Mali's version: "Why not do this first / always? Because in many cases scaling up won't necessarily help (e.g. an unindexed query can consume [a zillion times the] resources while scaling up will increase capacity by a factor of 2-4x), won't be sustainable ... and can provide a false sense of security." And "we often see a bad query max out the new, higher capacity limits just as fast."
  - Also his: a bigger connection pool usually just lets more of the bad work in faster, moving the problem from one app to the whole database. "So the problem remains, just at a different layer."
  - Exception: when users are hurting right now, buying headroom first and investigating after is the right call (see "when Mali breaks his own rules" in `watercooler.md`). Just don't stop at the first half.

## 4. Structure beats micro-tweaks

- **Changing the shape of the work (do less of it, do it in parallel, do it once) wins far more than polishing a single line.** Look for the structural win first.
  - Check: is the code doing something per item that could be done once? Reading a file line by line when it could be read in chunks, in parallel? Calling the database in a loop?
  - Check: hand-written replacements for standard library functions rarely beat them. The library is usually already well tuned.
  - Mali's version: rewriting a string parser by hand gained "within the margin of error", while reading the file in parallel took the run from about a minute to fifteen seconds. "architectural and algorithmic changes can often result in big performance wins in a way that micro optimizations might not... this is a good place to look at first." Also: "doing simple things one billion times can get really expensive." The billion is the problem, not the simple thing.

## 5. Physics: memory is fast, disk is slow, network is slower

- **Most performance work is about reaching for slow storage less often.** The gaps between memory, disk and network are so large they dominate almost everything else.
  - Check: how many times does this code go to the disk, the database or the network per request? Can it go once instead of a hundred times?
  - Mali's version: "Everything in databases is about reducing data accesses." On the memory hierarchy: "These walls are the sole concern that dominates almost every design decision, often More than Big(O)". And "(That's just physics, bruh)."
  - His library analogy: the librarian in the lobby is fast, walking to another building is slow. Every invention in the library (an index book, a popular shelf by the door, an oracle who says "not in that building") exists to save a walk.

## 6. Small data hides sins until it doesn't

- **Code that's fine with a thousand rows can fall off a cliff at a million.** Performance degrades in jumps, not smoothly, especially once data stops fitting in memory.
  - When it bites: "it was working fine!!", "it only got slow recently", "it's fast on my laptop".
  - Check: what happens when the data is 10x or 100x bigger? Try it, with fake data if needed. Slow growth compounds, so watch the rate (`observability.md`, section 4).
  - Check: size things by what's actively used, not what's stored. A table may be huge but only the last week of it gets touched.
  - Mali's version: "a small data size will hide a multitude of sins, until your data stops fitting in ram BOOM performance falls off a cliff ('it was working fine!!')." And from an incident: "It wasn't that bad until it started getting called a lot."
  - Also his: when planning, imagine the steady state, once the feature is fully used by everyone, not launch day.

## 7. Averages hide the spike

- **An average, or a summary over a long window, smooths away the short spike that's actually hurting.** Look at the distribution, the maximum, and short time windows.
  - When it bites: "average response time looks fine but users complain", "p99 is fine", weekly summaries.
  - Check: look at the max and the high percentiles over short windows, not just the mean over a day. Plot it: charts show distributions that summary numbers hide. Charts have a resolution too (`observability.md`, section 17).
  - Check: one terrible example is also not the distribution. Fixing for the worst case can break the common case.
  - Mali's version: "the averaging hides problems." On percentiles: ten minutes of a service pinned at 100% CPU "will not show up in p99 of cpu usage because the rest of the 2 weeks it was at 20% (There are 20k minutes in 2 weeks, so 200 minutes remain above the 99th percentile)." And on picking one bad sample and optimizing for it: "we could be messing up another subset... that was working just fine."
  - Breadcrumb for a mathematician: Anscombe's quartet. Mali brought it up himself, as the argument for looking at charts rather than summary statistics.

## 8. Don't do the same work twice

- **The cheapest speedup is not doing work you've already done.** Repeated identical queries and calls are everywhere, and usually nobody knows.
  - Check: log every query or external call for one request. Are any identical? Is the same lookup happening once per item in a loop?
  - Check: after a cache expires, do many requests all recompute the same thing at once (a stampede)?
  - Mali's version: "in my experience the teams often have no idea they have a cachable situation going on ... once they see that they're doing e.g. 100 dupe queries per second it's a lot easier to sell a 100x improvement." He found one system looking up the same record [dozens of] "times within the same second".
  - Agent note: agent-written code often fetches the same thing in several helpers because each was written in isolation.

## 9. Precompute or batch the expensive part

- **If something is expensive and asked for often, do it ahead of time, or in batches, and store the result.** You trade storage for speed, on purpose.
  - Check: is a page computing something heavy on every load that changes rarely? Precompute it on a schedule or when the inputs change.
  - Check: are many small writes or calls happening that could be grouped?
  - Mali's version, explaining websites to non-programmers years ago: "it's always a trade-off between doing computation on time versus doing it beforehand and saving all of it... trading space for computing power". From his library talk: "Laziness is a virtue! Wait until they pile up so you can batch up more efficiently!"

## 10. Which index matters more than how many

- **An index is the data sorted one particular way, like a phone book sorted by last name then first name.** It helps only the questions that match that order. Adding indexes at random helps little; adding the one that matches your most common question helps hugely. It's the same idea as shaping data to how it's used (`design.md`, section 2).
  - When it bites: slow queries, "should I add an index", "I added an index and nothing changed".
  - Check: for each slow query, does an index start with the columns it filters on, in that order? A phone book sorted by last name, first name can find "Smith, John" and all Smiths, but can't find everyone named John.
  - Check: does the query read far more rows than it returns? That's the sign of a missing or wrong index. A well-indexed query reads roughly as many rows as it returns. Most databases show this with `EXPLAIN`.
  - Mali's version: "for a composite index you can use any prefix but you can't 'jump' a field." And on the fear of too many indexes: "the cost of maintaining additional indexes is a very much overstated cliche ... Adding an index is a fixed additional cost to your inserts, versus not having one is an exponential (at least figuratively if not literally) hit."

## 11. A narrow job can beat the general tool

- **Standard tools are tuned to be decent at everything. When your use case is tightly constrained, a simple special-purpose version can beat them.** But only bother in the hot path, and only after measuring.
  - Mali's version: "when the use case is heavily heavily constrained, we can often beat the standard... Things that are in standard libraries... are optimized to be able to serve every possible use case." He beat a standard hash map with one that "seems like a really stupid strategy, but it's actually called linear probing and it's a real thing."
  - The flip side, from his database talk: two systems with the same interface "will behave quite differently for the same workload!!!" Know what your tool is built for.

## 12. A queue that grows will overflow: fail fast

- **If work arrives faster than it's processed, a bigger buffer only delays the failure.** It's usually better to reject or time out quickly than to let everything wait.
  - Check: is there a queue, pool or backlog with no limit? What happens when it's full? Is anything retrying in a way that makes the pile-up worse? A protection like a timeout or a limit should also be scoped to the thing that's failing (`design.md`, section 15).
  - Mali's version, the leaky bucket: "20 queries/sec coming in, 19 QPS going out... Will overflow soon." Will a bigger pool help? "Will only save you for a couple of seconds." And a deliberate one-second timeout is, "Counterintuitively: better for your app", because other work can carry on.
  - Also his: pushing back on the caller doesn't make the work go away, it just moves the problem to whoever is upstream. And "if everything is high priority, nothing is high priority."

## 13. Don't hold something scarce while waiting on something slow

- **Holding a lock, a database transaction or a connection while waiting on a slow network call blocks everyone else who needs it.**
  - Check: inside a database transaction, is there an HTTP call, a file upload, or anything slow? Move it outside.
  - Mali's version: a transaction wrapped around a slow external API call is fine for a worker doing one job, but "on a busy app this can surprise you by breaking everything else." And when something times out waiting for a connection, "that's not the thing that was keeping the pool busy". Look for what's holding it.

## 14. Find where the time actually goes before turning knobs

- **A setting or a tweak only helps if it touches the slow part.** Find the slow part first.
  - Mali's version: on bumping a batch size: "you can't really make that query go faster by increasing the chunk size - if anything you're going to make it slower by adding more work." On a slow tool: "the main problem was displaying all the data points", not the query everyone suspected.

## 15. Sometimes "keep going" beats "go faster"

- **Instead of tuning a job so it never hits a limit, let it back off and resume where it left off.** Resilience is often cheaper than speed.
  - Mali's version: "the best possible thing to do is to make the jobs more resilient: let them perhaps pause a bit and pick up where they left off rather than crash."
