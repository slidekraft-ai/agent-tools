# Layout patterns

Copy and adapt. Each block is one slide.

## Section divider

```markdown
# Part 2: Scaling the System
```

## Key points (default flow)

```markdown
# Core Principles

Security is built in from the start, not added on.

- **Default deny:** reject unless explicitly permitted
- **Least privilege:** grant only what is needed
- **Audit everything:** log actions, not just errors
```

## Comparison (two columns)

```markdown
# [1+1] Monolith vs. Microservices

:::box
**Monolith**

- One deployable unit
- Simple to start
- Scaling is all-or-nothing
:::

:::box-info
**Microservices**

- Independent deploys
- Teams own services
- Network becomes a concern
:::
```

## Text and image

```markdown
# [1+1] The New Dashboard

:::
## What changed

- Live metrics, no refresh
- Alerts grouped by service
- One-click incident timeline
:::

![Screenshot of the new dashboard](images/dashboard.png)
```

## Tall figure with text

Put a tall figure beside the text rather than above it:

```markdown
# [1+1] Our Org Structure

![Org chart of the platform team](images/org-chart.png)

:::
- Three squads, one platform lead
- Squads own their services end to end
- Shared on-call rotation
:::
```

## Figure above a caption

When the figure must sit above the text, give it a width so the text stays visible:

```markdown
# Weekly Active Users

![Line chart of weekly active users](images/wau.png){width=70%}

Growth doubled after the March launch.
```

## Three options

```markdown
# [1+1+1] Three Ways Forward

:::
### :icon[Zap]: Fast

Ship the patch this week. Fixes the symptom only.
:::

:::
### :icon[Scale]: Balanced

Refactor the queue layer over one sprint.
:::

:::
### :icon[Rocket]: Thorough

Re-architect ingestion. One quarter, biggest payoff.
:::
```

## Intro plus details

```markdown
# [3/1+2] Results

Costs fell 30% while reliability improved in every region.

**What changed**

Manual deployments were replaced by an automated pipeline.

**What stayed**

The public API stayed stable throughout the migration.
```

## Key takeaway (centered)

```markdown
<!-- centered -->
# Key Takeaway

> Simplicity scales better than complexity.
```

## Main point with context aside

```markdown
# Why Latency Matters

Every 100 ms of delay cuts conversion by about 1%.

- Users notice delays above 300 ms
- Mobile networks amplify slow backends

::: right-aside
**Source**

Internal A/B tests, 2025, n = 2.1M sessions.
:::
```

## Build-up sequence

```markdown
# How a Request Flows

::: steps-horizontal
**Ingest**

Events arrive from clients.

**Transform**

Cleaned and enriched.

**Serve**

Query-ready in seconds.
:::
```

## Step-by-step reveal

```markdown
# Rollout Plan

::: steps
- **Phase 1:** internal pilot
- **Phase 2:** beta customers
- **Phase 3:** general availability
:::
```

## Callout

```markdown
# Before You Upgrade

Version 3 removes the legacy auth endpoints.

:::box-warning
**Action required:** migrate to OAuth tokens before March 1.
:::
```

## Titled callout

```markdown
# Off-by-One Errors

Loops often run once too often, or once too few.

::: box-warning titled icon
### Common mistake

Using `<=` where the last valid index is `n - 1`.
:::
```

## Numbered steps in a row

```markdown
# [1+1+1] How to Review a Change

::: box numbered accent
**Read** the description and the tests.
:::

::: box numbered accent
**Run** it locally.
:::

::: box numbered accent
**Comment** on what matters.
:::
```

## Process with arrows

Each step appears in turn, indented further than the last. Use 3–5 steps.

```markdown
# Training a Model

:::: steps waterfall arrows
::: box-info numbered accent
**Collect** labeled examples.
:::

::: box-important numbered accent
**Train** on most of them.
:::

::: box-success numbered accent
**Measure** on the rest.
:::
::::
```

## Algorithm

````markdown
# Linear Search

```algorithm
\caption{Linear search}
\Require array $A$, target $x$
\For{$i \gets 1$ \To $|A|$}
  \If{$A[i] = x$}
    \State \Return $i$
  \EndIf
\EndFor
\State \Return not found
```
````

## Algorithm in a titled box, with an aside

The caption becomes the box's title.

````markdown
# Euclid's Algorithm

::: box-info titled
```algorithm
\caption{Greatest common divisor}
\While{$b \neq 0$}
  \State $(a, b) \gets (b, a \bmod b)$
\EndWhile
\State \Return $a$
```
:::

:::: right-aside
::: box titled
### Why it works

Each step keeps the same common divisors.
:::
::::
````

## Formula

```markdown
# Compound Growth

Value after $n$ years at rate $r$:

$$
V = P(1 + r)^n
$$

At 7% a year, money doubles in about 10 years.
```

## Diagram

````markdown
# Deployment Pipeline

```mermaid
graph LR
    A[Commit] --> B[Build]
    B --> C[Test]
    C --> D{Pass?}
    D -->|Yes| E[Deploy]
    D -->|No| F[Notify]
```
````

## Table

```markdown
# Plan Comparison

| Feature | Basic | Pro |
|---------|:-----:|:---:|
| Slides  | Unlimited | Unlimited |
| Live sessions | — | Yes |
| Cloud publishing | — | Yes |
```

## Appendix with anchor

```markdown
# Appendix: Benchmark Details {#benchmarks}

| Region | p50 | p99 |
|--------|----:|----:|
| US     | 28 ms | 90 ms |
| EU     | 31 ms | 104 ms |
```

Link to it from earlier: `Full numbers in [the appendix](#benchmarks).`
