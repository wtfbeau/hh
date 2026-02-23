# PHASE 07: PRE-BUILD STRESS TEST
# Maps to: MASTER.md SECTION 7 — Pre-Build Stress Test
# Guidelines: ALL available guidelines
# Consolidates: old P09 (compressed to 4 checks — business model and copy/SEO validation removed)
# NOTE: This is the quality gate. Read everything before writing output.

---

## LOAD INSTRUCTIONS

1. Read ALL available guidelines from `projects/[slug]/guidelines/`:
   - founder.md, seo.md, ux.md, brand.md, copy.md, tech.md
2. Read MASTER.md SECTIONS 1-6 IN FULL — not just summaries:
   - SECTION 1: Product Definition + Positioning
   - SECTION 2: Market Snapshot + SEO Keywords
   - SECTION 3: Brand Identity
   - SECTION 4: Product Strategy + MVP Spec
   - SECTION 5: Copy + SEO
   - SECTION 6: Technical Architecture + Build Manifest
3. Confirm p06 status = LOCKED before proceeding

---

## EXECUTION INSTRUCTIONS

### COLLABORATIVE MODE — Present Findings Interactively

Run the full stress test (Checks 1-4 below). Then present findings to the user before writing output:

```
Phase 7: Pre-Build Stress Test — Findings Review

Stress test complete. [N] issues found across [N] categories.

BLOCKING ISSUES ([N]):
[List each RED/FAIL item with section reference]

WARNINGS ([N]):
[List each WARN item with section reference]

For each blocking issue:
  A) Unlock the relevant phase now and revise before build
  B) Accept the risk and proceed (downgraded to warning)
  C) Mark as intentional and exclude from rating

Type your choice for each issue, or ACCEPT ALL WARNINGS to proceed with all non-blocking issues accepted.
```

Wait for user response. Update confidence rating based on decisions before writing Section 7 output.

### AUTONOMOUS MODE

Proceed directly through all checks. Surface all findings in Section 7 output without interactive review.

---

**Stress test protocol (4 checks):**

**Check 1: Cross-Phase Coherence (6 pairs)**
| Pair | What to Verify |
|------|----------------|
| S1 User vs S4 UX complexity | Does page count and component complexity match user sophistication? |
| S1 Scope vs S6 Manifests | Are all in-scope features represented in the build manifests? |
| S3 Brand vs S5 Copy tone | Does copy tone match brand voice attributes from Section 3? |
| S4 MVP vs S6 Frontend Manifest | Are all MVP features from Section 4.3 covered by files in Section 6.7? |
| S4 Pages vs S6 Manifest files | Every page in Section 4.5 has a corresponding page file in Group 7 of Section 6.7? |
| S5 Meta tags vs S6 Pages | Meta tag count in Section 5.1 equals page count in Section 4.5? |

**Check 2: Technical Feasibility**
- Is the stack appropriate for the product type and complexity from Section 4?
- Are any integrations in Section 6.5 known to have high implementation complexity?
- Can the data models in Section 6.3 support all the user flows from Section 4.6?
- Are there any missing API endpoints required by the user flows?

**Check 3: Manifest Completeness and Risk Flags**
- Every component from Section 4.8 draft appears in Section 6.7 Frontend Manifest
- Every integration from Section 6.5 appears in Section 6.8 Backend Manifest with wiring documented
- Every environment variable used in any planned component has a corresponding entry in Section 6.6
- BACKEND INTEGRATION POINT comments are documented in Section 6.8 "Files to Modify" table
- Rate each integration: LOW / MED / HIGH complexity with specific concern or confirmation

**Check 4: Scope and Complexity**
Rate build using these thresholds:
- **SIMPLE**: 1-15 frontend files, 0-1 integrations, no auth, no database. Single session.
- **MODERATE**: 16-30 frontend files, 2-3 integrations, auth OR database. Single session.
- **COMPLEX**: 31-50 frontend files, 3-4 integrations, auth AND database, OR payments. 1-2 sessions.
- **VERY COMPLEX**: 50+ frontend files, 5+ integrations, or multiple complex systems combined. Multiple sessions.

Checks:
- Is the frontend manifest realistic to build in a single session?
- Are there hidden complexity multipliers (auth + payments + email = complex)?
- Are dependency relationships between files correct in the manifest?
- Flag if frontend manifest > 50 files

---

## CONFIDENCE ASSESSMENT

**GREEN**: Proceed with confidence. Cross-phase coherence verified. Manifests complete. No blocking issues.

**YELLOW**: Proceed with caution. [N] non-blocking issues. Specific items listed. Build may require rework in flagged areas.

**RED**: Do not proceed. [N] blocking issues. Sections [X] require revision before build can begin.

---

## OUTPUT FORMAT

```markdown
## [LOCKED — P07] SECTION 7: PRE-BUILD STRESS TEST

### 7.1 Cross-Phase Coherence Check

| Check | Status | Finding |
|-------|--------|---------|
| S1 User vs S4 UX complexity | [PASS/WARN/FAIL] | [finding] |
| S1 Scope vs S6 Manifests | [PASS/WARN/FAIL] | [finding] |
| S3 Brand vs S5 Copy tone | [PASS/WARN/FAIL] | [finding] |
| S4 MVP vs S6 Frontend Manifest | [PASS/WARN/FAIL] | [finding] |
| S4 Pages vs S6 Manifest files | [PASS/WARN/FAIL] | [finding] |
| S5 Meta tags vs S6 Pages | [PASS/WARN/FAIL] | [finding] |

**Issues Requiring Attention:**
- [Issue or "No coherence issues found"]

### 7.2 Technical Feasibility

**Stack Assessment:** [APPROPRIATE | OVER-ENGINEERED | UNDER-POWERED]
- [Specific observation]

**Integration Risk:**
- [Integration 1]: [LOW/MED/HIGH] — [specific concern or confirmation]
- [Integration 2]: [LOW/MED/HIGH] — [specific concern or confirmation]

**Data Model Coverage:**
- [Gap identified or "All user flows covered by existing models"]

**Missing API Coverage:**
- [Missing endpoint or "None identified"]

### 7.3 Manifest Risk Flags

**Frontend Manifest (Section 6.7):**
- [Risk flag or "Complete — all components and pages accounted for"]

**Backend Manifest (Section 6.8):**
- [Integration]: [risk flag or "Wiring documented"]
- BACKEND INTEGRATION POINT coverage: [complete | [N] points undocumented in Files to Modify table]

**Environment Variables:**
- [Variable gap or "All env vars in Section 6.6 mapped to source"]

### 7.4 Confidence Assessment

**RATING: [GREEN | YELLOW | RED]**

[2-3 sentence justification of the rating.]

[If YELLOW: list N issues warranting caution but not blocking build]
[If RED: list N blocking issues — each must be resolved before APPROVE BUILD]

**Recommendations:**
[If GREEN: "No action required. Type APPROVE BUILD to begin the frontend build."]
[If YELLOW: bullet list of optional improvements with benefit of each]
[If RED: checkbox list — each item: "[ ] Unlock phase [N] and revise [specific content]"]
```

---

## LOCK INSTRUCTIONS

After writing SECTION 7 to MASTER.md:

1. Update section header: `## [LOCKED — P07] SECTION 7: PRE-BUILD STRESS TEST`
2. Update STATUS TRACKER: P07 row -> LOCKED | [timestamp]
3. Append [ASSUMPTIONS MADE] block
4. Append [PHASE SUMMARY] — 200 words max: confidence rating with justification, top issues found, build complexity rating. Use this exact format:
   ```
   [Narrative paragraph — max 150 words covering confidence rating, key issues, complexity rating]

   Key Decisions:
   - Confidence rating: [GREEN | YELLOW | RED]
   - Build complexity: [SIMPLE | MODERATE | COMPLEX | VERY COMPLEX]
   - [any phase revision triggered by stress test]: [description]
   ```
5. Update `projects/[slug]/state.json`:
   - `phases.p07_stress_test.status` = "LOCKED"
   - `phases.p07_stress_test.locked_at` = [timestamp]
   - `phases.p07_stress_test.assumptions_made` = [list]
   - `system_status` = "AWAITING_APPROVAL"
   - `product.last_updated` = [timestamp]
6. If confidence = RED: report the blocking issues. Do NOT advance to the Planning Approval Gate. Wait for user to unlock and revise relevant phases.
7. If confidence = GREEN or YELLOW: trigger PLANNING APPROVAL GATE (CLAUDE.md Section 6).
