# Activity Monitor Step Analysis

How active is a person during the day, and does their pattern change at weekends? This project analyses two months of step counts from a personal activity monitor, recorded in 5-minute intervals (October–November 2012).

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120)

## Questions
1. What is the total number of steps taken per day (distribution, mean and median)?
2. What does the average daily activity pattern look like, and which 5-minute interval has the most steps?
3. How should missing values be handled, and does imputing them change the results?
4. Do activity patterns differ between weekdays and weekends?

## Results
- Mean total steps per day: **10,766**. The median is almost identical.
- Missing intervals were imputed, and the effect on the daily totals was checked.
- Weekday and weekend activity profiles are compared in a panel time-series plot.

## Files
| File | Description |
|---|---|
| `PA1_template.Rmd` | Full reproducible analysis (R Markdown) |
| `PA1_template.md` / `.html` | Rendered report with figures |
| `activity.zip` | Raw data (17,568 observations) |

**Tools:** R · R Markdown · time-series plots
