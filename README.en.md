**English** · [Português (Brasil)](README.md)

# P1 | When More Data Aren't Enough

**Vitor Ruperto · Independent research**  
Operant behavioral economics · Monte Carlo simulation · Sampling design

A retailer can have hundreds of sales records and still lack the information needed to estimate how demand responds to price. P1 asks **how much data do we need, and how should those data be structured?** I studied parameter recovery in three models used to analyze consumer behavior.

> **Key finding:** in an exploratory simulation of Hursh's demand curve, 20 observations over a wider price range recovered both parameters in **90.9%** of replications. With 80 observations over a narrower range, the rate was **72.3%**.

## Results in 30 seconds

| Model | What P1 found | What I would check before collecting more data |
| --- | --- | --- |
| **Generalized matching law** | With 16 simulated participants and a 2:1 reinforcement contrast, increasing choice opportunities per person from 90 to 105 raised joint recovery of the two population means from **89.4% to 91.6%**. | Whether the available alternatives were recorded at each choice opportunity. Purchase histories alone do not tell us what was available. |
| **Hursh demand model** | Holding the sample at 20 observations across four price levels, joint recovery was **81.5%** at a 5:1 price ratio and **90.9%** at 8:1. | Whether observed prices cover parts of the curve that help distinguish its starting level from how quickly demand declines. |
| **Multilevel model** | With the same 20 groups × 10 measurements, reducing the within-group share of log-price variation from 95% to 5% increased the RMSE of the within-group coefficient from **0.079 to 0.344**. | Whether prices vary within groups. Differences in price between groups do not supply the same information. |

*These simulation results apply to the scenarios studied. The metrics are not directly comparable across models. The study does not establish universal sample-size requirements or identify causal effects in retail.*

## Why design mattered for Hursh's demand curve

To distinguish the price range from the number of rows, I compared designs with **20 observations** evenly distributed across four price levels, holding the geometric center of the range and the noise scale constant.

| Highest price ÷ lowest price | Joint recovery of Q₀ and α |
| --- | ---: |
| 5:1 | 81.5% |
| 8:1 | 90.9% |
| 12:1 | 96.2% |

Each row summarizes 1,200 replications. A replication counted as a success when **both** estimates were between their true values divided by 1.20 and their true values multiplied by 1.20. Q₀ is predicted demand at zero cost; α governs how demand falls as price rises. These price ranges are simulated contrasts, not pricing recommendations.

## How I evaluated the models

- **I defined the target parameters.** For the generalized matching law, I targeted the population means of reinforcement sensitivity and choice bias, not each person's parameters. In the multilevel model, I distinguished the within-group price coefficient from the between-group coefficient.
- **I used known parameter values.** Specifying the true parameters when generating simulated data let me distinguish a curve that fits the data from estimates that actually recover those parameters.
- **I quantified uncertainty.** Comparing 20 observations at 8:1 with 80 at 2:1 in paired replications gave a difference of **18.58 percentage points** (nominal 95% Monte Carlo CI: 15.73 to 21.44; no adjustment for multiple comparisons). This interval describes uncertainty in the simulated comparison, not a store's response to a price change.
- **I separated reproduction from confirmation.** Rerunning the **32,400 model fits** in the main Hursh grid with the original random seeds reproduced the numerical summaries. The rerun verifies the calculation; the finding remains exploratory.

## Conclusion

Before asking for more data, I would ask **which parameter the decision depends on** and **what variation makes it possible to estimate it**. For the matching law, that means observing choices under different reinforcement conditions; for Hursh, it means looking at where prices fall along the curve; for multilevel models, it means knowing whether variation lies within or between groups. Instead of asking “How many rows do we have?”, ask “Which observations add information for this decision?”

## Selected references

### Operant behavioral economics

- [Foxall, G. R. (ed., 2016). *The Routledge Companion to Consumer Behavior Analysis*. Routledge](https://www.routledge.com/The-Routledge-Companion-to-Consumer-Behavior-Analysis/Foxall/p/book/9780415729925). Chapter 6, Sigurdsson and Foxall, on matching from the laboratory to the marketplace; chapter 8, Oliveira-Castro and Foxall, on dimensions of demand elasticity; chapter 9, Yan and Foxall, on essential value and the Behavioral Perspective Model; and chapter 10, Rogers, Morgan and Foxall, as an example of hierarchical analysis of consumer behavior.

### Generalized matching law

- [Baum (1974). *On two types of deviation from the matching law: Bias and undermatching*](https://pmc.ncbi.nlm.nih.gov/articles/PMC1333261/). The generalized formulation separates reinforcement sensitivity from choice bias.
- [Schmitt (1974). *Effects of reinforcement rate and reinforcer magnitude on choice behavior of humans*](https://pmc.ncbi.nlm.nih.gov/articles/PMC1333213/) and [Rasmussen and Newland (2008). *Asymmetry of reinforcement and punishment in human choice*](https://pmc.ncbi.nlm.nih.gov/articles/PMC2251321/). Experimental precedents for contrasts between alternatives, not sources of retail sample-size thresholds or parameter values.

### Hursh demand model

- [Hursh and Silberberg (2008). *Economic demand and essential value*](https://doi.org/10.1037/0033-295X.115.1.186). Source of the exponential demand curve and the interpretation of Q₀ and α.
- [Yan, Foxall and Doyle (2012). *Patterns of Reinforcement and the Essential Value of Brands: II. Evaluation of a Model of Consumer Choice*](https://doi.org/10.1007/BF03395809). An application to purchases of substitutable brands that informed interpretation, not the coefficients used in the simulation.
- [Raue et al. (2009). *Structural and practical identifiability analysis of partially observed dynamical models by exploiting the profile likelihood*](https://doi.org/10.1093/bioinformatics/btp358). A methodological reference for using profiles to diagnose practical identifiability, not the source of the recovery criterion for the Hursh model.

### Multilevel modeling and panel-data econometrics

- [Maas and Hox (2005). *Sufficient sample sizes for multilevel modeling*](https://joophox.net/publist/methodology05.pdf). A precedent for varying the number and size of groups and evaluating fixed effects and variance components separately.
- [Oliveira-Castro, Foxall and Schrezenmaier (2006). *Consumer brand choice: Individual and group analyses of demand elasticity*](https://doi.org/10.1901/jeab.2006.51-04). An empirical consumer study distinguishing levels of analysis for price response.
- [Cameron, Gelbach and Miller (2008). *Bootstrap-based improvements for inference with clustered errors*](https://doi.org/10.1162/rest.90.3.414) and [Cameron and Miller (2015). *A practitioner's guide to cluster-robust inference*](https://facultysites.dss.ucdavis.edu/research/Cameron_Miller_JHR_2015_February.pdf). Context for inference with dependent observations and few groups, not sources of the multilevel estimator or a sample-size cutoff.

### Simulation methodology

- [Morris, White and Crowther (2019). *Using simulation studies to evaluate statistical methods*](https://doi.org/10.1002/sim.8086). Guidance on planning and reporting simulations, distinguishing performance measures such as bias, error and coverage, and quantifying Monte Carlo uncertainty.
- [Kang, Schwartz and Verotta (2004). *A sample size computation method for non-linear mixed effects models with applications to pharmacokinetics models*](https://pubmed.ncbi.nlm.nih.gov/15287084/). A precedent from another field for studying where to measure as well as how often. P1 does not adopt its power thresholds or designs.

This showcase presents selected results from research in preparation. It does not include code, datasets, the manuscript, or the reproduction package.
