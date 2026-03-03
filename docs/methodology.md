# Methodology

Why fuzzy matching, how the scorers work, and when each is appropriate.

---

## Why Not a Direct Merge?

International organizations publish country-level data independently, each using their own naming conventions. There is no shared unique key used consistently across WHO and World Bank public datasets. A direct merge on country name fails for 4 main reasons:

1. **Parenthetical suffixes** - WHO uses full UN names: Bolivia (Plurinational State of)
2. **Abbreviations** - World Bank shortens: Congo, Dem. Rep. vs Congo, Democratic Republic of the
3. **Word order** - Republic of Korea vs Korea, Rep.
4. **Transliteration differences** - Viet Nam vs Vietnam, Czechia vs Czech Republic

---

## The Three Scorers Compared

### fuzz.ratio()
Compares full strings character by character. Best for similar-length strings with spelling differences.

```python
fuzz.ratio("Viet Nam", "Vietnam")   # 80 - works, similar length
fuzz.ratio("Bolivia", "Bolivia (Plurinational State of)")  # 36 - fails on length gap
```

### fuzz.partial_ratio()
Checks if the shorter string fits inside the longer one. Best for substring cases.

```python
fuzz.partial_ratio("Bolivia", "Bolivia (Plurinational State of)")  # 100 - finds Bolivia inside
fuzz.partial_ratio("Viet Nam", "Vietnam")  # 73 - worse than ratio for spelling diffs
```

### fuzz.WRatio()
Intelligently selects the best strategy based on the strings being compared.
Used throughout this project because mismatch types vary across the 19 records.

```python
fuzz.WRatio("Bolivia", "Bolivia (Plurinational State of)")  # 90
fuzz.WRatio("Viet Nam", "Vietnam")  # 93
```

---

## Threshold Decision

A score threshold of 85 was used as the cutoff for automatic acceptance vs. flagging for review.

| Threshold | Effect on this dataset |
|---|---|
| 90 | Flags 7 matches, incorrectly rejects valid ones (Congo 86, Korea 86, Venezuela 86) |
| 85 | Flags 3 low-confidence matches - all verified correct |
| 75 | Flags only 1 match - misses 2 wrong matches sitting at score 86 |

Key insight: no single threshold cleanly separates correct from incorrect matches
when generic vocabulary like Republic inflates scores for unrelated countries.
Threshold filtering narrows the review set; it does not replace human judgment.

---

## Why Two Matches Were Wrong at Score 86

WRatio matched both Iran (Islamic Republic of) and Lao People's Democratic Republic
to Kyrgyz Republic at score 86, because all three strings share the long substring
Republic, which carries disproportionate weight in the similarity calculation.

This is a known limitation of single-field fuzzy matching on country names specifically.
Political naming conventions reuse vocabulary (Republic, Democratic, People's, United)
across entirely unrelated countries.

In a multi-field dataset, a second column such as region or continent code would
resolve this ambiguity. With only one column available, manual verification of
borderline matches is the correct approach.
