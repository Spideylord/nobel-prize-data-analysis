# Notebook review notes

The notebook's overall structure and range of questions are suitable for a portfolio EDA project. The saved outputs cover the main sections, but these issues should be corrected before calling the analysis final:

1. **Birth-city chart is currently displaying the wrong figure.** In the birth-city section, the code creates `top20_bc_bar` but then calls `org_bar.show()`. It should display `top20_bc_bar`.
2. **Age is an estimate, not exact age.** `year - birth_date.dt.year` ignores the month/day of the prize and birth dates. Label all age results as year-difference estimates, or calculate exact age using a prize date if available.
3. **The “Youngest and oldest” section only returns the oldest record.** Add a separate ascending sort to show the youngest record as well.
4. **The prize-share chart title is incorrect.** It currently repeats the annual prize-count title even though it also plots the rolling mean of `share_pct`. Give the chart an accurate title and label both y-axes clearly.
5. **The duplicate-check output does not call `.head()`.** `df_duplicated.head` displays a method object; use `df_duplicated.head()` if the intention is to display the rows.
6. **Two date/share previews also omit parentheses.** `df_data.birth_date.head` and `df_data.prize_share.head` should be called with `()` if those previews are intended.
7. **The age-trend `lmplot` cells create an unused empty Matplotlib figure first.** `plt.figure()` is unnecessary before `sns.lmplot()` and can be removed.
8. **The gender chart excludes missing values.** This is normal for `value_counts()`, but its title/caption should explicitly say it represents records with known sex (934 of 962), not all records.
9. **Repeated-name analysis combines people and organizations.** The dataset contains repeated organization names as well as individuals. Separate `laureate_type == "Individual"` from `"Organization"` before interpreting repeat winners.
10. **The 962 rows are laureate-level records.** Shared prizes create multiple rows for one prize/category/year, so avoid describing the row count as 962 separate prize ceremonies.

The README key findings are descriptive summaries of the supplied dataset. The original notebook code has not been rewritten in this review file.
