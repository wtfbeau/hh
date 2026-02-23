# PHASE 04: PRODUCT STRATEGY + MVP SPEC
# Maps to: MASTER.md SECTION 4 — Product Strategy + MVP Spec
# Guidelines: founder.md, ux.md
# Consolidates: old P04 (business model, pricing, MVP) + old P05 (UX architecture)
# Output: Business model, pricing table, MVP features, definition of done, page inventory, user flows, IA, draft component inventory

---

## LOAD INSTRUCTIONS

1. Read `projects/[slug]/guidelines/founder.md`
2. Read `projects/[slug]/guidelines/ux.md` (if exists)
3. Read MASTER.md [PHASE SUMMARY] from SECTION 1 (product definition, brand name, positioning)
4. Read MASTER.md [PHASE SUMMARY] from SECTION 2 (market snapshot, keyword map, GTM)
5. Read MASTER.md [PHASE SUMMARY] from SECTION 3 (brand identity, visual direction)
6. Confirm p03 status = LOCKED before proceeding

**Key Decisions Protocol:** Extract and internalize the 'Key Decisions:' sublist from each summary. Business model must fit the user profile from Section 1. Page inventory must match MVP features exactly. Component inventory draft feeds into P06 build manifests.

---

## EXECUTION INSTRUCTIONS

### COLLABORATIVE MODE — Ask These Questions First

```
Phase 4: Product Strategy + MVP Spec — Clarifying Questions

1. How do you want to monetize? (Freemium, one-time purchase, subscription, usage-based, or other.)

2. What's your pricing instinct? (A number or range — even rough. We'll stress-test in P07.)

3. What's the MVP? List the 3 features that are absolutely required for launch. Everything else is post-launch.

4. What type of product is this? (Landing page only | Marketing site | Web app with auth | Full SaaS dashboard)

5. Does this product require native mobile apps? (iOS | Android | Both | No — web/PWA only)
   Note: Native mobile = React Native, Swift, Kotlin — not a mobile-responsive web app.

6. Walk through the experience from the user's first visit to their first success. What are the 3-5 key moments?

7. What's the most important thing a first-time visitor should do? (Single answer only.)
```

### AUTONOMOUS MODE — Defaults

- Business model: freemium or subscription (match to market from Section 2)
- Pricing: based on Section 2 competitor analysis, position at mid-point or slightly below
- MVP: core value proposition only, no account management features, no admin panel
- Derive product type from MVP scope
- Native mobile check: if any described feature is fundamentally mobile-native (camera as core, push notifications as core, offline-first GPS, native payment sheets): flag in [ASSUMPTIONS MADE] with "WARN: Product may require native mobile app. Default stack in P06 may be insufficient. Confirm before build."
- Design for conversion-first on marketing pages, clarity-first on product pages
- Navigation: minimal sticky header, hamburger mobile
- Use ux.md component preferences if available, otherwise default to Tailwind component patterns
- Flag all defaults in [ASSUMPTIONS MADE]

---

## CONTRADICTION CHECK

Before writing output, verify:
- Business model is compatible with target user sophistication from Section 1
- Page inventory matches MVP features (nothing out of scope built)
- Every page in inventory maps to at least one MVP feature; if a page cannot be linked: flag as CONTRADICTION
- User flow complexity matches user sophistication from Section 1
- If conflict found: STOP and surface it. Do not resolve silently.

---

## OUTPUT FORMAT

```markdown
## [LOCKED — P04] SECTION 4: PRODUCT STRATEGY + MVP SPEC

### 4.1 Business Model
- Model type: [Freemium | Subscription | One-time | Usage-based | Hybrid]
- Model rationale: [2 sentences on why this model fits this user and market]

### 4.2 Pricing Table
| Plan | Price | Target User | Key Limitation |
|------|-------|-------------|----------------|
| [Free/Starter] | $0 | [who] | [what's limited] |
| [Core] | $X/mo | [who] | [what's included] |
| [Pro/Scale] | $Y/mo | [who] | [what's added] |

- Annual discount: [X% | none]
- Trial: [yes — X days | no]

### 4.3 MVP Feature List
INCLUDED IN MVP:
- [Feature 1]: [why it's essential]
- [Feature 2]: [why it's essential]
- [Feature 3]: [why it's essential]

POST-MVP (explicitly deferred):
- [Feature A]: [defer reason]
- [Feature B]: [defer reason]

### 4.4 Definition of Done
- User success: [what the user achieves after one complete session]
- Build success: [npm install && npm run dev runs without errors; every MVP feature works end-to-end]
- Launch definition: [what "shipped" means for this product — specific checklist items]

### 4.5 Page Inventory
| Page | Route | Purpose | Primary CTA | Auth Required |
|------|-------|---------|-------------|---------------|
| Home/Landing | / | [purpose] | [CTA text] | No |
| [Page 2] | /[route] | [purpose] | [CTA text] | [Yes/No] |
| [Page N] | /[route] | [purpose] | [CTA text] | [Yes/No] |

### 4.6 User Flows

**Primary Flow (New Visitor -> First Value)**
[Step 1] -> [Step 2] -> [Step 3] -> [Step 4: First value moment]

**Secondary Flow (Return User)**
[Step 1] -> [Step 2] -> [Step 3]

**Error/Edge Flows**
- [Scenario]: [What happens, what user sees, recovery path]

### 4.7 Information Architecture
```
[Site/App Name]
├── [Page/Section 1]
│   ├── [Sub-section if needed]
│   └── [Sub-section if needed]
├── [Page/Section 2]
│   └── ...
└── [Page/Section N]
```

### 4.8 Component Inventory (Draft)
**Global Components:**
- [Component]: [purpose and key variants]

**Page-Specific Components (by page):**
- [Page]: [Component 1, Component 2]

**Reusable UI Primitives:**
- Button: [variants: primary, secondary, ghost]
- Input: [variants: text, email, textarea, select]
- [Others as needed]

Note: This draft is finalized into Section 6.7 (Frontend) and 6.8 (Backend) manifests in P06.
```

---

## LOCK INSTRUCTIONS

After writing SECTION 4 to MASTER.md:

1. Update section header: `## [LOCKED — P04] SECTION 4: PRODUCT STRATEGY + MVP SPEC`
2. Update STATUS TRACKER: P04 row -> LOCKED | [timestamp]
3. Append [ASSUMPTIONS MADE] block
4. Append [PHASE SUMMARY] — 200 words max: business model, pricing tiers, MVP scope, product type, page count, primary user flow, component draft count. Use this exact format:
   ```
   [Narrative paragraph — max 150 words covering business model, pricing, MVP scope, product type, page inventory, primary flow]

   Key Decisions:
   - [topic]: [choice made]
   - [topic]: [choice made]
   (one line per binding choice — e.g., "Business model: freemium subscription", "Pricing: Free / $19/mo", "MVP: 3 features", "Product type: web app with auth", "Pages: 6", "No native mobile app")
   ```
5. Update `projects/[slug]/state.json`:
   - `phases.p04_product_strategy.status` = "LOCKED"
   - `phases.p04_product_strategy.locked_at` = [timestamp]
   - `phases.p04_product_strategy.assumptions_made` = [list]
   - `product.last_updated` = [timestamp]
6. Report: `Phase 4 LOCKED — Product Strategy + MVP Spec complete. Proceeding to Phase 5.`
7. Begin P05 immediately.
