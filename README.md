# pt-claude-skills

A collection of custom [Claude Code skills](https://code.claude.com/docs/en/skills) I've made. Pick a skill below, copy its command, and paste it into a terminal.

## Skills

### explain-simply

Explains code, errors, and diffs in short, plain, beginner-friendly language. [View source](skills/explain-simply/SKILL.md)

```bash
mkdir -p ~/.claude/skills/explain-simply && curl -o ~/.claude/skills/explain-simply/SKILL.md https://raw.githubusercontent.com/patjandra/pt-claude-skills/main/skills/explain-simply/SKILL.md
```

## Get every skill at once

```bash
git clone https://github.com/patjandra/pt-claude-skills.git
cp -r pt-claude-skills/skills/* ~/.claude/skills/
```

No git? [Download the ZIP](https://github.com/patjandra/pt-claude-skills/archive/refs/heads/main.zip), unzip it, and copy the folders inside `skills/` into `~/.claude/skills/`.

## Use a skill

Start a new Claude Code session. Skills load automatically when they're relevant, and you can run one by name: type `/` and the skill's name, e.g. `/explain-simply`.

## Good to know

- **Install for one project only:** use `<your-project>/.claude/skills/` instead of `~/.claude/skills/` in any command.
- **Update:** run the same command again. It overwrites the old copy.

## Add a skill to this repo

1. Create `skills/<skill-name>/SKILL.md`, starting with `name` and `description` frontmatter.
2. Copy an existing skill's section under [Skills](#skills) and change the name, description, and the name in the command.
