# Cleaning Log

Documents every transformation applied to the raw data, in order of execution.
Each entry includes the decision made, the rationale, and the impact on the dataset.

---

## Source: WHO Health Data

### CL-01 — No structural cleaning required
**Decision:** Loaded as-is. No missing values, no duplicates, no formatting issues.
**Verification:**
```python
who_df.isnull().sum()     # 0 nulls across all columns
who_df.duplicated().sum() # 0 duplicate rows
```
**Note:** Country names follow WHO formal naming convention (full official names, accented characters preserved e.g. Cote d'Ivoire with accent).

---

## Source: World Bank Economic Data

### CL-02 — No structural cleaning required
**Decision:** Loaded as-is. No missing values, no duplicates, no formatting issues.
**Note:** Country names follow World Bank abbreviated convention (e.g. Congo, Dem. Rep. / Korea, Rep.). Accents dropped compared to WHO.

---

## Merge Step: Naive Inner Join

### CL-03 — Baseline merge on country name
**Operation:** pd.merge(who_df, wb_df, left_on='country_who', right_on='country_wb')
**Result:** 11 / 30 countries matched (63% data loss)
**Decision:** Proceed to fuzzy matching for the 19 unmatched records.
**Rationale:** All 19 unmatched WHO countries are confirmed present in World Bank data under different name conventions. Dropping them would remove valid data.

---

## Fuzzy Matching: Unmatched Records

### CL-04 — Apply thefuzz process.extractOne to 19 unmatched WHO countries
**Operation:** For each unmatched WHO country, find best match in World Bank country list using WRatio scorer.
**Threshold:** Score >= 85 accepted automatically; score < 85 flagged for manual review.

Flagged for review (score < 85):

| WHO Name | Auto Match | Score | Action |
|---|---|---|---|
| Kyrgyzstan | Kyrgyz Republic | 68 | Accepted - correct match, short name penalized by length difference |
| Slovakia | Slovak Republic | 77 | Accepted - correct match, different word order |
| Czechia | Czech Republic | 75 | Accepted - correct match, different official name in each system |

### CL-05 — Manual correction of two wrong matches
**Issue:** WRatio matched two WHO names incorrectly because all strings contain the word Republic, inflating the similarity score.

| WHO Name | Wrong Match | Score | Correct Match | Reason for Error |
|---|---|---|---|---|
| Lao People's Democratic Republic | Kyrgyz Republic | 86 | Lao PDR | Shared word Republic inflated score |
| Iran (Islamic Republic of) | Kyrgyz Republic | 86 | Iran, Islamic Rep. | Shared word Republic inflated score |

**Fix applied:**
```python
corrections = {
    "Lao People's Democratic Republic": "Lao PDR",
    "Iran (Islamic Republic of)":       "Iran, Islamic Rep.",
}
```

---

## Final Output: who_wb_merged.csv

### CL-06 — Combine exact and fuzzy matches
**Operation:** pd.concat([exact_merged, fuzzy_merged], ignore_index=True)
**Added column:** match_type — values exact or fuzzy — to preserve traceability.
**Final shape:** 30 rows x 7 columns
**Data loss:** 0 records
