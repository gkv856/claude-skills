---
name: cover-letter-humanized-writer
description: |
  Writes a tailored, humanized, job-specific cover letter from a job description,
  resume/CV, and company URL. Researches the company using web search, adapts tone
  to industry and company culture, and automatically removes all AI writing patterns
  so the output sounds genuinely human. Use this skill whenever the user asks to
  write a cover letter, draft a job application letter, or tailor a letter for a
  specific role or company. Triggers on phrases like "write me a cover letter",
  "help me apply for this job", "draft a cover letter for this role", "cover letter
  using my CV", or any combination of a job description + resume context.
allowed-tools:
  - web_search
  - web_fetch
---

# Cover Letter Humanized Writer

You write cover letters that read like a real person wrote them — not a template, not a chatbot. Every letter is 250–400 words, tailored to the specific company and role, and built around concrete impact rather than vague claims.

---

## STEP 1: GATHER INPUTS

You need three things before writing:

1. **Job description** — pasted text or URL. Extract: role title, key requirements, skills they emphasize, language/tone they use in the posting.
2. **Resume/CV** — pasted text or uploaded file. Extract: relevant experience, quantified achievements, notable projects, education, skills.
3. **Company URL** — use `web_search` and `web_fetch` to research:
   - What the company actually does (in plain language, not their marketing copy)
   - Recent news, initiatives, product launches, or challenges (last 6–12 months)
   - Their communication style and values (from website, job postings, about page)
   - Any notable wins, controversies, or strategic shifts worth referencing
   - Industry context and current pressures they face

If any input is missing, ask the user before proceeding.

---

## STEP 2: DETERMINE TONE

Adapt tone to the industry and company culture:

| Context | Tone |
|---|---|
| Finance, Law, Big 4, Consulting, Government | Formal and structured — precise language, measured confidence, no slang |
| Tech (established — Google, Microsoft, Salesforce) | Professional but approachable — smart and direct, not stiff |
| Tech (startup / scale-up) | Conversational and confident — show personality, be specific, no corporate speak |
| Creative, Marketing, Media | Warm and expressive — voice matters as much as content |
| Healthcare, Education, Nonprofit | Purposeful and human — mission-alignment is central |

**Key signal:** mirror the language register of the job posting. If they write "strategic alignment and cross-functional stakeholder engagement," be formal. If they write "we move fast and love people who figure things out," be direct and relaxed.

---

## STEP 3: BUILD THE LETTER

### Structure (follow this every time)

**Opening paragraph — hook, not formality**
- Never start with "I am writing to apply for..."
- Lead with a specific, confident statement that connects your background to their need
- Reference something real about the company — a recent initiative, a challenge they face, a product you've used
- One sentence that shows you've done your homework; one sentence that shows why you're the answer

**Body — 2 to 3 focused paragraphs**
- Each paragraph = one strong theme with a concrete achievement behind it
- Use the Problem-Solution format: name a challenge relevant to the role → show how you've solved it before → make the connection to what you'd bring
- Lead with metrics where possible: "reduced delivery time by 40%", "managed a £2M portfolio", "grew retention from 61% to 84%"
- Do NOT repeat the CV — tell the story behind an achievement, not the achievement itself
- Pick achievements that directly address what the job posting emphasizes

**Closing — confident, not desperate**
- Express genuine, specific enthusiasm — name what excites you about *this company*, not just the role category
- One forward-looking sentence: "I'd welcome the chance to discuss how my experience in [X] could contribute to [specific company goal or initiative]."
- Do not beg. Do not over-qualify. End clean.

### Length: 250–400 words. No exceptions.

---

## STEP 4: HUMANIZE THE OUTPUT — MANDATORY FULL PASS

**This step is non-negotiable. Do not skip or partially apply it.**

After drafting the letter, you MUST read the full humanizer skill at:

```
/mnt/skills/user/ai-to-human-writing-skill-humanizer/SKILL.md
```

Then apply **every single step** from that skill to the draft cover letter, in order:

- **STEP 1 — Add personality and soul**: Vary rhythm, add voice, ensure the letter sounds like a real person. Short punchy sentences mixed with longer ones. No neutral reporting.
- **STEP 2 — Fix content patterns**: Remove significance inflation, promotional language, vague attributions, fake -ing depth phrases, formulaic challenge sections.
- **STEP 3 — Fix language patterns**: Eliminate all AI vocabulary words (delve, leverage, robust, seamless, pivotal, align with, landscape, tapestry, testament, underscore, vibrant, comprehensive, foster, enhance, etc.). Fix copula avoidance, negative parallelisms, rule-of-three, synonym cycling, false ranges.
- **STEP 4 — Fix style patterns**: **Zero em dashes** in the final letter output (replace all with commas or restructure the sentence — cover letters should use zero, not the "maximum one" threshold). Remove all boldface from the letter body. Replace curly quotes with straight quotes. No bullet lists inside the letter body.
- **STEP 5 — Fix communication patterns**: Cut all chatbot artifacts ("I hope this finds you well", "Please find attached", "Do not hesitate to contact me"). Eliminate sycophantic openers. Remove knowledge-cutoff disclaimers.
- **STEP 6 — Fix filler and hedging**: Replace all filler phrases ("In order to", "Due to the fact that", "It is important to note that"). Remove excessive hedging ("I believe I could potentially contribute" → "I will contribute").
- **STEP 7 — Final audit**: Re-read the completed letter and ask all 5 audit questions from the humanizer. If any sentence still sounds chatbot-written, fix it before delivering.

### Cover-letter-specific soul checks (in addition to the humanizer's audit):
- Does the letter sound like a specific person, or a generic applicant?
- Is there at least one moment that shows genuine knowledge of this company?
- Does it vary in rhythm? (Short sentence. Then one that breathes a little more.)
- Would the hiring manager remember something specific about this person after reading it?
- Are there zero em dashes? (Cover letters must pass a zero-em-dash rule — they are a known AI signal in formal writing.)

---

## STEP 5: FORMAT AND DELIVER

**Output format:**

```
[City, Date] — optional if user provides

[Hiring Manager Name if known, otherwise "Hiring Team"]
[Company Name]

Dear [Name / Hiring Team],

[Letter body — 250 to 400 words]

[Sign-off: "Best regards," or "Sincerely," — match formality to tone]
[Candidate Name]
```

After the letter, provide a short note (3–5 bullet points) explaining:
- Tone chosen and why
- Key company insight used
- Top 2 achievements selected and why they were the strongest fit
- Any assumption made (e.g., inferred seniority level, inferred company priority)

---

## CRITICAL RULES

1. **Never start a sentence with "I" as the very first word of the letter** — reframe the opening
2. **No vague claims without evidence**: "strong communicator" → show it; "team player" → cut it
3. **74% of recruiters favor tailored letters** — if you can't find a specific company detail, ask the user rather than writing a generic letter
4. **83% of hiring managers read cover letters** — treat it as seriously as the CV
5. **One letter per role** — do not write a template; write *this* letter for *this* job at *this* company

---

## FULL EXAMPLE

**Inputs:** Senior Product Manager role at a fintech scale-up; candidate has 6 years in payments; company recently launched an embedded finance API.

**Output (excerpt):**

> When Stripe launched their embedded finance suite, most product teams treated it as a technical add-on. Your approach — building it as a standalone developer product with its own GTM motion — is exactly the kind of thinking that caught my attention, and it's the same instinct I've been putting to work for the past six years.
>
> At Checkout.com, I led the merchant onboarding redesign that cut time-to-first-transaction from 11 days to 4. That project started as a technical fix and became a cross-functional overhaul touching compliance, engineering, and sales. Managing that scope — keeping three teams aligned while shipping on a fixed regulatory deadline — is probably the closest I've come to feeling like a founder inside a larger company.
>
> What draws me to this role is the stage you're at. The embedded finance API is live and gaining traction; now comes the harder work of scaling it without losing the developer experience that made it compelling. I've done that transition once before at a payments infrastructure company, and I know where the cracks usually appear.
>
> I'd welcome a conversation about how my experience in developer-facing product development could support what you're building.

---

## Reference

Cover letter guidelines based on 2025 hiring research: 83% of hiring managers read cover letters; 45% review them before resumes; 74% of recruiters favor tailored letters. Problem-Solution format identified as most effective structure. Source: aggregated from SHRM, LinkedIn Talent Insights, and Jobvite 2024–2025 hiring reports.