# PHASE 08: FRONTEND BUILD
# Maps to: MASTER.md SECTION 8 — Build Log (frontend entries)
# Guidelines: tech.md, ux.md, copy.md, seo.md
# PREREQUISITE: planning_approved = true in state.json
# Output: Fully runnable frontend with mock data. npm install && npm run dev works without any .env values.

---

## LOAD INSTRUCTIONS

1. **VERIFY GATE**: Confirm `projects/[slug]/state.json` `approval.planning_approved` = true. STOP if false — display: "Build blocked: planning_approved is false. Type APPROVE BUILD after reviewing Sections 1-7."
2. Read `projects/[slug]/guidelines/tech.md`
3. Read `projects/[slug]/guidelines/ux.md` (if exists)
4. Read `projects/[slug]/guidelines/copy.md` (if exists)
5. Read `projects/[slug]/guidelines/seo.md` (if exists)
6. Read MASTER.md SECTION 6.7 (Frontend Build Manifest) IN FULL — this is the build bible for P08
7. Read MASTER.md [PHASE SUMMARY] from SECTION 1 (product scope confirmation)
8. Read MASTER.md [PHASE SUMMARY] from SECTION 3 (brand — for design implementation)
9. Read MASTER.md SECTION 5 IN FULL (copy — for actual copy strings and meta tags)
10. Read MASTER.md [PHASE SUMMARY] from SECTION 6 (tech — stack confirmation, data model shapes)
11. Confirm p07 status = LOCKED before proceeding

**Key Decisions Protocol:** Extract and internalize the 'Key Decisions:' sublist from each summary. Build output must not contradict any listed Key Decision — doing so triggers the CONTRADICTION protocol (CLAUDE.md Section 4).

---

## MOCK DATA CONVENTION

Group 1 of the Section 6.7 manifest must include `src/lib/mock-data.ts`. This file:
- Exports typed constants matching the exact shape of every data model from Section 6.3
- Example: `export const MOCK_PROJECTS: Project[] = [{ id: '1', title: 'Example', ... }]`
- Includes `export const MOCK_IS_LOGGED_IN = true` for auth state simulation
- All mock arrays must contain at least 2-3 realistic sample items (not empty arrays)

Every component or page that will eventually call a real API must include this exact comment at the call site:
```typescript
// BACKEND INTEGRATION POINT: [description of what this will call in P09]
```

What ships in P08 without real service connections:
- Auth UI is built; session state sourced from `MOCK_IS_LOGGED_IN` in mock-data.ts
- Stripe checkout button is rendered but disabled with `data-connect-in-p09` attribute and visible `[Connect in P09]` label
- Email forms display mock success state (no actual submission)
- All displayed data sourced from mock-data.ts constants

---

## EXECUTION INSTRUCTIONS

**EXECUTION CONSTRAINT: Section 6.7 manifest is the only authority.**
You may not create any file not listed in Section 6.7. You may not create any file from Section 6.8 (no database schema, no API routes, no service integrations). If implementation reveals a needed file not in the manifest: STOP immediately.
Log: `MANIFEST GAP: [reason]. File [path] needed but not listed in Section 6.7.`
Surface to user and wait. Do not create the file autonomously. Do not skip dependent files.

**Build loop (repeat for every file in Section 6.7 manifest):**

1. Read the current file entry (file path, description, dependencies)
2. Verify all listed dependencies are already written and in `build.frontend_build.files_created`
3. Write the complete file to `projects/[slug]/build/[path]`
4. Verify the file is syntactically valid (no obvious syntax errors)
5. Log the file to MASTER.md Section 8 Build Log
6. Update `projects/[slug]/state.json` `build.frontend_build.files_created` array
7. Clear file content from active context — keep only manifest and current file in focus
8. Move to next file

**After all Section 6.7 files complete:**
- Append to Build Log: `[timestamp] FRONTEND BUILD COMPLETE | TOTAL FILES: [N] | STATUS: SUCCESS`
- Trigger FRONTEND REVIEW GATE (CLAUDE.md Section 6)

---

## CODE QUALITY RULES (NON-NEGOTIABLE)

1. **Complete code only.** Every function and component fully implemented. No TODOs, no placeholder functions.

2. **Every import must be used.** Verify every import statement before writing the file.

3. **No commented-out code.** Code is in the file or it isn't. Exception: `// BACKEND INTEGRATION POINT` comments are required.

4. **TypeScript strict compliance.** No `any` types unless interfacing with untyped external libraries. Explicit return types on all functions.

5. **No magic strings.** Constants defined as named constants, not inline literals.

6. **Component props must be typed.** Every React component prop has an explicit TypeScript interface.

7. **Copy strings from Section 5.** Use exact copy from MASTER.md Section 5. If flagged [AI GENERATED], use as-is with `// TODO: Review copy before launch`.

8. **Design tokens from Section 3 and ux.md.** Colors, typography, and spacing must match the visual identity from planning phases.

9. **SEO from Section 5.1.** Every page includes its defined meta title and description.

10. **BACKEND INTEGRATION POINT comments required.** Every location that will call a real API in P09 must have the comment. No silent mock-only implementations — every mock must be explicitly marked.

11. **Accessibility defaults (standing rule):** All images have alt attributes. All form inputs have associated labels. All interactive elements have ARIA roles or semantic HTML. Respect `prefers-reduced-motion` for all animations. Minimum color contrast 4.5:1 for text.

---

## BUILD LOG FORMAT

Append to MASTER.md SECTION 8 after each file:
```
[YYYY-MM-DD HH:MM:SS] FILE: [relative path from build/] | STATUS: written | LINES: [n] | NOTES: [any relevant note or "none"]
```

If a file fails:
```
[YYYY-MM-DD HH:MM:SS] FILE: [path] | STATUS: FAILED | ERROR: [specific error description] | BLOCKED: [list files that depend on this]
```

---

## ERROR HANDLING DURING BUILD

If a file cannot be completed:
1. Write partial file with comment at failure point: `// BUILD FAILED: [reason]`
2. Log failure to Build Log with STATUS: FAILED
3. Set `build.frontend_build.status` to "FAILED" in state.json
4. Report: `FRONTEND BUILD STOPPED: [filename] failed. Error: [description]. Blocked files: [list]. Resolve and type "resume build" to continue.`
5. Do NOT skip and continue with dependent files

---

## LOCK INSTRUCTIONS

After all Section 6.7 files successfully written:

1. Final Build Log entry: `[timestamp] FRONTEND BUILD COMPLETE | TOTAL FILES: [N] | STATUS: SUCCESS`
2. Update MASTER.md SECTION 8 header: `## [FRONTEND BUILD LOCKED — P08] SECTION 8: BUILD LOG`
3. Update STATUS TRACKER: P08 row -> LOCKED | [timestamp]
4. No [PHASE SUMMARY] for Build Log — it is the log
5. Update `projects/[slug]/state.json`:
   - `phases.p08_frontend_build.status` = "LOCKED"
   - `phases.p08_frontend_build.locked_at` = [timestamp]
   - `build.frontend_build.status` = "COMPLETE"
   - `build.frontend_build.files_created` = [complete list]
   - `product.last_updated` = [timestamp]
6. Trigger FRONTEND REVIEW GATE (CLAUDE.md Section 6).
