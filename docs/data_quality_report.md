# Data Quality Report

Before-and-after quality assessment for the WHO + World Bank linkage project.

---

## Source Data Quality

### WHO Health Data

| Metric | Value |
|---|---|
| Total rows | 30 |
| Missing values | 0 (0%) |
| Duplicate rows | 0 (0%) |
| Naming convention | WHO formal (full official names) |
| Special characters | Yes — accented characters present (e.g. Cote d'Ivoire with accent, Viet Nam) |
| Completeness score | 100% |

### World Bank Economic Data

| Metric | Value |
|---|---|
| Total rows | 30 |
| Missing values | 0 (0%) |
| Duplicate rows | 0 (0%) |
| Naming convention | World Bank abbreviated (commas, Rep., Dem., RB suffixes) |
| Special characters | Minimal — accents stripped vs WHO |
| Completeness score | 100% |

---

## Linkage Quality

### Naive Merge (Baseline)

| Metric | Value |
|---|---|
| Countries in WHO dataset | 30 |
| Countries in World Bank dataset | 30 |
| Exact name matches | 11 |
| Records lost | 19 |
| Data recovery rate | 37% |
| Data loss rate | 63% |

**Exact matches (11):**
Afghanistan, Cabo Verde, Cameroon, China, Colombia, Kazakhstan, Kenya,
Mexico, Nigeria, Syrian Arab Republic, North Macedonia

**Unmatched WHO countries (19):**
Bolivia (Plurinational State of), Congo Democratic Republic of the,
Cote d'Ivoire, Egypt, Gambia, Iran (Islamic Republic of), Kyrgyzstan,
Lao People's Democratic Republic, Republic of Korea, Republic of Moldova,
Slovakia, Tanzania United Republic of, United Kingdom of Great Britain
and Northern Ireland, United States of America, Venezuela (Bolivarian
Republic of), Viet Nam, Yemen, Czechia, Bahamas

---

### After Fuzzy Matching

| Metric | Value |
|---|---|
| Fuzzy matches attempted | 19 |
| Auto-accepted (score >= 85) | 16 |
| Flagged for review (score < 85) | 3 |
| Manually corrected (wrong match) | 2 |
| Total successfully linked | 19 |
| Final data recovery rate | 100% |

**Score distribution of fuzzy matches:**

| Score Range | Count | Notes |
|---|---|---|
| 90 - 100 | 9 | High confidence — mostly substring matches |
| 85 - 89 | 7 | Acceptable — includes 2 wrong matches caught by review |
| 75 - 84 | 3 | Low confidence — flagged, all verified correct |
| Below 75 | 0 | None |

**Lowest scoring correct match:** Kyrgyzstan / Kyrgyz Republic (68) — short name heavily penalized by length difference

---

## Final Dataset Quality

| Metric | Value |
|---|---|
| Total rows | 30 |
| Total columns | 7 |
| Missing values | 0 (0%) |
| Duplicate rows | 0 (0%) |
| Exact match rows | 11 (37%) |
| Fuzzy match rows | 19 (63%) |
| Manual corrections applied | 2 |
| Completeness score | 100% |

### Column Summary

| Column | Source | Type | Nulls | Notes |
|---|---|---|---|---|
| country_who | WHO | string | 0 | WHO official name — retained as primary key |
| life_expectancy_2022 | WHO | float | 0 | Years, 1 decimal place |
| health_expenditure_pct_gdp | WHO | float | 0 | % of GDP |
| country_wb | World Bank | string | 0 | World Bank name — retained for traceability |
| gdp_per_capita_usd_2022 | World Bank | int | 0 | USD |
| poverty_rate_pct | World Bank | float | 0 | % of population |
| match_type | Derived | string | 0 | exact or fuzzy — linkage traceability |

---

## Key Data Quality Observations

1. **No cleaning was required on either source** — both datasets were complete and well-structured. The sole data quality challenge was the naming inconsistency between sources, which is a schema-level issue rather than a data-level issue.

2. **Fuzzy matching introduced 2 errors** that required manual correction. This demonstrates a known limitation: generic words shared across country names (Republic, Democratic) can produce misleading similarity scores regardless of threshold.

3. **The match_type column** ensures the merged dataset is fully auditable — any downstream analyst can identify which links were exact and which were fuzzy-derived.
