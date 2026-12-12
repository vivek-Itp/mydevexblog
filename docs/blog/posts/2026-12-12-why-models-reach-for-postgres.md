---
title: "Why a coding assistant hands you Postgres"
description: Ask for a prototype and you get SQLite. Ask for something deployable and you get Postgres, every time. The reasons are real, but none of them are about your workload.
date:
  created: 2026-12-12
authors:
  - vivek
categories:
  - Tooling
tags:
  - tooling
  - databases
  - platform-engineering
  - ai
slug: why-models-reach-for-postgres
---

Ask a coding assistant to scaffold something small and you'll usually get SQLite. Ask for something that looks like a service and you get Postgres. Not sometimes. Near enough every time, whichever assistant you use.

<!-- more -->

I wanted to know why, because defaults that consistent aren't an accident, and because on a platform team you end up living with whatever the defaults were. The reasons turn out to be solid. None of them are about my workload, my data or my team, and that gap is the interesting part.

## 1. The split happens at "does this need a server"

There isn't one default. There are two, and the line between them is clear.

| What you asked for | What you get | Why |
|---|---|---|
| A prototype, a script, a local tool | SQLite | One file, no server, nothing to install, safe to throw away |
| Something with users, deployed, multiple processes | Postgres | Concurrent writers, network access, a real production story |

SQLite is the right answer for the first row and I don't think anyone should argue with it. One process writing to one file on one machine needs nothing more, and skipping the database setup step is a genuine saving when you're trying to see whether an idea works at all.

So the question isn't why models like Postgres. It's why Postgres specifically, the moment the thing stops being a toy. That's where the default starts to matter, because that's the one you deploy.

!!! example "Where this has already happened to us"

    We have applications that were built this way and run on Postgres — internal tools, and backends sitting behind a website. Nobody held a meeting about the database for those.

    The first row never reaches a platform team; nobody asks us to run a SQLite file on a laptop. The second row arrives as a request to deploy something whose database is already decided, which by then means an existing schema and a connection string.

## 2. It's what the model has seen most

The simplest explanation is the biggest one. In the Stack Overflow 2025 developer survey, Postgres was used by 55.6% of all respondents and 58.2% of professional developers, against 40.5% for MySQL, 37.5% for SQLite and 30.1% for SQL Server. That was 26,083 responses on that question.

Add decades of public schemas, migrations, queries and tutorials in open repositories, plus documentation anyone can read, and Postgres is simply the thing most represented in what a model learned from. A default built that way is a popularity reading, not an assessment.

That isn't a criticism — I'd pick the most widely used one too for a stranger whose requirements I couldn't see. But it tells you what the suggestion is worth: it's what usually works, for people in general.

## 3. The licensing part nobody mentions

This is the reason I found most interesting, and I hadn't thought about it before I went looking.

Generated code is code somebody is going to ship. Look at where the main open-source databases have moved on licensing over the last few years and only one of them is uncomplicated.

| Database | Licence position |
|---|---|
| Postgres | Permissive, in the MIT and BSD family, compatible with nearly everything |
| MySQL | GPLv2 for the community edition, plus a commercial licence from Oracle if you embed it in a proprietary product |
| MongoDB | Left AGPL for the SSPL in 2018; the Open Source Initiative has never approved the SSPL |
| Redis | Left BSD in 2024 for RSALv2 and SSPL, then added AGPLv3 as an option in Redis 8 in 2025 |

Postgres is the only row with no asterisk attached. Suggest it and there is nothing to warn anyone about.

There's a structural reason for that. Each of those relicensings was possible because a single company holds the copyright, and a copyright holder can change the terms. Postgres has no such owner, so nobody is in a position to. That's a different kind of safety from a licence you happen to like today.

!!! example "Where this lands on a platform team"

    Licensing is one of those things nobody asks about until procurement or a security review asks about it, and then it's urgent and the code was written months ago.

    A default that never raises the question is worth something. I'd rather not discover a licence constraint at the point where the answer is to rewrite a data layer.

## 4. One engine covers more of the scaffold

The other real reason is that Postgres now absorbs jobs that used to mean running another service.

With pgvector you can store embeddings, index them and run similarity search inside the same database holding your application data, and filter those results with ordinary SQL conditions. Full-text search is already there. Queue patterns are commonly done in-table. For something being generated in one shot, that matters a lot: one engine, one connection, one backup story, instead of three services in a compose file.

The honest version of this comes with a ceiling. Vector search in Postgres starts to degrade past roughly ten million vectors without extra tooling, and HNSW indexes want a lot of memory. So it's the sensible place to start and not automatically the place you finish. A scaffold won't tell you where that line is, because a scaffold doesn't know how much data you're going to have.

## 5. A default is not a recommendation

Everything above is a decent reason to suggest Postgres to a stranger. None of it is a reason to accept it without thinking, because of what the suggestion couldn't take into account.

It didn't know the shape of your data. It didn't know whether your team has ever run Postgres, or who gets paged when it stops. It didn't know what your organisation already pays for, already has expertise in, or already has a managed offering for. And it won't tell you whether you're the common case its answer was built for or the exception where that answer is wrong.

!!! example "What I'd want answered before it lands on a platform"

    Not "is Postgres good". It's good. The questions are who runs it, where backups go, who tests a restore, what the upgrade path looks like, and what happens to connection counts when the service scales out.

    None of those are in the scaffold, and all of them are the actual cost of the decision.

## 6. The default yields the moment you say something

Before the criticism, the most useful thing I can tell you about this default is that it isn't a fight.

Where we've asked for MySQL, we got MySQL. The assistant didn't argue, didn't steer us back, didn't quietly leave Postgres in a config file somewhere. I should be honest that I haven't sat down and tested this properly across tools — it's an observation from work rather than an experiment — but it matches what I'd expect from how these defaults work.

Which reframes the whole thing. Postgres isn't being imposed on anyone. It's what you get when nobody states a preference, and mostly nobody does, because when the scaffold is generated the database feels like a detail rather than a decision. The tooling isn't overriding your standards, it's filling a silence — which is a far easier problem than fighting a tool.

!!! example "What we actually see"

    Almost everything built this way lands on Postgres by default. When we've insisted on MySQL, it went to MySQL without resistance.

    So I don't read this as the tooling making decisions for us. I read it as nobody having made one.

## 7. Defaults accumulate into decisions nobody made

Here's the part that's a platform problem rather than a tooling one.

One scaffold choosing Postgres is nothing. Thirty of them, over a year, is a standard. Your estate converges on a database because that's what the tooling emitted, and nobody ever held a conversation about it, wrote it down, or worked out what supporting it properly costs.

Converging on Postgres might well be the right outcome. That isn't my worry. My worry is arriving there by drift, because drift gives you the obligations without the preparation: no agreed version, no agreed extensions, no pooling story, no restore drill, and a different set of assumptions in every repository.

If the tooling is going to push every new service towards the same database anyway, the useful move is to get in front of it. Make it a deliberate golden path, with the version pinned, the extensions decided, backups and restores proven, and connection pooling handled once. Then the generated scaffold lands on something real instead of inventing its own answer.

And since the default yields to a stated preference, the other half of the job is making sure the preference is stated. If you want a particular database, or a particular version of it, that belongs somewhere a developer will put it in front of the assistant before the scaffold exists — not in a wiki page somebody reads afterwards. I've argued before that golden paths only work when they're the easiest route. This is a case where the tooling is already walking people down a route, and all that's missing is the paving and a signpost.

## Takeaways

- **There are two defaults, not one.** SQLite for a local prototype, Postgres as soon as something needs a server. Only the second one reaches production.
- **The Postgres default is a popularity reading.** It was the most-used database in the 2025 Stack Overflow survey, and public code and docs reflect that.
- **Licensing is the quiet reason.** Postgres is permissive with no single copyright owner who could change the terms, and the main alternatives have all moved the other way.
- **One engine covers more of a scaffold,** vectors and full-text search included, with a real ceiling worth knowing about.
- **A default can't have weighed your situation.** Data shape, operational skills, existing estate, who carries the pager — none of it was visible.
- **The default yields.** Ask for something else and you get it. Postgres is what fills a silence, not something imposed.
- **Drift becomes a standard.** If the tooling is going to standardise your estate on one database, pave the path deliberately instead of finding out later.

What I don't know is how long this stays true. The reasons behind the default are mostly about yesterday's corpus and today's licences, and both of those can move.
