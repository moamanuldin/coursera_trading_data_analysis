# Reviewing the price and revenue workflow

[Assignment notebook](../Final%20Assignment.ipynb) · Revision `d4169248` · Static review

## Questions 1 and 3 — price histories

The solutions request the maximum available history for TSLA and GME, then reset each index. The available range depends on the external provider. Check that dates are present, unique and ordered before comparing periods. An empty response should be distinguished from a period with no trading days.

## Questions 2 and 4 — revenue tables

Both parsers take the first HTML table body and read two cells per row. A changed page can silently substitute annual figures for quarterly figures. Confirm the table heading and inspect date intervals before labeling the series.

The loops use `DataFrame.append`, removed in pandas 2.0. A future revision could collect rows before building each table. Explicitly enable regular-expression replacement when stripping currency symbols and commas. Tesla's cleanup removes empty and missing entries. GameStop's follows a different path. Check both for invalid numeric values before charting.

## Questions 5 and 6 — supplied chart helper

The solution passes matching company data to the course helper. The helper uses different cutoffs for prices and revenue and includes an extra hyphen in `2021--06-14`. Verify both boundaries before assuming the plot spans the full requested history.

## Proposed checks

- Swap two synthetic HTML tables and confirm the quarterly series is still selected.
- Try a blank amount, a currency value with a thousands separator and a row missing one cell.
- Simulate an HTTP error and an empty price history.
- Compare dates immediately around each chart cutoff.

No code changes or execution were performed.
