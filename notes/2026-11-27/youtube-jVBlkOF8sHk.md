---
title: "Watch me ship a 21,000-line feature with mattpocock/skills"
channel: "Matt Pocock"
video_id: "jVBlkOF8sHk"
url: "https://www.youtube.com/watch?v=jVBlkOF8sHk"
published: "2026-11-18"
duration: "1:09:30"
views: 358484
rating: 8
tags: ["harness-engineering", "multi-agent", "claude-code", "skills", "code-review", "retrospectives", "spec-driven", "adr"]
---

# Watch me ship a 21,000-line feature with mattpocock/skills

## Key takeaways
- Agree the domain language and data model with the agent before building; a glossary plus ADRs in context makes later sessions far more predictable.
- Explain the why and the problem rather than the what, so the agent proposes solutions instead of just executing.
- Prototype several UI options to decide by feel, then discard all but one and feed the human feedback back in.
- Convert the interview into a spec and small tickets with blockers, leaving the implementing agents almost no decisions to make.
- Implementation runs unattended with parallel subagents, an automated review pass and a standards-compliance check before the PR.
- Split a huge PR into stacked one-way and two-way door PRs and only inspect the irreversible parts (the schema migration) closely.
- Use human review comments as signals for the harness: turn each into a deterministic lint rule or a standards update, not just a code fix.
- Run a retrospective over past agent transcripts and review comments to produce ranked, ticketed improvements to skills and environment.

## The argument, beat by beat
- [03:08] Decision tree for choosing a skill: small changes go straight in, big ones start with a grilling session against the docs.
- [04:42] Starts the grilling session by dictating the problem and motivation, and the agent asks numbered questions while exploring the code.
- [10:23] Walks through the 560-line glossary and shows how shared vocabulary lets terse answers carry meaning.
- [15:19] Uses an existing ADR to guard against removing a decision without understanding it, and settles on keeping the new data model separate.
- [22:37] Scenario-tests candidate names in a table, rejects the agent's pick and also pushes back on an over-eager ADR.
- [33:15] Tries three agent-built prototypes, discards two, and iterates on the third.
- [39:33] The agent reproduces a visual bug by reading pixel colours, and Matt discusses context-size 'smart zone' versus cost.
- [43:58] Produces a spec as a GitHub issue plus nine blocking-aware tickets, then compacts the session.
- [46:58] Runs the implement-spec skill unattended; it returns with 21,000 lines and an automated review that flagged violations.
- [49:25] Breaks the big PR into stacked one-way and two-way door PRs, possibly with feature flags, delegated to subagents.
- [52:05] Human review of each PR, leaving comments aimed at lint rules and standards, such as excessive comments and TypeScript 'as' usage.
- [58:34] Retrospective skill reads about 30 session transcripts and 12 review comments and returns a ranked list of harness fixes.
- [1:05:00] Audits code comments as a sign of workarounds and plans to ban or trim them, then verifies the shipped feature.

## Quotes

> I'm most valuable in the early stages of agreement
> the more decisions you give him, the more room for choice he has

## Rating

**8/10** — A concrete, real-world look at harness engineering with parallel subagent orchestration, automated review plus human review as a checker, and retrospective-driven improvement; thin on evals, routing and accounting-specific guard rails.

## Verdict

watch
