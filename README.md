# First-year attrition: How ANU compares against Australian universities

An independent analysis of first-year attrition at Australian universities using public Department of Education data, built in Excel. Motivated by the institutional analysis published by ANU Planning, Data and Analytics on the [ANU Data Hub](https://anu365.sharepoint.com/sites/DataHub) (ANU login required).

## Research question

How does ANU's first-year attrition compare with other Australian universities from 2015 to 2024?

*As a secondary, exploratory step, the analysis also examines how attrition relates to one possible associated factor, first-year success rate (2016–2024). Please note that this aims to demonstrate the kind of analysis that may be extended in application, rather than attempting to explain the causes of attrition.*

## Significance

The choice of focusing on first-year attrition for this analysis stemmed from the following factors:

1. **Relevance to ANU:** student recruitment and outcomes are a focus of ANU's Data Hub; attrition determines how much of that recruitment turns into graduates.
2. **Cost:** students who leave in first year often carry HECS debt without a degree, and the university loses revenue it has already invested in teaching them.
3. **Regulation:** universities are required to monitor and benchmark attrition under the Higher Education Standards Framework.
4. **Policy:** the Universities Accord (2024) prioritises raising completion rates.
5. **Actionable:** attrition responds to things universities control, such as orientation, support and first-year teaching.


## Data

- **Source:** Department of Education, [Higher Education Statistics, Section 15 (2025 release)](https://www.education.gov.au/higher-education-statistics/resources/2025-section-15-attrition-success-and-retention).

- **Usage:** (1) Table 15.3, provider attrition data for all commencing bachelor's students, 2015–2024. (2) Table 15.9, success rate (proportion of subjects passed) for all commencing bachelor's students, 2016–2024, used to explore one possible factor associated with attrition. This is an example correlation only, far from a definitive explanation, and it does not show a causal relationship. Success and attrition are assumably closely linked, students who fail subjects are more likely to leave, so a strong correlation is expected. In normal or optimal circumstances, a range of other statistics (e.g. part-time and online enrolment, equity groups, student mix) would need to be reviewed before beginning to identify and address the most important drivers of attrition.

- **Reasoning for 15.3 being the main measure:** 

Table 15.3 (provider attrition, all students) is used as the main measure because it is the most direct reflection of ANU's own perspective. A student who transfers to another university is still a student ANU has lost, and international students make up a substantial share of ANU's intake and revenue. Transfers may also indicate dissatisfaction with ANU relative to alternatives. Conversely, sector data only addresses domestic students.

Limitations: student mix (especially the international share) varies widely between universities, and COVID disrupted international enrolments in 2020–22.

See [data notes](data-notes.md) for the explanations of all nine metrics available and why I chose this one.


## Method

- The raw data file is kept unchanged in `data/raw/`. In the working copy, Table 15.3 was split into two sheets to separate the provided state/nation totals (in 'Totals') and individual university values (in 'Attrition'), with both converted to tables for easier referencing. University names and provider codes were split out using `TEXTBEFORE`/`TEXTAFTER`.
- Since the raw data was organised horizontally, Power Query was used to unpivot it into a vertical sheet 'Attrition_Long', with one row per university per year, for easier analysis.
- Attrition_Long was converted to a table, and was extended to include Go8 Y/N tags to highlight Go8 universities. This was done by matching provider codes (`MATCH`) against a very simple record sheet 'Lookups', so the Go8 definition is kept in one place.
- 'Pivot' contains pivot tables built from Attrition_Long, used as an exploration step to view the data holistically (e.g. Go8 vs non-Go8 averages: 10.39 vs 21.33 over 2015–2024; state averages, which showed that some states contain only one or two universities). Targeted formulas were then used for the final comparisons and charts.
- 'ChartData' was created to hold the attrition rates of ANU, Go8 averages (unweighted, meaning all 8 universities have equal weighting; sourced by averaging values from Attrition_Long with `AVERAGEIFS`), and the National Total (sourced from the Totals sheet with `INDEX`/`MATCH`).
- Within ChartData a line graph was created to visually represent the differences between the values mentioned above.
- The table was extended to include ANU's rank out of all universities as well as among Go8 universities. Ranks were calculated in Attrition_Long with `COUNTIFS`, as the number of universities with lower attrition in the same year plus one (rank 1 = lowest attrition).
- A copy of the Attrition sheet was created to visually represent the attrition rates of all universities each year via a heat map. This was done by creating an additional average attrition (2015–2024) column. Note that the Attrition sheet has entries horizontally without repeat entries for new years, unlike Attrition_Long. Universities were sorted from smallest to largest average attrition for visual ease, and conditional formatting was used to generate a Red-Yellow-Green heatmap (lower average implies greener colour).
- Within ChartData, a summary table was created using values from the ANU vs Go8 vs National table. This table included mean attrition, minimum and maximum attrition (and the year in which each was recorded), standard deviations (`STDEV.S`, treating the 10 years as a sample), and changes between 2015 and 2024 in both percentage points and percent. This was done manually instead of using a summary statistics tool, as standard deviation calculated from Go8 averages felt like a misrepresentation of the true year-to-year variation of Go8 universities, since averaging smooths out each university's fluctuations. For this reason, the Go8 standard deviation is an unweighted average of the standard deviations of all 8 universities individually across 2015–2024, calculated from a per-university standard deviation column in Attrition_Long.
- Table 15.9 was imported from the raw file using Power Query into 'SuccessLong': title rows were removed, state/national total rows filtered out, provider codes extracted from institution names, and years unpivoted into one row per university per year. The 2025 column was removed as there is no matching attrition data yet as it's one year in arrears (mentioned in raw data footnotes).
- Avondale University's success rates are recorded as 0 for 2016–2022 in the raw data because it was not yet a Table B provider (footnote 1.08). These were treated as missing data rather than true zeros and removed with a filter step in the query (Success > 0), so the cleaning is repeated automatically on refresh.
- The analysis was restricted to only include 2016–2024 attrition data, the years covered by both tables (again factoring in the one year in arrears).
- In 'Factor', each university's attrition and success rates were averaged over 2016–2024 (`UNIQUE`, `XLOOKUP`, `AVERAGEIFS`), giving one point per university. This avoids counting each university nine times, which would overstate the strength of the relationship since a university's results in different years are not independent.
- Avondale was excluded from the correlation and chart, as it has only two years of data. A scatter plot of average success rate vs average attrition (41 universities) was created with a linear trendline, and the relationship was measured with `CORREL` and `RSQ`.
