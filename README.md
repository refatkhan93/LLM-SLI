# Data for "Towards Sustainability in Large Language Models: A Review of Inference-Phase Evidence, SDG Alignment, Limitations and Recommendations"

Data cutoff: 12 December 2025. 43 models, 7 providers. Missing values are `NA` (never zero).

## Files
| File | Content |
|---|---|
| `environmental_data.csv` | Energy, carbon, water per medium query; evidence label; method |
| `economic_data.csv` | Latency, throughput, price, infrastructure breadth, sources |
| `social_data.csv` | Benchmark outcomes and provider-documented social indicators (raw values) |
| `data_dictionary.csv` | Definition, unit, scoring rule and source of every column |
| `verification_log.csv` | Provenance of every value: raw data source, entry or snapshot, formula and calculation, scoring rule, verification method and result |
| `VERIFICATION_REPORT.md` | Data verification report (29 Dec 2026) |
| `sources/jegham_dashboard_export/` | Dashboard export of Jegham et al. (2025), one CSV per provider; the Medium rows are used |
| `sources/artificial_analysis/` | Archived Artificial Analysis page (Internet Archive capture of 6 Dec 2025, the latest before the 12 Dec 2025 cutoff: https://web.archive.org/web/20251206144804/https://artificialanalysis.ai/models/gpt-5-1) and the extracted medium-prompt speed table |
| `sources/benchmarks/` | Vectara leaderboard README (commit 0a2b333, 11 Dec 2025), HELM AIR-Bench 2024 v1.19.0 results (released 24 Nov 2025), ConsistencyAI arXiv 2510.13852 v1 |
| `derived/provider_factors.csv` | Carbon and water per Wh per provider (median of the provider's dashboard Medium rows) |
| `derived/energy_calibration.csv` | Energy equation vs dashboard for the 19 calibration models, and the equation values of 9 further models without a dashboard entry (dashboard_wh empty); 28 rows |
| `derived/sdg_pillar_sli_scores.csv` | SDG, pillar and SLI scores (computed from the three data files with the scoring rules in `data_dictionary.csv`) |
| `derived/long_prompt_energy.csv` | Dashboard energy per query for the medium and long prompts of the 23 dashboard models, with the ratio long/medium (query-length check, Table S7) |

## Reproduction
Scores follow from the three data files with the rules in `data_dictionary.csv`
(log min-max normalization for continuous indicators; SDG = mean of indicators; pillar = mean of SDGs,
requiring at least two observed indicators; SLI = mean of the three pillars).
Rebuilding from these files reproduces every printed value of `derived/sdg_pillar_sli_scores.csv` (two decimals) and the SLI ranking.

Price, policy and program sources are given per value in `verification_log.csv` as Internet Archive (Wayback Machine) captures. Prices of models offered at the cutoff use captures of 14 Nov to 12 Dec 2025; retired models use the capture of their last official price. Some policy and documentation values (data-retention policies, language lists and free-tier pages) were checked against captures taken between 13 and 31 December 2025, shortly after the cutoff; the log names the capture of every value.

## verification_log.csv columns
| Column | Content |
|---|---|
| table | environmental, economic, social, derived (provider factors, calibration) or scores |
| model, provider, field, value, unit | the value as it appears in the data files |
| value_type | calculated, source value, missing, author rating, descriptive, author coding, label, source value (count), source value (sum of two list prices), coded from documented availability, author estimate (calculated), not applicable, missing (no list published), source value of predecessor model (author proxy), not applicable (self-hosted), source value (absence), missing (no period stated), missing (no first-party program found), missing (no model-specific input documentation) |
| raw_data_source | file in `sources/` or archived URL the value comes from |
| source_entry_or_snapshot | exact row, entry, snapshot date or quotation in the source |
| formula_or_calculation | formula with its inputs and intermediate results (for calculated values) |
| scoring_rule | how the value is converted to a 0-1 score and which SDG it feeds |
| verification_method | how the value was checked |
| verification_result | verified (recomputed), verified, missing (no source value), author rating (not externally verifiable), author coding (reported only), verified (recomputed; equals recorded value at its printed precision), verified (not applicable), verified (no list in the source), verified (scored 1 by rule), missing (no economic data collected), verified (no period stated in the source), verified (no source for a program), verified (no model-specific input documentation in the source) |
