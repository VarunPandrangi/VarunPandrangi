# Varun Pandrangi

[Projects](#projects) · [Engineering checks](#engineering-checks)

I build software for decisions that depend on reliable data. My projects help buyers compare offers, students coordinate submissions, and analysts check forecasts against actual outcomes.

I work with Python, C# and .NET, TypeScript, React, Node.js, PostgreSQL, MongoDB, and Redis. The project links below lead to setup instructions, workflow diagrams, and reproducible results where available.

## Projects

| Project | What it helps people do |
| --- | --- |
| [bioRxiv Abstract Classification](https://github.com/VarunPandrangi/biorxiv-abstract-classification) | Triage research abstracts with a reproducible comparison of classical and transformer text classifiers. |
| [CampusBid](https://github.com/VarunPandrangi/campusbid-auctions) | List and bid on campus goods, with eligibility checks and an auditable auction close. |
| [Local Inference Lab](https://github.com/VarunPandrangi/cpu-llm-inference-api) | Compare five CPU model presets. Stream replies, constrain outputs to labels or typed JSON and measure token speed and memory. |
| [DeBERTa Sentiment Analysis](https://github.com/VarunPandrangi/deberta-sentiment-analysis) | Compare two reviews and flag long comments whose segments disagree about sentiment. |
| [Groupd](https://github.com/VarunPandrangi/groupd) | Coordinate student teams, publish assignments, and review submissions in one course workspace. |
| [Hybrid Predictive Maintenance](https://github.com/sunkenship2025/hybrid-predictive-maintenance) | Compare remaining-useful-life estimates against a baseline on four NASA C-MAPSS datasets. Built with a collaborator. |
| [Material Price Forecaster](https://github.com/VarunPandrangi/material-price-forecaster) | Choose a price forecast at each horizon using only past errors. Compare trend, seasonal and last-price estimates. |
| [MediCrypt](https://github.com/VarunPandrangi/medicrypt-record-vault) | Register and verify a synthetic document fingerprint in Team Backlogged’s local Ethereum prototype. |
| [OPSD PowerDesk](https://github.com/VarunPandrangi/opsd-powerdesk) | Inspect electricity-demand forecasts, intervals, and flagged hours in an interactive replay. |
| [TARS Desktop](https://github.com/VarunPandrangi/tars-desktop) | Ask what changed in a Windows app, find controls by voice and review edits before they run. Optional Qwen3.5 Vision captions run locally. |
| [Power Line Corridor Encroachment Detection](https://github.com/VarunPandrangi/powerline-corridor-encroachment) | Check paired satellite imagery and corridor masks for a model that prioritizes patches for review. |
| [ProcureBot](https://github.com/VarunPandrangi/procurebot) | Negotiate with suppliers in a shared transcript, intervene in automated replies, and export the record. |
| [ProcureX](https://github.com/VarunPandrangi/procurex-bidding-platform) | Run competitive enquiries and follow-up negotiations with separate buyer and supplier views, award previews, and an audit trail. |

## Engineering checks

| Question | Evidence |
| --- | --- |
| Can a second close change an auction award? | [CampusBid](https://github.com/VarunPandrangi/campusbid-auctions) serializes bids and settlement. A repeated close returns the recorded outcome. |
| How often does a model overestimate engine life? | The [C-MAPSS report](https://github.com/sunkenship2025/hybrid-predictive-maintenance/blob/main/results/metrics.json) covers 707 simulated engines. Adding a startup reference reduced overestimates above ten cycles on all four datasets. |
| Can demand forecasts improve on last week? | In [PowerDesk’s evaluation](https://github.com/VarunPandrangi/opsd-powerdesk/blob/main/outputs/day_ahead.json), the blended model reduced mean absolute error by 31–38% across three grids. The report also shows where the uncertainty bands fell short. |
| How much speed does a more accurate model cost? | In [18 local checks](https://github.com/VarunPandrangi/cpu-llm-inference-api/blob/main/local-results.json), Qwen3.5 4B passed 16 and LFM2.5 1.2B passed 14 in Direct mode. On the same laptop, their median decode rates were 8.87 and 37.95 tokens/s. |
| Does the classifier rely on collection keywords? | In a [five-fold comparison](https://github.com/VarunPandrangi/biorxiv-abstract-classification/blob/main/comparison.json), the log-ratio SVM classified 243 of 246 abstracts correctly. Removing the search terms reduced that count to 235. |
| Does a trend forecast beat the last price? | [Material Price Forecaster](https://github.com/VarunPandrangi/material-price-forecaster) compares errors one and three months ahead. Each estimate uses the data available on its issue date. |

![Forecast errors across three electricity grids and four engine datasets. Lower values indicate smaller errors.](docs/workflow.svg)

[PowerDesk test hours](https://github.com/VarunPandrangi/opsd-powerdesk/blob/main/outputs/day_ahead.json) · [Prior engine model](https://github.com/sunkenship2025/hybrid-predictive-maintenance/blob/b172877/results/metrics.json) · [Adjusted engine model](https://github.com/sunkenship2025/hybrid-predictive-maintenance/blob/5e7c21c/results/metrics.json)
