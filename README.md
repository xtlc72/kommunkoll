# kommunkoll

**Keep an eye on what Swedish municipalities are planning, with a source for every claim.**

*"Ha koll"* is Swedish for "keep an eye on it". kommunkoll is a self-hosted pipeline that collects public planning information from Swedish municipalities (detailed plans, noise, water and sewage, roads, building permits), lets a local language model propose structured findings, and then lets **deterministic rules decide** what is kept. Every finding carries a word-for-word quote, a page number and a link to the source.

> Status: working prototype for four municipalities in southern Sweden (Trelleborg, Ystad, Skurup, Sjöbo). This repository contains the project description for the *Building AI* course. The implementation currently lives in a private repository. Not a legal or financial advisory tool. See [Limitations](#limitations).

## Why

Buying property in Sweden means knowing what will change around it: a new detailed plan next door, a planned road, noise limits, water and sewage capacity. All of this is public under the Swedish principle of public access to official records, but it is scattered across municipal websites, notice boards, council minutes and long PDFs, all in Swedish. Each of Sweden's 290 municipalities publishes differently, so a single scraper does not scale. kommunkoll tries to make this readable, checkable and repeatable.

My motivation: I am an independent AI consultant living in Sweden and building tools for property due diligence. I want to show that small, local, privacy-respecting AI can do work that used to take hours of manual reading.

## How it works

```
discover -> fetch -> mask -> prefilter -> extract (LLM) -> rule checks -> report
```

1. **Discover**: web search plus seed pages, restricted to a per-municipality domain allowlist.
2. **Fetch**: polite crawling (honest user agent, `robots.txt`, 2 s delay). HTML and PDF text with page numbers, cached per municipality.
3. **Mask**: personal identity numbers, e-mail addresses, phone numbers and vehicle plates are masked before any further processing.
4. **Prefilter**: chunking, keyword scoring, document classes and versions (plan description, consultation report, notice, ...), focus on own, neighbouring or distant municipality, caps per document.
5. **Extract**: a local open-weight model (Qwen 3.6, 35B-A3B, 4-bit quantised, via `llama.cpp`, CPU only) proposes up to six findings per chunk as JSON: type, priority, place, summary, verbatim quote.
6. **Rule checks** decide what survives:
   - the quote must appear word for word in the source (at least 8 words)
   - numbers and property designations must exist in the text
   - place matching and municipality assignment (own, neighbour, distant)
   - outdated deadlines and old documents are flagged
   - terminology fixes for recurring translation errors
   - priority "high" requires a keyword in the quote itself, not just in the summary
   - duplicates are merged
   - statements by private individuals in consultation documents are blocked
7. **Report**: Markdown report with sections (own municipality, ongoing plans, neighbouring municipalities and region, municipality-wide, no place reference), plus a database and the raw model answers.

A deterministic parser reads list pages such as "ongoing detailed plans" without any model.

### Reproducible by design

Runs use temperature 0 and a fixed seed. Replaying stored raw answers re-applies the rules in seconds, so every rule change can be compared against previous runs before a long model run. In tests, identical inputs produced byte-identical raw answers.

### Onboarding a new municipality

A tool reads Statistics Sweden's open border file to compute neighbours (shared border line), finds the official domain and seed pages, derives plan patterns and places, and writes a draft configuration plus a checklist in which **every entry is marked verified or unverified**. Nothing is guessed. The target is at most one manual correction per municipality.

## Results so far

| Municipality | Findings in report | Notes |
|---|---|---|
| Skurup (latest full run) | 131 | 110 min, 100 % of quotes verified in the sources, no personal data in the report |
| Ystad | 107 | replay of the full run |
| Trelleborg | 74 | replay of the full run |
| Sjöbo | in progress | first blind onboarding test |

The code base has an automated test suite of 532 tests.

## Privacy and responsible use

- Only public sources; polite crawling; `robots.txt` is respected.
- Object and area information only. No personal data is collected or published. Identity numbers, e-mails, phone numbers and vehicle plates are masked; statements by private individuals in consultation documents are blocked from the report.
- Property designations and street addresses of building permits appear without applicants. A legal review (data protection) is required before any public launch.

## Limitations

- **Summaries are labels, not evidence.** In checks, about 12 % of the model's findings had a summary that went beyond the quote. The quote and the source link are the evidence; do not rely on the summary alone.
- Translation from Swedish to German can still produce wrong words or genders; recurring errors are fixed by rules, not by prompting.
- Some document types (e.g. building-permit notices) still yield no findings.
- Every municipality's website differs. Onboarding is nearly automatic, but expect more manual work outside the first region.
- The tool does not give legal advice, predictions or guarantees, and does not replace reading the original documents.

## What next

- All 33 municipalities in Skåne, then Sweden-wide (a first pass for Skåne is estimated at 50 to 65 hours of compute on one small CPU machine)
- Scheduling, change detection and alerts so the information stays current
- Geocoding and distance-based retrieval: findings from a neighbouring municipality are matched by how close they are to a given address
- A second stage in which a stronger model writes the buyer-facing text per order
- Further public risk-data modules (e.g. contaminated-land registers)

## Acknowledgments

[llama.cpp](https://github.com/ggml-org/llama.cpp), the Qwen model family (Alibaba Cloud), [SearXNG](https://github.com/searxng/searxng), Poppler, [shapely](https://github.com/shapely/shapely), [pyogrio](https://github.com/geopandas/pyogrio) and Python. Statistics Sweden (SCB) for the open municipal border data. The Swedish municipalities and authorities that publish their documents openly. Built and tested together with Claude (Anthropic) as a coding and research assistant.

## License

This description is released under the GNU Affero General Public License v3.0 (see `LICENSE`). Copyright (c) 2026 the repository owner.
