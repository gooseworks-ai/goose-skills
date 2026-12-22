---
name: firecrawl-alexandria-lead-research
description: >
  Build prioritized B2B prospect lists and account briefs by pairing
  firecrawl-alexandria, Lead Gen, and Lead Research workflows to find
  deliverable work emails, company firmographics, and live web signals through
  Firecrawl Alexandria people and company data providers alongside Firecrawl
  /search and Firecrawl /scrape.
version: 1.0.0
---

# Firecrawl Alexandria Lead Research

Use this playbook when a sales or growth team needs a prioritized list of target accounts, decision-makers, deliverable work emails, and live web signals in one pass. It pairs the `firecrawl-alexandria`, Lead Gen, and Lead Research workflows across [Firecrawl Alexandria](https://alexandria.firecrawl.dev/categories/people) and [Company Data](https://alexandria.firecrawl.dev/categories/company) providers with live page reads through Firecrawl `/search` and Firecrawl `/scrape`.

## When to use

- Building a scoped outbound list from an ICP definition (industry, headcount band, region, funding stage, or tech stack).
- Expanding from a seed set of winning accounts to lookalike companies and their buying committees.
- Preparing pre-call account briefs that combine structured firmographics with current pricing, product, and hiring signals from the live web.
- Resolving missing work emails for a vetted shortlist without paying to reveal low-fit contacts.

## Non-negotiables

1. **Search before spending Firecrawl credits on contact reveals.** Run free or low-cost search previews first, filter out wrong-fit companies and titles, and enrich only the approved shortlist.
2. **State listed Firecrawl credit costs before paid calls.** Inspect each provider action's listed Firecrawl credit price before running a batch, and confirm the budget cap with the user when enriching more than 10 records.
3. **Record provenance on every row.** Every enriched field keeps the provider name, observation date, and source URL so the team can audit stale or conflicting values.
4. **Separate live facts from outreach inferences.** A pricing page change or job posting is a fact; why the buyer cares is a hypothesis to test on the call.
5. **Respect terms-gated providers.** Some Firecrawl Alexandria providers (such as Apollo or FullEnrich) require one-time org-admin terms acceptance before execution. If a provider returns a terms requirement, surface the approval link and continue with the next available provider in the waterfall.

## Inputs

Collect these fields before starting:

- **Target ICP**: industry, headcount range, geography, and optional technology or funding filters.
- **Target roles**: exact titles or seniority levels (for example, VP Engineering, Head of Data, RevOps Lead).
- **Seed accounts (optional)**: domains of known target accounts or current best customers for lookalike expansion.
- **Output cap**: maximum number of accounts and contacts per account (default 10 accounts, 2 contacts per account).
- **Exclusions**: existing customers, active opportunities, competitors, or domains to skip.

## Decision flow

### Step 1: Build and qualify the account list

Start from seed domains when the user supplies them, or run company discovery through Firecrawl Alexandria [Company Data](https://alexandria.firecrawl.dev/categories/company) providers:

- **Firmographic enrichment**: resolve domain, headquarters, headcount, industry, funding history, and detected technologies using providers such as Apollo (`companies/enrich`), Prospeo (`companies/enrich`), Findymail (`companies/enrich`), PredictLeads (`companies/enrich`), or FullEnrich (`companies/lookup`).
- **Lookalike expansion**: when starting from best-customer domains, query PredictLeads (`companies/similar`) or Findymail (`companies/similar`) to generate candidate accounts with similarity reasons.
- **Exclusion gate**: drop every account that fails ICP thresholds or matches the exclusion list before looking up contacts.

### Step 2: Check live web signals

Database records lag behind product launches, pricing updates, and team changes. For each qualified account, run Firecrawl `/search` and Firecrawl `/scrape` (returning clean Markdown or structured JSON) on the company's public pages:

- Homepage and product pages to confirm current positioning and active product lines.
- Pricing and documentation pages to confirm self-serve vs enterprise motion and technical fit.
- Newsroom, changelog, and careers pages for concrete timing hooks (new product lines, enterprise tier launches, open roles in the buyer's department).

When a database field conflicts with the company's live website (for example, an outdated company description or headcount band), note both values and prefer the live site for messaging.

### Step 3: Find the buying committee (search first)

For each qualified account, discover candidates by role and seniority before spending Firecrawl credits on email reveals:

- Start with Apollo (`people/search`), which returns previews before reveal, or Prospeo (`people/search`) and FullEnrich (`people/search`) when additional coverage is needed.
- Keep only current employees whose title matches the buyer persona (decision-maker, champion, or technical evaluator).
- Deduplicate contacts by canonical profile URL or full name plus company domain.

### Step 4: Run a cost-ordered work email waterfall

Resolve work emails only for the vetted contacts from Step 3, stopping at the first deliverable match on the company's domain:

1. **First pass**: Apollo (`people/match`) or Findymail (`people/email-find`), keeping matches that belong to the target employer's domain.
2. **Second pass (misses only)**: Prospeo (`people/email-find`) for remaining contacts without a match.
3. **Third pass (misses only)**: FullEnrich (`contacts/work-email`) for high-priority contacts still missing an address.

Reject free-mail domains, generic role mailboxes (such as `info@` or `sales@`), and addresses belonging to a former employer. Keep the answering provider name next to every email.

### Step 5: Assemble the deliverable

Deliver two outputs in the project folder or directly in chat:

1. **Prioritized account and contact table** with columns: Account, Domain, Fit Tier (A/B), Live Web Signal (with source URL), Contact Name, Title, Work Email, Email Source, and Next Step.
2. **Short summary** listing total accounts screened, accounts qualified, contacts resolved, email match rate by provider, and any excluded or terms-gated items.

## Quality checks before finishing

- Every account matches the stated ICP and passed the exclusion check.
- Every live web signal includes a working source URL observed in this run.
- Every contact currently works at the target company and has a domain-matched work email (or is explicitly marked `needs_manual_lookup`).
- No contact was enriched twice across providers once a valid work email landed.

## Troubleshooting

- **Short provider list returned during discovery**: confirm a valid Firecrawl API key is configured, because Firecrawl Alexandria requires an authenticated account rather than keyless mode.
- **Provider returns a terms-acceptance error**: share the dashboard URL returned by Firecrawl so an org admin can accept the provider's terms, and continue the waterfall with already-enabled providers.
- **Low match rate on small or non-US companies**: broaden title synonyms in Step 3 (for example, adding "Head of" and "Director" alongside "VP") and rely on Firecrawl `/search` and `/scrape` of leadership and press pages to identify the owner before running email lookup.
- **Conflicting company data**: keep both the structured provider value and the live website observation, mark the conflict, and anchor outreach copy on the live site.
