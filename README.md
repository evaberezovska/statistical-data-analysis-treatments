# Hair Growth Treatment Analysis
Statistical analysis of clinical trial data comparing the effectiveness of Luxuriant hair growth treatment against BaldBeGone, HairyGoodness, and Placebo.

## Overview
This project analyzes a clinical trial with 400 male patients to determine:
- If Luxuriant is more effective than placebo
- If Luxuriant outperforms existing treatments
- Whether age affects treatment outcomes

## Key Findings
- **Luxuriant significantly outperforms Placebo** (p < 0.01)
- **BaldBeGone is most effective** (33.33 mm better than Luxuriant)
- **Age does not significantly affect results**
- Model assumption violations suggest caution in interpretation

## Technologies
- Python 3.x
- pandas, numpy
- scipy, statsmodels, pingouin
- matplotlib, seaborn

  ## Methods
- Welch ANOVA
- Tukey HSD test
- Randomization testing
- Linear regression
- Gamma GLM

  ## Data
Dataset includes:
- 400 observations
- Treatment groups (4)
- Hair growth measurements (mm)
- Patient age (years)
