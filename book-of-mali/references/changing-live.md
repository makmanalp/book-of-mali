# Changing a live system

Use this when something people (or other code) depend on has to change while it keeps running: a schema change, a data migration or backfill, a big refactor, swapping a library or a service, changing how the app is structured, or deploying anything risky.

The thread: prefer changes you can undo, take them in small steps you can watch, and don't change two things at once. Getting a change safely into the world usually takes more effort than writing it.

For a small app, a lot of this shrinks to a few habits: back up first, keep the old path working until the new one is proven, change one thing per deploy, and know how you'd go back. The bigger machinery (canaries, per-customer gates, blue/green fleets) is the same idea at a larger scale; mention it as a breadcrumb only when it fits.

## Contents

1. Prefer changes you can undo
2. Build the new beside the old, then cut over
3. Move first, improve second
4. Small steps, measured
5. The boring proven path beats the clever new one
6. Limit who gets hurt first
7. Let the risky step show its plan before acting
8. "Roll back" is also a change
9. In an emergency, ship the smallest fix
10. Show, then nudge, then block
11. Write down what must always stay true
12. Build and test the safety net first
13. Automate carefully, and not around brokenness
14. Rollout is most of the work

---

## 1. Prefer changes you can undo

- **Prefer steps you can undo.** A slower path with a way back usually beats a faster one without.
  - When it bites: dropping a column, rewriting data in place, deleting files, a one-way format change, "just run this script on prod".
  - Check: if this goes wrong halfway, how do you get back? If the answer is "restore a backup", has that backup ever actually been restored?
  - Check: for anything uptime-critical or performance-sensitive, always have a fast rollback, ideally an automated one. It's a habit Mali picked up from a former colleague: if going back takes seconds, most mistakes stay small.
  - Check: when choosing between risks, prefer the reversible one. Spending a bit more money or time is reversible. Losing or corrupting data mostly isn't.
  - Mali's version: on a risky in-place rewrite of critical data, his team "were unable to unequivocally assure ourselves that this process is safe in all cases", so they switched to a side-by-side copy "as it allows for rollback (the lack of which was our biggest cause for hesitation)". And elsewhere: "I still prefer the money risk over the reliability risk IMO, just so much easier operationally."
  - Also his, from an incident: he refused a quick fix that could silently lose recent writes, because lost data "can actually mean outage-like bad experience for some users", and nobody would even know which users.

## 2. Build the new beside the old, then cut over

- **For big changes, run the new version alongside the old one, keep both up to date, and switch only once the new one has caught up and checked out.** Then remove the old one.
  - When it bites: a schema change on a table that's in use, moving data to a new store, replacing a module, restructuring an app while it's live.
  - The pattern, in small-app form (often called expand and contract):
    1. Add the new thing (column, table, function, endpoint) without removing the old.
    2. Write to both. Backfill the old data into the new.
    3. Switch reads to the new one. Watch.
    4. Once nothing uses the old one, delete it.
  - Check: at every step, does the app still work if you stop there? Could you go back one step?
  - Check: what happens if the new copy breaks or lags? Test that before relying on it.
  - Mali's version, explaining a database migration tool: "there is a live copy of your table with the migration applied that's being dual written and backfilled."
  - Same idea for code: put the new implementation behind the same interface as the old one, switch callers over a few at a time, then delete the old. (The "strangler fig" approach, named after a vine that slowly replaces its host tree.) This is where containment pays off: a clean boundary makes the swap possible (`design.md`, section 5).

## 3. Move first, improve second

- **When moving or restructuring something, change the location or structure without changing behavior. Improve it afterwards, as a separate step.** Two changes at once means that when something breaks, you can't tell which one did it.
  - Check: does this diff both move code and change what it does? Split it.
  - Check: after a pure refactor, can you show nothing changed? Same test results, same output on the same inputs, or a diff of generated output.
  - Mali's version, planning a migration of every alert to a new platform: "Port all existing detectors exactly as is (because if we try to fix things as we go we'll break things too and cause alert churn and we'll never be done with the migration)." And after a big patch rebase: "check in the end that the resulting codebase is exactly the same (git diff)".
  - Agent note: coding agents love to "improve" code they're moving. Ask for the move alone first.

## 4. Small steps, measured

- **If you can't predict what a change will do, make it in small increments and look after each one.** Each step tells you something about the next.
  - Check: can this be split into steps you could ship and watch separately? A limit raised in stages, a feature turned on for a few users, a batch job run on 1% of the data first.
  - Check: when doing many operations in bulk, slow it down or rate-limit it. Big bursts cause problems that single operations don't.
  - Mali's version: "some of the complexity in 'what would happen' could be simplified by making multiple smaller changes gradually and observe the effect". Raising a concurrency limit step by step, he noticed each step gained less than the last, which told him where to stop.

## 5. The boring proven path beats the clever new one

- **A method that has already worked in practice, warts and all, is usually safer than a more elegant one that hasn't.** The danger in the new one is what you don't know you don't know.
  - Check: is the plan using a technique or tool nobody here has run for real? What's the cost of the unknowns versus the known annoyances of the old way?
  - Mali's version, choosing how to do a large migration: the elegant alternative "has 0 built infra and I'm not sure we can cobble together an implementation solid enough to run [a zillion] times with little trouble. It's seems not too far off but it's the 'unknown unknowns' aspect. I'll take something that's already working over that." And if the proven path has friction, "it's a good excuse to work on that."

## 6. Limit who gets hurt first

- **Turn a risky change on for a small slice first, and pick a slice where a failure hurts least.**
  - Check: is there a flag or setting that turns this on for some users, some data or some environments, without a redeploy?
  - Check: can you compute everything everywhere but only *act* in a few places? (Run the new logic, log what it would do, act only for an allowlist.) Then watch the numbers right after (`observability.md`, section 9).
  - Mali's version: for an upgrade that couldn't easily be undone, "some sort of flag... to gate the upgrade to specific [databases] as we go, and that hopefully at least limits the blast radius of any potential issues."
  - For a small app: staging environment first, then your own account, then everyone. Breadcrumb: this is a canary release, named after the canary in the coal mine.
  - Every safeguard here is best effort. Mali: "Canary releases aren't a magical bug free fix... the conditions that trigger a problem can be sneaky and can happen outside your canary period... It's a best effort method." Keep the way back ready anyway.

## 7. Let the risky step show its plan before acting

- **Make dangerous operations able to say what they'd do without doing it.** A dry run turns a leap into a look.
  - Check: does this script or migration have a dry-run mode that prints which records, files or users it would touch?
  - Check: for new alerts or notifications, send them somewhere quiet first and watch what they'd say.
  - Mali's version: he put the "actually send" decision last in a notification pipeline "so we can still fully process and log the... item, and we have an idea of what we would have sent - this turns out to be valuable so we can do dry runs before rollout." And a bulk-change tool that "can spit out a 'rollout plan' which gives you an estimated time, targets to be affected, in what order, etc so you know what it's about to do."

## 8. "Roll back" is also a change

- **Going back to the last good version doesn't rewind the world.** Data written since, migrations already run and other things that changed meanwhile all stay.
  - Check: if you redeploy last week's code, does it still understand the data this week's code wrote? Did a migration run that the old code doesn't expect?
  - Check: prefer reverting the one specific change over restoring an old state wholesale.
  - Mali's version: "Mass rollbacks are also dangerous because the last successful deploy might be at a different commit or undo some non-backwards compatible change in some other dependency." His suggestion: generate a targeted revert plus a diff of what else shipped meanwhile, so a human only has to verify.
  - Also: a workaround that fixes today can destroy tomorrow's options. List what a quick fix costs before running it.

## 9. In an emergency, ship the smallest fix

- **When something's on fire, change as little as possible. Pull out anything you're unsure of, and get a second pair of eyes.** Leave cleverness for after.
  - Check: does the hotfix include unrelated changes that happened to be on the branch? Strip them.
  - Mali's version, during an incident: he temporarily reverted unrelated unreleased changes so the fix could ship alone, and declined one more tweak with "I feel like it'd work but won't risk it." Outside emergencies: "unless it's an emergency it's probably not worth doing the live update".
  - In an emergency it's also fine to throw resources at the pain first and investigate after (see "when Mali breaks his own rules" in `watercooler.md`).

## 10. Show, then nudge, then block

- **Introduce a new rule or check in stages: first make the problem visible, then warn, and only block once you're sure.** Leave an override for the cases you didn't foresee.
  - Check: is this new check about to fail every existing case at once? Start by reporting, or by blocking only new instances (see `tests-and-agents.md`).
  - Mali's version: "Reasonable guardrails with optional overrides + monitoring and fallback mechanisms." Nudging "rather than being a hard blocker... might be more suitable for things which we cannot be one hundred percent sure is a problem." And he prefers limits that keep adjusting over hard bans, which "results in a potential overreaction / false reaction".

## 11. Write down what must always stay true

- **For a change with several steps, write the requirements that must hold the whole way through, list the steps, and check every step against every requirement.** Make long operations safe to interrupt, so any half-done state is still a valid state.
  - Check: if the process dies after step 3 of 7, is the system in a state that works and can resume or go back?
  - Mali's version: "what I usually do is list hard requirements, e.g. 'we need to be able to rollback at any time'... and then list out the steps... and then see if the requirements hold true in each step". On a long-running job: "it's all safely interruptible and the half-upscaled states are still 'valid'. Not sure if I'm making this too complicated." (He often wasn't.)
  - For a mathematician: invariants. Same idea as a loop invariant, applied to a deployment. If the goal is fuzzy, start from what must never happen (`deciding.md`, section 3), and prefer designs where the bad states can't occur at all (`design.md`, section 7).

## 12. Build and test the safety net first

- **Make sure the backup, the undo or the escape hatch works before you take the risk that needs it.** A backup that's never been restored may not work.
  - Check: when was the last time a backup was actually restored and the result checked?
  - Check: does automation refuse to remove the last good copy of anything?
  - Mali's version: on a risky change to failover, "we should consider delaying this until restores are fast and reliable". And an automation rule: "If we have only 1... left, don't proceed, because we never want to kill our only good [copy]."

## 13. Automate carefully, and not around brokenness

- **Before automating a fix, make the manual version one click and keep a human in the loop for the scary cases.** And don't build automation that papers over something that's actually broken.
  - Check: is this automation hiding a real bug that should be fixed instead? Is it erasing a signal a human needs to see?
  - Check: has the signal that triggers the automation been shown to mean what you think, and does the automated fix actually help? A signal good enough to diagnose with is not automatically good enough to act on.
  - Mali's version: "much more scary to remove the human from the loop, and perhaps not super necessary if it's so easy". On an auto-cleanup proposal: "I have a quibble with the approach here: this feels like automation to patch over other brokenness / missing features." And on a metric that explained problems well: "we shouldn't rush to automate here - we don't even have a lot of evidence yet" that acting on it would help.
  - Breadcrumb: the maturity ladder in `deciding.md` (ad hoc, repeatable, defined, automated, hands off) is the order to climb.

## 14. Rollout is most of the work

- **Getting code written is a fraction of the job. Testing it, rolling it out, and fixing what the rollout reveals is the bigger part.** Plan and estimate for that.
  - Check: does the plan or estimate include testing, rollout, watching and fixing? If not, roughly double it. See also "get the smallest whole thing working" in `deciding.md`, section 7.
  - Mali's version, on a multi-month project: "take your original estimate and 2x it to account for testing + rollout + fixes", with progress that looks something like: 15% it works on my machine, 40% ready for users, 65% tested, 90% rolled out, 100% once the post-rollout fixes land.
  - Agent note: an agent saying "done" usually means the 15% mark.
