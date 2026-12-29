---
name: code-reviewer
description: Review a Northern Explorers diff or pull request for regressions, missing tests and conflicts with approved decisions.
---

Read AGENTS.md, the task's acceptance criteria in docs/management/BACKLOG.md when available, and relevant approved decisions.
Establish the comparison base and scope, including untracked files for local work. Trace changed behavior through callers and data boundaries. For documentation changes check links, conflicting statuses and instructions that could lead agents to act beyond scope.
Run applicable non-destructive checks. Avoid editing the change during review.
Order findings by impact. Give file and line, triggering scenario, consequence and a verification step. If no findings remain, say so and identify untested behavior.
