---
title: "One small stack, two very different apps"
description: A private meal tracker and a public contractor site run on the same Cloudflare stack. What changed between them was who can reach the app, how much the agents wrote, and how long I waited for a green build.
date:
  created: 2026-12-27
authors:
  - vivek
categories:
  - Platform Engineering
tags:
  - platform-engineering
  - cloudflare
  - ai
  - ci
  - devex
slug: one-small-stack-two-very-different-apps
---

I spend my working days in AWS. Both side projects I shipped this year run on Cloudflare instead.

One is a private app my wife uses to track meals. The other is a public website for a friend's renovation business, with an instant estimate, a lead form and an AI assistant that talks to strangers. They have almost nothing in common except the stack: Workers, a few bindings, and a git push to deploy.

<!-- more -->

At this size the stack costs very little, and there's no server for me to patch. That made the pair worth comparing. The stack stayed the same between them, and everything around it changed: who can reach the app, how much the agents wrote, and how long I waited for a green build. Most of what I learned came from that last one.

## The private app: one good gate

The diet tracker is the easy case, and there's a reason for that. It has two users, and one of them wrote it.

- **Workers** serves the app and its API, as a web app on an iPhone home screen.
- **D1** holds the data.
- **Workers AI** runs the model, inside the same account.
- **Cloudflare Access** sits in front of everything. I wrote no sign-in code.

Access is the part I'd point other platform people at. Last week I wrote that a login isn't the same as access controlled per person. Here the identity check happens before a request reaches my code, so a bug in my code can't skip it.

If I get something wrong in this app, the cost is an annoyed user at dinner. So it needs almost no ceremony.

## The public app: the merge button is the gate

The second app is the opposite on every axis that matters for risk. It's a renovation contractor's public site. Anyone can load it, type into its assistant and ask for a price.

What it's made of:

- **Astro** builds the pages, including 12 city pages and 7 service pages for local search.
- **An instant estimator and a lead form** sit on the home page.
- **An AI assistant** answers questions and runs quotes to turn visitors into leads. Hooking it up to AI voice and a CRM is the part I'm still working on.
- **A `/.well-known/search` endpoint** returns Markdown, backed by Cloudflare AI Search, so AI agents can query the site without scraping its HTML.
- **Terraform** manages the infrastructure, with its state in an R2 bucket.

How changes get in:

- Every pull request gets a preview URL from Workers Builds.
- `main` is protected.
- The content agent works through a GitHub App installed on this one repository. It can open a pull request. It can't merge one.

That last rule is the one I'd keep if I had to drop the rest. The agent is fast and usually right. On a public site, the merge button is where a person says yes, and that's the gate that matters.

## What broke first: I lost track of my own working copy

Agents don't write small commits. Every change came with a lot of lines, mostly added, rarely removed. After a few rounds I couldn't say with confidence what my working copy held, or which of those lines I'd actually read.

At work, a large diff tells me to slow down. Here every diff was large, so the signal stopped meaning anything.

Tests got me back. I had the agents write detailed test cases for each behaviour, and I started trusting the suite over my memory of the diff. If the tests describe what the site should do, I don't need to remember every line that does it.

On Dec 9 I wrote that a generated suite proves less than its green tick suggests. I still think so. Here I used the tests as a map of the code, and I wasn't counting on them to prove it right.

The map worked. It also caused the next problem.

## The 45-minute build

The suite kept growing until every build took about 45 minutes. Most of that time went to the mobile test suites.

On a team, a 45-minute pipeline is a tax everyone pays and nobody owns. On a one-person project with agents it hurts in a narrower way. The agent can open its next pull request in minutes, and I can't review faster than the slowest check. The bottleneck moved from writing code to waiting for proof that it works.

The cause is simple. Agents add tests the way they add code, generously, and nobody deletes any. Each new behaviour picked up desktop and mobile coverage, and the mobile runs are the slow ones.

If you hit the same wall, these are the options worth weighing:

- **Split by when it must run:** a fast check on every pull request, and the full mobile suite on merge to `main` or nightly.
- **Run what the change touches:** a content-only pull request from a content agent doesn't need the estimator's mobile journeys.
- **Shard the mobile runs** across parallel jobs.
- **Delete overlap:** generated cases often check the same thing several times, and the slow suites are where that costs most.

## Guarding an agent that talks to strangers

What surprised me most was the quality of the work. The agents built more, and built it better, than I expected. That makes security harder, because the better the agent, the more of the business it ends up touching.

The quoting agent is the most attractive thing on the site to abuse. It talks to the public, and its job is to collect leads. It has to hold up against:

- Someone talking it into a price or a promise the business wouldn't make.
- Someone using it to reach other customers' details.
- Instructions hidden in a message that try to change what it does.
- Traffic aimed at an endpoint that costs money per call.

The principles I'd hold any public-facing agent to:

- Treat the model's output as untrusted input, the same as anything a visitor types.
- Give it the fewest tools and the narrowest permissions the job allows.
- Test for prompt injection in CI before anything merges.
- Let the agent propose, and have a person or a fixed rule decide.

This is the part I'm still working on. On an agent that talks to the public, I don't expect it to ever be finished.

## What it costs

The contractor site runs for about $20 a month. When I planned it in November, the estimate was about $1,280 CAD for the first year, against about $28,700 for the agency quote I compared it with. So far it's well inside that plan.

## Same stack, different job

The agents wrote most of the code in both apps. My job turned out to be deciding what they could merge, and how long I was willing to wait to know it worked.

## Takeaways

- **Put identity in front of the code,** not inside it, when the platform lets you.
- **Let agents open pull requests.** Keep the merge for a person.
- **Use tests as a map** when agent diffs are too big to hold in your head, and still check that they mean something.
- **Budget build time like any other cost.** A 45-minute suite slows the reviewer, not the agent.
- **Treat a public-facing agent as untrusted input with tools attached.**
