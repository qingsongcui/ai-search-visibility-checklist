# AI Search Visibility Checklist

A free, vendor-neutral checklist for auditing whether AI search engines can reach your site, name your brand, and cite pages you own.

It covers four steps:

1. [Crawler access](#1-crawler-access): can AI search crawlers fetch the pages you want cited?
2. [Citable pages](#2-citable-pages): does the page that should be cited state the facts clearly?
3. [Question panel](#3-question-panel): which customer questions will you test, and under what settings?
4. [Answer log](#4-answer-log): what did each answer say, and which sources did it link?

Every item is also in [`checklist.csv`](checklist.csv) (item, how to check, pass condition), so you can copy it into a spreadsheet and track status per site.

Last reviewed: 2026-12-30.

## Install as an AI Agent Skill or MCP Server

Install the [`ai-search-visibility-audit`](skills/ai-search-visibility-audit/SKILL.md) skill directly into compatible coding agents:

```sh
npx skills add qingsongcui/ai-search-visibility-checklist
```

To run the crawler, `/llms.txt`, pre-release `robots.txt` diff, and single-page technical SEO checks deterministically inside **Claude Code, Cursor, or Codex** (6 free local tools, zero API key, MIT), add [`@fieldlab/seo-mcp`](https://github.com/qingsongcui/fieldlab-seo-mcp):

```sh
npx -y @fieldlab/seo-mcp
```

See [fieldlabskills.com/mcp](https://fieldlabskills.com/mcp/) for Claude Code, Cursor, and Codex JSON configs, or follow the [How to Do GEO & Technical SEO step-by-step guide](https://fieldlabskills.com/guides/how-to-do-geo/) and download the free 85-page [Browser SEO & GEO Field Guide PDF](https://fieldlabskills.com/assets/resources/the-browser-seo-field-guide.pdf) (no email required; [manual overview](https://fieldlabskills.com/manual/)).

---

## 1. Crawler access

Search crawlers and training crawlers are controlled separately. Blocking a training crawler does not remove you from AI search results, and allowing it does not put you in them.

| Token | Operator | What it is used for | Group |
| --- | --- | --- | --- |
| `OAI-SearchBot` | OpenAI | ChatGPT search results and citations | Search |
| `ChatGPT-User` | OpenAI | Pages fetched when a ChatGPT user asks | Search |
| `Claude-SearchBot` | Anthropic | Claude search results and citations | Search |
| `Claude-User` | Anthropic | Pages fetched when a Claude user asks | Search |
| `PerplexityBot` | Perplexity | Perplexity search index and citations | Search |
| `Perplexity-User` | Perplexity | Pages fetched when a Perplexity user asks | Search |
| `GPTBot` | OpenAI | Model training | Training |
| `ClaudeBot` | Anthropic | Model training | Training |
| `Google-Extended` | Google | Gemini training and grounding | Training |
| `Applebot-Extended` | Apple | Apple Intelligence training | Training |
| `CCBot` | Common Crawl | Open web dataset used for training | Training |
| `Meta-ExternalAgent` | Meta | Meta AI training | Training |

Google AI Overviews and AI Mode use pages that regular Google Search has indexed. `Google-Extended` does not control whether a page can appear there.

- [ ] Fetch `/robots.txt` and confirm it returns 200 with plain text, not an HTML error or challenge page.
- [ ] For each search token above, confirm the paths you want cited are allowed. Remember that a crawler follows only the most specific matching `User-agent` group.
- [ ] Decide on training tokens separately and write the decision down.
- [ ] Open each priority page while signed out. Record the final URL after redirects, the status code, and whether the main content is visible without scripts, sign-in, or a consent wall.
- [ ] Check that firewall, CDN, or bot-protection rules do not block the search crawlers' published IP ranges.
- [ ] For Google AI features, confirm the page is indexed and eligible for a snippet (no `noindex`, no `nosnippet` on the passage you want quoted).

Free tool: the [AI crawler checker](https://fieldlabskills.com/tools/ai-crawler-checker/) reads a site's robots.txt and reports which of these tokens are allowed or blocked. It returns "unknown" when it gets an HTML page instead of a robots file.

## 2. Citable pages

- [ ] Each fact a buyer needs (price, supported formats, eligibility, requirements, limits) is stated once, in plain text, on a page you own.
- [ ] That page has a visible updated date, and the date changes when the facts change.
- [ ] The page title and first paragraph say what the page is about in the words customers use.
- [ ] Claims that depend on a measurement say when and how it was measured.
- [ ] Old pages with outdated facts are updated, redirected, or clearly marked as archived.
- [ ] Optional: a `/llms.txt` file lists your key pages with one-line descriptions.

## 3. Question panel

- [ ] Write 10–20 real customer questions. Include questions about shortlisting, checking a requirement, and comparing alternatives.
- [ ] Keep questions that name your brand in a separate group from questions that leave the brand open. Report the two groups separately.
- [ ] Use the same engine and mode for the whole panel. Start a fresh conversation for each question where the interface allows it.
- [ ] Save the exact prompt, date and time, language, region as displayed, and sign-in state. Write "unknown" for settings you cannot see.
- [ ] Keep the panel fixed between runs. Compare markets or modes as separate groups, not as one number.

For the branded group, the [branded AI search questions guide](https://fieldlabskills.com/guides/branded-ai-search-questions/) has seven question types with templates and what a correct answer should contain.

## 4. Answer log

Keep one row per prompt attempt with these fields:

| Field | What to save |
| --- | --- |
| Query and settings | Prompt ID, exact text, branded or unbranded group, engine, mode, time, observed settings |
| Answer state | AI answer shown, no AI answer shown, or capture failed (with the reason) |
| Brand mention | Whether the answer names the brand or a verified alias, with the exact excerpt. Record an explicit recommendation as a separate field |
| Linked citation | Each source link shown, its final URL after redirects, and whether it is your domain or a third party |
| Claim support | For one important claim, open the cited page and mark it supported, contradicted, unclear, or unavailable, with the passage |

- [ ] Report mentions and owned-domain citations as two separate counts, each over the number of captured AI answers in that group.
- [ ] Count a response once toward the owned-domain citation rate when at least one source link resolves to a URL you control.
- [ ] Report attempts with no AI answer and failed captures next to the counts. Do not drop them.
- [ ] When you change a page, write down what changed and when it went live. Rerun the same panel after a comparable interval and keep the sample size with the result.

Example: five prompts, three AI answers, one organic-only result, one failed capture. Two answers name the brand and one links to the brand's own site. Report 2 of 3 mentions (67%) and 1 of 3 owned-domain citations (33%), plus the two uncaptured attempts.

### Platform reports to compare against

Keep these separate from your own sample; each measures a different part of the journey.

- Google Search Console: impressions for your URLs in Google's AI features.
- Bing Webmaster Tools AI Performance: cited pages and grounding queries across supported Microsoft AI experiences.
- Web analytics: visits with `utm_source=chatgpt.com` from ChatGPT search referral links.

---

## Longer guide, 100-site benchmark & free 85-page PDF

- 100-site interactive benchmark (Dec 2026): [AI Crawlers & `llms.txt` across 100 Tech Websites](https://fieldlabskills.com/research/ai-crawler-benchmark/) ([download CSV](https://fieldlabskills.com/research/ai-crawler-benchmark/data.csv))
- Full step-by-step GEO & technical SEO playbook: [How to do GEO and technical SEO](https://fieldlabskills.com/guides/how-to-do-geo/)
- Free 85-page, 20-chapter PDF handbook (no email wall): [The Browser SEO & GEO Field Guide](https://fieldlabskills.com/manual/) ([direct PDF](https://fieldlabskills.com/assets/resources/the-browser-seo-field-guide.pdf))
- Full visibility audit walkthrough with downloadable worksheet and worked example: [AI search audit: an AI visibility checklist](https://fieldlabskills.com/guides/ai-search-visibility-audit/)

## Contributing

Issues and pull requests are welcome, especially new crawler tokens with a link to the operator's documentation, and corrections when a platform changes how it reports AI traffic.

## License

[MIT](LICENSE). Maintained by [Field Lab](https://fieldlabskills.com/).
