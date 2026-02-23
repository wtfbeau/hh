# PHASE 03: BRAND IDENTITY
# Maps to: MASTER.md SECTION 3 — Brand Identity
# Guidelines: founder.md, brand.md
# Note: Brand name and positioning statement were settled in P01. This phase covers voice, visual, and messaging.

---

## LOAD INSTRUCTIONS

1. Read `projects/[slug]/guidelines/founder.md`
2. Read `projects/[slug]/guidelines/brand.md` (if exists)
3. Read MASTER.md [PHASE SUMMARY] from SECTION 1 (product definition + positioning — brand name, positioning statement)
4. Read MASTER.md [PHASE SUMMARY] from SECTION 2 (market snapshot — competitive gaps, positioning wedge)
5. Confirm p02 status = LOCKED before proceeding

**Key Decisions Protocol:** Extract and internalize the 'Key Decisions:' sublist from each summary. Brand voice must be consistent with the positioning statement from Section 1 and competitive gaps from Section 2.

---

## EXECUTION INSTRUCTIONS

### COLLABORATIVE MODE — Ask These Questions First

```
Phase 3: Brand Identity — Clarifying Questions

1. What feeling should the brand create in 3 words? (If answered in P01 — confirm or update.)

2. Who should the brand NOT appeal to? (Defining the anti-customer sharpens the voice.)

3. Name one brand outside your category you admire. What specifically resonates?

4. Price perception: should users expect premium, mid-market, or budget pricing before they see the price?
```

### AUTONOMOUS MODE — Defaults

- Derive brand voice from product category and founder profile
- Set visual direction to compete on simplicity and focus (most common viable angle)
- Assume mid-market price perception
- Flag all choices in [ASSUMPTIONS MADE]

---

## CONTRADICTION CHECK

Before writing output, verify:
- Brand voice does not contradict founder.md communication preferences
- Visual direction is consistent with brand name and positioning from Section 1
- If conflict found: STOP and surface it. Do not resolve silently.

---

## OUTPUT FORMAT

```markdown
## [LOCKED — P03] SECTION 3: BRAND IDENTITY

### 3.1 Brand Voice Attributes
Primary attributes (ranked):
1. [Attribute]: [what this means in practice for this brand]
2. [Attribute]: [what this means in practice for this brand]
3. [Attribute]: [what this means in practice for this brand]

Tone by context:
- Marketing copy: [description]
- UI microcopy: [description]
- Error states: [description]
- Support/onboarding: [description]

Anti-positioning: [what this brand is deliberately NOT — 3 specific things]

### 3.2 Visual Identity Direction
- Color palette direction: [primary + secondary + neutral — hex codes or description]
- Typography direction: [heading style, body style, personality notes]
- Imagery style: [photography | illustration | iconographic | abstract — with specifics]
- UI aesthetic: [e.g., minimal/white space, editorial, bold/graphic, technical/dark]
- Reference brands (visual only): [2 visual references with what to take from each]

### 3.3 Messaging Pillars
- Pillar 1: [Name] — [1 sentence description] — [example headline]
- Pillar 2: [Name] — [1 sentence description] — [example headline]
- Pillar 3: [Name] — [1 sentence description] — [example headline]
```

---

## LOCK INSTRUCTIONS

After writing SECTION 3 to MASTER.md:

1. Update section header: `## [LOCKED — P03] SECTION 3: BRAND IDENTITY`
2. Update STATUS TRACKER: P03 row -> LOCKED | [timestamp]
3. Append [ASSUMPTIONS MADE] block
4. Append [PHASE SUMMARY] — 200 words max: voice attributes, visual direction summary, 3 messaging pillars. Use this exact format:
   ```
   [Narrative paragraph — max 150 words covering voice, visual direction, messaging pillars]

   Key Decisions:
   - [topic]: [choice made]
   - [topic]: [choice made]
   (one line per binding choice — e.g., "Voice: direct and expert, not casual", "Visual: minimal white-space, dark accents", "Pillar 1: Speed")
   ```
5. Update `projects/[slug]/state.json`:
   - `phases.p03_brand_identity.status` = "LOCKED"
   - `phases.p03_brand_identity.locked_at` = [timestamp]
   - `phases.p03_brand_identity.assumptions_made` = [list]
   - `product.last_updated` = [timestamp]
6. Report: `Phase 3 LOCKED — Brand Identity complete. Proceeding to Phase 4.`
7. Begin P04 immediately.
