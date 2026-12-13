# Comparing Wages Across Occupational Groups in the United States

**University of St. Thomas · SEIS 631 · Choose Your Own Hypothesis · Kiet Ho**

In May 2025, Computer and Mathematical occupations had higher published annual mean wages in **all 50 states**. The average within-state difference was **$17,575.80**. The inflation-adjusted gap widened by $969.04 on average since 2022, with much less consistent changes across states.

## Project Scaffold Table

| Element | Your Plan |
|---|---|
| Topic / Question | Do Computer and Mathematical occupations pay more on average across states? This comparison can help students evaluate education and career choices. |
| Hypothesis | I expect a positive average gap in May 2025. |
| Outcome / Metric / Test Statistic | I calculate the mean of the 50 state differences in annual mean wages, Computer minus Business, in dollars. |
| Units of Analysis | One equally weighted state with a matched pair of occupational estimates per year. |
| Data Source(s) | [BLS OEWS state releases](https://www.bls.gov/oes/tables.htm) and [BLS CPI-U](https://www.bls.gov/regions/mid-atlantic/data/consumerpriceindexannualandsemiannual_table.htm) for the exploratory comparison. |
| Why this data works | Both occupational groups have comparable annual mean estimates in every state for both reference periods. |
| Uncertainty Metric | I bootstrap the mean and median paired wage differences. |
| Null Hypothesis | For a gap of a given size, either occupation is equally likely to have the higher wage, independently across states. |

## 1. Research Question

I have an undergraduate degree in Finance and am pursuing a master's degree in Data Science. Comparing the scale and consistency of wage differences helps me weigh education and career options alongside training costs, job requirements and personal interests. For students and advisers, public wage data can also put highly publicized technology salaries in context. I use the BLS state estimates to see how widely the pattern holds.

**Primary.** Do Computer and Mathematical occupations have higher annual mean wages than Business and Financial Operations occupations across the 50 U.S. states in May 2025?

**Exploratory.** Did the average within-state wage gap change between May 2022 and May 2025 after adjusting for inflation?

## 2. Hypothesis

I proposed one directional hypothesis before exploring the data. I expected higher wages in Computer and Mathematical occupations because many of these jobs require specialized computing or quantitative skills. I cannot isolate the effect of those skills with these data. I allowed either direction for the secondary question because it arose during exploration.

### Primary · One-sided

- **Null hypothesis (H₀).** Given the absolute wage gaps, each nonzero gap is equally likely to be positive or negative, independently across states.
- **Alternative hypothesis (H₁).** The mean within-state wage gap is positive.

### Exploratory follow-up · Two-sided

- **Null hypothesis (H₀).** Given the absolute sizes of the changes, each nonzero change is equally likely to be positive or negative, independently across states.
- **Alternative hypothesis (H₁).** The mean change in the real wage gap differs from zero.

## 3. Data Description

I used the BLS Occupational Employment and Wage Statistics (OEWS) state workbooks. Each raw row represents a geographic area and an occupational category at a particular level of aggregation.

### Download and extraction

1. Create a folder named `data` beside the notebooks if it is missing. Keep the workbooks and ZIP files local.
2. Download the [May 2022 State ZIP](https://www.bls.gov/oes/special-requests/oesm22st.zip) and [May 2025 State ZIP](https://www.bls.gov/oes/special-requests/oesm25st.zip). If a direct link fails, open [BLS OEWS tables](https://www.bls.gov/oes/tables.htm), find each May release and select **State → XLSX**.
3. Use **Extract All** on each ZIP. Copy the state Excel workbook from each extracted folder directly into `data`. Use the exact names below, keeping the original workbook contents. Avoid extra subfolders or a second `.xlsx` extension.

| Archive | Required project-relative path | Raw data rows | Columns |
|---|---|---:|---:|
| `oesm22st.zip` | `data/state_M2022_dl.xlsx` | 37,569 | 32 |
| `oesm25st.zip` | `data/state_M2025_dl.xlsx` | 37,408 | 32 |

Run either notebook from the repository root. Check the first sheet's dimensions against the table before interpreting the results.

### Variables and preparation

| Field | How I used it |
|---|---|
| `AREA_TITLE`, `PRIM_STATE` | Area name and state abbreviation for geographic matching |
| `OCC_CODE`, `OCC_TITLE`, `O_GROUP` | Standard Occupational Classification code, name and aggregation level |
| `NAICS_TITLE`, `OWN_CODE` | Industry coverage and ownership category for comparable records |
| `A_MEAN`, `A_MEDIAN` | Annual mean and median wages in dollars. I use the mean for the tests. |
| `TOT_EMP` | Estimated employment, inspected without weighting states by job counts |
| `MEAN_PRSE` | Percentage relative standard error of the estimated mean wage |

I retained all 50 states and excluded DC, Guam, Puerto Rico and the U.S. Virgin Islands. In working copies I converted wages to numbers, treating unavailable (`*`) and threshold-coded (`#`) values as missing for exact comparisons. I checked that each selected annual mean was positive and finite. For the exploratory job rankings I matched detailed codes within states across years, required usable wages in both years and ranked occupations with at least 30 matched states.

I matched Computer and Mathematical (SOC 15-0000) with Business and Financial Operations (SOC 13-0000) by state abbreviation. I excluded DC and territories. Each release supplied 100 valid major-group records with no duplicate or missing target pairs. Each gap is Computer minus Business using `A_MEAN`. The median is taken across those gaps. Giving each state equal weight answers a geographic question. A national worker average would weight labor markets differently.

## 4. Methods

[EDA.ipynb](EDA.ipynb) documents cleaning, state comparisons and detailed occupation rankings. [Hypothesis_Testing.ipynb](Hypothesis_Testing.ipynb) independently loads the original Excel files and contains the statistical analysis and figures.

I bootstrap the mean and median paired gaps. The median is an order statistic, so the classical Central Limit Theorem for means does not directly give its sampling distribution. I explain the resampling procedure in Section 6.

### Only One Test

1. **Calculate the observed statistic.** I subtract Business and Financial Operations wages from Computer and Mathematical wages within each state. I use the mean paired difference because it answers my question in annual dollars and gives each state equal weight.
2. **Generate the reference distribution.** I independently assign each gap a positive or negative sign with equal probability, preserving its magnitude. I calculate the mean for each of 100,000 sign patterns. This models the stated null. A zero mean alone does not justify these flips.
3. **Measure extremeness.** I count simulated means at least as large as the observed $17,575.80. I include ties and calculate the simulated p-value as (count + 1) / 100,001.
4. **Interpret the result.** Under the null, the p-value measures how often a mean this large or larger would occur. With zero exceedances, the corrected estimate is about 0.000010. I reject the primary null at 5%, conditional on its assumptions.

For the exploratory test, I converted the 2022 gap to 2025 dollars using national CPI-U, subtracted it from the same state's 2025 gap and compared absolute mean changes across 100,000 random sign patterns. I used the same plus-one correction and 5% threshold. NumPy seed 631 supplies separate random streams for the two tests and two bootstraps.

## 5. Results

### Primary comparison

The state averages were $107,158.20 for Computer and $89,582.40 for Business. The gap ranged from $2,570 in Alaska to $45,690 in California. New York had the highest Business estimate at $114,150.

![Paired annual mean wages by state](figures/paired_wage_comparison.png)

*Figure 1. Each point represents one state. All 50 points fall above the equal-wage line.*

I observed **0 exceedances** in 100,000 simulations. The corrected simulated p-value was approximately **0.000010**. With every gap strictly positive, only the all-positive arrangement achieves the observed maximum. Its exact probability under the null is **2⁻⁵⁰ ≈ 8.88 × 10⁻¹⁶**. The simulation has much coarser resolution. At the 5% level, I reject the primary null under the stated assumptions.

![Simulated mean gaps under the primary null](figures/primary_permutation_distribution.png)

*Figure 2. The observed mean gap of $17,575.80 lies to the right of every simulated mean.*

The gap was 19.62% of the Business average. The average of the state-specific percentages was 19.33%. Omitting one state at a time gave means from $17,002.04 to $17,882.04. Excluding California and Washington together left $16,546.25. Large observations lift the mean above the median, but the practical difference persists without the two largest gaps.

### Exploratory change in purchasing power

I multiplied each 2022 gap by the national annual-average CPI-U ratio 321.943 / 292.655 before subtracting it from the 2025 gap. The adjusted starting mean was $16,606.76. The gap widened in 30 states and narrowed in 20. Using May indexes (321.465 / 292.296) gave a $973.33 average increase with no state changing direction.

![Changes in real wage gaps by state](figures/real_wage_gap_changes.png)

*Figure 3. Bars to the right of zero show widening gaps. Bars to the left show narrowing gaps. I express changes in 2025 dollars.*

The exploratory test had **10,094 exceedances** and **p = 0.10094899**. Both change intervals include zero. At the 5% level, I fail to reject the secondary null. This leaves the size and direction of a more general change uncertain.

### Bootstrap estimates

| Outcome in dollars | Estimate | Bootstrap SE | 95% percentile interval |
|---|---:|---:|---:|
| Mean 2025 gap | $17,575.80 | $1,095.13 | $15,507.00 to $19,801.42 |
| Median 2025 gap | $16,470.00 | $872.19 | $15,250.00 to $18,780.00 |
| Mean real change | $969.04 | $576.82 | −$169.52 to $2,094.19 |
| Median real change | $868.00 | $671.32 | −$600.41 to $2,314.63 |

## 6. Uncertainty Estimation

My two primary metrics are the **mean paired wage difference** and the **median paired wage difference**. The mean uses the size of every gap. The median describes the middle of the state distribution and is less sensitive to large gaps. The classical Central Limit Theorem for sample means does not directly describe the sampling distribution of the median. A median can be asymptotically normal under suitable conditions. Bootstrapping lets me estimate its variability without deriving that distribution.

For each analysis I sampled 50 states with replacement 100,000 times, keeping the two wages together and both years together for changes. I estimated each bootstrap standard error with the standard deviation of the replicate statistics. The 2.5th and 97.5th percentiles give the 95% interval endpoints.

Both sign-flip distributions were roughly symmetric around zero. The bootstrap means clustered in a roughly bell-shaped distribution around each observed mean. The bootstrap medians showed distinct spikes because the same middle values recur when states are drawn more than once.

These intervals describe how the statistics vary when the mix of states changes under a model of independent, comparable labor markets. All 50 states are observed. I hold published estimates fixed, so the intervals do not directly measure BLS estimation error. Both 2025 intervals are necessarily positive because every observed gap is positive. Both change intervals span zero.

## 7. Limitations

- **Coverage and inference.** All 50 states are included. The published average has no state-selection uncertainty. The intervals describe sensitivity to state composition under a hypothetical model of independent, comparable labor markets. Shared regional or national shocks could undermine both resampling and sign independence. Occupational labels were never randomly assigned.
- **Source precision.** OEWS employer survey estimates have their own uncertainty. Selected mean wage relative standard errors (`MEAN_PRSE`) ranged from 0.4% to 3.6% in 2025 and 0.4% to 6.5% in 2022. The bootstrap holds those estimates fixed. Without covariance information I cannot derive formal BLS gap intervals from the two marginal errors alone.
- **Comparability.** OEWS pools six panels over three years and excludes self-employment. Occupational mix, skills, hours, industries and methods can change. National CPI-U does not measure state living costs. These snapshots cannot track individuals or establish a career-switch payoff.
- **Selection and bias.** Unavailable and threshold-coded wages affect detailed job comparisons. State coverage varies. Ranking many jobs highlights extremes that may arise by chance. My interest in technology could favor positive examples, yet some technology occupations lost real purchasing power and many state gaps narrowed. No AI exposure measure or causal design supports attributing changes to AI.

## 8. References

- [BLS OEWS state data tables](https://www.bls.gov/oes/tables.htm) and the Field Descriptions sheet in each local workbook
- [BLS OEWS coverage, methodology and comparisons over time](https://www.bls.gov/oes/oes_ques.htm)
- [BLS annual CPI-U](https://www.bls.gov/regions/mid-atlantic/data/consumerpriceindexannualandsemiannual_table.htm) and [monthly CPI-U](https://www.bls.gov/regions/mid-atlantic/data/consumerpriceindexhistorical_us_table.htm)
- [Pinned Python dependencies](requirements.txt) including pandas, NumPy, OpenPyXL, Matplotlib, Seaborn and Jupyter
- Carl T. Bergstrom and Jevin D. West, *Calling Bullshit*, Chapter 10. I used the five audit questions in the SEIS 631 project brief.

## BS-Audit

### Question your source

The U.S. Bureau of Labor Statistics and state workforce agencies survey employers to estimate employment and wages by occupation and location for labor market planning and career research. OEWS combines six semiannual panels over three years and uses models to estimate wages for the reference period. Self-employed workers fall outside coverage. Nonresponse, estimation error and changes in methods can affect comparisons. The releases describe different snapshots of the workforce.

### Check your comparisons

I used the same two major occupational codes, cross-industry coverage and annual mean wage measure in each state. I compared May with May and converted 2022 estimates to 2025 dollars. Pairing keeps the local labor market fixed within each comparison. It cannot equalize education, industry, experience, hours or the mix of jobs within a group. National inflation also misses regional differences in living costs.

### Interrogate a too-good or too-bad result

I questioned whether filtering could explain 50 positive gaps. I checked the full list of states, both occupation codes, duplicate keys and unusable wages. All 50 states had exactly one valid pair in each year. Even after I removed California and Washington together, the 2025 mean gap was $16,546.25. The observation that every published gap was positive requires no statistical model. The small p-value depends on independent, equally likely signs given the gap magnitudes.

### Sanity-check the magnitude

For a Fermi check, I rounded the two state averages to $107,000 and $90,000. Subtraction gives about $17,000, close to the calculated $17,575.80. Dividing the annual gap by 12 gives about $1,465 per month. An illustrative 2,080-hour year gives about $8.45 per hour. These arithmetic equivalents describe occupational averages. I cannot assume I would earn that much more by switching careers.

### Name your confirmation bias

My Finance background and Data Science studies led me to expect higher technology wages. A zero or negative average gap would have contradicted my directional hypothesis. A gap that disappeared after removing the two largest observations would have weakened my confidence in its practical importance. Highlighting software developers alone could also exaggerate technology wage growth. In my EDA, median real growth was −3.38% for Computer Systems Analysts and −3.18% for Computer Programmers. The real gap narrowed in 20 states, and I failed to reject the exploratory null. I cannot conclude that the gap generally widened.

## Final conclusion

I would compare specific jobs in the state where I plan to work before choosing a program of study. I found a positive gap in every state in 2025 and a substantial average difference of $17,575.80. The average real gap increased by $969.04 since 2022, but the exploratory test and intervals leave the direction of a broader change uncertain. These results help frame career questions without predicting individual salaries.

## Reproducibility

Follow the [data acquisition instructions](data/README.md) before running the notebooks.

I used Python 3.13.17. From the repository root in Windows PowerShell, create the environment using **one** of these commands.

- With the Windows Python launcher, run `py -3.13 -m venv .venv`.
- Alternatively, check that `python --version` reports Python 3.13, then run `python -m venv .venv`. I used this option on my computer.

Install the pinned dependencies, check the environment and start JupyterLab.

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m jupyterlab
```

Select the project environment and restart the kernel before running all cells in either notebook. No execution order or intermediate files are required. Keep `data/state_M2022_dl.xlsx` and `data/state_M2025_dl.xlsx` in place. The CPI constants are recorded in the notebook for offline use. EDA scatter jitter may vary.

**Project status** — Analysis and reproducibility checks completed.
