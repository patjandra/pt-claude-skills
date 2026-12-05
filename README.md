# pt-claude-skills

A collection of custom [Claude Code skills](https://code.claude.com/docs/en/skills) I've made. Each skill is a folder in [`skills/`](skills/) with a `SKILL.md` file. Download the ones you want.

## Skills

| Skill | What it does |
| --- | --- |
| [explain-simply](skills/explain-simply/SKILL.md) | Explains code, errors, and diffs in short, plain, beginner-friendly language. |

## Install

### Option 1: Download one skill

Run this in a terminal (replace `explain-simply` with the skill you want):

```bash
mkdir -p ~/.claude/skills/explain-simply
curl -o ~/.claude/skills/explain-simply/SKILL.md \
  https://raw.githubusercontent.com/patjandra/pt-claude-skills/main/skills/explain-simply/SKILL.md
```

### Option 2: Download all skills

```bash
git clone https://github.com/patjandra/pt-claude-skills.git
cp -r pt-claude-skills/skills/* ~/.claude/skills/
```

No git? [Download the ZIP](https://github.com/patjandra/pt-claude-skills/archive/refs/heads/main.zip), unzip it, and copy the folders inside `skills/` into `~/.claude/skills/`.

### Use it

Start a new Claude Code session. Skills load automatically when they're relevant, and you can also run one by name, e.g. `/explain-simply`.

To install a skill for one project only, use `<your-project>/.claude/skills/` instead of `~/.claude/skills/`.

## Update

Run the install command again. It overwrites the old copy.
