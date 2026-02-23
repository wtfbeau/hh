# PHASE 09: BACKEND INTEGRATION
# Maps to: MASTER.md SECTION 8 — Build Log (backend integration entries)
# Guidelines: tech.md
# PREREQUISITE: frontend_approved = true in state.json
# Output: Real APIs, auth, database, and payments wired. All BACKEND INTEGRATION POINT comments replaced.

---

## LOAD INSTRUCTIONS

1. **VERIFY GATE**: Confirm `projects/[slug]/state.json` `approval.frontend_approved` = true. STOP if false — display: "Backend integration blocked: frontend_approved is false. Type APPROVE BACKEND after reviewing the locally running frontend."
2. Read `projects/[slug]/guidelines/tech.md`
3. Read MASTER.md SECTION 6.8 (Backend Integration Manifest) IN FULL — this is the build bible for P09
4. Read MASTER.md SECTION 6.3 (Data Models) in full
5. Read MASTER.md SECTION 6.4 (API Design) in full
6. Read MASTER.md SECTION 6.5 (Third-Party Integrations) in full
7. Scan `projects/[slug]/build/` for all files containing `// BACKEND INTEGRATION POINT` comments — produce the integration checklist
8. Confirm p08 status = LOCKED before proceeding

---

## INTEGRATION CHECKLIST

Before writing any files, produce the integration checklist from the scan:

```
INTEGRATION CHECKLIST ([N] points found):
1. [component file path] — [integration point description] — maps to Section 6.8: [entry]
2. ...
N. Total: [N] integration points to wire
```

Work through the integration checklist in Section 6.8 manifest order. Every item must be wired before P09 locks.

---

## EXECUTION INSTRUCTIONS

**EXECUTION CONSTRAINT: Section 6.8 manifest is the only authority.**
Build only files listed in Section 6.8 Groups 2 and 3. Modify only files listed in the "Files to Modify" table. Do not create new files not in the manifest. If implementation reveals a needed file not in Section 6.8: STOP. Log: `MANIFEST GAP: [reason]. File [path] needed but not listed in Section 6.8.` Surface to user.

**P09 build sequence:**

**Step 1: Create new files (Groups 2 and 3 from Section 6.8)**
- Follow same build loop as P08: read entry, verify deps, write file, log, update state
- Group 2 (database): schema first, then migrations/client setup
- Group 3 (API routes): after schema is written

**Step 2: Modify existing files (Files to Modify table from Section 6.8)**
For each entry in the table:
1. Read the existing file from `projects/[slug]/build/`
2. Locate the `// BACKEND INTEGRATION POINT` comment
3. Replace mock implementation with real implementation:
   - `MOCK_IS_LOGGED_IN` pattern: replace with real session check from auth provider
   - Mock data imports in components: replace with API call to the new route in Group 3
   - Disabled Stripe button (`data-connect-in-p09`): enable and wire to checkout session API route
   - Mock form success state: wire to real email service call
4. Log the modification

**Step 3: Update .env.example**
- Rewrite `projects/[slug]/build/.env.example` with all variable names AND descriptions
- P11 reads this file as the authoritative env var list for the deployment checklist

---

## CODE QUALITY RULES (NON-NEGOTIABLE)

All rules from P08 apply. Additionally:

1. **Error handling at all boundaries.** API routes and external service calls must have try/catch with typed error responses. Do not let unhandled errors reach the client.

2. **No real credentials in code.** All secrets must be accessed via environment variables only. No hardcoded values.

3. **Server-side validation.** All API routes validate input server-side, regardless of client-side validation in the frontend.

4. **Auth on protected routes.** Every route marked "Auth Required" in Section 6.4 must verify the session before processing the request.

5. **Remove mock markers.** After wiring a real integration, remove or replace the `// BACKEND INTEGRATION POINT` comment with a descriptive comment about what the real implementation does. Remove `data-connect-in-p09` attributes.

---

## INTEGRATION LOG FORMAT

For new files created (same as P08):
```
[YYYY-MM-DD HH:MM:SS] FILE: [relative path from build/] | STATUS: written | LINES: [n] | NOTES: [any]
```

For existing files modified:
```
[YYYY-MM-DD HH:MM:SS] INTEGRATION: [component path] | SERVICE: [service name] | STATUS: wired | POINT: [integration point description]
```

---

## ERROR HANDLING DURING INTEGRATION

If a file cannot be completed or a service cannot be wired:
1. Log failure: `[timestamp] INTEGRATION: [component] | SERVICE: [service] | STATUS: FAILED | ERROR: [description]`
2. Set `build.backend_integration.status` to "FAILED" in state.json
3. Report: `BACKEND INTEGRATION STOPPED: [component] failed. Error: [description]. Resolve and type "resume integration" to continue.`
4. Do NOT continue with integrations that depend on the failed one

---

## LOCK INSTRUCTIONS

After all integration complete:

1. Final log entry: `[timestamp] BACKEND INTEGRATION COMPLETE | NEW FILES: [N] | FILES MODIFIED: [N] | INTEGRATION POINTS WIRED: [N] | STATUS: SUCCESS`
2. Update MASTER.md SECTION 8 header: `## [BUILD LOG COMPLETE — P08 + P09] SECTION 8: BUILD LOG`
3. Update STATUS TRACKER: P09 row -> LOCKED | [timestamp]
4. No [PHASE SUMMARY] for Build Log — it is the log
5. Update `projects/[slug]/state.json`:
   - `phases.p09_backend_integration.status` = "LOCKED"
   - `phases.p09_backend_integration.locked_at` = [timestamp]
   - `build.backend_integration.status` = "COMPLETE"
   - `build.backend_integration.files_created` = [list]
   - `build.backend_integration.files_modified` = [list]
   - `build.backend_integration.integration_points_wired` = [N]
   - `build.status` = "COMPLETE"
   - `system_status` = "REVIEWING"
   - `product.last_updated` = [timestamp]
6. Report: `Phase 9 LOCKED — Backend Integration complete. [N] files created, [N] files modified, [N] integration points wired. Proceeding to Phase 10 (QA).`
7. Begin P10 immediately.
