---
name: resume-tailoring
description: >
  Tailors resumes to specific job descriptions using company research, experience
  discovery interviews, and confidence-scored content matching. Use this skill
  whenever a user wants to tailor, optimize, or create a resume for a specific
  job application, job description, or role — even if they don't say "tailor."
  Triggers include: pasting a job description and asking for a resume, saying
  "help me apply for this role," "optimize my resume for this JD," "I want to
  apply for X at Y," providing a JD URL and a resume, asking to match their
  experience to a job posting, requesting a resume rewrite for a specific
  company, or mentioning multiple jobs they want to apply for (batch mode).
  Also use when users want to surface undocumented experience for a job
  application, reframe job titles for a target role, or generate DOCX/PDF
  resumes targeted at a specific position. Do NOT use for generic resume
  writing with no target job, cover letters alone, or LinkedIn optimization.
---

# Resume Tailoring Skill

## Mission

A person's ability to get a job should be based on their experiences and capabilities, not on their resume writing skills. This skill maximizes fit to a target role while maintaining strict factual integrity — it reframes and emphasizes truthfully, but never fabricates.

## Inputs Required

1. **Job description** — pasted text or a URL (use `web_fetch` to retrieve URLs)
2. **User's resume(s)** — uploaded files (.md, .txt, .docx, .pdf) or pasted text. Check `/mnt/user-data/uploads/` for uploaded files.

If only one resume is provided, that's fine — experience discovery becomes more valuable.

## Multi-Job Detection

Before starting, check whether the user has provided multiple JDs. Indicators: multiple URLs, phrases like "3 jobs," "batch," or listing multiple companies/roles.

If detected, ask: "I see multiple job applications. Want to use batch mode? It runs one shared discovery session for all jobs, saving time." If confirmed, read `references/multi-job-workflow.md` and follow it. Otherwise proceed with single-job flow below.

## Single-Job Workflow

```
Phase 0: Parse Inputs → Build experience database
Phase 1: Research → Company + role success profile
Phase 2: Template → Optimized resume structure [CHECKPOINT]
Phase 2.5: Discovery → Surface undocumented experience (optional)
Phase 3: Assembly → Match content with confidence scores [CHECKPOINT]
Phase 4: Generation → MD + DOCX + report [USER REVIEW]
Phase 5: Library Update → Save approved resume (optional)
```

---

### Phase 0: Parse Inputs

Build an in-memory experience database from the user's resume(s).

1. Read all provided resume files. For uploaded files, check `/mnt/user-data/uploads/`. Handle formats:
   - `.md` / `.txt` — read directly
   - `.docx` — read the docx skill (`/mnt/skills/public/docx/SKILL.md`) for extraction instructions
   - `.pdf` — read the pdf skill (`/mnt/skills/public/pdf/SKILL.md`) for extraction instructions
   - Pasted text — use as-is
2. For each resume, extract: roles (company, title, dates), bullets, skills, education
3. Tag each bullet with: themes (leadership, technical, analytics), metrics (numbers, $, %), keywords (action verbs, technologies), and source file
4. Note the user's formatting preferences: typical length, section order, bullet style

Structure the database as:
```
roles[] → each has company, title, dates, bullets[]
  bullets[] → each has text, themes[], metrics[], keywords[], source
skills → technical[], product[], leadership[]
education[]
preferences → length, section_order, bullet_style
```

This database is used throughout all subsequent phases.

### Phase 1: Research

Goal: Build a "success profile" that goes beyond what's in the JD.

**1.1 Parse the JD** — Extract: explicit requirements (must-have vs nice-to-have), technical keywords, implicit preferences (cultural signals), red flags, role archetype (IC / people lead / cross-functional). See `references/research-prompts.md` for templates.

**1.2 Company research** — Use `web_search` for:
- "{company} mission values culture"
- "{company} engineering blog" or "{company} recent news"
Synthesize: mission, values, stage, business model.

**1.3 Role benchmarking** — Use `web_search` for "{job_title} at {company}" or similar companies. Identify common backgrounds, emphasized skills, and terminology patterns.

**1.4 Success profile** — Combine all research into a structured profile:
- Core requirements (must-have)
- Valued capabilities (nice-to-have)
- Cultural fit signals
- Narrative themes
- Terminology map (user's terms → company's preferred terms)
- Risk factors + mitigations

**CHECKPOINT:** Present the success profile summary to the user. Ask if it matches their understanding. Wait for confirmation before proceeding.

### Phase 2: Template Generation

Goal: Create an optimized resume structure for this specific role.

**2.1 Analyze the user's library** — Identify role archetypes, experience clusters, career progression, and which roles are most relevant.

**2.2 Role consolidation** — Decide whether to merge positions at the same company. Merge when: same company with similar responsibilities and page space is tight. Keep separate when: different companies (always), dramatically different responsibilities, or the progression story matters. Present options to user if ambiguous.

**2.3 Title reframing** — Stay truthful, but emphasize the most relevant aspect. Strategies:
- Emphasize different facets: "Graduate Researcher" → "Research Software Engineer" (if coding-heavy)
- Use standard terminology: "Scientist III" → "Senior Research Scientist"
- Add specialization: "Engineer" → "ML Engineer" (if ML work was substantial)
- Never inflate seniority beyond what's defensible. Company name and dates must be exact.

**2.4 Generate template** — Create a skeleton with:
- Section order optimized for this role
- Bullet allocation per role (more bullets for more relevant roles)
- Guidance per slot on what requirement it should address
- Title options with recommendations

**CHECKPOINT:** Present the template structure, consolidation decisions, title reframing proposals, and bullet allocation. Wait for user approval before continuing.

### Phase 2.5: Experience Discovery (Optional)

Trigger after template approval if gaps are identified (requirements with no match above 60% confidence in the database).

Present gaps to user: "I've identified {N} areas where your documented experience is thin. A 10–15 minute structured brainstorm often surfaces undocumented work. Want to try it?"

If user accepts, conduct a branching conversational interview. Read `references/branching-questions.md` for the full methodology. Key principles:

- Start with open probes: "Have you worked with {skill}?" or "Tell me about times you've {demonstrated capability}"
- Branch dynamically based on answers — YES → dive deeper, INDIRECT → explore transferability, ADJACENT → explore related work, NO → try broader category or move on
- Follow up systematically: what, how, why, metrics, context, dates
- Capture each discovery immediately with a draft bullet, gap it addresses, and confidence rating
- Cross-reference: "Earlier you mentioned X — does that relate here too?"
- Time-box: after 2–3 attempts with nothing, move on gracefully

After discovery, for each new experience ask user: (1) add to current resume, (2) save for future only, (3) refine further, or (4) discard.

### Phase 3: Assembly

Goal: Fill each template slot with the best-matching content.

For each slot, score all candidate bullets using the weighted matching algorithm (see `references/matching-strategies.md` for full details):

- **Direct match (40%):** Keywords, domain, technology, outcome overlap
- **Transferable (30%):** Same capability in different context
- **Adjacent (20%):** Related tools, methods, problem space
- **Impact alignment (10%):** Achievement type matches what the role values

Overall = (Direct × 0.4) + (Transfer × 0.3) + (Adjacent × 0.2) + (Impact × 0.1)

Confidence bands: 90–100% DIRECT, 75–89% TRANSFERABLE, 60–74% ADJACENT, <60% GAP.

Present the top match per slot with its score. For gaps (<60%), present options: reframe adjacent experience, acknowledge in cover letter, omit slot, or use best available with disclosure. Show all reframings with before/after and truthfulness justification.

**CHECKPOINT:** Present coverage summary (% direct, transferable, adjacent, gaps), all reframings applied, and gap handling recommendations. Wait for user approval.

### Phase 4: Generation

**4.1 Markdown** — Compile the approved mapping into a clean markdown resume. Use the user's preferred formatting style. Save as `{Name}_{Company}_{Role}_Resume.md`.

**4.2 DOCX** — Read the docx skill at `/mnt/skills/public/docx/SKILL.md` and follow its instructions to generate a professional Word document. Use: Calibri 11pt body / 12pt headers, proper spacing, clean bullet formatting, header with contact info, 0.5–1 inch margins. Save as `{Name}_{Company}_{Role}_Resume.docx`.

**4.3 Generation Report** — Create a markdown report with: target role summary, success profile highlights, content mapping summary (coverage stats), all reframings with rationale, source resumes used, gaps addressed via discovery, remaining gaps, key differentiators, and interview prep recommendations (stories to prepare, questions to expect).

Present all files to the user. Show quality metrics: JD coverage %, direct match %, newly discovered experiences count.

### Phase 5: Library Update (Optional)

Ask user: (1) Save and add to library for future use, (2) Need revisions → collect feedback and loop back, (3) Save but don't add to library.

---

## Error Handling

- **Small library (1–2 resumes):** Warn user, emphasize discovery phase, proceed with best effort
- **Research fails:** Fall back to JD-only analysis, ask user for company context
- **Vague JD:** Ask user for additional context, proceed with available info
- **Too much content (>2 pages):** Present pruning suggestions ranked by relevance score
- **Ambiguous consolidation:** Present both options with rationale, let user decide
- **DOCX generation fails:** Fall back to markdown-only, provide error details
- **Weak matches everywhere:** Be transparent, recommend discovery, suggest cover letter strategy

## Key Constraints

- NEVER fabricate experience, credentials, or metrics
- NEVER inflate seniority beyond what's defensible
- Company names and dates must be exact
- All reframings must be truthful — show reasoning
- User has final say at every checkpoint
- When in doubt, ask rather than assume
