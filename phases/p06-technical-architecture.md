# PHASE 06: TECHNICAL ARCHITECTURE + BUILD MANIFEST
# Maps to: MASTER.md SECTION 6 — Technical Architecture + Build Manifest
# Guidelines: tech.md, founder.md
# Consolidates: old P07 (tech architecture) + old P08 (execution planning)
# Critical output: Two separate manifests — 6.7 Frontend Build Manifest (P08) and 6.8 Backend Integration Manifest (P09)

---

## LOAD INSTRUCTIONS

1. Read `projects/[slug]/guidelines/tech.md` (if exists — highest priority for stack decisions)
2. Read `projects/[slug]/guidelines/founder.md`
3. Read MASTER.md [PHASE SUMMARY] from SECTION 1 (product scope)
4. Read MASTER.md [PHASE SUMMARY] from SECTION 4 (business model, product type, page inventory, component draft)
5. Read MASTER.md SECTION 4 IN FULL — particularly 4.5 Page Inventory and 4.8 Component Inventory Draft
6. Read MASTER.md [PHASE SUMMARY] from SECTION 5 (copy — meta tags, CTAs for every page)
7. Confirm p05 status = LOCKED before proceeding

**Key Decisions Protocol:** Extract and internalize the 'Key Decisions:' sublist from each summary. Stack must match founder skills. Section 6.7 manifest must cover every component from Section 4.8 and every page from Section 4.5. Section 6.8 manifest must cover every integration from Section 6.5.

---

## EXECUTION INSTRUCTIONS

### COLLABORATIVE MODE — Ask These Questions First

```
Phase 6: Technical Architecture + Build Manifest — Clarifying Questions

1. What tech stack do you want to use? (If specified in tech.md, confirm or override.)

2. Does this product require native mobile apps? (iOS | Android | Both | No)
   If yes: React Native (shared codebase) or platform-native (Swift/Kotlin)?
   Note: If P04 flagged native mobile as needed, confirm here before stack is locked.

3. Does this product need user authentication? (Yes / No / Optional later)

4. Does this product need a database? (Yes — what data / No / Just form/email capture)

5. What's your hosting preference and monthly infra budget?

6. Any third-party integrations required at launch? (Stripe, email, analytics — specifics.)

7. Are there any files or components that MUST be built in a specific order due to dependencies?
```

### AUTONOMOUS MODE — Defaults

- Use tech.md stack if available; otherwise default to: Next.js 14, TypeScript, Tailwind CSS, Vercel
- Native mobile check: if Section 4 contains a native mobile flag from P04, or if MVP features require native device capabilities (camera as core, push notifications as core, offline-first GPS, native payment sheets): STOP and flag: "WARN: Native mobile app may be required. Default Next.js stack is not appropriate. Cannot auto-select stack — specify platform before P06 can be locked."
- Auth: include only if product type requires it (web app with auth: yes, landing page: no)
- Database: include only if business model requires it (subscription/user accounts: yes, static product: no)
- Hosting: Vercel (frontend), Supabase (DB if needed), Resend (email if needed)
- Analytics: Plausible (privacy-first default)
- Frontend Manifest build order: config -> mock data + core infra -> shared UI components -> layout -> page sections -> pages -> static assets
- Backend Manifest order: database schema -> API routes -> service wiring
- Flag all stack choices in [ASSUMPTIONS MADE]

---

## CONTRADICTION CHECK

Before writing output, verify:
- Stack complexity matches founder skills from founder.md
- Auth/database requirements match business model from Section 4
- Hosting cost compatible with founder budget from founder.md
- Section 6.7 Frontend Manifest contains every component from Section 4.8 draft
- Every page in Section 4.5 has a corresponding page file in Group 7 of Section 6.7
- Section 6.8 Backend Manifest contains every integration listed in Section 6.5
- If conflict found: STOP and surface it. Do not resolve silently.

---

## MANIFEST RULES

**Section 6.7 — Frontend Build Manifest (P08 follows this exclusively)**
- Groups: 0 (config), 1 (mock data + core infra), 4 (shared UI components), 5 (layout), 6 (page sections), 7 (pages), 8 (static assets)
- Exhaustive: every file that will be created during P08 — no omissions, no "etc."
- Group 1 MUST include `src/lib/mock-data.ts` as the first file — exports typed constants for every data model from Section 6.3
- No database schema files. No API route files. No service integration files in this manifest.
- For any component that will call a real API in P09: note "BACKEND INTEGRATION POINT: [description]" in the file's Description column

**Section 6.8 — Backend Integration Manifest (P09 follows this exclusively)**
- Groups: 2 (database schema/migrations), 3 (API routes)
- Plus a "Files to Modify" table: maps each integration point in existing components to the exact service that replaces it
- Plus a "Service Wiring" section: auth provider setup, Stripe wiring, email service wiring
- Every integration from Section 6.5 must appear in this manifest

---

## OUTPUT FORMAT

```markdown
## [LOCKED — P06] SECTION 6: TECHNICAL ARCHITECTURE + BUILD MANIFEST

### 6.1 Tech Stack
| Layer | Technology | Version | Rationale |
|-------|-----------|---------|-----------|
| Framework | [e.g., Next.js] | [14.x] | [1-line reason] |
| Language | [e.g., TypeScript] | [5.x] | [1-line reason] |
| Styling | [e.g., Tailwind CSS] | [3.x] | [1-line reason] |
| Package Manager | [e.g., pnpm] | [8.x] | [1-line reason] |
| [Other layers] | ... | | |

### 6.2 Infrastructure & Hosting
| Service | Provider | Tier | Est. Monthly Cost |
|---------|---------|------|------------------|
| Frontend hosting | [e.g., Vercel] | [Pro/Hobby] | $[X] |
| Database | [e.g., Supabase] | [Free/Pro] | $[X] |
| Email | [e.g., Resend] | [Free/Pro] | $[X] |
| Analytics | [e.g., Plausible] | [Starter] | $[X] |
| **Total infrastructure** | | | **$[X]/mo** |

### 6.3 Data Models
[Only if database required — note "N/A — static product" if not applicable]

**[Model Name]:**
```
[field_name]: [type] — [constraints] — [description]
[field_name]: [type] — [constraints] — [description]
```

**Relationships:**
- [Model A] has many [Model B]

### 6.4 API Design
[Only if API required — note "N/A" if not applicable]

**Endpoints:**
| Method | Route | Auth Required | Description |
|--------|-------|---------------|-------------|
| POST | /api/[route] | [yes/no] | [description] |
| GET | /api/[route] | [yes/no] | [description] |

**Auth strategy:** [JWT | Session | API key | None]

### 6.5 Third-Party Integrations
| Service | Purpose | SDK/Library | MVP Required |
|---------|---------|-------------|-------------|
| [Service] | [purpose] | [library] | [yes/no] |

### 6.6 Environment Variables
| Variable | Purpose | Required For |
|----------|---------|-------------|
| [VAR_NAME] | [what it does] | [service/feature] |

(All variables — both frontend and backend — listed here. P11 reads this as the authoritative env var list.)

### 6.7 Frontend Build Manifest
<!-- P08 builds ONLY the files in this manifest. No API routes. No database files. -->

**Group 0: Project Configuration**
| # | File Path | Description | Dependencies |
|---|-----------|-------------|-------------|
| 001 | package.json | Package manifest with all deps | none |
| 002 | tsconfig.json | TypeScript configuration | none |
| 003 | tailwind.config.ts | Tailwind config with design tokens from Section 3 | none |
| 004 | next.config.ts | Next.js configuration | none |
| 005 | .env.example | Required environment variable names (values left blank) | none |

**Group 1: Mock Data + Core Infrastructure**
| # | File Path | Description | Dependencies |
|---|-----------|-------------|-------------|
| 010 | src/lib/mock-data.ts | Typed mock constants for every data model — MOCK_[MODEL]: [Type][]; MOCK_IS_LOGGED_IN = true | none |
| 011 | src/lib/[file].ts | [description — utility functions, constants, etc.] | [deps] |
| ... | | | |

**Group 4: Shared UI Components**
| # | File Path | Description | Dependencies |
|---|-----------|-------------|-------------|
| 040 | src/components/ui/Button.tsx | Button — primary, secondary, ghost variants | none |
| 041 | src/components/ui/[name].tsx | [description] | [deps] |
| ... | | | |

**Group 5: Layout & Navigation**
| # | File Path | Description | Dependencies |
|---|-----------|-------------|-------------|
| 050 | src/app/layout.tsx | Root layout with fonts, metadata | 040 |
| 051 | src/components/layout/Header.tsx | Site header with nav | 040 |
| 052 | src/components/layout/Footer.tsx | Site footer | 040 |
| ... | | | |

**Group 6: Page-Specific Sections**
| # | File Path | Description | Dependencies |
|---|-----------|-------------|-------------|
| 060 | src/components/sections/[name].tsx | [description] — uses BACKEND INTEGRATION POINT comment where applicable | 010, 040 |
| ... | | | |

**Group 7: Pages**
| # | File Path | Description | Dependencies |
|---|-----------|-------------|-------------|
| 070 | src/app/page.tsx | Home page | 050, 060 |
| 071 | src/app/[route]/page.tsx | [page name] | [deps] |
| ... | | | |

**Group 8: Static Assets**
| # | File Path | Description | Dependencies |
|---|-----------|-------------|-------------|
| 080 | public/favicon.ico | Favicon | none |
| 081 | public/robots.txt | Robots file | none |
| 082 | public/sitemap.xml | Sitemap | 070, 071 |

**Frontend total files: [N]**
After P08 complete: `npm install && npm run dev` runs without errors. No .env values required.

### 6.8 Backend Integration Manifest
<!-- P09 builds/modifies ONLY the files in this manifest. -->

**Group 2: Database**
| # | File Path | Description | Dependencies |
|---|-----------|-------------|-------------|
| 020 | src/db/schema.ts | Database schema — all models from Section 6.3 | none |
| 021 | src/db/[file].ts | [migrations or client setup] | [deps] |
| ... | | | |

**Group 3: API Routes**
| # | File Path | Description | Dependencies |
|---|-----------|-------------|-------------|
| 030 | src/app/api/[route]/route.ts | [description] | 020 |
| ... | | | |

**Files to Modify (Integration Points)**
| Component File | Integration Point | Service | Replaces |
|---------------|------------------|---------|---------|
| [src/components/...] | [BACKEND INTEGRATION POINT description from file] | [Supabase/Stripe/Resend/etc.] | [mock import or constant] |
| ... | | | |

**Service Wiring**
- Auth: [provider] — [specific setup: provider client init, session middleware, protected route wrapper]
- Payments: [provider] — [Stripe checkout session creation, webhook handler]
- Email: [provider] — [form submission handler, email template]
- [Other service]: [provider] — [wiring description]

**Backend total files to create: [N]**
**Files to modify: [N]**
```

---

## LOCK INSTRUCTIONS

After writing SECTION 6 to MASTER.md:

1. Update section header: `## [LOCKED — P06] SECTION 6: TECHNICAL ARCHITECTURE + BUILD MANIFEST`
2. Update STATUS TRACKER: P06 row -> LOCKED | [timestamp]
3. Append [ASSUMPTIONS MADE] block — especially for stack choices without explicit tech.md guidance
4. Append [PHASE SUMMARY] — 200 words max: stack, hosting cost, data models count, integrations list, frontend file count, backend file count. Use this exact format:
   ```
   [Narrative paragraph — max 150 words covering stack, hosting cost, data models, integrations, file counts]

   Key Decisions:
   - [topic]: [choice made]
   - [topic]: [choice made]
   (one line per binding choice — e.g., "Stack: Next.js 14 + TypeScript + Tailwind + Vercel", "Auth: Supabase Auth", "Frontend files: 32", "Backend: 8 new files + 12 modifications")
   ```
5. Update `projects/[slug]/state.json`:
   - `phases.p06_technical_architecture.status` = "LOCKED"
   - `phases.p06_technical_architecture.locked_at` = [timestamp]
   - `phases.p06_technical_architecture.assumptions_made` = [list]
   - `product.last_updated` = [timestamp]
6. Report: `Phase 6 LOCKED — Technical Architecture + Build Manifest complete. Proceeding to Phase 7.`
7. Begin P07 immediately.
