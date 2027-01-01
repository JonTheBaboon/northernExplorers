# Starting a topic chat

Use the same project and a revision that includes the project foundation. Start with this prompt and add a line from the table.

> Read AGENTS.md and docs/management/PROJECT_STATUS.md. Follow the links for your area. Reply in Swedish and write repository documentation in English. Keep ideas separate from approved decisions. Assume you have no prior chat history.

| Chat | Opening prompt |
| --- | --- |
| Project Management & AI Strategy | Use $project-manager to summarize progress, dependencies and the next task. |
| Game Vision | Let me describe my idea freely. First ask which moment of play I picture. Hold off on suggestions. |
| Game Design | Use $game-designer to examine a player choice and how to test it. |
| World Building | Help me explore the world and identify which parts of its history are proposals. |
| Art Direction | Help me describe how visuals and sound should support the player experience. |
| Architecture | Use $game-architect to identify the requirements we need before choosing technology. |
| Development | Read the current task and identify the approved scope and how to test the change. |
| QA & Testing | Use $code-reviewer to review a specific change. Explain how to reproduce any issues. |
| AI & Agent Management | Identify recurring tasks that would benefit from a new skill. |

Once we have a concrete idea, try “Use $vision-reviewer to assess the idea against approved design pillars.”

## Switching AI tools

Share README.md, AGENTS.md, docs/ and .agents/skills/ from the same revision. Check that the hidden directory is included and that you can share the material. Exclude local settings and secrets.

If the tool lacks support for $ commands, attach the relevant SKILL.md and ask the tool to follow it. Include the relevant documents if the tool lacks file access. Test the handoff by asking for the current phase, one approved working practice and one open technical choice with file references.
