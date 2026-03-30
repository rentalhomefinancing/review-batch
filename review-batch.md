---
name: review-batch
description: "Adversarial review pipeline for batch operations: pilot → devil's advocate → debate → execute → verify. Use before any batch touching 20+ pages."
argument-hint: "<task description>"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - Agent
  - AskUserQuestion
  - TaskCreate
  - TaskUpdate
---
<objective>
Run an adversarial review pipeline before executing a large batch operation. This process catches systemic errors before they scale to hundreds of pages.

**Origin:** On 2026-03-30, this process caught 5 critical issues (wrong character math, double-pipe separators, jargon abbreviations, keyword cannibalization, mobile line-wrapping) that would have shipped to 365 pages without it. It added ~10 minutes but saved hours of rollback.
</objective>

<phases>

## Phase 1: Scope Check
Before anything else, verify the scope with the user:
1. If the task references external tool data (Bing, GSC, analytics), check the total crawled/indexed count
2. Present: "Tool X flagged N pages out of M total. My scan found Y pages below threshold. Which scope?"
3. Do NOT proceed until the user confirms scope
4. Record the confirmed scope for Phase 6 verification

## Phase 2: Rollback Point
1. Create a git tag: `pre-{task-slug}` (e.g., `pre-title-h1-optimization`)
2. Confirm the tag was created
3. If Hugo templates need changes, make them now, build, verify the site renders, commit separately

## Phase 3: Pilot
1. Spawn 1 agent to process 10 diverse samples across different sections
2. Samples should cover the most common page types + edge cases
3. The pilot agent must follow the exact rules that batch agents will use
4. Output: a table showing before/after values for each sample

## Phase 4: Devil's Advocate
1. Spawn 1 agent with explicit instructions to be critical
2. The DA reviews ALL 10 pilot samples and evaluates:
   - Does each change meet the stated rules?
   - Could any change hurt SEO, UX, accessibility, or performance?
   - Are there cannibalization risks between pages?
   - Does the approach work for ALL page types, not just the samples?
   - Are there template/downstream effects the pilot didn't consider?
3. Output: structured report with APPROVED items, FLAGGED items, STRATEGY CONCERNS, and RECOMMENDATIONS
4. If zero strategy concerns → skip Phase 5, go to Phase 6
5. If any strategy concerns → proceed to Phase 5

## Phase 5: Three-Agent Debate
Spawn 3 specialist agents, each taking an independent position on every contested decision:

**Agent roles (adapt to the task type):**

For SEO/content tasks:
- SEO technician: algorithm evidence, Google/Bing docs, ranking signals
- UX/CTR specialist: click behavior, readability, mobile rendering, social sharing
- Pragmatic architect: implementation cost, maintenance burden, template scope

For code/design tasks:
- Quality engineer: correctness, edge cases, regressions
- Performance specialist: load time, rendering, bundle size
- Maintainability advocate: code clarity, future changes, DRY principles

Each agent must:
- State a clear position on each contested decision (no hedging)
- Explain why with evidence
- Vote approve/dissent on each item

After all 3 complete:
1. Tally votes (2-1 or 3-0) for each decision
2. Write a consensus report documenting: decision, votes, reasoning, final rule
3. Present to user for approval before Phase 6
4. Save the report as `{task-slug}-debate-report.md`

## Phase 6: Batch Execution
1. Spawn N parallel agents, grouped by section/scope
2. Each agent prompt MUST include:
   - The validated rules from Phase 5 consensus (or Phase 4 if no debate needed)
   - The confirmed scope from Phase 1
   - Any cannibalization prevention data (e.g., existing titles list per section)
   - Explicit instructions on which fields/elements to change and which to leave alone
3. Wait for all agents to complete
4. Report progress as agents finish

## Phase 7: Verification
This is the most critical phase. Spawn verification agents that audit the batch output independently.

**Verification agents do NOT fix problems — they only report them.**

Spawn parallel verification agents, one per major section or concern area:

### 7a: Rules Compliance Agent
- Re-read every file that was changed
- For each file, verify ALL rules from the consensus were followed:
  - Character counts within specified ranges
  - Correct separators used (no banned characters)
  - Required fields present and properly formatted
  - YAML syntax valid (quoted values, no broken front matter)
  - No banned words/phrases (AI slop list, banned abbreviations)
- Output: list of violations with file path, rule broken, actual value

### 7b: Regression Agent
- Build the site with Hugo — does it compile without errors?
- Spot-check 20 rendered pages across sections:
  - Does the title tag render correctly in `<title>`?
  - Does the H1 render correctly on the page?
  - Does schema.org data contain the right values?
  - Do og:title and twitter:title render correctly?
  - Are Related Articles cards showing properly?
- Check for broken YAML: grep for unquoted colons, unclosed quotes, malformed front matter
- Output: list of regressions with file path and description

### 7c: Quality Agent
- Read 30 random changed files across all sections
- For each, evaluate:
  - Does the content accurately reflect the page topic? (read enough body content to verify)
  - Is the writing quality professional and specific? (no generic filler)
  - Are keywords natural, not stuffed?
  - Would a human editor approve this?
- Check for cannibalization: sort all titles/H1s alphabetically, flag any pairs that target the same search intent
- Output: quality score (pass/flag/fail per file) + cannibalization report

### 7d: Diff Scope Agent
- Run `git diff --stat` against the rollback tag
- Verify ONLY the intended files were changed
- Verify ONLY the intended fields within each file were changed (e.g., if the task was "update title and h1", check that description, date, content body, etc. were NOT modified)
- Flag any unexpected changes (files outside scope, fields that shouldn't have been touched)
- Output: scope compliance report

### Verification Thresholds
After all verification agents report:
- **0 violations across all agents** → proceed to deploy
- **1-5 minor violations** (off-by-1 char, cosmetic) → fix inline, then deploy
- **6+ violations OR any major violations** (wrong fields changed, broken YAML, content mismatches) → present report to user, ask whether to fix or rollback
- **Any regression** (Hugo build failure, broken rendering) → fix before deploy, never deploy broken

## Phase 8: Deploy
Only after Phase 7 passes:
1. Hugo build
2. Git commit with descriptive message referencing the task
3. Git push
4. Rsync deploy (with standard exclusions: data/, .htpasswd, audits/)
5. Deploy CSS
6. Update any audit tickets to reflect completion

</phases>

<rules>
- NEVER skip Phase 1 (scope check) or Phase 7 (verification)
- Phase 5 (debate) can be skipped if the DA finds zero strategy concerns
- Always create the rollback tag before any content changes
- Verification agents must be SEPARATE from execution agents — they audit independently
- The verification phase should catch what the execution agents missed, not rubber-stamp their work
- If verification finds issues, fix them and re-verify the fixes (not the whole batch)
- Save all reports (DA report, debate report, verification report) for future reference
</rules>
