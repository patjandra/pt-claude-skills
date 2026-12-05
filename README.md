# pt-claude-skills

A collection of custom [Claude Code skills](https://code.claude.com/docs/en/skills) I've made. Each skill is a folder in [`skills/`](skills/) with a `SKILL.md` file. Download the ones you want.

## Skills

| Skill | What it does | Download |
| --- | --- | --- |
| [explain-simply](skills/explain-simply/SKILL.md) | Explains code, errors, and diffs in short, plain, beginner-friendly language. | [Copy command](#explain-simply) |

## Install

### Install one skill

Click a skill's **Copy command** link above. It jumps to that skill's command below. Use the copy button at the top right of the code block, then paste it into a terminal.

Each command creates `~/.claude/skills/<skill-name>/` and downloads the skill's `SKILL.md` into it.

#### explain-simply

```bash
mkdir -p ~/.claude/skills/explain-simply && curl -o ~/.claude/skills/explain-simply/SKILL.md https://raw.githubusercontent.com/patjandra/pt-claude-skills/main/skills/explain-simply/SKILL.md
```

### Install all skills

```bash
git clone https://github.com/patjandra/pt-claude-skills.git
cp -r pt-claude-skills/skills/* ~/.claude/skills/
```

No git? [Download the ZIP](https://github.com/patjandra/pt-claude-skills/archive/refs/heads/main.zip), unzip it, and copy the folders inside `skills/` into `~/.claude/skills/`.

### Install for one project only

Use `<your-project>/.claude/skills/` instead of `~/.claude/skills/` in any command above.

## Use a skill

Start a new Claude Code session. Skills load automatically when they're relevant to what you ask. You can also run one by name: type `/` followed by the skill's name, e.g. `/explain-simply`.

## Update

Run the install command again. It overwrites the old copy.

## Add a skill to this repo

1. Create `skills/<skill-name>/SKILL.md`. It starts with `name` and `description` frontmatter, followed by the instructions.
2. Add a row to the [Skills](#skills) table.
3. Add a `#### <skill-name>` heading with its install command under [Install one skill](#install-one-skill). Copy an existing one and change the name in both places.
