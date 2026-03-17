# Content Matching Strategies

## Table of Contents
1. Scoring Criteria (Weighted)
2. Confidence Bands
3. Content Reframing Strategies
4. Gap Handling
5. Presentation Format

---

## 1. Scoring Criteria (Weighted)

Each candidate bullet is scored across four dimensions. The overall score determines how well a bullet from the user's library fits a template slot seeking a specific requirement.

### Direct Match — 40% weight

How directly the bullet addresses the target requirement.

| Score Range | Meaning | Example |
|------------|---------|---------|
| 90–100% | Exact: same skill, domain, context | JD wants "Kubernetes in production" → bullet says "Managed 50-node Kubernetes cluster in production" |
| 70–89% | Strong: same skill, different domain | JD wants "Kubernetes" → bullet describes Docker Swarm orchestration at similar scale |
| 50–69% | Good: overlapping keywords, similar outcomes | JD wants "container orchestration" → bullet mentions deploying containerized apps |
| <50% | Weak: tangential connection at best | JD wants "Kubernetes" → bullet mentions general cloud infrastructure |

### Transferable Skills — 30% weight

Same capability demonstrated in a different context.

| Score Range | Meaning |
|------------|---------|
| 90–100% | Directly transferable: the skill is context-independent (e.g., "led cross-functional team of 12" transfers to any domain) |
| 70–89% | Mostly transferable: some domain translation needed |
| 50–69% | Partially transferable: requires an analogy to connect |
| <50% | Stretch to call transferable |

### Adjacent Experience — 20% weight

Touched on the skill as a secondary responsibility or used related tools/methods.

| Score Range | Meaning |
|------------|---------|
| 90–100% | Closely adjacent: just needs different framing |
| 70–89% | Clearly adjacent: related but distinct |
| 50–69% | Somewhat adjacent: requires explanation |
| <50% | Loosely adjacent |

### Impact Alignment — 10% weight

Does the achievement type match what the role values?

- If JD emphasizes data-driven outcomes → quantitative metrics score high
- If JD emphasizes collaboration → team outcomes score high
- If JD emphasizes innovation → creative solutions score high
- If JD emphasizes scale → hyperscale numbers score high

## 2. Confidence Bands

After computing: Overall = (Direct × 0.4) + (Transfer × 0.3) + (Adjacent × 0.2) + (Impact × 0.1)

| Band | Score | Label | Action |
|------|-------|-------|--------|
| A | 90–100% | DIRECT | Use with confidence, minimal editing needed |
| B | 75–89% | TRANSFERABLE | Strong candidate, may need terminology alignment |
| C | 60–74% | ADJACENT | Acceptable with intentional reframing |
| D | 45–59% | WEAK | Consider only if nothing better exists |
| F | <45% | GAP | Flag as unaddressed requirement |

## 3. Content Reframing Strategies

Use when a bullet scores 60%+ but its language doesn't align with the target terminology. Every reframing must be truthful — same facts, different emphasis.

### Strategy 1: Keyword Alignment
Preserve meaning, swap terminology to match the target role's language.
```
Before: "Led experimental design and data analysis programs"
After:  "Led data science programs combining experimental design and statistical analysis"
Why:    Target role uses "data science" terminology; the work is the same
```

### Strategy 2: Emphasis Shift
Same facts, different focal point based on what the target role values.
```
Before: "Designed statistical experiments... saving millions in recall costs"
After:  "Prevented millions in potential recall costs through predictive risk detection"
Why:    Target role values business outcomes over technical methods
```

### Strategy 3: Abstraction Level
Adjust technical specificity up or down depending on the audience.
```
Before: "Built MATLAB-based automated system for evaluation"
After:  "Developed automated evaluation system"         (if role is language-agnostic)
   OR:  "Built automated evaluation system (MATLAB, Python)" (if role values tech detail)
```

### Strategy 4: Scale Emphasis
Highlight the scale dimension most relevant to the target.
```
Before: "Managed project with 3 stakeholders"
After:  "Led cross-functional initiative coordinating 3 organizational units"
Why:    Emphasize cross-org complexity over headcount
```

### Truthfulness Guardrails
For EVERY reframing, show:
1. The original bullet text and source resume
2. The reframed version
3. What specifically changed
4. Why it remains truthful

## 4. Gap Handling

When no candidate scores above 60% for a critical requirement:

**Option 1: Reframe adjacent experience** — Take the best available match, apply aggressive (but truthful) reframing, show user the before/after with justification.

**Option 2: Flag for cover letter** — Note the gap explicitly, recommend addressing it in the cover letter by emphasizing learning ability or adjacent experience.

**Option 3: Omit the slot** — Reduce the bullet allocation for this role section. Better to have fewer strong bullets than a weak one.

**Option 4: Discover new experience** — If the experience discovery phase hasn't run yet, suggest it. This gap becomes a priority question in the branching interview.

Always present these options to the user with your recommendation.

## 5. Presentation Format

When presenting matches to the user, use this structure per template slot:

```
SLOT: {Role} – Bullet {N}
SEEKING: {What requirement this slot addresses}

TOP MATCH [{BAND} – {score}%]: "{bullet_text}"
  ✓ Direct: {what matches directly}
  ✓ Transfer: {what transfers}
  ✓ Impact: {achievement alignment}
  Source: {resume_name}

  REFRAMING (if applied):
  Original: "{original}"
  Proposed: "{reframed}"
  Truthful because: {justification}

{If gap: present options from Section 4}
```

Aggregate coverage summary:
```
COVERAGE: {total}%
  Direct matches: {N} bullets ({%})
  Transferable:   {N} bullets ({%})
  Adjacent:       {N} bullets ({%})
  Gaps:           {N} ({%})
Reframings applied: {N}
```
