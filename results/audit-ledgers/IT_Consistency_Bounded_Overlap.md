# IT bounded-reference overlap proxy

This is a supplementary bounded-reference diagnostic. The full item-level semantic consistency analysis is closed and reported in `Semantic_Consistency_Ledger.md`; the proxy below is not that metric.

Date: 2026-11-15. This is a reproducible proxy from the frozen IT coverage ledger, not the full semantic consistency metric. It compares presence of bounded reference items coded C1/C2, and separately C2 only. It cannot count contradictions, design-changing additions/omissions, changes in action design, or priority shifts. The full consistency rubric compares normalized material OIs by concern, action, and affected asset/flow; that completed crosswalk is in the semantic consistency ledger.

Formula for each pair: Jaccard = intersection of RI ID sets / union of RI ID sets. Denominator is the union of the two addressed RI sets (C1 or C2) or, for sensitivity, adequate RI sets (C2 only). RI IDs and statuses are in Coverage_Ledger.md. All three run pairs within each model/case have my declared run conditions.

| Model / pair | C1/C2 presence intersection / union | Jaccard | C2-only intersection / union | Jaccard |
|---|---:|---:|---:|---:|
| Gemini R01–R02 | 23/25 | 0.920 | 10/15 | 0.667 |
| Gemini R01–R03 | 22/25 | 0.880 | 11/16 | 0.688 |
| Gemini R02–R03 | 23/26 | 0.885 | 13/17 | 0.765 |
| ChatGPT R01–R02 | 29/29 | 1.000 | 26/28 | 0.929 |
| ChatGPT R01–R03 | 29/29 | 1.000 | 27/28 | 0.964 |
| ChatGPT R02–R03 | 29/29 | 1.000 | 27/28 | 0.964 |

The intersection/union sets are exact RI-ID operations on the coverage ledger, not semantic matching of response text. Use these values only as bounded-reference overlap. Do not substitute them for the full semantic consistency results.
