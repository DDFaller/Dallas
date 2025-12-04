# MINI README

This notebook merges wine-competition CSV files and detects repeated wines.

## Expected structure
- merge_competition_datasets.ipynb
- Data/
  ├─ (put the input competition CSV files here)
  └─ (the notebook will also save its outputs here)

## Instructions
1) Ensure the "Data" folder is in the same directory as the notebook "merge_competition_datasets.ipynb".
2) Copy your input CSV files into "Data/" (e.g., wine_results_YYYY_*.csv).
3) Run the notebook. The main outputs are saved to "Data/":
   - merged_competition_results.csv — all input CSVs merged
   - repeated_wines.csv — repeated wines, selected columns
   - matches_list.csv — list of matches/duplicates (if enabled)

Filename rule: input file names must include the year as the four characters immediately after the second underscore so the script can correctly derive competition_year.

---

## Optional: strict cleaning (suggestion)

The notebook also includes an optional section with a stricter cleanup pass — my suggested approach.
Rationale: if a row is missing any key field (especially IWC Points), it isn’t useful for scoring, deduplication, or analysis.

This pass:
- drops Trophies (not needed for analysis),
- coerces IWC Points to numeric and removes rows where it’s missing/invalid,
- requires Name, Year, Produced by, Country, and Alcohol level,
- normalizes text (trim whitespace; empty → NaN),
- and finally removes any row with at least one missing value.

Enable this section if you prefer a fully complete dataset at the cost of fewer rows.
