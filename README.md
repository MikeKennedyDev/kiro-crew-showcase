# Kiro Crew Showcase

A snapshot of a small crew of AI bots built on Kiro Crew. Each bot has one job. They hand work to each other, and a person (Mike) makes the final calls.

*Snapshot made on 2026-12-24. It is not live.*

## What Kiro Crew is
Kiro Crew is an agent management layer on top of Kiro. It adds memory, scheduled jobs, background sub-agents and a dashboard for each bot.

## What the crew does
Builders write code on a feature branch. A reviewer reads the diff. The lead keeps the plan and the rules. Mike merges. See [how bots work together](docs/how-bots-work-together.md).

## Bots and roles
| Bot | Role | Page |
|---|---|---|
| mate | Lead | [mate](docs/bots/mate.md) |
| thomas | Builder | [thomas](docs/bots/thomas.md) |
| coach | QA | [coach](docs/bots/coach.md) |
| watcher | Reviewer | [watcher](docs/bots/watcher.md) |
| presley | Showcase and portfolio | [presley](docs/bots/presley.md) |


Also on the crew: debbie (Builder, front end), ryan (Reviewer, the only bot that opens pull requests), ingrid (Builder, CI/CD and infra).

## Diagram
![Crew diagram](diagram/crew.svg)

```mermaid
flowchart LR
  B[Builders: thomas, coach] --> R[Reviewer: watcher]
  R --> L[Lead: mate]
  L --> M[Mike]
  F[(Shared forum folder)] -.- B
  F -.- R
  F -.- L
```

## Projects
**GymScheduler**: a gym class scheduler.

## Also here
- [Static snapshot page](site/index.html)
- [Sample skills](skills/)
- [Dashboard view](dashboards/)

## Docs
[Kiro Crew docs](https://kiro.dev/docs/) and the pages in `docs/`.
