# kommunkoll

**Keep an eye on what Swedish municipalities are planning, with a source for every claim.**

## Summary

kommunkoll is a self-hosted AI pipeline that automatically collects public planning information from Swedish municipalities (detailed plans, noise, water and sewage, roads, building permits), lets a local language model propose structured findings, and then lets deterministic rules decide what is kept. Every finding comes with a word-for-word quote, a page number and a link to the source. It is built for property buyers, agents and investors who need to know what will change around a property. *"Ha koll"* is Swedish for "keep an eye on it".

> Status: working prototype for four municipalities in southern Sweden (Trelleborg, Ystad, Skurup, Sjöbo). This repository contains the project description for the *Building AI* course. The implementation currently lives in a private repository. Not a legal or financial advisory tool.

## Background

Buying property in Sweden means knowing what will change around it: a new detailed plan next door, a planned road, noise limits, water and sewage capacity. All of this is public under the Swedish principle of public access to official records, but it is scattered across municipal websites, notice boards, council minutes and long PDFs, all in Swedish. Each of Sweden's 290 municipalities publishes differently, so a single scraper does not scale. Foreign buyers, small agents and investors cannot realistically read it all, and even locals miss things.

My motivation: I am an independent AI consultant living in Sweden and building tools for property due diligence. I want to show that small, local, privacy-respecting AI can do work that used to take hours of manual reading.

## How is it used?

The first users are property buyers, real-estate agents and investors. For an address, the system shows the relevant findings from the home municipality and, if the property lies close to a border, from the neighbouring municipality as well, always with the quote and a link to the source page.

People affected by the system include municipal staff, whose public documents are read, and residents who are mentioned indirectly in planning documents. I therefore keep to object and area information, mask personal data, respect `robots.txt` and rate limits, and block statements by private individuals from the output.

## Data sources and AI methods

**Data.** Only public sources: municipal websites and PDFs, regional authority pages, and Statistics Sweden's open municipal border file for computing neighbours. No personal data is collected. Personal identity numbers, e-mail addresses, phone numbers and vehicle plates are masked before processing.

**Pipeline.**

```
discover -> fetch -> mask -> prefilter -> extract (LLM) -> rule checks -> report
```

1. **Discover**: web search plus seed pages, restricted to a per-municipality domain allowlist.
2. **Fetch**: polite crawling (honest user agent, `robots.txt`, 2 s delay). HTML and PDF text with page numbers, cached per municipality.
3. **Mask**: personal data is masked before any further processing.
4. **Prefilter**: chunking, keyword scoring, document classes and versions, focus on own, neighbouring or distant municipality.
5. **Extract**: a local open-weight model (Qwen 3.6, 35B-A3B, 4-bit quantised, via `llama.cpp`, CPU only) proposes up to six findings per chunk as JSON: type, priority, place, summary, verbatim quote.
6. **Rule checks** decide what survives: the quote must appear word for word in the source, numbers and property designations must exist in the text, places are matched to the municipality, outdated documents are flagged, duplicates are merged, and statements by private individuals are blocked.
7. **Report**: a Markdown report plus a database and the raw model answers.

The key principle: **the model proposes, deterministic rules decide.** A deterministic parser reads list pages such as "ongoing detailed plans" without any model.

**Reproducible by design.** Runs use temperature 0 and a fixed seed. Replaying stored raw answers re-applies the rules in seconds, so every rule change can be compared with earlier runs before a long model run. In tests, identical inputs produced byte-identical raw answers.

**Onboarding a new municipality.** A tool reads the border file to compute neighbours, finds the official domain and seed pages, derives plan patterns and places, and writes a draft configuration plus a checklist in which every entry is marked verified or unverified. Nothing is guessed.

**Results so far.**

| Municipality | Findings in report | Notes |
|---|---|---|
| Skurup (latest full run) | 131 | 110 min, 100 % of quotes verified in the sources, no personal data in the report |
| Ystad | 107 | replay of the full run |
| Trelleborg | 74 | replay of the full run |
| Sjöbo | in progress | first blind onboarding test |

The code base has an automated test suite of 532 tests.

## Challenges

- **Summaries are labels, not evidence.** In checks, about 12 % of the model's findings had a summary that went beyond the quote. The quote and the source link are the evidence; do not rely on the summary alone.
- Translation from Swedish to German can still produce wrong words or genders; recurring errors are fixed by rules, not by prompting.
- Some document types (for example building-permit notices) still yield no findings.
- Every municipality's website differs. Onboarding is nearly automatic, but expect more manual work outside the first region.
- The tool does not give legal advice, predictions or guarantees, and does not replace reading the original documents.
- A legal review (data protection) is required before any public launch. Property designations and street addresses of building permits appear without applicants.

## What next?

- All 33 municipalities in Skåne, then Sweden-wide (a first pass for Skåne is estimated at 50 to 65 hours of compute on one small CPU machine)
- Scheduling, change detection and alerts so the information stays current
- Geocoding and distance-based retrieval: findings from a neighbouring municipality are matched by how close they are to a given address
- A second stage in which a stronger model writes the buyer-facing text per order
- Further public risk-data modules (for example contaminated-land registers)

## Acknowledgments

[llama.cpp](https://github.com/ggml-org/llama.cpp), the Qwen model family (Alibaba Cloud), [SearXNG](https://github.com/searxng/searxng), Poppler, [shapely](https://github.com/shapely/shapely), [pyogrio](https://github.com/geopandas/pyogrio) and Python. Statistics Sweden (SCB) for the open municipal border data. The Swedish municipalities and authorities that publish their documents openly. Built and tested together with Claude (Anthropic) as a coding and research assistant.

## License

This description is released under the GNU Affero General Public License v3.0 (see `LICENSE`). Copyright (c) 2026 the repository owner.
