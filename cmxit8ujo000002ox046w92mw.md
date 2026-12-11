---
title: "Minigraf 3.0 alpha (pre-release) is out"
seoTitle: "Minigraf 3.0 Alpha – An Embedded Graph Database in Rust"
seoDescription: "Minigraf 3.0 alpha introduces a streaming query engine, a new storage format and improved memory efficiency for embedded bi-temporal graph databases."
datePublished: 2026-12-11T09:55:40.056Z
cuid: cmxit8ujo000002ox046w92mw
slug: minigraf-3-0-alpha-pre-release-is-out
tags: version-control, rust, graph-database, temporal-databases, datalog

---

# What’s new in Minigraf 3.0 alpha

On 8 December, I released [Minigraf 3.0.0-alpha](https://github.com/project-minigraf/minigraf/tree/v3.0.0-alpha), the first preview of the next major version of my embedded, bi-temporal graph database, including, among other things, a new storage file format (v8).

A bug involving just two facts helps explain why I had to change the file format:

Suppose Alice works on two projects. I’d like to record both assignments in one go.

```clojure
(transact [[:alice :project :atlas]
           [:alice :project :orion]])
```

If I now ask Minigraf which projects Alice works on, [v2 can give me just one](https://github.com/project-minigraf/minigraf/issues/371). Which one I get can even depend on the index used to answer the query.

Minigraf stored both facts, but two of its indexes left the value of `:project` out of the key. Since that was the only difference between the two facts, their index keys were identical.

The fix required a new file format (v8) that includes the value in the index keys. [Try the example in the playground](https://minigraf-playground.vercel.app/#q=KHRyYW5zYWN0JTIwJTVCJTVCJTNBYWxpY2UlMjAlM0Fwcm9qZWN0JTIwJTNBYXRsYXMlNUQlMEElMjAlMjAlMjAlMjAlMjAlMjAlMjAlMjAlMjAlMjAlMjAlNUIlM0FhbGljZSUyMCUzQXByb2plY3QlMjAlM0FvcmlvbiU1RCU1RCklMEElMEEocXVlcnklMjAlNUIlM0FmaW5kJTIwJTNGcHJvamVjdCUwQSUyMCUyMCUyMCUyMCUyMCUyMCUyMCUyMCUzQXdoZXJlJTIwJTVCJTNBYWxpY2UlMjAlM0Fwcm9qZWN0JTIwJTNGcHJvamVjdCU1RCUwQSUyMCUyMCUyMCUyMCUyMCUyMCUyMCUyMCUzQW9yZGVyLWJ5JTIwJTVCJTNGcHJvamVjdCU1RCU1RCk=) and you’ll get both projects back. You can also use the new `:order-by` clause to sort them by name.

```clojure
(query [:find ?project
        :where [:alice :project ?project]
        :order-by [?project]])
```

The new format also preserves the previous checkpoint if a crash interrupts the next one. Minigraf now verifies each page’s checksum as it reads it.

## How much of a query has to fit in memory?

I [chose to make Minigraf an embedded database](https://adityamukho.com/minigraf-a-spiritual-successor-to-recallgraph) so you wouldn’t have to run a separate server. That also means Minigraf shares your application’s memory budget. The new Datalog query engine processes rows in batches. A cursor lets you read one batch at a time and stop when you’ve seen enough.

In [one test for the alpha](https://github.com/project-minigraf/minigraf/blob/v3.0.0-alpha/docs/BENCHMARKS.md#performance-envelope-v300-394), scanning the age attribute in a database of 10 million facts returned 1.67 million rows. Reading them in batches of 1,000 took about 7 MiB of memory at peak. Ranking the same people by age took 876 MiB at peak. The window function still holds its entire input in memory.

You can now limit how much working memory a query retains. Large writes to a native database file also run in chunks, so you can write data in one transaction without holding all the facts in memory at once.

The [release notes](https://github.com/project-minigraf/minigraf/releases/tag/v3.0.0-alpha) cover the other additions, including set values, pagination, a fact log for reading the graph’s history, and experimental support for the browser’s Origin Private File System (OPFS).

## Benchmarking

When I [introduced Minigraf on Hacker News](https://news.ycombinator.com/item?id=49963394), [someone asked whether I’d tried the LDBC benchmarks](https://news.ycombinator.com/item?id=49979852). I’m now testing the alpha against workloads from the Financial Benchmark (FinBench) and the Social Network Benchmark (SNB). I’ll write about the results separately.

## Trying the alpha

In a Rust project, you can install the alpha with Cargo.

```sh
cargo add minigraf@=3.0.0-alpha
```

If you’re already using v2, I’d wait for 3.0 final before upgrading. **Test the alpha on a copy.** The first read-write open upgrades the file to v8 automatically. You’ll need the original `.graph` file and any accompanying `.wal` file to [go back to v2](https://project-minigraf.github.io/minigraf-docs/v3.0.0-alpha/upgrading-to-v3/).

If you have a query that uses more memory than you’d expect, I’d be interested in seeing it.