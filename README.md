# Varun Pandrangi

[Projects](#projects) · [Engineering checks](#engineering-checks)

I build software for decisions that depend on reliable data. My projects help buyers compare offers, students coordinate submissions, and analysts check forecasts against actual outcomes.

I work with TypeScript, React, Node.js, Python, PostgreSQL, MongoDB, and Redis. The project links below lead to setup instructions, workflow diagrams, and reproducible results where available.

## Projects

| Project | What it helps people do |
| --- | --- |
| [bioRxiv Abstract Classification](https://github.com/VarunPandrangi/biorxiv-abstract-classification) | Triage research abstracts with a reproducible comparison of classical and transformer text classifiers. |
| [CampusBid](https://github.com/VarunPandrangi/campusbid-auctions) | List and bid on campus goods, with eligibility checks and an auditable auction close. |
| [CPU LLM Inference API](https://github.com/VarunPandrangi/cpu-llm-inference-api) | Run text generation on CPU and measure request latency with a repeatable benchmark. |
| [DeBERTa Sentiment Analysis](https://github.com/VarunPandrangi/deberta-sentiment-analysis) | Compare two reviews and flag long comments whose segments disagree about sentiment. |
| [Groupd](https://github.com/VarunPandrangi/groupd) | Coordinate student teams, publish assignments, and review submissions in one course workspace. |
| [Hybrid Predictive Maintenance](https://github.com/sunkenship2025/hybrid-predictive-maintenance) | Compare remaining-useful-life estimates against a baseline on four NASA C-MAPSS datasets. Built with a collaborator. |
| [Material Price Forecaster](https://github.com/VarunPandrangi/material-price-forecaster) | Compare Holt and Theil–Sen forecasts against the last price at one- and three-month horizons. |
| [MediCrypt](https://github.com/VarunPandrangi/medicrypt-record-vault) | Register and verify a synthetic document fingerprint in Team Backlogged’s local Ethereum prototype. |
| [OPSD PowerDesk](https://github.com/VarunPandrangi/opsd-powerdesk) | Inspect electricity-demand forecasts, intervals, and flagged hours in an interactive replay. |
| [Power Line Corridor Encroachment Detection](https://github.com/VarunPandrangi/powerline-corridor-encroachment) | Check paired satellite imagery and corridor masks for a model that prioritizes patches for review. |
| [ProcureBot](https://github.com/VarunPandrangi/procurebot) | Negotiate with suppliers in a shared transcript, intervene in automated replies, and export the record. |
| [ProcureX](https://github.com/VarunPandrangi/procurex-bidding-platform) | Run competitive enquiries and follow-up negotiations with separate buyer and supplier views, award previews, and an audit trail. |

## Engineering checks

| Question | Evidence |
| --- | --- |
| Can a second close change an auction award? | [CampusBid](https://github.com/VarunPandrangi/campusbid-auctions) serializes bids and settlement. A repeated close returns the recorded outcome. |
| How often does a model overestimate engine life? | The [C-MAPSS report](https://github.com/sunkenship2025/hybrid-predictive-maintenance/blob/main/results/metrics.json) measures overestimates on 707 test engines across four operating datasets. |
| Can demand forecasts improve on last week? | In [PowerDesk’s evaluation](https://github.com/VarunPandrangi/opsd-powerdesk/blob/main/outputs/day_ahead.json), the boosted model reduced mean absolute error by 28–34% across three grids. The report also shows where the uncertainty bands fell short. |
| Does a trend forecast beat the last price? | [Material Price Forecaster](https://github.com/VarunPandrangi/material-price-forecaster) compares errors one and three months ahead. Each estimate uses the data available on its issue date. |

![Forecast errors across three electricity grids and four engine datasets. Lower values indicate smaller errors.](docs/workflow.svg)

[PowerDesk test hours](https://github.com/VarunPandrangi/opsd-powerdesk/blob/main/outputs/day_ahead.json) · [Prior engine model](https://github.com/sunkenship2025/hybrid-predictive-maintenance/blob/b172877/results/metrics.json) · [Adjusted engine model](https://github.com/sunkenship2025/hybrid-predictive-maintenance/blob/5e7c21c/results/metrics.json)
