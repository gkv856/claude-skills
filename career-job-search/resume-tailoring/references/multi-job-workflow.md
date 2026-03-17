# Multi-Job Resume Tailoring Workflow

## Table of Contents
1. Overview
2. Phase 0: Intake & Batch Initialization
3. Phase 1: Aggregate Gap Analysis
4. Phase 2: Shared Experience Discovery
5. Phase 3: Per-Job Processing
6. Phase 4: Batch Finalization
7. Processing Modes
8. Incremental Additions
9. Error Handling & Edge Cases

---

## 1. Overview

Handles 3–5 similar job applications efficiently by consolidating experience discovery while maintaining per-job research depth.

**Architecture:** Shared Discovery + Per-Job Tailoring

**Time savings:**
- 3 jobs: ~40 min vs ~45 min sequential (11% savings)
- 5 jobs: ~55 min vs ~75 min sequential (27% savings)
- Incremental additions: even faster (skip already-answered gaps)

**When to use:** Small batches of moderately similar roles (60%+ requirement overlap). If jobs are very diverse (<40% overlap), suggest splitting into separate batches.

## 2. Phase 0: Intake & Batch Initialization

Collect all job descriptions. For each job, gather: JD text or URL, company name, role title, priority (high/medium/low), and optional notes.

Quick-parse each JD to extract: must-have requirements, nice-to-have requirements, technical skills, soft skills, domain areas. This is lightweight extraction — full research happens per-job later.

Run the standard library initialization (Phase 0 from main SKILL.md) once for the entire batch.

Present batch summary: "Batch initialized with {N} jobs: [list each with company, role, priority]. Next: aggregate gap analysis. Continue?"

## 3. Phase 1: Aggregate Gap Analysis

Goal: Build a unified gap list across all jobs for an efficient shared discovery session.

**Process:**
1. For each job's requirements, search the library for matches using the scoring algorithm (see `matching-strategies.md`)
2. Flag anything scoring below 60% as a gap
3. Deduplicate gaps across jobs — "Kubernetes" appearing in 3 JDs is one gap, not three
4. Prioritize: Critical (3+ jobs), Important (2 jobs), Job-specific (1 job)

**Present to user:**
```
COVERAGE SUMMARY:
- Job 1 ({Company}): {X}% coverage, {N} gaps
- Job 2 ({Company}): {X}% coverage, {N} gaps
...

AGGREGATE GAPS ({total} total, {unique} unique after dedup):
- {N} critical gaps (appear in 3+ jobs)
- {N} important gaps (appear in 2 jobs)
- {N} job-specific gaps

Estimated discovery time: {X} minutes.
Options: (1) Start discovery, (2) Skip discovery, (3) Review gaps first
```

## 4. Phase 2: Shared Experience Discovery

Run ONE discovery session covering gaps for ALL jobs. Use the branching interview methodology from `branching-questions.md` with multi-job context (see Section 5 in that file).

**Order:** Address critical gaps first (highest leverage), then important, then job-specific.

**Key difference from single-job:** After each discovery, tag which jobs benefit. An experience might address a gap in 3 jobs or only 1.

**After discovery, present summary:**
```
DISCOVERY RESULTS:
- {N} new experiences captured
- Critical gaps resolved: {N}/{total}
- Updated coverage:
  - Job 1: {old}% → {new}%
  - Job 2: {old}% → {new}%
  ...
```

## 5. Phase 3: Per-Job Processing

Process each job sequentially through the single-job phases 1–4 (research, template, assembly, generation), using the enriched library that now includes all discoveries.

Before starting, ask user about processing mode:

**Interactive mode (default):** Checkpoints at each phase per job. Best for high-priority applications.

**Express mode:** Minimal checkpoints — only stop for critical decisions. Auto-select recommended options. Best for lower-priority applications after the user has seen the pattern from interactive processing.

**Per job:**
1. Research: company + role benchmarking (unique per job)
2. Template: optimized structure using enriched library
3. Assembly: match content with confidence scores (benefits from discoveries)
4. Generation: MD + DOCX + report

## 6. Phase 4: Batch Finalization

Present all generated resumes together for batch review.

**Batch summary includes:**
- Per-job: coverage %, direct match %, key differentiators, files generated
- Cross-job: shared experiences used, unique positioning per job
- Overall: total discoveries, library enrichment

**Review options:**
```
For each job:
  ✓ APPROVE — add to library
  ✗ REJECT — don't save
  ↻ REVISE — request changes (collect feedback, loop back)

Or batch actions:
  APPROVE ALL / APPROVE SELECTED / REVISE SPECIFIC JOBS
```

## 7. Processing Modes

**Interactive (default):**
- Full checkpoints: success profile, template, assembly mapping
- User reviews and approves each phase
- Best for: first job, high-priority applications, learning the workflow

**Express:**
- Reduced checkpoints: only flag critical decisions or low-confidence situations
- Auto-select recommended options where confidence is high
- Best for: subsequent similar jobs, lower-priority applications
- User can interrupt express mode at any time

Offer express mode after the first job completes successfully in interactive mode:
"Job 1 is done. For the remaining jobs, would you like interactive mode (same level of review) or express mode (faster, I'll use recommended options and only stop for critical decisions)?"

## 8. Incremental Additions

Users can add jobs to a completed batch later. When this happens:

1. Load the existing batch state and enriched library
2. Collect new JDs and quick-parse them
3. Run incremental gap analysis: compare new jobs' requirements against the ALREADY-ENRICHED library (which includes all previous discoveries)
4. Only discover for genuinely NEW gaps — don't re-ask questions already answered
5. Process new jobs through per-job phases
6. Update batch summary

**Key principle:** Never re-ask the user about gaps already addressed. Previous discoveries persist and benefit new jobs automatically.

**Present:**
```
INCREMENTAL ADDITION:
- New jobs: {N}
- New gaps found: {N} (already covered: {N} from previous batch)
- Estimated discovery time: {X} minutes (vs {Y} if starting fresh)
```

## 9. Error Handling & Edge Cases

### Jobs are too diverse (<40% overlap)
Suggest splitting: "These jobs are quite different. I recommend splitting into sub-batches by role type for more efficient discovery. Batch A: {similar jobs}, Batch B: {other similar jobs}, Single: {outlier}."

### Discovery reveals experience relevant to only some jobs
Tag it per-job. Ask: "This addresses Jobs 1 and 2 but not Job 3. Should I explore further for Job 3, or move on?"

### One job's research fails
Don't block the batch. Fall back to JD-only analysis for that job, process the others normally. "Job 3 ({Company}) has limited research data. Proceeding with JD-only analysis. The other jobs have full research."

### User wants to add/remove jobs mid-process
**Add:** Collect new JD, quick-parse, run incremental gap analysis, discover if needed, process.
**Remove:** Archive the job's files, keep its discoveries in the library (they may help other jobs). "Removing Job 2. Its discovered experiences remain available for other jobs."

### Batch interrupted
Auto-save batch state after each major milestone. On resume: "Your batch was interrupted. Completed: Jobs 1, 2. In progress: Job 3 (template approved). Pending: Jobs 4, 5. Picking up where we left off."

### No gaps found (library already covers everything)
"All jobs are well-covered by your existing library (coverage: {X}%+ across all jobs). No discovery session needed. Proceeding directly to per-job processing."

### Conflicting library updates
If user approves some jobs but not others: offer individual approval (add approved jobs to library now, pending jobs later) or batch approval (wait until all finalized).

### Recovery principles
1. Never lose progress — save state frequently
2. Partial success is success — some jobs completing is better than none
3. Transparent failures — always explain what happened and present options
4. Graceful degradation — fall back rather than fail
5. User control — always present options, never force a path
