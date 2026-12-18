# Observability: metrics, logs, errors and alerts

Use this when adding logging, metrics, error handling or alerts; when writing an error message; when a number on a dashboard is being used to make a decision; and before shipping anything, to ask "how would we know if this broke?"

The thread: a number is only as useful as your understanding of what it counts and your ability to break it down and trace it back to a cause. Errors should say what went wrong in the reader's words. Alerts should be rare, meaningful and actionable. And silence isn't health.

For a small app this mostly means: errors that get recorded somewhere you'll see them (an error tracker, or at least a log you read), a request ID on every log line, a couple of numbers that tell you after a deploy whether things got worse, and error messages a human can act on. The rest is scaling up the same ideas.

## Contents

1. Know what a number actually counts
2. What you can't see yet becomes visible only when it's too late
3. "It's OK until it's not": no alarms doesn't mean no pain
4. Small changes compound
5. Lagging signals, and fixes that hide the signal
6. Half-broken is harder to catch than broken
7. A metric you can break down is evidence; one you can't is a number
8. Link the number to the logs, the code and the caller
9. Catch degradation right after a deploy
10. Error messages are an interface
11. Never let errors pass silently
12. Alerts: actionable and significant, or not at all
13. Chronic and acute are different problems
14. Send the alert to whoever can act on it
15. Know your audience
16. Measure what people feel, not what's easy to count
17. Every chart has a resolution
18. Compare against a baseline
19. Think in failure modes, not components

---

## 1. Know what a number actually counts

- **Before relying on a metric, find out exactly what it measures.** Otherwise you draw the wrong conclusion and do the wrong thing, with confidence. A misread number is also a classic source of wrong debugging labels (`debugging.md`, section 1).
  - When it bites: "memory keeps going up, it must be a leak", "the error rate is fine", comparing two numbers that sound alike.
  - Check: what exactly is counted, when, and by whom? Is "requests" all requests, or only successful ones? Is "memory" what the app uses, or what the system has handed it and not yet taken back?
  - Check: an average of ratios and a ratio of totals are different numbers that answer different questions. Know which one you have.
  - Mali's version, to someone whose two measurements disagreed: "I suspect that the issue is you're measuring different things. These are not the same". A memory number that looked like a leak turned out to be a memory allocator holding on to memory the database had already freed. And a formula for memory usage he'd copied from a popular calculator website turned out to be "also wrong".
  - Also his, from an investigation that changed course: he wanted to tie low-level latency to "user pain", then realized retries and fallbacks mean an error deep in the stack often isn't an error the user sees, and asked "is it time to kill this idea?"

## 2. What you can't see yet becomes visible only when it's too late

- **The problems you can still cheaply fix are usually invisible: a query getting a bit slower each week, a disk slowly filling. By the time they show up as an outage, the fix is expensive.** Count what the late warning cost, and move the warning earlier.
  - Check: what's slowly growing (data size, response time, queue length, cost)? Is anything watching the trend, or only the cliff?
  - Check: when something does blow up, tally the real cost: how long it was broken, how many hours it took, how many people. That number is the case for an earlier warning.
  - Mali's version: one missing database index led to days of slowdowns nobody noticed, then a week of hunting, a stack of alerts and pull requests, a support request and several people pulled in, "all for lack of a timely warning to add an index." The trend was visible on charts two weeks before. "Single step jump from no problem to crisis is bad. By that point it's too late to do a cheap and/or simple intervention". And the emergency fix is usually worse than the routine one would have been.
  - Breadcrumb: the McNamara fallacy, where only what's easy to measure gets counted, and what's hard to measure is treated as if it doesn't exist. The cure is scheduling prevention on purpose (`deciding.md`, section 14).
  - Mali's recurring sarcastic summary of how teams often treat a number that's hard to get: "well I guess we'll just not look then".

## 3. "It's OK until it's not": no alarms doesn't mean no pain

- **Nobody getting paged doesn't mean nobody is suffering.** People downstream tolerate problems quietly, and you often hear from them before your metrics say anything.
  - Check: when users report a problem, did any metric or alert already show it? If not, the metrics are measuring the wrong thing.
  - Check: is there any measurement of what users actually experience (errors they see, how long pages take), or only of the server's health?
  - Mali's version, from interviewing teams who depended on his systems: "It's OK until it's not". "We hear more from teams than from metrics / alerts". "just because someone is not getting paged doesn't mean that downstream users are not suffering!!" His conclusion: "there's benefit to fixing things even before they are 'terrible'". And in a team discussion: the old standard was effectively "no one yelled at us so there was no pain".

## 4. Small changes compound

- **A small, steady growth rate you'd tolerate in any one week becomes a doubling in a few weeks.** Watch rates, not just levels.
  - Mali's version: "The main concern here is the boiling frog situation: if we tolerate a small x% growth each week, repeated over time it can compound to a much larger amount, e.g. allowing a modest 15% growth over 5 weeks means 100% growth i.e. doubling (1.15 ** 5 == 2)." And "Slow, trickling growth and then sudden disaster".

## 5. Lagging signals, and fixes that hide the signal

- **Some numbers only move after the damage is done. And automatic mitigations can mask exactly the symptom you're watching for.**
  - Check: is this metric a cause or a consequence? A consequence tells you about trouble only once you're in it.
  - Check: if something automatically compensates (auto-scaling, retries, a fallback), alert when the compensation kicks in, not only when it runs out.
  - Mali's version: "lag is the kind of indicator that's a consequence rather than a cause, so it's hard to tell how much headroom you have before it gets higher." And an automatic fix that turned on extra capacity the moment a delay appeared meant the delay never showed, "until it's bad enough that even [the fix] can't save us."
  - Also his: "the alert and the code weren't written in consideration of each other". Design them together.

## 6. Half-broken is harder to catch than broken

- **A component that's dead is easy to detect. One that's slow, or failing some requests, or answering wrong, hides inside normal variation.**
  - Check: does the health check only ask "is it up?" Would it notice "up but ten times slower" or "up but returning errors for some users"?
  - Mali's version, after an outage where a disk was degraded but not dead: "not every degradation is easy to catch with a healthcheck", because the obvious indicator "can easily be affected by actual workload". He suggested separate alerts for "problems due to below" (the layer you depend on) as distinct from "problems due to above" (your own load).
  - Breadcrumb: "gray failure" is the term for this, and a "brownout" is the deliberate version: a system that sheds optional work to stay up in a degraded state rather than fall over.

## 7. A metric you can break down is evidence; one you can't is a number

- **A single total tells you something changed. Broken down by endpoint, user, input type, version or error kind, it tells you where.** Add the breakdowns before you need them.
  - Check: can each important metric be split by the dimensions you'd want during an incident? Which endpoint, which customer, which kind of error?
  - Check: avoid a big "other" bucket. Give each failure type its own name.
  - Check: show counts as a share of the total. "30 errors" means little; "30 of 300" means a lot.
  - Mali's version: on a replacement metric that dropped a dimension the old one had: "the new [metric] is missing a [database] dimension... that should exist I think - the old one has it". And: "we also want to be able to say 'this correlation was involved in [30 out of 300] lock waits this time period'."

## 8. Link the number to the logs, the code and the caller

- **A metric is most useful when you can click from it to the logs at that moment, to the line of code responsible, and to whoever called it.** Observability is the ability to ask the next question.
  - Check: does every log line for a request carry the same request ID, so you can follow one request through everything it touched?
  - Check: from an error, can you get to the stack trace, the input, and the user it affected?
  - Mali's version: the tools he built let you "Select time, click link, you land on different app with forms prefilled", and a dashboard row would "Link to [the database-access function]... which links directly to the line of code". He'd design a metric around the question the person on call will ask: "The basic use case is to definitively be able to answer why is my connection pool full?"
  - Also his: having tools isn't enough if people use the wrong one. "We mislead people to tools that are not task-appropriate". Point to the right one from where they already are.

## 9. Catch degradation right after a deploy

- **The most likely time for something to break is right after you changed it. Have a few numbers you check after every deploy, compared against just before.** Pair this with small, gated rollouts (`changing-live.md`, sections 4 and 6).
  - Check: after shipping, what tells you within minutes whether it got worse? Error rate, response time on key pages, a job's success rate.
  - Check: does a new piece of code log or count what it does, so you can see it working (or not) in production? Mali's sequence for new behavior: "Add metric+log lines, soft-release, collect data, feature gate".
  - Mali's version: "Compare the events of your week to the previous week: are we suddenly seeing new problems associated with a change we made?" And the dream he described for code review: "'Looks like you recently added this query in this PR, by the way it's scanning a ton of rows' would blow some minds".
  - For a small app, an error tracker that groups errors and shows "first seen" is the cheapest version of this. A spike of new errors right after a deploy is the signal.

## 10. Error messages are an interface

- **An error message is written for a person who's stuck. It should say what failed, where, and what to do, in their words, not the system's.** Include the value that was wrong.
  - Check: does this error message name the thing that failed and the bad value? Does it use terms the reader knows, or internal names they don't? Does it say what to try?
  - Check: when wrapping an error, keep the original (stack trace, underlying message, stderr). Don't reduce it to "something went wrong" or an exit code. Test failures deserve the same treatment (`tests-and-agents.md`, section 20).
  - Mali's version, on a parser error: "cannot unmarshal string into Go struct field Table.query_block.table.filtered of type float32 would it kill you to also tell me what the string was". On an error named after an internal mechanism: it's "confusing because it requires knowing that [the system] pipelines connections over a pool of... connections, and most end users don't care". Another: "Make the exception raise the contents of stderr so we can see /why exactly/... [it] failed rather than just a 0/1 error code. Log it too." And simply: "the lack of a descriptive error message is the worst".
  - Check: for common, known errors, link to the doc or explain the fix right in the message. Mali proposed exactly that: cryptic errors "Often... are a known error that have an easy / documented answer".
  - Agent note: agents tend to write `except Exception: raise ValueError("Invalid input")`. That throws away the one piece of information the human needs. Catch narrowly, keep the cause, include the value.

## 11. Never let errors pass silently

- **A failure that's caught and ignored, or only printed somewhere nobody reads, doesn't exist as far as your numbers are concerned.** Make every failure land where it will be counted and seen.
  - Check: any bare `except: pass`, swallowed promise rejections, or errors logged but not counted? Any background job that can fail without anyone finding out?
  - Mali's version: "If the pod e.g. restarts or dies during the [operation], or the [operation] fails to go through it should not fail silently". On a test harness: errors on the client were just printed "and [not counted] as an error". And on logging that looked noisy: "we decided that the regret factor of not having logs that one time is larger than noisiness".

## 12. Alerts: actionable and significant, or not at all

- **Every alert should mean "something's wrong, and here's what to do". If it isn't actionable, people stop trusting it. If it isn't significant, people stop reading it.** Then they miss the one that matters. A flaky test has the same trust problem (`tests-and-agents.md`, section 18).
  - Check: for each alert: what does the person receiving it do? If the answer is "look and decide it's fine", it's noise. Turn it into a dashboard or a weekly report instead.
  - Check: does the alert say why it fired and why it matters?
  - Mali's version, from his conference talk, on what makes a signal worth sending: "focus on actionable + significant". A signal that isn't actionable stops being trusted; one that isn't significant gets ignored. From a design doc: "'boy who cried wolf': If you tell someone everything that's wrong, they'll soon give up and fix none of it." His redesign of a noisy report kept only items that were both bad and important, each with "Why did we show you this / why is this significant?"
  - Also his, from an incident: getting paged repeatedly mid-diagnosis "made it very very hard to reason and make progress. We need a kill button or maintenance mode".
  - For a small app: you probably need very few alerts. "The site is down", "errors spiked", "a scheduled job didn't run". Everything else can be a daily or weekly glance.

## 13. Chronic and acute are different problems

- **Something that takes a little all the time and something that takes everything for ten minutes are both worth attention, for different reasons.** Rank on both.
  - Mali's version: rank by "chronic" (share of total time across a week) and "acute" (share while it's running), because acute problems "can suddenly dominate the entire database for a short period even while across the entire week they're <1%." And keep "what's wrong" separate from "why it matters": "Why is bad? Query is slow AND scans a lot of rows while returning only 1". "Why is this important? Query takes 25% of total time AND it's a user query".
  - Same idea for uptime: "'uptime is uptime is uptime' is wrong, and distribution of /where/ downtime happens actually matters a lot".

## 14. Send the alert to whoever can act on it

- **The person who should get an alert is the one with the context and the power to fix it.** A middleman who has to forward everything slows things down and burns out.
  - Mali's version: "Teams know if they changed a feature, started a job, etc that might have caused an issue, [the infrastructure team] does not." Routing alerts straight to the owning team meant his team no longer got "repeatedly [paged] for stuff we can't control or fix", but it only worked because they also built "lots of other tooling + observability + runbooks so teams can actually self-serve".
  - For a solo builder this is mostly moot, but it applies to agents: if an agent runs a job, the failure should come back to whoever can fix it, with the context to do so.

## 15. Know your audience

- **The same event needs different messages for different readers.** The operator wants every detail. The user wants to know what happened to them and what to do. The person woken at 3 a.m. needs to know at a glance what's alerting and where to look.
  - Check: is this message written for the person who'll read it? Would a user understand it? Would a half-asleep operator know where to look?
  - Mali's version: "We generate 2 slack messages, one for us with full details, and one for the users which is more descriptive and has less confusing technical detail". On a button users misread: people interpreted "no action needed" as "snooze", so the label was the bug. And, about the one thing everyone forgot to check: "`<marquee> <blink> CHECK THE SERVER DASH </blink> </marquee>`".
  - Also his: a tool nobody knows about might as well not exist. In interviews he found teams that "Didn't know that [the main health dashboard] ever existed until a recent talk!!" Put pointers where people already look.

## 16. Measure what people feel, not what's easy to count

- **Pick metrics that reflect the experience you care about, not proxies that happen to be convenient.** And ask whose experience it is.
  - Check: does this number go up when users are happier and down when they suffer? Or is it activity (requests served, alerts fired, tickets closed)?
  - Mali's version: count total time spent throttled, not how many times throttling happened. "in the end the only truly good metric here is directly what we actually care about". And "I often see it stated that value is the key goal ... but it's also important to ask: value for whom?"

## 17. Every chart has a resolution

- **An event shorter than a chart's reporting interval smears out or disappears.** Know the resolution of each graph, and look at raw logs for anything short. The same smoothing hides spikes in averages (`performance.md`, section 7).
  - Mali's version: an outage that looked like it lasted several minutes on the charts was "narrowed down to 5ish seconds from a few minutes via [the raw] logs". And "it's entirely likely that the 1 minute reporting interval just smooths over everything". Once, a chart "was actually /hiding/ a lot of lines because there was >100 time series".

## 18. Compare against a baseline

- **"Is this number bad?" only has an answer relative to something: last week, the same hour yesterday, the version before, a control group.** Fixed thresholds either cry wolf or miss things.
  - Check: is the alert or the conclusion based on a fixed number, or on a comparison to normal?
  - Check: if a design depends on some number staying low, graph that number. Mali: "It's a critical design goal of the system to keep this number low. So in that way, this is sort of a live test of whether the system is as 'safe' as we hope it is."
  - Mali's version: "Instead of setting a fixed threshold (which might be too low and flap all the time, or too high and miss issues), it might be more helpful to have an auto-detected baseline... and alert on spikes that goes above that baseline by a certain multiple." And on testing upgrades, he was thrilled to find causal-inference methods: "We measure the causal effect of an intervention without a randomized experiment!!!!!!"
  - Breadcrumb for a mathematician: this is home ground. Counterfactuals, control charts, distributional distances. Mali's own write-up compared Euclidean distance, dynamic time warping and Kolmogorov-Smirnov for telling whether two time series differ.

## 19. Think in failure modes, not components

- **A component doesn't fail one way. It has several failure modes, each with its own severity and the right response.** And the real disasters usually come from two harmless-looking failures at once.
  - Check: for each piece the app depends on (database, external API, file storage), what are its failure modes? Slow, down for seconds, down for hours, data lost? What happens to the app in each?
  - Check: how long does a failure last before it's handled? A few seconds that retries absorb is nothing; the same fault for ten minutes is an outage. Fast automatic response shrinks severity more than almost anything.
  - Check: whose pain counts? "Bad for the developer" and "bad for the end user" rank risks differently.
  - Mali's version, from a risk review: temporary versus permanent outages "have different implications for us", for example a degraded disk with backups intact versus the disk and its backups both gone. "blip outages that are a few seconds are often tolerated downstream... So automation / response time affects severity by a large amount." And "the single-failure modes are reasonably thought through... and the actual [crisis] level stuff almost always happens when two or more relatively innocuous things happen together."
  - Breadcrumb: the Swiss cheese model. Each layer of defense has holes; disasters happen when the holes line up. Designing so one failure can't spread is in `design.md`, section 15; having a tested way back is in `changing-live.md`, section 12.
  - After something slips through, ask the question Mali asks in postmortems: "the interesting bit was why the bear trap didn't catch this one".
