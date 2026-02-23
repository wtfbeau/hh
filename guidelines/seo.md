# SEO Guidelines
# Injected in P02 (Market Research), P06 (Copy & SEO Framework), and P10 (Build).

## SEO Methodology
On-page fundamentals first, then content strategy. Technical foundation must be correct before content scaling.
Every product page must be built with search intent in mind from the first line of copy.

## Keyword Strategy
- Lead with user search intent: what is the user trying to accomplish, not just what words they use
- Main keyword must appear naturally in copy — not forced, not stacked
- Differentiate keyword targets by intent type: informational, commercial, transactional
- Avoid keyword cannibalization: no two pages compete for the same primary keyword
- Long-tail and specific intent terms preferred over broad head terms for new domains
- Keyword selection happens during P02 (Market Research) — never an afterthought

## On-Page Standards (Required for Every Page)
- Title tag: unique per page, includes primary keyword naturally, 50–60 characters
- Meta description: unique per page, outcome-focused, includes secondary keyword where natural, 150–160 characters
- H1: exactly one per page, contains primary keyword
- H2-H6: logical hierarchy, only as deep as content requires
- Canonical tag: set on all indexable pages, self-referencing where no duplicate risk
- OG tags: og:title, og:description, og:image, og:url — set correctly on all pages
- Twitter card meta: optional but consistent if used
- Sitemap.xml: generated and submitted for all multi-page products
- Robots.txt: configured correctly — never accidentally blocking indexable pages

## Structured Data (JSON-LD)
Use the correct schema type per page context. Apply only one primary type per page:
- Homepage (SaaS/app): SoftwareApplication
- Homepage (service/agency): Organization or LocalBusiness
- Homepage (personal brand): Person
- Blog/article pages: Article or BlogPosting
- Product/pricing pages: Product
- FAQ sections: FAQPage (nested within page schema where applicable)

Never mix schema types incorrectly or apply a schema type that does not match the page content.
Never duplicate structured data blocks on the same page.

## Metadata Anti-Patterns (Never Use)
- meta keywords tag: obsolete, never include
- Duplicate title tags across pages
- Duplicate meta descriptions across pages
- Generic or templated meta descriptions ("Welcome to our site...")
- Missing canonical tags on pages that could have duplicate URL variants
- Incorrect schema type for page context (SoftwareApplication on a blog post, etc.)
- Schema markup errors that fail Google's Rich Results Test
- Keyword stuffing in title tags or headings
- Exact-match anchor text manipulation for link building

## Search Intent Standards
- Every page targets exactly one primary intent
- Copy must reflect the intent naturally — keyword appears in context, not jammed in
- No stacking multiple keywords in headings without clear intent differentiation
- Commercial and transactional pages must have clear conversion paths
- Informational pages must deliver the information, not just tease it

## Technical SEO Defaults
- Page speed: LCP < 2.5s, Lighthouse SEO 90+ minimum
- Mobile-first: always — Google indexes mobile version
- Indexing: all content pages indexed; staging environments must have noindex
- Internal linking: every page must be reachable from at least one other page
- All images: width and height attributes set (prevents CLS), descriptive alt text
- External links: rel="noopener noreferrer" standard; rel="nofollow" on sponsored/affiliate

## Content Strategy (Applied Per Product)
- Content types are chosen per product during P02 based on target keywords and intent
- Pillar/cluster structure for content-heavy products: one authoritative pillar page, supporting cluster pages
- No content for its own sake — every page must target a real search query with real volume

## Cannibalization Prevention
- Audit page-level keyword targets before finalizing page architecture in P05
- If two planned pages target the same primary keyword: merge, differentiate intent, or remove one
- Existing pages: review before adding new content targeting similar terms

## Forbidden Practices
- meta keywords tag (any use)
- Keyword stuffing or forced keyword density targets
- Cloaking (different content for bots vs. users)
- Hidden text or links
- Duplicate content without canonical resolution
- Buying links or participating in link schemes
- Copying competitor content structure without intent differentiation
