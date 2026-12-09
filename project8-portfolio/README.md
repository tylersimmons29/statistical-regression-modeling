# Statistical Regression Modeling: Lung Capacity

**Tyler Simmons | MSBA 320, Golden Gate University**

## Overview
This project evaluates the relationship between height and lung capacity using nested ordinary least squares regression models and ANOVA model comparisons. The dataset contains 654 observations and five variables, with no missing height or lung capacity values.

## Technical stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Statsmodels and Jupyter.

## Methodology
1. Inspect data structure and missing values.
2. Summarize distributions of height and lung capacity.
3. Fit linear, quadratic and cubic regression models.
4. Compare nested models using ANOVA at a 0.05 significance level.
5. Visualize fitted curves and select a parsimonious model.

## Results
| Model | R² | Adjusted R² |
|---|---:|---:|
| Linear | 0.7537 | 0.7533 |
| Quadratic | 0.7741 | 0.7734 |
| Cubic | 0.7742 | 0.7731 |

Adding the quadratic term significantly improved fit (F = 58.9065, p < 0.001). Adding the cubic term did not (F = 0.1959, p = 0.6582). The quadratic model was selected as the more parsimonious alternative to the cubic model.

## Notebook
[View the analysis, charts and original outputs](lung_capacity_analysis.ipynb).

## Reproduction
Install dependencies with `pip install -r requirements.txt`. Place the original `LungCapData2.csv` beside the notebook, then open it in Jupyter and run all cells. The dataset is not included; obtain an authorized copy. This notebook was reconstructed from the original HTML export and retains its recorded outputs; it has not been independently rerun.

## Limitations
Reported R² values describe in-sample fit, not validated predictive performance. The models examine height alone and do not establish causality or clinical applicability.
