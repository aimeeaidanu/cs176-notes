# CS 176 - Practice Questions

Try to explain the result before opening each answer. These are study prompts based on the supplied material, not claims about which questions will appear on an exam.

## 1. Index labels versus positions

A DataFrame has row labels `[10, 20, 30]`. Which rows do `df.loc[10:20]` and `df.iloc[0:2]` select?

> [!answer]- Show answer
> Both select the first two rows in this example. `.loc` uses labels and includes label 20; `.iloc` uses positions and excludes position 2. They do not become interchangeable because they happen to return the same rows. See [[Indexing and Alignment]].

## 2. Filtering

How do you select rows where age is at least 18 and score is at least 90?

> [!answer]- Show answer
> `df.loc[(df["Age"] >= 18) & (df["Score"] >= 90)]`. Parenthesize comparisons and use `&` rather than Python's `and`. See [[Selecting and Filtering Data]].

## 3. Duplicates

For IDs `[1, 2, 1]`, what does `duplicated(keep=False)` return? What does `drop_duplicates(keep=False)` keep when comparing only ID?

> [!answer]- Show answer
> The mask is `[True, False, True]`; only ID 2 survives the drop. All occurrences of a repeated ID are removed. See [[Duplicate Data]].

## 4. Missing data

Why can filling missing temperatures with 0 change your answer? Why can averaging missing exam scores be misleading even without filling?

> [!answer]- Show answer
> Zero is a real temperature and can pull the mean or apparent trend toward it. Numeric means commonly skip missing data, so one student could be averaged over fewer exams than another. Choose a policy based on what the missing measurement means. See [[Missing Data]] and [[Summary Statistics]].

## 5. Time interpolation

Values are 10 on March 1, missing on March 2, and 40 on March 4. What do position-based and time-based linear interpolation produce for March 2?

> [!answer]- Show answer
> Position-based gives 25, because the missing row is halfway between the known rows. Time-based gives 20, because March 2 is one third of the elapsed time from March 1 to March 4. See [[Filling and Interpolation]].

## 6. Binning

With edges `[-1, 59, 69, 89, 110]` and default `pd.cut()` settings, where do 59, 69, 89.2, and 111 go?

> [!answer]- Show answer
> 59 goes in `(-1, 59]`, 69 in `(59, 69]`, 89.2 in `(89, 110]`, and 111 becomes missing. Right endpoints are included by default. See [[Binning]].

## 7. Combining tables

Why might `pd.concat([roster, exams], axis=1)` give a student the wrong score? What would you use when both tables contain SID columns?

> [!answer]- Show answer
> Concat aligns row index labels, which may not identify the same people in the two tables. Use `pd.merge(roster, exams, on="SID", ...)` with the appropriate join type. See [[Concatenation]] and [[Merging and Joins]].

## 8. Merge expansion

A key occurs twice on the left and three times on the right. How many matched rows does it produce?

> [!answer]- Show answer
> Six. Each left match pairs with each right match for that key. See [[Merging and Joins#Relationships and row counts]].

## 9. GroupBy results

What is the type of `iris.groupby("category")["petal-length"].mean()`? What should you retain if you want a box plot by species?

> [!answer]- Show answer
> The mean result is a Series indexed by category. A box plot needs the raw numeric observations within each species, so iterate over the grouped DataFrame or otherwise retain each group's values. See [[Grouping and Aggregation]] and [[Box Plots and Outliers]].

## 10. Histogram density

With `density=True`, what must sum to 1: bar heights or bar areas?

> [!answer]- Show answer
> Areas. Sum `height * bin_width` over the bins. See [[Histograms and Density Plots]].

## 11. Quartiles and whiskers

For `5, 8, 10, 12, 14, 16, 18, 20, 38`, use the lecture's median-of-halves convention. What are Q1, Q3, the fences, the whiskers, and the outlier?

> [!answer]- Show answer
> Q1 = 9, Q3 = 19, IQR = 10, fences = −6 and 34, whiskers = 5 and 20, and potential outlier = 38. Software may use interpolated percentiles and report different quartiles. See [[Box Plots and Outliers#Worked lecture example]].

## 12. MultiIndex selection

If the row index levels are State and Year, how do you select all states for 2010?

> [!answer]- Show answer
> `df.loc[(slice(None), 2010), :]`. `slice(None)` means all values of the State level. See [[MultiIndex]].

## 13. Pivot versus pivot_table

What happens when two input rows share the same intended pivot row and column identity?

> [!answer]- Show answer
> `pivot()` raises an error. `pivot_table()` can combine them using an aggregation, which defaults to the mean. You must decide whether aggregation is appropriate. See [[Pivoting and Reshaping]].

Back to [[CS 176 - Start Here]]. Try the complete workflow in [[Worked Example - Student Scores]].
