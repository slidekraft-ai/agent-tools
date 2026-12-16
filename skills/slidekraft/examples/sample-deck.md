---
title: Caching for Fast Web Apps
subtitle: Where to cache, what to cache, and when to stop
author: Platform Team
extra: Engineering All-Hands
notes: Welcome. Ask who has debugged a stale cache this quarter.
color: sky
title_bg: radial-gradient(#0ea5e92e, #0ea5e900)
divider_bg: images/divider-bg.svg
---

# Part 1: Why Cache

---

# The Cost of Slow Pages

Users leave when pages are slow, and slow pages cost money.

- Delays above 300 ms are noticeable
- Each extra 100 ms cuts conversion about 1%
- Most latency comes from repeated work

Note: Pause here and ask for a recent slow-page example from the audience.

---

<!-- centered -->
# Key Idea

> The fastest request is the one you never make.

---

# Part 2: Where to Cache

---

# [1+1+1] Three Layers

:::
### :icon[Globe]: Edge

CDN caches static assets close to users.
:::

:::
### :icon[Layers]: Application

In-memory cache for hot, computed data.
:::

:::
### :icon[Database]: Database

Query cache and read replicas.
:::

---

# Request Path

```mermaid
graph LR
    U[User] --> E[Edge]
    E -->|miss| A[App cache]
    A -->|miss| D[(Database)]
```

Note: Walk the path left to right; each miss costs roughly ten times more.

---

# [2+1] Hit Ratio

:::
## What to measure

- Hit ratio per layer
- Latency on hit vs. miss
- Eviction rate
:::

$$
\text{hit ratio} = \frac{\text{hits}}{\text{hits} + \text{misses}}
$$

---

# Reading Through a Cache

```algorithm
\caption{Read-through lookup}
\If{$key \in cache$}
  \State \Return $cache[key]$
\EndIf
\State $value \gets$ \Call{Load}{$key$}
\State $cache[key] \gets value$ \Comment{with a TTL}
\State \Return $value$
```

---

# Part 3: Pitfalls

---

# Invalidation

::: steps
**Stale reads** — users see old data after a write.

**Thundering herd** — many misses at once overload the origin.

**Unbounded growth** — memory fills with cold keys.
:::

::: right-aside
**Rule of thumb**

Set a TTL on everything. Details in [the appendix](#ttl).
:::

---

# Before You Add a Cache

::: box-warning titled icon
### Measure first

Caching a fast query adds complexity without benefit.
:::

- Profile the slow path
- Cache the result, not the inputs
- Plan invalidation up front

---

# Rolling It Out

:::: steps waterfall arrows
::: box numbered accent
**Profile** the slow path.
:::

::: box numbered accent
**Cache** behind a flag.
:::

::: box numbered accent
**Compare** hit ratio and latency.
:::
::::

---

# Appendix: TTL Guidelines {#ttl}

| Data | Suggested TTL |
|------|--------------:|
| Static assets | 1 year (versioned) |
| Product pages | 5 minutes |
| User sessions | 30 minutes |
| Prices | 30 seconds |
