# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A collection of reusable Claude Code skills — prompt-based workflows users install by symlinking skill directories into `~/.claude/skills/`. No build system, test suite, or compilation involved. All skill logic lives in `SKILL.md` files.

## Installation Pattern

Users install skills by symlinking:

```bash
ln -s /path/to/repo/category/skill-name ~/.claude/skills/skill-name
```

## Skill Structure

Each skill lives inside a category folder:

```
category/
└── skill-name/
    ├── SKILL.md    # The skill prompt/workflow (required)
    └── README.md   # Installation instructions and usage examples (optional)
```

`SKILL.md` is the core artifact — it defines the trigger, steps, tools required, and behavior of the skill.

## Category Structure

Skills are organized into the following categories:

### Writing & Communication
`writing-communication/`
- **ai-to-human-writing-skill-humanizer** — Detects and removes 24+ AI writing patterns using Wikipedia's "Signs of AI writing" guide. Seven-step workflow. Version 2.2.0.

### Career & Job Search
`career-job-search/`
- **cover-letter-humanized-writer** — Writes tailored cover letters from job description + resume + company context. Uses `web_search`/`web_fetch`. Depends on the humanizer skill (applies it in Step 4).
- **resume-tailoring** — Tailors resumes to specific job descriptions using company research, experience discovery interviews, and confidence-scored content matching.

### Research & Analysis
`research-analysis/`

### Summarization & Extraction
`summarization-extraction/`

### Coding & Development
`coding-development/`

### DevOps & Infrastructure
`devops-infrastructure/`

### Data & Analytics
`data-analytics/`

### Security & Review
`security-review/`

### Content Creation
`content-creation/`

### Design & UI/UX
`design-ui-ux/`

### Storytelling & Narrative
`storytelling-narrative/`

### Strategy & Planning
`strategy-planning/`
- **strategic-thinking-frameworks** — 52 decision-making frameworks across 8 categories (Prioritization, Strategy, Creativity, Self-Awareness, Relationships, Conflict, Risk, Teams). Recommends and applies the right framework(s) for decisions, dilemmas, and complex situations.

### Marketing & Copywriting
`marketing-copywriting/`

### Finance & Reporting
`finance-reporting/`

### Legal & Compliance
`legal-compliance/`

### Learning & Education
`learning-education/`

### Decision Making
`decision-making/`

### Automation & Pipelines
`automation-pipelines/`

### Review & Critique
`review-critique/`

### Transformation
`transformation/`

## Skill Dependency

The cover letter writer explicitly chains into the humanizer workflow as its final pass. When editing either skill, keep this dependency in mind — changes to humanizer pattern detection may affect cover letter output quality.

## Adding New Skills

1. Choose the appropriate category folder
2. Create a subdirectory with a descriptive kebab-case name
3. Write `SKILL.md` — define trigger phrase, required tools, numbered steps, and output format
4. Write `README.md` with installation instructions and before/after examples
5. Update this file's category listing with the new skill
