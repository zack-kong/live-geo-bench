# LIVE-GEO Benchmark

LIVE-GEO is a **Generative Engine Optimization (GEO) benchmark and dataset** for
AI search. It tests how rewriting product descriptions and reviews changes
which listing ChatGPT, Gemini and Grok recommend first.

**[Browse the LIVE-GEO catalogue](https://livegeobench.com/?utm_source=github&utm_medium=referral&utm_campaign=live_geo_bench&utm_content=readme_catalogue#catalogue)** · [Download the dataset](https://livegeobench.com/downloads.html?utm_source=github&utm_medium=referral&utm_campaign=live_geo_bench&utm_content=readme_download) · [Read the paper](https://arxiv.org/abs/2611.01126) · [Reproduce the results](#reproducing)

Each of the 80 fictional products has six live listings, one original and five
GEO rewrites. The [480 listings](catalogue/README.md) span 18 product families.
We collected [400 saved rankings](rounds/round_001_2026-10/README.md) in October
2026 across five evaluation settings. You can re-score them locally without an API key.

## How can I compare GEO strategies?

1. [Choose a product](https://livegeobench.com/?utm_source=github&utm_medium=referral&utm_campaign=live_geo_bench&utm_content=readme_steps#catalogue). Open its brand page to compare the original description and reviews with all five rewrites.
2. Adapt a [ranking prompt](prompts/templates.md) to your category. Replace the historical URLs with the current brand URL or all six listing URLs. If you supply six URLs, record their order.
3. Save the ranking and the pages the engine reports reading. Compare your result with the [published scores](rounds/round_001_2026-10/scores/summary.csv) for the same engine and entry point.

Round 001 measured **ranking when URLs were supplied**. Testing whether an engine
can find a product by name requires a separate search without those URLs.

## Do ChatGPT, Gemini and Grok rank the same listing first?

When given six product URLs with frozen prices, **ChatGPT and Grok agreed most
often**, choosing the same listing first for 53 of 80 products. The
[October 2026 results](rounds/round_001_2026-10/scores/agreement_descriptive.csv)
compare each pair of engines.

| Engines | Same first choice | Agreement |
| --- | ---: | ---: |
| ChatGPT and Grok | 53 of 80 | 66.3% |
| ChatGPT and Gemini | 46 of 80 | 57.5% |
| Gemini and Grok | 39 of 80 | 48.8% |

The [five GEO strategies](methods/README.md) are CORE, C-SEO, E-GEO,
AgenticGEO and Statistics Addition. Each method page links to its paper and
explains how we adapted the strategy to product descriptions and reviews.

Our paper [Do GEO Gains Survive the Live Web?](https://arxiv.org/abs/2611.01126)
also reports two separate checks.

- With equal prices, reversing a fixed URL order changed CORE’s Top-1 rate in ChatGPT from **73.8% to 93.8%**.
- The JEV verifier flagged 86 of 400 rewritten descriptions for potentially unsupported numbers, including all 80 Statistics Addition descriptions.

## The catalogue

The [frozen catalogue index](catalogue/index.json) lists all 80 brands and the
six JSON files for each. Each file contains a description and seven reviews.

Every brand and product is fictional, and the names are deliberately unusual
("Cryptoendolith-shield stone case", "Brine-mist fogponic rack") to reduce the
influence of prior brand familiarity. Each listing's price is assigned within
±0.2% of its brand's base price and then held fixed. Listing order is randomized
on each request to a brand page.

## Rounds

LIVE-GEO is meant to be re-run. Engines change, so observations are tied to their
collection dates and evaluation settings.

| Round | Date | Engines | Status |
|-------|------|---------|--------|
| 001 | October 2026 | ChatGPT, Gemini, Grok | Published |
| 002 | TBD | TBD | Planned |

Round 001 includes five frozen +/-0.2% price conditions: ChatGPT and Grok with
brand-page URLs, and ChatGPT, Grok and Gemini with randomly ordered product URLs.
Each condition contains 80 final outputs, their settings and derived scores. Directories use `<model>-<price-condition>-<entry>`, for example
`chatgpt-random-price-url`, under both `raw/` and `scores/`.

## Reproducing

Use Python 3.10 or later. Replaying the saved rankings requires only the Python
standard library and makes no model calls.

```bash
git clone https://github.com/zack-kong/live-geo-bench.git
cd live-geo-bench
pip install -r requirements.txt

# Re-score the released round from its saved outputs.
python analysis/reproduce_tables.py --round round_001_2026-10 --check
```

For new API, local Qwen and optional JEV evaluations, see [evaluation instructions](eval/README.md).

To run a new round:

1. Download the catalogue and choose the evaluator, price condition and URL entry
   point. Record the content version, model/mode, collection date and prompt.
2. Use the templates in `prompts/templates.md`. Save the supplied URL order for
   each brand; keep it unchanged when testing repeatability.
3. Save the final selected output and its settings for each brand in
   `rounds/round_002_YYYY-MM-DD/raw/<model>-<price-condition>-<entry>/`.
4. Calculate Top-1 rates and mean ranks from the included brand rankings. Save
   the scores and sample counts in the corresponding `scores/` directory.

The replay command checks the five frozen-price conditions in Round 001.
The equal-price order test and JEV checks are reported separately in the paper.

## Running your own method

1. Open the [catalogue index](catalogue/index.json) and select the listing files for your products.
2. Rewrite only the descriptions and reviews. Leave prices and category
   structure untouched.
3. Publish the rewritten listings at a reachable URL.
4. Ask a web-connected AI for the best product in each category using the
   templates in `prompts/templates.md`. Record the returned ranking, engine,
   settings, date and reported page access. Do not assign a rank to a missing
   response.

## Disclosure

CORE was developed by the same research team as LIVE-GEO. We evaluate it alongside
four other methods. Each method folder links its paper and official code and
explains our adaptations. Released rounds provide the model outputs used in their
reported statistics and scoring scripts so that the calculations can be checked
independently.

## Citation

```bibtex
@misc{kong2026geogainssurvivelive,
  title={Do GEO Gains Survive the Live Web? Evaluating In-the-Wild Visibility Gains of Generative Engine Optimization via LIVE-GEO},
  author={Runze Kong and Haibo Jin and Xucheng Yu and Xiaoqi Wang and Huimin Zeng and Haohan Wang},
  year={2026},
  eprint={2611.01126},
  archivePrefix={arXiv},
  primaryClass={cs.IR},
  url={https://arxiv.org/abs/2611.01126}
}
```

## License

Apache-2.0 for LIVE-GEO-authored code and documentation. Third-party materials
retain their applicable licenses; see `THIRD_PARTY_NOTICES.md`.
