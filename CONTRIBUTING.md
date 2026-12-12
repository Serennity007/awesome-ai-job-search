# Contributing

Thanks for helping keep this list useful. Short version: **real tool, working link, factual one-liner, no ads.**

## What belongs here

- Tools or platforms that materially improve resume writing, ATS matching, JD analysis, interview practice, application tracking, or the skills/portfolio side of a job search.
- Both Chinese-market and English-market resources are welcome; the list is bilingual by design.
- Open-source projects are explicitly welcome — mark them `OSS` and link the GitHub repository.
- Each item appears in exactly one category. Pick the stage of the job search where a reader would actually need it.

## Requirements for a new entry

1. **It loads.** The main page must return HTTP 200 without a login wall when checked with a normal browser user agent. We re-check every link and record the result in `link-check.tsv`.
2. **It is real and current.** No dead projects, no parked domains, no products that have pivoted to something unrelated.
3. **The description is factual and short.** One sentence, 30 words max in English, no marketing superlatives, no "guaranteed interview" claims. Base it on the official site, not on a review article.
4. **`Free tier` is one of:** `free` (core use without paying), `limited` (free plan or trial with caps), `paid` (no usable free tier), `unknown` (could not verify). Do not guess a price.
5. **`Form` is one of:** `Web`, `Web + extension`, `Web + mobile`, `Web + app`, `OSS / self-host`, `OSS / local`, `OSS / CLI`. Keep it short and accurate.
6. **Risky categories are labelled.** Auto-apply bots and scraping tools must carry the ⚠️ marker and a plain-language risk note (platform terms, account restriction). We do not list tools that require your recruiting-site password or SMS codes.
7. **Both READMEs stay in sync.** Add the entry to `README.md` and `README.zh-CN.md` in the same PR, with matching URLs and equivalent wording.

## How to submit

- Open a PR that edits the two README files (and, ideally, the entry format stays identical), **or**
- Open an issue with: the URL, the category, a one-sentence factual description, and the free-tier/form values. A maintainer will add it if it fits.

## Not accepted

- Paid placement, affiliate or referral links, sponsored rows.
- Paid "internal referrals", "guaranteed offer" services, or anything selling access rather than a tool.
- Bought stars, fake reviews, or manipulated listings.
- Dead links, login-walled landing pages, or tools whose main feature cannot be verified from the official site.

## Review

A maintainer reviews each submission for link health, factual accuracy, category fit and duplicate coverage, then updates `link-check.tsv` with the check date. We may rewrite descriptions for consistency and may decline entries that duplicate an existing one. Typical turnaround is about a week; there is no payment involved in either direction.

By contributing you agree that your contribution is licensed under the repository's [MIT License](LICENSE).
