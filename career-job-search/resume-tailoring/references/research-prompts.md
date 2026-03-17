# Research Phase Reference

## Table of Contents
1. JD Parsing Template
2. Company Research Queries
3. Role Benchmarking Strategy
4. Success Profile Synthesis

---

## 1. JD Parsing Template

When analyzing a job description, extract these five dimensions:

**Explicit Requirements** — Split into must-have and nice-to-have. Must-haves use language like "required," "must have," "X+ years." Nice-to-haves use "preferred," "bonus," "ideally."

**Technical Keywords** — Every technology, methodology, tool, framework, and domain term mentioned. Include both specific (e.g., "Kubernetes") and categorical (e.g., "container orchestration").

**Implicit Preferences** — What the JD signals between the lines:
- Repeated themes suggest priorities (e.g., "cross-functional" appearing 4 times = high collaboration role)
- Tone signals culture (casual = startup culture, formal = enterprise)
- "Fast-paced" or "ambiguous" = comfort with uncertainty valued
- Mentioning specific teams/products = insider knowledge valued

**Red Flags** — Overqualification risks (senior person applying to mid-level), mismatches between title and responsibilities, unrealistic combination of requirements.

**Role Archetype** — Classify as one of:
- IC Technical: deep technical contributions, code/design ownership
- People Leadership: team management, hiring, performance reviews
- Cross-Functional: coordination across teams, program management
- Hybrid: combination (specify which dimensions)

## 2. Company Research Queries

Run these searches using `web_search`:

```
Query 1: "{company_name} mission values culture"
Query 2: "{company_name} engineering blog" OR "{company_name} tech blog"
Query 3: "{company_name} recent news 2025"
Query 4: "{company_name} {team_name} team" (if team mentioned in JD)
```

For each result, use `web_fetch` to get full page content if the snippet is promising.

**Synthesis targets:**
- Mission and stated values
- Cultural priorities (what they celebrate, reward, talk about)
- Business model and customer base
- Company stage (startup → growth → mature) and what that means for this role
- Tech stack and engineering philosophy (if available)
- Recent strategic moves (acquisitions, pivots, layoffs, expansions)

**Fallback:** If company is obscure or results are thin, inform the user and offer to proceed with JD-only analysis. Ask if they have insider knowledge to share.

## 3. Role Benchmarking Strategy

Search for people currently in or recently in similar roles:

```
Query: "{job_title} {company_name} experience"
Query: "{job_title} {industry} resume"
Fallback: "{job_title} {similar_company}" if original company results are sparse
```

**What to extract from profiles:**
- Common career paths leading to this role
- Skills and project types they emphasize
- Terminology they use to describe similar work to the user's background
- Notable accomplishments or themes
- Education and certification patterns

This benchmarking informs the terminology map — helping translate the user's experience into the language this company and role expect.

## 4. Success Profile Synthesis

Combine all research into a structured document:

```markdown
## Success Profile: {Role} at {Company}

### Core Requirements (Must-Have)
- {Requirement}: {Evidence from JD + research context}

### Valued Capabilities (Nice-to-Have)
- {Capability}: {Why it matters in this context}

### Cultural Fit Signals
- {Value}: {How to demonstrate in resume}

### Narrative Themes
- {Theme}: {Examples from similar role holders}

### Terminology Map
| User's Background Term | Company-Preferred Term |
|----------------------|----------------------|
| {user_term}          | {company_term}        |

### Risk Factors
- {Concern}: {Mitigation strategy for resume}
```

Present this to the user as a checkpoint before proceeding to template generation.
