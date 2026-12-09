---
title: "AI can write the tests. Someone still has to vouch for them"
description: Generated tests take real work off people. The question nobody has answered is what happens when generated code is checked by generated tests, and who is left standing outside that loop.
date:
  created: 2026-12-09
authors:
  - vivek
categories:
  - CI/CD
tags:
  - ci
  - testing
  - qa
  - devex
slug: ai-can-write-the-tests
---

The question I keep being asked is how much of QA the tooling can take over. I think it is the wrong question, or at least the less interesting one. Test production is not where the difficulty sits. The difficulty is that a test is a claim about correctness, and a claim is only worth what the thing backing it is worth.

<!-- more -->

What I see teams doing today is real and it is useful. People use AI to produce test cases from a requirement or a diff. Some drive a browser from it, so a described journey becomes a run against the actual UI. Some go a layer up and use it to build the automation tooling itself, so the testing runs on its own afterwards. That is genuine effort removed, and anyone claiming otherwise has not watched how much of a tester's week used to go on writing and re-writing scripts.

Then the reliability question arrives, and it is not a footnote. It is the whole of it.

## 1. What the tooling actually takes over

Worth being precise about the parts, because they have different risk attached.

| What it does | What that replaces | Where it can go wrong quietly |
|---|---|---|
| Generates test cases from a requirement or a diff | Someone sitting down to enumerate cases | Cases that look thorough and all check the same thing |
| Drives a browser through a described journey | Hand-written UI automation | A run that passes because it never reached the step that matters |
| Builds the automation tooling itself | Framework and harness work | A harness that reports success for the wrong reason |

The first column is a real reduction in effort. The third column is why none of it removes the need for someone to read the output with suspicion.

A test that does not exist tells you nothing, and you know it tells you nothing. A test that exists, runs green, and checks the wrong thing tells you something false while looking like diligence. The second is more expensive than the first, and generated tests at volume produce more of the second kind unless somebody is looking.

!!! example "What this looks like on my side"

    What I see used, concretely: AI-assisted test case creation, browser-driven testing from described journeys, and in some cases the automation tooling itself built with AI so the runs happen without anyone driving them.

    I would describe all of that as working. What I would not describe as settled is reliability, and that is the thing I hear raised every time the topic comes up — by the people using it, not by sceptics standing outside it.

## 2. The loop nobody has closed

Here is the part I actually think about, and it is not about test quality in isolation.

If the code was generated, and the tests for that code were also generated, then the thing checking the work and the thing doing the work came from the same place. The green tick at the end of that pipeline is not independent evidence. It is the same reasoning twice, agreeing with itself.

```mermaid
flowchart LR
    A[Requirement] --> B[Code generated]
    A --> C[Tests generated]
    B --> D[Tests run green]
    C --> D
    D --> E{Independent<br/>of the code?}
    E -->|no| F[Agreement, not evidence]
    E -->|yes| G[Evidence]
    style F fill:#fff3e0,stroke:#e65100
    style G fill:#e8f5e9,stroke:#2e7d32
```

This is not an argument that generated code is bad or that generated tests are bad. Plenty of both is fine. It is an argument about what a passing suite is allowed to mean. Testing has always rested on a quiet assumption that the test and the implementation were reasoned about separately, often by different people with different wrong ideas. That separation is what made disagreement between them informative. Remove it and a green suite stops being a check and becomes a consistency report.

So the honest answer to "how far can a human trust this today" is: not as a substitute for looking, and the amount of looking required has not gone down as much as the amount of typing has.

!!! example "Why I frame it this way"

    My concern is not whether a generated test can catch a bug. It is the combination: code written by a model, tests written by a model, and a human being asked how much to trust the result.

    I do not have a clean answer to that, and I would rather say so than pretend the tooling has settled it. Where trust stands right now, as far as I can tell, is case by case and evidence by evidence — not a general position anyone has earned yet.

## 3. The discipline that still works

Since the structural answer is unsatisfying, here is the practical one, and it is old.

A test earns trust by failing when it should. Not by existing, not by passing, and not by reading well. The only reliable way to know a test checks what it claims is to break the thing on purpose and watch the test go red. I have said the same about alerts: the only way to trust an alert is to make it fire. Generated tests make this discipline more important rather than less, because the usual signal — somebody thought hard enough to write this — is no longer behind the test.

That gives a cheap rule for teams adopting any of this: for a generated test you are relying on, mutate the code it covers and confirm the failure. If it stays green, you learned something far more valuable than the pass told you.

It does not scale to every test, and I am not going to pretend it does. It scales to the ones you would be upset to be wrong about, which is a much smaller list and the only list that matters.

!!! example "Where I would spend the review effort"

    Not evenly. On the handful of paths where being wrong is expensive, and on whether the generated cases are actually different from each other rather than five restatements of one.

    Volume of tests is the easiest number to improve and the easiest to be fooled by.

## 4. The headcount did not move. The work did

On my projects, the number of QA people has not changed. What they spend the week doing has changed a great deal, and I think that is the accurate picture rather than the one the discussion usually reaches for.

| Shrinking | Growing |
|---|---|
| Writing and re-writing test scripts by hand | Deciding what is worth testing at all |
| Mechanical regression passes | Judging which risks matter for this release |
| Building harness plumbing | Reviewing generated tests critically |
| | Exploratory testing, where the value was never in the script |
| | Being the person who represents the user |

Read the right-hand column honestly and it is harder work, not easier, and it is less automatable than the left. Enumerating cases is pattern work. Deciding that a particular failure would be unacceptable to a particular user is not, and no amount of generation produces it.

I would also say plainly: the people best placed to catch a bad generated test are testers, because suspicion of a passing test is exactly the instinct the role builds. Treating generated output as a reason to need fewer of them gets the direction wrong.

!!! example "What changed for the people doing it"

    Nobody left. The week looks different: less time producing tests, more time deciding what matters and checking whether what was produced actually covers it.

    I would call that a shift in the work rather than a reduction in it, and the shift is towards judgement — the part that was always the valuable bit and was always the part we gave people least time for.

## Takeaways

- **Production is the easy part.** Generated cases, browser-driven runs and generated harnesses all remove real effort. That much is working.
- **Reliability is the question, not a caveat.** A green test that checks the wrong thing is more expensive than no test, and generation produces those at volume.
- **Generated code checked by generated tests is agreement, not evidence.** The independence that made a passing suite meaningful is the thing at risk.
- **A test earns trust by failing on purpose.** Mutate the code, watch it go red. Do it for the paths you would hate to be wrong about.
- **Count cases sceptically.** Five restatements of one check is not coverage.
- **The role shifts towards judgement.** Script authoring shrinks; deciding what matters, reviewing generated tests and representing the user grow — and those are harder, not easier.

What I cannot tell you is where the trust line should sit, because I do not think anyone has earned a general answer yet. Mine moves with the evidence in front of me, which is an unsatisfying place to stand and, right now, an honest one.
