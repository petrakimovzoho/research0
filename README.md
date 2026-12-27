# Does Explicit Negative Prompting Reduce VLM-Judge Rejections on Sana 1600M? (Research 0)

[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/) [![Sana 1600M](https://img.shields.io/badge/Model-Sana%201600M-orange.svg)](https://huggingface.co/Efficient-Large-Model/Sana_1600M_1024px_diffusers) [![Nemotron-3.5-Super-VL](https://img.shields.io/badge/VLM--Judge-Nemotron--3.5--Super--VL-76B900.svg)](https://tokenfactory.nebius.com/) [![Nebius AI](https://img.shields.io/badge/Cloud-Nebius%20Serverless%20AI-blue)](https://nebius.com/) [![PydanticAI](https://img.shields.io/badge/Framework-PydanticAI-E92063.svg)](https://ai.pydantic.dev/)

Controlled A/B experiment evaluating whether **explicit negative prompt hardening** (`no signature, no artist mark, no logo, no watermark, no text, no letters`) and focal-object clarification significantly reduce VLM-judge `RETRY` rates and lower the **effective cost per accepted illustration** in an automated children's book media factory.

Built as the **Research Track** project for the **[DataTalks.Club Production AI Agents for Media Generation 2026](https://github.com/DataTalksClub)** course.

---

## Problem Description & Research Hypothesis

In the HW3 baseline batch run (`hw3-factory-run1`, 200 illustrations generated with Sana 1600M), **199 / 200 (99.5%)** images were rejected (`RETRY`) by the automated VLM judge (`google/gemma-3-27b-it`), and **199 / 200 (99.5%)** cited signature, logo, or watermark artifacts. Paying for downstream retries, video animation, or TTS on rejected assets explodes unit economics.

**Research Question:** Does appending explicit negative constraints and clarifying the primary wishlist object reduce VLM-judge `RETRY` verdicts and lower the **cost per accepted asset** when model, resolution, and seeds are held constant?

**Hypothesis:** Adding negative prompt hardening (Variant B) while keeping the model, dataset, and deterministic seeds identical to Baseline (A) will:

1. Increase the VLM-judge `PASS` rate by at least **+15 percentage points**.
2. Reduce signature/logo/watermark rejections substantially.
3. Lower the **effective cost per accepted illustration** compared to Baseline (A).

---

## Key Results (A vs B Comparison)

To ensure a fair, apples-to-apples comparison after `google/gemma-3-27b-it` was deprecated in Nebius Token Factory (`404 model_not_found`), **both** Baseline (A) and Variant (B) were evaluated using the exact same judge model: **`nvidia/Nemotron-3.5-Super-VL`**.

| Metric | Baseline (A, `a_v2`) | Hardened Prompt (B) | Delta |
| :--- | :---: | :---: | :---: |
| **Evaluated pairs** (same judge: `Nemotron-3.5-Super-VL`) | 30 | 30 | — |
| **Acceptance rate (`PASS`)** | 0.0% (0/30) | **33.3% (10/30)** | **+33.3 pp** |
| **Signature / logo rejections** | 100.0% (30/30) | **56.7% (17/30)** | **−43.3 pp** |
| **Avg. end-to-end gen latency (s)** | N/A (batch) | 28.01s | includes HTTP + `b64_json` |
| **Est. cost / generated image** | `$0.0045` | `$0.0066` | `+$0.0021` |
| **Est. cost / ACCEPTED image** | **N/A (0 PASS / ∞)** | **`$0.0198`** | **Huge win** |

* **Winning pairs (`A: RETRY → B: PASS`):** `k04`, `k06`, `k10`, `k17`, `k49`, `k106`, `k147`, `k161`, `k174`, `k193`.

---

## Experiment Architecture

```mermaid
flowchart TD
    Data["data/sample_30.csv (30 pinned records, deterministic seeds)"]
    Data --> PromptA["Baseline Prompt (A) — HW3 Spot H100 Batch"]
    Data --> PromptB["Hardened Prompt (B) — Nebius Serverless L40S"]
    PromptA --> ImgA["Baseline PNGs (hw3/code/runs/)"]
    PromptB --> ImgB["Variant B PNGs (runs/variant_b/ + S3)"]
    ImgA --> Judge["VLM Judge: nvidia/Nemotron-3.5-Super-VL (Token Factory)"]
    ImgB --> Judge
    Judge --> CacheA["runs/judge_a_v2/*.json"]
    Judge --> CacheB["runs/judge_b/*.json"]
    CacheA --> Compare["Comparison & Cost Analysis (comparison_results.csv)"]
    CacheB --> Compare
```

---

## Tech Stack & Tools

* **Image Generation**: `Efficient-Large-Model/Sana_1600M_1024px_diffusers` on **Nebius Serverless AI** (`POST /v1/images/generations`, Preemptible NVIDIA L40S).
* **VLM Quality Judge**: `nvidia/Nemotron-3.5-Super-VL` via **Nebius Token Factory** (single-`user`-message multimodal pattern).
* **Agent Framework**: **PydanticAI** (structured `Review` output schema with `verdict`, `reasons`, `fix`).
* **Storage & Artifacts**: Local JSON/CSV caching + **Nebius S3** (`petr-media-gen-2026`).
* **Analysis & Notebook**: Python 3.12, Jupyter, Pandas, HTTPX, Boto3.

---

## Repository Structure

```text
.
├── data/
│   ├── sample_30.csv               # Pinned 30-record sample with deterministic seeds
│   └── comparison_results.csv      # Final paired A/B verdicts, latencies, and reasons
├── docs/
│   └── samples/                    # Side-by-side PNG pairs (k04, k06, k10, etc.)
├── runs/
│   ├── variant_b/                  # Generated Variant B PNGs + meta.json (gen_sec, sha256)
│   ├── judge_a_v2/                 # Cached Nemotron-3.5-Super-VL verdicts for Baseline (A)
│   └── judge_b/                    # Cached Nemotron-3.5-Super-VL verdicts for Variant (B)
├── pyproject.toml                  # Project metadata & dependencies (uv / PEP 621)
├── research0_prompt_ab.ipynb       # Complete end-to-end research & evaluation notebook
├── .env.example                    # Required environment variable template
└── README.md
```

---

## Visual Evidence: Before / After Sample Pairs

Below are example pairs where **Baseline (A)** failed (`RETRY`) due to signature/logo artifacts, while **Hardened Prompt (B)** passed (`PASS`) under the same VLM judge (`nvidia/Nemotron-3.5-Super-VL`).

| Pair | Baseline (A — `RETRY`) | Variant (B — `PASS`) |
| :--- | :---: | :---: |
| **`k04`** — Sofia (*a paint set*) | <img src="docs/samples/k04_baseline_a.png" width="260"> | <img src="docs/samples/k04_variant_b.png" width="260"> |
| **`k06`** — Aino (*a plush reindeer*) | <img src="docs/samples/k06_baseline_a.png" width="260"> | <img src="docs/samples/k06_variant_b.png" width="260"> |
| **`k10`** — Isla (*a storybook*) | <img src="docs/samples/k10_baseline_a.png" width="260"> | <img src="docs/samples/k10_variant_b.png" width="260"> |

---

## Quickstart & Reproducibility

### Prerequisites

* Python 3.12 and `uv` (or `pip`)
* Completed HW3 baseline artifacts in `../hw3/` (for Baseline A images)
* Nebius AI account with **Token Factory API key** and (optional) active **Sana Serverless Endpoint**

### 1. Clone and set up the environment

```bash
git clone https://github.com/petrakimovzoho/research0
cd research0
uv venv .venv
source .venv/bin/activate
uv sync
```

### 2. Configure environment variables

Create a `.env` file with:

```env
NEBIUS_API_KEY=<your-token-factory-key>
SANA_BASE_URL=<your-nebius-serverless-endpoint-url>
SANA_TOKEN=<your-endpoint-token-if-required>
S3_ENDPOINT_URL=<your-s3-endpoint>
AWS_ACCESS_KEY_ID=<your-access-key>
AWS_SECRET_ACCESS_KEY=<your-secret-key>
BUCKET=petr-media-gen-2026
```

### 3. Run the research notebook

Open and run `research0_prompt_ab.ipynb`.

* To reproduce **only the analysis and tables** from cached artifacts without spending GPU/API credits, set `RUN_B_GEN = False` and `RUN_B_JUDGE = False` in cell 1.
* To re-run generation and judging from scratch, set both flags to `True`.

---

## Limitations & Next Steps

* **Infrastructure & latency asymmetry:** Variant A was generated in HW3 via Spot H100 batch workers, whereas Variant B used a Nebius Serverless AI endpoint (`L40S`). Recorded `gen_sec_b` includes **end-to-end HTTP + Base64 transfer latency** (spread: `6.81s`–`91.06s`, avg `28.01s`).
* **VLM-judge drift & ground truth:** Both variants were re-scored with `nvidia/Nemotron-3.5-Super-VL` for consistency, but VLM verdicts are not human ground truth and may exhibit strictness drift or false positives.
* **Sample size:** The pinned sample contains **30 records**; larger batches (100+) are needed for narrower confidence intervals.
* **Next steps:**
  1. Replace `b64_json` with direct binary responses (or co-locate the worker and endpoint in the same region) to cut transfer latency.
  2. Combine prompt hardening with human-calibrated thresholds or a lightweight corner watermark/signature detector.
  3. Validate whether negative prompting scales to downstream video keyframes (e.g., **Wan 2.2**).

---

## Research Criteria Compliance Matrix

| Criteria | Status | Supporting Artifacts |
| :--- | :---: | :--- |
| **Clear Research Question & Hypothesis** | Done | [README.md](README.md) & Section 1 of [research0_prompt_ab.ipynb](research0_prompt_ab.ipynb) |
| **Isolated Controlled Variable (A/B)** | Done | Identical `data/sample_30.csv`, fixed deterministic seeds, same model & judge |
| **Fair Judge Calibration** | Done | Both A (`runs/judge_a_v2/`) and B (`runs/judge_b/`) scored by `nvidia/Nemotron-3.5-Super-VL` |
| **Quantitative Metrics & Unit Economics** | Done | Section 6 & `data/comparison_results.csv` (`PASS` rate, rejection rate, cost / accepted image) |
| **Visual Evidence** | Done | Section 7 & `docs/samples/` side-by-side PNG pairs |
| **Reproducibility & Caching** | Done | Cached JSON/PNG artifacts, pinned `sample_30.csv`, `RUN_B_GEN`/`RUN_B_JUDGE` toggles |
| **Limitations & Actionable Next Steps** | Done | Section 8 of [research0_prompt_ab.ipynb](research0_prompt_ab.ipynb) & [README.md](README.md) |
