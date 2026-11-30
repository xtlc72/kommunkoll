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
| Sjöbo | n/a | first blind onboarding test |

The code base has an automated test suite of 532 tests.

## Example output

These are excerpts from a real run for the municipality of Skurup (Sweden, November 2026). Every finding carries a verbatim quote and a link to the public source document.

**1. Noise protection in a detailed plan**

- **Type:** `buller_immission` (noise)
- **Priority:** high
- **Location:** Skurup, southern part of the plan area
- **Summary:** The plan requires noise protection of at least 3 metres in the southern part of the plan area, next to existing housing.
- **Quote:** "Planförslaget reglerar även att bullerskydd (minst 3 meter) ska uppföras i planområdets södra del närmast befintlig bostadsfastighet." (The plan proposal also regulates that noise protection (at least 3 metres) is to be built in the southern part of the plan area, closest to the existing residential property.)
- **Source:** [Skurup municipality, plan description for a detailed plan, adopted version, page 8](https://www.skurup.se/download/18.481b930c19ddcab3fe41499/1777548821852/KS%202019.1319%20DP%20kv.%20Karl%20och%20Olof,%20etapp%201%20Planbeskrivning%20Antagande.pdf)

**2. Planned housing and hotel development**

- **Type:** `detaljplan` (detailed development plan)
- **Priority:** medium
- **Location:** Skönabäck, Skurup
- **Summary:** A detailed plan is being prepared for parts of the area, aiming at about 240 homes, a hotel with 190 rooms and a preschool.
- **Quote:** "En detaljplan håller på att tas fram för delar av området. En del av detaljplanens syfte är att möjliggöra för cirka 240 bostäder i form av friliggande villor, parhus och radhus, hotell med 190 rum samt en förskola." (A detailed plan is being prepared for parts of the area. Part of the purpose of the plan is to enable about 240 homes in the form of detached houses, semi-detached houses and terraced houses, a hotel with 190 rooms and a preschool.)
- **Source:** [Skurup municipality, housing supply programme 2024-2027 (consultation draft), page 49](https://www.skurup.se/download/18.7d107b68193955b9d972aaab/1734014140727/Bostadsf%C3%B6rs%C3%B6rjningsprogram%20f%C3%B6r%20Skurups%20kommun%202024-2027_Samr%C3%A5dshandling%20%28003%29.pdf)

**3. Stormwater retention required by a plan**

- **Type:** `va` (water and sewage, including stormwater)
- **Priority:** medium
- **Location:** Skurup, plan area
- **Summary:** The plan sets a protective provision for facilities that delay stormwater, with a total volume of at least 200 m³ within the area.
- **Quote:** "Detaljplanen säkerställer genom en skyddsbestämmelse (Anläggningar för fördröjning av dagvatten med en minsta total volym på 200 m³ ska finnas inom användningsområdet.)" (The detailed plan ensures through a protective provision (Facilities for delaying stormwater with a minimum total volume of 200 m³ must be located within the area of use.))
- **Source:** [Skurup municipality, plan description for a detailed plan, adopted version, page 25](https://www.skurup.se/download/18.481b930c19ddcab3fe41499/1777548821852/KS%202019.1319%20DP%20kv.%20Karl%20och%20Olof,%20etapp%201%20Planbeskrivning%20Antagande.pdf)

**4. Road project in a neighbouring municipality**

- **Type:** `vag` (roads and cycle paths)
- **Priority:** medium
- **Location:** Svedala (neighbouring municipality), Tittentévägen, section Svedala-Tittenté
- **Summary:** A new cycle route is planned along Tittentévägen (road 596) on the Svedala-Tittenté section.
- **Quote:** "Nytt cykelstråk längs Tittentévägen (väg 596) planeras på delen Svedala-Tittenté." (A new cycle route along Tittentévägen (road 596) is planned on the Svedala-Tittenté section.)
- **Source:** [Swedish Transport Administration (Trafikverket), road plan description E65 Svedala-Börringe, consultation version of 2023-06-14, page 100](https://bransch.trafikverket.se/contentassets/36d648949c434ee0a76181c355e959f4/gallande/0c070001_planbeskrivning.pdf)

The quote is the evidence, the summary is only a label.

**Stored record** (the structure behind finding 4; field names translated to English, summary in English):

```json
{
  "type": "vag",
  "priority": "medium",
  "place": "Tittentévägen (väg 596), Svedala-Tittenté",
  "status": "Samråd",
  "summary": "A new cycle route is planned along Tittentévägen (road 596) on the Svedala-Tittenté section.",
  "quote": "Nytt cykelstråk längs Tittentévägen (väg 596) planeras på delen Svedala-Tittenté.",
  "source_url": "https://bransch.trafikverket.se/contentassets/36d648949c434ee0a76181c355e959f4/gallande/0c070001_planbeskrivning.pdf",
  "page": 100,
  "rule_fields": {
    "municipality": "Svedala",
    "plan_number": null,
    "places": ["Svedala"],
    "parcels": [],
    "document_stage": "Samråd",
    "document_stage_date": "2023-06-14",
    "document_date": "2023-07-10",
    "municipality_wide": false,
    "no_location_reference": false
  }
}
```

The municipality, plan number, status and parcels are assigned or checked by rules, not by the model. In this run (Skurup, 131 findings in the report), every quote was checked as verbatim text of its source document.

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
