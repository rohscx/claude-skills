# claude-skills

A collection of reusable [Claude Code](https://claude.com/claude-code) skills.

Each skill lives in its own directory containing a `SKILL.md` with YAML frontmatter (`name`, `description`) followed by the skill instructions.

## Installation

Copy a skill directory into your Claude Code skills folder:

```bash
# Personal skills (available in every project)
cp -R <skill-name> ~/.claude/skills/

# Or project-scoped skills
cp -R <skill-name> <your-repo>/.claude/skills/
```

## Skills

| Skill | Description |
|-------|-------------|
| [codex-review](codex-review/SKILL.md) | Ask Codex CLI (gpt-5.5) for an independent code review of uncommitted changes, a branch diff, a commit, or a specific implementation. |
| [codex-delegate](codex-delegate/SKILL.md) | Delegate token-expensive grunt work to Codex CLI (ChatGPT) as a subagent — Claude writes the spec, reviews the output, and iterates until it meets the bar. |
