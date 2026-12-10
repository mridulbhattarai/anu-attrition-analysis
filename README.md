# First-year attrition: How ANU compares against Australian universities

An independent analysis of first-year attrition at Australian universities using public Department of Education data, built in Excel. Motivated by the institutional analysis published by ANU Planning, Data and Analytics on the [ANU Data Hub](https://anu365.sharepoint.com/sites/DataHub) (ANU login required).

## Research question

How does ANU's first-year attrition compare with other Australian universities from 2015 to 2024?


## Significance

The choice of focusing on first-year attrition for this analysis stemmed from the following factors:

1. **Relevance to ANU:** student recruitment and outcomes are a focus of ANU's Data Hub; attrition determines how much of that recruitment turns into graduates.
2. **Cost:** students who leave in first year often carry HECS debt without a degree, and the university loses revenue it has already invested in teaching them.
3. **Regulation:** universities are required to monitor and benchmark attrition under the Higher Education Standards Framework.
4. **Policy:** the Universities Accord (2024) prioritises raising completion rates.
5. **Actionable:** attrition responds to things universities control, such as orientation, support and first-year teaching.


## Data

- **Source:** Department of Education, [Higher Education Statistics, Section 15 (2025 release)](https://www.education.gov.au/higher-education-statistics/resources/2025-section-15-attrition-success-and-retention).

- **Usage:** Table 15.3, provider attrition data for all commencing bachelor's students, 2015–2024. 

- **Reasoning for 15.3 being the main measure:** 

Table 15.3 (provider attrition, all students) is used as the main measure because it is the most direct reflection of ANU's own perspective. A student who transfers to another university is still a student ANU has lost, and international students make up a substantial share of ANU's intake and revenue. Transfers may also indicate dissatisfaction with ANU relative to alternatives. Conversely, sector data only addresses domestic students.

Limitations: student mix (especially the international share) varies widely between universities, and COVID disrupted international enrolments in 2020–22.

See [data notes](data-notes.md) for the explanations of all nine metrics available and why I chose this one.


## Method

- The raw data file wa unchanged, but split into two sheets to separate the provided state/nation totals (in 'Totals') and individual university values (in 'Attrition'), with both converted to tables for easier referencing
- Since the raw data was organised horizontally, a vertical sheet 'Attrition_Long' was created that separated data from each year for each university for easier analysis
- Attrition_Long was converted to a table, and was extended to include specific Go8 boolean tags to highlight Go8 universities. This was done via referencing a very simple record sheet 'Lookups' created for reference only
- 'Pivot' was created upon creating a pivot table out of Attrition_Long in a new sheet, and was mostly used to view the different bits of data (ie Go8 vs non-Go8 averages, etc) holistically and play around with them. Beyond personal use it wasn't utilised for the graphing/representation of the data further.
- 'ChartData' was created to attrition rates of ANU, Go8 averages (unweighted, meaning all 8 universities have equal weighting; sourced by averaging values from Attrition_Long), and National Table (sourced from the Totals sheet).
- Within ChartData a line graph was created to visually represent the differences between the values mentioned above.
- The table was extended to include ANU's rank out of all universities as well as Go8 universities.
- A copy of the Attrition sheet was created to visually represent the attrition rates of all universities each year via a heat map. This was done by creating an additional average attrition (between 2015-2024) column, note that the Attrition sheet has entries horizontally without repeat entries for new years unlike the modified Attrition_Long. Universities were sorted from smallest to largest average attrition for visual ease, and conditional formatting was used to generate a Red-Yellow-Green heatmap (lower average implies greener colour).
- Within ChartData, a summary table was created using values from the original ANU vs Go8 vs National table. This table included mean attrition, minimum and maximum attrition (as well as the year in whcih it was recorded), standard deviations, and raw attrition percentage points changes as well as percentage changes between 2015 to 20024. This was done manually, instead of using the summary statistics package on the table, as standard deviation calculated via Go8 averages felt like a misrepresentation of true standard deviations of attritions between Go8 universities year by year. For this reason, Go8 average standard deviation was an unweighted average of standard deviations of all 8 universities individually across 2015-2024. To aid this, the heatmap table was extended to include an extra standard deviation column for reference in ChartData.