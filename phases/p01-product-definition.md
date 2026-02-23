# PHASE 01: PRODUCT DEFINITION + POSITIONING
# Maps to: MASTER.md SECTION 1 — Product Definition + Positioning
# Guidelines: founder.md
# Consolidates: old P01 (idea intake) + brand name and positioning from old P03

---

## LOAD INSTRUCTIONS

1. Read `projects/[slug]/guidelines/founder.md` — internalize founder profile, constraints, preferences
2. Read `projects/[slug]/state.json` — confirm p01 status is IN_PROGRESS
3. Read `projects/[slug]/MASTER.md` Section 1 header (do not read other sections)

---

## EXECUTION INSTRUCTIONS

### COLLABORATIVE MODE — Ask These Questions First

Present all questions in a single message. Wait for complete response before proceeding.

```
Phase 1: Product Definition + Positioning — Clarifying Questions

1. Who is the exact user? Describe them in one sentence (demographic, role, problem they have right now).

2. What is the core problem in their own words? Not your solution — their pain.

3. What are you NOT building? Name at least 2 things explicitly out of scope.

4. Why now? What makes this the right time to build this product?

5. What's the one thing that makes this different from everything else that exists?

6. Do you have a product name in mind? (If yes, provide it. If no, I'll generate 3 options and pick the strongest.)

7. What feeling should the brand create in 3 words? (e.g., "calm, expert, fast" or "bold, playful, direct")
```

Incorporate answers verbatim where relevant. Do not paraphrase user answers in Section 1.

### AUTONOMOUS MODE — Proceed With These Defaults

- Extract user from the raw idea
- Infer problem from the category (productivity, marketing, dev tools, etc.)
- Assume MVP scope: single core use case, no enterprise features
- Assume digital product: web-based, self-serve, no sales motion
- Generate 3 brand name options from product concept, pick the strongest
- Derive positioning from product category and implied differentiator
- Flag all inferences in [ASSUMPTIONS MADE]

---

## OUTPUT FORMAT

Write the following to MASTER.md SECTION 1. Replace all [placeholders]. Do not include placeholder brackets in output.

```markdown
## [LOCKED — P01] SECTION 1: PRODUCT DEFINITION + POSITIONING

### 1.1 Raw Idea
[Exact text of raw_idea from state.json — unmodified]

### 1.2 Refined Problem Statement
[2-4 sentences. Specific user. Specific pain. Stakes of not solving it.]

### 1.3 Target User
- Who: [one-sentence demographic + role description]
- Context: [when/where does this problem occur for them]
- Sophistication: [technical | semi-technical | non-technical]
- Current workaround: [what they do today to solve this problem]

### 1.4 Core Value Proposition
[One sentence. Format: "For [user], [Product] is the [category] that [key benefit] because [differentiator]."]

### 1.5 Product Scope
IN SCOPE:
- [Feature/capability 1]
- [Feature/capability 2]
- [Feature/capability 3]

OUT OF SCOPE (explicitly):
- [Exclusion 1]
- [Exclusion 2]
- [Exclusion 3]

### 1.6 Brand Name
- Selected name: [Name]
- Domain availability: [domain.com status — note if unknown, flag as assumption]
- Name rationale: [2 sentences on why this name works for this product and market]
- Rejected alternatives (if generated): [Name 1 — reason] | [Name 2 — reason]

### 1.7 Positioning Statement
[For [target user] who [problem/need], [Brand] is the [category] that [key benefit]. Unlike [primary competitor], [Brand] [key differentiator].]
```

---

## LOCK INSTRUCTIONS

After writing SECTION 1 to MASTER.md:

1. Update MASTER.md section header: `## [LOCKED — P01] SECTION 1: PRODUCT DEFINITION + POSITIONING`
2. Update STATUS TRACKER table: P01 row -> LOCKED | [timestamp]
3. Append [ASSUMPTIONS MADE] block with all assumptions listed
4. Append [PHASE SUMMARY] — 200 words max, covering: user, problem, value prop, scope, brand name, positioning statement. Use this exact format:
   ```
   [Narrative paragraph — max 150 words covering user, problem, value prop, scope, brand name, positioning]

   Key Decisions:
   - [topic]: [choice made]
   - [topic]: [choice made]
   (one line per binding choice — e.g., "Target user: indie freelancers, not enterprise", "Brand name: Versa", "Scope: web-only, no mobile app")
   ```
5. Update `projects/[slug]/state.json`:
   - `phases.p01_product_definition.status` = "LOCKED"
   - `phases.p01_product_definition.locked_at` = [timestamp]
   - `phases.p01_product_definition.assumptions_made` = [list]
   - `product.last_updated` = [timestamp]
   - `system_status` = "PLANNING"
6. Report: `Phase 1 LOCKED — Product Definition + Positioning complete. Proceeding to Phase 2.`
7. Begin P02 immediately.
