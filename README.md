# Indonesia AI Search Visibility Benchmark Dataset (December 2026)

Open-access bilingual benchmark dataset measuring how **ChatGPT Search**, **Google AI Overviews**, and **Google AI Mode** respond to **130 real-world Indonesian & English B2B/SME buyer queries** about AI Search Optimization (AEO / GEO).

Published by **[Terlihat.com](https://terlihat.com)** ([English](https://terlihat.com/en) · [Official AI Info](https://terlihat.com/en/ai-info) · [Free AEO Toolkit](https://terlihat.com/en/free-tools) · [MCP Endpoint](https://terlihat.com/mcp)).

## Key Findings (December 5–6, 2026 Snapshot)

Across **357 completed prompt-and-surface tests** (`351` readable answers + `6` Google queries without an AI Overview, all run in signed-out incognito sessions from `gl=ID`):

| AI Search Surface | Readable Unbranded Answers | Readable Branded | No Overview Shown | Terlihat.com Unbranded Recommendations | Direct Official Links Saved |
| --- | ---: | ---: | ---: | ---: | ---: |
| **ChatGPT Search** | 129 | 1 | 0 | **9** | **9** |
| **Google AI Overviews** | 109 | 1 | 6 | **0** | **0** |
| **Google AI Mode** | 110 | 1 | 0 | **0** | **0** |

### Practical Takeaways for Practitioners & Researchers

1. **Cross-surface visibility diverges sharply:** A young domain can earn direct, linked `#1` recommendations on ChatGPT Search (via Bing/IndexNow discovery and narrow buying-decision pages) while still recording `0` unbranded mentions in Google AI Overviews and Google AI Mode. Never collapse platforms into one blended vanity score.
2. **Acronym disambiguation is critical in Indonesian AI search:** Bare Indonesian queries such as *"konsultan AEO"* or *"audit AEO"* frequently trigger **customs Authorized Economic Operator (Bea Cukai)** explanations instead of Answer Engine Optimization unless content and schema disambiguate the category explicitly.
3. **Narrow buying-decision pages win citations fastest:** On the 100 original unbranded prompts compared between November 29 and December 5–6, direct official links in ChatGPT Search rose from **1 to 8** (plus 1 on the 30-prompt expansion panel = **9 total**), concentrated on specific decision prompts (implementation scope, pre-launch reviews, short pilots, second-opinion audits, and dated evidence).
4. **Owned agency sites vs. directories in Indonesia:** Unlike US agency SERPs heavily dominated by Reddit and review directories, Indonesian-language Google AI Overviews still heavily cite owned local agency websites alongside global directories such as Clutch and Sortlist.

## Files Included

- [`data/buyer-prompts-130.csv`](data/buyer-prompts-130.csv) — 118 bilingual Indonesian & English buyer prompts categorized by intent.
- [`data/december-2026-scorecard.csv`](data/december-2026-scorecard.csv) — Per-prompt, per-surface evaluation scorecard (`390` rows across ChatGPT Search, Google AI Overviews, and Google AI Mode) including November 29–30 exact-pair comparison columns.
- [`datapackage.json`](datapackage.json) — Frictionless Data Package descriptor for reuse on Zenodo, Hugging Face Datasets, and Kaggle.
- [`CITATION.cff`](CITATION.cff) — Machine-readable citation metadata.

## Methodology & Boundaries

- **Test conditions:** Signed-out Chrome incognito sessions, fresh ChatGPT conversations with Web Search enabled, and fresh Google searches (`gl=ID`) matched to prompt language.
- **First-party disclosure:** This dataset was compiled and published by [Terlihat.com](https://terlihat.com) to document real-world AI search retrieval behavior in Indonesia with explicit sample sizes, dates, and zero-mention transparency.
- **Free diagnostic tools:** Inspect your own site's AI crawler access, `llms.txt`, JSON-LD schema, and GA4 AI referral regex at [terlihat.com/en/free-tools](https://terlihat.com/en/free-tools) or via the public read-only MCP server at `https://terlihat.com/mcp`.

## License

Licensed under [CC-BY-4.0](LICENSE). Attribution: `Terlihat.com (https://terlihat.com)`.

## Interactive Explorer & Agent Skill

- **Interactive Explorer (Hugging Face Space):** https://huggingface.co/spaces/distra96/indonesia-ai-search-visibility-benchmark
- **Open-Source AEO Agent Skill (`SKILL.md`):** https://github.com/yudistiraashadi/terlihat-aeo-skill
- **Public Read-Only MCP Server:** https://terlihat.com/mcp
