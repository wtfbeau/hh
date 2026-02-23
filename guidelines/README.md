# Guidelines System

Guidelines are your persistent preferences injected into the AI Product OS at relevant phases. They are read-only during execution — the system reads them, never modifies them.

## How It Works

1. **Fill in each file once.** These are your standing instructions that apply to every product you build.
2. **At project creation**, the current state of all guidelines is snapshotted into `projects/[slug]/guidelines/`. Your live guidelines can change; projects run against their snapshot.
3. **Missing or empty files are skipped silently.** The system applies defaults and flags assumptions made.
4. **Format matters.** Use structured bullets and tables, not prose. Dense format = fewer tokens = more room for actual work.

## Files

| File | Purpose | Injected In |
|------|---------|-------------|
| `founder.md` | Your profile, skills, constraints, preferences | P01, P02, P03, P04, P05, P07 |
| `seo.md` | SEO strategy, target keywords, domain/authority context | P02, P06, P10 |
| `ux.md` | UX principles, component preferences, accessibility standards | P05, P10 |
| `brand.md` | Brand rules, visual identity, tone constraints | P03, P06 |
| `copy.md` | Copywriting rules, forbidden phrases, CTA patterns | P06, P10 |
| `tech.md` | Tech stack preferences, hosting, libraries, constraints | P07, P08, P10, P12 |

## Editing Guidelines

- Edit any file at any time
- Changes apply to new projects only (existing projects run on their snapshot)
- To apply updated guidelines to an in-progress project: manually copy updated files to `projects/[slug]/guidelines/`
- Keep each file under 500 words for optimal context window usage
- Use bullet points and tables, not paragraphs

## Completeness

You do not need to fill all files before starting. The more context you provide, the more precisely the system executes. At minimum, `founder.md` is recommended.
