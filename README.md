# Review Batch — Adversarial Review Pipeline for Claude Code

A Claude Code skill that runs an adversarial review pipeline before executing large batch operations. Catches systemic errors before they scale to hundreds of files.

## Why This Exists

On a 430-page production website, a batch SEO update was about to ship 5 critical issues to 365 pages:
- Wrong character math (template suffix not accounted for)
- Double-pipe separators triggering Google title rewrites
- Jargon abbreviations searchers don't use
- Keyword cannibalization between sections
- Mobile line-wrapping from oversized headings

A 10-minute adversarial review caught all 5 before scaling. Without it, the entire batch would have required rollback and redo.

## The Pipeline

```
Phase 1: Scope Check     — Verify data counts with user, don't assume scale
Phase 2: Rollback Point   — Git tag + template changes
Phase 3: Pilot            — 1 agent processes 10 diverse samples
Phase 4: Devil's Advocate — 1 agent critically reviews all 10 samples
Phase 5: Debate           — 3 specialist agents vote on contested decisions
Phase 6: Batch Execution  — N parallel agents with validated rules
Phase 7: Verification     — 4 parallel agents independently audit output
Phase 8: Deploy           — Only after verification passes
```

## Verification Phase (the most important part)

Phase 7 spawns 4 independent verification agents that audit the batch output. They do NOT fix problems — they only report them.

### 7a: Rules Compliance Agent
Re-reads every changed file. Verifies all consensus rules were followed: character counts, separators, required fields, YAML syntax, banned words.

### 7b: Regression Agent
Builds the project, spot-checks 20 rendered pages across sections. Checks for broken templates, schema data, metadata rendering, YAML syntax errors.

### 7c: Quality Agent
Reads 30 random changed files. Evaluates content accuracy, writing quality, keyword naturalness. Runs cannibalization check across all titles.

### 7d: Diff Scope Agent
Compares against rollback tag. Verifies only intended files and fields were changed. Flags anything outside scope.

### Verification Thresholds
| Result | Action |
|--------|--------|
| 0 violations | Deploy |
| 1-5 minor | Fix inline, then deploy |
| 6+ or any major | Report to user, ask whether to fix or rollback |
| Any regression | Fix before deploy, never deploy broken |

## Debate Agent Roles

The skill ships with two role sets. Pick the one that matches your task:

**SEO / Content tasks:**
- SEO technician — algorithm evidence, search engine docs, ranking signals
- UX/CTR specialist — click behavior, readability, mobile rendering
- Pragmatic architect — implementation cost, maintenance burden

**Code / Design tasks:**
- Quality engineer — correctness, edge cases, regressions
- Performance specialist — load time, rendering, bundle size
- Maintainability advocate — code clarity, future changes, DRY principles

## Installation

### As a project command (recommended)

Copy the skill file into your project's Claude commands directory:

```bash
mkdir -p .claude/commands
cp review-batch.md .claude/commands/review-batch.md
```

Then invoke with `/review-batch <task description>`.

### As a global command

```bash
mkdir -p ~/.claude/commands
cp review-batch.md ~/.claude/commands/review-batch.md
```

## Usage

```
/review-batch Rewrite all meta descriptions to 150-155 characters
/review-batch Update H1 headings to include secondary keywords
/review-batch Add structured data to all article pages
/review-batch Migrate inline styles to Tailwind classes
```

The skill will walk through each phase, asking for confirmation at scope check and after the debate before scaling.

## When to Use

- Any batch operation touching 20+ files
- Content rewrites (titles, descriptions, H1s, schema)
- SEO changes across multiple pages
- Design pattern updates (CTAs, hero blocks, card layouts)
- Code refactors across many files
- Anything where agent instructions involve judgment calls

## When NOT to Use

- Simple find-and-replace (no judgment needed)
- Single-file changes
- Batches under 20 files
- Changes with clear pass/fail criteria (adding a CSS class, fixing a typo)

## License

MIT
