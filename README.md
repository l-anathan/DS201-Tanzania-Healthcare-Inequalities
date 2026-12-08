Beyond Population Size: Geographic Inequalities in Healthcare Provision
in Tanzania
================
Lily Nathan
12/07/2026

- [Project Resources and Video
  Walkthroughs](#project-resources-and-video-walkthroughs)
  - [Interactive Tutorial](#interactive-tutorial)
  - [Tutorial Video](#tutorial-video)
  - [Presentation Video](#presentation-video)
- [1. Business Understanding](#1-business-understanding)
  - [1.1 Background and Motivation](#11-background-and-motivation)
  - [1.2 Problem Statement](#12-problem-statement)
  - [1.3 Research Objectives](#13-research-objectives)
  - [1.4 Research Questions](#14-research-questions)
  - [1.5 Stakeholders and Policy
    Relevance](#15-stakeholders-and-policy-relevance)
  - [1.6 Data Science Approach](#16-data-science-approach)
- [2. Data Understanding](#2-data-understanding)
  - [2.1 Data Sources](#21-data-sources)
    - [Healthcare Facility Distribution
      Data](#healthcare-facility-distribution-data)
    - [Population and Housing Census
      Data](#population-and-housing-census-data)
  - [Automatic Data Acquisition](#automatic-data-acquisition)
  - [2.2 Unit of Observation](#22-unit-of-observation)
  - [2.3 Importing the Healthcare Facility
    Data](#23-importing-the-healthcare-facility-data)
  - [2.4 Healthcare Facility Data
    Dictionary](#24-healthcare-facility-data-dictionary)
- [3. Data Preparation](#3-data-preparation)
  - [3.1 Standardizing Healthcare Facility
    Variables](#31-standardizing-healthcare-facility-variables)
    - [Missing Data Assessment](#missing-data-assessment)
    - [Treatment of Missing Values](#treatment-of-missing-values)
    - [Checking for Invalid Facility
      Counts](#checking-for-invalid-facility-counts)
  - [3.2 Feature Engineering](#32-feature-engineering)
  - [3.3 Extracting Council-Level Census
    Data](#33-extracting-council-level-census-data)
  - [3.4 Census Data Dictionary](#34-census-data-dictionary)
  - [3.5 Geographic Harmonization and Council
    Matching](#35-geographic-harmonization-and-council-matching)
    - [Geographic Harmonization](#geographic-harmonization)
    - [Final Dataset Merge and Feature
      Engineering](#final-dataset-merge-and-feature-engineering)
    - [Population-Adjusted Healthcare
      Availability](#population-adjusted-healthcare-availability)
    - [Final Dataset Validation and
      Export](#final-dataset-validation-and-export)
  - [4. Exploratory Data Analysis](#4-exploratory-data-analysis)
    - [Distribution of Healthcare Facility
      Availability](#distribution-of-healthcare-facility-availability)
    - [Regional Inequalities in Healthcare
      Availability](#regional-inequalities-in-healthcare-availability)
    - [Healthcare Availability by Council
      Type](#healthcare-availability-by-council-type)
    - [Distribution of Healthcare Facility
      Types](#distribution-of-healthcare-facility-types)
    - [Healthcare Facility Ownership](#healthcare-facility-ownership)
    - [Relationship Between Population and Healthcare
      Infrastructure](#relationship-between-population-and-healthcare-infrastructure)
    - [Summary of Exploratory Data
      Analysis](#summary-of-exploratory-data-analysis)
- [Statistical Analysis and Hypothesis
  Testing](#statistical-analysis-and-hypothesis-testing)
  - [Healthcare Availability by Administrative Council
    Type](#healthcare-availability-by-administrative-council-type)
  - [Geographic Inequalities in Healthcare
    Availability](#geographic-inequalities-in-healthcare-availability)
  - [Relationship Between Population and Healthcare
    Infrastructure](#relationship-between-population-and-healthcare-infrastructure-1)
  - [Multiple Linear Regression of Healthcare
    Infrastructure](#multiple-linear-regression-of-healthcare-infrastructure)
  - [Identification of Potential Healthcare Infrastructure
    Gaps](#identification-of-potential-healthcare-infrastructure-gaps)
- [6. Machine Learning](#6-machine-learning)
  - [6.1 Predicting Healthcare
    Infrastructure](#61-predicting-healthcare-infrastructure)
  - [6.2 Training and Testing Data](#62-training-and-testing-data)
  - [6.3 Model Training](#63-model-training)
  - [6.4 Generating Predictions](#64-generating-predictions)
  - [6.5 Model Evaluation](#65-model-evaluation)
- [7. Key Findings and Policy
  Implications](#7-key-findings-and-policy-implications)
  - [7.1 Summary of Key Findings](#71-summary-of-key-findings)
  - [7.2 Policy Implications](#72-policy-implications)
- [8. Limitations and Future
  Research](#8-limitations-and-future-research)
  - [8.1 Data Limitations](#81-data-limitations)
  - [8.2 Statistical and Methodological
    Limitations](#82-statistical-and-methodological-limitations)
  - [8.3 Future Research](#83-future-research)
- [9. Conclusion](#9-conclusion)
- [10. References and Data Sources](#10-references-and-data-sources)
  - [10.1 Primary Data Sources](#101-primary-data-sources)
  - [10.2 Software and Analytical
    Resources](#102-software-and-analytical-resources)
  - [10.3 Data Availability and
    Reproducibility](#103-data-availability-and-reproducibility)

## Project Resources and Video Walkthroughs

All materials necessary to explore, reproduce, and understand this
project are available below.

### Interactive Tutorial

[Run the Tutorial in Posit Cloud](https://posit.cloud/content/13509907)

### Tutorial Video

[Watch the Full Data Science Tutorial](https://youtu.be/dWu4wPFkb9I)

This video provides a comprehensive, step-by-step walkthrough of the R
code, data acquisition, data preparation, exploratory data analysis,
statistical testing, machine learning, and model evaluation.

### Presentation Video

[Watch the Final Project Presentation](https://youtu.be/483DOxBIQ3o)

This concise presentation follows the Assertion-Evidence approach to
communicate the importance of the problem, key analytical findings, and
actionable policy recommendations.

# 1. Business Understanding

## 1.1 Background and Motivation

Equitable access to healthcare infrastructure is a fundamental component
of an effective public health system. In Tanzania, geographic
disparities in the distribution of healthcare facilities may contribute
to unequal opportunities for individuals to obtain essential medical
services. Although national improvements in healthcare infrastructure
can indicate progress, aggregate statistics may obscure substantial
differences in healthcare provision between regions and local
administrative areas. Furthermore, the number of healthcare facilities
within a particular area may not adequately reflect the size of the
population that depends on those facilities.

My interest in this topic stems from previous research conducted as the
Research Lead of Lafayette College’s Government and Law Department Lab’s
Sub-Saharan Africa Cluster. During this research, our team examined
barriers to effective healthcare service delivery in Tanzania, including
shortages of medical supplies, inadequate staffing, infrastructure
deficiencies, and geographic inequalities in healthcare accessibility.
This experience motivated me to investigate healthcare infrastructure
inequalities through a quantitative data science approach, with
particular attention to how statistical analysis and predictive modeling
can contribute to evidence-based healthcare policy.

This project combines healthcare facility statistics from Tanzania’s
Ministry of Health with demographic information from the 2012 Population
and Housing Census. Following data cleaning, standardization, and
integration, the final analytical dataset consists of 129 councils. By
examining both absolute healthcare facility counts and
population-adjusted measures of healthcare availability, this project
investigates geographic disparities that may not be visible in
national-level statistics. Exploratory analysis also provides context
for understanding the composition of Tanzania’s healthcare
infrastructure, including the distribution of different facility types
and ownership categories.

The project follows the Cross-Industry Standard Process for Data Mining
(CRISP-DM) framework, incorporating business understanding, data
understanding, data preparation, exploratory data analysis, statistical
modeling, and model evaluation to investigate healthcare infrastructure
inequalities and their potential policy implications.

## 1.2 Problem Statement

The distribution of healthcare infrastructure across Tanzania may not
adequately reflect the demographic and geographic characteristics of the
populations it serves. Councils with larger populations may possess more
healthcare facilities in absolute terms while simultaneously
experiencing lower levels of healthcare availability relative to their
population. Consequently, relying exclusively on total facility counts
may obscure important inequalities in healthcare provision.

Furthermore, administrative classifications such as district, municipal,
town, and city councils may not fully capture the geographic variation
in healthcare infrastructure. Councils with similar population sizes or
administrative characteristics may possess substantially different
numbers of healthcare facilities, suggesting that additional factors may
influence infrastructure distribution.

The central problem addressed in this project is determining the extent
to which healthcare infrastructure availability varies geographically,
whether population size and administrative council type explain these
differences, and whether population-based predictive modeling can
reliably estimate healthcare facility counts. Understanding these
relationships can help identify councils with potentially limited
infrastructure provision while also evaluating the limitations of using
readily available demographic information to guide healthcare resource
allocation.

## 1.3 Research Objectives

The primary objective of this project is to investigate geographic
inequalities in healthcare infrastructure availability across Tanzania
and evaluate the extent to which population size and administrative
council type explain differences in healthcare facility provision.

The specific objectives of this project are to:

- Integrate healthcare infrastructure and population census datasets to
  construct a standardized council-level analytical dataset.
- Explore the distribution and composition of healthcare infrastructure
  across Tanzania, including facility types, ownership categories, and
  geographic patterns.
- Evaluate healthcare availability using both absolute facility counts
  and population-adjusted measures, particularly the number of
  healthcare facilities per 10,000 residents.
- Determine whether statistically significant differences in healthcare
  availability exist across administrative council types and geographic
  regions.
- Examine the strength and direction of the relationship between
  population size and total healthcare facility counts using correlation
  analysis and simple linear regression.
- Evaluate whether incorporating administrative council type provides
  additional explanatory value beyond population size alone using
  multiple linear regression and model comparison.
- Identify councils with substantially fewer healthcare facilities than
  expected based on their population size and administrative
  characteristics.
- Develop and evaluate a supervised machine learning model to determine
  how accurately population size can predict healthcare facility counts
  for previously unseen councils.
- Translate the statistical and predictive findings into meaningful
  policy implications while acknowledging the limitations of the
  available data and analytical methods.

## 1.4 Research Questions

This project is guided by the following six research questions:

1.  **Administrative inequalities:** Does population-adjusted healthcare
    facility availability differ significantly between district,
    municipal, town, and city councils in Tanzania?

2.  **Regional inequalities:** Does population-adjusted healthcare
    facility availability differ significantly across Tanzania’s
    geographic regions?

3.  **Population and healthcare infrastructure:** To what extent is
    population size associated with the total number of healthcare
    facilities within a council, and how much of the observed variation
    in healthcare infrastructure can population size explain?

4.  **Additional explanatory value of council type:** Does incorporating
    administrative council type significantly improve the explanatory
    performance of a linear regression model compared with a model using
    population size alone?

5.  **Identification of potential infrastructure gaps:** Which councils
    possess substantially fewer healthcare facilities than expected
    based on their population size and administrative council type, and
    what do these discrepancies suggest about potential healthcare
    infrastructure inequalities?

6.  **Predictive performance:** How accurately can a supervised linear
    regression model using population size predict healthcare facility
    counts for previously unseen councils, and what does its predictive
    performance reveal about the limitations of population-based
    healthcare infrastructure planning?

Together, these research questions address three complementary
dimensions of healthcare infrastructure inequality: the geographic
distribution of healthcare availability, the statistical relationships
between council characteristics and infrastructure provision, and the
practical limitations of predicting healthcare facility counts using
population data. By combining descriptive, inferential, and predictive
approaches, the project seeks to move beyond identifying geographic
disparities toward understanding how quantitative analysis can inform
healthcare infrastructure planning.

## 1.5 Stakeholders and Policy Relevance

The findings of this analysis may be relevant to Tanzania’s Ministry of
Health, regional and local government authorities, international
development organizations, nongovernmental organizations, and public
health researchers involved in healthcare infrastructure planning and
resource allocation. These stakeholders may benefit from a clearer
understanding of how healthcare infrastructure is distributed across
administrative areas, whether existing facility counts correspond to
population size, and which councils exhibit potentially limited
infrastructure provision relative to comparable councils.

From a policy perspective, examining both absolute facility counts and
population-adjusted healthcare availability provides a more informative
assessment of infrastructure distribution than relying on either measure
independently. Identifying regional disparities and councils with
substantially negative regression residuals may help stakeholders
prioritize areas for further investigation. Additionally, evaluating the
predictive performance of a population-based model provides insight into
whether readily available demographic information is sufficient to
support infrastructure planning or whether additional geographic,
socioeconomic, and institutional indicators are necessary.

However, healthcare facility availability represents only one dimension
of healthcare accessibility. The number of facilities within a council
does not directly measure healthcare quality, staffing adequacy,
medicine availability, affordability, operational capacity, travel
times, or patient outcomes. Similarly, differences between observed and
model-predicted facility counts represent deviations from existing
infrastructure distribution patterns rather than definitive measures of
unmet healthcare demand. Therefore, this project focuses on identifying
patterns of healthcare infrastructure inequality and evaluating the
usefulness of statistical and predictive modeling as preliminary
decision-support tools, rather than establishing causal relationships or
prescribing specific healthcare resource allocations.

## 1.6 Data Science Approach

This project follows the Cross-Industry Standard Process for Data Mining
(CRISP-DM), progressing through business understanding, data
understanding, data preparation, modeling, evaluation, and deployment.
Exploratory data analysis is used to investigate patterns in healthcare
provision, while statistical learning models are developed to evaluate
the predictive relationships between demographic characteristics and
healthcare facility availability.

# 2. Data Understanding

## 2.1 Data Sources

This project combines two primary sources of secondary data published by
Tanzanian government institutions.

### Healthcare Facility Distribution Data

The healthcare facility datasets were produced by Tanzania’s Ministry of
Health and obtained through the openAFRICA data repository. The datasets
contain council-level information on the distribution of healthcare
facilities between 2012 and 2014.

Healthcare facilities are classified according to three facility types:
dispensaries, health centres, and hospitals. Each facility type is
further categorized by ownership, including government, faith-based
organizations, parastatal organizations, and private providers.

These datasets allow for comparisons of healthcare infrastructure across
administrative areas, facility classifications, ownership categories,
and years.

Source: [Distribution of Health Facilities by
Location](https://open.africa/en/dataset/mgawanyo-wa-vituo-vya-kutolea-huduma-za-afya-kwa-eneo)

### Population and Housing Census Data

Demographic information was obtained from Tanzania’s 2012 Population and
Housing Census, published by the National Bureau of Statistics and the
Office of the Chief Government Statistician in March 2013.

The census provides population statistics at multiple administrative
levels, including regions, district councils, and wards. Relevant
variables include total population, male and female population, average
household size, and sex ratio.

Council-level population data are necessary for calculating healthcare
facility availability relative to population size. Combining healthcare
facility statistics with demographic information allows the analysis to
move beyond absolute facility counts and examine geographic inequalities
in healthcare provision.

Source: [2012 Population and Housing Census General
Report](https://www.nbs.go.tz/nbs/takwimu/census2012/Census_General_Report.zip)

## Automatic Data Acquisition

To ensure that this tutorial is reproducible and self-contained, the
data acquisition process has been automated. The original healthcare
facility datasets for 2012, 2013, and 2014 are archived within the
project’s GitHub repository because the original government download
links were inaccessible during the development of this tutorial. The
2012 Population and Housing Census is downloaded directly from
Tanzania’s National Bureau of Statistics. The code creates the necessary
project directories, checks whether the required datasets already exist,
downloads any missing files, and verifies their availability before
proceeding with data preprocessing. This approach allows users to
reproduce the analysis without manually downloading or uploading the
datasets.

``` r
# Create the directories required for the project
dir.create("data/raw", recursive = TRUE, showWarnings = FALSE)
dir.create("data/clean", recursive = TRUE, showWarnings = FALSE)
dir.create("data/processed", recursive = TRUE, showWarnings = FALSE)
dir.create("figures", showWarnings = FALSE)
dir.create("models", showWarnings = FALSE)

# GitHub repository containing archived healthcare datasets
github_base <- paste0(
  "https://raw.githubusercontent.com/",
  "l-anathan/",
  "DS201-Tanzania-Healthcare-Inequalities/",
  "main/data/raw/"
)

# Identify the required healthcare datasets
health_files <- paste0(
  "health_facilities_",
  2012:2014,
  ".csv"
)

# Automatically download healthcare datasets if missing
for (file in health_files) {
  destination <- file.path("data/raw", file)

  if (!file.exists(destination)) {
    download.file(
      url = paste0(github_base, file),
      destfile = destination,
      mode = "wb"
    )
  }
}

# Download the 2012 Population and Housing Census
census_url <- paste0(
  "https://www.nbs.go.tz/nbs/takwimu/",
  "census2012/Census_General_Report.zip"
)

census_file <- "data/raw/Census General Report.pdf"

if (!file.exists(census_file)) {
  temp_zip <- tempfile(fileext = ".zip")

  download.file(
    census_url,
    destfile = temp_zip,
    mode = "wb"
  )

  unzip(temp_zip, exdir = "data/raw")

  unlink(temp_zip)
}

# Verify that all required raw data files are available
required_files <- c(
  file.path("data/raw", health_files),
  census_file
)

stopifnot(all(file.exists(required_files)))

data.frame(
  File = required_files,
  Available = file.exists(required_files)
)
```

    ##                                  File Available
    ## 1 data/raw/health_facilities_2012.csv      TRUE
    ## 2 data/raw/health_facilities_2013.csv      TRUE
    ## 3 data/raw/health_facilities_2014.csv      TRUE
    ## 4  data/raw/Census General Report.pdf      TRUE

## 2.2 Unit of Observation

The primary unit of observation is the administrative council. For the
historical healthcare facility analysis, each observation represents a
council in a particular year between 2012 and 2014.

Because the demographic data originate from the 2012 census, the primary
predictive modeling analysis will focus on healthcare facility
availability in 2012. Healthcare facility data from 2013 and 2014 will
be used to examine supplementary historical patterns.

This distinction prevents the inappropriate use of 2012 population
figures as contemporaneous population estimates for subsequent years.

``` r
dir.create("data/raw", recursive = TRUE,
           showWarnings = FALSE)

dir.create("data/clean", recursive = TRUE,
           showWarnings = FALSE)

dir.create("figures", showWarnings = FALSE)

dir.create("models", showWarnings = FALSE)

list.files("data/raw")
```

    ## [1] "Census General Report.pdf"  "health_facilities_2012.csv"
    ## [3] "health_facilities_2013.csv" "health_facilities_2014.csv"

## 2.3 Importing the Healthcare Facility Data

``` r
# Import the three annual healthcare facility datasets

health_2012 <- read_csv(
  "data/raw/health_facilities_2012.csv"
)

health_2013 <- read_csv(
  "data/raw/health_facilities_2013.csv"
)

health_2014 <- read_csv(
  "data/raw/health_facilities_2014.csv"
)

# Display the dimensions of each dataset

dim(health_2012)
```

    ## [1] 135  14

``` r
dim(health_2013)
```

    ## [1] 158  14

``` r
dim(health_2014)
```

    ## [1] 163  14

``` r
# Examine variable names and data types

glimpse(health_2012)
```

    ## Rows: 135
    ## Columns: 14
    ## $ `_id`                                      <dbl> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,…
    ## $ Council                                    <chr> "Arusha MC", "Arusha DC", "Kar…
    ## $ `Dispensary Government`                    <dbl> 32, 2, 20, 17, 25, 19, 13, 34,…
    ## $ `Dispensary  Faith Based Organizations`    <dbl> 7, 2, 7, 2, 9, 2, 3, 7, 10, 29…
    ## $ `Dispensay Parastatal`                     <dbl> 2, 0, 1, 0, 2, 3, 1, 2, 9, 10,…
    ## $ `Dispensary Private`                       <dbl> 8, 44, 10, 0, 8, 1, 0, 77, 115…
    ## $ `Health Centre  Government`                <dbl> 5, 6, 3, 2, 6, 1, 3, 1, 2, 2, …
    ## $ `Health Centre  Faith Based Organizations` <dbl> 1, 0, 4, 1, 2, 1, 0, 0, 7, 5, …
    ## $ `Health Centre  Parastatal`                <dbl> 0, 0, 0, 0, 0, 0, 0, 4, 1, 1, …
    ## $ `Health Centre  Private`                   <dbl> 0, 7, 0, 0, 0, 0, 0, 4, 12, 9,…
    ## $ `Hospital Government`                      <dbl> 0, 1, 0, 0, 1, 1, 0, 3, 3, 2, …
    ## $ `Hospital Faith Based Organizations`       <dbl> 1, 2, 1, 0, 1, 0, 2, 0, 2, 2, …
    ## $ `Hospital Parastatal`                      <dbl> 0, 2, 0, 0, 0, 0, 0, 1, 2, 2, …
    ## $ `Hospital Private`                         <dbl> 0, 0, 0, 0, 0, 0, 0, 2, 6, 15,…

``` r
glimpse(health_2013)
```

    ## Rows: 158
    ## Columns: 14
    ## $ `_id`                                      <dbl> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,…
    ## $ Council                                    <chr> "Arusha MC", "Arusha DC", "Kar…
    ## $ `Dispensary Government`                    <dbl> 6, 29, 24, 18, 26, 22, 14, 31,…
    ## $ `Dispensary  Faith Based Organizations`    <dbl> 10, 10, 7, 2, 11, 2, 3, 2, 2, …
    ## $ `Dispensay Parastatal`                     <dbl> 0, 2, 1, 0, 3, 3, 1, 0, 0, 2, …
    ## $ `Dispensary Private`                       <dbl> 45, 4, 8, 0, 11, 1, 0, 0, 0, 1…
    ## $ `Health Centre  Government`                <dbl> 6, 4, 5, 2, 6, 1, 4, 6, 5, 2, …
    ## $ `Health Centre  Faith Based Organizations` <dbl> 0, 0, 4, 1, 2, 1, 1, 0, 0, 2, …
    ## $ `Health Centre  Parastatal`                <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …
    ## $ `Health Centre  Private`                   <dbl> 6, 1, 1, 0, 0, 0, 0, 0, 0, 0, …
    ## $ `Hospital Government`                      <dbl> 1, 1, 0, 0, 1, 1, 0, 0, 0, 1, …
    ## $ `Hospital Faith Based Organizations`       <dbl> 3, 1, 1, 0, 1, 0, 2, 0, 1, 0, …
    ## $ `Hospital Parastatal`                      <dbl> 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, …
    ## $ `Hospital Private`                         <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …

``` r
glimpse(health_2014)
```

    ## Rows: 163
    ## Columns: 14
    ## $ `_id`                                     <dbl> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, …
    ## $ Column                                    <chr> "Arusha CC", "Arusha DC", "Kara…
    ## $ `Dispensary Government`                   <dbl> 10, 31, 21, 19, 29, 27, 20, 41,…
    ## $ `Dispensary Faith Based Organizations`    <dbl> 12, 7, 10, 1, 11, 3, 2, 12, 8, …
    ## $ `Dispensary Parastatal`                   <dbl> 0, 0, 2, 0, 2, 2, 1, 0, 8, 5, 0…
    ## $ `Dispensary Private`                      <dbl> 46, 12, 8, 0, 11, 1, 0, 73, 103…
    ## $ `Health Centre Government`                <dbl> 7, 4, 6, 2, 4, 1, 3, 1, 2, 1, 6…
    ## $ `Health Centre Faith Based Organizations` <dbl> 1, 0, 3, 1, 1, 1, 0, 4, 5, 0, 0…
    ## $ `Health Centre Parastatal`                <dbl> 0, 0, 0, 0, 0, 0, 0, 1, 0, 3, 0…
    ## $ `Health Centre Private`                   <dbl> 9, 1, 1, 0, 0, 0, 1, 5, 10, 6, …
    ## $ `Hospital Government`                     <dbl> 2, 1, 0, 1, 1, 1, 2, 3, 5, 3, 0…
    ## $ `Hospital Faith Based Organizations`      <dbl> 3, 0, 1, 0, 1, 0, 0, 1, 2, 0, 0…
    ## $ `Hospital Parastatal`                     <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0…
    ## $ `Hospital Private`                        <dbl> 0, 1, 0, 0, 0, 0, 0, 12, 6, 2, …

``` r
# Display the first six observations

head(health_2012)
```

    ## # A tibble: 6 × 14
    ##   `_id` Council    `Dispensary Government` `Dispensary  Faith Based Organizations`
    ##   <dbl> <chr>                        <dbl>                                   <dbl>
    ## 1     1 Arusha MC                       32                                       7
    ## 2     2 Arusha DC                        2                                       2
    ## 3     3 Karatu DC                       20                                       7
    ## 4     4 Longido DC                      17                                       2
    ## 5     5 Meru DC                         25                                       9
    ## 6     6 Monduli DC                      19                                       2
    ## # ℹ 10 more variables: `Dispensay Parastatal` <dbl>, `Dispensary Private` <dbl>,
    ## #   `Health Centre  Government` <dbl>,
    ## #   `Health Centre  Faith Based Organizations` <dbl>,
    ## #   `Health Centre  Parastatal` <dbl>, `Health Centre  Private` <dbl>,
    ## #   `Hospital Government` <dbl>, `Hospital Faith Based Organizations` <dbl>,
    ## #   `Hospital Parastatal` <dbl>, `Hospital Private` <dbl>

``` r
head(health_2013)
```

    ## # A tibble: 6 × 14
    ##   `_id` Council    `Dispensary Government` `Dispensary  Faith Based Organizations`
    ##   <dbl> <chr>                        <dbl>                                   <dbl>
    ## 1     1 Arusha MC                        6                                      10
    ## 2     2 Arusha DC                       29                                      10
    ## 3     3 Karatu DC                       24                                       7
    ## 4     4 Longido DC                      18                                       2
    ## 5     5 Meru DC                         26                                      11
    ## 6     6 Monduli DC                      22                                       2
    ## # ℹ 10 more variables: `Dispensay Parastatal` <dbl>, `Dispensary Private` <dbl>,
    ## #   `Health Centre  Government` <dbl>,
    ## #   `Health Centre  Faith Based Organizations` <dbl>,
    ## #   `Health Centre  Parastatal` <dbl>, `Health Centre  Private` <dbl>,
    ## #   `Hospital Government` <dbl>, `Hospital Faith Based Organizations` <dbl>,
    ## #   `Hospital Parastatal` <dbl>, `Hospital Private` <dbl>

``` r
head(health_2014)
```

    ## # A tibble: 6 × 14
    ##   `_id` Column Dispensary Governmen…¹ Dispensary Faith Bas…² Dispensary Parastata…³
    ##   <dbl> <chr>                   <dbl>                  <dbl>                  <dbl>
    ## 1     1 Arush…                     10                     12                      0
    ## 2     2 Arush…                     31                      7                      0
    ## 3     3 Karat…                     21                     10                      2
    ## 4     4 Longi…                     19                      1                      0
    ## 5     5 Meru …                     29                     11                      2
    ## 6     6 Mondu…                     27                      3                      2
    ## # ℹ abbreviated names: ¹​`Dispensary Government`,
    ## #   ²​`Dispensary Faith Based Organizations`, ³​`Dispensary Parastatal`
    ## # ℹ 9 more variables: `Dispensary Private` <dbl>,
    ## #   `Health Centre Government` <dbl>,
    ## #   `Health Centre Faith Based Organizations` <dbl>,
    ## #   `Health Centre Parastatal` <dbl>, `Health Centre Private` <dbl>,
    ## #   `Hospital Government` <dbl>, `Hospital Faith Based Organizations` <dbl>, …

``` r
# Compare variable names across datasets

names(health_2012)
```

    ##  [1] "_id"                                     
    ##  [2] "Council"                                 
    ##  [3] "Dispensary Government"                   
    ##  [4] "Dispensary  Faith Based Organizations"   
    ##  [5] "Dispensay Parastatal"                    
    ##  [6] "Dispensary Private"                      
    ##  [7] "Health Centre  Government"               
    ##  [8] "Health Centre  Faith Based Organizations"
    ##  [9] "Health Centre  Parastatal"               
    ## [10] "Health Centre  Private"                  
    ## [11] "Hospital Government"                     
    ## [12] "Hospital Faith Based Organizations"      
    ## [13] "Hospital Parastatal"                     
    ## [14] "Hospital Private"

``` r
names(health_2013)
```

    ##  [1] "_id"                                     
    ##  [2] "Council"                                 
    ##  [3] "Dispensary Government"                   
    ##  [4] "Dispensary  Faith Based Organizations"   
    ##  [5] "Dispensay Parastatal"                    
    ##  [6] "Dispensary Private"                      
    ##  [7] "Health Centre  Government"               
    ##  [8] "Health Centre  Faith Based Organizations"
    ##  [9] "Health Centre  Parastatal"               
    ## [10] "Health Centre  Private"                  
    ## [11] "Hospital Government"                     
    ## [12] "Hospital Faith Based Organizations"      
    ## [13] "Hospital Parastatal"                     
    ## [14] "Hospital Private"

``` r
names(health_2014)
```

    ##  [1] "_id"                                    
    ##  [2] "Column"                                 
    ##  [3] "Dispensary Government"                  
    ##  [4] "Dispensary Faith Based Organizations"   
    ##  [5] "Dispensary Parastatal"                  
    ##  [6] "Dispensary Private"                     
    ##  [7] "Health Centre Government"               
    ##  [8] "Health Centre Faith Based Organizations"
    ##  [9] "Health Centre Parastatal"               
    ## [10] "Health Centre Private"                  
    ## [11] "Hospital Government"                    
    ## [12] "Hospital Faith Based Organizations"     
    ## [13] "Hospital Parastatal"                    
    ## [14] "Hospital Private"

``` r
dataset_summary <- tibble(
  Year = c(2012, 2013, 2014),
  Observations = c(
    nrow(health_2012),
    nrow(health_2013),
    nrow(health_2014)
  ),
  Variables = c(
    ncol(health_2012),
    ncol(health_2013),
    ncol(health_2014)
  ),
  Missing_Values = c(
    sum(is.na(health_2012)),
    sum(is.na(health_2013)),
    sum(is.na(health_2014))
  )
)

kable(
  dataset_summary,
  caption = "Initial Summary of Healthcare Facility Datasets"
)
```

| Year | Observations | Variables | Missing_Values |
|-----:|-------------:|----------:|---------------:|
| 2012 |          135 |        14 |             13 |
| 2013 |          158 |        14 |              2 |
| 2014 |          163 |        14 |              3 |

Initial Summary of Healthcare Facility Datasets

## 2.4 Healthcare Facility Data Dictionary

The healthcare facility datasets contain an administrative identifier, a
council name, and twelve numerical variables representing healthcare
facility counts. The council name is measured on a nominal scale, while
facility counts are measured on a ratio scale because they have a
meaningful zero and permit meaningful comparisons of magnitude.

| Variable | Description | Measurement Scale |
|----|----|----|
| id | Administrative row identifier | Nominal |
| council | Name of administrative council | Nominal |
| dispensary_government | Government-owned dispensaries | Ratio |
| dispensary_faith_based_organizations | Faith-based dispensaries | Ratio |
| dispensary_parastatal | Parastatal dispensaries | Ratio |
| dispensary_private | Privately owned dispensaries | Ratio |
| health_centre_government | Government-owned health centres | Ratio |
| health_centre_faith_based_organizations | Faith-based health centres | Ratio |
| health_centre_parastatal | Parastatal health centres | Ratio |
| health_centre_private | Privately owned health centres | Ratio |
| hospital_government | Government-owned hospitals | Ratio |
| hospital_faith_based_organizations | Faith-based hospitals | Ratio |
| hospital_parastatal | Parastatal hospitals | Ratio |
| hospital_private | Privately owned hospitals | Ratio |
| year | Year of observation, added during preparation | Interval |

Although the original datasets contain a numerical row identifier, this
variable does not represent a measurable quantity and will not be used
as a predictive variable.

# 3. Data Preparation

## 3.1 Standardizing Healthcare Facility Variables

``` r
# Standardize column names and correct inconsistencies

clean_health_names <- function(df) {

  df <- df %>%
    clean_names()

  names(df) <- str_replace(
    names(df),
    "^column$",
    "council"
  )

  names(df) <- str_replace_all(
    names(df),
    "dispensay",
    "dispensary"
  )

  return(df)
}

health_2012_clean <- clean_health_names(health_2012)
health_2013_clean <- clean_health_names(health_2013)
health_2014_clean <- clean_health_names(health_2014)

# Verify that all column names match

names(health_2012_clean)
```

    ##  [1] "id"                                     
    ##  [2] "council"                                
    ##  [3] "dispensary_government"                  
    ##  [4] "dispensary_faith_based_organizations"   
    ##  [5] "dispensary_parastatal"                  
    ##  [6] "dispensary_private"                     
    ##  [7] "health_centre_government"               
    ##  [8] "health_centre_faith_based_organizations"
    ##  [9] "health_centre_parastatal"               
    ## [10] "health_centre_private"                  
    ## [11] "hospital_government"                    
    ## [12] "hospital_faith_based_organizations"     
    ## [13] "hospital_parastatal"                    
    ## [14] "hospital_private"

``` r
identical(
  names(health_2012_clean),
  names(health_2013_clean)
)
```

    ## [1] TRUE

``` r
identical(
  names(health_2012_clean),
  names(health_2014_clean)
)
```

    ## [1] TRUE

The original healthcare facility datasets contained inconsistencies in
variable naming, including differences in capitalization, spacing, and
spelling. The column names were standardized using the janitor package,
and inconsistent council and dispensary variable names were corrected.
This procedure ensures that equivalent variables are correctly aligned
when the annual datasets are combined.

``` r
# Identify rows without valid council names

health_2012_clean %>%
  filter(is.na(council) | str_trim(council) == "")
```

    ## # A tibble: 3 × 14
    ##      id council dispensary_government dispensary_faith_base…¹ dispensary_parastatal
    ##   <dbl> <chr>                   <dbl>                   <dbl>                 <dbl>
    ## 1   133 <NA>                     4029                     617                   205
    ## 2   134 <NA>                     4029                     617                   205
    ## 3   135 <NA>                       NA                      NA                    NA
    ## # ℹ abbreviated name: ¹​dispensary_faith_based_organizations
    ## # ℹ 9 more variables: dispensary_private <dbl>, health_centre_government <dbl>,
    ## #   health_centre_faith_based_organizations <dbl>, health_centre_parastatal <dbl>,
    ## #   health_centre_private <dbl>, hospital_government <dbl>,
    ## #   hospital_faith_based_organizations <dbl>, hospital_parastatal <dbl>,
    ## #   hospital_private <dbl>

``` r
# Remove unnamed summary rows from all datasets

remove_summary_rows <- function(df) {

  df %>%
    filter(
      !is.na(council),
      str_trim(council) != ""
    )
}

health_2012_clean <- remove_summary_rows(
  health_2012_clean
)

health_2013_clean <- remove_summary_rows(
  health_2013_clean
)

health_2014_clean <- remove_summary_rows(
  health_2014_clean
)

# Check updated dimensions

dim(health_2012_clean)
```

    ## [1] 132  14

``` r
dim(health_2013_clean)
```

    ## [1] 158  14

``` r
dim(health_2014_clean)
```

    ## [1] 163  14

The initial inspection identified aggregate summary rows that did not
represent individual administrative councils. These observations were
removed to ensure consistency in the unit of analysis and prevent the
double-counting of healthcare facilities.

``` r
# Add the observation year to each dataset

health_2012_clean <- health_2012_clean %>%
  mutate(year = 2012)

health_2013_clean <- health_2013_clean %>%
  mutate(year = 2013)

health_2014_clean <- health_2014_clean %>%
  mutate(year = 2014)

# Combine the annual datasets

health_combined <- bind_rows(
  health_2012_clean,
  health_2013_clean,
  health_2014_clean
)

# Inspect the combined dataset

dim(health_combined)
```

    ## [1] 453  15

``` r
glimpse(health_combined)
```

    ## Rows: 453
    ## Columns: 15
    ## $ id                                      <dbl> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11…
    ## $ council                                 <chr> "Arusha MC", "Arusha DC", "Karatu…
    ## $ dispensary_government                   <dbl> 32, 2, 20, 17, 25, 19, 13, 34, 30…
    ## $ dispensary_faith_based_organizations    <dbl> 7, 2, 7, 2, 9, 2, 3, 7, 10, 29, 1…
    ## $ dispensary_parastatal                   <dbl> 2, 0, 1, 0, 2, 3, 1, 2, 9, 10, 0,…
    ## $ dispensary_private                      <dbl> 8, 44, 10, 0, 8, 1, 0, 77, 115, 1…
    ## $ health_centre_government                <dbl> 5, 6, 3, 2, 6, 1, 3, 1, 2, 2, 7, …
    ## $ health_centre_faith_based_organizations <dbl> 1, 0, 4, 1, 2, 1, 0, 0, 7, 5, 0, …
    ## $ health_centre_parastatal                <dbl> 0, 0, 0, 0, 0, 0, 0, 4, 1, 1, 0, …
    ## $ health_centre_private                   <dbl> 0, 7, 0, 0, 0, 0, 0, 4, 12, 9, 0,…
    ## $ hospital_government                     <dbl> 0, 1, 0, 0, 1, 1, 0, 3, 3, 2, 1, …
    ## $ hospital_faith_based_organizations      <dbl> 1, 2, 1, 0, 1, 0, 2, 0, 2, 2, 0, …
    ## $ hospital_parastatal                     <dbl> 0, 2, 0, 0, 0, 0, 0, 1, 2, 2, 0, …
    ## $ hospital_private                        <dbl> 0, 0, 0, 0, 0, 0, 0, 2, 6, 15, 0,…
    ## $ year                                    <dbl> 2012, 2012, 2012, 2012, 2012, 201…

``` r
health_combined %>%
  count(year)
```

    ## # A tibble: 3 × 2
    ##    year     n
    ##   <dbl> <int>
    ## 1  2012   132
    ## 2  2013   158
    ## 3  2014   163

``` r
# Count missing values for each variable

missing_summary <- tibble(
  Variable = names(health_combined),
  Missing_Count = colSums(is.na(health_combined)),
  Missing_Percentage = round(
    colMeans(is.na(health_combined)) * 100,
    2
  )
) %>%
  arrange(desc(Missing_Count))

kable(
  missing_summary,
  caption = "Missing Values in the Combined Dataset"
)
```

| Variable                                | Missing_Count | Missing_Percentage |
|:----------------------------------------|--------------:|-------------------:|
| dispensary_parastatal                   |             2 |               0.44 |
| dispensary_faith_based_organizations    |             1 |               0.22 |
| dispensary_private                      |             1 |               0.22 |
| hospital_parastatal                     |             1 |               0.22 |
| hospital_private                        |             1 |               0.22 |
| id                                      |             0 |               0.00 |
| council                                 |             0 |               0.00 |
| dispensary_government                   |             0 |               0.00 |
| health_centre_government                |             0 |               0.00 |
| health_centre_faith_based_organizations |             0 |               0.00 |
| health_centre_parastatal                |             0 |               0.00 |
| health_centre_private                   |             0 |               0.00 |
| hospital_government                     |             0 |               0.00 |
| hospital_faith_based_organizations      |             0 |               0.00 |
| year                                    |             0 |               0.00 |

Missing Values in the Combined Dataset

``` r
# Visualize missing values

naniar::vis_miss(health_combined) +
  labs(
    title = "Missing Data in Healthcare Facility Records"
  )
```

![](README_files/figure-gfm/missing-values-1.png)<!-- -->

``` r
health_combined %>%
  filter(if_any(everything(), is.na))
```

    ## # A tibble: 5 × 15
    ##      id council  dispensary_government dispensary_faith_bas…¹ dispensary_parastatal
    ##   <dbl> <chr>                    <dbl>                  <dbl>                 <dbl>
    ## 1    32 Chato DC                    14                      2                    NA
    ## 2    93 Tandahi…                    29                      0                     0
    ## 3   104 Njombe …                    20                      4                     1
    ## 4   134 Ushetu …                    18                      1                     0
    ## 5   150 Sikonge…                    24                     NA                    NA
    ## # ℹ abbreviated name: ¹​dispensary_faith_based_organizations
    ## # ℹ 10 more variables: dispensary_private <dbl>, health_centre_government <dbl>,
    ## #   health_centre_faith_based_organizations <dbl>, health_centre_parastatal <dbl>,
    ## #   health_centre_private <dbl>, hospital_government <dbl>,
    ## #   hospital_faith_based_organizations <dbl>, hospital_parastatal <dbl>,
    ## #   hospital_private <dbl>, year <dbl>

### Missing Data Assessment

The combined healthcare facility dataset contains 453 council-year
observations and 15 variables, representing a total of 6,795 data
entries. The missing-value analysis identified only six missing entries
across five variables, corresponding to approximately 0.09% of the
entire dataset. As illustrated by the missing-data visualization, the
dataset demonstrates a high level of completeness, with more than 99.9%
of all entries containing recorded values.

The variable with the highest proportion of missing values was
parastatal dispensaries (0.44%), followed by faith-based dispensaries,
private dispensaries, parastatal hospitals, and private hospitals, each
containing approximately 0.22% missing values. Further investigation
identified five affected council-year observations: Chato in 2012,
Tandahimba and Njombe in 2013, and Ushetu and Sikonge in 2014. All
remaining variables, including council identifiers and observation
years, contained complete information.

Given the exceptionally low proportion of missing observations,
complete-case deletion was selected for analyses requiring complete
healthcare facility counts. Replacing missing values with zeros would
risk incorrectly assuming that unreported healthcare facilities do not
exist, while mean or median imputation could introduce artificial
facility counts that do not accurately reflect local healthcare
infrastructure. Removing the five affected observations retains
approximately 98.90% of the original council-year records and ensures
that subsequent facility totals and ownership proportions are calculated
using complete reported counts. Furthermore, only one excluded
observation belongs to 2012, limiting the loss of data for the primary
predictive modeling analysis. Nevertheless, the possibility that
missingness is associated with particular council characteristics cannot
be entirely ruled out.

### Treatment of Missing Values

``` r
# Preserve the original combined dataset

health_combined_original <- health_combined

# Save observations containing missing values

excluded_observations <- health_combined %>%
  filter(if_any(everything(), is.na))

# Record the original number of observations

original_n <- nrow(health_combined)

# Remove incomplete observations

health_combined <- health_combined %>%
  filter(if_all(everything(), ~ !is.na(.x)))

# Summarize the impact of missing-value treatment

missing_treatment_summary <- tibble(
  Original_Observations = original_n,
  Removed_Observations = original_n - nrow(health_combined),
  Remaining_Observations = nrow(health_combined),
  Percentage_Retained = round(
    nrow(health_combined) / original_n * 100, 2
  )
)

kable(
  missing_treatment_summary,
  caption = "Summary of Missing Data Treatment"
)
```

| Original_Observations | Removed_Observations | Remaining_Observations | Percentage_Retained |
|---:|---:|---:|---:|
| 453 | 5 | 448 | 98.9 |

Summary of Missing Data Treatment

``` r
# Confirm that no missing values remain

sum(is.na(health_combined))
```

    ## [1] 0

``` r
# Check the updated dataset dimensions

dim(health_combined)
```

    ## [1] 448  15

``` r
# Check observations remaining in each year

health_combined %>%
  count(year) %>%
  kable(
    caption = "Council-Year Observations After Missing Data Treatment"
  )
```

| year |   n |
|-----:|----:|
| 2012 | 131 |
| 2013 | 156 |
| 2014 | 161 |

Council-Year Observations After Missing Data Treatment

``` r
write_csv(
  excluded_observations,
  "data/clean/excluded_missing_observations.csv"
)
```

### Checking for Invalid Facility Counts

``` r
# Identify all facility count variables

facility_columns <- names(health_combined)[
  str_detect(
    names(health_combined),
    "^(dispensary|health_centre|hospital)_"
  )
]

# Check for negative values

health_combined %>%
  summarise(
    across(
      all_of(facility_columns),
      ~ sum(.x < 0, na.rm = TRUE)
    )
  ) %>%
  kable(caption = "Negative Facility Counts")
```

| dispensary_government | dispensary_faith_based_organizations | dispensary_parastatal | dispensary_private | health_centre_government | health_centre_faith_based_organizations | health_centre_parastatal | health_centre_private | hospital_government | hospital_faith_based_organizations | hospital_parastatal | hospital_private |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Negative Facility Counts

``` r
# Check for non-integer values

health_combined %>%
  summarise(
    across(
      all_of(facility_columns),
      ~ sum(.x %% 1 != 0, na.rm = TRUE)
    )
  ) %>%
  kable(caption = "Non-Integer Facility Counts")
```

| dispensary_government | dispensary_faith_based_organizations | dispensary_parastatal | dispensary_private | health_centre_government | health_centre_faith_based_organizations | health_centre_parastatal | health_centre_private | hospital_government | hospital_faith_based_organizations | hospital_parastatal | hospital_private |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Non-Integer Facility Counts

Following the treatment of missing values, the healthcare facility
dataset was assessed for invalid numerical entries. Because healthcare
facility counts represent discrete quantities measured on a ratio scale,
all recorded values should be nonnegative whole numbers. The validation
procedure identified no negative or non-integer facility counts across
the twelve healthcare facility variables. Consequently, no additional
observations were removed at this stage, and the dataset was considered
suitable for subsequent feature engineering.

``` r
health_combined <- health_combined %>%
  mutate(

    # Facility totals by type

    total_dispensaries = rowSums(
      pick(starts_with("dispensary_"))
    ),

    total_health_centres = rowSums(
      pick(starts_with("health_centre_"))
    ),

    total_hospitals = rowSums(
      pick(starts_with("hospital_"))
    ),

    # Total healthcare facilities

    total_facilities =
      total_dispensaries +
      total_health_centres +
      total_hospitals,

    # Facility totals by ownership

    government_facilities =
      dispensary_government +
      health_centre_government +
      hospital_government,

    private_facilities =
      dispensary_private +
      health_centre_private +
      hospital_private,

    faith_based_facilities =
      dispensary_faith_based_organizations +
      health_centre_faith_based_organizations +
      hospital_faith_based_organizations,

    parastatal_facilities =
      dispensary_parastatal +
      health_centre_parastatal +
      hospital_parastatal,

    # Ownership proportions

    government_share = if_else(
      total_facilities > 0,
      government_facilities / total_facilities * 100,
      NA_real_
    ),

    private_share = if_else(
      total_facilities > 0,
      private_facilities / total_facilities * 100,
      NA_real_
    ),

    faith_based_share = if_else(
      total_facilities > 0,
      faith_based_facilities / total_facilities * 100,
      NA_real_
    ),

    hospital_share = if_else(
      total_facilities > 0,
      total_hospitals / total_facilities * 100,
      NA_real_
    )
  )

glimpse(health_combined)
```

    ## Rows: 448
    ## Columns: 27
    ## $ id                                      <dbl> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11…
    ## $ council                                 <chr> "Arusha MC", "Arusha DC", "Karatu…
    ## $ dispensary_government                   <dbl> 32, 2, 20, 17, 25, 19, 13, 34, 30…
    ## $ dispensary_faith_based_organizations    <dbl> 7, 2, 7, 2, 9, 2, 3, 7, 10, 29, 1…
    ## $ dispensary_parastatal                   <dbl> 2, 0, 1, 0, 2, 3, 1, 2, 9, 10, 0,…
    ## $ dispensary_private                      <dbl> 8, 44, 10, 0, 8, 1, 0, 77, 115, 1…
    ## $ health_centre_government                <dbl> 5, 6, 3, 2, 6, 1, 3, 1, 2, 2, 7, …
    ## $ health_centre_faith_based_organizations <dbl> 1, 0, 4, 1, 2, 1, 0, 0, 7, 5, 0, …
    ## $ health_centre_parastatal                <dbl> 0, 0, 0, 0, 0, 0, 0, 4, 1, 1, 0, …
    ## $ health_centre_private                   <dbl> 0, 7, 0, 0, 0, 0, 0, 4, 12, 9, 0,…
    ## $ hospital_government                     <dbl> 0, 1, 0, 0, 1, 1, 0, 3, 3, 2, 1, …
    ## $ hospital_faith_based_organizations      <dbl> 1, 2, 1, 0, 1, 0, 2, 0, 2, 2, 0, …
    ## $ hospital_parastatal                     <dbl> 0, 2, 0, 0, 0, 0, 0, 1, 2, 2, 0, …
    ## $ hospital_private                        <dbl> 0, 0, 0, 0, 0, 0, 0, 2, 6, 15, 0,…
    ## $ year                                    <dbl> 2012, 2012, 2012, 2012, 2012, 201…
    ## $ total_dispensaries                      <dbl> 49, 48, 38, 19, 44, 25, 17, 120, …
    ## $ total_health_centres                    <dbl> 6, 13, 7, 3, 8, 2, 3, 9, 22, 17, …
    ## $ total_hospitals                         <dbl> 1, 5, 1, 0, 2, 1, 2, 6, 13, 21, 1…
    ## $ total_facilities                        <dbl> 56, 66, 46, 22, 54, 28, 22, 135, …
    ## $ government_facilities                   <dbl> 37, 9, 23, 19, 32, 21, 16, 38, 35…
    ## $ private_facilities                      <dbl> 8, 51, 10, 0, 8, 1, 0, 83, 133, 1…
    ## $ faith_based_facilities                  <dbl> 9, 4, 12, 3, 12, 3, 5, 7, 19, 36,…
    ## $ parastatal_facilities                   <dbl> 2, 2, 1, 0, 2, 3, 1, 7, 12, 13, 0…
    ## $ government_share                        <dbl> 66.07143, 13.63636, 50.00000, 86.…
    ## $ private_share                           <dbl> 14.285714, 77.272727, 21.739130, …
    ## $ faith_based_share                       <dbl> 16.071429, 6.060606, 26.086957, 1…
    ## $ hospital_share                          <dbl> 1.785714, 7.575758, 2.173913, 0.0…

## 3.2 Feature Engineering

Feature engineering was performed to transform the original healthcare
facility counts into more analytically meaningful variables. Facility
counts were aggregated across ownership categories to calculate the
total number of dispensaries, health centres, hospitals, and healthcare
facilities in each council.

Additional variables were created to measure the distribution of
healthcare facilities across government, private, faith-based, and
parastatal ownership categories. Ownership percentages were calculated
relative to the total number of healthcare facilities within each
council.

These derived variables allow for comparisons of both the quantity and
composition of healthcare infrastructure across administrative areas.
They also provide insight into the relative importance of public and
non-governmental healthcare providers.

Furthermore, variables that directly determine total healthcare facility
counts will not be used as predictors of that same outcome, as doing so
would introduce target leakage.

The healthcare files use abbreviated council names, whereas the census
uses full administrative names. To avoid any issues in coding with the
different names, I will create a function that standardizes both naming
conventions.

``` r
standardize_council <- function(x) {

  x %>%
    str_to_lower() %>%
    str_squish() %>%
    str_replace_all("district council", "dc") %>%
    str_replace_all("municipal council", "mc") %>%
    str_replace_all("town council", "tc") %>%
    str_replace_all("city council", "cc") %>%
    str_replace(
      "(?<=\\S)(dc|mc|tc|cc)$",
      " \\1"
    ) %>%
    str_squish()
}

health_combined <- health_combined %>%
  mutate(
    council_key = standardize_council(council)
  )

health_combined %>%
  select(council, council_key, year) %>%
  head(20) %>%
  kable()
```

| council       | council_key   | year |
|:--------------|:--------------|-----:|
| Arusha MC     | arusha mc     | 2012 |
| Arusha DC     | arusha dc     | 2012 |
| Karatu DC     | karatu dc     | 2012 |
| Longido DC    | longido dc    | 2012 |
| Meru DC       | meru dc       | 2012 |
| Monduli DC    | monduli dc    | 2012 |
| Ngorongoro DC | ngorongoro dc | 2012 |
| Temeke MC     | temeke mc     | 2012 |
| Ilala MC      | ilala mc      | 2012 |
| Kinondoni MC  | kinondoni mc  | 2012 |
| Kondoa DC     | kondoa dc     | 2012 |
| Kongwa DC     | kongwa dc     | 2012 |
| Chamwino DC   | chamwino dc   | 2012 |
| Mpwapwa DC    | mpwapwa dc    | 2012 |
| Bahi DC       | bahi dc       | 2012 |
| Dodoma MC     | dodoma mc     | 2012 |
| Iringa MC     | iringa mc     | 2012 |
| Iringa DC     | iringa dc     | 2012 |
| Kilolo DC     | kilolo dc     | 2012 |
| Mufindi DC    | mufindi dc    | 2012 |

This resolves formatting differences but does not automatically resolve
changes in council boundaries or administrative classifications.

``` r
health_combined <- health_combined %>%
  mutate(
    council_type = case_when(
      str_detect(council_key, " dc$") ~ "District",
      str_detect(council_key, " mc$") ~ "Municipal",
      str_detect(council_key, " tc$") ~ "Town",
      str_detect(council_key, " cc$") ~ "City",
      TRUE ~ "Other"
    ),

    council_type = factor(council_type)
  )

health_combined %>%
  count(council_type) %>%
  kable(
    caption = "Observations by Council Classification"
  )
```

| council_type |   n |
|:-------------|----:|
| City         |   8 |
| District     | 352 |
| Municipal    |  56 |
| Other        |   3 |
| Town         |  29 |

Observations by Council Classification

Council classification will serve as a categorical explanatory variable
in my regression models. It is an administrative classification, not a
direct measurement of urbanization.

``` r
duplicate_councils <- health_combined %>%
  count(year, council_key) %>%
  filter(n > 1)

kable(duplicate_councils)
```

| year | council_key |   n |
|-----:|:------------|----:|

``` r
write_csv(
  health_combined,
  "data/clean/healthcare_facilities_clean.csv"
)

dim(health_combined)
```

    ## [1] 448  29

## 3.3 Extracting Council-Level Census Data

``` r
census_pdf <- "data/raw/Census General Report.pdf"

file.exists(census_pdf)
```

    ## [1] TRUE

``` r
# Extract text from every page

census_pages <- pdf_text(census_pdf)

# Number of pages

length(census_pages)
```

    ## [1] 264

``` r
# Inspect PDF information

pdf_info(census_pdf)$pages
```

    ## [1] 264

``` r
# Identify regional population tables

regional_pages <- which(
  str_detect(
    census_pages,
    regex(
      "Table\\s+\\d+\\.\\s*0\\s*:",
      ignore_case = TRUE
    )
  ) &
  str_detect(
    census_pages,
    regex(
      "District/Council",
      ignore_case = TRUE
    )
  )
)

# Display identified page numbers

regional_pages
```

    ##  [1]  37  46  55  64  76  85  94  99 107 116 124 131 143 151 160 166 176 183 193
    ## [20] 202 211 219 227 232 239

``` r
length(regional_pages)
```

    ## [1] 25

``` r
# Inspect the first identified regional table

if (length(regional_pages) > 0) {
  cat(census_pages[regional_pages[1]])
}
```

    ## Table 1.0: Population of Dodoma Region by Sex, Average Household Size and Sex Ratio
    ## 
    ##                                           Population (Number)       Average
    ## Serial                                                                        Sex
    ##                  District/Council                                  Household
    ##  No.                                     Total      Male    Female           Ratio
    ##                                                                         Size
    ## 
    ##          Total                       2,083,588 1,014,974 1,068,614           4.6       95
    ## 
    ## 
    ##     1 Kondoa District Council         269,704    136,518    133,186          4.8      103
    ## 
    ##     2 Mpwapwa District Council        305,056    147,306    157,750          4.6       93
    ## 
    ##     3 Kongwa District Council         309,973    149,221    160,752          5.0       93
    ## 
    ##     4 Chamwino District Council       330,543    158,882    171,661          4.5       93
    ## 
    ##     5 Dodoma Municipal Council        410,956    199,487    211,469          4.4       94
    ## 
    ##     6 Bahi District Council           221,645    105,975    115,670          4.5       92
    ## 
    ##     7 Chemba District Council         235,711    117,585    118,126          4.7      100
    ## 
    ## 
    ## 
    ## 
    ##                                             17

``` r
extract_council_data <- function(page_text) {

  lines <- str_split(
    page_text,
    "\n"
  )[[1]]

  # Identify the region name

  region_match <- str_match(
    page_text,
    regex(
      "Population of\\s+(.+?)\\s+Region",
      ignore_case = TRUE
    )
  )

  region_name <- str_squish(region_match[1, 2])

  # Pattern for numbered council rows

  pattern <- paste0(
    "^\\s*\\d+\\s+",
    "(.+?Council)\\s+",
    "([\\d,]+)\\s+",
    "([\\d,]+)\\s+",
    "([\\d,]+)\\s+",
    "(\\d+\\.?\\d*)\\s+",
    "(\\d+\\.?\\d*)\\s*$"
  )

  matches <- str_match(
    lines,
    regex(pattern, ignore_case = TRUE)
  )

  matches <- matches[
    !is.na(matches[, 1]),
    ,
    drop = FALSE
  ]

  tibble(
    region = rep(region_name, nrow(matches)),
    council = str_squish(matches[, 2]),
    population = parse_number(matches[, 3]),
    male_population = parse_number(matches[, 4]),
    female_population = parse_number(matches[, 5]),
    average_household_size = as.numeric(matches[, 6]),
    sex_ratio = as.numeric(matches[, 7])
  )
}

# Apply the function to identified regional pages

census_raw <- map_dfr(
  census_pages[regional_pages],
  extract_council_data
)

# Inspect extracted census observations

dim(census_raw)
```

    ## [1] 157   7

``` r
head(census_raw, 15)
```

    ## # A tibble: 15 × 7
    ##    region      council                 population male_population female_population
    ##    <chr>       <chr>                        <dbl>           <dbl>             <dbl>
    ##  1 Dodoma      Kondoa District Council     269704          136518            133186
    ##  2 Dodoma      Mpwapwa District Counc…     305056          147306            157750
    ##  3 Dodoma      Kongwa District Council     309973          149221            160752
    ##  4 Dodoma      Chamwino District Coun…     330543          158882            171661
    ##  5 Dodoma      Dodoma Municipal Counc…     410956          199487            211469
    ##  6 Dodoma      Bahi District Council       221645          105975            115670
    ##  7 Dodoma      Chemba District Council     235711          117585            118126
    ##  8 Arusha      Monduli District Counc…     158929           75615             83314
    ##  9 Arusha      Meru District Council       268144          131264            136880
    ## 10 Arusha      Arusha City Council         416442          199524            216918
    ## 11 Arusha      Karatu District Council     230166          117769            112397
    ## 12 Arusha      Ngorongoro District Co…     174278           82610             91668
    ## 13 Arusha      Arusha District Council     323198          154301            168897
    ## 14 Arusha      Longido District Counc…     123153           60199             62954
    ## 15 Kilimanjaro Rombo District Council      260963          124528            136435
    ## # ℹ 2 more variables: average_household_size <dbl>, sex_ratio <dbl>

``` r
View(census_raw)
```

``` r
# Check the number of councils extracted by region

census_raw %>%
  count(region, sort = TRUE) %>%
  kable(
    caption = "Extracted Census Observations by Region"
  )
```

| region        |   n |
|:--------------|----:|
| Mbeya         |  10 |
| Tanga         |  10 |
| Kagera        |   8 |
| Kigoma        |   8 |
| Arusha        |   7 |
| Dodoma        |   7 |
| Kilimanjaro   |   7 |
| Mara          |   7 |
| Morogoro      |   7 |
| Mtwara        |   7 |
| Pwani         |   7 |
| Tabora        |   7 |
| Lindi         |   6 |
| Manyara       |   6 |
| Mwanza        |   6 |
| Ruvuma        |   6 |
| Singida       |   6 |
| Geita         |   5 |
| Iringa        |   5 |
| Njombe        |   5 |
| Shinyanga     |   5 |
| Simiyu        |   5 |
| Rukwa         |   4 |
| Dar es Salaam |   3 |
| Katavi        |   3 |

Extracted Census Observations by Region

``` r
# Check whether male and female populations
# sum to the reported total population

population_errors <- census_raw %>%
  filter(
    population != male_population + female_population
  )

kable(population_errors)
```

| region | council | population | male_population | female_population | average_household_size | sex_ratio |
|:---|:---|---:|---:|---:|---:|---:|

``` r
# Check for missing values

colSums(is.na(census_raw))
```

    ##                 region                council             population 
    ##                      0                      0                      0 
    ##        male_population      female_population average_household_size 
    ##                      0                      0                      0 
    ##              sex_ratio 
    ##                      0

``` r
# Check for duplicated observations

census_raw %>%
  count(region, council) %>%
  filter(n > 1)
```

    ## # A tibble: 0 × 3
    ## # ℹ 3 variables: region <chr>, council <chr>, n <int>

``` r
census_clean <- census_raw %>%
  mutate(
    region = str_squish(region),

    council_key = standardize_council(council),

    female_percentage =
      female_population / population * 100,

    male_percentage =
      male_population / population * 100,

    census_year = 2012
  )

glimpse(census_clean)
```

    ## Rows: 157
    ## Columns: 11
    ## $ region                 <chr> "Dodoma", "Dodoma", "Dodoma", "Dodoma", "Dodoma", …
    ## $ council                <chr> "Kondoa District Council", "Mpwapwa District Counc…
    ## $ population             <dbl> 269704, 305056, 309973, 330543, 410956, 221645, 23…
    ## $ male_population        <dbl> 136518, 147306, 149221, 158882, 199487, 105975, 11…
    ## $ female_population      <dbl> 133186, 157750, 160752, 171661, 211469, 115670, 11…
    ## $ average_household_size <dbl> 4.8, 4.6, 5.0, 4.5, 4.4, 4.5, 4.7, 4.7, 4.3, 4.0, …
    ## $ sex_ratio              <dbl> 103, 93, 93, 93, 94, 92, 100, 91, 96, 92, 105, 90,…
    ## $ council_key            <chr> "kondoa dc", "mpwapwa dc", "kongwa dc", "chamwino …
    ## $ female_percentage      <dbl> 49.38229, 51.71182, 51.86000, 51.93303, 51.45782, …
    ## $ male_percentage        <dbl> 50.61771, 48.28818, 48.14000, 48.06697, 48.54218, …
    ## $ census_year            <dbl> 2012, 2012, 2012, 2012, 2012, 2012, 2012, 2012, 20…

``` r
write_csv(
  census_clean,
  "data/clean/census_population_2012.csv"
)
```

## 3.4 Census Data Dictionary

The census dataset contains demographic characteristics extracted from
the 2012 Population and Housing Census General Report. Council-level
observations were selected to maintain consistency with the geographic
unit of the healthcare facility datasets.

| Variable | Description | Measurement Scale |
|----|----|----|
| region | Administrative region | Nominal |
| council | Administrative council name | Nominal |
| council_key | Standardized council identifier | Nominal |
| population | Total council population | Ratio |
| male_population | Number of male residents | Ratio |
| female_population | Number of female residents | Ratio |
| average_household_size | Average number of people per household | Ratio |
| sex_ratio | Number of males per 100 females | Ratio |
| female_percentage | Percentage of female residents | Ratio |
| male_percentage | Percentage of male residents | Ratio |
| census_year | Census reference year | Interval |

Population size provides the demographic denominator necessary for
evaluating healthcare facility availability relative to the number of
residents. Average household size and population composition provide
additional demographic characteristics that may be considered during
predictive modeling.

``` r
health_baseline <- health_combined %>%
  filter(year == 2012)

dim(health_baseline)
```

    ## [1] 131  29

``` r
# Healthcare councils without matching census records

unmatched_health <- anti_join(
  health_baseline,
  census_clean,
  by = "council_key"
)

unmatched_health %>%
  select(council, council_key) %>%
  kable(
    caption = "Healthcare Councils Without Census Matches"
  )
```

| council         | council_key     |
|:----------------|:----------------|
| Arusha MC       | arusha mc       |
| Kigoma/Ujiji MC | kigoma/ujiji mc |
| Kilombera DC    | kilombera dc    |
| Mwanza CC       | mwanza cc       |

Healthcare Councils Without Census Matches

``` r
# Census councils without matching healthcare records

unmatched_census <- anti_join(
  census_clean,
  health_baseline,
  by = "council_key"
)

unmatched_census %>%
  select(region, council, council_key) %>%
  kable(
    caption = "Census Councils Without Healthcare Matches"
  )
```

| region    | council                        | council_key     |
|:----------|:-------------------------------|:----------------|
| Dodoma    | Chemba District Council        | chemba dc       |
| Arusha    | Arusha City Council            | arusha cc       |
| Tanga     | Handeni Town Council           | handeni tc      |
| Morogoro  | Kilombero District Council     | kilombero dc    |
| Morogoro  | Gairo District Council         | gairo dc        |
| Mtwara    | Masasi Town Council            | masasi tc       |
| Ruvuma    | Nyasa District Council         | nyasa dc        |
| Iringa    | Mafinga Town Council           | mafinga tc      |
| Mbeya     | Momba District Council         | momba dc        |
| Mbeya     | Tunduma Town Council           | tunduma tc      |
| Singida   | Ikungi District Council        | ikungi dc       |
| Singida   | Mkalama District Council       | mkalama dc      |
| Tabora    | Kaliua District Council        | kaliua dc       |
| Rukwa     | Kalambo District Council       | kalambo dc      |
| Kigoma    | Kigoma-Ujiji Municipal Council | kigoma-ujiji mc |
| Kigoma    | Uvinza District Council        | uvinza dc       |
| Kigoma    | Buhigwe District Council       | buhigwe dc      |
| Kigoma    | Kakonko District Council       | kakonko dc      |
| Kigoma    | Kasulu Town Council            | kasulu tc       |
| Shinyanga | Kahama Town Council            | kahama tc       |
| Kagera    | Kyerwa District Council        | kyerwa dc       |
| Mwanza    | Ilemela Municipal Council      | ilemela mc      |
| Mara      | Butiama District Council       | butiama dc      |
| Njombe    | Makambako Town Council         | makambako tc    |
| Katavi    | Mlele District Council         | mlele dc        |
| Simiyu    | Itilima District Council       | itilima dc      |
| Simiyu    | Busega District Council        | busega dc       |
| Geita     | Nyang’hwale District Council   | nyang’hwale dc  |
| Geita     | Mbogwe District Council        | mbogwe dc       |
| Geita     | Chato District Council         | chato dc        |

Census Councils Without Healthcare Matches

## 3.5 Geographic Harmonization and Council Matching

``` r
# Preserve the original healthcare council identifiers

health_baseline_original <- health_baseline

# Create a crosswalk for naming inconsistencies

council_crosswalk <- tibble(
  original_key = c(
    "kigoma/ujiji mc",
    "kilombera dc"
  ),
  corrected_key = c(
    "kigoma-ujiji mc",
    "kilombero dc"
  ),
  reason = c(
    "Punctuation inconsistency",
    "Spelling inconsistency"
  )
)

kable(
  council_crosswalk,
  caption = "Council Name Harmonization Crosswalk"
)
```

| original_key    | corrected_key   | reason                    |
|:----------------|:----------------|:--------------------------|
| kigoma/ujiji mc | kigoma-ujiji mc | Punctuation inconsistency |
| kilombera dc    | kilombero dc    | Spelling inconsistency    |

Council Name Harmonization Crosswalk

``` r
# Apply the corrections

health_baseline <- health_baseline_original %>%
  left_join(
    council_crosswalk,
    by = c("council_key" = "original_key")
  ) %>%
  mutate(
    council_key = coalesce(
      corrected_key,
      council_key
    )
  ) %>%
  select(-corrected_key, -reason)
```

``` r
# Examine relevant healthcare records across all years

health_combined %>%
  filter(
    str_detect(
      council_key,
      "arusha|mwanza|nyamagana|ile mela|ile mela|ilemela"
    )
  ) %>%
  select(
    year,
    council,
    council_key,
    total_facilities
  ) %>%
  arrange(council_key, year) %>%
  kable(
    caption = "Healthcare Records for Arusha and Mwanza"
  )
```

| year | council      | council_key  | total_facilities |
|-----:|:-------------|:-------------|-----------------:|
| 2014 | Arusha CC    | arusha cc    |               90 |
| 2012 | Arusha DC    | arusha dc    |               66 |
| 2013 | Arusha DC    | arusha dc    |               52 |
| 2014 | Arusha DC    | arusha dc    |               57 |
| 2012 | Arusha MC    | arusha mc    |               56 |
| 2013 | Arusha MC    | arusha mc    |               78 |
| 2013 | Ilemela DC   | ilemela dc   |               42 |
| 2014 | Ilemela MC   | ilemela mc   |               40 |
| 2012 | Mwanza CC    | mwanza cc    |               99 |
| 2013 | Mwanza CC    | mwanza cc    |               55 |
| 2014 | Nyamagana MC | nyamagana mc |               67 |

Healthcare Records for Arusha and Mwanza

``` r
# Examine corresponding census records

census_clean %>%
  filter(
    region %in% c("Arusha", "Mwanza")
  ) %>%
  select(
    region,
    council,
    council_key,
    population
  ) %>%
  kable(
    caption = "Census Records for Arusha and Mwanza"
  )
```

| region | council                     | council_key   | population |
|:-------|:----------------------------|:--------------|-----------:|
| Arusha | Monduli District Council    | monduli dc    |     158929 |
| Arusha | Meru District Council       | meru dc       |     268144 |
| Arusha | Arusha City Council         | arusha cc     |     416442 |
| Arusha | Karatu District Council     | karatu dc     |     230166 |
| Arusha | Ngorongoro District Council | ngorongoro dc |     174278 |
| Arusha | Arusha District Council     | arusha dc     |     323198 |
| Arusha | Longido District Council    | longido dc    |     123153 |
| Mwanza | Ukerewe District Council    | ukerewe dc    |     345147 |
| Mwanza | Magu District Council       | magu dc       |     299759 |
| Mwanza | Kwimba District Council     | kwimba dc     |     406509 |
| Mwanza | Sengerema District Council  | sengerema dc  |     663034 |
| Mwanza | Ilemela Municipal Council   | ilemela mc    |     343001 |
| Mwanza | Misungwi District Council   | misungwi dc   |     351607 |

Census Records for Arusha and Mwanza

``` r
# Identify census councils absent from the 2012 data

census_unmatched <- anti_join(
  census_clean,
  health_baseline,
  by = "council_key"
)

# Investigate whether these councils appear in later years

later_council_matches <- health_combined %>%
  filter(year %in% c(2013, 2014)) %>%
  semi_join(
    census_unmatched,
    by = "council_key"
  ) %>%
  select(
    council,
    council_key,
    year,
    total_facilities
  ) %>%
  arrange(council_key, year)

kable(
  later_council_matches,
  caption = "Unmatched Census Councils Appearing in Later Years"
)
```

| council        | council_key    | year | total_facilities |
|:---------------|:---------------|-----:|-----------------:|
| Arusha CC      | arusha cc      | 2014 |               90 |
| Buhigwe DC     | buhigwe dc     | 2013 |               33 |
| Buhigwe DC     | buhigwe dc     | 2014 |               32 |
| Busega DC      | busega dc      | 2013 |               30 |
| Busega DC      | busega dc      | 2014 |               27 |
| Butiama Dc     | butiama dc     | 2013 |               37 |
| Butiama DC     | butiama dc     | 2014 |               37 |
| Chato DC       | chato dc       | 2013 |               32 |
| Chato DC       | chato dc       | 2014 |               39 |
| Chemba DC      | chemba dc      | 2014 |               38 |
| Gairo DC       | gairo dc       | 2013 |               18 |
| Gairo DC       | gairo dc       | 2014 |               18 |
| Ikungi DC      | ikungi dc      | 2013 |               35 |
| Ikungi DC      | ikungi dc      | 2014 |               36 |
| Ilemela MC     | ilemela mc     | 2014 |               40 |
| Itilima DC     | itilima dc     | 2013 |               27 |
| Itilima DC     | itilima dc     | 2014 |               31 |
| Kahama TC      | kahama tc      | 2013 |               32 |
| Kahama TC      | kahama tc      | 2014 |               33 |
| Kakonko DC     | kakonko dc     | 2014 |               27 |
| Kalambo DC     | kalambo dc     | 2013 |               55 |
| Kalambo DC     | kalambo dc     | 2014 |               56 |
| Kaliua DC      | kaliua dc      | 2013 |               39 |
| Kaliua DC      | kaliua dc      | 2014 |               43 |
| Kasulu TC      | kasulu tc      | 2014 |               20 |
| Kyerwa DC      | kyerwa dc      | 2013 |               27 |
| Kyerwa DC      | kyerwa dc      | 2014 |               32 |
| Makambako TC   | makambako tc   | 2013 |               13 |
| Makambako TC   | makambako tc   | 2014 |               12 |
| Masasi TC      | masasi tc      | 2013 |               13 |
| Masasi TC      | masasi tc      | 2014 |               14 |
| Mbogwe DC      | mbogwe dc      | 2013 |               15 |
| Mbogwe DC      | mbogwe dc      | 2014 |               20 |
| Mkalama DC     | mkalama dc     | 2013 |               33 |
| Mkalama DC     | mkalama dc     | 2014 |               34 |
| Mlele DC       | mlele dc       | 2013 |               17 |
| Mlele DC       | mlele dc       | 2014 |               19 |
| Momba DC       | momba dc       | 2013 |               31 |
| Momba DC       | momba dc       | 2014 |               33 |
| Nyang’hwale DC | nyang’hwale dc | 2013 |               15 |
| Nyasa DC       | nyasa dc       | 2014 |               29 |
| Uvinza DC      | uvinza dc      | 2013 |               45 |
| Uvinza DC      | uvinza dc      | 2014 |               36 |

Unmatched Census Councils Appearing in Later Years

``` r
# Identify remaining unmatched healthcare councils

unmatched_health_updated <- anti_join(
  health_baseline,
  census_clean,
  by = "council_key"
)

kable(
  unmatched_health_updated %>%
    select(council, council_key),
  caption = "Remaining Unmatched Healthcare Councils"
)
```

| council   | council_key |
|:----------|:------------|
| Arusha MC | arusha mc   |
| Mwanza CC | mwanza cc   |

Remaining Unmatched Healthcare Councils

``` r
# Calculate the updated matching rate

matching_summary <- tibble(
  Healthcare_Records = nrow(health_baseline),
  Matched_Records = nrow(
    semi_join(
      health_baseline,
      census_clean,
      by = "council_key"
    )
  ),
  Unmatched_Records = nrow(unmatched_health_updated),
  Match_Percentage = round(
    100 * Matched_Records / Healthcare_Records,
    2
  )
)

kable(
  matching_summary,
  caption = "Council Matching Summary"
)
```

| Healthcare_Records | Matched_Records | Unmatched_Records | Match_Percentage |
|-------------------:|----------------:|------------------:|-----------------:|
|                131 |             129 |                 2 |            98.47 |

Council Matching Summary

``` r
# Check for duplicate geographic identifiers

census_clean %>%
  count(council_key) %>%
  filter(n > 1) %>%
  kable()
```

| council_key |   n |
|:------------|----:|

``` r
# Check for inconsistent population totals

census_clean %>%
  filter(
    population != male_population + female_population
  ) %>%
  kable()
```

| region | council | population | male_population | female_population | average_household_size | sex_ratio | council_key | female_percentage | male_percentage | census_year |
|:---|:---|---:|---:|---:|---:|---:|:---|---:|---:|---:|

``` r
# Check for missing values

colSums(is.na(census_clean))
```

    ##                 region                council             population 
    ##                      0                      0                      0 
    ##        male_population      female_population average_household_size 
    ##                      0                      0                      0 
    ##              sex_ratio            council_key      female_percentage 
    ##                      0                      0                      0 
    ##        male_percentage            census_year 
    ##                      0                      0

``` r
# Check for invalid population figures

census_clean %>%
  filter(
    is.na(population) | population <= 0
  ) %>%
  kable()
```

| region | council | population | male_population | female_population | average_household_size | sex_ratio | council_key | female_percentage | male_percentage | census_year |
|:---|:---|---:|---:|---:|---:|---:|:---|---:|---:|---:|

``` r
# Examine regional coverage

census_clean %>%
  group_by(region) %>%
  summarise(
    councils = n(),
    total_population = sum(population),
    .groups = "drop"
  ) %>%
  kable(
    caption = "Census Population and Council Coverage by Region"
  )
```

| region        | councils | total_population |
|:--------------|---------:|-----------------:|
| Arusha        |        7 |          1694310 |
| Dar es Salaam |        3 |          4364541 |
| Dodoma        |        7 |          2083588 |
| Geita         |        5 |          1739530 |
| Iringa        |        5 |           941238 |
| Kagera        |        8 |          2458023 |
| Katavi        |        3 |           564604 |
| Kigoma        |        8 |          2127930 |
| Kilimanjaro   |        7 |          1640087 |
| Lindi         |        6 |           864652 |
| Manyara       |        6 |          1425131 |
| Mara          |        7 |          1743830 |
| Mbeya         |       10 |          2707410 |
| Morogoro      |        7 |          2218492 |
| Mtwara        |        7 |          1270854 |
| Mwanza        |        6 |          2409057 |
| Njombe        |        5 |           540281 |
| Pwani         |        7 |          1098668 |
| Rukwa         |        4 |          1004539 |
| Ruvuma        |        6 |          1376891 |
| Shinyanga     |        5 |          1534808 |
| Simiyu        |        5 |          1584157 |
| Singida       |        6 |          1370637 |
| Tabora        |        7 |          2291623 |
| Tanga         |       10 |          2045205 |

Census Population and Council Coverage by Region

### Geographic Harmonization

An initial comparison of the healthcare facility and census datasets
revealed inconsistencies in administrative identifiers that required
additional geographic harmonization before merging. Of the 131 complete
healthcare council observations from 2012, 127 initially had exact
matches in the census dataset, representing a matching rate of
approximately 96.95%. Four healthcare council observations did not have
corresponding census identifiers: Arusha Municipal Council, Kigoma/Ujiji
Municipal Council, Kilombera District Council, and Mwanza City Council.

Further inspection identified apparent differences in spelling,
punctuation, and administrative classification. A council-name crosswalk
was developed to address straightforward naming inconsistencies while
preserving the original geographic identifiers for transparency and
reproducibility. However, differences involving administrative
classifications and potential council subdivisions required additional
investigation to avoid incorrectly combining healthcare facility counts
with population figures representing different geographic boundaries.

The census dataset also contained councils that were not represented in
the 2012 healthcare facility dataset. These discrepancies may reflect
administrative restructuring, differences in reporting coverage, or the
exclusion of incomplete healthcare observations. Unmatched census
observations were not interpreted as councils without healthcare
facilities, as the absence of a corresponding record does not establish
that healthcare infrastructure is absent.

Geographic harmonization is particularly important for this project
because healthcare facility availability is evaluated relative to
population size. Combining facility counts and population figures from
inconsistent administrative boundaries could produce misleading
estimates of healthcare provision and potentially distort the
identification of underserved councils. Consequently, geographic
compatibility was prioritized over maximizing the number of matched
observations.

Following geographic harmonization, 129 of the 131 complete healthcare
council observations from 2012 had corresponding census identifiers,
representing a provisional matching rate of 98.47%. The extracted census
dataset contained 157 council observations across 25 regions, with no
duplicate council identifiers, missing values, inconsistent population
totals, or non-positive population values identified during validation.
Remaining unresolved or geographically incompatible observations will be
excluded from the merged analytical dataset rather than assigned
potentially inaccurate population figures. This approach prioritizes
data reliability while retaining sufficient observations for exploratory
analysis and statistical modeling. The primary population-adjusted
analysis will focus on 2012, ensuring temporal consistency between
healthcare facility counts and census population figures.

### Final Dataset Merge and Feature Engineering

Following the cleaning and geographic harmonization of the healthcare
facility and census datasets, the two sources are combined to create a
council-level analytical dataset. The primary analysis focuses on 2012
to ensure temporal consistency between healthcare facility counts and
population characteristics. Only observations with corresponding
geographic identifiers are retained, reducing the risk of combining
incompatible administrative areas. Additional variables are constructed
to measure healthcare facility availability relative to population size,
the distribution of different facility types, and the contribution of
government and non-government healthcare providers. These variables
provide the foundation for evaluating geographic and demographic
inequalities in healthcare provision.

``` r
# Use the harmonized 2012 healthcare dataset

health_merge_input <- health_baseline

# Confirm unique council identifiers

stopifnot(
  !anyDuplicated(health_merge_input$council_key),
  !anyDuplicated(census_clean$council_key)
)

# Merge healthcare and census datasets

health_final <- health_merge_input %>%
  inner_join(
    census_clean %>%
      select(
        council_key,
        region,
        population,
        male_population,
        female_population,
        average_household_size,
        sex_ratio,
        female_percentage
      ),
    by = "council_key"
  )

# Summarize the merge

merge_summary <- tibble(
  Healthcare_Observations = nrow(health_merge_input),
  Matched_Observations = nrow(health_final),
  Excluded_Observations =
    nrow(health_merge_input) - nrow(health_final),
  Match_Percentage = round(
    nrow(health_final) /
      nrow(health_merge_input) * 100,
    2
  )
)

kable(
  merge_summary,
  caption = "Final Healthcare and Census Dataset Merge"
)
```

| Healthcare_Observations | Matched_Observations | Excluded_Observations | Match_Percentage |
|---:|---:|---:|---:|
| 131 | 129 | 2 | 98.47 |

Final Healthcare and Census Dataset Merge

The healthcare facility and census datasets were successfully integrated
using standardized council identifiers and an inner join, retaining only
observations with corresponding healthcare and demographic information.
Of the 131 complete healthcare council observations from 2012, 129 were
successfully matched with census records, resulting in a matching rate
of 98.47%. The two unmatched councils, Arusha Municipal Council and
Mwanza City Council, were excluded to avoid combining healthcare
facility counts with potentially incompatible population figures. The
resulting dataset contains 129 council-level observations and 36
variables, incorporating healthcare infrastructure, facility ownership,
administrative classifications, and demographic characteristics.
Although the exclusion of two councils slightly reduces geographic
coverage and may affect the representation of urban healthcare
provision, the high matching rate provides a strong foundation for
examining healthcare inequalities across mainland Tanzania. Restricting
the merged analysis to 2012 also ensures temporal consistency between
healthcare facility counts and census population figures.

### Population-Adjusted Healthcare Availability

``` r
health_final <- health_final %>%
  mutate(
    facilities_per_10000 =
      total_facilities / population * 10000,

    dispensaries_per_10000 =
      total_dispensaries / population * 10000,

    health_centres_per_10000 =
      total_health_centres / population * 10000,

    hospitals_per_10000 =
      total_hospitals / population * 10000,

    government_per_10000 =
      government_facilities / population * 10000,

    private_per_10000 =
      private_facilities / population * 10000,

    faith_based_per_10000 =
      faith_based_facilities / population * 10000,

    parastatal_per_10000 =
      parastatal_facilities / population * 10000
  )
```

``` r
health_final %>%
  select(
    facilities_per_10000,
    dispensaries_per_10000,
    health_centres_per_10000,
    hospitals_per_10000,
    government_per_10000,
    private_per_10000,
    faith_based_per_10000,
    parastatal_per_10000
  ) %>%
  summary()
```

    ##  facilities_per_10000 dispensaries_per_10000 health_centres_per_10000
    ##  Min.   :0.6803       Min.   :0.4859         Min.   :0.0000          
    ##  1st Qu.:1.4326       1st Qu.:1.2245         1st Qu.:0.1207          
    ##  Median :1.7864       Median :1.5422         Median :0.1625          
    ##  Mean   :1.9797       Mean   :1.7137         Mean   :0.1944          
    ##  3rd Qu.:2.1862       3rd Qu.:1.9391         3rd Qu.:0.2563          
    ##  Max.   :8.6300       Max.   :7.6971         Max.   :0.6997          
    ##  hospitals_per_10000 government_per_10000 private_per_10000 faith_based_per_10000
    ##  Min.   :0.00000     Min.   :0.09718      Min.   :0.00000   Min.   :0.0000       
    ##  1st Qu.:0.03708     1st Qu.:0.89986      1st Qu.:0.02031   1st Qu.:0.1009       
    ##  Median :0.06245     Median :1.37594      Median :0.09367   Median :0.1974       
    ##  Mean   :0.07157     Mean   :1.46549      Mean   :0.18306   Mean   :0.2607       
    ##  3rd Qu.:0.09498     3rd Qu.:1.76142      3rd Qu.:0.25642   3rd Qu.:0.3144       
    ##  Max.   :0.30843     Max.   :6.53084      Max.   :1.57798   Max.   :1.6327       
    ##  parastatal_per_10000
    ##  Min.   :0.00000     
    ##  1st Qu.:0.00000     
    ##  Median :0.01238     
    ##  Mean   :0.07044     
    ##  3rd Qu.:0.08845     
    ##  Max.   :0.81393

``` r
health_final %>%
  select(
    region,
    council,
    council_type,
    population,
    total_facilities,
    facilities_per_10000,
    hospitals_per_10000,
    government_share
  ) %>%
  head(10) %>%
  kable(
    digits = 2,
    caption = "Preview of Final Analytical Dataset"
  )
```

| region | council | council_type | population | total_facilities | facilities_per_10000 | hospitals_per_10000 | government_share |
|:---|:---|:---|---:|---:|---:|---:|---:|
| Arusha | Arusha DC | District | 323198 | 66 | 2.04 | 0.15 | 13.64 |
| Arusha | Karatu DC | District | 230166 | 46 | 2.00 | 0.04 | 50.00 |
| Arusha | Longido DC | District | 123153 | 22 | 1.79 | 0.00 | 86.36 |
| Arusha | Meru DC | District | 268144 | 54 | 2.01 | 0.07 | 59.26 |
| Arusha | Monduli DC | District | 158929 | 28 | 1.76 | 0.06 | 75.00 |
| Arusha | Ngorongoro DC | District | 174278 | 22 | 1.26 | 0.11 | 72.73 |
| Dar es Salaam | Temeke MC | Municipal | 1368881 | 135 | 0.99 | 0.04 | 28.15 |
| Dar es Salaam | Ilala MC | Municipal | 1220611 | 199 | 1.63 | 0.11 | 17.59 |
| Dar es Salaam | Kinondoni MC | Municipal | 1775049 | 242 | 1.36 | 0.12 | 17.77 |
| Dodoma | Kondoa DC | District | 269704 | 74 | 2.74 | 0.04 | 82.43 |

Preview of Final Analytical Dataset

``` r
dim(health_final)
```

    ## [1] 129  44

The population-adjusted healthcare indicators reveal substantial
variation in healthcare infrastructure availability across Tanzanian
councils in 2012. On average, councils had approximately 1.98 healthcare
facilities per 10,000 residents, with a median of 1.79 and values
ranging from 0.68 to 8.63. The council with the highest facility density
therefore had approximately 12.7 times as many facilities per capita as
the council with the lowest density, providing preliminary evidence of
geographic inequalities in healthcare provision. Dispensaries
constituted the largest component of healthcare infrastructure,
averaging 1.71 facilities per 10,000 residents, compared with 0.19
health centres and 0.07 hospitals. Some councils had no recorded
hospitals or health centres, highlighting potential disparities in the
availability of higher-level healthcare services. Government-owned
facilities represented the largest ownership category, averaging 1.47
facilities per 10,000 residents, followed by faith-based, private, and
parastatal facilities. The importance of adjusting for population size
is illustrated by Temeke Municipal Council, which had 135 healthcare
facilities but only 0.99 facilities per 10,000 residents, compared with
Kondoa District Council, which had 74 facilities but 2.74 facilities per
10,000 residents. These preliminary findings demonstrate why absolute
facility counts alone may obscure inequalities in healthcare provision.
The final analytical dataset contains 129 observations and 44 variables,
providing the foundation for subsequent exploratory, statistical, and
predictive analyses.

### Final Dataset Validation and Export

Following the integration of healthcare and census data and the
construction of population-adjusted indicators, the final analytical
dataset was evaluated for missing values, duplicate observations,
invalid population figures, and inconsistencies in healthcare facility
counts. These checks were conducted to ensure that the dataset was
suitable for subsequent exploratory analysis, statistical testing, and
predictive modeling. The validated dataset was then exported as a
separate CSV file to support reproducibility and future analysis.

``` r
final_validation <- tibble(
  Validation_Check = c(
    "Total observations",
    "Total variables",
    "Duplicate council identifiers",
    "Missing values",
    "Non-positive population values",
    "Negative facility counts",
    "Inconsistent facility totals",
    "Invalid population-adjusted values"
  ),
  Result = c(
    nrow(health_final),
    ncol(health_final),
    sum(duplicated(health_final$council_key)),
    sum(is.na(health_final)),
    sum(health_final$population <= 0, na.rm = TRUE),
    sum(health_final$total_facilities < 0, na.rm = TRUE),
    sum(
      health_final$total_facilities !=
        health_final$total_dispensaries +
        health_final$total_health_centres +
        health_final$total_hospitals,
      na.rm = TRUE
    ),
    sum(
      !is.finite(health_final$facilities_per_10000) |
        health_final$facilities_per_10000 < 0
    )
  )
)

kable(
  final_validation,
  caption = "Final Analytical Dataset Validation"
)
```

| Validation_Check                   | Result |
|:-----------------------------------|-------:|
| Total observations                 |    129 |
| Total variables                    |     44 |
| Duplicate council identifiers      |      0 |
| Missing values                     |      0 |
| Non-positive population values     |      0 |
| Negative facility counts           |      0 |
| Inconsistent facility totals       |      0 |
| Invalid population-adjusted values |      0 |

Final Analytical Dataset Validation

``` r
health_final %>%
  summarise(
    Total_Regions = n_distinct(region),
    Total_Councils = n_distinct(council_key),
    Total_Population = sum(population),
    Total_Healthcare_Facilities = sum(total_facilities)
  ) %>%
  kable(
    caption = "Final Analytical Dataset Coverage",
    format.args = list(big.mark = ",")
  )
```

| Total_Regions | Total_Councils | Total_Population | Total_Healthcare_Facilities |
|--------------:|---------------:|-----------------:|----------------------------:|
|            25 |            129 |       36,754,969 |                       6,397 |

Final Analytical Dataset Coverage

``` r
dir.create(
  "data/processed",
  recursive = TRUE,
  showWarnings = FALSE
)

write.csv(
  health_final,
  "data/processed/tanzania_healthcare_final.csv",
  row.names = FALSE
)

file.exists(
  "data/processed/tanzania_healthcare_final.csv"
)
```

    ## [1] TRUE

The final analytical dataset successfully passed all specified data
quality validation checks, containing 129 unique council-level
observations and 44 variables, with no missing values, duplicate council
identifiers, invalid population figures, negative total facility counts,
or inconsistencies in aggregate healthcare facility totals. The dataset
covers 25 regions of mainland Tanzania, representing a combined
population of approximately 36.75 million residents and 6,397 healthcare
facilities in 2012. This corresponds to an aggregate healthcare facility
density of approximately 1.74 facilities per 10,000 residents across the
included councils. Following geographic harmonization, 98.47% of the
complete baseline healthcare observations were successfully matched with
corresponding census records. Although the dataset does not represent
every council in mainland Tanzania, its substantial geographic and
population coverage provides a strong foundation for investigating
inequalities in healthcare infrastructure availability. The final
dataset was exported as a CSV file to ensure reproducibility and
facilitate subsequent exploratory analysis, statistical testing, and
predictive modeling.

One important distinction is that the aggregate facility density of 1.74
differs from the previously calculated council-level mean of 1.98
because the aggregate figure accounts for differences in population size
across councils.

## 4. Exploratory Data Analysis

Exploratory data analysis was conducted to investigate the distribution
of healthcare infrastructure across Tanzanian councils and identify
preliminary patterns of geographic inequality. The analysis focuses on
population-adjusted healthcare availability, regional disparities,
differences across administrative council types, the distribution of
healthcare facility types, and the role of facility ownership.
Descriptive statistics and visualizations are used to identify patterns,
potential outliers, and relationships between variables that will inform
subsequent statistical analysis and predictive modeling.

### Distribution of Healthcare Facility Availability

``` r
ggplot(health_final, aes(x = facilities_per_10000)) +
  geom_histogram(
    bins = 20,
    fill = "steelblue",
    color = "white"
  ) +
  geom_vline(
    xintercept = mean(health_final$facilities_per_10000),
    color = "red",
    linetype = "dashed",
    linewidth = 1
  ) +
  geom_vline(
    xintercept = median(health_final$facilities_per_10000),
    color = "darkgreen",
    linetype = "dashed",
    linewidth = 1
  ) +
  labs(
    title = "Distribution of Healthcare Facility Availability",
    subtitle = "Red = mean; Green = median",
    x = "Healthcare Facilities per 10,000 Residents",
    y = "Number of Councils"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/facility-density-distribution-1.png)<!-- -->
The distribution of population-adjusted healthcare facility availability
across the 129 Tanzanian councils reveals considerable inequality in
healthcare infrastructure provision. The distribution is positively
skewed, with a mean of approximately 1.98 healthcare facilities per
10,000 residents and a median of 1.79 facilities per 10,000 residents.
Most councils have between approximately one and three healthcare
facilities per 10,000 residents, while the overall distribution ranges
from 0.68 to 8.63 facilities per 10,000 residents. The presence of an
extreme observation at 8.63 contributes to the right-skewed distribution
and suggests that the mean alone may overstate healthcare availability
in a typical council. The substantial variation between councils
indicates that healthcare infrastructure is not distributed
proportionately to population size across Tanzania. From a policy
perspective, these findings demonstrate the importance of evaluating
healthcare provision using population-adjusted measures rather than
relying solely on absolute facility counts. The observed skewness and
potential outliers will also be important considerations when selecting
statistical methods and evaluating model assumptions during subsequent
analysis.

### Regional Inequalities in Healthcare Availability

``` r
regional_summary <- health_final %>%
  group_by(region) %>%
  summarise(
    councils = n(),
    total_population = sum(population),
    total_facilities = sum(total_facilities),
    facilities_per_10000 =
      total_facilities / total_population * 10000,
    .groups = "drop"
  )

ggplot(
  regional_summary,
  aes(
    x = reorder(region, facilities_per_10000),
    y = facilities_per_10000
  )
) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  labs(
    title = "Healthcare Facility Availability by Region",
    subtitle = "Based on matched councils in 2012",
    x = "Region",
    y = "Healthcare Facilities per 10,000 Residents"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/regional-healthcare-availability-1.png)<!-- -->
The regional comparison reveals substantial geographic disparities in
population-adjusted healthcare infrastructure availability across
mainland Tanzania. Among the matched councils, Njombe has the highest
healthcare facility density, with approximately 4.8 facilities per
10,000 residents, substantially exceeding Iringa and Rukwa, which have
approximately 2.5 facilities per 10,000 residents. In contrast, Geita
has the lowest observed facility density at approximately 0.9 facilities
per 10,000 residents, followed by Mwanza, Manyara, and Kagera. The
difference between Njombe and Geita represents a greater than fivefold
disparity in population-adjusted healthcare provision. Interestingly,
Dar es Salaam also ranks relatively low despite being a major urban and
economic center, suggesting that a concentration of healthcare
infrastructure does not necessarily translate into greater availability
relative to population demand. These findings directly address the
project’s objective of identifying geographic inequalities and suggest
that infrastructure investment decisions could benefit from greater
consideration of population-adjusted facility availability. However,
because regional estimates are calculated using only successfully
matched councils, they should not be interpreted as comprehensive
regional healthcare assessments. Furthermore, facility density does not
account for differences in facility capacity, service quality, staffing,
or geographic accessibility.

### Healthcare Availability by Council Type

``` r
ggplot(
  health_final,
  aes(
    x = council_type,
    y = facilities_per_10000,
    fill = council_type
  )
) +
  geom_boxplot(alpha = 0.7) +
  geom_jitter(
    width = 0.15,
    alpha = 0.4,
    size = 1.5
  ) +
  labs(
    title = "Healthcare Availability by Council Type",
    x = "Administrative Council Type",
    y = "Healthcare Facilities per 10,000 Residents"
  ) +
  theme_minimal() +
  theme(legend.position = "none")
```

![](README_files/figure-gfm/healthcare-by-council-type-1.png)<!-- -->

``` r
health_final %>%
  group_by(council_type) %>%
  summarise(
    Number_of_Councils = n(),
    Mean = mean(facilities_per_10000),
    Median = median(facilities_per_10000),
    SD = sd(facilities_per_10000),
    Minimum = min(facilities_per_10000),
    Maximum = max(facilities_per_10000),
    .groups = "drop"
  ) %>%
  kable(
    digits = 3,
    caption = "Healthcare Availability by Council Type"
  )
```

| council_type | Number_of_Councils |  Mean | Median |    SD | Minimum | Maximum |
|:-------------|-------------------:|------:|-------:|------:|--------:|--------:|
| City         |                  2 | 1.655 |  1.655 | 0.505 |   1.298 |   2.012 |
| District     |                105 | 2.037 |  1.845 | 1.008 |   0.796 |   8.630 |
| Municipal    |                 17 | 1.704 |  1.630 | 0.548 |   0.975 |   3.310 |
| Town         |                  5 | 1.843 |  1.712 | 1.284 |   0.680 |   3.993 |

Healthcare Availability by Council Type

The comparison of healthcare facility availability across administrative
council types reveals differences in both average facility density and
the variability of healthcare provision. District councils have the
highest mean healthcare facility density at 2.037 facilities per 10,000
residents, followed by town councils (1.843), municipal councils
(1.704), and city councils (1.655). District councils also have the
highest median facility density at 1.845, suggesting that their higher
average is not exclusively attributable to extreme observations.
Nevertheless, district councils exhibit substantial internal variation,
with facility densities ranging from 0.796 to 8.630 facilities per
10,000 residents, while town councils have the highest standard
deviation of 1.284. The considerable overlap between the distributions
suggests that administrative classification alone may not adequately
explain differences in healthcare availability. Additionally, the sample
is highly imbalanced, consisting of 105 district councils, 17 municipal
councils, five town councils, and only two city councils. Consequently,
comparisons involving city and town councils should be interpreted
cautiously. These preliminary findings challenge the assumption that
more urban administrative classifications necessarily correspond to
greater population-adjusted healthcare availability and provide a
foundation for subsequent statistical testing. However, administrative
council type is not a direct measure of urbanization, and the observed
differences should not yet be interpreted as statistically significant.

### Distribution of Healthcare Facility Types

``` r
facility_type_summary <- tibble(
  Facility_Type = c(
    "Dispensaries",
    "Health Centres",
    "Hospitals"
  ),
  Total = c(
    sum(health_final$total_dispensaries),
    sum(health_final$total_health_centres),
    sum(health_final$total_hospitals)
  )
) %>%
  mutate(Percentage = Total / sum(Total) * 100)

ggplot(
  facility_type_summary,
  aes(x = reorder(Facility_Type, Total), y = Total)
) +
  geom_col(fill = "steelblue") +
  geom_text(
    aes(label = paste0(round(Percentage, 1), "%")),
    hjust = -0.1
  ) +
  coord_flip() +
  scale_y_continuous(
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Distribution of Healthcare Facility Types",
    subtitle = "Facilities across the 129 matched councils",
    x = "Facility Type",
    y = "Number of Facilities"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/healthcare-facility-types-1.png)<!-- --> The
distribution of healthcare facility types demonstrates that healthcare
infrastructure across the 129 matched Tanzanian councils is
overwhelmingly concentrated in dispensaries, which account for 86.2% of
all recorded facilities. Health centres represent approximately 10.0% of
facilities, while hospitals constitute only 3.7%. This distribution
indicates that Tanzania’s healthcare infrastructure within the included
councils is predominantly organized around lower-level primary
healthcare facilities rather than higher-level institutions. Although
dispensaries play an important role in delivering essential healthcare
services, their numerical dominance highlights a limitation of using
total facility density as the sole indicator of healthcare availability.
Councils with relatively high overall facility densities may still have
limited infrastructure for specialized treatment, inpatient care, or
more complex medical services. Consequently, inequalities in healthcare
provision should be understood not only in terms of the number of
available facilities but also the types of facilities serving local
populations. From a policy perspective, these findings emphasize the
importance of considering the composition of healthcare infrastructure
when identifying potentially underserved communities and evaluating
priorities for healthcare investment.

### Healthcare Facility Ownership

``` r
ownership_summary <- tibble(
  Ownership = c(
    "Government",
    "Private",
    "Faith-Based",
    "Parastatal"
  ),
  Total = c(
    sum(health_final$government_facilities),
    sum(health_final$private_facilities),
    sum(health_final$faith_based_facilities),
    sum(health_final$parastatal_facilities)
  )
) %>%
  mutate(Percentage = Total / sum(Total) * 100)

ggplot(
  ownership_summary,
  aes(x = reorder(Ownership, Total), y = Percentage)
) +
  geom_col(fill = "darkcyan") +
  geom_text(
    aes(label = paste0(round(Percentage, 1), "%")),
    hjust = -0.1
  ) +
  coord_flip() +
  scale_y_continuous(
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Healthcare Facilities by Ownership Type",
    x = "Ownership Type",
    y = "Percentage of Healthcare Facilities"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/healthcare-ownership-1.png)<!-- --> The
analysis of healthcare facility ownership reveals that the government is
the dominant provider of healthcare infrastructure across the included
Tanzanian councils, accounting for 70.1% of all recorded facilities.
Private providers account for 13.5%, faith-based organizations represent
13.0%, and parastatal organizations account for the remaining 3.4%.
Together, private and faith-based providers contribute 26.5% of
healthcare facilities, demonstrating that organizations outside direct
government ownership play a substantial complementary role in healthcare
provision. The particularly notable contribution of faith-based
organizations, which is nearly equivalent to that of private providers,
highlights the importance of religious and nonprofit institutions within
Tanzania’s healthcare system. These findings are relevant to
understanding how different institutional actors contribute to
healthcare infrastructure and how government investment and partnerships
with nongovernmental providers could potentially address geographic
inequalities. However, the aggregate ownership distribution does not
establish whether particular ownership types are concentrated in
underserved councils or whether they provide more affordable or
accessible services. Further analysis is necessary to determine how
ownership patterns vary geographically and whether different providers
serve distinct population needs.

### Relationship Between Population and Healthcare Infrastructure

``` r
ggplot(
  health_final,
  aes(x = population, y = total_facilities)
) +
  geom_point(
    aes(color = council_type),
    size = 2.5,
    alpha = 0.7
  ) +
  geom_smooth(
    method = "lm",
    formula = y ~ x,
    se = TRUE,
    color = "black"
  ) +
  scale_x_continuous(labels = scales::comma) +
  labs(
    title = "Relationship Between Population and Healthcare Facilities",
    x = "Council Population",
    y = "Total Healthcare Facilities",
    color = "Council Type"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/population-healthcare-relationship-1.png)<!-- -->
The scatterplot demonstrates a clear positive relationship between
council population size and the total number of healthcare facilities,
indicating that more populous councils generally contain greater amounts
of healthcare infrastructure. However, considerable variation around the
fitted regression line suggests that population size alone does not
fully explain the distribution of healthcare facilities. Several
councils contain substantially more or fewer facilities than would be
expected based on their population size, indicating potential
differences in relative infrastructure provision. Most observations are
concentrated below 500,000 residents, while a small number of highly
populated municipal councils exceed one million residents. These
observations may exert substantial influence on the fitted regression
model and should therefore be examined during model evaluation. The
widening confidence band at higher population levels also reflects
greater uncertainty in estimating the mean relationship where fewer
observations are available. These findings directly support the
project’s objective of examining whether healthcare infrastructure
provision corresponds to population demand. Although larger populations
are generally associated with more healthcare facilities, the variation
between councils suggests that infrastructure allocation is not
uniformly proportional to population size. Subsequent regression
analysis will evaluate the strength of this relationship and whether
administrative council characteristics provide additional explanatory or
predictive value.

### Summary of Exploratory Data Analysis

The exploratory data analysis identifies substantial inequalities in
healthcare infrastructure availability across the 129 matched Tanzanian
councils in 2012. Geographic disparities are particularly pronounced,
with the observed facility density in Njombe exceeding that of Geita by
more than five times. Although district councils demonstrate higher
average population-adjusted healthcare availability than other
administrative council types, considerable variation within
classifications suggests that council type alone cannot fully explain
these inequalities. The analysis also reveals that healthcare
infrastructure is predominantly composed of dispensaries and that the
government remains the principal facility owner, supported by
substantial contributions from private and faith-based organizations.
While population size is positively associated with the total number of
healthcare facilities, the variation around this relationship indicates
that infrastructure provision does not consistently correspond to
population size. Collectively, these findings suggest that identifying
potentially underserved communities requires consideration of geographic
location, population size, facility composition, and institutional
ownership. The next stage of the data science process will use
statistical and predictive modeling to investigate these relationships
more systematically and evaluate how effectively available council
characteristics can explain or predict healthcare infrastructure
provision.

# Statistical Analysis and Hypothesis Testing

The exploratory data analysis revealed substantial geographic and
administrative variation in healthcare infrastructure availability
across Tanzania. However, descriptive statistics and visualizations
alone cannot establish whether the observed relationships are
statistically significant. This section uses statistical hypothesis
testing, correlation analysis, and regression modeling to investigate
whether healthcare facility availability differs across geographic
regions and administrative council types, whether population size is
associated with healthcare infrastructure provision, and whether
administrative characteristics provide additional explanatory value
beyond population size.

The statistical analysis also provides a foundation for subsequent
machine learning by identifying potentially informative predictors,
examining relationships between variables, and evaluating the
limitations of conventional statistical models. All hypothesis tests are
conducted using a significance level of 0.05.

``` r
library(tidyverse)
library(knitr)

health_analysis <- read.csv(
  "data/processed/tanzania_healthcare_final.csv"
)

health_analysis <- health_analysis %>%
  mutate(
    region = factor(region),
    council_type = factor(council_type)
  )

dim(health_analysis)
```

    ## [1] 129  44

``` r
health_analysis %>%
  summarise(
    Number_of_Councils = n(),
    Number_of_Regions = n_distinct(region),
    Number_of_Council_Types = n_distinct(council_type),
    Missing_Values = sum(is.na(health_analysis))
  ) %>%
  kable(caption = "Statistical Analysis Dataset")
```

| Number_of_Councils | Number_of_Regions | Number_of_Council_Types | Missing_Values |
|-------------------:|------------------:|------------------------:|---------------:|
|                129 |                25 |                       4 |              0 |

Statistical Analysis Dataset

## Healthcare Availability by Administrative Council Type

The exploratory data analysis indicated that district councils have
higher average healthcare facility availability per 10,000 residents
than municipal, city, and town councils. However, substantial overlap
between the distributions raises questions about whether these observed
differences are statistically meaningful.

This analysis investigates whether population-adjusted healthcare
facility availability differs significantly across administrative
council types.

**Research Question:** Does healthcare facility availability per 10,000
residents differ significantly across administrative council types?

**Null Hypothesis (H0):** The distribution of healthcare facilities per
10,000 residents is the same across all administrative council types.

**Alternative Hypothesis (HA):** At least one administrative council
type has a different distribution of healthcare facility availability.

``` r
health_analysis %>%
  group_by(council_type) %>%
  summarise(
    Sample_Size = n(),
    Mean = mean(facilities_per_10000),
    Median = median(facilities_per_10000),
    SD = sd(facilities_per_10000),
    Variance = var(facilities_per_10000),
    IQR = IQR(facilities_per_10000),
    .groups = "drop"
  ) %>%
  kable(
    digits = 3,
    caption = "Distributional Characteristics by Council Type"
  )
```

| council_type | Sample_Size |  Mean | Median |    SD | Variance |   IQR |
|:-------------|------------:|------:|-------:|------:|---------:|------:|
| City         |           2 | 1.655 |  1.655 | 0.505 |    0.255 | 0.357 |
| District     |         105 | 2.037 |  1.845 | 1.008 |    1.016 | 0.860 |
| Municipal    |          17 | 1.704 |  1.630 | 0.548 |    0.300 | 0.439 |
| Town         |           5 | 1.843 |  1.712 | 1.284 |    1.648 | 0.683 |

Distributional Characteristics by Council Type

``` r
ggplot(
  health_analysis,
  aes(sample = facilities_per_10000)
) +
  stat_qq() +
  stat_qq_line(color = "red") +
  facet_wrap(~ council_type, scales = "free") +
  labs(
    title = "Normal Q-Q Plots by Council Type",
    x = "Theoretical Quantiles",
    y = "Observed Quantiles"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/council-type-assumptions-1.png)<!-- -->

``` r
council_type_test <- kruskal.test(
  facilities_per_10000 ~ council_type,
  data = health_analysis
)

council_type_test
```

    ## 
    ##  Kruskal-Wallis rank sum test
    ## 
    ## data:  facilities_per_10000 by council_type
    ## Kruskal-Wallis chi-squared = 2.961, df = 3, p-value = 0.3977

``` r
if (council_type_test$p.value < 0.05) {

  pairwise.wilcox.test(
    health_analysis$facilities_per_10000,
    health_analysis$council_type,
    p.adjust.method = "holm",
    exact = FALSE
  )

} else {

  print(
    "The overall test is not statistically significant.
    Post hoc comparisons are not conducted."
  )

}
```

    ## [1] "The overall test is not statistically significant.\n    Post hoc comparisons are not conducted."

The normal Q-Q plots reveal departures from normality across several
administrative council types, particularly among district councils,
where substantial deviations in the upper tail indicate positive
skewness and the presence of extreme observations. Municipal and town
councils also exhibit deviations in their upper tails, while the limited
number of city councils makes it difficult to reliably assess their
distributional characteristics. These findings, combined with the
substantial imbalance in sample sizes across council types, support the
use of the nonparametric Kruskal-Wallis test rather than a conventional
one-way ANOVA. The Kruskal-Wallis test produced a test statistic of
2.961 with three degrees of freedom and a p-value of 0.3977. Because the
p-value exceeds the significance level of 0.05, we fail to reject the
null hypothesis and conclude that there is insufficient statistical
evidence that healthcare facility availability per 10,000 residents
differs across administrative council types. Although the exploratory
analysis indicated that district councils had the highest average
facility availability (2.037 facilities per 10,000 residents), compared
with town (1.843), municipal (1.704), and city councils (1.655), these
observed differences were not statistically significant in the overall
test. Consequently, post hoc pairwise comparisons were not conducted.
However, this result should be interpreted cautiously because of the
unequal sample sizes, particularly the limited representation of city
councils (n = 2) and town councils (n = 5), which reduces statistical
power and limits the reliability of the test’s approximate p-value. From
a policy perspective, these findings suggest that administrative
classification alone may be insufficient for identifying underserved
communities. Infrastructure planning should therefore consider
additional geographic, demographic, and institutional characteristics
rather than relying exclusively on administrative classifications when
prioritizing healthcare investments.

Key takeaway: Although district councils have higher average
population-adjusted healthcare facility availability, there is
insufficient statistical evidence that availability differs
systematically across council types. This does not establish that all
council types have equal healthcare provision.

## Geographic Inequalities in Healthcare Availability

The regional exploratory analysis identified substantial geographic
disparities in healthcare facility availability, with Njombe
demonstrating considerably greater population-adjusted healthcare
infrastructure availability than regions such as Geita, Mwanza, and
Manyara.

This analysis investigates whether geographic differences in healthcare
facility availability are statistically detectable among the councils
included in the analytical dataset.

**Research Question:** Does healthcare facility availability per 10,000
residents differ significantly across geographic regions in Tanzania?

**Null Hypothesis (H0):** The distribution of healthcare facility
availability is the same across geographic regions.

**Alternative Hypothesis (HA):** At least one geographic region has a
different distribution of healthcare facility availability.

``` r
regional_statistics <- health_analysis %>%
  group_by(region) %>%
  summarise(
    Number_of_Councils = n(),
    Mean = mean(facilities_per_10000),
    Median = median(facilities_per_10000),
    SD = sd(facilities_per_10000),
    Minimum = min(facilities_per_10000),
    Maximum = max(facilities_per_10000),
    .groups = "drop"
  ) %>%
  arrange(desc(Mean))

kable(
  regional_statistics,
  digits = 3,
  caption = "Healthcare Availability Statistics by Region"
)
```

| region        | Number_of_Councils |  Mean | Median |    SD | Minimum | Maximum |
|:--------------|-------------------:|------:|-------:|------:|--------:|--------:|
| Njombe        |                  4 | 5.055 |  4.098 | 2.408 |   3.393 |   8.630 |
| Kilimanjaro   |                  7 | 2.624 |  2.446 | 0.981 |   1.648 |   4.413 |
| Pwani         |                  7 | 2.492 |  2.264 | 0.780 |   1.570 |   3.445 |
| Lindi         |                  6 | 2.430 |  2.211 | 0.585 |   1.907 |   3.502 |
| Iringa        |                  4 | 2.422 |  2.429 | 0.573 |   1.718 |   3.110 |
| Rukwa         |                  3 | 2.368 |  1.671 | 1.292 |   1.573 |   3.858 |
| Kigoma        |                  4 | 2.313 |  2.342 | 1.097 |   0.975 |   3.592 |
| Singida       |                  4 | 2.303 |  2.344 | 0.677 |   1.596 |   2.927 |
| Ruvuma        |                  5 | 1.988 |  2.133 | 0.537 |   1.180 |   2.629 |
| Tanga         |                  9 | 1.957 |  2.012 | 0.614 |   1.076 |   3.147 |
| Mara          |                  6 | 1.921 |  1.697 | 0.932 |   0.971 |   3.644 |
| Dodoma        |                  6 | 1.883 |  1.725 | 0.432 |   1.579 |   2.744 |
| Katavi        |                  2 | 1.847 |  1.847 | 1.651 |   0.680 |   3.014 |
| Morogoro      |                  6 | 1.843 |  1.831 | 0.217 |   1.545 |   2.166 |
| Arusha        |                  6 | 1.811 |  1.892 | 0.295 |   1.262 |   2.042 |
| Mbeya         |                  8 | 1.753 |  1.749 | 0.360 |   1.298 |   2.330 |
| Mtwara        |                  6 | 1.732 |  1.756 | 0.359 |   1.193 |   2.216 |
| Tabora        |                  6 | 1.631 |  1.622 | 0.617 |   0.996 |   2.645 |
| Shinyanga     |                  4 | 1.535 |  1.388 | 0.447 |   1.203 |   2.161 |
| Simiyu        |                  3 | 1.407 |  1.469 | 0.192 |   1.191 |   1.561 |
| Kagera        |                  7 | 1.347 |  1.398 | 0.398 |   0.796 |   1.777 |
| Dar es Salaam |                  3 | 1.327 |  1.363 | 0.324 |   0.986 |   1.630 |
| Mwanza        |                  5 | 1.227 |  1.014 | 0.389 |   0.984 |   1.902 |
| Manyara       |                  6 | 1.227 |  1.068 | 0.429 |   0.858 |   2.015 |
| Geita         |                  2 | 1.038 |  1.038 | 0.295 |   0.830 |   1.247 |

Healthcare Availability Statistics by Region

``` r
ggplot(
  health_analysis,
  aes(
    x = reorder(region, facilities_per_10000, FUN = median),
    y = facilities_per_10000
  )
) +
  geom_boxplot(
    fill = "steelblue",
    alpha = 0.7,
    outlier.shape = NA
  ) +
  geom_jitter(
    width = 0.15,
    alpha = 0.5,
    size = 1.5
  ) +
  coord_flip() +
  labs(
    title = "Within-Region Variation in Healthcare Availability",
    x = "Region",
    y = "Healthcare Facilities per 10,000 Residents"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/regional-boxplots-1.png)<!-- -->

``` r
regional_test <- kruskal.test(
  facilities_per_10000 ~ region,
  data = health_analysis
)

regional_test
```

    ## 
    ##  Kruskal-Wallis rank sum test
    ## 
    ## data:  facilities_per_10000 by region
    ## Kruskal-Wallis chi-squared = 56.448, df = 24, p-value = 0.0001991

The regional descriptive statistics and boxplots reveal substantial
geographic inequalities in healthcare facility availability across
Tanzania’s 25 regions in 2012. Njombe recorded the highest average
council-level availability, with 5.055 healthcare facilities per 10,000
residents, followed by Kilimanjaro (2.624), Pwani (2.492), and Lindi
(2.430). In contrast, Geita recorded the lowest average availability
(1.038), followed by Manyara (1.227), Mwanza (1.227), and Dar es Salaam
(1.327). The average availability in Njombe was approximately 4.9 times
greater than that in Geita, demonstrating considerable disparities in
the distribution of healthcare infrastructure relative to population
size. However, the boxplots also reveal substantial within-region
variation, particularly in Njombe, where facility availability ranged
from 3.393 to 8.630 facilities per 10,000 residents, with a standard
deviation of 2.408. This indicates that even regions with relatively
high average healthcare availability do not necessarily distribute
infrastructure evenly across their councils. Given the skewness, extreme
observations, unequal group sizes, and differences in variability
observed in the regional distributions, a nonparametric Kruskal-Wallis
test was conducted. The test produced a chi-squared statistic of 56.448
with 24 degrees of freedom and a p-value of 0.0001991. Because the
p-value is below the significance level of 0.05, we reject the null
hypothesis and conclude that there is statistically significant evidence
that the distribution of population-adjusted healthcare facility
availability differs across regions. Unlike the previous analysis of
administrative council types, which found no statistically significant
differences (p = 0.3977), these results suggest that geographic location
may be a more informative dimension for understanding healthcare
infrastructure inequalities. However, the overall test does not identify
which specific regional differences are statistically significant, and
the small number of councils represented in several regions warrants
caution when interpreting the approximate p-value. From a policy
perspective, these findings highlight the importance of geographically
targeted healthcare investments, particularly in regions with
comparatively low population-adjusted facility availability.
Nevertheless, facility availability alone does not capture healthcare
accessibility, service quality, staffing capacity, or the specific
healthcare needs of local populations. Consequently, regional
infrastructure planning should incorporate these additional indicators
to more effectively identify underserved communities and address
geographic inequalities.

Key takeaway: Geographic region is significantly associated with
healthcare facility availability, whereas administrative council type is
not statistically significant in the separate analysis. This provides
evidence that geographic disparities are an important dimension of
healthcare infrastructure inequality in Tanzania, although it does not
establish a causal relationship or demonstrate that geography is
independently more influential than council type.

## Relationship Between Population and Healthcare Infrastructure

The exploratory scatterplot demonstrated a positive relationship between
council population size and the total number of healthcare facilities.
Nevertheless, considerable variation around the fitted regression line
suggests that population size alone may not adequately explain
healthcare infrastructure provision.

This section uses correlation analysis and simple linear regression to
quantify the relationship between population size and healthcare
infrastructure availability.

**Research Question:** Is council population size significantly
associated with the total number of healthcare facilities?

**Null Hypothesis (H0):** There is no linear relationship between
council population size and the total number of healthcare facilities
(beta_1 = 0).

**Alternative Hypothesis (HA):** There is a linear relationship between
council population size and the total number of healthcare facilities
(beta_1 != 0).

``` r
pearson_correlation <- cor.test(
  health_analysis$population,
  health_analysis$total_facilities,
  method = "pearson"
)

spearman_correlation <- cor.test(
  health_analysis$population,
  health_analysis$total_facilities,
  method = "spearman",
  exact = FALSE
)

pearson_correlation
```

    ## 
    ##  Pearson's product-moment correlation
    ## 
    ## data:  health_analysis$population and health_analysis$total_facilities
    ## t = 16.013, df = 127, p-value < 2.2e-16
    ## alternative hypothesis: true correlation is not equal to 0
    ## 95 percent confidence interval:
    ##  0.7510913 0.8679404
    ## sample estimates:
    ##       cor 
    ## 0.8177745

``` r
spearman_correlation
```

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  health_analysis$population and health_analysis$total_facilities
    ## S = 136345, p-value = 5.422e-15
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##       rho 
    ## 0.6188928

``` r
health_analysis <- health_analysis %>%
  mutate(
    population_10000 = population / 10000
  )

population_model <- lm(
  total_facilities ~ population_10000,
  data = health_analysis
)

summary(population_model)
```

    ## 
    ## Call:
    ## lm(formula = total_facilities ~ population_10000, data = health_analysis)
    ## 
    ## Residuals:
    ##    Min     1Q Median     3Q    Max 
    ## -40.73 -10.62  -2.03   8.84  66.08 
    ## 
    ## Coefficients:
    ##                  Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)      17.89784    2.49906   7.162 5.71e-11 ***
    ## population_10000  1.11228    0.06946  16.013  < 2e-16 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 17.33 on 127 degrees of freedom
    ## Multiple R-squared:  0.6688, Adjusted R-squared:  0.6661 
    ## F-statistic: 256.4 on 1 and 127 DF,  p-value: < 2.2e-16

``` r
confint(population_model)
```

    ##                       2.5 %    97.5 %
    ## (Intercept)      12.9526500 22.843033
    ## population_10000  0.9748246  1.249734

``` r
par(mfrow = c(2, 2))

plot(population_model)
```

![](README_files/figure-gfm/population-regression-diagnostics-1.png)<!-- -->

``` r
library(lmtest)

# Test for normality of residuals
shapiro.test(residuals(population_model))
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  residuals(population_model)
    ## W = 0.96924, p-value = 0.004967

``` r
# Test for constant error variance
bptest(population_model)
```

    ## 
    ##  studentized Breusch-Pagan test
    ## 
    ## data:  population_model
    ## BP = 14.172, df = 1, p-value = 0.0001669

``` r
influence_results <- health_analysis %>%
  mutate(
    Cooks_Distance = cooks.distance(population_model),
    Standardized_Residual = rstandard(population_model),
    Leverage = hatvalues(population_model)
  ) %>%
  select(
    region,
    council,
    council_type,
    population,
    total_facilities,
    Cooks_Distance,
    Standardized_Residual,
    Leverage
  ) %>%
  arrange(desc(Cooks_Distance))

head(influence_results, 10) %>%
  kable(
    digits = 4,
    caption = "Potentially Influential Councils"
  )
```

| region | council | council_type | population | total_facilities | Cooks_Distance | Standardized_Residual | Leverage |
|:---|:---|:---|---:|---:|---:|---:|---:|
| Dar es Salaam | Kinondoni MC | Municipal | 1775049 | 242 | 1.0683 | 1.9302 | 0.3645 |
| Dar es Salaam | Ilala MC | Municipal | 1220611 | 199 | 0.7002 | 2.8348 | 0.1484 |
| Dar es Salaam | Temeke MC | Municipal | 1368881 | 135 | 0.6263 | -2.2631 | 0.1965 |
| Geita | Geita DC | District | 807619 | 67 | 0.1586 | -2.4132 | 0.0516 |
| Rukwa | Sumbawanga DC | District | 305846 | 118 | 0.0578 | 3.8281 | 0.0078 |
| Njombe | Njombe DC | District | 85747 | 74 | 0.0525 | 2.7060 | 0.0141 |
| Kagera | Muleba DC | District | 540310 | 43 | 0.0386 | -2.0380 | 0.0182 |
| Mwanza | Sengerema DC | District | 663034 | 67 | 0.0331 | -1.4445 | 0.0307 |
| Ruvuma | Mbinga DC | District | 353683 | 93 | 0.0184 | 2.0724 | 0.0085 |
| Kigoma | Kigoma DC | District | 211566 | 76 | 0.0174 | 2.0034 | 0.0086 |

Potentially Influential Councils

The correlation and regression analyses were conducted to determine
whether healthcare infrastructure is distributed in accordance with
population size across Tanzania’s 129 matched administrative councils in
2012. Pearson’s correlation coefficient revealed a strong positive
linear relationship between council population and the total number of
healthcare facilities (r = 0.818, p \< 0.001), with a 95% confidence
interval of (0.751, 0.868). Spearman’s rank correlation also identified
a statistically significant positive relationship (ρ = 0.619, p \<
0.001), confirming that more populous councils generally contain more
healthcare facilities. However, the noticeably lower Spearman
correlation suggests that the strength of the Pearson correlation may be
partly influenced by exceptionally populous councils. The simple linear
regression model further supports this relationship, producing an
estimated slope coefficient of 1.112, indicating that each additional
10,000 residents is associated with approximately 1.11 additional
healthcare facilities. The conventional 95% confidence interval for this
coefficient ranges from 0.975 to 1.250 facilities, while the overall
regression model is statistically significant (F(1, 127) = 256.4, p \<
0.001). The model’s R-squared value of 0.6688 indicates that population
size explains approximately 66.9% of the observed variation in total
healthcare facility counts across councils. Nevertheless, the regression
diagnostics reveal several important violations of model assumptions.
The residuals-versus-fitted plot suggests potential departures from
linearity, while the Q-Q plot demonstrates deviations from normality,
particularly in the upper tail. These observations are supported by the
statistically significant Shapiro-Wilk test (W = 0.969, p = 0.00497).
Additionally, the scale-location plot demonstrates increasing residual
variability as fitted values increase, and the Breusch-Pagan test
confirms significant heteroskedasticity (BP = 14.172, p = 0.000167).
These violations reduce confidence in the conventional regression
standard errors, confidence intervals, and significance tests. The
influence analysis also identifies three municipal councils in Dar es
Salaam—Kinondoni, Ilala, and Temeke—as particularly influential
observations, with Cook’s distance values of 1.068, 0.700, and 0.626,
respectively. Their exceptionally large populations give them
considerable leverage over the estimated regression relationship. These
observations should not automatically be removed because they represent
genuine and substantively important characteristics of Tanzania’s
population distribution, but a sensitivity analysis would help determine
how strongly they affect the model’s conclusions. Overall, the agreement
between the Pearson and Spearman correlations provides strong evidence
of a positive association between population size and healthcare
infrastructure, despite the limitations of the conventional linear
regression model. However, this relationship does not necessarily
indicate that healthcare facilities are distributed equitably or
proportionally to population size. From a policy perspective, these
findings suggest that population size is an important consideration in
healthcare infrastructure allocation but does not fully account for
differences in facility availability. Geographic location, historical
investment patterns, transportation infrastructure, and socioeconomic
conditions may also contribute to these disparities, although their
effects are not directly established by this analysis.

Key takeaway: More populous councils generally have more healthcare
facilities, and population size explains approximately two-thirds of the
variation in facility counts. However, significant assumption violations
and influential observations mean that further sensitivity analysis is
necessary before relying on the regression estimates for policy
recommendations. Furthermore, having more facilities in absolute terms
does not necessarily translate into greater healthcare availability per
resident.

## Multiple Linear Regression of Healthcare Infrastructure

Although population size is expected to be an important predictor of
healthcare infrastructure provision, administrative differences may also
contribute to variation in facility availability.

This analysis extends the simple linear regression model by
incorporating administrative council type as an additional categorical
predictor. Comparing the two models allows us to investigate whether
administrative classification provides additional explanatory value
after accounting for population size.

**Research Question:** Does administrative council type explain
additional variation in the total number of healthcare facilities after
accounting for population size?

**Null Hypothesis (H0):** Administrative council type does not provide
additional explanatory value after accounting for population size.

**Alternative Hypothesis (HA):** Administrative council type provides
additional explanatory value after accounting for population size.

``` r
health_analysis$council_type <- relevel(
  health_analysis$council_type,
  ref = "District"
)

multiple_model <- lm(
  total_facilities ~ population_10000 + council_type,
  data = health_analysis
)

summary(multiple_model)
```

    ## 
    ## Call:
    ## lm(formula = total_facilities ~ population_10000 + council_type, 
    ##     data = health_analysis)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -41.541  -9.292  -2.243   8.502  65.198 
    ## 
    ## Coefficients:
    ##                       Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)           18.82807    2.60113   7.238 4.17e-11 ***
    ## population_10000       1.11083    0.07253  15.316  < 2e-16 ***
    ## council_typeCity      -2.90825   12.42613  -0.234    0.815    
    ## council_typeMunicipal -3.50649    4.66474  -0.752    0.454    
    ## council_typeTown      -9.84793    8.05556  -1.223    0.224    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 17.4 on 124 degrees of freedom
    ## Multiple R-squared:  0.674,  Adjusted R-squared:  0.6635 
    ## F-statistic:  64.1 on 4 and 124 DF,  p-value: < 2.2e-16

``` r
confint(multiple_model)
```

    ##                           2.5 %    97.5 %
    ## (Intercept)            13.67970 23.976436
    ## population_10000        0.96728  1.254377
    ## council_typeCity      -27.50305 21.686541
    ## council_typeMunicipal -12.73932  5.726337
    ## council_typeTown      -25.79214  6.096281

``` r
anova(
  population_model,
  multiple_model
)
```

    ## Analysis of Variance Table
    ## 
    ## Model 1: total_facilities ~ population_10000
    ## Model 2: total_facilities ~ population_10000 + council_type
    ##   Res.Df   RSS Df Sum of Sq      F Pr(>F)
    ## 1    127 38144                           
    ## 2    124 37535  3    608.79 0.6704 0.5718

``` r
regression_comparison <- tibble(
  Model = c(
    "Population Only",
    "Population and Council Type"
  ),
  R_Squared = c(
    summary(population_model)$r.squared,
    summary(multiple_model)$r.squared
  ),
  Adjusted_R_Squared = c(
    summary(population_model)$adj.r.squared,
    summary(multiple_model)$adj.r.squared
  ),
  Residual_Standard_Error = c(
    summary(population_model)$sigma,
    summary(multiple_model)$sigma
  ),
  AIC = c(
    AIC(population_model),
    AIC(multiple_model)
  ),
  Training_RMSE = c(
    sqrt(mean(residuals(population_model)^2)),
    sqrt(mean(residuals(multiple_model)^2))
  )
)

kable(
  regression_comparison,
  digits = 4,
  caption = "Comparison of Statistical Regression Models"
)
```

| Model | R_Squared | Adjusted_R_Squared | Residual_Standard_Error | AIC | Training_RMSE |
|:---|---:|---:|---:|---:|---:|
| Population Only | 0.6688 | 0.6661 | 17.3305 | 1106.007 | 17.1956 |
| Population and Council Type | 0.6740 | 0.6635 | 17.3984 | 1109.931 | 17.0578 |

Comparison of Statistical Regression Models

``` r
par(mfrow = c(2, 2))

plot(multiple_model)
```

![](README_files/figure-gfm/multiple-regression-diagnostics-1.png)<!-- -->

``` r
shapiro.test(residuals(multiple_model))
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  residuals(multiple_model)
    ## W = 0.96591, p-value = 0.002479

``` r
bptest(multiple_model)
```

    ## 
    ##  studentized Breusch-Pagan test
    ## 
    ## data:  multiple_model
    ## BP = 18.159, df = 4, p-value = 0.001149

``` r
health_analysis <- health_analysis %>%
  mutate(
    predicted_facilities = predict(multiple_model),
    facility_residual = total_facilities - predicted_facilities
  )

ggplot(
  health_analysis,
  aes(
    x = predicted_facilities,
    y = total_facilities,
    color = council_type
  )
) +
  geom_point(size = 2.5, alpha = 0.7) +
  geom_abline(
    intercept = 0,
    slope = 1,
    linetype = "dashed",
    color = "black"
  ) +
  labs(
    title = "Observed versus Fitted Healthcare Facility Counts",
    subtitle = "Multiple linear regression model",
    x = "Fitted Number of Healthcare Facilities",
    y = "Observed Number of Healthcare Facilities",
    color = "Council Type"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/regression-predicted-observed-1.png)<!-- -->
The multiple linear regression analysis was conducted to determine
whether administrative council type contributes to explaining
differences in healthcare infrastructure beyond the effect of population
size alone. The overall regression model was statistically significant
(F(4, 124) = 64.1, p \< 0.001), explaining approximately 67.4% of the
observed variation in healthcare facility counts across Tanzania’s 129
matched administrative councils. Population size remained a strong and
statistically significant predictor of healthcare infrastructure (β =
1.111, p \< 0.001), indicating that, after controlling for council type,
each additional 10,000 residents is associated with approximately 1.11
additional healthcare facilities. The conventional 95% confidence
interval for this coefficient ranges from 0.967 to 1.254 facilities.
Using district councils as the reference category, city councils were
estimated to have approximately 2.91 fewer facilities (p = 0.815),
municipal councils 3.51 fewer facilities (p = 0.454), and town councils
9.85 fewer facilities (p = 0.224) than district councils of equivalent
population size. However, none of these differences were statistically
significant, and all three corresponding confidence intervals included
zero. The nested-model F-test further indicated that adding council type
did not significantly improve model fit compared with the
population-only regression model (F(3, 124) = 0.6704, p = 0.5718).
Although the inclusion of council type increased R-squared slightly from
0.6688 to 0.6740, representing an improvement of only 0.52 percentage
points, adjusted R-squared decreased from 0.6661 to 0.6635, while AIC
increased from 1106.007 to 1109.931. Similarly, the residual standard
error increased slightly from 17.33 to 17.40 facilities, while the
training RMSE decreased only marginally from 17.20 to 17.06 facilities.
Collectively, these measures suggest that the additional complexity
introduced by council type provides little meaningful improvement in
explanatory performance, making the population-only model preferable on
the basis of parsimony. Nevertheless, the regression diagnostics reveal
that including council type does not resolve the assumption violations
identified in the previous analysis. The residuals-versus-fitted plot
continues to exhibit a nonlinear pattern, while the Q-Q plot and
statistically significant Shapiro-Wilk test (W = 0.966, p = 0.00248)
indicate departures from residual normality. The scale-location plot
demonstrates increasing residual variability, supported by the
statistically significant Breusch-Pagan test (BP = 18.159, p = 0.00115),
confirming that heteroskedasticity remains present. Consequently, the
conventional confidence intervals, coefficient significance tests, and
nested-model F-test should be interpreted cautiously. The
observed-versus-fitted plot further illustrates that, although the model
captures the general relationship between population and healthcare
infrastructure, substantial discrepancies remain between observed and
fitted facility counts for several councils. Overall, these findings
suggest that population size is a substantially stronger explanatory
variable than administrative council classification within the models
examined. This is consistent with the earlier Kruskal-Wallis analysis,
which found no statistically significant differences in
population-adjusted healthcare availability across council types. In
contrast, the statistically significant regional differences identified
in Section 36.4 suggest that geographic location may warrant greater
attention when investigating healthcare inequalities. From a policy
perspective, these findings indicate that administrative classification
alone may be insufficient for identifying underserved communities and
that resource allocation decisions should consider population-adjusted
facility availability alongside regional disparities and local
healthcare needs.

Key takeaway: Adding administrative council type does not meaningfully
improve the regression model or resolve its assumption violations. The
simpler population-only model is therefore preferable among these two
specifications, although further sensitivity analysis is necessary to
establish the robustness of the statistical conclusions. Neither model
establishes whether healthcare infrastructure is distributed equitably
across Tanzania.

## Identification of Potential Healthcare Infrastructure Gaps

To translate the statistical findings into policy-relevant insights, the
residuals from the multiple linear regression model are used to identify
councils with fewer healthcare facilities than estimated based on their
population size and administrative classification.

Negative residuals indicate that a council has fewer observed facilities
than estimated by the model, while positive residuals indicate that a
council has more observed facilities than estimated.

These residuals provide a relative measure of infrastructure provision
and can help identify councils that warrant further investigation.
However, model-estimated facility counts are not normative healthcare
requirements and should not be interpreted as definitive measures of
healthcare need or service adequacy.

``` r
infrastructure_gaps <- health_analysis %>%
  select(
    region,
    council,
    council_type,
    population,
    total_facilities,
    predicted_facilities,
    facility_residual,
    facilities_per_10000
  ) %>%
  arrange(facility_residual)

head(infrastructure_gaps, 10) %>%
  kable(
    digits = 2,
    caption = "Councils with the Largest Negative Facility Residuals"
  )
```

| region | council | council_type | population | total_facilities | predicted_facilities | facility_residual | facilities_per_10000 |
|:---|:---|:---|---:|---:|---:|---:|---:|
| Geita | Geita DC | District | 807619 | 67 | 108.54 | -41.54 | 0.83 |
| Kagera | Muleba DC | District | 540310 | 43 | 78.85 | -35.85 | 0.80 |
| Dar es Salaam | Temeke MC | Municipal | 1368881 | 135 | 167.38 | -32.38 | 0.99 |
| Kagera | Biharamulo DC | District | 323486 | 28 | 54.76 | -26.76 | 0.87 |
| Mwanza | Sengerema DC | District | 663034 | 67 | 92.48 | -25.48 | 1.01 |
| Manyara | Kiteto DC | District | 244669 | 21 | 46.01 | -25.01 | 0.86 |
| Tabora | Nzega DC | District | 502252 | 50 | 74.62 | -24.62 | 1.00 |
| Mwanza | Kwimba DC | District | 406509 | 40 | 63.98 | -23.98 | 0.98 |
| Mara | Tarime DC | District | 339693 | 33 | 56.56 | -23.56 | 0.97 |
| Manyara | Hanang DC | District | 275990 | 26 | 49.49 | -23.49 | 0.94 |

Councils with the Largest Negative Facility Residuals

``` r
infrastructure_gaps %>%
  slice_head(n = 10) %>%
  mutate(
    council_label = paste(council, region, sep = " — "),
    estimated_gap = -facility_residual
  ) %>%
  ggplot(
    aes(
      x = reorder(council_label, estimated_gap),
      y = estimated_gap
    )
  ) +
  geom_col(fill = "firebrick", alpha = 0.8) +
  coord_flip() +
  labs(
    title = "Councils with the Largest Estimated Infrastructure Gaps",
    subtitle = "Relative to population and administrative council type",
    x = "Council",
    y = "Model-Estimated Facilities Minus Observed Facilities"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/infrastructure-gap-visualization-1.png)<!-- -->
The residual analysis was conducted to identify administrative councils
in Tanzania where observed healthcare infrastructure falls substantially
below the levels predicted by the multiple linear regression model,
accounting for population size and administrative council type. Negative
residuals indicate that a council has fewer healthcare facilities than
expected based on the relationship estimated from the 129 matched
councils. Geita District Council exhibited the largest negative
residual, with only 67 observed healthcare facilities compared to
approximately 108.54 predicted facilities, representing an estimated
infrastructure gap of 41.54 facilities. Muleba District Council in
Kagera followed with 43 observed facilities compared to 78.85 predicted
facilities, resulting in a negative residual of 35.85, while Temeke
Municipal Council in Dar es Salaam recorded 135 observed facilities
compared to 167.38 predicted facilities, representing a gap of 32.38
facilities. Other councils exhibiting substantial negative residuals
include Biharamulo, Sengerema, Kiteto, Nzega, Kwimba, Tarime, and
Hanang, each with approximately 23 to 27 fewer facilities than
predicted. Notably, nine of the ten councils with the largest estimated
infrastructure gaps are classified as district councils, although this
pattern should be interpreted cautiously given the predominance of
district councils in the dataset and the previously established lack of
statistically significant differences across administrative council
types. Furthermore, all ten councils have approximately one or fewer
healthcare facilities per 10,000 residents, providing additional
descriptive evidence of relatively limited healthcare infrastructure in
relation to population size. The geographic distribution of these
councils is particularly important, as Kagera, Mwanza, and Manyara each
contain two of the ten councils with the largest negative residuals.
This pattern is consistent with the regional disparities identified in
Section 36.4, suggesting that healthcare infrastructure inequalities may
be geographically concentrated rather than evenly distributed across
Tanzania. However, the presence of Temeke Municipal Council among the
largest estimated infrastructure gaps demonstrates that relatively
limited healthcare availability is not exclusively a concern for
district councils or less urbanized areas. From a methodological
perspective, these residuals represent deviations from a statistical
benchmark rather than definitive measurements of healthcare shortages.
Given the heteroskedasticity, departures from residual normality, and
potential influential observations identified in the preceding
regression analysis, the magnitude and ranking of these estimated gaps
should be interpreted cautiously. Additionally, the model does not
account for differences in facility capacity, staffing, service quality,
transportation accessibility, or local healthcare demand. From a policy
perspective, the findings provide a preliminary, data-driven framework
for identifying councils that may warrant further investigation and
targeted infrastructure investment. Rather than allocating healthcare
resources solely according to administrative classification or absolute
population size, policymakers could incorporate population-adjusted
facility availability and model-based infrastructure gaps alongside more
comprehensive assessments of local healthcare needs.

Key takeaway: Geita, Muleba, and Temeke exhibit the largest estimated
healthcare infrastructure gaps relative to their population size and
administrative classification. These findings translate the preceding
statistical analysis into potentially actionable policy insights,
identifying specific councils for further investigation without assuming
that model-predicted facility counts represent objectively adequate
levels of healthcare provision.

``` r
statistical_summary <- tibble(
  Research_Question = c(
    "Healthcare availability by council type",
    "Healthcare availability by region",
    "Population and total healthcare facilities",
    "Additional explanatory value of council type"
  ),
  Statistical_Test = c(
    "Kruskal-Wallis",
    "Kruskal-Wallis",
    "Simple Linear Regression",
    "Partial F-test"
  ),
  P_Value = c(
    council_type_test$p.value,
    regional_test$p.value,
    summary(population_model)$coefficients[
      "population_10000", "Pr(>|t|)"
    ],
    anova(population_model, multiple_model)[2, "Pr(>F)"]
  )
) %>%
  mutate(
    Decision = ifelse(
      P_Value < 0.05,
      "Reject H0",
      "Fail to Reject H0"
    ),
    P_Value = format.pval(
      P_Value,
      digits = 4,
      eps = 0.0001
    )
  )

kable(
  statistical_summary,
  caption = "Summary of Statistical Hypothesis Testing"
)
```

| Research_Question | Statistical_Test | P_Value | Decision |
|:---|:---|:---|:---|
| Healthcare availability by council type | Kruskal-Wallis | 0.3976732 | Fail to Reject H0 |
| Healthcare availability by region | Kruskal-Wallis | 0.0001991 | Reject H0 |
| Population and total healthcare facilities | Simple Linear Regression | \< 1e-04 | Reject H0 |
| Additional explanatory value of council type | Partial F-test | 0.5717727 | Fail to Reject H0 |

Summary of Statistical Hypothesis Testing

The summary of statistical hypothesis testing integrates the preceding
analyses to evaluate the primary research questions concerning the
distribution of healthcare infrastructure across Tanzania’s
administrative councils. At a significance level of 0.05, two of the
four statistical tests resulted in the rejection of their respective
null hypotheses. The Kruskal-Wallis test examining healthcare
availability across administrative council types was not statistically
significant (p = 0.3977), indicating insufficient evidence that
population-adjusted healthcare facility availability differs
systematically among district, municipal, city, and town councils. In
contrast, the Kruskal-Wallis test examining regional differences was
statistically significant (p = 0.0001991), providing strong evidence
that the distribution of healthcare facilities per 10,000 residents
differs across Tanzania’s regions. This distinction suggests that
geographic location may be more informative than administrative
classification when investigating inequalities in healthcare
infrastructure, although the regional test does not establish which
specific regions differ significantly from one another. The simple
linear regression analysis also identified a statistically significant
positive relationship between population size and total healthcare
facility counts (p \< 0.001), demonstrating that more populous councils
generally contain greater numbers of healthcare facilities. However,
this relationship does not necessarily indicate that healthcare
infrastructure is distributed proportionally or equitably relative to
population size. The partial F-test comparing the population-only
regression model with the multiple regression model incorporating
council type was not statistically significant (p = 0.5718), indicating
insufficient evidence that administrative classification provides
additional explanatory value after accounting for population size. These
findings are consistent with the descriptive visualizations, correlation
analyses, and regression model comparisons presented throughout this
section. Nevertheless, the violations of regression assumptions,
particularly heteroskedasticity and departures from residual normality,
require caution when interpreting conventional regression-based
significance tests. Collectively, the statistical findings suggest that
population size is an important predictor of absolute healthcare
infrastructure, while regional disparities remain evident when
healthcare availability is standardized by population. From a policy
perspective, these results support the importance of geographically
targeted assessments of healthcare infrastructure rather than relying
exclusively on population totals or administrative classifications when
identifying potentially underserved communities. The findings also
establish a foundation for subsequent modeling and evaluation, which can
investigate whether alternative analytical approaches improve predictive
performance and the reliability of these conclusions.

# 6. Machine Learning

## 6.1 Predicting Healthcare Infrastructure

The objective of this machine learning component is to evaluate whether
population size can be used to predict the number of healthcare
facilities across administrative councils in Tanzania. While the
previous statistical analysis examined the strength and significance of
this relationship, this section focuses on the model’s ability to make
predictions for previously unseen observations.

A supervised learning approach using linear regression was selected
because the target variable is quantitative and the previous analysis
identified population as a strong predictor of healthcare
infrastructure. Council type was not included because it did not
significantly improve the explanatory performance of the regression
model.

The dataset is divided into training and testing subsets, allowing the
model to learn from one portion of the data and be evaluated using
observations that were not used during model development.

``` r
ml_data <- health_analysis %>%
  select(
    region,
    council,
    population_10000,
    total_facilities
  ) %>%
  na.omit()

dim(ml_data)
```

    ## [1] 129   4

``` r
summary(ml_data)
```

    ##          region        council    population_10000  total_facilities
    ##  Tanga      : 9   Length   :129   Min.   :  4.644   Min.   :  7.00  
    ##  Mbeya      : 8   N.unique :129   1st Qu.: 17.869   1st Qu.: 33.00  
    ##  Kagera     : 7   N.blank  :  0   Median : 24.942   Median : 45.00  
    ##  Kilimanjaro: 7   Min.nchar:  6   Mean   : 28.492   Mean   : 49.59  
    ##  Pwani      : 7   Max.nchar: 15   3rd Qu.: 32.028   3rd Qu.: 61.00  
    ##  Arusha     : 6                   Max.   :177.505   Max.   :242.00  
    ##  (Other)    :85

## 6.2 Training and Testing Data

``` r
set.seed(123)

training_indices <- sample(
  seq_len(nrow(ml_data)),
  size = floor(0.80 * nrow(ml_data))
)

training_data <- ml_data[training_indices, ]
testing_data <- ml_data[-training_indices, ]

split_summary <- data.frame(
  Dataset = c("Training", "Testing", "Total"),
  Observations = c(
    nrow(training_data),
    nrow(testing_data),
    nrow(ml_data)
  ),
  Percentage = round(
    c(
      nrow(training_data),
      nrow(testing_data),
      nrow(ml_data)
    ) / nrow(ml_data) * 100,
    2
  )
)

knitr::kable(
  split_summary,
  caption = "Machine Learning Training and Testing Split"
)
```

| Dataset  | Observations | Percentage |
|:---------|-------------:|-----------:|
| Training |          103 |      79.84 |
| Testing  |           26 |      20.16 |
| Total    |          129 |     100.00 |

Machine Learning Training and Testing Split

## 6.3 Model Training

``` r
ml_model <- lm(
  total_facilities ~ population_10000,
  data = training_data
)

summary(ml_model)
```

    ## 
    ## Call:
    ## lm(formula = total_facilities ~ population_10000, data = training_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -40.755 -10.320  -3.210   9.507  47.223 
    ## 
    ## Coefficients:
    ##                  Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)      17.15790    2.58382   6.641 1.59e-09 ***
    ## population_10000  1.12178    0.06974  16.085  < 2e-16 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 16.98 on 101 degrees of freedom
    ## Multiple R-squared:  0.7192, Adjusted R-squared:  0.7165 
    ## F-statistic: 258.7 on 1 and 101 DF,  p-value: < 2.2e-16

## 6.4 Generating Predictions

``` r
testing_data <- testing_data %>%
  mutate(
    predicted_facilities = predict(
      ml_model,
      newdata = testing_data
    ),
    prediction_error = total_facilities -
      predicted_facilities
  )

testing_data %>%
  select(
    region,
    council,
    total_facilities,
    predicted_facilities,
    prediction_error
  ) %>%
  head(10) %>%
  knitr::kable(
    digits = 2,
    caption = "Sample Healthcare Facility Predictions"
  )
```

|  | region | council | total_facilities | predicted_facilities | prediction_error |
|:---|:---|:---|---:|---:|---:|
| 1 | Arusha | Arusha DC | 66 | 53.41 | 12.59 |
| 2 | Arusha | Karatu DC | 46 | 42.98 | 3.02 |
| 11 | Dodoma | Kongwa DC | 52 | 51.93 | 0.07 |
| 18 | Iringa | Kilolo DC | 51 | 41.63 | 9.37 |
| 19 | Iringa | Mufindi DC | 67 | 46.98 | 20.02 |
| 24 | Kagera | Karagwe DC | 59 | 54.40 | 4.60 |
| 28 | Kagera | Ngara DC | 55 | 53.06 | 1.94 |
| 33 | Kigoma | Kigoma DC | 76 | 40.89 | 35.11 |
| 37 | Kilimanjaro | Siha DC | 24 | 30.21 | -6.21 |
| 44 | Lindi | Nachingwea DC | 37 | 37.18 | -0.18 |

Sample Healthcare Facility Predictions

The supervised machine learning model was developed using a dataset of
129 Tanzanian administrative councils, with 103 observations (79.84%)
allocated to the training set and 26 observations (20.16%) reserved for
testing. The linear regression model identified a strong positive
relationship between population size and healthcare infrastructure, with
an estimated coefficient of 1.122, indicating that councils with an
additional 10,000 residents are predicted to have approximately 1.12
additional healthcare facilities. The model explained 71.92% of the
variation in healthcare facility counts within the training dataset
(R-squared = 0.7192), with an adjusted R-squared of 0.7165. These
findings are consistent with the earlier statistical analysis,
reinforcing the importance of population size in explaining healthcare
infrastructure distribution. However, predictions for the testing
dataset reveal considerable variation in predictive accuracy across
individual councils. For example, the model accurately predicted 51.93
facilities in Kongwa DC compared to the observed 52 facilities and 37.18
facilities in Nachingwea DC compared to the observed 37 facilities. In
contrast, the model substantially underestimated healthcare
infrastructure in Kigoma DC, predicting 40.89 facilities compared to the
observed 76, and Mufindi DC, predicting 46.98 facilities compared to the
observed 67. The model also overestimated facility availability in Siha
DC, predicting 30.21 facilities compared to the observed 24. These
discrepancies suggest that although population is a useful predictor of
healthcare infrastructure, it does not fully capture the factors
influencing facility distribution across Tanzania. Regional
characteristics, historical infrastructure investment, government
resource allocation, and socioeconomic conditions may contribute to
these differences, although these factors were not directly tested. From
a policy perspective, population-based predictions provide a useful
preliminary benchmark for healthcare infrastructure planning but should
not be interpreted as definitive estimates of healthcare needs.
Furthermore, the relatively small testing dataset and previously
identified regression assumption violations warrant caution when
interpreting model performance. Formal evaluation using the complete
testing dataset is therefore necessary to determine how effectively the
model generalizes to observations outside the training sample.

## 6.5 Model Evaluation

The predictive performance of the linear regression model is evaluated
using the testing dataset. Three evaluation metrics are used: Root Mean
Squared Error (RMSE), Mean Absolute Error (MAE), and R-squared. These
metrics assess the magnitude of prediction errors and the model’s
ability to explain variation in healthcare facility counts for
observations not used during training.

``` r
ml_rmse <- sqrt(mean(
  (testing_data$total_facilities -
     testing_data$predicted_facilities)^2
))

ml_mae <- mean(abs(
  testing_data$total_facilities -
    testing_data$predicted_facilities
))

ml_r_squared <- 1 - (
  sum((testing_data$total_facilities -
         testing_data$predicted_facilities)^2) /
  sum((testing_data$total_facilities -
         mean(testing_data$total_facilities))^2)
)

ml_performance <- data.frame(
  Metric = c(
    "Root Mean Squared Error (RMSE)",
    "Mean Absolute Error (MAE)",
    "Testing R-squared"
  ),
  Value = c(
    ml_rmse,
    ml_mae,
    ml_r_squared
  )
)

knitr::kable(
  ml_performance,
  digits = 4,
  caption = "Machine Learning Model Performance"
)
```

| Metric                         |   Value |
|:-------------------------------|--------:|
| Root Mean Squared Error (RMSE) | 18.6533 |
| Mean Absolute Error (MAE)      | 12.4654 |
| Testing R-squared              |  0.1847 |

Machine Learning Model Performance

``` r
ggplot(
  testing_data,
  aes(
    x = predicted_facilities,
    y = total_facilities
  )
) +
  geom_point(
    color = "steelblue",
    size = 3,
    alpha = 0.8
  ) +
  geom_abline(
    intercept = 0,
    slope = 1,
    linetype = "dashed",
    color = "red"
  ) +
  labs(
    title = "Observed versus Predicted Healthcare Facilities",
    subtitle = "Machine learning performance on the testing dataset",
    x = "Predicted Number of Healthcare Facilities",
    y = "Observed Number of Healthcare Facilities"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/machine-learning-performance-plot-1.png)<!-- -->
The evaluation of the linear regression model using the 26 previously
unseen testing observations reveals considerably weaker predictive
performance than suggested by the training results. The model produced a
Root Mean Squared Error (RMSE) of 18.65 facilities and a Mean Absolute
Error (MAE) of 12.47 facilities, indicating that predictions differed
from observed healthcare facility counts by approximately 12.47
facilities on average in absolute terms. The higher RMSE relative to the
MAE indicates that several larger prediction errors contributed
disproportionately to overall model performance. Furthermore, the
testing R-squared of 0.1847 indicates that the model accounted for only
approximately 18.47% of the variation in healthcare facility counts
relative to the testing-set mean, compared to 71.92% within the training
dataset. This substantial decline demonstrates limited generalizability
across the selected training and testing samples. The observed versus
predicted scatterplot reinforces these findings, as several observations
fall considerably above or below the reference line representing perfect
prediction. For example, one council with approximately 118 healthcare
facilities was predicted to have only 51 facilities, illustrating the
model’s inability to capture certain substantial differences in
infrastructure availability. Although the earlier statistical analysis
established a strong positive relationship between population size and
healthcare facility counts, the machine learning results demonstrate
that statistical significance does not necessarily translate into strong
predictive performance. Population size alone is therefore insufficient
for reliably predicting healthcare infrastructure across Tanzanian
councils. Additional variables, such as regional investment, government
expenditure, geographic accessibility, and socioeconomic conditions, may
improve predictive accuracy in future research. Given the relatively
small testing dataset and reliance on a single training-testing split,
these findings should be interpreted cautiously. From a policy
perspective, the model is most appropriately used as a preliminary
analytical benchmark rather than a standalone tool for determining
healthcare infrastructure allocation.

# 7. Key Findings and Policy Implications

## 7.1 Summary of Key Findings

The exploratory data analysis, statistical hypothesis testing, and
supervised machine learning components of this project provide
complementary insights into the distribution of healthcare
infrastructure across Tanzania. The principal findings are summarized
below.

| Research Area | Key Finding | Policy Implication |
|----|----|----|
| Healthcare availability by council type | No statistically significant differences in healthcare availability were detected across administrative council types (p = 0.3977). | Administrative classification alone may be insufficient for identifying underserved communities. |
| Regional healthcare inequalities | Healthcare availability differed significantly across regions (p = 0.0001991). | Infrastructure planning should account for regional disparities rather than relying exclusively on national averages. |
| Population and healthcare infrastructure | Population size was strongly positively associated with total healthcare facilities (r = 0.8178), explaining approximately 66.88% of the observed variation. | Population size provides a useful starting point for infrastructure planning but should not be the sole allocation criterion. |
| Additional explanatory value of council type | Including council type did not significantly improve the population-based regression model (p = 0.5718). | Additional socioeconomic, geographic, and institutional variables should be investigated to better understand infrastructure distribution. |
| Potential infrastructure gaps | Geita DC, Muleba DC, and Temeke MC exhibited the largest negative facility residuals relative to model expectations. | These councils represent potential priorities for further investigation into healthcare infrastructure needs. |
| Machine learning performance | The population-based predictive model achieved a testing R-squared of 0.1847, an RMSE of 18.65 facilities, and an MAE of 12.47 facilities. | Population-based predictions should be supplemented with additional indicators before informing resource allocation decisions. |

## 7.2 Policy Implications

The findings of this project highlight the importance of adopting a
multidimensional approach to healthcare infrastructure planning in
Tanzania. Although population size is strongly associated with the
distribution of healthcare facilities, significant regional differences
and limited out-of-sample predictive performance suggest that population
alone cannot adequately explain existing infrastructure patterns. The
absence of statistically significant differences across administrative
council types further indicates that broad administrative
classifications may overlook important inequalities between individual
communities. Consequently, policymakers should consider incorporating
regional characteristics, geographic accessibility, socioeconomic
conditions, existing healthcare capacity, and historical infrastructure
investment into resource allocation decisions. The identification of
councils with substantially fewer healthcare facilities than predicted
by their population and administrative characteristics provides a useful
starting point for targeted investigation. In particular, councils such
as Geita DC, Muleba DC, and Temeke MC may benefit from further
assessments of healthcare infrastructure availability and community
needs. However, these estimated infrastructure gaps represent deviations
from observed national patterns rather than definitive measures of unmet
healthcare demand. Facility counts do not necessarily reflect service
quality, staffing availability, operational capacity, or the ability of
residents to access healthcare services. Ultimately, the findings
demonstrate how statistical analysis and predictive modeling can support
evidence-based healthcare planning while emphasizing the importance of
combining quantitative evidence with local knowledge and broader
indicators of healthcare accessibility.

# 8. Limitations and Future Research

## 8.1 Data Limitations

Although this project provides valuable insights into the distribution
of healthcare infrastructure across Tanzania, several data limitations
must be considered when interpreting the findings. First, the final
analytical dataset included 129 councils, meaning that not all councils
represented in the original population and healthcare datasets could be
incorporated into the analysis. Differences in administrative
boundaries, council naming conventions, and data availability
complicated the integration of the datasets. Consequently, the councils
included in the final analysis may not be fully representative of
Tanzania as a whole, particularly if excluded councils systematically
differ in their demographic or healthcare characteristics. Additionally,
the analysis relies primarily on healthcare facility counts as a measure
of healthcare availability. While facility counts and
population-adjusted facility densities provide useful indicators of
infrastructure distribution, they do not capture differences in facility
size, staffing levels, medical equipment, medicine availability, service
quality, or operational capacity. A council with a relatively high
number of healthcare facilities may still experience substantial
barriers to effective healthcare delivery. Similarly, the analysis does
not account for travel distances, transportation infrastructure, or the
geographic distribution of facilities within individual councils.
Therefore, the findings should be interpreted as an assessment of
healthcare infrastructure availability rather than a comprehensive
evaluation of healthcare accessibility or healthcare outcomes.

## 8.2 Statistical and Methodological Limitations

Several statistical limitations also affect the interpretation of the
results. Although the simple and multiple linear regression models
explained approximately 66.88% and 67.40% of the observed variation in
healthcare facility counts, respectively, diagnostic testing identified
violations of important regression assumptions. The Shapiro-Wilk tests
indicated departures from residual normality, while the Breusch-Pagan
tests provided evidence of heteroskedasticity in both models. These
violations reduce confidence in the conventional standard errors,
confidence intervals, and hypothesis tests associated with the
regression estimates. Furthermore, the residual diagnostic plots and
Cook’s distance analysis identified several potentially influential
observations, particularly large municipal councils in Dar es Salaam,
including Kinondoni, Ilala, and Temeke. Their substantially larger
populations and healthcare systems may disproportionately influence the
estimated relationship between population and infrastructure.
Nevertheless, these observations were retained because they represent
genuine differences within Tanzania’s healthcare system rather than
established data errors. The machine learning analysis further
demonstrated the limitations of the population-based model, with the
R-squared declining from 0.7192 in the training dataset to 0.1847 in the
testing dataset. This substantial difference indicates that the model’s
strong explanatory performance within the training sample did not
translate into equally strong predictive performance on unseen
observations. However, because the evaluation relied on a single
training-testing split containing only 26 testing observations, the
reported performance metrics may be sensitive to the particular councils
selected. Finally, the observational nature of the data prevents causal
conclusions from being drawn about the determinants of healthcare
infrastructure distribution.

## 8.3 Future Research

Future research should expand upon this analysis by incorporating
additional demographic, socioeconomic, geographic, and institutional
variables that may help explain the observed inequalities in healthcare
infrastructure. Indicators such as poverty rates, population density,
government healthcare expenditure, road accessibility, urbanization,
healthcare workforce availability, and historical infrastructure
investment could provide a more comprehensive understanding of why
councils with comparable populations possess substantially different
numbers of healthcare facilities. The statistically significant regional
differences identified in this project suggest that regional
characteristics represent a particularly important area for further
investigation. Future studies could also examine changes in healthcare
infrastructure over time to determine whether existing inequalities are
increasing or decreasing and whether infrastructure investment is
keeping pace with population growth. From a methodological perspective,
repeated cross-validation could provide a more reliable assessment of
predictive performance, while alternative regression specifications and
transformations could address some of the assumption violations
identified in the current models. Finally, combining quantitative
infrastructure data with qualitative evidence from healthcare providers,
patients, and local government officials would help determine whether
the potential infrastructure gaps identified in councils such as Geita
DC, Muleba DC, and Temeke MC reflect genuine unmet healthcare needs.
Such an approach would strengthen the practical relevance of the
analysis and provide a more comprehensive foundation for evidence-based
healthcare policy.

# 9. Conclusion

This project investigated the distribution of healthcare infrastructure
across Tanzania to determine whether healthcare availability differs
across administrative council types and geographic regions, how
population size relates to healthcare infrastructure, and whether
statistical and machine learning techniques can identify potential
infrastructure inequalities. By integrating population census data with
healthcare facility records and applying the CRISP-DM framework, the
project transformed separate administrative datasets into a unified
analytical dataset containing 129 councils. Exploratory data analysis,
statistical hypothesis testing, regression modeling, and supervised
machine learning were subsequently used to examine both the distribution
of healthcare infrastructure and the factors associated with its
availability.

The findings reveal that healthcare infrastructure inequalities in
Tanzania are more complex than differences in administrative
classification alone. The Kruskal-Wallis test found no statistically
significant differences in population-adjusted healthcare availability
across council types (p = 0.3977), while the corresponding regional
analysis identified statistically significant differences across
geographic regions (p = 0.0001991). These findings suggest that broad
administrative classifications may be insufficient for understanding
healthcare infrastructure inequalities and that geographic variation
deserves greater attention. Population size emerged as an important
explanatory variable, exhibiting a strong positive Pearson correlation
with total healthcare facility counts (r = 0.8178). The simple linear
regression model explained approximately 66.88% of the observed
variation in healthcare infrastructure, with each additional 10,000
residents associated with approximately 1.11 additional healthcare
facilities. However, incorporating council type into the regression
model did not produce a statistically significant improvement in
explanatory performance (p = 0.5718), suggesting that administrative
classification provides limited additional explanatory information once
population size is considered. These findings should nevertheless be
interpreted in light of the regression assumption violations identified
during model assessment.

Despite the strong observed relationship between population and
healthcare infrastructure, the machine learning analysis demonstrated
that explanatory strength does not necessarily translate into predictive
accuracy. Although the population-based model achieved a training
R-squared of 0.7192, its testing R-squared declined to 0.1847, with a
Root Mean Squared Error of 18.65 facilities and a Mean Absolute Error of
12.47 facilities. These results indicate that population size alone
cannot reliably predict healthcare infrastructure availability across
unseen councils. This limitation is particularly important from a policy
perspective because allocating healthcare resources exclusively
according to population size risks overlooking communities whose
infrastructure needs are shaped by additional geographic, socioeconomic,
and institutional factors.

The residual analysis further illustrated the practical relevance of
these findings by identifying councils whose observed healthcare
infrastructure fell substantially below model expectations. Geita DC,
Muleba DC, and Temeke MC exhibited the largest negative residuals,
possessing approximately 42, 36, and 32 fewer healthcare facilities than
predicted by the multiple linear regression model, respectively. While
these differences should not be interpreted as definitive estimates of
the number of additional facilities required, they provide a useful
starting point for identifying communities that may warrant further
investigation. Importantly, the presence of both district and municipal
councils among those with the largest estimated infrastructure gaps
reinforces the conclusion that healthcare inequalities cannot be
adequately understood through a simple urban-rural or administrative
distinction.

Ultimately, this project demonstrates the value of combining exploratory
data analysis, statistical inference, and machine learning to
investigate real-world public policy challenges. Rather than identifying
a single determinant of healthcare infrastructure inequality, the
analysis highlights the limitations of simplified explanations and
emphasizes the need for more comprehensive approaches to healthcare
resource allocation. Population size provides an important foundation
for infrastructure planning, but regional disparities, local conditions,
healthcare capacity, and barriers to accessibility must also be
considered. By identifying existing patterns, evaluating statistical
relationships, assessing predictive limitations, and highlighting
potential infrastructure gaps, this project illustrates how data science
can contribute to more informed and equitable healthcare planning in
Tanzania. The broader implication is that effective healthcare policy
requires not only expanding the number of facilities but also ensuring
that infrastructure is distributed in ways that reflect the diverse
needs of the communities it is intended to serve.

# 10. References and Data Sources

## 10.1 Primary Data Sources

Ministry of Health, United Republic of Tanzania. (2012–2014).
*Distribution of Health Facilities by Location (Mgawanyo wa Vituo vya
Kutolea Huduma za Afya kwa Eneo).* openAFRICA.

[Access the Original Healthcare Facility
Dataset](https://open.africa/en/dataset/mgawanyo-wa-vituo-vya-kutolea-huduma-za-afya-kwa-eneo)

This dataset provides council-level information on the distribution of
dispensaries, health centres, and hospitals across Tanzania, categorized
by facility type and ownership. The 2012, 2013, and 2014 datasets were
used during data preparation and geographic harmonization, with the 2012
observations forming the basis of the primary statistical and predictive
analyses.

National Bureau of Statistics and Office of the Chief Government
Statistician, United Republic of Tanzania. (2013). *2012 Population and
Housing Census: Population Distribution by Administrative Areas.*

[Access the 2012 Population and Housing Census General
Report](https://www.nbs.go.tz/nbs/takwimu/census2012/Census_General_Report.zip)

This report provides demographic information across Tanzania’s
administrative areas. Council-level population statistics were
programmatically extracted from the original PDF report and integrated
with healthcare facility data to calculate population-adjusted measures
of healthcare infrastructure availability.

## 10.2 Software and Analytical Resources

All data preparation, visualization, statistical analysis, and
predictive modeling were conducted using R and RStudio through Posit
Cloud.

- [R Project for Statistical Computing](https://www.r-project.org/)
- [Posit Cloud](https://posit.cloud/)
- [R Markdown Documentation](https://rmarkdown.rstudio.com/)
- [dplyr Documentation](https://dplyr.tidyverse.org/)
- [ggplot2 Documentation](https://ggplot2.tidyverse.org/)
- [readr Documentation](https://readr.tidyverse.org/)
- [stringr Documentation](https://stringr.tidyverse.org/)
- [purrr Documentation](https://purrr.tidyverse.org/)
- [tibble Documentation](https://tibble.tidyverse.org/)
- [janitor Documentation](https://cran.r-project.org/package=janitor)
- [pdftools Documentation](https://cran.r-project.org/package=pdftools)
- [knitr Documentation](https://yihui.org/knitr/)
- [naniar Documentation](https://cran.r-project.org/package=naniar)
- [lmtest Documentation](https://cran.r-project.org/package=lmtest)

## 10.3 Data Availability and Reproducibility

The original healthcare facility datasets are archived within the
project’s GitHub repository because the original government download
links were inaccessible during the development of this tutorial. The
census report is obtained directly from Tanzania’s National Bureau of
Statistics.

The raw datasets, cleaned datasets, final analytical dataset, R Markdown
source code, visualizations, and explanatory documentation are available
through the project repository.

- [GitHub Project
  Repository](https://github.com/l-anathan/DS201-Tanzania-Healthcare-Inequalities)
- [Raw Data
  Files](https://github.com/l-anathan/DS201-Tanzania-Healthcare-Inequalities/tree/main/data/raw)
- [Processed Analytical
  Dataset](https://github.com/l-anathan/DS201-Tanzania-Healthcare-Inequalities/tree/main/data/processed)
- [Interactive Posit Cloud
  Tutorial](https://posit.cloud/content/13509907)

All derived variables, statistical results, predictive models, and
visualizations were generated through the analytical workflow documented
in this tutorial. The original data are attributed to their respective
publishing institutions.
