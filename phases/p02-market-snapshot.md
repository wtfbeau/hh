# PHASE 02: MARKET SNAPSHOT + SEO KEYWORDS
# Maps to: MASTER.md SECTION 2 — Market Snapshot + SEO Keywords
# Guidelines: founder.md, seo.md
# Consolidates: old P02 (compressed — no TAM/SAM/SOM, no buyer journey analysis) + GTM snapshot from old P04

---

## LOAD INSTRUCTIONS

1. Read `projects/[slug]/guidelines/founder.md`
2. Read `projects/[slug]/guidelines/seo.md` (if exists)
3. Read MASTER.md [PHASE SUMMARY] from SECTION 1 — use summary, not full section
4. Confirm p01 status = LOCKED before proceeding

**Key Decisions Protocol:** Extract and internalize the 'Key Decisions:' sublist from each summary. These are binding choices from prior phases. Any output that contradicts a Key Decision triggers the CONTRADICTION protocol (CLAUDE.md Section 4).

---

## EXECUTION INSTRUCTIONS

### COLLABORATIVE MODE — Ask These Questions First

```
Phase 2: Market Snapshot + SEO Keywords — Clarifying Questions

1. Who are your top 3 known competitors? (Direct and indirect.)

2. What do users hate most about existing solutions? (If you know — skip if unsure.)

3. What existing SEO assets do you have? (Domain, backlinks, content — or starting from zero?)

4. What's your primary acquisition plan for the first 100 users? (Channel + 1-line tactic.)

5. Primary keyword you want this product to rank for? (Best guess is fine.)
```

### AUTONOMOUS MODE — Defaults

- Identify 3 likely competitors based on product category from Section 1
- Identify 3 positioning gaps from competitor weaknesses
- Derive 5-10 keyword-to-page assignments from product value proposition and target user intent
- 3-bullet GTM snapshot: first 100 users channel, positioning wedge, competitive moat
- Read `budget_constraint` from founder.md. If recommended primary channel requires spend exceeding that constraint: flag as WARN and recommend organic alternative. If no budget field: assume bootstrapped, flag in [ASSUMPTIONS MADE].
- Flag all inferences in [ASSUMPTIONS MADE]

---

## OUTPUT FORMAT

```markdown
## [LOCKED — P02] SECTION 2: MARKET SNAPSHOT + SEO KEYWORDS

### 2.1 Competitor Table
| Competitor | Type | Strength | Weakness | Pricing |
|------------|------|----------|----------|---------|
| [Name] | Direct/Indirect | [1-2 words] | [1-2 words] | [range] |
| [Name] | Direct/Indirect | [1-2 words] | [1-2 words] | [range] |
| [Name] | Direct/Indirect | [1-2 words] | [1-2 words] | [range] |

### 2.2 Positioning Gaps
- Gap 1: [specific unmet need + evidence it exists]
- Gap 2: [specific unmet need + evidence it exists]
- Gap 3: [specific unmet need + evidence it exists]

### 2.3 Keyword Map
| Keyword | Est. Volume | Intent | Page Assignment |
|---------|-------------|--------|-----------------|
| [keyword] | [X/mo] | [informational/commercial/transactional] | [page route] |
| [keyword] | [X/mo] | [intent] | [page route] |
(5-10 rows total — primary keyword first, then secondary, then long-tail)

### 2.4 GTM Snapshot
- First 100 users: [primary channel + specific 1-line tactic]
- Positioning wedge: [specific segment we own first]
- Competitive moat: [what makes switching away costly over time]
- Budget fit: [COMPATIBLE | WARN — channel requires $X/mo but budget is $Y — alternative: [channel]]
```

---

## LOCK INSTRUCTIONS

After writing SECTION 2 to MASTER.md:

1. Update section header: `## [LOCKED — P02] SECTION 2: MARKET SNAPSHOT + SEO KEYWORDS`
2. Update STATUS TRACKER: P02 row -> LOCKED | [timestamp]
3. Append [ASSUMPTIONS MADE] block
4. Append [PHASE SUMMARY] — 200 words max: top 3 competitors, key positioning gap, primary keyword cluster, GTM approach. Use this exact format:
   ```
   [Narrative paragraph — max 150 words covering competitors, positioning gaps, keyword map highlights, GTM snapshot]

   Key Decisions:
   - [topic]: [choice made]
   - [topic]: [choice made]
   (one line per binding choice — e.g., "Primary channel: SEO-first, no paid acquisition", "Positioning wedge: solo developers, not agencies")
   ```
5. Update `projects/[slug]/state.json`:
   - `phases.p02_market_snapshot.status` = "LOCKED"
   - `phases.p02_market_snapshot.locked_at` = [timestamp]
   - `phases.p02_market_snapshot.assumptions_made` = [list]
   - `product.last_updated` = [timestamp]
6. Report: `Phase 2 LOCKED — Market Snapshot + SEO Keywords complete. Proceeding to Phase 3.`
7. Begin P03 immediately.
