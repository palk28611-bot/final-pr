# COVID-19 Data Analysis and Visualization

**Author:** Krish  
**Guided by:** Girish Sir

---

## About the Project
This project studies trends in COVID-19 cases, deaths, recoveries and vaccination, and how government restrictions relate to spread. Six countries are compared: India, United States, Brazil, United Kingdom, Germany and Japan.

**Data sources**
- Our World in Data: cases, deaths, vaccination, Oxford stringency index
- Johns Hopkins CSSE: recoveries
- 21 January 2020 snapshot

**Tools:** Python, pandas, Matplotlib, Seaborn, Plotly

## 1. Day Zero: 21 January 2020 Snapshot
Blank cells mean nothing was reported, so they are summed as zero.

| Confirmed | Deaths | Recovered | Suspected | Hubei share of confirmed |
|---:|---:|---:|---:|---:|
| 332 | 6 | 25 | 169 | 81.3% |

![Confirmed cases on 21 January 2020](figures/01_snapshot.png)

## 2. Time Series Check
The data runs from **2020-01-01 to 2024-08-14** and covers **255 locations**.

| Column (six selected countries) | Share of missing values |
|---|---:|
| stringency_index | 35% |
| new_cases_smoothed_per_million | 9% |
| people_fully_vaccinated_per_hundred | 51% |

Reporting became weekly or stopped in many countries from 2023, so late values understate spread.

## 3. Trends Over Time
Daily charts stop at the end of the WHO global emergency (May 2023).

![Daily new cases](figures/02_cases.png)

![Daily new deaths](figures/03_deaths.png)

## 4. Country Comparison

![Country comparison](figures/04_comparison.png)

| Country | Total cases | Total deaths | Cases per million | Deaths per million | Case fatality ratio |
|---|---:|---:|---:|---:|---:|
| Brazil | 37,511,921 | 702,116 | 178,367.94 | 3,338.54 | 1.87% |
| Germany | 38,437,756 | 174,979 | 457,123.10 | 2,080.95 | 0.46% |
| India | 45,041,748 | 533,623 | 31,598.86 | 374.36 | 1.18% |
| Japan | 33,803,572 | 74,694 | 270,433.80 | 597.56 | 0.22% |
| United Kingdom | 24,974,629 | 232,112 | 366,308.00 | 3,404.43 | 0.93% |
| United States | 103,436,829 | 1,193,165 | 302,859.50 | 3,493.55 | 1.15% |

Reported totals depend heavily on testing and death registration, so compare countries with care.

## 5. Recoveries
Johns Hopkins stopped publishing recoveries in August 2021. The US and UK series are incomplete, so they are left out.

![Cumulative recoveries](figures/05_recoveries.png)

## 6. Vaccination

![People fully vaccinated](figures/06_vaccination.png)

## 7. Government Interventions
The stringency index (0-100) scores closures, stay-at-home orders and travel limits. It ends in 2022.

![Stringency and new cases](figures/07_stringency.png)

### Case growth before and after the first strict measures
"Strict" means the first day with stringency of 70 or more. Growth is the weekly change in the 7-day average of cases. A dash means no value.

| Country | First strict day | Growth at start | 2 weeks later | 6 weeks later |
|---|---|---:|---:|---:|
| India | 2020-03-22 | - | 287% | 25% |
| United States | 2020-03-21 | 786% | 245% | 5% |
| Brazil | 2020-03-21 | - | 206% | 38% |
| United Kingdom | 2020-03-23 | 187% | 80% | -5% |
| Germany | 2020-03-22 | 248% | 6% | -40% |
| Japan | - | - | - | - |

### Did countries that acted earlier have fewer deaths in the first wave?
Across **111 countries**, the Spearman correlation between days taken to turn strict and deaths per million by 30 June 2020 is **0.39**. Three countries that turned strict more than 90 days after their 100th case were left out.

![Speed of response and first-wave deaths](figures/08_response_speed.png)

**Read this as association, not proof.** Governments tighten rules because cases are rising, measures take weeks to show, and testing, age structure, travel links and behaviour differ between countries.

## 8. Interactive Charts
The notebook also builds three interactive Plotly charts (new cases, new deaths and an animated world map of cumulative cases). They need a browser to run, so they are not shown in this README.

## Conclusion
- The United States had the most reported cases and deaths in total among the six countries.
- Germany had the most cases per million, and the United States had the most deaths per million.
- Brazil had the highest case fatality ratio (1.87%) and Japan the lowest (0.22%).
- In the five countries that turned strict, case growth was much lower six weeks later.
- Earlier strict measures were associated with fewer first-wave deaths, though this does not prove cause.
