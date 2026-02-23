# PHASE 11: DEPLOYMENT
# Maps to: MASTER.md SECTION 10 — Deployment Plan
# Guidelines: tech.md
# Note: Reads build/.env.example as the authoritative env var list (updated by P09 with descriptions)

---

## LOAD INSTRUCTIONS

1. Read `projects/[slug]/guidelines/tech.md`
2. Read MASTER.md [PHASE SUMMARY] from SECTION 6 (tech architecture — stack, hosting, integrations)
3. Read MASTER.md SECTION 6.6 (Environment Variables) for context
4. Read `projects/[slug]/build/.env.example` — this is the AUTHORITATIVE env var list (updated by P09 with all variables and descriptions)
5. Read MASTER.md [PHASE SUMMARY] from SECTION 9 (QA — blocking issues resolved? launch readiness)
6. Read MASTER.md SECTION 8 Build Log — to know what files were created and modified
7. Confirm p10 status = LOCKED before proceeding
8. Confirm no blocking issues remain in Section 9.3 — if any remain: warn user before proceeding

**Key Decisions Protocol:** Deployment instructions must honor all prior binding choices: hosting platform from Section 6.2, integrations from Section 6.5, env vars from build/.env.example.

---

## EXECUTION INSTRUCTIONS

### COLLABORATIVE MODE — Ask These Questions First

```
Phase 11: Deployment — Clarifying Questions

1. Which hosting platform are you deploying to? (Confirm or override what's in tech.md / Section 6.)

2. Do you have the domain already? (Yes — registered where / No — need guidance)

3. Do you have all environment variables ready? (Check build/.env.example for the complete list.)

4. Is this a first deployment or an update to an existing live site?

5. Do you want a staged rollout (staging -> production) or direct to production?
```

### AUTONOMOUS MODE — Defaults

- Use hosting platform from Section 6.2
- Assume domain needs to be connected (not already live)
- Assume all env vars need to be configured in hosting dashboard
- Assume first deployment (no existing production environment)
- Assume direct to production (no staging) unless tech.md specifies otherwise
- Flag all assumptions in [ASSUMPTIONS MADE]

---

## OUTPUT FORMAT

```markdown
## [LOCKED — P11] SECTION 10: DEPLOYMENT PLAN

### 10.1 Deployment Environment Setup

**Hosting Platform:** [platform from Section 6.2]
**Repository:** [create new / connect existing — specific steps]

**Account Setup Checklist:**
- [ ] [Platform] account created and logged in
- [ ] Payment method added (if paid tier required)
- [ ] Organization/team created (if applicable)

**Repository Connection:**
1. [Step 1: create repo or connect existing]
2. [Step 2: connect to hosting platform]
3. [Step 3: configure build settings]
   - Build command: [e.g., npm run build]
   - Output directory: [e.g., .next / dist / out]
   - Install command: [e.g., npm install]
   - Node version: [e.g., 20.x]

### 10.2 Pre-Deployment Checklist

**Environment Variables (configure in [platform] dashboard before first deploy):**
[Read each variable from build/.env.example — use the descriptions written by P09]
| Variable | Description | Where to Get It |
|----------|-------------|-----------------|
| [VAR_NAME] | [description from .env.example] | [source: provider dashboard, e.g., Supabase > Settings > API] |

**Third-Party Service Setup:**
- [ ] [Service 1]: [setup steps — account creation, API key, webhook configuration]
- [ ] [Service 2]: [setup steps]

**Domain Configuration:**
- [ ] Domain registered at: [registrar from tech.md]
- [ ] DNS records to configure:
  - [Record type]: [name] -> [value] (for [service])
- [ ] SSL certificate: [auto-provisioned by platform | manual setup required]

### 10.3 Deployment Steps

**Step 1: Initial Deploy**
```
# Commands to run from project root (or use platform UI)
[command 1]
[command 2]
```

**Step 2: Verify Build Success**
- Build logs location: [where to check in platform UI]
- Expected build time: [estimate]
- Expected output: [what a successful build looks like]

**Step 3: Configure Production Domain**
1. [Step 1 in platform UI]
2. [Step 2 — add custom domain]
3. [Step 3 — verify DNS propagation: use https://dnschecker.org]
4. DNS propagation time: [typically 15 min - 48 hours depending on TTL]

**Step 4: Post-Domain Verification**
- [ ] https://[your-domain.com] loads correctly
- [ ] SSL certificate active (padlock in browser)
- [ ] www redirect works (or non-www, per preference)
- [ ] All pages accessible (test each URL from Section 4.5)

### 10.4 Post-Deployment Verification

Run immediately after deploy:

**Functional:**
- [ ] Home page loads without browser console errors
- [ ] Primary user flow works end-to-end (from Section 4.6)
- [ ] All forms submit correctly
- [ ] All third-party integrations function (payments, email, auth)

**Technical:**
- [ ] Run Lighthouse on live URL — confirm scores meet targets
- [ ] No 404s for assets in Network tab
- [ ] Environment variables loaded (no "undefined" in logs)
- [ ] Analytics receiving events (check analytics dashboard)

**SEO:**
- [ ] Add Google Search Console property and submit sitemap.xml
- [ ] Confirm robots.txt accessible at /robots.txt
- [ ] Confirm sitemap accessible at /sitemap.xml

**Monitoring:**
- [ ] Set up uptime monitoring: [Betteruptime | UptimeRobot | platform-native]
- [ ] Configure error alert channel: [email | Slack]

### 10.5 Rollback Procedure

If production is broken and needs immediate rollback:

**[Platform]-specific rollback:**
1. [Step 1: navigate to deployments list in platform UI]
2. [Step 2: identify last known-good deployment]
3. [Step 3: promote/redeploy that deployment]
4. [Step 4: verify rollback succeeded — check live URL]

**Expected rollback time:** [typically under 2 minutes on Vercel/Netlify]

**When to rollback vs fix-forward:**
- Rollback: payment processing broken, auth broken, data loss risk, site completely down
- Fix-forward: visual bugs, copy errors, non-critical feature broken

### 10.6 Post-Launch Actions (Week 1)
- [ ] Submit sitemap to Google Search Console
- [ ] Submit to Bing Webmaster Tools
- [ ] Verify analytics tracking all key conversion events
- [ ] Check platform logs for server errors
- [ ] Address any non-blocking issues from Section 9.3
- [ ] Replace all [AI GENERATED] copy items from Section 9.3 Human Review list
```

---

## LOCK INSTRUCTIONS

After writing SECTION 10 to MASTER.md:

1. Update section header: `## [LOCKED — P11] SECTION 10: DEPLOYMENT PLAN`
2. Update STATUS TRACKER: P11 row -> LOCKED | [timestamp]
3. Append [ASSUMPTIONS MADE] block
4. Append [PHASE SUMMARY] — 200 words max: hosting platform, deploy steps summary, key env vars, monitoring setup. Use this exact format:
   ```
   [Narrative paragraph — max 150 words covering platform, deploy steps, env vars, monitoring]

   Key Decisions:
   - Hosting platform: [platform]
   - Deployment type: [direct to production | staging first]
   - [key config decision]: [choice made]
   ```
5. Update `projects/[slug]/state.json`:
   - `phases.p11_deployment.status` = "LOCKED"
   - `phases.p11_deployment.locked_at` = [timestamp]
   - `phases.p11_deployment.assumptions_made` = [list]
   - `system_status` = "COMPLETE"
   - `product.last_updated` = [timestamp]
6. Final report:

```
=== AI PRODUCT OS — COMPLETE ===

Product: [product name] ([slug])
All 11 phases locked.

MASTER.md: projects/[slug]/MASTER.md
Build output: projects/[slug]/build/
Deployment plan: MASTER.md Section 10

Human action required before launch:
- [ ] Replace all [AI GENERATED] copy items (see Section 9.3 Human Review list)
- [ ] Configure environment variables (see build/.env.example and Section 10.2)
- [ ] Complete deployment steps (see Section 10.3)

To start a new product: provide a new product idea.
To switch to another product: type "switch to [slug]".
```
