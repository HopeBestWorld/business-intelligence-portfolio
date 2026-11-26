# Hope Best | Business Intelligence & Analytics Portfolio

Cornell BS Computer Science (May 2026) · MPS Information Science (expected December 2026)

Selected work in enterprise reporting, data quality, business analytics and data visualization.

## Portfolio

[Download the PDF portfolio](Hope_Best_BI_Portfolio_Updated.pdf)

## Public project: Urban healthcare access

[Explore the interactive visualization on Posit Cloud](https://01a1cd16-cafe-34f7-3a68-190dd50d2ddd.share.connect.posit.cloud/)

The median share living within 0.62 miles of a hospital is 12.4% in U.S. urban areas versus 32.8% outside the U.S. The population-weighted comparison is 15.2% versus 33.6%. The gap persists across hospital supply ranges and among high-income countries. Proximity is a geographic measure, not a measure of care quality.

### Source code and reproducibility

[Read the original Quarto source (`proj.qmd`)](proj.qmd).

The report uses R (`readr`, `dplyr`, `ggplot2`) and Quarto, with public European Commission Global Human Settlement Layer data distributed through [TidyTuesday](https://github.com/rfordatascience/tidytuesday/tree/main/data/2026/2026-09-29). It calculates urban-area medians, population-weighted proximity, and comparisons stratified by hospital supply, national income, urban population and density. Reported zeros are retained; each comparison uses areas with the required data. Proximity is straight-line distance, not travel time, available beds or quality of care.

To render locally, install R and Quarto, then run:

```r
install.packages(c("readr", "dplyr", "ggplot2", "knitr", "rmarkdown"))
```

```sh
quarto render proj.qmd --to html
```

Internet access is needed to retrieve the public CSV. The original source is included unchanged; local rendering has not been independently tested.

### Selected charts

![Median urban-area hospital proximity](assets/figure-1.png)

![Population-weighted comparison](assets/figure-2.png)

![Comparison by hospital supply](assets/figure-3.png)

[Income group comparison](assets/figure-4.png) | [High-income country distribution](assets/figure-5.png) | [Population ranges](assets/figure-6.png) | [Density ranges](assets/figure-7.png)

Source: European Commission JRC, via TidyTuesday.

## Selected professional work

| Project | Focus |
|---|---|
| eCornell graduate client project | Metric definition, SQL, reporting validation |
| LG Electronics USA | Workforce analytics, Power BI, workflow improvement |
| UnitedHealth Group / Optum | Digital member experience, feature analytics, dashboard development |

Professional work is summarized without internal datasets, code or screenshots. Publication of project details is subject to applicable employer and client permissions.

## Skills

SQL · Python · R · Quarto · ggplot2 · DuckDB · Power BI · Tableau (training) · Excel · Data validation · Stakeholder communication

[LinkedIn](https://www.linkedin.com/in/hope-best/) · [GitHub](https://github.com/HopeBestWorld)
