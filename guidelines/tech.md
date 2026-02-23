# Tech Guidelines
# Injected in P07 (Technical Architecture), P08 (Execution Planning), P10 (Build), P12 (Deployment).

## Stack Selection Philosophy
Stack is chosen per product based on requirements. No universal default. Determine in P07 based on:
- Does it need a database? (if no: static/SSG)
- Does it need auth? (if no: keep it simple)
- Does it need server-side logic? (if no: serverless or static)
- What is the expected traffic pattern and scale?

## Recommended Stack Options (by product type)
- Landing page / content site: Astro or Next.js (SSG) + Tailwind + TypeScript + Vercel/Netlify
- SaaS / app with auth + DB: Next.js (App Router) + Tailwind + TypeScript + Supabase + Vercel
- Simple static page: plain HTML/CSS/JS or Astro, no framework overhead
- API-heavy backend: Node.js or Python FastAPI, deployed to Railway or Fly.io

## Language and Tooling Defaults
- Language: TypeScript (strict mode) unless plain HTML is sufficient
- Styling: Tailwind CSS (utility-first) or CSS Modules — no inline styles, no CSS-in-JS
- Package manager: pnpm (preferred) or npm
- Build: framework's built-in build tooling
- Linting: ESLint + Prettier required on all TypeScript/JavaScript projects
- CI/CD: Vercel auto-deploy (preferred) or GitHub Actions

## SEO-Critical Rule (Non-Negotiable)
All on-page content must be rendered server-side or statically. Never render meaningful content (headings, body copy, meta text, structured data) via client-side JavaScript only.
- Use SSR (getServerSideProps) or SSG (getStaticProps / Astro static build) for all content pages
- React client components are permitted for interactive UI only (forms, modals, toggles)
- Never rely on JS hydration for content that search engines must read

## Performance Target
Lighthouse 90+ across all four categories: Performance, Accessibility, Best Practices, SEO.
- LCP: < 2.5s
- INP: < 100ms
- CLS: < 0.1
- Initial JS bundle: < 150kb for landing pages, < 300kb for app pages

## Code Standards (Always Enforced)
- Semantic HTML: proper use of header, nav, main, article, section, footer — no div-soup
- ARIA labels on all interactive elements (buttons, inputs, links without descriptive text)
- rel="noopener noreferrer" on all external links
- No console.log, console.error, or debug output left in production builds
- No commented-out code blocks in committed files
- No jQuery, Bootstrap, or legacy UI frameworks
- No class-based React components — functional components + hooks only
- No any types in TypeScript — strict null checks enabled

## Third-Party Services (Preferred Defaults)
- Analytics: Plausible or PostHog (privacy-first, no GDPR landmines)
- Email: Resend (developer-friendly, reliable deliverability)
- Payments: Stripe (universal, well-documented)
- Auth: Supabase Auth or Clerk (depending on stack)
- File storage: Cloudflare R2 or Supabase Storage
- Monitoring: Sentry for production error tracking on any app with real users
- CMS: None by default — evaluate per product

## Hard Constraints (Never Violate)
- Never use: jQuery, Bootstrap, Moment.js, class-based React components
- Never commit: .env files, API keys, secrets of any kind
- Never deploy with: placeholder content, TODO comments, unimplemented functions
- Never build a feature before its value is proven in the MASTER.md planning phases
- Required licenses: MIT or equivalent permissive — no GPL in production dependencies

## Hosting Defaults
- Frontend: Vercel (preferred) or Netlify
- Backend/API: same platform (serverless) or Railway for persistent services
- Database: Supabase (Postgres + Auth + Storage) or Neon (Postgres-only)
- CDN: Cloudflare (preferred for custom domains and DDoS protection)
- Domain: Cloudflare Registrar (preferred for unified DNS management)
