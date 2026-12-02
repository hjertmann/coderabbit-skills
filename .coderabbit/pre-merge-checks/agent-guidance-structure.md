---
id: agent-guidance-structure
name: Agent guidance structure
mode: error
---

Pass when the pull request does not change skills, agent guidance,
workflow components, or their manifests. Otherwise require all of these:

- SKILL.md files keep activation, routing, domain context, and workflow
  framing concise.
- Detailed material is loaded through focused references when needed,
  and repeatable deterministic operations use scripts or tools when
  practical.
- Referenced files, scripts, tools, commands, and options exist and
  agree with the repository and current public documentation.
- Changes follow the Agent Skills specification, the AGENTS.md open
  format, and current public guidance for each declared host agent.
- Workflow components consist only of skills and agents; command
  wrappers are not packaged. Native slash or dollar skill invocations
  do not require a commands directory.
- Agents and manifests remain behaviorally aligned with their canonical
  skills.
