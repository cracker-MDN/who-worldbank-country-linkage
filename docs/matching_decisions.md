# Matching Decisions
Full record of all 19 fuzzy match decisions.

---

## How to Read This Log

- **Score** - WRatio similarity score (0-100)
- **Status** - Auto-accepted (score >= 85) / Flagged (score < 85) / Corrected
- **Match type** - what kind of naming difference caused the mismatch

---

## Fuzzy Match Results (19 records)

| # | WHO Name | World Bank Match | Score | Status | Match Type |
|---|---|---|---|---|---|
| 1 | Bolivia (Plurinational State of) | Bolivia | 90 | Auto-accepted | Parenthetical suffix in WHO |
| 2 | Congo, Democratic Republic of the | Congo, Dem. Rep. | 86 | Auto-accepted | WHO spells out, WB abbreviates |
| 3 | Cote d'Ivoire | Cote d'Ivoire | 96 | Auto-accepted | Accent difference only |
| 4 | Egypt | Egypt, Arab Rep. | 90 | Auto-accepted | WB appends regional descriptor |
| 5 | Gambia | Gambia, The | 90 | Auto-accepted | WB uses comma-inverted article |
| 6 | Iran (Islamic Republic of) | Iran, Islamic Rep. | 86 | CORRECTED | See note below |
| 7 | Kyrgyzstan | Kyrgyz Republic | 68 | Flagged + accepted | Different root word, short name penalized |
| 8 | Lao People's Democratic Republic | Lao PDR | 86 | CORRECTED | See note below |
| 9 | Republic of Korea | Korea, Rep. | 86 | Auto-accepted | WHO puts Republic first, WB abbreviates |
| 10 | Republic of Moldova | Moldova | 90 | Auto-accepted | WB drops Republic prefix |
| 11 | Slovakia | Slovak Republic | 77 | Flagged + accepted | Adjective vs noun form |
| 12 | Tanzania, United Republic of | Tanzania | 90 | Auto-accepted | WB uses short name |
| 13 | United Kingdom of Great Britain and Northern Ireland | United Kingdom | 90 | Auto-accepted | WHO uses full constitutional name |
| 14 | United States of America | United States | 90 | Auto-accepted | WHO uses full name |
| 15 | Venezuela (Bolivarian Republic of) | Venezuela, RB | 86 | Auto-accepted | WB uses RB abbreviation |
| 16 | Viet Nam | Vietnam | 93 | Auto-accepted | Spelling difference only |
| 17 | Yemen | Yemen, Rep. | 90 | Auto-accepted | WB appends Rep. suffix |
| 18 | Czechia | Czech Republic | 75 | Flagged + accepted | Different official names (Czechia is newer) |
| 19 | Bahamas | Bahamas, The | 90 | Auto-accepted | WB uses comma-inverted article |

---

## Correction Notes

### Match 6 — Iran (Islamic Republic of)
**Auto result:** Kyrgyz Republic (score 86)
**Problem:** Both names contain the substring Republic of, which dominated the WRatio score.
**Correct match:** Iran, Islamic Rep.

### Match 8 — Lao People's Democratic Republic
**Auto result:** Kyrgyz Republic (score 86)
**Problem:** Same issue — Republic substring inflated similarity to wrong country.
**Correct match:** Lao PDR

---

## Score Summary

| Statistic | Value |
|---|---|
| Highest score | 96 (Cote d'Ivoire — accent only) |
| Lowest score | 68 (Kyrgyzstan) |
| Median score | 90 |
| Scores >= 90 | 9 matches |
| Scores 85-89 | 7 matches |
| Scores below 85 | 3 matches |
| Wrong matches at score >= 85 | 2 (Iran, Lao) |
| Accuracy before manual review | 89.5% (17/19 correct) |
| Accuracy after manual review | 100% (19/19 correct) |
