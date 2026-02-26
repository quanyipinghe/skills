# Skills

A collection of open-source [Agent Skills](https://agentskills.io) for AI-powered coding assistants. Compatible with Claude Code, Cursor, VS Code, Gemini CLI, and other tools that support the Agent Skills standard.

## Available Skills

| Skill | Description |
|-------|-------------|
| [flutter-debug](./flutter-debug/) | Systematic debugging for Flutter/Dart mobile development — covers widget errors, state management, build failures, platform-specific issues, performance, and more. |

## Usage

### Install via Claude Code

```bash
# Add as a plugin
/plugin add quanyipinghe/skills
```

### Manual Installation

Clone this repo and symlink the skill you need into your project:

```bash
git clone https://github.com/quanyipinghe/skills.git

# In your project directory
mkdir -p .claude/skills
ln -s /path/to/skills/flutter-debug .claude/skills/flutter-debug
```

### Personal (Global) Installation

Place skills in your home directory to make them available across all projects:

```bash
mkdir -p ~/.claude/skills
ln -s /path/to/skills/flutter-debug ~/.claude/skills/flutter-debug
```

## Skill Format

Each skill is a directory containing a `SKILL.md` file with YAML frontmatter and Markdown body:

```
skill-name/
└── SKILL.md
```

The `SKILL.md` follows the [Agent Skills specification](https://agentskills.io/specification):

```yaml
---
name: skill-name
description: "When and how to use this skill."
---

# Skill Title

Instructions for the AI agent...
```

## Contributing

Contributions are welcome. To add a new skill:

1. Create a directory named after your skill (lowercase, hyphens only)
2. Add a `SKILL.md` with proper frontmatter (`name` must match the directory name)
3. Keep the skill under 500 lines — move detailed references to separate files if needed
4. Submit a pull request

## License

MIT
