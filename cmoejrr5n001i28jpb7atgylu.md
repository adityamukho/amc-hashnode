---
title: "Minigraf: A Spiritual Successor to RecallGraph"
seoTitle: "Minigraf: An Embedded Bi-Temporal Graph Database in Rust"
seoDescription: "Minigraf is an embedded bi-temporal graph database in Rust — Datalog queries, single-file storage, and the valid-time dimension RecallGraph never shipped."
datePublished: 2026-04-25T16:22:00.254Z
cuid: cmoejrr5n001i28jpb7atgylu
slug: minigraf-a-spiritual-successor-to-recallgraph
tags: version-control, rust, graph-database, temporal-databases, datalog

---

It has been about five years since RecallGraph’s [last release](https://github.com/RecallGraph/RecallGraph/releases/tag/v1.0.0). There hasn’t been much activity since then, and I’ve now archived the repository. I’ve also started a new project, [Minigraf](https://github.com/project-minigraf/minigraf), to return to the problem that led me to build RecallGraph: storing a graph’s history and querying its earlier states.

RecallGraph depended on ArangoDB and its Foxx microservice framework. That ecosystem moved on, and the deployment model proved awkward for applications that needed historical graph queries but had little reason to run a separate database service. I also moved on to other work.

The [case for versioned graph databases](https://adityamukho.com/the-case-for-versioned-graph-databases) still holds, though. Relationships change, records get corrected, and sometimes you need to reconstruct what was known before a change. I wanted to revisit that problem with a database that could run inside the application using it.

## What Minigraf does

Minigraf is an embedded graph database written in Rust. It stores data in a single `.graph` file and uses Datalog for queries. You add it as a library and open a database from your application; there’s no separate server to configure.

It supports both transaction time and valid time. Transaction time records when a fact entered the database. Valid time describes when that fact applies in the world. Keeping both lets you correct a record about the past without losing what the database said before the correction.

Datalog’s recursive rules let you follow relationships across multiple hops, and historical queries use the same query language. The data model uses entity–attribute–value facts, familiar from Datomic, with EAVT, AEVT, AVET and VAET indexes supporting different lookup and traversal patterns.

The Rust core can also be used from WebAssembly, Kotlin on Android and Swift on iOS. The browser and mobile bindings share the same database implementation.

## Why I started again

RecallGraph added version tracking through a service running inside ArangoDB. That tied it to the underlying database’s data model, deployment requirements and updates. Users also had to install and configure both ArangoDB and RecallGraph before they could try a historical query.

With Minigraf, version tracking is part of the storage engine. I can design storage and querying together, including how past versions are represented and retrieved. Making it an embedded library also removes the work of running another service. For an application that needs local storage, that makes it much easier to get started.

Valid time was another reason to rewrite it. RecallGraph tracked transaction time, but valid-time support never made it beyond the roadmap. I wanted Minigraf to account for both from the beginning.

Consider an employee who changes teams on 1 March. The database isn’t updated until 5 March. The change takes effect on the 1st, but the system only learns about it on the 5th.

Now suppose you want to know which team the employee belonged to on 3 March. You might want the history as you now know it, including the update recorded on the 5th. Or you might be investigating a report generated on the 3rd and need to know what the database said at that point. Those queries need different answers.

This is the distinction described by Snodgrass and colleagues in [*A Taxonomy of Time in Databases*](https://www.researchgate.net/publication/221212735_A_Taxonomy_of_Time_in_Databases), which I’ve referred to in earlier posts. It affects how updates are stored and how queries select a version. Adding valid time to an existing implementation means revisiting those choices, which was part of the reason for starting Minigraf from scratch.

## Where it could be useful

When I started RecallGraph, I was mainly thinking about audit and compliance. Historical analysis of biological and infrastructure networks was another use for versioned graph data. More recently, I’ve become interested in applications that work offline and in how AI agents manage changing information.

An agent may make a decision using information that later turns out to be wrong. Updating its memory helps with future decisions, but investigating the earlier decision requires the information it had then. If that record has been overwritten, part of the explanation is gone.

A mobile application has a similar problem when someone corrects data entered offline. It needs to record the corrected value, when that value applies, and when the correction was recorded. The original entry may still matter for an audit or for understanding how the mistake happened.

I’ve been exploring the agent use case in [temporal-reasoning](https://github.com/project-minigraf/temporal_reasoning), a related project that uses Minigraf to store structured memory for coding agents such as Claude Code, OpenCode and Codex. It provides a working example of using the database to retain information as an agent learns and makes corrections.

## What happens to RecallGraph

RecallGraph’s repository and documentation remain available, but I won’t be developing it further. The README now directs readers to Minigraf.

If you’re using RecallGraph and would like help planning a move to Minigraf, get in touch. The projects address similar problems, but their data models differ enough that a migration will need some work.

## Trying Minigraf

The code is at [github.com/project-minigraf/minigraf](https://github.com/project-minigraf/minigraf). The [Comparison page](https://github.com/project-minigraf/minigraf/wiki/Comparison) discusses related databases, and the [Use Cases page](https://github.com/project-minigraf/minigraf/wiki/Use-Cases) has more on agent memory, mobile applications and the browser.

If you try it, I’d be interested to hear what you’re building and where you run into problems.

## Update
Minigraf 3.0.0-alpha is out. Read about it [here](https://adityamukho.com/minigraf-3-0-alpha-pre-release-is-out)