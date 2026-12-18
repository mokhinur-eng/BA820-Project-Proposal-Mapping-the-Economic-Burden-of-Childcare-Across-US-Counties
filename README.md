# Childcare Affordability Across US Counties

**Where are American families priced out of childcare, and do counties fall into distinct cost regimes?**

BA820 Unsupervised Machine Learning, Boston University · Section B1, Team 9 · Spring 2026

> **Key finding.** Full-time infant care in a childcare center costs more than 7% of household income (the US Department of Health and Human Services affordability benchmark) in **2,881 of 2,885 US counties**. The typical county spends **15.9%**. Counties split into two stable price tiers, coastal and metropolitan versus interior. Families in the high-cost tier pay more in dollars and also give up a larger share of their income: **18.1% versus 14.8%**.

[**Interactive county map and article**](https://claude.ai/artifact/FpMH9DyEhjjWvwe9kiX2Rh#p-childcare) · [Notebook](https://github.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/blob/Mokhinur-Talibzhanova/notebooks/childcare_affordability_clustering.ipynb) · [Figures](https://raw.githubusercontent.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/Mokhinur-Talibzhanova/figures/)

---

## Contents

1. [Question and motivation](#1-question-and-motivation)
2. [Key findings](#2-key-findings)
3. [Data](#3-data)
4. [Methods](#4-methods)
5. [Repository structure](#5-repository-structure)
6. [How to reproduce](#6-how-to-reproduce)
7. [Limitations](#7-limitations)
8. [Team and contribution](#8-team-and-contribution)
9. [Citation](#9-citation)

---

## 1. Question and motivation

Childcare prices limit whether parents, mostly mothers, can work, and they vary widely from one local market to the next. A national average hides that variation. The analysis asks two questions:

1. **Burden:** how large is the price of infant care relative to local income, and where is it heaviest?
2. **Segmentation:** do US counties form distinct, interpretable childcare-cost regimes?

The answer matters for public policy. If counties fall into clearly different price regimes, a single national subsidy rate pays too little in some places and more than needed in others.

## 2. Key findings

**Almost no county meets the affordability benchmark.** Half of all counties ask families for 13% to 18% of income; only 4 of 2,885 are below 7%.

![Histogram of infant-care cost as a share of household income across US counties](https://raw.githubusercontent.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/Mokhinur-Talibzhanova/figures/fig1_burden_distribution.png)

**The heaviest burdens are on the coasts, in Colorado mountain counties and in large cities.**

![US county map of infant-care cost as a share of household income](https://raw.githubusercontent.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/Mokhinur-Talibzhanova/figures/fig2_burden_map.png)

**Richer counties pay more, but not enough more to offset it.** Price and income are strongly correlated (r = 0.67), but burden is not: the high-cost tier still spends 18.1% of income against 14.8% in the lower-cost tier.

![Scatter plot of infant-care price against median household income, by price tier](https://raw.githubusercontent.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/Mokhinur-Talibzhanova/figures/fig3_price_vs_income.png)

**Prices keep rising.** The typical weekly price of infant center care rose 27% in ten years, from $121 (2008) to $154 (2018), in nominal dollars.

![Line chart of median weekly childcare prices, 2008 to 2018](https://raw.githubusercontent.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/Mokhinur-Talibzhanova/figures/fig4_price_trend.png)

**Two price tiers, confirmed by every validation test.**

| Result | Value |
|---|---|
| Optimal number of clusters | k = 2 under K-Means, hierarchical clustering and Gaussian mixtures |
| Median weekly infant price, high-cost vs lower-cost tier | $198 vs $120 |
| Variance explained by the first principal component (cost features) | 87.7% |
| Bootstrap stability of the clusters (adjusted Rand index) | 0.99 |
| Silhouette score, cosine vs Euclidean distance (k = 2) | 0.744 vs 0.530 |

The higher score under cosine distance means counties differ mainly in the *pattern* of prices across types of care, not only in the overall level.

![Map of the two cost-based clusters](https://raw.githubusercontent.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/Mokhinur-Talibzhanova/figures/fig5_cost_clusters_map.png)

## 3. Data

| Dataset | Content | Source | Accessed |
|---|---|---|---|
| National Database of Childcare Prices, 2008 to 2018 | Median weekly prices for center-based and home-based care by age group, plus county labor-market and demographic indicators (American Community Survey); 34,567 county-years, 61 variables | US Department of Labor, Women's Bureau, via [TidyTuesday 2023-05-09](https://github.com/rfordatascience/tidytuesday/tree/master/data/2023/2023-05-09) (`childcare_costs.csv`, `counties.csv`) | 2026 |
| US county boundaries | GeoJSON with county FIPS codes, for maps | [Plotly datasets](https://github.com/plotly/datasets) (`geojson-counties-fips.json`) | 2026 |

After removing county-years with incomplete price data, **23,342 county-years** remain for modeling. The notebook downloads the data directly, so no data files need to be stored locally. [`data/county_burden_latest_year.csv`](https://github.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/blob/Mokhinur-Talibzhanova/data/county_burden_latest_year.csv) holds the derived table behind figures 1 to 3 (one row per county, latest available year); see [`data/README.md`](https://github.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/blob/Mokhinur-Talibzhanova/data/README.md) for its columns.

## 4. Methods

| Step | What was done | Why |
|---|---|---|
| Feature sets | 8 price features (center and home-based care × infant, toddler, preschool, school-age) and affordability ratios (price ÷ median household income) | Separate "how expensive" from "how affordable" |
| Diagnostics | Outliers, correlations (price features correlate at 0.72 to 0.99), pairwise distributions | Check redundancy before clustering |
| Scaling | Standardization to mean 0, standard deviation 1 | Keep any one feature from dominating distances |
| Dimension reduction | Principal component analysis (PCA) | One latent price factor explains most of the variance |
| Clustering | K-Means (k = 2 to 7), Ward hierarchical clustering, Gaussian mixture models | Compare methods with different assumptions |
| Model selection | Silhouette score, elbow method, gap statistic, BIC | Choose k on several criteria, not one |
| Robustness | Bootstrap stability (adjusted Rand index), repeated random seeds, Euclidean vs cosine distance | Show the result does not depend on one run or one metric |
| Mapping | GeoPandas choropleth maps of cluster membership | Show where the regimes are |

![Explained variance by principal component](https://raw.githubusercontent.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/Mokhinur-Talibzhanova/figures/fig6_pca_variance.png)

## 5. Repository structure

| Where | What |
|---|---|
| Branch [`Mokhinur-Talibzhanova`](https://github.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/tree/Mokhinur-Talibzhanova) | **Final analysis** (PCA, clustering, validation, maps), organized into `notebooks/`, `figures/`, `data/` and `archive/` |
| `Mapping the Economic Burden of Childcare Across US Counties.ipynb` (this branch) | Project proposal |
| `Team9_Project_M3.ipynb` (this branch) | Milestone 3, team notebook |
| `Nathan's_…ipynb` (this branch) | Teammate Nathan Dai-Yin Leung's notebooks |
| `Regulatory Complexity and Approval Dynamics in Drug Development.ipynb` (this branch) | Alternative topic considered at the proposal stage |
| Other branches | Each teammate's own work |

## 6. How to reproduce

1. **Fastest:** open the notebook in Google Colab: [Open in Colab](https://colab.research.google.com/github/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/blob/Mokhinur-Talibzhanova/notebooks/childcare_affordability_clustering.ipynb). It installs the packages it needs and reads the data from the web.
2. **Locally:** Python 3.10 or later.
   ```bash
   git clone -b Mokhinur-Talibzhanova https://github.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties.git
   cd BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties
   pip install -r requirements.txt
   jupyter notebook notebooks/childcare_affordability_clustering.ipynb
   ```
3. Run all cells from top to bottom. The full run takes a few minutes; the bootstrap and gap-statistic cells are the slowest. No paths need to be changed.

| Output | Notebook section |
|---|---|
| Correlation heatmaps, pair plots | Preprocessing and data cleaning |
| Elbow and silhouette plots | Clustering on scaled data |
| Explained-variance plots | PCA |
| Model comparison table | Clustering on PCA data |
| Stability, gap statistic, GMM, distance comparison | Model selection and validation |
| Cluster maps | Geographic distribution |

Figures 1 to 4 in this README were drawn from the same data for the interactive version linked at the top.

## 7. Limitations

- Prices are county medians from market-rate surveys, not what families actually pay after subsidies.
- Income is in 2018 dollars while prices are nominal, so the burden is computed for the latest available year of each county only.
- The clusters describe price structure. They are not causal estimates of how prices affect employment.
- Several states have no county-level price data in the source (grey on the map).

## 8. Team and contribution

Team 9, Section B1: Kara Liao, Li-Hsin Chang, Mokhinur Talibzhanova, Nathan Dai-Yin Leung. The team defined the question and prepared the data together. The final analysis on the `Mokhinur-Talibzhanova` branch (PCA, clustering, validation and maps) is the individual work of Mokhinur Talibzhanova.

Contact: [mokhinur@bu.edu](mailto:mokhinur@bu.edu) · [Portfolio](https://claude.ai/artifact/FpMH9DyEhjjWvwe9kiX2Rh)

## 9. Citation

> Talibzhanova, M. (2026). *Childcare Affordability Across US Counties: Segmenting Cost Regimes with Unsupervised Learning.* GitHub repository, https://github.com/mokhinur-eng/BA820-Project-Proposal-Mapping-the-Economic-Burden-of-Childcare-Across-US-Counties/tree/Mokhinur-Talibzhanova

The data remain subject to the terms of their original publishers.
