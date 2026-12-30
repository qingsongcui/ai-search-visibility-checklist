---
name: ai-search-visibility-audit
description: Free, vendor-neutral 21-item AI search visibility checklist (GEO / AEO) to audit AI crawler access, page citability, branded and unbranded prompt panels, and source-linked claim verification.
---

# AI Search Visibility Audit (Checklist & Workflow)

Use this skill when auditing whether AI search engines (ChatGPT Search, Claude Search, Perplexity, Google AI Overviews) can fetch a site, mention the brand, link to owned URLs, and cite claims accurately.

## Step 1: Check AI crawler access

Verify `/robots.txt` and live public responses before sampling AI answers:

1. Fetch `https://<domain>/robots.txt` and confirm HTTP 200 plain text (an HTML challenge page or 401/403/429 means access is `unknown`, not allowed).
2. Evaluate search crawlers separately from training crawlers:
   - **AI search & answer fetchers:** `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`.
   - **Model training crawlers:** `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `Meta-ExternalAgent`, `Bytespider`.
   - **Classic search baseline:** `Googlebot`, `Bingbot` (Google AI Overviews require regular Google Search indexing and snippet eligibility).
3. Or run the free RFC 9309 checker at `https://fieldlabskills.com/tools/ai-crawler-checker/`.

## Step 2: Audit citable pages

For every priority URL you want cited:

- State key facts (price, formats, requirements, limits, non-fit scenarios) once in plain text near the top without requiring JavaScript, login, or a consent wall.
- Include a visible publication or update date and keep it accurate when facts change.
- Retire, redirect, or label outdated pages so AI answers do not quote stale details.

## Step 3: Build separate branded and unbranded prompt panels

Never mix branded and unbranded prompts into a single rate:

- **Unbranded prompts (10–20):** Category discovery, shortlisting, requirement checks, and comparisons without the brand name.
- **Branded prompts (7 types):** Identity, fit, comparison, price/plans, requirements, trust, and alternatives. See `https://fieldlabskills.com/guides/branded-ai-search-questions/`.
- Fix the engine, mode, locale/region, and fresh-session state; record unknown settings as `unknown`.

## Step 4: Log answers and verify cited sources

Keep one row per prompt attempt using [`checklist.csv`](../../checklist.csv):

1. Record **answer state** (`AI answer shown`, `no AI answer`, or `capture failed` with reason). Do not drop failed or non-AI attempts from the denominator.
2. Record **brand mentions** separately from **owned-domain citations** (at least one visible source link resolving to a domain you control).
3. Open each cited URL and grade **claim support** (`supported`, `contradicted`, `unclear`, or `unavailable`) with the exact passage.
4. After publishing fixes, rerun the exact same prompt panel under comparable conditions.

## Full reference

- Checklist CSV: `checklist.csv` in this repository (`qingsongcui/ai-search-visibility-checklist`)
- Free deterministic MCP server (Claude Code / Cursor / Codex, zero API key): `npx -y @fieldlab/seo-mcp` (`https://github.com/qingsongcui/fieldlab-seo-mcp`)
- Full guide & worksheet: `https://fieldlabskills.com/guides/ai-search-visibility-audit/`
- Free crawler checker: `https://fieldlabskills.com/tools/ai-crawler-checker/`
