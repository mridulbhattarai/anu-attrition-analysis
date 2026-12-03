# First-year attrition: How ANU compares against Australian universities

An independent analysis of first-year attrition at Australian universities using public Department of Education data, built in Excel, SQL and Python. Motivated by the institutional analysis published by ANU Planning, Data and Analytics on the [ANU Data Hub](https://anu365.sharepoint.com/sites/DataHub) (ANU login required).

## Research question

How does ANU's first-year attrition compare with other Australian universities from 2015 to 2024, and which factors help explain and predict it?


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

Table 15.3 (provider attrition, all students) is used as the main measure because it is the most accurate reflection of ANU's own perspective. A student who transfers to another university is still a student ANU has lost, and international students make up a substantial share of ANU's intake and revenue. Transfers may also indicate dissatisfaction with ANU relative to alternatives. Conversely, sector data only addresses domestic students.

Limitations: student mix (especially the international share) varies widely between universities, and COVID disrupted international enrolments in 2020–22.

See [data notes](data-notes.md) for the explanations of all nine metrics available and why I chose this one.


## Method