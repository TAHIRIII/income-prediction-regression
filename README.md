# Income Prediction - Linear Regression & ANOVA

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Objective
A bank wants to predict the future income of young customers using 3 variables: parents income, country mean income, and Gini index.

## Dataset
- World Income Distribution 2008 (World Bank)
- - Gini indices (World Bank)
  - - GDIM intergenerational elasticity coefficients
    - - Country population data
     
      - ## Methodology
      - 1. Data summary: countries, population coverage, quantile analysis, PPP unit
        2. 2. Visualizations: income distributions, Lorenz curves, Gini evolution by country
           3. 3. Parental income simulation using elasticity coefficient and conditional probabilities
              4. 4. ANOVA + Linear Regression models with variance decomposition
                
                 5. ## Results
                 6. - Country of birth explains a significant share of income variance
                    - - Adding parental income class substantially improves R2
                      - - Living in a more unequal country (high Gini) does not benefit the majority
                       
                        - ## Structure
                        - - sources/ - All datasets (WID, Gini, GDIM, population, elasticity)
                          - - graphiques/ - Charts (Lorenz, Gini evolution, regressions, residuals)
                            - - images/ - Additional visualizations
                              - - HOUSSAIN_TAHIRI_P7_VF.ipynb - Main notebook
                               
                                - ## Tools
                                - Python - Pandas - NumPy - Scipy - Statsmodels - Matplotlib - Seaborn
                               
                                - ## Author
                                - **Houssain TAHIRI** - Data Analyst
                                - https://www.linkedin.com/in/houssain-tahiri-246b00100/
