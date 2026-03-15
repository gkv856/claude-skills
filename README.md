# Claude Skills

A repository of helpful [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview) skills available for free to use.

Claude Code skills allow you to extend the capabilities of the Claude Code CLI with custom tools, prompts, and workflows.

## Available Skills

### ✍️ [AI to Human Writing Skill Humanizer](./ai-to-human-writing-skill-humanizer)
A skill that helps you detect and remove signs of AI-generated writing from text, making it sound more natural and human. Based on Wikipedia's comprehensive "Signs of AI writing" guide.

> **To install:** Follow the instructions in the [skill's README](./ai-to-human-writing-skill-humanizer/README.md).

---

## How to use this repository

The recommended way to use these skills is to clone this repository and symlink the specific skills you want into your Claude Code skills directory (`~/.claude/skills`).

```bash
# Clone the full skills repository
git clone https://github.com/gkv856/claude-skills.git
cd claude-skills

# Create the Claude Code skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Symlink a specific skill (example)
ln -s $(pwd)/ai-to-human-writing-skill-humanizer ~/.claude/skills/
```

You can find specific installation and usage instructions in the `README.md` for each individual skill.

## License

This repository and its contents are provided for free use. See individual skill directories for specific licenses (most are MIT).
