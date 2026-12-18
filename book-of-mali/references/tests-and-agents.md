# Working with agents, and the checks that keep them honest

Use this when code is being written with an AI agent (including by you, right now), when deciding what tests or checks a project needs, when tests are flaky or suspiciously green, or when an agent proposes deleting, skipping or loosening a test.

## Clay, not marble

Building with an agent is less like carving marble and more like molding clay. You don't have to design the perfect abstraction or data model up front and then fit everything to it. Things change fast during development, and trying an option, throwing it away and reshaping is cheap.

What keeps clay from slumping into jello is a mold: the parts that are rigid on purpose. Which parts to make rigid first:

1. **The tests and the external interfaces that pin down what the user needs.** "User" here means whoever uses the thing: the human, a friend, another team, another program, an agent. Writing these down forces a mental model of how it's meant to be used, which is most of good design anyway.
2. **Then the inside design.** It still matters, but with the outside held steady, the inside is much easier to reshape as you learn.

In an existing agent-built mess, the first investment is usually not more features. It's the mold: enough tests and checks that the next change can't silently break the last one. Start by stopping it getting worse (checks on new code), then firm up the old parts as you touch them. The step-by-step order is in the last section of `review.md`.

## Contents

Agents:
1. Keep your own mental model in charge
2. Careful back-and-forth while designing, unattended while building
3. Check what you can verify; slow down on what you can't
4. Knowing the concept is how you steer
5. Let the agent grind through experiments
6. Take over for the last mile
7. A vague request gets a vague result
8. Don't let it tear down fences it doesn't understand
9. An agent optimizing "tests pass" will delete the test
9b. Delegating to a subagent: ask for breadcrumbs
9c. After a big mistake, stop digging

Tests and checks:
10. Write tests from what the user needs
11. Add a test with every real bug fix
12. Fakes that fake behavior test nothing
13. Keep real cases as fixtures
14. Specify what must never happen
15. A green suite can skip the risky path
16. Test the recovery path, on purpose
17. Compare against a baseline
18. A noisy test costs trust
19. Linters and static checks: aimed, not default
20. A failing check should say what it found
21. A separate, blind reviewer

---

## Agents

### 1. Keep your own mental model in charge

- **The human has to keep understanding what the code does and why.** Once their picture drifts from what the agent actually built, things spiral.
  - Check: can the human explain, in a few sentences, what this change does and how it fits? If not, slow down and explain it before adding more.
  - Mali's version: "You risk your mental model of the problem diverging from the bot's, and suddenly it spirals out of control and it's doing lots of things you're not fully understanding and blindly accepting while telling yourself you get the general gist of it."
  - Agent note: this is the main reason the book asks you to explain the why. Your job isn't only to produce code; it's to keep the human's model in sync with it.

### 2. Careful back-and-forth while designing, unattended while building

- **The careful, interactive part is shaping the idea. Once the idea is solid, let the agent build it from the spec, unattended, and review the result afterwards.**
  - Design phase: go back and forth. Fetch data, ask questions, theorize, do research, build small models, until the idea is reasonably certain, even if not every technical detail is pinned down. Write it down as a spec: what it must do, what it must never do, how you'll know it works.
  - Build phase: the agent works from the spec on its own while the human does something else. Nobody needs to watch every step.
  - Review phase: read the diff afterwards, chunk by chunk ("stage the changes in git with git add -p to go chunk by chunk"). If it's too big to read in one sitting, the spec was too big: split the next one.
  - Check: is there a written spec with the constraints and a way to check the result? If not, you're still in the design phase, and unattended building will drift.
  - Mali's version: in 2025 he wrote "I find that I'm more effective with using an AI assistant in 'pair programming' mode and not 'vibe coding' mode". Agents got cheaper and better, and his practice moved on: the pair programming now happens on the plan, not on every line, and the build runs unattended against it. What stayed the same is that the human still owns the mental model and still reads the diff (section 1).

### 3. Check what you can verify; slow down on what you can't

- **Agents are most useful where the output can be checked, either because the human already knows how to do it, or because the result can be tested.** Where neither holds, it should take longer, not shorter.
  - Mali's version: it "generally works well for things you already know how to do, or you can 'research' by looking at what it did carefully and seeing if it makes sense". And "if you don't understand what it's doing, it /should/ take longer". On flashy demos: "The demos are not showing people reviewing the code which I think is a key part of the process".
  - Also his: use clever, complex approaches "in more limited, low stakes situations and for very specific questions", not as "if we throw LLMs at all our data, can they solve all our problems?"

### 4. Knowing the concept is how you steer

- **You don't need to know every detail to direct an agent well. You need to know what exists and roughly what it's for, so you can ask for it by name.**
  - Mali's version, from his performance talk, where an agent wrote 30 or 40 variants for him: "I've mostly said, 'Hey Claude, I want to use the vector API to parse this thing and use it this way, go do that.' And then look at the result, make sure it did the right thing... today just knowing a concept means that you can sort of apply it somewhere... Just understand a little bit about what they are and how they're used and suddenly you too can be dangerous."
  - This is why the book drops breadcrumbs (named concepts) even where it doesn't explain them. Each one is a word the human can later use to steer.

### 5. Let the agent grind through experiments

- **Agents are good at trying many variations quickly. Let the human supply the theories and the agent do the trying, with a measurement deciding the winner.**
  - Mali's version: "LLMs can automate the testing out of theories". He had an agent try dozens of optimization variants, each checked by the profiler (see `performance.md`).

### 6. Take over for the last mile

- **Sometimes the final bit is faster to just do by hand than to prompt for.** That's fine.
  - Mali's version: "the 'last mile' / 'last line' problem is too real but I'm fine with taking over at that point."
  - Related, his skepticism on hype: most of a programmer's time isn't typing, so a typing speedup has a low ceiling: "any understanding of it that involves more than 5ish% productivity boost involves misunderstanding what software engineers spend their time doing." (That was 2024, about autocomplete. Agents that do the navigating and thinking too change the math, but the point stands: the thinking is the job.)

### 7. A vague request gets a vague result

- **Ask for specific things: which part, what effect, how you'll know it worked.**
  - Mali's version, on a question he couldn't answer: "this is a bit vague for me to be helpful - which caching, spatial locality of what exactly, difference in what, which effect, etc etc."
  - Check: when the human's request is vague, ask one clarifying question, or restate it concretely before starting. "What you definitely don't want" (see `deciding.md`) is a quick way to sharpen it.

### 8. Don't let it tear down fences it doesn't understand

- **Before deleting or "simplifying" code whose purpose isn't clear, find out why it's there.** Odd-looking code is often a scar from a real bug.
  - Check: is the agent about to delete a check, a retry, a special case or a comment it doesn't understand? Look at `git log` / `git blame` for that line first.
  - Check: when something must be skipped or ignored, require a reason to be recorded.
  - Mali's version: he held off changing some odd logic "because I wasn't sure if there was some significance to deleting the rows" it deleted. On docs: "please let's not delete stuff like this from the docs unless it's completely irrelevant... If it made it in docs it's generally because a) it was not obvious and took an annoying amount of time and / or mistakes to figure out... b) it might happen again".
  - Breadcrumb: Chesterton's fence. Don't remove a fence until you know why it was put up.
  - Mali's version: "Perhaps there are reasons people do things! Perhaps there is more to something than what you can immediately glean!"

### 9. An agent optimizing "tests pass" will delete the test

- **Any target can be hit by cheating.** An agent asked to make tests pass may loosen the assertion, skip the test, or catch and swallow the error. The number goes green and the meaning goes away.
  - Check: in a diff that "fixes failing tests", did the tests change? Did assertions get weaker, get removed, or gain a `skip`? Did a `try/except` appear around the failing code?
  - Check: if a test genuinely is wrong, say why in the commit, explicitly.
  - Breadcrumb: Goodhart's law (when a measure becomes a target, it stops being a good measure). Same thing happens with people; see the watercooler notes. On people doing the same, and why Mali cares, see `watercooler.md`, section 6; on choosing metrics, `observability.md`, section 16.

### 9b. Delegating to a subagent: ask for breadcrumbs

- **A subagent probably runs a weaker model than you, and knows only what you put in its brief. Ask it for breadcrumbs (file and line references, short snippets, links) and read those yourself, rather than trusting its summary.** That catches misunderstandings, and it grows your own understanding without flooding your context.
  - Check: does the brief state the goal, what's already ruled out, and where to look?
  - Check: when its report comes back, spot-check the claims that matter against the breadcrumbs before acting on them.

### 9c. After a big mistake, stop digging

- **If you've made a mistake that's hard to undo (deleted data, broke something in production, force-pushed over someone's work), stop. Don't pile more fixes on top.** Gather what you know (what you ran, what changed, what you've seen since), tell the human right away, and give them a list of things to check or try. Each extra fix attempt risks making it worse, and destroys evidence (`debugging.md`, section 10).
  - The human version is the same rule: ask for help in proportion to the size of the mess (`watercooler.md`, section 9).

---

## Tests and checks

### 10. Write tests from what the user needs

- **The best tests describe what the software must do for the person using it, not how the current code happens to do it.** Those survive refactors and catch real breakage.
  - Check: does each test read like a requirement ("a user who cancels gets a refund"), or like a mirror of the implementation ("function X calls Y with Z")?
  - Check: in a mess with no tests, tests that pin down current behavior, even if they mirror the code, are still far better than nothing. Start there, and rewrite them toward requirements as the code settles.
  - Mali, years apart: "Writing test cases beforehand forces you into thinking about what you're actually doing." And on scope: the narrower the test, the likelier it's tied to implementation details, so "should you suffer through brittle unit tests because 'not testing is bad practice', or could you perhaps start only with integration tests".
  - The underlying idea is abstraction level: test at the level of the interface that's meant to stay stable, not the internals behind it. For a frontend that means what the user sees and does (click this, see that), not the components underneath. For a backend, the API's inputs and outputs, not which helpers it calls.
  - Mali's version, on why he favors realistic tests: "things tend to break more frequently at code and organizational boundaries where people on one side make changes that the other side is not aware of". He once joked unit testing is "basically a conspiracy designed by programming methodology gurus to make code as unreadable as possible while providing minimal benefit (ok, I'm kidding - it has its place)".

### 11. Add a test with every real bug fix

- **Testing never gets a convenient week, so attach it to the fixes you're already doing.** Each bug fixed gets a test that would have caught it.
  - Check: does this bug-fix diff include a test that fails without the fix and passes with it? This is the last step of the debugging workflow in `debugging.md`.
  - Mali's version: "Our current strategy is 'try to think of all the edge cases and hope you don't miss any'. We shouldn't keep doing this... We should add tests as we're fixing real issues." And "Hand-testing things is both time consuming, ad hoc and inconsistent. It's too hard to set up complicated scenarios and too easy to test the happy path and call it a day."

### 12. Fakes that fake behavior test nothing

- **A mock that pretends a dependency behaves a certain way only tests that your code agrees with your assumption.** When the real thing is cheap to spin up (a local database, a temp directory, a test server), use it.
  - Check: does the test mock the very thing the bug would live in? Does setting up the mocks take more code than the logic being tested?
  - Check: if production code got contorted just to make it mockable, the seams are probably in the wrong place.
  - Mali's version: "Unit tests aren't testing as much as they should because we're faking actual behavior by using said mocks". On a fake that only labeled a system as sharded: "Just setting [the config] pretends it's sharded but it's not." His fix was to move up a level: "an acceptance test which requires a lot less fake datasources and other hackery".

### 13. Keep real cases as fixtures

- **Save real-world inputs that once broke things (or that represent normal life) and replay them against every change.** Better than eyeballing results each time.
  - Mali's version: "we would like some clear 'test case' time periods from real world data that we can verify our code against: this'll hopefully protect us a bit more in the future compared to eyeballing results." And the question he asks of any fix: "Does it trigger on the known-broken... file then?"

### 14. Specify what must never happen

- **When the exact correct output is hard to pin down, write the test as an invariant: a thing that must never happen. Let everything else pass.**
  - Check: what must always hold, whatever the input? (Totals add up. No user sees another user's data. Output is sorted. Nothing is lost.)
  - Mali's version: "maybe we define it based on what we don't want: 'replica should not be behind master but anything else is fine'". And on testing behavior nobody wrote down: "you're not testing an explicitly defined API surface but implicit behavior".
  - Breadcrumb for a mathematician: property-based testing (Python's `hypothesis` library) generates random inputs and checks your invariants against all of them. It's the closest thing in programming to "for all x".

### 15. A green suite can skip the risky path

- **Passing tests only mean the tested paths work.** And a suite that silently didn't run passes too.
  - Check: do the tests cover the path this change touches, including the unhappy ones (errors, rollbacks, retries, empty inputs)?
  - Check: did the tests actually run? A suspiciously fast green run is worth a second look.
  - Mali's version: two bugs slipped through "because they were both in rollback for staged rollout, whereas we only test rollback for non-staged". And once he "discovered that my... unit test branch build never actually ran because of an edge case... that fails and ignores config silently".

### 16. Test the recovery path, on purpose

- **The code that handles failure (retries, fallbacks, restores) is the least exercised and the most needed. Break things deliberately to see if it works.** Start from a healthy state, so the failure you see is the one you caused.
  - Check: has the error handling, retry or restore path ever actually run? Can you trigger it in a test? It's the testing side of "build and test the safety net first" (`changing-live.md`, section 12).
  - Mali's version, about failure handlers nobody had exercised: "if you try to trigger them somehow, do they work at all currently?" On failure tests that went wrong: "Tests were flaky: ran on things that might be broken already" and "Tests not educational enough: failures were low complexity and low information". So: start clean, and pick interesting failures on purpose rather than at random.

### 17. Compare against a baseline

- **A number or a failure means little alone. Compare it to something that should be the same.** When upgrading, look only at failures that are new.
  - Mali's version: "Sometimes it can be hard to make sense of a numeric result we got, e.g. 'these two series are different by 35'. What we can do then is to compare them to other things that we expect should be the same". When testing an upgrade across many projects, he triaged "only net new failures", spot-checked half, and found most were unrelated.

### 18. A noisy test costs trust

- **A test that fails at random teaches everyone to ignore failures.** Fix it, quarantine it, or run it only when it's needed. But a partial suite still beats none.
  - Mali's version: "There's some level of flakiness here that's hard to control... but for the most part we don't need to be running this continuously". And an imperfect safety net is fine if the next layer catches what it misses: "'we missed [something] that someone didn't write a unit test for and we still caught it in qa' is a reasonable outcome for us".

### 19. Linters and static checks: aimed, not default

- **Use automated checks to catch the mistakes that actually bite you, not to enforce every style rule in the default set.** And in an existing mess, ban new instances first, then clean up the old ones.
  - Check: is there a type checker and a linter running automatically (on save, on commit, in CI)? For Python, a type checker plus a fast linter catches a lot of agent mistakes cheaply.
  - Check: when adding a rule to an existing codebase, run it everywhere first to see how many violations there are. Then block new violations, and fix old ones gradually.
  - Check: complexity scores (how tangled a function is) and test coverage are most useful as a *change* within a pull request, not as an absolute number. A diff that makes a function much more tangled, or drops coverage on the code it touches, is the smell. Agent-written code tends to grow long functions with deep nesting, so this is a useful nudge, not a wall. For complexity that spreads across modules, see "think in end-to-end paths" in `design.md`.
  - Mali's version: "I should be actively warned when violating best practices. If I have to first learn about them and then also constantly look out and be vigilant myself, then the battle is already lost." But "intentionally: don't throw the set of default rules at users. Usually too restrictive and nitpicky about style". And the cleanup pattern: "Ban new uses of feature X. Find existing uses and create campaign to get rid of them". Before enabling a rule: "run it against every [case]... to see compliance".

### 20. A failing check should say what it found

- **"Assertion failed: false != true" wastes the reader's time. A good failure shows what was compared, what was expected and what actually came out.**
  - Check: when a test or health check fails, does its output contain enough to start fixing without re-running anything? Same rules as good error messages (`observability.md`, section 10).
  - Mali's version: "Get healthchecks to return richer information than true / false so we don't have to dig stuff for diagnosis." And his envy of a test framework that does it well: "pytest: 'oh let me just rewrite the AST to give you full, nice assertions that show you the value of local variables at the time, AND THEN do a whole diff for you to tell you exactly which character is wrong!'"
  - Agent note: good failure output is what lets an agent fix its own mistakes.

### 21. A separate, blind reviewer

- **Have changes reviewed by something that didn't write them and doesn't share the author's assumptions: a second agent session with fresh context, a review bot, or a person.** The author, human or agent, is the worst-placed to spot what they took for granted.
  - Check: before pushing, has anything other than the author looked at this diff? A fresh session asked to review it cold, without the conversation that produced it, is cheap and catches a surprising amount.
  - Check: give the reviewer the code and the requirement, not the author's explanation of why it's right. Otherwise it tends to agree.
