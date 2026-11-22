# STA 556 Homework 4 — Simulation and Resampling

## Project Overview

This project applies Monte Carlo simulation, bootstrap resampling, and permutation testing to investigate statistical probabilities, computational stability, and uncertainty in real-world insurance claims data.

The analysis was completed in Python using Jupyter Notebook as part of STA 556: Statistics and Data Science Computing Workflows.

## Objectives

The project addresses four statistical objectives:

1. Estimate a standard Normal tail probability using Monte Carlo simulation.
2. Investigate how simulation size affects Monte Carlo estimation accuracy and precision.
3. Construct a bootstrap confidence interval for the difference in median automobile bodily injury claim losses.
4. Conduct a permutation test to assess whether economic loss distributions differ between attorney-represented and non-attorney-represented claims.

## Dataset

The bootstrap and permutation analyses use the Automobile Bodily Injury Claims (AutoBI) dataset.

The data originate from the Insurance Research Council (IRC) and are described in Edward W. Frees's *Regression Modeling with Actuarial and Financial Applications*.

The dataset contains 1,340 automobile bodily injury claims and eight variables, including attorney involvement, claimant characteristics, and economic losses.

**Important variables:**
- `ATTORNEY`: 1 = Yes, 2 = No
- `LOSS`: Total economic loss, measured in thousands of US dollars

The analysis expects the dataset at `data/AutoBi_original.csv`.

## Methods and Main Findings

### 1. Monte Carlo Probability Estimation

Using 100,000 simulated observations from a standard Normal distribution, the probability \(P(Z>1.96)\) was estimated.

| Statistic | Value |
|---|---:|
| Monte Carlo estimate | 0.025030 |
| Theoretical probability | 0.024998 |
| Absolute error | 0.000032 |
| Estimated Monte Carlo SE | 0.000494 |

The simulation closely approximated the theoretical probability.

### 2. Monte Carlo Stability

Simulation sizes of 100, 1,000, 10,000, and 100,000 were compared.

The estimated Monte Carlo standard error decreased with increasing simulation size, illustrating the improvement in precision associated with larger simulations.

### 3. Bootstrap Analysis

A total of 10,000 nonparametric bootstrap replicates were generated to estimate uncertainty in the difference between median economic losses.

| Statistic | Result |
|---|---:|
| Observed median difference | $2,431 |
| Bootstrap standard error | $127.70 |
| 95% percentile confidence interval | ($2,228, $2,729) |

The confidence interval lies entirely above zero, suggesting higher median economic losses among attorney-represented claims, subject to the sampling assumptions.

### 4. Permutation Test

A two-sided permutation test using 10,000 random permutations was conducted under the null hypothesis of identical economic loss distributions.

| Statistic | Result |
|---|---:|
| Observed median difference | $2,431 |
| Number of permutations | 10,000 |
| Extreme permutations | 0 |
| Monte Carlo p-value (+1 correction) | 0.000100 |

The results provide strong evidence against the null hypothesis under the exchangeability assumption.

Because these data are observational, the findings do not establish that attorney involvement causes higher economic losses.

## Project Structure

```text
sta556-hw4/
├── data/
│   └── AutoBi_original.csv
├── notebooks/
│   └── STA556_Homework_4.ipynb
├── figures/
│   ├── monte_carlo_stability.png
│   ├── bootstrap_distribution.png
│   └── permutation_distribution.png
├── README.md
├── requirements.txt
└── .gitignore
```

## Reproducing the Analysis

### 1. Set up a Python environment

From the project root on Windows PowerShell:

```powershell
py -m venv .venv
```

### 2. Install dependencies

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 3. Prepare the data

Place an authorized copy of `AutoBi_original.csv` in the `data/` directory if it is not already included in the repository.

### 4. Run the notebook

Open `notebooks/STA556_Homework_4.ipynb` in VS Code or Jupyter, select the project Python environment, restart the kernel, and run all cells in sequence.

The notebook contains the simulation results, tables, visualizations, and statistical interpretations.

## Reproducibility

- Random-number generator: `numpy.random.default_rng()`
- Random seed: `556`
- Monte Carlo observations: 100,000
- Bootstrap replicates: 10,000
- Random permutations: 10,000
- Data imported using relative paths
- Code and results documented in a Jupyter notebook

## Limitations

The claims data are observational and represent a subset of an earlier insurance claims study. The findings should not be interpreted as causal effects.

The bootstrap confidence interval and permutation test also depend on their respective sampling and exchangeability assumptions.

## References

Frees, E. W. *Regression Modeling with Actuarial and Financial Applications*. Dataset descriptions accompanying the text.

Insurance Research Council (IRC). Original automobile bodily injury claims data, 2002.