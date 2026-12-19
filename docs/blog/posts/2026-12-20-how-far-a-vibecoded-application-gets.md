---
title: "How far a vibecoded application actually gets"
description: It reaches production. The useful question is which production, because the cost of everything that isn't features scales with how much damage the thing can do.
date:
  created: 2026-12-20
authors:
  - vivek
categories:
  - Platform Engineering
tags:
  - platform-engineering
  - ai
  - production
  - devex
slug: how-far-a-vibecoded-application-gets
---

The usual version of this argument is that AI-built applications get to a convincing demo and fall over on the way to production. I don't think that's right, and the evidence is in my own estate: we run applications that were built this way, and they work.

<!-- more -->

So the question isn't whether it reaches production. It's which production it reaches, and what the difference costs.

I want to be straight about something first. People building this way are solving real problems, usually faster than a conventionally staffed project would have. An internal tool that exists this month is worth more than a better one that was never scheduled. Nothing below is an argument that generated code is poor, because in my experience that isn't the problem. The problem is that most of production isn't code anyone writes to make a feature work.

## 1. The ones that made it

The applications in my estate that came from this route are internal tools and backends sitting behind a website. They're used, they're useful, and nobody has a complaint about them.

That's worth sitting with, because it's the opposite of the sneering version of this story. Someone needed a thing, built it quickly, and it landed. The demo wasn't a trick.

It's also no accident that those are the two categories. Both have a small number of known users and a bounded consequence if something goes wrong on a Tuesday, which is the actual reason they made the journey cheaply.

!!! example "What we actually run"

    Internal tools, and backends integrated with a website. Built quickly, in production, fine.

    Nobody held a design review for those, and I don't think one was needed. The database was decided by whatever generated the scaffold, which is a separate thing I've written about.

## 2. The demo and the service are different products

Here's the distinction I'd want a reader to take away. A demo is a proof that the feature can work. A service is a commitment that it will keep working while things change around it.

| What the demo proves | What a service also needs |
|---|---|
| The feature works on the happy path | It behaves when the happy path breaks |
| One user, now | Many users, over months, with real data |
| Data you typed in to show it | Data you have to migrate when the shape changes |
| It ran on this machine | It runs after a dependency update, a certificate renewal, a restart |
| You can see the result | Someone can see the result at 3am without you |
| You know who should use it | Something enforces who can |

Nothing in the right-hand column is hard in the sense of clever. It's unglamorous and endless, and none of it is visible while you're looking at a working demo. The demo is genuine. It's genuinely not the same artefact.

## 3. The thing you can't see from the demo is the second year

The cost people underestimate isn't the first deploy. It's everything the application accumulates after it works.

Schemas change, and now there's data in the old shape that has to move. A dependency has a security advisory, and somebody has to know which version this thing is pinned to and whether bumping it breaks anything. Someone leaves the team and their access should go with them. An upstream API starts returning errors it never returned during the build, and nothing is watching for it. The certificate expires.

An application built in an afternoon has none of that written down, because none of it came up in the afternoon. That isn't a flaw in how it was built — speed comes from skipping the work that only matters later, and later eventually arrives.

!!! example "Where I'd put the question"

    Not "is this code good". The question I'd ask of anything arriving on the platform is: what happens to this in eighteen months when the person who built it has moved on and a dependency needs updating.

    For a lot of what we run, including things built the traditional way, the honest answer is "we'd work it out then". That's survivable for an internal tool. It isn't for something customer-facing.

## 4. If I had to name the one that catches people out

People expect the hard part to be scale or performance. In my experience it rarely is, because most internal applications never see enough traffic for that to matter. The one I'd name is access control, because it's the requirement that looks finished when it isn't.

A generated application usually has a login. That feels like the box is ticked. But "there is a login" and "access is controlled" are different claims, and the distance between them is where the trouble sits:

- Can two different users see each other's records, or does every signed-in user see everything?
- When someone leaves the company, does their access go with them, or does it depend on somebody remembering this application exists?
- If you were asked who viewed a particular record last month, could you answer?

None of those questions come up while you're building, because while you're building there's one user and it's you. They come up later, usually because somebody asks a question in an audit or because a person saw something they shouldn't have. And unlike a performance problem, this kind doesn't announce itself — nothing gets slow, nothing goes red.

That's what makes it the one I'd check first. A missing backup is obvious once you look for it. Access that's merely plausible looks exactly like access that's correct.

!!! example "What I'd ask of anything arriving on the platform"

    Not whether it has authentication. Whether access is tied to the person's account, so that removing the person removes the access.

    If the answer is a shared password or a list of users inside the application, that isn't a security objection so much as a maintenance one: it will be wrong eventually, and nobody will notice when it becomes wrong.

## 5. Blast radius sets the bill

If I had to compress this into one rule, it's that the gap between a working application and a production service isn't a fixed cost. It scales with how much damage the thing can do.

| Where it sits | What the missing production work costs you |
|---|---|
| Internal tool, few users, no sensitive data | Little. Fix it when it breaks; people wait |
| Backend behind a website, no payments or personal data | Moderate. Needs monitoring and a restore story |
| Customer-facing, handling money or personal data | The missing work is the job. Auth, audit, failure modes and someone on call aren't optional |

Read down that table and the pattern in my own estate explains itself. Vibecoded applications reached production here in the rows where the missing work is cheap. I'd be much more careful in the bottom row, and I don't think that caution is about the tooling at all — I'd apply it to anything built in a hurry by anyone.

That's the part I think gets lost in the argument. The limit isn't the quality of what gets generated. It's that the further down that table you go, the smaller the proportion of the work is features, so the less of the job generating features actually does.

## 6. It arrives as a deploy request, with the decisions already made

The platform-team view of this is specific. We don't see the build. We see a request to deploy something that already exists, with its database chosen, its secrets handled some way, its configuration shaped however it was shaped.

By then the useful conversations have all happened without us. That isn't a complaint about the people who built it — they were solving their problem and we weren't in the room. It's an observation about where a platform team has leverage, which is before the thing exists, not after.

Which means the answer can't be a review gate at the end. A gate at that point is expensive for everyone: it blocks something that already works, it asks for changes that are now rewrites, and it teaches people that bringing you something early is how you get slowed down.

## 7. What I'd rather do than block it

The move I believe in is to make the unglamorous parts available rather than mandatory, and easier to take than to skip.

If deploying through the platform gives you logging, a backup that's been restored at least once, access control that follows the person's account, secret handling you didn't have to invent, and a dependency update path, then the fast build gets the boring half for free. Nobody has to be persuaded of anything. The path is just better than the alternative.

That's the same argument I've made about golden paths generally, and it applies more here, not less. A build that happened in an afternoon has no appetite for a process that takes a week. It will, however, take infrastructure that costs it nothing.

!!! example "Where I'd spend the effort"

    On making the deployment route carry the production requirements by default, so the question "did anyone set up monitoring" stops being a question.

    And on the bottom row of that table: for anything customer-facing or holding personal data, I'd want the production work treated as part of the build rather than something to add once it works.

## Takeaways

- **It reaches production.** We run applications built this way — internal tools and website backends — and they're fine.
- **A demo and a service are different products.** The demo proves the feature; the service commits to it continuing to work.
- **The invisible cost is the second year,** not the first deploy: migrations, dependency updates, access that should have been removed, failures nobody is watching for.
- **Access control is the requirement that looks finished when it isn't.** A login is not the same as access tied to a person's account.
- **Blast radius sets the bill.** Cheap for an internal tool, unavoidable for anything holding money or personal data.
- **Platform teams see it too late,** as a deploy request with the decisions made, so a gate at the end is the wrong instrument.
- **Make the boring parts free rather than required.** A fast build will accept infrastructure it doesn't have to think about.

What I can't tell you is where this goes next, because the limit I've described is about the shape of production work rather than the capability of the tooling. If more of that right-hand column starts arriving in the generated output, the answer changes, and I'd rather revisit it then than guess now.
