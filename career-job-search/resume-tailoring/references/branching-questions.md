# Branching Experience Discovery

## Table of Contents
1. Core Principles
2. Technical Skill Gap Pattern
3. Soft Skill / Leadership Gap Pattern
4. Recent Work Probe Pattern
5. Multi-Job Context (for batch mode)
6. Capture Format
7. Example Complete Flow

---

## 1. Core Principles

This is a dynamic conversation, not a static questionnaire. Every answer reshapes the next question.

**Start broad, go narrow.** Open with open-ended probes, then drill into specifics based on what the user shares.

**Branch dynamically:**
- Promising answer → explore deeper (scale, challenges, metrics)
- "No" answer → try adjacent probe, then broader category, then move on
- Vague answer → rephrase or provide concrete examples
- Stuck → offer scenarios: "Was it more like X or Y?"

**Adapt to communication style:**
- Verbose users: "What's the key takeaway from that?"
- Terse users: Offer examples and choices: "Was it like X or Y?"
- Uncertain users: Validate what they've shared, offer prompts

**Know when to stop.** After 2–3 attempts with nothing substantial, move on gracefully. Some gaps are real — flag them for the cover letter. Don't exhaust the user forcing content that doesn't exist.

**Cross-reference during discovery.** "Earlier you mentioned X — does that connect here?" Build links the user might not see between different experiences.

## 2. Technical Skill Gap Pattern

```
PROBE: "The job requires {SKILL}. Have you worked with {SKILL} or anything related?"

IF YES (Direct Experience) →
  "Tell me more — what did you use it for?"
  "What scale? How many users/requests/records/nodes?"
  "Was this production or development/testing?"
  "What specific challenges did you solve?"
  "Any metrics on performance, reliability, or cost savings?"
  → CAPTURE: Build detailed bullet with quantified impact

IF INDIRECT (Supported the work, didn't do it directly) →
  "What was your role in relation to the {SKILL} work?"
  "Did you evaluate it, manage the team using it, or define requirements?"
  "What did you learn about {SKILL} from that experience?"
  → ASSESS: Is there a transferable story here?
  → CAPTURE: Frame as enabling/supporting role if substantial

IF ADJACENT (Used something similar) →
  "Tell me about your {ADJACENT_TECH} experience"
  "Did you do {relevant_parallel_activity}?"
  → ASSESS: Close enough to mention with reframing?
  → CAPTURE: Frame as related expertise

IF PERSONAL/LEARNING (Side projects, courses, self-study) →
  "Any personal projects, courses, or self-learning with {SKILL}?"
  "What did you build or deploy?"
  "How recent was this?"
  → ASSESS: Strong enough if recent AND substantive (built something real)
  → CAPTURE: Include if the gap is critical and this is the best option

IF COMPLETE NO →
  "Any work in {broader_category}?"
  If yes → explore that thread
  If no → move on, flag gap
```

## 3. Soft Skill / Leadership Gap Pattern

```
PROBE: "The role emphasizes {SOFT_SKILL}. Tell me about times you've {demonstrated it}."

IF STRONG EXAMPLE →
  "What teams/stakeholders were involved?"
  "What was the core challenge?"
  "How did you drive the outcome?"
  "What was the measurable result?"
  "Any obstacles you had to navigate?"
  → CAPTURE: Detailed bullet with impact

IF VAGUE/UNCERTAIN →
  "Let me ask differently — have you ever {reframed_question}?"
  "Think about any situation where {concrete scenario}..."
  "What happened? How many people were involved?"
  "What made it challenging?"
  → CAPTURE: Help articulate clearly what they're describing

IF PROJECT-SPECIFIC →
  "Tell me more about that project"
  "What was your role vs. others'?"
  "Who did you coordinate with?"
  "How did you ensure alignment?"
  → ASSESS: Enough depth to claim leadership/coordination?
  → CAPTURE: Frame as leadership if role was substantial

IF VOLUNTEER/SIDE WORK →
  "Interesting — tell me more"
  "What was the scope and timeline?"
  "What skills from this relate to this job?"
  "Any measurable outcomes?"
  → ASSESS: Relevant and recent enough?
  → CAPTURE: Include if it demonstrates the capability
```

## 4. Recent Work Probe Pattern

Always ask this, regardless of gaps — it often surfaces valuable content.

```
PROBE: "What have you worked on in the last 6 months that isn't in your current resumes?"

IF DESCRIBES A PROJECT →
  "What was your role?"
  "What technologies or methods did you use?"
  "What problem were you solving?"
  "What was the impact?"
  → CHECK: "Does this address any of the gaps we identified?"
  → CAPTURE: Create bullet if substantive

IF MENTIONS MULTIPLE THINGS →
  "Let's explore each briefly. Starting with {first}..."
  Go through systematically, prioritize by gap relevance
  → CAPTURE: Multiple bullets if relevant

IF "NOTHING NEW" →
  "What about small improvements, process changes, or learning?"
  "New tools or technologies you've picked up?"
  "Mentoring, teaching, or knowledge sharing?"
  "Anything that might seem too small to mention?"
  → CAPTURE: Even small items can fill critical gaps
```

## 5. Multi-Job Context (for batch mode)

When running discovery for multiple jobs, add context about which jobs each gap affects. This helps the user prioritize their answers.

```
"{SKILL} appears in {N} of your target jobs ({Company1}, {Company2}, ...).

This is a {HIGH/MEDIUM/LOW}-LEVERAGE gap:
  HIGH: Appears in 3+ jobs — addressing it helps all applications
  MEDIUM: Appears in 2 jobs
  LOW: Job-specific — only helps one application

Current best match: {X}% confidence ('{best_match_text}')

{Standard branching question from above}"
```

Always address HIGH-LEVERAGE gaps first. They deliver the most value per minute of discovery time.

## 6. Capture Format

For each discovered experience, immediately capture:

```markdown
### Discovery: {Brief description}
- **Context:** Where and when this happened
- **Scope:** Scale, duration, impact
- **Addresses gaps:** {Which requirements this fills}
- **Draft bullet:** "{Achievement-focused bullet with metrics if available}"
- **Confidence:** {How well this fills the gap — percentage}
```

After the discovery session, present all captures and for each one ask the user:
1. ADD TO CURRENT RESUME — integrate into the resume being built
2. SAVE FOR FUTURE — valuable but not needed for this application
3. REFINE FURTHER — good start but needs more articulation
4. DISCARD — not relevant enough

## 7. Example Complete Flow

```
CLAUDE: "The job requires CI/CD experience. Have you worked with
         CI/CD pipelines or anything related?"

USER:   "Yes, I set up GitHub Actions for my side project."

CLAUDE: "Tell me more — what does the pipeline do?"
        [Branching: depth probe on direct experience]

USER:   "It runs tests and deploys to cloud when I push code."

CLAUDE: "What testing framework?"
        [Branching: technical details]

USER:   "pytest for my Python code."

CLAUDE: "What's deployed — is this a production app?"
        [Branching: impact and scale]

USER:   "Yeah, it's a tool used by 3 nonprofits right now."

CLAUDE: "That's substantial! Have you dealt with flaky tests or
         reliability issues?"
        [Branching: real-world challenges]

USER:   "Actually yes, I had to add retries for API-dependent tests."

CLAUDE: "Any metrics on build time or deployment frequency?"
        [Branching: quantify]

USER:   "Deploys take about 3 minutes, I deploy several times a week."

[CAPTURED: Full picture — hands-on CI/CD with GitHub Actions, pytest,
 flaky test handling, production deployment serving 3 organizations.
 Directly fills the CI/CD gap with concrete, quantified details.]
```
