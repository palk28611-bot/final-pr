**Author:** Krish  
**Guided by:** Girish Sir

# Global Happiness Report Analysis (2017)

An exploratory data analysis of happiness scores for 155 countries, looking at which factors are most closely linked to happiness.

## Objectives

- Load, clean and check the 2017 happiness data
- Compare the happiest and least happy countries
- Measure how each factor correlates with the happiness score
- Find what separates the top and bottom countries

## Dataset

- **File:** `2017.csv` (World Happiness Report 2017)
- **Size:** 155 rows, 12 columns
- **Quality:** no missing values and no duplicate countries
- **Note:** Greece, Bosnia and Herzegovina, Lesotho, Angola and the Central African Republic each have an exact zero in at least one factor

| Column | Meaning |
|---|---|
| Country, Rank, Score | Country name, happiness rank and happiness score |
| CI high, CI low | Confidence interval of the score |
| GDP per capita | Contribution of the economy to the score |
| Social support | Contribution of family and social support |
| Life expectancy | Contribution of health |
| Freedom | Contribution of freedom |
| Generosity | Contribution of generosity |
| Trust in government | Contribution of low perceived corruption |
| Dystopia residual | Baseline value plus the unexplained part of the score |

## Tools Used

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## How to Run

1. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn notebook
   ```
2. Keep `2017.csv` in the same folder as the notebook.
3. Open the notebook and run all cells:
   ```bash
   jupyter notebook
   ```

## Analysis Steps

1. Data loading, column renaming and quality checks
2. Top 10 and bottom 10 countries
3. Correlation heatmap and ranking of factors
4. Scatter plots with linear fits for each factor
5. Comparison of the top 20 and bottom 20 countries

## Key Findings

- **Happiest:** Norway (7.54), Denmark (7.52), Iceland (7.50)
- **Least happy:** Central African Republic (2.69), Burundi (2.90), Tanzania (3.35)
- The average score is 5.35

### Correlation with happiness score

| Factor | Pearson r |
|---|---|
| GDP per capita | 0.81 |
| Life expectancy | 0.78 |
| Social support | 0.75 |
| Freedom | 0.57 |
| Trust in government | 0.43 |
| Generosity | 0.16 |

### Top 20 vs bottom 20 (average contribution)

| Factor | Top 20 | Bottom 20 | Difference |
|---|---|---|---|
| GDP per capita | 1.47 | 0.42 | 1.05 |
| Social support | 1.48 | 0.76 | 0.72 |
| Life expectancy | 0.82 | 0.22 | 0.59 |
| Freedom | 0.57 | 0.27 | 0.30 |
| Generosity | 0.37 | 0.25 | 0.12 |
| Trust in government | 0.26 | 0.10 | 0.16 |

## Conclusion

GDP per capita, life expectancy and social support have the strongest links with happiness, and they also show the largest gaps between the top and bottom countries. Generosity has only a weak link. These are correlations, so they do not prove that any factor causes happiness.
