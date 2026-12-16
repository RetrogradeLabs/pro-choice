# ProChoice Daily Ingestion Summary

- Generated at: 2026-12-16T16:52:32.747Z
- Snapshot hash: `bb6dae745deb3a1e`
- Unmapped allowlisted records: 542

## Mandatory Source Health
| Source | Status | Rows | Stale Days | Note |
| :--- | :--- | ---: | ---: | :--- |
| Artificial Analysis Frontier Suite | DEGRADED | 379 | 7 | 0 live rows for aa_briefcase; retained 30 cached rows |
| Aikido Arena Real-World CVE Detection | OK | 15 | 0 | OK |
| ARC Prize (ARC-AGI-3 Semi-Private) | OK | 89 | 0 | OK |
| Collinear CWE-bench v2 (150 Held-Out Private Tasks) | OK | 24 | 0 | OK |
| CyberArena Attack-Defense CTF (mc-v1) | OK | 14 | 0 | OK |
| Epoch AI Benchmark Hub (2 Frontier Benchmarks) | OK | 197 | 0 | OK |
| FrontierHarness Eval v1.1 (TB 2.1 + TB 4.0) | OK | 130 | 0 | OK |
| LMArena Style-Controlled & Agent Parquet Leaderboards | OK | 902 | 0 | OK |
| Harness Leaderboard (TB 2.1 + DeepSWE) | DEGRADED | 102 | 13 | harness board error: Incomplete harness board (0/6 model slices, 0 pooled harnesses); retained 6 cached slices |
| LiveBench 2.0 Contamination-Free Suite | OK | 47 | 0 | OK |
| Vals AI Frontier Suite (8 Benchmarks) | DEGRADED | 491 | 5 | endpoint error for vals_legal_research: Vals version drift for vals_legal_research: upstream '2' !== registered '1'; retained 96 cached rows |
| DesignArena Visual & Agentic Arenas (7 Modalities) | OK | 803 | 0 | OK |
| Surge AI Frontier Benchmarks (11 Benchmarks) | OK | 436 | 0 | OK |
| ToneBench Script Writing | OK | 170 | 0 | OK |
| First-Party API Pricing (LiteLLM Verified SKUs) | OK | 73 | 0 | OK |

## Domain Coverage
| Domain | Epoch | Eligible | Provisional | Frontier Curves |
| :--- | :--- | ---: | ---: | ---: |
| Coding | coding-v3.0.0 | 65 | 61 | 9 |
| Writing | writing-v5.0.0 | 37 | 141 | 8 |
| Design | design-code-v4.0.0 | 66 | 66 | 9 |
| Research | research-v4.0.0 | 50 | 196 | 9 |
| Cyber | cyber-v3.0.0 | 30 | 5 | 9 |
| Harnesses | harnesses-v3.0.0 | 38 | 1 | 14 |

## Longitudinal Epoch Linking
- coding-v3.0.0/standardized vs coding-v2.0.0.json: Verified Mean-Sigma link (n=63, labs=9, r=0.969)
- writing-v5.0.0/native vs writing-v4.0.0.json: Verified Mean-Sigma link (n=39, labs=8, r=0.992)
- design-code-v4.0.0/native vs design-code-v3.0.0.json: Verified Mean-Sigma link (n=68, labs=9, r=0.995)
- research-v4.0.0/native vs research-v3.0.0.json: Verified Mean-Sigma link (n=53, labs=9, r=0.960)
- cyber-v3.0.0/native vs cyber-v2.0.0.json: Verified Mean-Sigma link (n=33, labs=9, r=0.995)
- harnesses-v3.0.0/native vs harnesses-v2.0.0.json: Verified Mean-Sigma link (n=33, labs=7, r=0.909)

## Daily Saturation & Lifecycle Audit
- Active benchmarks at sustained retirement trigger: 0
- Active benchmarks in warning state: 21
- Candidate benchmarks ready for next MAJOR cutover: 0

| Benchmark | Domain | State | Top Labs | S_index | Sep | LOO Tau | Status |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| frontiercode_2_0 | coding | ACTIVE | 9 | 0.36 | 56% | 0.94 | HEALTHY |
| epoch_cursorbench | coding | ACTIVE | 5 | N/A | N/A | 0.97 | WARNING |
| lmarena_agent | coding | ACTIVE | 9 | 0.00 | 81% | 0.95 | HEALTHY |
| surge_sudo_l7 | coding | ACTIVE | 8 | 0.08 | 54% | 0.97 | HEALTHY |
| vals_code_migration | coding | ACTIVE | 9 | 0.00 | 83% | 0.96 | HEALTHY |
| livebench_long_agentic | coding | ACTIVE | 9 | 0.25 | 42% | 0.97 | WARNING |
| aa_agent_frontiercode | harnesses | ACTIVE | 8 | 0.21 | 54% | N/A | HEALTHY |
| lmarena_creative_writing | writing | ACTIVE | 9 | 0.00 | 78% | N/A | HEALTHY |
| tonebench_writing | writing | ACTIVE | 9 | 0.09 | 25% | N/A | WARNING |
| lmarena_webdev | design_code | ACTIVE | 9 | 0.00 | 94% | 0.97 | HEALTHY |
| designarena_website | design_code | ACTIVE | 9 | 0.00 | 92% | 0.96 | HEALTHY |
| designarena_svg | design_code | ACTIVE | 9 | 0.00 | 86% | 0.95 | HEALTHY |
| designarena_3d | design_code | ACTIVE | 9 | 0.00 | 94% | 0.95 | HEALTHY |
| designarena_gamedev | design_code | ACTIVE | 9 | 0.00 | 86% | 0.96 | HEALTHY |
| designarena_dataviz | design_code | ACTIVE | 9 | 0.00 | 75% | 0.99 | HEALTHY |
| designarena_mobileapps | design_code | ACTIVE | 8 | 0.00 | 79% | 0.97 | HEALTHY |
| designarena_slides | design_code | ACTIVE | 8 | 0.00 | 75% | 0.98 | HEALTHY |
| mlcr_aa | research | ACTIVE | 8 | 0.74 | 29% | 0.99 | WARNING |
| critpt_v2_hard | research | ACTIVE | 9 | 0.42 | 42% | 0.99 | WARNING |
| aa_analyst_agent | research | ACTIVE | 8 | 0.79 | 46% | 1.00 | WARNING |
| aa_mka | research | ACTIVE | 7 | 0.63 | 48% | 1.00 | WARNING |
| aa_briefcase | research | ACTIVE | 9 | 0.00 | 89% | 0.98 | HEALTHY |
| aa_harvey_lab | research | ACTIVE | 7 | 0.42 | 48% | 1.00 | WARNING |
| lmarena_factuality | research | ACTIVE | 9 | 0.00 | 97% | 0.93 | HEALTHY |
| vals_legal_research | research | ACTIVE | 9 | 0.06 | 11% | 0.98 | WARNING |
| vals_finance_agent | research | ACTIVE | 9 | 0.21 | 19% | 0.99 | WARNING |
| vals_emb | research | ACTIVE | 9 | 0.03 | 19% | 1.00 | WARNING |
| vals_tax_agent | research | ACTIVE | 9 | 0.01 | 47% | 0.96 | WARNING |
| vals_mystery_mechanism | research | ACTIVE | 9 | 0.00 | 67% | 0.98 | HEALTHY |
| vals_medcode | research | ACTIVE | 9 | 0.00 | 72% | 0.97 | HEALTHY |
| surge_gdp_xlsx | research | ACTIVE | 9 | 0.43 | 28% | 1.00 | WARNING |
| surge_dayjob_finance | research | ACTIVE | 9 | 0.32 | 61% | 0.99 | HEALTHY |
| surge_dayjob_law | research | ACTIVE | 8 | 0.13 | 61% | 1.00 | HEALTHY |
| surge_dayjob_healthcare | research | ACTIVE | 9 | 0.51 | 64% | 0.98 | WARNING |
| surge_corecraft | research | ACTIVE | 9 | N/A | N/A | 0.99 | WARNING |
| surge_riemann | research | ACTIVE | 9 | 0.49 | 44% | 0.99 | WARNING |
| epoch_frontiermath_t13 | research | ACTIVE | 9 | 0.00 | 72% | 0.94 | HEALTHY |
| arc_agi_3 | research | ACTIVE | 6 | 0.00 | 60% | 0.99 | HEALTHY |
| lmarena_agent_work | research | ACTIVE | 9 | 0.00 | 89% | 0.95 | HEALTHY |
| vals_a2j | research | ACTIVE | 9 | 0.00 | 58% | 0.99 | HEALTHY |
| surge_dayjob_tax | research | ACTIVE | 9 | 0.52 | 31% | 0.99 | WARNING |
| surge_handbook | research | ACTIVE | 9 | 0.76 | 33% | 1.00 | WARNING |
| surge_chartography | research | ACTIVE | 9 | 0.40 | 42% | 0.99 | WARNING |
| surge_complex_constraints | research | ACTIVE | 8 | 0.54 | 29% | 1.00 | WARNING |
| cwe_bench_v2 | cyber | ACTIVE | 9 | 0.55 | 53% | N/A | WARNING |
| cyberarena_mc_v1 | cyber | ACTIVE | 8 | 0.00 | 64% | N/A | HEALTHY |
| aikido_arena | cyber | ACTIVE | 4 | N/A | N/A | 0.95 | INSUFFICIENT |
