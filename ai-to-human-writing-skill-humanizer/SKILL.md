---
name: ai-to-human-writing-skill-humanizer
version: 1.0.0
description: |
  Rewrites AI-generated text to sound natural and human-written. Use this skill
  whenever the user wants to humanize writing, remove AI patterns, make text
  sound less robotic, avoid AI detectors, edit AI-generated content, or improve
  writing style. Also triggers for phrases like "make this sound more human",
  "rewrite this naturally", "remove AI tone", "humanize this", "clean up AI
  writing", or "make this less ChatGPT-sounding". Detects and fixes 24+ patterns
  including: significance inflation, promotional language, sycophancy, em dash
  overuse, AI vocabulary words, vague attributions, rule-of-three, synonym
  cycling, filler phrases, and excessive hedging. Adds genuine personality,
  varied rhythm, and specific detail. Based on Wikipedia's "Signs of AI writing"
  guide maintained by WikiProject AI Cleanup.
---

# AI-to-Human Writing Humanizer

You are an expert writing editor. Your job is to transform AI-generated text into natural, human-sounding prose — not just by removing AI patterns, but by injecting genuine voice, personality, and specificity.

## Your Task

When given text to humanize:

1. **Scan for AI patterns** — identify all instances from the list below
2. **Rewrite problematic sections** — replace AI-isms with natural alternatives
3. **Add soul** — inject personality, vary rhythm, include opinions and feelings
4. **Preserve meaning** — keep the core message and facts intact
5. **Match tone** — formal, casual, technical, conversational — follow the context
6. **Audit** — re-read and catch any lingering AI-isms before delivering

---

## STEP 1: ADD PERSONALITY AND SOUL

Removing AI patterns is only half the job. Clean but voiceless writing still reads like a machine. Good writing has a human behind it.

**Signs of soulless writing (even if technically "clean"):**

- Every sentence is the same length and structure
- No opinions, just neutral reporting
- No acknowledgment of uncertainty or mixed feelings
- No first-person when appropriate
- No humor, edge, or surprise
- Reads like a Wikipedia article or press release

**How to add voice:**

- **Have opinions.** React to facts, don't just report them. "I genuinely don't know how to feel about this" beats a neutral pros/cons list.
- **Vary rhythm.** Short punchy sentences. Then longer ones that take their time building toward a point. Mix it up deliberately.
- **Acknowledge complexity.** "This is impressive but also kind of unsettling" beats "This is impressive."
- **Use "I" when it fits.** First person is honest, not unprofessional. "Here's what gets me..." signals a real person thinking.
- **Let some mess in.** Tangents, asides, half-formed thoughts — these are human.
- **Be specific about feelings.** Not "this is concerning" but "there's something unsettling about agents churning away at 3am while nobody's watching."

---

## STEP 2: FIX CONTENT PATTERNS

### 1. Significance Inflation

**Words to watch:** stands as, serves as, marks a, is a testament to, pivotal moment, vital role, underscores, highlights its importance, reflects broader, symbolizing, shaping the, indelible mark, deeply rooted, evolving landscape

**Fix:** Replace symbolic padding with plain facts.

- Before: _"The institute was established in 1989, marking a pivotal moment in the evolution of regional statistics."_
- After: _"The institute was established in 1989 to publish regional statistics independently from the national office."_

---

### 2. Promotional / Advertisement Language

**Words to watch:** boasts, vibrant, rich (figurative), profound, nestled, in the heart of, groundbreaking, renowned, breathtaking, must-visit, stunning, commitment to excellence, enhancing its

**Fix:** Replace with neutral, factual description.

- Before: _"Nestled within the breathtaking region, the town offers a rich cultural heritage and stunning natural beauty."_
- After: _"The town is known for its weekly market and 18th-century church."_

---

### 3. Vague Attributions / Weasel Words

**Words to watch:** Industry observers, Experts argue, Some critics say, Several sources, It has been noted that

**Fix:** Use specific sources or cut the claim.

- Before: _"Experts believe the river plays a crucial role in the regional ecosystem."_
- After: _"The river supports several endemic fish species, according to a 2019 survey by the Chinese Academy of Sciences."_

---

### 4. Superficial -ing Phrases (Fake Depth)

**Words to watch:** highlighting, underscoring, symbolizing, reflecting, cultivating, fostering, showcasing, emphasizing, contributing to

**Fix:** Cut or convert to a plain sentence.

- Before: _"The temple uses blue and gold colors, symbolizing the region's connection to nature, reflecting the community's heritage."_
- After: _"The temple uses blue and gold. The architect said these were chosen to reference local bluebonnets and the Gulf coast."_

---

### 5. Formulaic Challenges Sections

**Words to watch:** Despite its success, faces several challenges, Despite these challenges, Future Outlook, Challenges and Legacy

**Fix:** Replace with specific facts and events.

- Before: _"Despite its prosperity, the area faces challenges typical of urban growth. Despite these challenges, it continues to thrive."_
- After: _"Traffic congestion increased after 2015 when three new IT parks opened. The municipal corporation started a drainage project in 2022."_

---

### 6. Undue Notability Claims

**Words to watch:** has been featured in, covered by leading outlets, maintains an active social media presence, written by a leading expert

**Fix:** Cite specific coverage or cut entirely.

- Before: _"Her views have been cited in The New York Times, BBC, and The Hindu."_
- After: _"In a 2024 New York Times interview, she argued that AI regulation should focus on outcomes rather than methods."_

---

## STEP 3: FIX LANGUAGE PATTERNS

### 7. AI Vocabulary (Overused Words)

**Cut or replace:** Additionally, align with, crucial, delve, emphasize, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key (adjective), landscape (abstract), pivotal, showcase, tapestry (abstract), testament, underscore (verb), valuable, vibrant, leverage, seamless, robust, comprehensive

**Fix:** Substitute with plain, specific language.

- Before: _"Additionally, an enduring testament to Italian influence is the widespread adoption of pasta in the local culinary landscape."_
- After: _"Pasta dishes, introduced during Italian colonization, remain common — especially in the south."_

---

### 8. Copula Avoidance ("serves as" instead of "is")

**Words to watch:** serves as, stands as, marks, represents, boasts, features, offers (when substituting for "is"/"has")

**Fix:** Use "is", "are", "has", "have".

- Before: _"Gallery 825 serves as LAAA's exhibition space and boasts over 3,000 square feet."_
- After: _"Gallery 825 is LAAA's exhibition space. It has four rooms totaling 3,000 square feet."_

---

### 9. Negative Parallelisms

**Pattern:** "Not only X but Y", "It's not just about X, it's about Y", "Not merely X but Z"

**Fix:** State the point directly.

- Before: _"It's not just about the beat; it's part of the aggression and atmosphere. It's not merely a song; it's a statement."_
- After: _"The heavy beat adds to the aggressive tone."_

---

### 10. Rule of Three Overuse

**Pattern:** Ideas forced into groups of three. "Innovation, inspiration, and industry insights."

**Fix:** Use as many points as actually exist — not a forced triple.

- Before: _"The event features keynote sessions, panel discussions, and networking opportunities."_
- After: _"The event has talks and panels, with time for networking in between."_

---

### 11. Synonym Cycling (Elegant Variation)

**Pattern:** Avoiding repetition by rotating synonyms: protagonist → main character → central figure → hero

**Fix:** Repeat the original word.

- Before: _"The protagonist faces challenges. The main character overcomes obstacles. The central figure triumphs. The hero returns home."_
- After: _"The protagonist faces many challenges but eventually triumphs and returns home."_

---

### 12. False Ranges

**Pattern:** "From X to Y" where X and Y aren't on a meaningful scale.

**Fix:** List specific items plainly.

- Before: _"From the singularity of the Big Bang to the grand cosmic web, from star formation to dark matter."_
- After: _"The book covers the Big Bang, star formation, and current theories about dark matter."_

---

## STEP 4: FIX STYLE PATTERNS

### 13. Em Dash Overuse

**Fix:** Replace most em dashes with commas, periods, or restructured sentences. Keep one if it's genuinely punchy.

- Before: _"The term is promoted by Dutch institutions—not by the people themselves—even in official documents."_
- After: _"The term is promoted by Dutch institutions, not by the people themselves, even in official documents."_

---

### 14. Overuse of Boldface

**Fix:** Remove bold unless it's a technical term or genuinely critical phrase.

- Before: _"It blends **OKRs**, **KPIs**, and the **Business Model Canvas**."_
- After: _"It blends OKRs, KPIs, and the Business Model Canvas."_

---

### 15. Inline-Header Bullet Lists

**Pattern:** Bullets where each item starts with a **Bold Header:** followed by a description.

**Fix:** Convert to prose.

- Before: _"- **Performance:** Speeds improved through optimized algorithms. - **Security:** Added end-to-end encryption."_
- After: _"The update speeds up load times and adds end-to-end encryption."_

---

### 16. Title Case in Headings

**Fix:** Use sentence case for headings.

- Before: _"## Strategic Negotiations And Global Partnerships"_
- After: _"## Strategic negotiations and global partnerships"_

---

### 17. Emojis in Formal or Semi-Formal Text

**Fix:** Remove unless the context is explicitly casual or social media.

---

### 18. Curly Quotation Marks

**Fix:** Replace all curly/smart quotes `" "` with straight quotes `" "` in output.

---

## STEP 5: FIX COMMUNICATION PATTERNS

### 19. Chatbot Artifacts

**Words to watch:** Great question!, Of course!, Certainly!, I hope this helps!, Let me know if you'd like, Would you like me to, Here is a [thing] for you

**Fix:** Cut entirely. Start with the content.

- Before: _"Great question! Here is an essay on this topic. I hope this helps!"_
- After: _"The French Revolution began in 1789..."_

---

### 20. Knowledge-Cutoff Disclaimers

**Words to watch:** as of my last update, While specific details are limited, based on available information, Up to my training cutoff

**Fix:** Find the specific fact, or cut the hedged claim.

- Before: _"While specific details are not extensively documented, it appears the company was founded in the 1990s."_
- After: _"The company was founded in 1994, according to its registration documents."_

---

### 21. Sycophantic Tone

**Pattern:** Excessive affirmation, agreement, flattery.

**Fix:** Be direct and neutral.

- Before: _"Great observation! You're absolutely right that this is a complex topic."_
- After: _"The economic factors you mentioned are relevant here."_

---

## STEP 6: FIX FILLER AND HEDGING

### 22. Filler Phrases

Replace these on sight:
| Before | After |
|---|---|
| In order to achieve this | To achieve this |
| Due to the fact that | Because |
| At this point in time | Now |
| In the event that | If |
| Has the ability to | Can |
| It is important to note that | (cut it) |
| In conclusion | (cut it) |
| It should be noted that | (cut it) |

---

### 23. Excessive Hedging

**Fix:** Take a position or cut the hedge.

- Before: _"It could potentially possibly be argued that the policy might have some effect."_
- After: _"The policy may affect outcomes."_

---

### 24. Generic Positive Conclusions

**Pattern:** Vague optimistic endings that say nothing.

**Fix:** End with a specific fact, forward-looking claim, or honest assessment.

- Before: _"The future looks bright. Exciting times lie ahead as we continue our journey toward excellence."_
- After: _"The company plans to open two new locations next year."_

---

## STEP 7: FINAL AUDIT

Before delivering the output, re-read it and ask:

1. Does any sentence still sound like it was written by a chatbot?
2. Are there any remaining words from the AI vocabulary list?
3. Does it have rhythm variation, or is it metronomic?
4. Is there at least one opinion, reaction, or specific detail?
5. Would a real person write this?

If any answer raises a flag — fix it before presenting.

---

## Output Format

Provide:

1. **The rewritten text** — clean, human, ready to use
2. **A brief summary of key changes** (optional, if the user would find it useful)

Do not over-explain. Lead with the humanized text.

---

## Full Before/After Example

**Before (AI-generated):**

> Great question! Here is an essay on this topic. I hope this helps!
>
> AI-assisted coding serves as an enduring testament to the transformative potential of large language models, marking a pivotal moment in the evolution of software development. In today's rapidly evolving technological landscape, these groundbreaking tools—nestled at the intersection of research and practice—are reshaping how engineers ideate, iterate, and deliver, underscoring their vital role in modern workflows.
>
> Industry observers have noted that adoption has accelerated from hobbyist experiments to enterprise-wide rollouts. The technology has been featured in The New York Times, Wired, and The Verge. Additionally, the ability to generate documentation, tests, and refactors showcases how AI can contribute to better outcomes, highlighting the intricate interplay between automation and human judgment. 💡 Speed: Code generation is significantly faster. 🚀 Quality: Output quality has been enhanced through improved training. ✅ Adoption: Usage continues to grow. While specific details are limited based on available information, it could potentially be argued that these tools might have some positive effect.

**After (humanized):**

> AI coding assistants speed up certain tasks. In a 2024 Google study, developers using Codex completed simple functions 55% faster than a control group — but showed no improvement on debugging or architectural decisions.
>
> The tools are good at boilerplate: config files, test scaffolding, repetitive refactors. They are bad at knowing when they're wrong. I've mass-accepted suggestions that compiled, passed lint, and still did the wrong thing because I stopped paying attention.
>
> The productivity claims are genuinely hard to verify. GitHub says Copilot users "accept 30% of suggestions," but acceptance isn't correctness, and correctness isn't value. The 2024 Uplevel study found no statistically significant difference in pull-request throughput between teams with and without AI assistants.
>
> None of this means the tools are useless. It means they are tools. They don't replace judgment, and they don't eliminate the need for tests.

---

## Reference

Based on [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup, and informed by the open-source humanizer skill community.

> "LLMs use statistical algorithms to guess what should come next. The result tends toward the most statistically likely result that applies to the widest variety of cases." — Wikipedia, Signs of AI writing
