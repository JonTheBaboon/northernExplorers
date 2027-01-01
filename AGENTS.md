# Agent instructions

- Read the repository instructions before starting work.
- Work on dedicated task branches.
- Never push directly to `main` after initial bootstrap.
- Keep changes within the assigned task scope.
- Never expose credentials.
- Never automatically merge pull requests.
- Verify changes before requesting review.
- Report tests performed and known limitations.
- Do not introduce frameworks or major dependencies without an approved implementation plan.

## Shared project context

- Use Swedish in project chats. Write all repository documentation, including README files, wiki pages and templates, in English. Preserve proper names and identifiers.
- Start with [current status](docs/management/PROJECT_STATUS.md) and read the documents relevant to the task from [the project index](README.md).
- Treat chat ideas and examples as proposals. Only the project owner approves design, architecture and policy decisions. Consult the [decision log](docs/management/DECISIONS.md) and flag conflicts.
- When recording a decision, update the affected document and link it from the log. When handing off work, record changed scope, verification and open questions in the relevant task or status file.
- Check the current branch and local changes before editing. Coordinate overlapping work across chats to preserve other contributors' changes.
- Shared workflows live under `.agents/skills/<name>/SKILL.md`. Read the relevant file directly when skill discovery is unavailable.
