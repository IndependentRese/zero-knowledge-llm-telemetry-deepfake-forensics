# Zero-Knowledge, Non-Invasive Phase-Space Telemetry for Lightweight Real-Time Inference Monitoring (Version 11.0)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25452167.svg)](https://zenodo.org/records/25452167)

**Two-File Release on Zenodo (Version 11.0):**

[![Download Executive Summary PDF](https://img.shields.io/badge/Download_Executive_Summary_PDF-4_Pages_(2.31_MB)-2ea44f?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://zenodo.org/records/25452167/files/Report_en_summary.pdf?download=1)
[![Download Full Technical Report PDF](https://img.shields.io/badge/Download_Full_Report_PDF-144_Pages_(39.73_MB)-0969da?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://zenodo.org/records/25452167/files/Report_en.pdf?download=1)

- **Start Here — Executive Summary (`Report_en_summary.pdf`, 4 pages, 2.31 MB):** Fast 5-modality digest + Case 16 `Gemini Helium` highlights + 800-sample benchmark summary + Full Report TOC  
- **Full Technical Report (`Report_en.pdf`, 144 pages, 91 color figures, 39.73 MB):** Complete datasets, failure disclosures, derivations, & 30-question Empirical Q&A (`Q1–Q18` + `I1–I12`)  
- **Zenodo Record Page (Version 11.0):** https://zenodo.org/records/25452167

## Overview
In **Version 11.0**, we add a full 120-turn empirical evaluation of Google's newly released fast-tier successor **`Gemini Helium` (`gemini-helium`, Case 16)**—expanding our controlled LLM corpus to **7 frontier models across 2 generations (`N = 1,834` sequential turns)**—alongside our **800-sample paired benchmarks across all four generative modalities (100 pairs each: Static Text 200 + Audio 200 + Static Images 200 + Video 200)**, all executed on the exact same **unmodified ~40 KB CPU-only evaluation engine** (zero runtime heap allocation, O(1) arithmetic, `0.0168 ms` steady-state, zero GPU, zero training corpus, zero semantic parsing):

- **Case 16 — Successor `Gemini Helium` (120 Turns, Figures 87–91, v11.0)**: Applied uncalibrated under our 120-turn continuous default test setup, the unmodified ~40 KB engine logged `0` zero-thought turns (`120/120` sustained), `0` empty responses, fastest `RealTPS` (`180.5 tok/s`, `1.57x Hydrogen`), and highest `>100K` `RealTPS` retention (`1.02x`). Simultaneously, total output+thinking rose `+75.5%` vs. `Hydrogen` (`162.1K -> 284.4K tok`), `CV15` contracted (`0.207 -> 0.061`) with correlation surge (`r -> +0.92`) at `89K–127K`, and normalized 4-panel curves aligned far closer with **`4 Neon` (`r = +0.942`, `RMSE = 0.083`)** than `4 Hydrogen` (`r = +0.520`, `RMSE = 0.307`) at `~2.6x` speed *(strictly external telemetry observations under our test conditions without disputing vendor benchmarks or asserting undisclosed internals)*.
- **Transparent Failure Disclosures & Section 6.3 Revision**: Directly reports quantitative failures when earlier single-clip methods (Cases 6–8) were applied as-is to 100-pair cohorts (Audio `AUC = 0.65–0.77`, Partial-Edit Images `0.4916`, Video `0.51–0.68`) and explicitly retracts earlier over-extended physical attributions in Section 6.3.
- **Case 13 — Audio (200 Live Recordings, Figures 81–82)**: `50` Studio pairs (`AUC = 1.0000`) + `50` noisy Outside pairs (`AUC = 0.9900–0.9964`); pooled single-boundary **`AUC = 0.9879–0.9920` (`96.5%–97.5%`)**, 2D active-speech plane `AUC = 0.9862`.
- **Case 14 — Static Images (200 Live Images, Figures 83–84)**: Stage 1 Full AI-Gen (`AUC = 0.9728`, `50/50` pairs) + Stage 2 color/monochrome attribute-adaptive local screening (`AUC = 0.8734`, `49/49` color + `1/1` unannounced monochrome = **`100/100` matched pairs**).
- **Case 15 — Video (200 Live Videos, Figures 85–86)**: Selective gray-zone single-core peak-frame handoff (`61%` video-decided + `39%` boundary peak frames) cuts image workload by `61%` while lifting 6-model Full AI-Gen accuracy from `80.0%` to **`88.0%`** (2D **`AUC = 0.9448–0.9468`**, `89.0%`); H.264 1–5% swaps achieve `45/50 (90.0%)` paired shift with unpaired whole-frame limit explicitly scoped at `AUC = 0.6100`.
- **Section 7 (Two-Tier Quantitative Empirical Q&A — 30 Questions)**: **18 Direct Empirical Verdicts (`Q1–Q18`)** + **12 Data-Grounded Physical Inferences (`I1–I12`)**, including `Q18` on `Gemini Helium` workload-dependent token dynamics and `I12` on uneven long-context attention reflection.

## Summary Table (All 4 Modalities — 800 Paired Live Samples on the Same ~40 KB Engine)

| Modality (`N` Samples) | Subset / Stage | ROC-AUC | Accuracy | Matched-Pair Sep. |
| :--- | :--- | :---: | :---: | :---: |
| **Static Text (`200`, Case 12)** | English Novels (`50` pairs) / Academic Papers (`50` pairs) | **`0.9916`** / **`0.9348`** | `97.0%` / `87.0%` | `50/50` / `47/50` |
| **Audio (`200`, Case 13)** | Pooled `Studio` (`50`) + Noisy `Outside` (`50`) | **`0.9920`** (Vol: `0.9879`) | **`96.5%–97.5%`** | — |
| **Static Images (`200`, Case 14)** | Stage 1 Full AI-Gen (`50`) + Stage 2 Partial Edit (`50`) | **`0.9728`** / **`0.8734`** | `93.0%` / `80.6%` | **`100/100 (100%)`** |
| **Video (`200`, Case 15)** | 6-Model Full AI-Gen (`50`, 39-video gray-zone handoff) | **`0.9448`** (2D) | **`88.0%–89.0%`** | `44/50` (Union `49/50`) |
| *Video Scope Limit (Case 15)* | *H.264 1–5% Localized Swap (`50` pairs, unpaired whole-frame)* | *`0.6100` (limit)* | *`61.0%`* | *`45/50 (90.0%)` paired* |

## Summary Table (Gen 4 Full 5-Model Lineup — Identical 120-Turn Workload)

| Metric | 4 Hydrogen (Fast) | **Gemini Helium (New Fast)** | **4 Neon (Mid-Tier)** | 4 Argon (Pre-Deprec.) | **4 Carbon (Flagship)** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Runtime / 120 Turns** | 27.6 min (13.78 s) | **26.8 min (13.39 s)** | **66.8 min (33.39 s)** | 107.9 min (53.93 s) | **124.3 min (62.14 s)** |
| **RealTPS** | 115.2 tok/s *(valid)* | **180.5 tok/s (`1.02x` >100K)** | **69.6 tok/s** | 34.5 tok/s | **41.3 tok/s** (Q3: 33.1) |
| **Output Growth (`Candidate`)** | +19.4% (Q1→Q2) | **+41.4% (Q1→Q4, `1.53x`)** | **+38.5% (Q1→Q4)** | +51.5% (Q1→Q4) | **+98.0% (Q1→Q4)** |
| **Thinking Persistence** | 14.5% (Q2+ `0`) | **100.0% (120/120)** | **100.0% (120/120)** | 0.0% (0/154 turns) | **5.0% (6/120, `<21K`)** |
| **Silent Empty / Saturation** | 40 empty (`r→-1`) | **0 empty / P3–P4 `89K+`** | **0 empty / P4 Seq 84+** | 20m 02s `503` abort | **0 empty / 57-turn Sat** |
| **Cache–Latency Correlation** | `r = -0.090` (94.3%) | **`r = -0.272` (88.3%, med 95.8%)** | **`r = -0.059` (90.3%)** | `r = -0.156` (90.2%) | **`r = +0.030` (89.6%)** |

```bibtex
@article{independent_researcher_2026_phase_space_telemetry_v11,
  title        = {Zero-Knowledge, Non-Invasive Phase-Space Telemetry for Lightweight Real-Time Inference Monitoring: LLM Reasoning Collapse Detection (7 Gemini Models, 1,834 Turns) and Large-Scale 4-Modality Paired Benchmarks (800 Live Samples: Static Text, Audio, Static Image, and Video)},
  author       = {Independent Researcher},
  year         = {2026},
  month        = {December},
  journal      = {Zenodo Technical Report (Version 11.0)},
  doi          = {10.5281/zenodo.25452167},
  url          = {https://zenodo.org/records/25452167}
}
```
