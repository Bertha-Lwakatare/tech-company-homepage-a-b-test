# ENIAC Homepage A/B Test: Chi-Squared Analysis

## Project Overview
ENIAC's homepage features a call-to-action (CTA) button intended to drive users toward viewing product deals. This project tests four homepage variations to determine whether **button copy** ("SHOP NOW" vs. "SEE DEALS") and **button color** (white vs. red) have a statistically significant effect on click-through rate (CTR).

## Test Design
| Version | Button Copy | Color |
|---------|-------------|-------|
| A | SHOP NOW | White |
| B | SHOP NOW | Red |
| C | SEE DEALS | White |
| D | SEE DEALS | Red |

Each version was shown to a separate sample of visitors (~25,000 each). For every version, clicks and non-clicks on the CTA button were recorded, and pairwise chi-squared tests of independence were run across all six version combinations to identify statistically significant differences in CTR.

## Tools
Python · pandas · numpy · scipy · seaborn · matplotlib

## Methodology
- **Significance level:** α = 0.05
- **Test:** Chi-squared test of independence (`scipy.stats.chi2_contingency`)
- **Multiple comparisons correction:** Bonferroni correction applied across all 6 pairwise comparisons (adjusted α ≈ 0.0083)
- **Visualization:** Chi-squared distribution plots and a pairwise significance heatmap (seaborn) to communicate results at a glance

![Pairwise significance heatmap](images/3_ENIAC_pairwise_significance.png)

## Key Findings
- **A vs. C showed no statistically significant difference** — meaning button copy alone ("SHOP NOW" vs. "SEE DEALS") in white did not significantly change CTR.
- **All other pairwise comparisons were statistically significant**, with **D (SEE DEALS, red)** performing worst and **C (SEE DEALS, white)** emerging as a strong contender.
- Since A and C show no significant difference between them, **both are currently viable "winning" designs** — color appears to be a stronger driver of CTR than copy in this test.

## Next Steps
- Test additional metrics beyond click-through rate (e.g., downstream conversion to purchase) to distinguish between A and C more conclusively.
