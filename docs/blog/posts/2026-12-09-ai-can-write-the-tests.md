---
title: "AI can write the tests. Someone still has to vouch for them"
description: Generated tests take real work off people. What nobody has answered is what happens when generated code is checked by generated tests, and who is left outside that loop to say it is fine.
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

People keep asking me how much of QA the tooling can take over. I don't think that's the interesting question. Producing tests was never the hard part of testing. The hard part is that a passing test is supposed to mean something, and that meaning depends entirely on what's behind it.

<!-- more -->

What teams are doing today is useful and I don't want to talk it down. They use AI to produce test cases from a requirement or a diff. Some drive a browser with it, so a described journey actually runs against the UI. Some use it to build the automation tooling itself, so the tests then run without anyone sitting there. That's real work taken off people, and anyone who says otherwise hasn't watched how much of a tester's week went on writing and rewriting scripts.

Then you get to reliability, and that's where I stop being comfortable.

## 1. What the tooling actually takes over

The three parts carry different risk, so they're worth separating.

| What it does | What that replaces | How it goes wrong quietly |
|---|---|---|
| Generates test cases from a requirement or a diff | Someone sitting down to list the cases | Cases that look thorough and all check the same thing |
| Drives a browser through a described journey | Hand-written UI automation | A run that passes because it never got to the step that mattered |
| Builds the automation tooling itself | Framework and harness work | A harness that reports success for the wrong reason |

The middle column is where the saving is. The right-hand column is why somebody still has to read the results properly.

A test that doesn't exist tells you nothing, and you know that. A test that exists, goes green and checks the wrong thing tells you something false, and it looks like you did the work. That second case costs more than having no test at all, and generating tests in bulk produces more of them.

!!! example "What this looks like on my side"

    What I see used: AI-assisted test case creation, browser-driven testing from described journeys, and in some cases the automation tooling itself built with AI so runs happen unattended.

    All of that works. Reliability is the part that isn't settled, and it comes up every single time the subject does — raised by the people using it, not by anyone standing outside and sneering.

## 2. The loop nobody has closed

This is the bit I actually think about.

If the code was generated and the tests for that code were generated too, then the thing doing the work and the thing checking it came from the same place. A green pipeline at the end of that isn't an independent check. The tests and the code agree, which is not the same as either of them being right.

```mermaid
flowchart LR
    A[Requirement] --> B[Code generated]
    A --> C[Tests generated]
    B --> D[Tests run green]
    C --> D
    D --> E{Did anything<br/>independent check it?}
    E -->|no| F[The tests only<br/>agree with the code]
    E -->|yes| G[You have<br/>something to go on]
    style F fill:#fff3e0,stroke:#e65100
    style G fill:#e8f5e9,stroke:#2e7d32
```

I'm not saying generated code is bad, or that generated tests are bad. I use both. I'm saying a passing suite used to carry an assumption with it: that somebody reasoned about the test and somebody reasoned about the implementation, usually two people who were wrong about different things. When the two disagreed, you learned something. Take that apart and a green run tells you the two halves match, nothing more.

So if you ask me how far a person can trust this today, my answer is that it doesn't replace looking, and the looking hasn't reduced nearly as much as the typing has.

!!! example "Why I frame it this way"

    My worry isn't whether a generated test can find a bug. It's the combination — code written by a model, tests for it written by a model, and a person asked how much to trust what comes out.

    I don't have a clean answer to that, and I'd rather say so than pretend the tooling has sorted it out. As far as I can tell, trust right now is case by case. Nobody has earned a general answer yet, me included.

## 3. What still works

The structural answer isn't satisfying, so here's the practical one. It's an old habit.

A test earns trust when it fails at the right moment. Existing isn't enough, passing isn't enough, and reading well is definitely not enough. The way to find out whether a test checks what it says is to break the code on purpose and watch it go red. I've made the same point about alerts: you don't trust one until you've made it fire. This matters more with generated tests, not less, because the usual reassurance — somebody thought about this hard enough to write it down — isn't there any more.

That's a cheap thing to do. Take a generated test you're relying on, change the code it covers, and check that it fails. If it stays green, you've learned far more than the pass ever told you.

It doesn't scale to every test and I won't pretend otherwise. It scales to the ones you'd be upset to be wrong about, and that list is short.

!!! example "Where I would spend the review effort"

    Not evenly. On the few paths where being wrong is expensive, and on whether the generated cases are genuinely different from each other or five versions of one check.

    Test count is the easiest number to push up and the easiest to be fooled by.

## 4. The headcount didn't move. The work did

On my projects the number of QA people hasn't changed. What they do with the week has changed a lot, and that's the honest version of this story rather than the one the discussion usually jumps to.

| Less of this | More of this |
|---|---|
| Writing and rewriting test scripts by hand | Deciding what is worth testing at all |
| Mechanical regression passes | Working out which risks matter for this release |
| Building harness plumbing | Reviewing generated tests properly |
| | Exploratory testing, where the value was never in the script |
| | Being the person who speaks for the user |

The right-hand column is harder work than the left, and much less automatable. Listing cases is pattern work. Deciding that a particular failure would be unacceptable to a particular user is not, and nothing generates that for you.

The other thing worth saying: the people most likely to catch a bad generated test are testers, because doubting a green test is the habit the job builds. Using generated tests as a reason to need fewer of them has it backwards.

!!! example "What changed for the people doing it"

    Nobody left. The week just looks different — less time producing tests, more time deciding what matters and checking whether what got produced actually covers it.

    That's a change in the work, not a reduction in it, and it leans on judgement. That was always the valuable part, and the part we gave people the least time for.

## Takeaways

- **Producing tests is the easy part.** Generated cases, browser-driven runs and generated harnesses all take real effort off people.
- **Reliability is the question, not a footnote.** A green test checking the wrong thing costs more than no test, and bulk generation makes more of them.
- **Generated code checked by generated tests only tells you the two agree.** The independence that gave a passing suite its meaning is what's at risk.
- **Break the code and watch the test fail.** Do it for the paths you'd hate to be wrong about.
- **Be suspicious of test counts.** Five versions of one check isn't coverage.
- **The role leans further into judgement.** Writing scripts shrinks; deciding what matters, reviewing generated tests and speaking for the user grow.

Where the trust line should sit, I can't tell you, because I don't think anyone has earned a general answer to that yet. Mine moves with whatever evidence is in front of me.
