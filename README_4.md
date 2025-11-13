# A/B Testing Analysis: Website Engagement Optimization

Statistical analysis of an A/B test to evaluate whether a website redesign increases user engagement.

## Project Overview

This project analyzes an experiment testing whether a new website color palette improves user engagement, measured by average session duration. Using hypothesis testing methodology, I evaluate whether the observed differences between control and variation groups are statistically significant.

## Dataset

The analysis uses data from a 20-day experiment with 4,186 users:
* Control group (n=2,069): Original website design
* Variation group (n=2,117): New color palette design
* Metric: Session duration in minutes

## Methodology

**Hypothesis Test:**
* Null hypothesis (H₀): New design does not affect session duration
* Alternative hypothesis (H₁): New design increases session duration
* Test type: Right-tailed t-test (Welch's method)
* Significance level: α = 0.05

**Statistical Approach:**
1. Calculate sample statistics (n, mean, standard deviation) for both groups
2. Compute degrees of freedom using Welch-Satterthwaite equation
3. Calculate t-statistic
4. Determine p-value from t-distribution
5. Make decision based on significance level

## Key Functions

* `get_stats()`: Calculate sample size, mean, and standard deviation
* `degrees_of_freedom()`: Compute degrees of freedom for unequal variances
* `t_value()`: Calculate t-statistic for two samples
* `p_value()`: Determine p-value for right-tailed test
* `make_decision()`: Complete test pipeline with decision output

## Results

The analysis provides:
* Sample statistics comparison between groups
* Test statistic and p-value
* Statistical decision at multiple significance levels
* Visual comparison of distributions and hypothesis test

## Technologies

* Python 3.8+
* NumPy for numerical computations
* Pandas for data manipulation
* SciPy for statistical distributions
* Matplotlib & Seaborn for visualization

## Files

* `ab_testing_analysis.ipynb`: Main analysis notebook
* `website_experiment_data.csv`: Experiment data
* `README.md`: This file

## Running the Analysis

```bash
# Install dependencies
pip install numpy pandas scipy matplotlib seaborn jupyter

# Launch notebook
jupyter notebook ab_testing_analysis.ipynb
```

## Interpretation

The analysis demonstrates proper hypothesis testing methodology:
* Uses appropriate test for continuous metric comparison
* Accounts for unequal variances between groups (Welch's t-test)
* Provides clear decision framework based on statistical significance
* Includes visualization for interpretability

This approach is applicable to any A/B test comparing means between two independent groups.

## Author

Maksim Tislenko
