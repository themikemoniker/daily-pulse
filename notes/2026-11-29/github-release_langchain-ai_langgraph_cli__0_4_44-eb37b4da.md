---
title: "langchain-ai/langgraph cli==0.4.44: langgraph-cli==0.4.44"
source: "github"
id: "release:langchain-ai/langgraph:cli==0.4.44"
url: "https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.44"
author: "langchain-ai"
published: "2026-11-25T20:52:34Z"
rating: 2
verdict: "skip"
tags: ["langgraph", "cli", "release-notes", "deployment", "byoc"]
---

# langchain-ai/langgraph cli==0.4.44: langgraph-cli==0.4.44

## Summary

A minor patch release of the LangGraph CLI that adds a url field to the deploy list JSON output, stops sending an empty secrets list when updating a deployment, bumps an OpenTelemetry dependency, and lets BYOC data planes be deployed to with just an API key. It is routine release plumbing with no treatment of agent design or evaluation.

## Rating

**2/10** — Routine CLI deployment tooling changelog; only tangentially touches orchestration infrastructure and nothing on evals, routing, maker-checker or accounting guard rails.

## Verdict

skip
