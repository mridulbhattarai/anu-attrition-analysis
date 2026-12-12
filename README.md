# First-year attrition: How ANU compares against Australian universities

An independent analysis of first-year attrition at Australian universities using public Department of Education data, built in Excel, with a Python check of the regression (pandas, NumPy, matplotlib). Motivated by the institutional analysis published by ANU Planning, Data and Analytics on the [ANU Data Hub](https://anu365.sharepoint.com/sites/DataHub) (ANU login required).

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

**Source:** Department of Education, [Higher Education Statistics, Section 15 (2025 release)](https://www.education.gov.au/higher-education-statistics/resources/2025-section-15-attrition-success-and-retention).

**Usage:** (1) Table 15.3, provider attrition data for all commencing bachelor's students, 2015–2024. (2) Table 15.9, success rate (proportion of subjects passed) for all commencing bachelor's students, 2016–2024, used to explore one possible factor associated with attrition. This is an example correlation only, far from a definitive explanation, and it does not show a causal relationship. Success and attrition are assumably closely linked, students who fail subjects are more likely to leave, so a strong correlation is expected. In normal or optimal circumstances, a range of other statistics (e.g. part-time and online enrolment, equity groups, student mix) would need to be reviewed before beginning to identify and address the most important drivers of attrition.

**Reasoning for 15.3 being the main measure:** 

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
- As a check, the success-rate analysis was reproduced in Python (`analysis.ipynb`): both sheets were loaded with pandas, averaged per university with `groupby`, the regression line was fitted directly by solving the least-squares (normal) equations in NumPy, and the scatter plot was recreated with matplotlib. The results match Excel exactly.


## Findings

**Headline:** ANU's first-year attrition is roughly half the national rate and consistently among the lowest in Australia, but within the Group of Eight it sits around the middle.

1. **ANU vs national:** ANU's attrition averaged 9.82% over 2015–2024, compared with a national total of 17.83%. The gap was stable across all ten years.

2. **ANU vs Go8:** ANU was slightly below the Go8 average (unweighted) in 9 of 10 years, with 2017 the exception (10.90% vs 10.77%). Over the period, ANU averaged 9.82% against 10.39% for the Go8.

3. **Rank:** ANU ranked between 4th and 7th lowest of 41–42 universities each year, but between 3rd and 5th of the 8 Go8 universities. Compared with the sector, ANU performs very well; compared with its closest peers, it is mid-pack. Go8 universities as a group averaged 10.39% attrition, against 21.33% for all other universities.

4. **A shared trend:** ANU, the Go8 and the national total move closely together, dipping for the 2020 cohort, rising for the 2021–22 cohorts, and falling in 2024. This suggests sector-wide factors matter more than anything specific to ANU. One possible explanation (a hypothesis, not tested here) is the COVID period: students who started in 2020 had fewer alternatives to study, while the 2021–22 cohorts faced largely online first years followed by a strong job market.

5. **Change over time:** between 2015 and 2024, attrition fell by 16.7% at ANU (1.70 percentage points), 15.5% nationally (2.86 points) and 19.2% for the Go8 average. The smaller fall in points for ANU reflects its lower starting level; in relative terms the improvement is similar. Much of the fall happens in 2024 alone, so it is too early to tell whether this is a lasting change.

6. **Stability:** ANU's attrition varied about as much from year to year as a typical Go8 university's (standard deviation 0.99 vs an average of 1.18 points across the eight Go8 universities).

7. **Across the sector:** the heatmap shows the highest attrition is concentrated among regional and online-heavy universities (e.g. CQUniversity, the University of New England, Southern Cross University), suggesting student mix such as part-time, online and mature-age study may be an important factor worth exploring.

8. **Success rate (exploratory):** across 41 universities, average first-year success rate and attrition are strongly negatively correlated (r = −0.88, R² = 0.78; trendline y = 124.53 − 1.246x). Based on its success rate, ANU's predicted attrition is about 11.0%, slightly above its actual 9.78%. As noted above, success and attrition are closely linked by nature, so this relationship is expected and does not show cause. The Python notebook reproduces this result exactly.


## Limitations

- **Unweighted averages:** the Go8 average and the pivot table averages give every university equal weight regardless of size, so they differ from official weighted totals (e.g. the 2015 average across universities is 19.92%, while the national total is 18.42%).
- **Small providers:** universities with few students (e.g. University of Divinity, Torrens University) show large year-to-year swings, so single years should not be over-read. Avondale has only two years of data and was excluded from the success-rate analysis.
- **Single-university states:** the Northern Territory and Tasmania each have one university, and the ACT two, so state averages largely reflect individual institutions.
- **Student mix:** universities differ widely in their share of international, part-time, online and mature-age students, which this analysis does not adjust for.
- **COVID:** the 2020–22 cohorts were affected by disrupted international enrolments and online study, so trends over this period may not reflect normal conditions.
- **Association, not cause:** all comparisons are descriptive. The success-rate relationship in particular is partly circular, as failing subjects and leaving are closely linked.
- **2024:** the sector-wide fall in 2024 is a single year, so it is too early to tell whether it reflects a lasting change or a data or methodology effect.


## Next steps

- Explore further factors that are more independent of attrition, such as part-time, online and equity-group enrolment, using other sections of the Higher Education Statistics.
- Weight averages by student numbers where enrolment data is available.
- Learn SQL and reproduce the core queries (group averages, rankings) as practice.


## Repository contents

- `anu-attrition.xlsx`: the main Excel workbook (all sheets described in Method).
- `analysis.ipynb`: Python check of the success-rate regression.
- `data/raw/`: the original Department of Education file, unchanged.
- `data-notes.md`: explanation of the attrition, retention and success measures, and why provider attrition (all students) was chosen.


## AI Use and Reliance

This was a self-directed project over the university break, aimed at showing my interest in the work of Planning, Data and Analytics and building on the Excel and Python I learnt in STAT1008 and CS50P. In STAT1008 we practiced using pivot tables and data summary tools frequently, but not Power Query. CS50P was an introductory overview to python basics including File I/O, OOP basics, etc.

**How I used AI:** I used Claude's Opus 5.5 Model on its low setting (made by Anthropic) throughout this project as a tutor and reviewer. It gave step-by-step guidance on tools I had not used before (Power Query and Python libraries), explained formulas and concepts when I asked, and checked my results.

**What I did myself:**
- All hands-on work in Excel: building the sheets, writing and adapting formulas, and creating the charts and heatmap.
- The main analytical decisions: choosing Table 15.3 (provider attrition, all students) and the reasoning in the data notes; recognising why the average across universities differs from the official national total; calculating the Go8 standard deviation per university rather than from the averaged series; framing the success-rate analysis as exploratory rather than causal; and keeping the write-up clear about its limitations.
- The Research question, Significance, Data notes and most of the Method, written from memory of what I did.
- Spotting and treating data anomalies such as the Avondale zeros in the success-rate data. 


**Where AI helped most (new to me):**
- Power Query (unpivoting and cleaning steps), `INDEX`/`MATCH`, `COUNTIFS` ranking and spill formulas such as `UNIQUE`.
- Setting up Python properly (a virtual environment and notebooks in VS Code), pandas (`groupby`, combining tables), the NumPy regression using the normal equations, and matplotlib.
- Converting my wirtten drafts for this README file, which I had drafted continually throughout the project in a google doc, to markdown.

**Honest gaps:**
- The regression code in Python is still new to me. I had not learnt this as part of CS50 Python, so I followed guidance from Claude. I can explain what they do, but I do not yet fully understand them and I'd likely make errors when recreating the code. Studying this properly is my next learning goal, as part of a structured machine learning course (I plan to take COMP3242 asap).
- I have not used SQL yet, but I am keen to learn it.

**Checking the work:** all key figures were checked independently. Excel results against a separate calculation, and the Python notebook reproduces the Excel regression exactly. I can explain every Excel step and the reasoning behind each decision.
