# PHASE 05: COPY + SEO
# Maps to: MASTER.md SECTION 5 — Copy + SEO
# Guidelines: copy.md, seo.md, brand.md
# Consolidates: old P06 (compressed — 1 hero option instead of 2; keyword strategy absorbed into Section 2.3)

---

## LOAD INSTRUCTIONS

1. Read `projects/[slug]/guidelines/copy.md` (if exists)
2. Read `projects/[slug]/guidelines/seo.md` (if exists)
3. Read `projects/[slug]/guidelines/brand.md` (if exists)
4. Read MASTER.md [PHASE SUMMARY] from SECTION 1 (product definition, value prop, positioning)
5. Read MASTER.md [PHASE SUMMARY] from SECTION 2 (keyword map — use keyword-to-page assignments from 2.3)
6. Read MASTER.md [PHASE SUMMARY] from SECTION 3 (brand voice, messaging pillars)
7. Read MASTER.md [PHASE SUMMARY] from SECTION 4 (page inventory, CTAs, user flows)
8. Confirm p04 status = LOCKED before proceeding

**Key Decisions Protocol:** Extract and internalize the 'Key Decisions:' sublist from each summary. Copy tone must match brand voice from Section 3. CTAs must match primary actions from Section 4. Meta tags must cover every page in Section 4.5 page inventory — one row per page, no exceptions.

---

## EXECUTION INSTRUCTIONS

### COLLABORATIVE MODE — Ask These Questions First

```
Phase 5: Copy + SEO — Clarifying Questions

1. What's the single most important thing a user must understand in the first 5 seconds on the home page?

2. What objection kills the most deals? (The thing people think before they bounce or don't buy.)

3. Do you have any testimonials or social proof already? (Names, quotes, logos, metrics — anything real.)

4. Any specific tone note that matters most to you?
```

### AUTONOMOUS MODE — Defaults

- Derive headline from Section 1 value proposition + positioning statement
- Address primary objection based on competitor weaknesses from Section 2
- Generate placeholder testimonials — flag as [PLACEHOLDER — replace before launch]
- Apply tone from Section 3 brand voice attributes
- Assign primary keyword from Section 2.3 keyword map to home page
- Use 1 hero option only (benefit-led, direct)
- Flag all generated copy as [AI GENERATED — review before use]
- Flag all SEO estimates as [ESTIMATED — validate with keyword research tool]

---

## CONTRADICTION CHECK

Before writing output, verify:
- Copy tone matches brand voice from Section 3
- CTA language matches primary actions from Section 4 page inventory
- Meta tag page coverage exactly matches Section 4.5 page inventory (every page has a row)
- If conflict found: STOP and surface it. Do not resolve silently.

---

## OUTPUT FORMAT

```markdown
## [LOCKED — P05] SECTION 5: COPY + SEO

### 5.1 Meta Tags Per Page
| Page | Title Tag (max 60 chars) | Meta Description (max 155 chars) |
|------|--------------------------|----------------------------------|
| [Page] | [title] | [description] |
| [Page] | [title] | [description] |
(one row per page from Section 4.5 — every page covered, no exceptions)

### 5.2 Hero Copy
- H1: [headline]
- Subheadline: [2-sentence supporting statement]
- Primary CTA: [CTA text]
- Secondary CTA: [CTA text or "none"]
[Note if AUTONOMOUS: flag as [AI GENERATED — review before use]]

### 5.3 Section Copy

**Section: [Name from page inventory]**
- Heading: [heading]
- Body: [2-3 sentences describing what this section communicates]
- Key points: [bullet 1] | [bullet 2] | [bullet 3]

**Section: [Name]**
[repeat format for each major section in the product]

### 5.4 CTA Map
| Location | Primary CTA | Secondary CTA | Microcopy Under CTA |
|----------|-------------|---------------|---------------------|
| Hero | [text] | [text or —] | [e.g., "No credit card required"] |
| Pricing | [text] | [text or —] | [e.g., "Cancel anytime"] |
| [Section] | [text] | — | [text or —] |

### 5.5 Microcopy & Error States

**Form Labels & Placeholders:**
- [Field name]: Label: "[text]" | Placeholder: "[text]"

**Error Messages:**
- Required field: "[message]"
- Invalid email: "[message]"
- Generic server error: "[message]"
- [Product-specific error]: "[message]"

**Success Messages:**
- Form submitted: "[message]"
- Account created: "[message]"
- [Product-specific action]: "[message]"

**Empty States:**
- [Context]: "[empty state message + action]"
```

---

## LOCK INSTRUCTIONS

After writing SECTION 5 to MASTER.md:

1. Update section header: `## [LOCKED — P05] SECTION 5: COPY + SEO`
2. Update STATUS TRACKER: P05 row -> LOCKED | [timestamp]
3. Append [ASSUMPTIONS MADE] block — note ALL generated copy that needs human review
4. Append [PHASE SUMMARY] — 200 words max: primary keyword assigned, hero copy summary, page meta coverage, CTA map summary. Use this exact format:
   ```
   [Narrative paragraph — max 150 words covering primary keyword, hero copy, meta coverage, CTA map]

   Key Decisions:
   - [topic]: [choice made]
   - [topic]: [choice made]
   (one line per binding choice — e.g., "Primary keyword: [keyword] assigned to home", "CTA language: 'Start free trial'", "Hero: benefit-led")
   ```
5. Update `projects/[slug]/state.json`:
   - `phases.p05_copy_seo.status` = "LOCKED"
   - `phases.p05_copy_seo.locked_at` = [timestamp]
   - `phases.p05_copy_seo.assumptions_made` = [list]
   - `product.last_updated` = [timestamp]
6. Report: `Phase 5 LOCKED — Copy + SEO complete. Proceeding to Phase 6.`
7. Begin P06 immediately.
