# Data verification report

**Paper:** *Towards Sustainability in Large Language Models: A Review of Inference-Phase Evidence, SDG Alignment, Limitations and Recommendations*

**Scope:** 43 models from 7 providers. Data cutoff 12 December 2025. Verification completed 29 December 2026.

`verification_log.csv` records, for every value in `environmental_data.csv`, `economic_data.csv` and `social_data.csv`, and for every derived score:
- the raw data source,
- the exact entry or snapshot,
- the formula with its inputs,
- the scoring rule,
- the verification method and result.

This report summarizes that log.

## 1. Summary

Every value is one of the following:
- **Source value.** Taken from a named external source. The source file is in `sources/`, or the source is an archived web page.
- **Calculated value.** Derived by a formula stated in the supplementary material and recomputed during verification.
- **Author rating or coding.** Identified as such.
- **Missing.** Recorded as NA when no source exists at the data cutoff. Missing values are never filled with zero.

Sources are Internet Archive captures named in the log. Some policy and documentation values (data-retention policies, language lists and free-tier pages) were checked against captures taken between 13 and 31 December 2025, shortly after the cutoff.

Rebuilding the scores from the three data files with the scoring rules in `data_dictionary.csv` reproduces every published SDG, pillar and index score: 602 of 602 values at two decimals, with an identical ranking.

| Result | Values |
|---|---|
| Verified against the source, or recomputed from the formula (value present) | 1,507 |
| Verified absence: the source was checked and the indicator is NA (no list, no period stated, no program, no model-specific value, not applicable or self-hosted) | 44 |
| Score cells recomputed as empty (pillar or index not computable) | 111 |
| Missing (no source value at the data cutoff) | 170 |
| Author ratings (model card, benchmark disclosure, developer resources) | 129 |
| Author codings reported but not scored (training-data policy, civic partnership) | 86 |

## 2. Environmental data

| Data | Values | Source | Verification |
|---|---|---|---|
| Energy, energy SD, carbon and water (dashboard) | 23 models | Jegham et al. (2025) dashboard export, `sources/jegham_dashboard_export/`. Each model uses the medium-prompt row of the variant stated in the paper (e.g. "GPT-5 (low)", "GPT-4o (Nov)", "Gemini 2.5 Pro (AI Studio)") | Compared row by row; every cell equals the export value |
| Predecessor values | 2 models | Same export: Mistral Medium 3 for Mistral Medium 3.1, and Mistral Large 2 (Azure) for Mistral Large 24.11 | Compared with the export |
| Equation estimates | 7 models | Jegham et al. Eq. 1–3, with latency and throughput from the Artificial Analysis archive, size class, H100 node power, provider PUE and calibration factor 0.9705 | Recomputed. Inputs and intermediate results are in the log |
| Measured-energy estimate | LLaMA 1 65B | Samsi et al. (2023): 3.5 J per output token × 1,000 tokens × PUE 1.14 | Recomputed |
| Carbon and water of the estimates | 8 models | Energy × provider factor (`derived/provider_factors.csv`) | Recomputed |
| Provider factors | 7 providers | Median carbon/energy and water/energy over the provider's dashboard rows | Recomputed |
| Calibration factor | 19 models | Median of dashboard / equation energy: 0.9705. Spearman ρ = 0.92. Median leave-one-out error ×1.16 (mean 1.25, root mean square 1.41, largest 3.2 for Gemini 2.5 Pro) | Recomputed |
| No value | 10 models | Neither a dashboard entry nor speed data at the cutoff | NA |

## 3. Economic data

| Data | Values | Source | Verification |
|---|---|---|---|
| Latency and throughput | 28 models | Artificial Analysis, Internet Archive capture of 6 Dec 2025 (latest before the cutoff), medium prompt (`sources/artificial_analysis/`). The entry name of each model is given in the log | Re-extracted from the archived page |
| Price (1M input + 1M output tokens) | 38 models | Provider pricing pages: Internet Archive captures of 14 Nov to 12 Dec 2025 for models offered at the cutoff. Retired models use the capture of their last official price; DeepSeek-R1 and DeepSeek-V3, whose API names served DeepSeek-V3.2 at the cutoff, use their last official DeepSeek prices (archived 1 May 2025). LLaMA models use Amazon Bedrock on-demand prices | Compared with the archived pages |
| Infrastructure breadth | 38 models | Rule: 1 if the model was offered through a global multi-region cloud or the provider's own global data centers before the cutoff (35 models); 0.5 if it was served only through the provider's own regional platform (3 Mistral models: Mistral Small 3.2, Magistral Medium 1.2 and Mistral Medium 3.1, whose versions were not listed on Azure AI Foundry, Vertex AI or Amazon Bedrock before the cutoff); NA if the model was not served at the cutoff. Sources are model-specific cloud catalogue pages and availability announcements (Azure AI Foundry, Amazon Bedrock, Vertex AI, Oracle Cloud Infrastructure), archived before the cutoff | Model listed on the cited catalogue page or announcement |

## 4. Social data

| Data | Values | Source | Verification |
|---|---|---|---|
| Hallucination rate | 20 models | Vectara leaderboard README, commit 0a2b333 (11 Dec 2025) | Compared with the downloaded file |
| Risk mitigation | 26 models | HELM AIR-Bench 2024 v1.19.0 (24 Nov 2025), overall score (HELM column "Refusal Rate"). The entry whose snapshot matches the Table 2 release is used; the same weights served by another host are accepted; preview snapshots are not used for released models | Compared with the downloaded file |
| Demographic consistency | 8 models | ConsistencyAI, arXiv:2510.13852 v1, Table 1 | Compared with the downloaded file |
| Data retention | 7 providers | Archived privacy and API data policies; the quotations are in the log | Policy text read. DeepSeek states no period, so its value is missing. Meta has no first-party API, so its models are self-hosted |
| Languages | 7 providers | Provider documentation and model cards. DeepSeek: R1 paper and V3 technical report (Chinese and English). Google: 38 languages listed (March 2025 model page). LLaMA 4: 12. Mistral: languages named per model card (Large 24.11: 11; Small 3.2: 25); no list for Mistral Medium 3.1, Magistral Medium 1.2 or Codestral 25.01. xAI publishes no list. Models without a list are missing | Compared with the documentation |
| Modalities | 42 models | Model pages and input guides archived near the cutoff. A modality counts when the documentation states direct input. Retrieval or OCR tools are not counted. Gemini 1.0 Ultra has no model page, and its technical report does not distinguish model sizes, so its value is missing | Compared with the documentation |
| Free API tier | 29 models | Archived pricing and rate-limit pages. Not applicable to Meta (no first-party API) or to models retired at the cutoff | Compared with the archived pages |
| Educational access, academic collaboration | 7 providers | Provider announcements. DeepSeek academic collaboration: joint DeepSeek-AI and Tsinghua University research (arXiv:2504.02495). No DeepSeek education program was found, so that value is missing | Announcements and papers read |
| Open weights | 43 models | Licenses and model repositories | Checked |
| Model card, benchmark disclosure, developer resources | 43 models | Author ratings of provider documentation, on the scales defined in the supplementary material | Not externally verifiable |

## 5. Scores and robustness

| Item | Value |
|---|---|
| Models with an SLI | 31 |
| Highest SLI | Gemini 2.5 Flash-Lite 0.91, LLaMA 4 Maverick 0.87, Gemini 2.5 Flash 0.86, LLaMA 4 Scout 0.85, Gemini 2.0 Flash 0.83 |
| Lowest SLI | Grok 4 0.42 |
| Median SLI, open-weight vs closed | 0.58 vs 0.62 |
| Random pillar weights (1,000 Dirichlet draws), median / 5th-percentile Kendall τ (random seed 0) | 0.83 / 0.53 |
| Missing values as zero, τ | 0.82 |
| Dashboard values only, τ | 1.00 (22 models) |
| Estimates ×1.16 / ÷1.16 (median calibration error, applied as printed), τ | 0.97 / 0.99 |
| Estimates ×1.41 / ÷1.41 (root-mean-square calibration error), τ | 0.96 / 0.97 |
| Models still listed, τ | 0.99 (20 models, 19 with an SLI) |
| Leave one indicator out, minimum τ | 0.86 (latency) |

## 6. Reproduction

The three data files and the rules in `data_dictionary.csv` are enough to reproduce `derived/sdg_pillar_sli_scores.csv`.

Every source file used for verification is in `sources/`. Every web source is given in `verification_log.csv` as an archived (Wayback Machine) or dated URL.
