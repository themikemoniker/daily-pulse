---
title: "langchain-ai/deepagents deepagents-code==0.2.16"
source: "github"
id: "release:langchain-ai/deepagents:deepagents-code==0.2.16"
url: "https://github.com/langchain-ai/deepagents/releases/tag/deepagents-code%3D%3D0.2.16"
author: "langchain-ai"
published: "2026-11-28T22:44:03Z"
rating: 4
verdict: "skip"
tags: ["deepagents", "release", "guardrails", "ssrf", "mcp", "harness"]
---

# langchain-ai/deepagents deepagents-code==0.2.16

## Summary

A small point release of the deepagents coding agent CLI. It makes MCP approval prompts show the resolved environment variable values and hardens the URL fetch tool against SSRF bypasses by fixing parser inconsistencies, matching hostname encoding and refusing unpinned hosts.

## Rating

**4/10** — Touches harness guard rails in passing (tool approval transparency, SSRF hardening), but it is a minor patch release with no orchestration, eval, routing or maker-checker content.

## Verdict

skip
