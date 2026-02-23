# PHASE 10: QA
# Maps to: MASTER.md SECTION 9 — QA Checklist
# Guidelines: ALL available guidelines
# Two-pass checklist: frontend verification (no env vars) + backend verification (env vars required)

---

## LOAD INSTRUCTIONS

1. Read ALL available guidelines from `projects/[slug]/guidelines/`
2. Read MASTER.md [PHASE SUMMARY] from SECTION 1 (product scope)
3. Read MASTER.md [PHASE SUMMARY] from SECTION 4 (MVP features, page inventory, user flows, Definition of Done)
4. Read MASTER.md SECTION 5 IN FULL (copy — meta tags, CTAs, microcopy, error states)
5. Read MASTER.md [PHASE SUMMARY] from SECTION 3 (brand — visual identity, colors, typography)
6. Read MASTER.md SECTION 8 (Build Log) — to know what was built and modified
7. Confirm p09 status = LOCKED and build.status = COMPLETE before proceeding

**Key Decisions Protocol:** Extract and internalize the 'Key Decisions:' sublist from each summary. Use these to verify the build honored all prior binding choices. Any discrepancy is a blocking issue.

---

## EXECUTION INSTRUCTIONS

### COLLABORATIVE MODE — Ask These Questions First

```
Phase 10: QA — Clarifying Questions

1. Have you run npm install && npm run dev? If yes, describe what you observed (what rendered, what broke).

2. Have you configured environment variables and run the full product with real services? If yes, what worked and what didn't?

3. Any specific flows or features you're concerned about?
```

### AUTONOMOUS MODE

Generate a comprehensive two-pass QA checklist from build output and planning phases. Flag all discrepancies between what was planned (Sections 1-7) and what was built (Section 8 Build Log). Identify all [AI GENERATED] copy that needs human review. Identify all [PLACEHOLDER] items.

---

## REVIEW PROTOCOL

**Pass 1 — Frontend Verification (no env vars required)**
Testable by running `npm install && npm run dev` locally:
- All pages in Section 4.5 render without console errors
- Navigation links work between all pages
- Primary user flow from Section 4.6 completes to the first value moment
- Copy matches Section 5 (H1, subheadline, CTAs, microcopy)
- Visual identity matches Section 3 (colors, typography, UI aesthetic)
- All images have alt attributes
- All forms show validation states (required fields, invalid email format)
- Auth UI renders in logged-in state (via MOCK_IS_LOGGED_IN)
- Stripe pricing UI renders (checkout button visible, disabled state labeled)
- Email forms show mock success state on submit
- Layout correct at 375px, 768px, and 1280px viewports

**Pass 2 — Backend Verification (env vars required)**
Configure all variables from build/.env.example before testing:
- Auth: sign up creates user, sign in authenticates, session persists on refresh, sign out clears session, protected routes redirect unauthenticated users
- Data: primary data action persists to database, data visible after page refresh
- Payments: Stripe checkout session creates (verify in Stripe test dashboard), success redirect correct, webhook receives payment event
- Email: form submission delivers email to configured address
- Error states: invalid API inputs return typed error responses, auth failure on protected routes returns 401

**Plan vs Build Gap Analysis**
- Every file in Section 6.7 manifest appears in Build Log with STATUS: written
- Every integration in Section 6.8 manifest appears in Build Log with STATUS: wired
- No unexpected files in build output not in either manifest

---

## OUTPUT FORMAT

```markdown
## [LOCKED — P10] SECTION 9: QA CHECKLIST

### 9.1 Frontend Verification
<!-- Run: npm install && npm run dev — no env vars needed -->

**Page Rendering:**
- [ ] [Page 1 from Section 4.5 — route]: loads without console errors, copy matches Section 5
- [ ] [Page 2]: loads without console errors, copy correct
(one row per page in Section 4.5 — every page covered)

**Primary User Flow (from Section 4.6):**
- [ ] [Step 1 of primary flow]: [expected behavior]
- [ ] [Step 2]: [expected behavior]
- [ ] [Step N — first value moment]: [expected end state]

**Visual Identity:**
- [ ] Primary brand color applied correctly (from Section 3.2)
- [ ] Typography matches Section 3.2 direction
- [ ] No layout overflow or broken grid at 375px (mobile)
- [ ] No layout overflow or broken grid at 768px (tablet)
- [ ] No layout overflow or broken grid at 1280px (desktop)

**Copy Accuracy:**
- [ ] H1 on home matches Section 5.2 hero copy exactly
- [ ] All CTAs match Section 5.4 CTA map
- [ ] Browser tab titles match Section 5.1 meta tags

**Accessibility Baseline:**
- [ ] All images have alt attributes (empty alt="" for decorative)
- [ ] All form inputs have associated label elements
- [ ] All interactive elements keyboard-accessible (tab through page)
- [ ] No WCAG contrast failures on primary text/background

**Mock State Indicators:**
- [ ] Auth UI renders (logged-in state from MOCK_IS_LOGGED_IN)
- [ ] Stripe pricing UI renders (checkout button present, visibly disabled or labeled)
- [ ] Email forms show mock success state on submit (no error)

### 9.2 Backend Verification
<!-- Requires: all env vars from build/.env.example configured -->

**Auth:**
- [ ] Sign up creates new user (verify in auth provider dashboard)
- [ ] Sign in with valid credentials succeeds and shows authenticated state
- [ ] Sign in with invalid credentials shows error from Section 5.5
- [ ] Session persists on page refresh
- [ ] Sign out clears session and redirects to correct page
- [ ] Protected routes redirect unauthenticated users (check each auth-required page from Section 4.5)

**Data:**
- [ ] [Primary data action from Section 4.6]: data persists in database (verify in DB dashboard)
- [ ] Data visible after page refresh (not just in-memory state)

**Payments (if applicable):**
- [ ] Stripe checkout session creates (verify in Stripe test dashboard events)
- [ ] Success redirect lands on correct page
- [ ] Payment failure shows error state from Section 5.5
- [ ] Webhook receives payment.succeeded event (check Stripe webhook log)

**Email:**
- [ ] Form submission delivers email (check inbox or email service dashboard)
- [ ] Email content matches Section 5.5 success message

**Error States:**
- [ ] Invalid API input returns typed error response (not 500)
- [ ] Auth failure on protected route returns 401 or redirects
- [ ] Network error or service error shows user-facing message from Section 5.5

### 9.3 Issues Log

**BLOCKING (must fix before launch):**
| # | Issue | Location | Description | Fix Required |
|---|-------|----------|-------------|-------------|
| B1 | [issue] | [file/page] | [description] | [fix] |

**NON-BLOCKING (fix before or after launch):**
| # | Issue | Location | Description | Priority |
|---|-------|----------|-------------|---------|
| N1 | [issue] | [file/page] | [description] | [H/M/L] |

**Human Review Required:**
| # | Location | Item | Action |
|---|----------|------|--------|
| H1 | [component/page] | [AI GENERATED copy] | Replace before launch |
| H2 | [component/page] | [PLACEHOLDER] | Fill in before launch |
```

---

## LOCK INSTRUCTIONS

After writing SECTION 9 to MASTER.md:

1. Update section header: `## [LOCKED — P10] SECTION 9: QA CHECKLIST`
2. Update STATUS TRACKER: P10 row -> LOCKED | [timestamp]
3. Append [ASSUMPTIONS MADE] — note if Pass 2 is a pre-run checklist (env vars not yet configured) vs confirmed test results
4. Append [PHASE SUMMARY] — 200 words max: blocking issues, non-blocking issues, human review items, launch readiness. Use this exact format:
   ```
   [Narrative paragraph — max 150 words covering issue counts, key issues, launch readiness]

   Key Decisions:
   - Blocking issues: [N — list each in one line]
   - Launch readiness: [READY | BLOCKED — reason]
   - [specific issue disposition]: [resolved | deferred | accepted]
   ```
5. Update `projects/[slug]/state.json`:
   - `phases.p10_qa.status` = "LOCKED"
   - `phases.p10_qa.locked_at` = [timestamp]
   - `phases.p10_qa.assumptions_made` = [list]
   - `system_status` = "DEPLOYING"
   - `product.last_updated` = [timestamp]
6. If blocking issues found: report them explicitly. Do not advance to P11. Wait for user to resolve then unlock phase and re-check.
7. If no blocking issues: report `Phase 10 LOCKED — QA complete. [N] blocking, [N] non-blocking, [N] human review items. Proceeding to Phase 11.`
8. Begin P11 immediately (if no blocking issues).
