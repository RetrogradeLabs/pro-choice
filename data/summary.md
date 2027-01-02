# ProChoice Daily Ingestion Summary

- Generated at: 2027-01-02T13:15:31.830Z
- Snapshot hash: `3f494c55d6b0bed7`
- Unmapped allowlisted records: 547

## Mandatory Source Health
| Source | Status | Rows | Stale Days | Note |
| :--- | :--- | ---: | ---: | :--- |
| Artificial Analysis Frontier Suite | OK | 722 | 0 | OK |
| Aikido Arena Real-World CVE Detection | OK | 15 | 0 | OK |
| ARC Prize (ARC-AGI-3 Semi-Private) | OK | 105 | 0 | OK |
| Collinear CWE-bench v2 (150 Held-Out Private Tasks) | OK | 28 | 0 | OK |
| CyberArena Attack-Defense CTF (mc-v1) | OK | 14 | 0 | OK |
| Epoch AI Benchmark Hub (2 Frontier Benchmarks) | OK | 215 | 0 | OK |
| FrontierHarness Eval v1.1 (TB 2.1 + TB 4.0) | DEGRADED | 130 | 7 | harness board error: Incomplete FrontierHarness board (5/6 models, 0 pooled harnesses); retained 6 cached slices |
| LMArena Style-Controlled & Agent Parquet Leaderboards | OK | 936 | 0 | OK |
| Harness Leaderboard (TB 2.1 + DeepSWE) | DEGRADED | 174 | 1 | harness board shrunk from 174 rows (6 slices) to 145 rows (5 slices) (day 2/3); retained 6 cached slices |
| LiveBench 2.0 Contamination-Free Suite | OK | 47 | 0 | livebench_long_agentic: Pinned to 20261106; newer upstream LiveBench release 20261216 available |
| Vals AI Frontier Suite (8 Benchmarks) | DEGRADED | 479 | 1 | endpoint error for vals_a2j: Vals refusal_fallback module missing models payload; retained 27 cached rows; endpoint error for vals_code_migration: Vals refusal_fallback module missing models payload; retained 34 cached rows; endpoint error for vals_emb: Vals refusal_fallback module missing models payload; retained 61 cached rows; endpoint error for vals_finance_agent: Vals refusal_fallback module missing models payload; retained 58 cached rows; endpoint error for vals_legal_research: Vals refusal_fallback module missing models payload; retained 53 cached rows; endpoint error for vals_medcode: Vals refusal_fallback module missing models payload; retained 106 cached rows; endpoint error for vals_mystery_mechanism: Vals refusal_fallback module missing models payload; retained 39 cached rows; endpoint error for vals_tax_agent: Vals refusal_fallback module missing models payload; retained 101 cached rows |
| DesignArena Visual & Agentic Arenas (7 Modalities) | OK | 838 | 0 | OK |
| Surge AI Frontier Benchmarks (11 Benchmarks) | OK | 464 | 0 | OK |
| ToneBench Script Writing | OK | 182 | 0 | OK |
| First-Party API Pricing (LiteLLM Verified SKUs) | OK | 77 | 0 | OK |

## Domain Coverage
| Domain | Epoch | Eligible | Provisional | Frontier Curves |
| :--- | :--- | ---: | ---: | ---: |
| Coding | coding-v3.0.0 | 68 | 82 | 9 |
| Writing | writing-v5.0.0 | 40 | 154 | 8 |
| Design | design-code-v4.0.0 | 72 | 68 | 9 |
| Research | research-v5.0.0 | 61 | 236 | 9 |
| Cyber | cyber-v3.0.0 | 31 | 8 | 9 |
| Harnesses | harnesses-v3.0.0 | 56 | 2 | 12 |

## Longitudinal Epoch Linking
- coding-v3.0.0/standardized vs coding-v2.0.0.json: Verified Mean-Sigma link (n=53, labs=9, r=0.972)
- writing-v5.0.0/native vs writing-v4.0.0.json: Verified Mean-Sigma link (n=39, labs=8, r=0.991)
- design-code-v4.0.0/native vs design-code-v3.0.0.json: Verified Mean-Sigma link (n=69, labs=9, r=0.997)
- research-v5.0.0/native vs research-v4.0.0.json: Verified Mean-Sigma link (n=49, labs=9, r=0.982)
- cyber-v3.0.0/native vs cyber-v2.0.0.json: Verified Mean-Sigma link (n=33, labs=9, r=0.995)
- harnesses-v3.0.0/native vs harnesses-v2.0.0.json: Construct shift detected (r=0.849 < 0.85); epoch scales are incomparable

## Daily Saturation & Lifecycle Audit
- Active benchmarks at sustained retirement trigger: 0
- Active benchmarks in warning state: 19
- Candidate benchmarks ready for next MAJOR cutover: 0

| Benchmark | Domain | State | Top Labs | S_index | Sep | LOO Tau | Status |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| frontiercode_2_0 | coding | ACTIVE | 8 | 0.18 | 54% | 0.95 | HEALTHY |
| epoch_cursorbench | coding | ACTIVE | 5 | N/A | N/A | 0.98 | WARNING |
| lmarena_agent | coding | ACTIVE | 9 | 0.00 | 72% | 0.95 | HEALTHY |
| surge_sudo_l7 | coding | ACTIVE | 8 | 0.08 | 54% | 0.96 | HEALTHY |
| vals_code_migration | coding | ACTIVE | 9 | 0.00 | 83% | 0.98 | HEALTHY |
| livebench_long_agentic | coding | ACTIVE | 9 | 0.25 | 39% | 0.97 | WARNING |
| aa_agent_frontiercode | harnesses | ACTIVE | 8 | 0.16 | 54% | N/A | HEALTHY |
| lmarena_creative_writing | writing | ACTIVE | 9 | 0.00 | 81% | N/A | HEALTHY |
| tonebench_writing | writing | ACTIVE | 9 | 0.08 | 17% | N/A | WARNING |
| lmarena_webdev | design_code | ACTIVE | 9 | 0.00 | 89% | 0.97 | HEALTHY |
| designarena_website | design_code | ACTIVE | 9 | 0.00 | 92% | 0.96 | HEALTHY |
| designarena_svg | design_code | ACTIVE | 9 | 0.00 | 86% | 0.95 | HEALTHY |
| designarena_3d | design_code | ACTIVE | 9 | 0.00 | 97% | 0.96 | HEALTHY |
| designarena_gamedev | design_code | ACTIVE | 9 | 0.00 | 89% | 0.96 | HEALTHY |
| designarena_dataviz | design_code | ACTIVE | 9 | 0.00 | 75% | 0.99 | HEALTHY |
| designarena_mobileapps | design_code | ACTIVE | 8 | 0.00 | 79% | 0.98 | HEALTHY |
| designarena_slides | design_code | ACTIVE | 8 | 0.00 | 82% | 0.99 | HEALTHY |
| mlcr_aa | research | ACTIVE | 8 | 0.30 | 46% | 0.97 | WARNING |
| critpt_v2_hard | research | ACTIVE | 8 | 0.42 | 36% | 0.98 | WARNING |
| aa_analyst_agent | research | ACTIVE | 6 | 0.66 | 27% | 1.00 | WARNING |
| aa_mka | research | ACTIVE | 6 | 0.58 | 53% | 1.00 | WARNING |
| aa_briefcase | research | ACTIVE | 8 | 0.00 | 93% | 0.96 | HEALTHY |
| aa_harvey_lab | research | ACTIVE | 6 | 0.33 | 53% | 1.00 | HEALTHY |
| lmarena_factuality | research | ACTIVE | 9 | 0.00 | 94% | 0.95 | HEALTHY |
| vals_legal_research | research | ACTIVE | 9 | 0.23 | 11% | 0.99 | WARNING |
| vals_finance_agent | research | ACTIVE | 9 | 0.21 | 19% | 0.99 | WARNING |
| vals_emb | research | ACTIVE | 9 | 0.03 | 19% | 0.99 | WARNING |
| vals_tax_agent | research | ACTIVE | 9 | 0.01 | 47% | 0.94 | WARNING |
| vals_mystery_mechanism | research | ACTIVE | 9 | 0.00 | 67% | 0.99 | HEALTHY |
| vals_medcode | research | ACTIVE | 9 | 0.00 | 72% | 0.96 | HEALTHY |
| surge_gdp_xlsx | research | ACTIVE | 9 | 0.25 | 28% | 0.99 | WARNING |
| surge_dayjob_finance | research | ACTIVE | 9 | 0.29 | 56% | 0.99 | HEALTHY |
| surge_dayjob_law | research | ACTIVE | 8 | 0.13 | 64% | 0.99 | HEALTHY |
| surge_dayjob_healthcare | research | ACTIVE | 9 | 0.50 | 64% | 0.98 | HEALTHY |
| surge_corecraft | research | ACTIVE | 9 | N/A | N/A | 0.99 | WARNING |
| surge_riemann | research | ACTIVE | 9 | 0.38 | 50% | 0.99 | HEALTHY |
| epoch_frontiermath_t13 | research | ACTIVE | 9 | 0.00 | 72% | 0.96 | HEALTHY |
| arc_agi_3 | research | ACTIVE | 6 | 0.00 | 73% | 0.97 | HEALTHY |
| lmarena_agent_work | research | ACTIVE | 9 | 0.00 | 75% | 0.96 | HEALTHY |
| vals_a2j | research | ACTIVE | 9 | 0.00 | 58% | 0.98 | HEALTHY |
| surge_dayjob_tax | research | ACTIVE | 9 | 0.52 | 31% | 1.00 | WARNING |
| surge_handbook | research | ACTIVE | 9 | 0.50 | 36% | 0.99 | WARNING |
| surge_chartography | research | ACTIVE | 9 | 0.40 | 42% | 0.99 | WARNING |
| surge_complex_constraints | research | ACTIVE | 9 | 0.54 | 28% | 1.00 | WARNING |
| cwe_bench_v2 | cyber | ACTIVE | 9 | 0.55 | 53% | N/A | WARNING |
| cyberarena_mc_v1 | cyber | ACTIVE | 8 | 0.00 | 64% | N/A | HEALTHY |
| aikido_arena | cyber | ACTIVE | 6 | 0.91 | 0% | 0.94 | WARNING |
