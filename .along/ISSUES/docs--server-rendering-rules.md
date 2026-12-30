---
protocol: along
protocol_version: "4.9.1"
slug: server-rendering-rules
type: docs
status: in-progress
priority: medium
created: 2026-12-31
updated: 2026-12-31
agent: claude-code
tags: []
blocked_by: []
related: []
---

# Rules for server rendering (SSR)

A server process renders pages for many visitors. A bus shared by the process would deliver messages of one visitor to
another; no document said so.

## Requirements
- REQ-1: `docs/topic--04-advanced-patterns.md` MUST describe one bus per render on the server and one bus in the browser, with an example.
- REQ-2: `AGENTS.md` MUST list the shared bus among the common pitfalls.

## Acceptance Criteria
- [x] Both documents say it, links work
- [x] No code changes, so there are no tests
