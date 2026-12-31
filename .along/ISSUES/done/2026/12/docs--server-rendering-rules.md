---
protocol: along
protocol_version: "4.9.1"
slug: server-rendering-rules
type: docs
status: done
completed: 2026-12-31
priority: medium
created: 2026-12-31
updated: 2026-12-31
agent: claude-code
tags: []
blocked_by: []
related: []
plan_status: approved
---

# Rules for server rendering (SSR)

No document said that one bus must not serve several clients of a process.

## Requirements
- REQ-1: `docs/topic--04-advanced-patterns.md` MUST describe the lifetime of a bus.
- REQ-2: `AGENTS.md` MUST list the shared bus among the common pitfalls.

## Acceptance Criteria
- [x] The documents say it, links work, nothing refers to a particular application
- [x] No code changes, so there are no tests
