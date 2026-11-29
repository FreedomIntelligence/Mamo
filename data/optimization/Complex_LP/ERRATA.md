# Mamo ComplexLP Errata (`v1.0.1`)

This document records independently verified corrections for `Complex_LP` (`mamo_complex_lp.jsonl`, 211 problems) following [Issue #3](https://github.com/FreedomIntelligence/Mamo/issues/3) and a full audit of all 211 instances.

- **Original release (`v1.0`)**: `mamo_complex_lp.jsonl` (preserved unchanged for historical reproducibility; tagged `v1.0`).
- **Errata release (`v1.0.1`)**: `mamo_complex_lp_v1.0.1.jsonl` (preserves all 211 original `id`s `1–211`, applies 38 independently verified fixes below).
- **Scope**: `Complex_LP` only. `Easy_LP` and `ODE` are not modified in this release.

---

## 1. Summary of Applied Corrections (38 Problems)

### 1.1 Traveling Salesman Problem (TSP) Subtour Corrections (33 + 1 Problems)

In `v1.0`, the reference answers for the TSP subset (`id` 60–99) matched the optimal value of the assignment relaxation (allowing disconnected subtours) rather than a single Hamiltonian tour. Among the 40 TSP problems:

- **33 complete instances** had strictly suboptimal reference answers and are corrected below (question statements unchanged).
- **1 instance (`id` 92)** had both the same subtour error and a wording typo repeating `E -> A` instead of `A -> E` (`- To reach City A from City E, the cost is 16 units.` -> `- From City A to City E, the cost is 16 units.`); both the typo and the answer (`148.0 -> 249.0`) are corrected.
- **5 instances (`id` 64, 68, 74, 84, 87)** already had matching single-tour optima and remain unchanged.
- **1 instance (`id` 70)** omits all travel costs incident to City 6 and is documented under Known Remaining Issues below rather than fabricated.

All 34 corrected TSP optima were independently verified by both exhaustive tour enumeration and Held–Karp dynamic programming.

| Original `id` | `v1.0` Answer | `v1.0.1` Answer | Note |
|---:|---:|---:|---|
| 60 | 213.0 | 245.0 | Single-tour TSP optimum |
| 61 | 60.0 | 121.0 | Single-tour TSP optimum |
| 62 | 142.0 | 165.0 | Single-tour TSP optimum |
| 63 | 50.0 | 127.0 | Single-tour TSP optimum (Issue #3 example) |
| 65 | 194.0 | 213.0 | Single-tour TSP optimum |
| 66 | 206.0 | 232.0 | Single-tour TSP optimum |
| 67 | 228.0 | 233.0 | Single-tour TSP optimum |
| 69 | 158.0 | 175.0 | Single-tour TSP optimum |
| 71 | 138.0 | 153.0 | Single-tour TSP optimum |
| 72 | 138.0 | 160.0 | Single-tour TSP optimum |
| 73 | 140.0 | 159.0 | Single-tour TSP optimum |
| 75 | 240.0 | 261.0 | Single-tour TSP optimum |
| 76 | 206.0 | 211.0 | Single-tour TSP optimum |
| 77 | 165.0 | 237.0 | Single-tour TSP optimum |
| 78 | 248.0 | 260.0 | Single-tour TSP optimum |
| 79 | 242.0 | 269.0 | Single-tour TSP optimum |
| 80 | 241.0 | 251.0 | Single-tour TSP optimum |
| 81 | 140.0 | 182.0 | Single-tour TSP optimum |
| 82 | 199.0 | 212.0 | Single-tour TSP optimum |
| 83 | 138.0 | 145.0 | Single-tour TSP optimum (Issue #3 example) |
| 85 | 210.0 | 216.0 | Single-tour TSP optimum |
| 86 | 252.0 | 284.0 | Single-tour TSP optimum |
| 88 | 204.0 | 229.0 | Single-tour TSP optimum |
| 89 | 134.0 | 175.0 | Single-tour TSP optimum |
| 90 | 275.0 | 299.0 | Single-tour TSP optimum |
| 91 | 124.0 | 154.0 | Single-tour TSP optimum |
| 92 | 148.0 | 249.0 | Fixed repeated `E -> A` typo to `A -> E` (symmetric cost 16) + single-tour optimum |
| 93 | 192.0 | 198.0 | Single-tour TSP optimum |
| 94 | 160.0 | 176.0 | Single-tour TSP optimum |
| 95 | 242.0 | 270.0 | Single-tour TSP optimum |
| 96 | 146.0 | 165.0 | Single-tour TSP optimum |
| 97 | 162.0 | 191.0 | Single-tour TSP optimum |
| 98 | 56.0 | 136.0 | Single-tour TSP optimum |
| 99 | 150.0 | 169.0 | Single-tour TSP optimum |

### 1.2 Other Verified Reference-Answer Corrections (4 Problems)

| Original `id` | `v1.0` Answer | `v1.0.1` Answer | Reason |
|---:|---:|---:|---|
| 178 | 242000 | 21600 | Continuous LP optimum with $400 machine repair (`22000 - 400 = 21600`); gross revenue itself is bounded above by $44,000 |
| 186 | 8 | 10 | Shortest path `S -> 3 -> 5 -> T` has total weight `4 + 1 + 5 = 10` |
| 197 | 4.596 | 66.37 | Question asks for maximal circular area (4 significant digits); `4.596` was the inscribed radius (`pi * r^2 ≈ 66.3661`) |
| 201 | 103960 | 106380 | Production + overtime + holding optimum (`106200` minimum production cost + `180` holding cost) |

---

## 2. Known Remaining Issues (Preserved in `v1.0.1` for Compatibility)

To keep `v1.0.1` minimal, backward-compatible with 211-row indexing, and free of unverified data fabrication, the following known issues are documented here rather than silently rewritten or removed. A future `v1.1` clean release may address them separately.

1. **Incomplete problem statements (14 problems)**:
   - `id`: `70, 117, 134, 146, 147, 149, 150, 151, 155, 160, 164, 170, 171, 173`.
   - These statements omit required numerical entries (e.g., via `"and so on"` or ranges). Note that 6 of the incomplete facility-location items (`146, 151, 155, 170, 171, 173`) share the same underlying numerical instances as complete items already in the file (`159, 165, 144, 144, 168/176, 148`). Users seeking a strictly solvable evaluation subset should exclude these 14 `id`s.
2. **Implicit integer-domain convention (Diet `id` 1–40 & Post Office `id` 206)**:
   - Reference answers for Diet problems `1–40` (except `31, 37` where LP and IP coincide, and `23` which has a repeated `"protein"` typo) correspond to **non-negative integer** food quantities, although the statements do not explicitly specify integrality. Similarly, `id` 206 asks to `"Formulate an LP"` while the reference `23` is the integer optimum (continuous LP optimum is `22.3333`).
3. **Rounding vs. raw solver output in evaluation scripts (`id` 181, 182, 188, 189)**:
   - These four continuous LP problems request answers rounded to the nearest integer (`17, 12, 15, 19`), whereas their exact LP optima are fractional (`16.6667, 12.3333, 15.2351, 19.2176`). The default `.lp` evaluator compares raw solver objective values without rounding, which can reject exact LP formulations on these four items.
4. **Statement wording, unit, and specification ambiguities**:
   - Relocation `"exact"` wording with total supply > total demand: `48, 49, 55, 56` (reference answers correspond to final inventory `>=` demand with transshipment).
   - Max-flow reversed sink/node direction wording: `110, 113, 120, 122, 127, 128, 131, 132` (with `132` also listing passenger capacities in thousands without stating `"in thousands"` in the question, giving `68000` vs. published `68.0`).
   - Other isolated specification issues: `23` (duplicate protein target), `125` (and similar thousand-unit shorthands in max-flow), `184, 185` (missing location 1–2 arc sentence; symmetric cost `20` reproduces both `2370` and `2400`), `187` (conflicting `S–2`/`S–3` weights), `198, 199` (duplicate wording; `"revenue"` vs. net profit; `199` reference `0.6` does not match either), `200` (stated inner `K5` gives minimum vertex cover `7`, conflicting with red-cover prose and reference `5`).

---

## 3. Acknowledgements & References

We thank the reporter of [Issue #3](https://github.com/FreedomIntelligence/Mamo/issues/3) for identifying the systematic TSP subtour issue.

We sincerely thank and cite the **SIRL** team ([Cardinal-Operations/SIRL](https://github.com/Cardinal-Operations/SIRL)) for sharing verified community reference-answer corrections that align with our independent recalculations of the 38 corrected instances above (with `id` 197 formatted to four significant digits `66.37` as specified by the problem, and `id` 92's `A -> E` wording typo also fixed):

> Yitian Chen, Jingfan Xia, Siyu Shao, Dongdong Ge, Yinyu Ye. *"Solver-Informed RL: Grounding Large Language Models for Authentic Optimization Modeling"*, arXiv:2505.11792 (NeurIPS).

We also appreciate related community benchmarking and quality-auditing efforts from **OptiMind**, **Step-Opt**, **LLM4OR**, and **Consensus-OR**.
