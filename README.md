# WHO + World Bank Country Data Linkage

Linking health and economic indicators across two international datasets that use **different country naming standards** without a shared key.

---

## The Problem

The WHO and World Bank both publish country-level data, but use incompatible naming conventions. A direct merge on country name recovers only **11 of 30 countries (37%)** — silently dropping 63% of records.

| WHO Name | World Bank Name |
|---|---|
| United States of America | United States |
| Lao People's Democratic Republic | Lao PDR |
| Congo, Democratic Republic of the | Congo, Dem. Rep. |
| Czechia | Czech Republic |
| Cote d'Ivoire | Cote d'Ivoire (no accent) |

This project uses fuzzy string matching and manual verification to recover **all 30 countries (100%)**.

---

## Datasets

| Dataset | Source | Rows | Key Fields |
|---|---|---|---|
| who_health_data.csv | WHO | 30 | Life expectancy, health expenditure % GDP |
| worldbank_economic_data.csv | World Bank | 30 | GDP per capita, poverty rate |
| who_wb_merged.csv | Output | 30 | All of the above, linked |

---

## Approach

**Step 1 — Naive merge (baseline)**
```python
merged = pd.merge(who_df, wb_df, left_on='country_who', right_on='country_wb')
# Result: 11/30 countries matched
```

**Step 2 — Identify unmatched records**
```python
unmatched_who = who_df[~who_df['country_who'].isin(merged['country_who'])]
# Result: 19 countries with no exact match
```

**Step 3 — Fuzzy matching with thefuzz**
```python
from thefuzz import process

for who_name in unmatched_who['country_who']:
    best_match = process.extractOne(who_name, wb_df['country_wb'])
    # Returns: (matched_name, score, index)
```

**Step 4 — Score threshold + manual verification**

A threshold of 85 flags low-confidence matches for human review. Two matches were corrected manually:
- Lao People's Democratic Republic wrongly matched to Kyrgyz Republic (both contain "Republic") — corrected to Lao PDR
- Iran (Islamic Republic of) — same issue — corrected to Iran, Islamic Rep.

**Step 5 — Final merge**
```python
complete = pd.concat([exact_merged, fuzzy_merged], ignore_index=True)
# Result: 30/30 countries, 0% data loss
```

---

## Key Findings

**Life Expectancy (2022)**

| Rank | Country | Life Expectancy | GDP per Capita |
|---|---|---|---|
| 1 | Republic of Korea | 83.6 | $32,423 |
| 2 | United Kingdom | 81.3 | $45,295 |
| 3 | Czechia | 79.1 | $26,821 |
| 28 | Cameroon | 60.3 | $1,539 |
| 29 | Cote d'Ivoire | 59.3 | $2,282 |
| 30 | Nigeria | 53.6 | $2,184 |

**GDP vs Life Expectancy Correlation: 0.54**

Moderate positive relationship — wealthier countries tend to have longer life expectancies, but GDP alone does not explain the full picture. Korea achieves the highest life expectancy (83.6) at $32k GDP per capita, while the US spends $76k for 76.1 years, suggesting diminishing returns at high income levels.

**Health Expenditure by Life Expectancy Group**

| Group | Avg Health Expenditure (% GDP) |
|---|---|
| Low life expectancy (<65 yrs) | 5.13% |
| Mid life expectancy (65-75 yrs) | 5.19% |
| High life expectancy (>75 yrs) | 9.17% |

Countries with high life expectancy spend nearly double the GDP share on healthcare.

---

## Record Linkage Summary

| Stage | Countries Recovered |
|---|---|
| Exact merge | 11 / 30 (37%) |
| Fuzzy matches (score >= 85) | +17 |
| Manual corrections | +2 |
| **Final dataset** | **30 / 30 (100%)** |

---

## Skills Demonstrated

- Multi-source data import (CSV)
- Fuzzy string matching (thefuzz: WRatio, partial_ratio, process.extractOne)
- Match scoring and threshold selection
- Manual verification workflow for low-confidence matches
- DataFrame merging and concatenation (pandas)
- Exploratory analysis and groupby aggregations

---

## Setup

```bash
pip install pandas thefuzz python-Levenshtein
jupyter notebook notebook.ipynb
```

---

## Project Structure

```
chapter-4-record-linkage/
├── README.md
├── notebook.ipynb
└── data/
    ├── who_health_data.csv
    ├── worldbank_economic_data.csv
    └── who_wb_merged.csv
```

---

*Practice project — DataCamp: Cleaning Data in Python, Chapter 4: Record Linkage*
