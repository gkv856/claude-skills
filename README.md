# Claude Skills

A repository of helpful [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview) skills available for free to use.

Claude Code skills allow you to extend the capabilities of the Claude Code CLI with custom tools, prompts, and workflows.

## Available Skills

### ✍️ Writing & Communication
| Skill | Description |
|-------|-------------|
| [AI to Human Writing Humanizer](./writing-communication/ai-to-human-writing-skill-humanizer) | Detects and removes 24+ AI writing patterns, making text sound natural and human. Based on Wikipedia's "Signs of AI writing" guide. |

### 💼 Career & Job Search
| Skill | Description |
|-------|-------------|
| [Cover Letter Writer](./career-job-search/cover-letter-humanized-writer) | Writes tailored cover letters from job description + resume + company context. Applies humanizer as a final pass. |
| [Resume Tailoring](./career-job-search/resume-tailoring) | Tailors resumes to specific job descriptions using company research, experience discovery interviews, and confidence-scored content matching. |

### 🔬 Research & Analysis
*No skills yet.*

### 📋 Summarization & Extraction
*No skills yet.*

### 💻 Coding & Development
*No skills yet.*

### ⚙️ DevOps & Infrastructure
*No skills yet.*

### 📊 Data & Analytics
*No skills yet.*

### 🔒 Security & Review
*No skills yet.*

### ✏️ Content Creation
*No skills yet.*

### 🎨 Design & UI/UX
*No skills yet.*

### 📖 Storytelling & Narrative
*No skills yet.*

### 🧭 Strategy & Planning
| Skill | Description |
|-------|-------------|
| [Strategic Thinking Frameworks](./strategy-planning/strategic-thinking-frameworks) | 52 decision-making frameworks across 8 categories (Prioritization, Strategy, Creativity, Risk, Teams, etc.). Recommends and applies the right framework(s) for any decision, dilemma, or complex situation. |

### 📣 Marketing & Copywriting
*No skills yet.*

### 💰 Finance & Reporting
*No skills yet.*

### ⚖️ Legal & Compliance
*No skills yet.*

### 🎓 Learning & Education
*No skills yet.*

### 🤔 Decision Making
*No skills yet.*

### 🔄 Automation & Pipelines
*No skills yet.*

### 🧐 Review & Critique
*No skills yet.*

### 🔁 Transformation
*No skills yet.*

---

## How to use this repository

The recommended way to use these skills is to clone this repository and symlink the specific skills you want into your Claude Code skills directory (`~/.claude/skills`).

```bash
# Clone the full skills repository
git clone https://github.com/gkv856/claude-skills.git
cd claude-skills

# Create the Claude Code skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Symlink a specific skill — use the category/skill-name path
ln -s $(pwd)/writing-communication/ai-to-human-writing-skill-humanizer ~/.claude/skills/ai-to-human-writing-skill-humanizer
ln -s $(pwd)/career-job-search/cover-letter-humanized-writer ~/.claude/skills/cover-letter-humanized-writer
ln -s $(pwd)/career-job-search/resume-tailoring ~/.claude/skills/resume-tailoring
```

You can find specific installation and usage instructions in the `README.md` for each individual skill.

## License

This repository and its contents are provided for free use. See individual skill directories for specific licenses (most are MIT).
