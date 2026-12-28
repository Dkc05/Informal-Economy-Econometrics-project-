# Informal-Economy-Econometrics-project-
Cross-country econometric analysis of the global informal economy (MIMIC, N = 131) using OLS in R—with diagnostics, block best-subset selection, influence checks, and full report.
# Determinants of the Global Informal Economy (MIMIC)

A cross-sectional econometric study examining institutional, macroeconomic, financial, labor-market, and regional correlates of the informal economy (`MIMIC`, % of official GDP) across **131 countries**.

Prepared as part of **Basic Econometrics** coursework for the **M.A. in Economics** program at the **Indian Institute of Foreign Trade (IIFT), Kolkata**, under the guidance of **Prof. Nachiketa Chattopadhyay**.

## 1. Data Overview

The compiled file `data/data_20_Dushyant Kumar Choudhary.csv` is a complete-case cross-section of **N = 131 sovereign economies** with zero missing observations. Pre-merge source counts and excluded-country tallies were not retained in the compiled file, so all findings apply strictly to this 131-economy sample.

### Data Sources & Variable Definitions

| Variable | Role | Definition | Unit | Source | 
| ----- | ----- | ----- | ----- | ----- | 
| `MIMIC` | Dependent (`Y`) | Informal economy output (raw column `MIMC`) | % of official GDP | World Bank Informal Economy Database | 
| `Internet` | Continuous (`X₁₁`, baseline only) | Individuals using the Internet | % of population | World Bank WDI | 
| `Credit` | Continuous (`X₁`) | Domestic credit to private sector | % of official GDP | World Bank WDI | 
| `Trade` | Continuous (`X₂`) | Trade openness (exports + imports) | % of official GDP | World Bank WDI | 
| `Regulatory` | Continuous (`X₃`) | Regulatory Quality index percentile rank | Scale 0–100 | World Bank WGI | 
| `GDP_PP` | Continuous (`X₄`) | Log GDP per capita (PPP, constant 2017 \$; raw `GDP PP`) | Natural log units | World Bank WDI | 
| `Unemp` | Continuous (`X₅`) | Total unemployment rate (ILO modeled) | % of labor force | World Bank WDI / ILO | 
| `Region_ECA` | Dummy (`X₆`) | Europe & Central Asia (`n = 44`) | Binary `{0, 1}` | World Bank Classification | 
| `Region_LAC` | Dummy (`X₇`) | Latin America & Caribbean (`n = 19`) | Binary `{0, 1}` | World Bank Classification | 
| `Region_MENA` | Dummy (`X₈`) | Middle East & North Africa (`n = 11`) | Binary `{0, 1}` | World Bank Classification | 
| `Region_SA` | Dummy (`X₉`) | South Asia (`n = 6`) | Binary `{0, 1}` | World Bank Classification | 
| `Region_SSA` | Dummy (`X₁₀`) | Sub-Saharan Africa (`n = 34`) | Binary `{0, 1}` | World Bank Classification | 

*Omitted regional reference group: East Asia & Pacific + North America (`EAP/NA`, `n = 17`).*

### Descriptive Statistics (Continuous Variables, N = 131)

| Variable | Mean | Std Dev | Median | Skewness | Kurtosis\* | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| `MIMIC` | 32.505 | 12.586 | 32.730 | 0.158 | 2.650 | 
| `Internet` | 65.105 | 26.873 | 72.238 | \-0.693 | 2.195 | 
| `Credit` | 61.638 | 47.077 | 51.303 | 1.003 | 3.360 | 
| `Trade` | 80.881 | 53.867 | 68.700 | 2.622 | 12.631 | 
| `Regulatory` | 57.695 | 15.737 | 55.348 | 0.262 | 2.289 | 
| `GDP_PP` | 9.570 | 1.142 | 9.635 | \-0.305 | 2.104 | 
| `Unemp` | 7.743 | 5.677 | 5.945 | 1.665 | 6.425 | 

*\*Raw kurtosis reported (normal distribution = 3).*

* **Univariate IQR Outliers (1.5 × IQR rule):** Domestic Credit (2: United States, Japan), Trade Openness (5: Luxembourg, Singapore, Ireland, Malta, UAE), and Unemployment (9: led by Eswatini and South Africa). `MIMIC`, `Internet`, `Regulatory`, and `GDP_PP` show zero IQR outliers. All 131 sovereign economies are retained in the primary sample.

<img width="2675" height="1340" alt="fig1_distributions" src="https://github.com/user-attachments/assets/1f1a0dd1-f2dc-4540-9255-5d51d0d6a07f" />
*Figure 1: Distributions of `MIMIC` and continuous predictors (N = 131).*

<img width="1775" height="962" alt="fig2_regional_boxplots" src="https://github.com/user-attachments/assets/86946ff6-9800-4564-8e49-697645587a16" />
*Figure 2: Distribution of informal economy output (`MIMIC`, % of GDP) across World Bank regions.*

## 2. Econometric Methods Used

1. **Baseline & Final Model Specification (OLS)**

   * **Initial 11-Variable Baseline:** Regressed `MIMIC` on all six continuous predictors (including `Internet`) and the five regional dummies (`R² = 0.5769`, `Adj. R² = 0.5378`, `F(11, 119) = 14.749`, `p < 0.0001`).

   * **Remedial Variable Exclusion:** Because `Internet` shares a high correlation with `GDP_PP` (`r = 0.928`), pushing `GDP_PP`'s VIF to `10.974`, and adds negligible conditional power (`b = +0.0006`, nested `F(1, 119) = 0.00005`, `p = 0.9944`), it was dropped to form the **Final 10-Variable OLS Model**:

     ```
     MIMICᵢ = β₀ + β₁(Creditᵢ) + β₂(Tradeᵢ) + β₃(Regulatoryᵢ) + β₄(GDP_PPᵢ) + β₅(Unempᵢ)
            + β₆(Region_ECAᵢ) + β₇(Region_LACᵢ) + β₈(Region_MENAᵢ) + β₉(Region_SAᵢ)
            + β₁₀(Region_SSAᵢ) + εᵢ
     ```

<img width="2495" height="1430" alt="fig3_scatter_loess" src="https://github.com/user-attachments/assets/e35cbf84-3ae0-432c-9254-dd359fd7c31d" />
*Figure 3: Bivariate scatter plots with LOESS smoothers against `MIMIC`.*

<img width="1436" height="1216" alt="fig4_corr_heatmap_predictors" src="https://github.com/user-attachments/assets/8ccbccec-2ad2-4cbc-b103-0691ae28548f" />
*Figure 4: Pearson correlation heatmap across predictors only (highlighting `GDP_PP`–`Internet`, r = 0.928, and `Regulatory`–`GDP_PP`, r = 0.831).*

2. **Model Selection:** Exhaustive block best-subset selection across all `2⁷ - 1 = 127` combinations (keeping the five regional dummies as one structural block), evaluated using Mallows' `Cp` (against the 11-variable baseline `σ²`), Adjusted `R²`, `AIC`, `BIC`, and leave-one-out `PRESS`. The 10-variable model stays primary to preserve theory-specified regressors and avoid post-selection inference bias; the 7-variable subset (`Regulatory + GDP_PP + REGIONS`) is reported alongside for parsimony.

3. **Classical Assumption Diagnostics:**

   * **Linearity:** Component + Residual plots with LOESS smoothers and **Ramsey RESET** test (powers 2 & 3).

   * **Heteroscedasticity:** Single-panel Studentized Residuals vs. Fitted Values plot plus Classical Breusch–Pagan, **Koenker (Studentized BP)**, **Breusch–Pagan F-test**, **White's test**, and **Goldfeld–Quandt** (ordered by `GDP_PP`).

   * **Normality:** Normal Q-Q plot, residual density curve, Shapiro–Wilk, Jarque–Bera, D'Agostino `K²`, Anderson–Darling, and a **Box–Cox** transformation check on `MIMIC`.

4. **Influence Diagnostics & Sensitivity Checks:** Hat leverage (`2(k+1)/N = 0.168`), external studentized residuals (`|rᵢ| > 2`), Cook's `D` (`> 4/N = 0.0305`), `DFFITS`, `DFBETAS`, and `COVRATIO`. Rather than dropping valid countries from the primary sample, results are checked across three sensitivity refits: **Without Georgia (`n = 130`)**, **Without 10 Cook's-D countries (`n = 121`)**, and a **`sqrt(MIMIC)` transformation refit (`N = 131`)**.

5. **Hypothesis Testing & Inference:** Two-sided `t`-tests (`H₀: βⱼ = 0` vs. `H₁: βⱼ ≠ 0`, `α = 0.05`) paired with theoretical sign expectations, exact 95% OLS confidence intervals, overall ANOVA, nested `F`-tests, and a regional block joint `F`-test. Large-sample inference draws on the Central Limit Theorem (`N = 131`, `df = 120`).

6. **Multicollinearity Screening:** Pre- vs. post-remedial `VIF` and intercept-augmented `IVIF` checks.

7. **Discrete-Choice Robustness Check:** Secondary Multinomial Logit (`nnet::multinom`) on empirical tertiles of `MIMIC` (Low ≤ 28.70%, Medium 28.70–37.65%, High > 37.65%; standardized predictors).

## 3. Short Report: Results & Interpretation

### Final 10-Variable OLS Estimates (`N = 131`)

**Model Fit:** `R² = 0.5769` | `Adjusted R² = 0.5416` | `RSE = 8.5214` | `F(10, 120) = 16.361 (p < 0.0001)` | `AIC = 945.63` | `BIC = 980.13` | `PRESS = 10,386.96 (Pred. R² = 0.4956)`

| Regressor | Coeff (`b`) | OLS SE | `p`-value | 95% CI | 
| ----- | ----- | ----- | ----- | ----- | 
| Intercept (`β₀`) | +79.9711 | 12.3147 | < 0.0001 | `[+55.589, +104.353]` | 
| `Credit` (`β₁`) | \-0.0238 | 0.0268 | 0.3770 | `[-0.077, +0.029]` | 
| `Trade` (`β₂`) | \-0.0032 | 0.0166 | 0.8462 | `[-0.036, +0.030]` | 
| `Regulatory` (`β₃`) | **-0.3290** | **0.1049** | **0.0022** | **`[-0.537, -0.121]`** | 
| `GDP_PP` (`β₄`) | \-3.2227 | 1.6379 | 0.0514 | `[-6.466, +0.020]` | 
| `Unemp` (`β₅`) | +0.1126 | 0.1431 | 0.4330 | `[-0.171, +0.396]` | 
| `Region_ECA` (`β₆`) | +4.8281 | 2.9263 | 0.1016 | `[-0.966, +10.622]` | 
| `Region_LAC` (`β₇`) | **+10.4215** | **3.3390** | **0.0023** | **`[+3.811, +17.032]`** | 
| `Region_MENA` (`β₈`) | +0.5663 | 3.6753 | 0.8778 | `[-6.711, +7.843]` | 
| `Region_SA` (`β₉`) | \-4.4274 | 4.3613 | 0.3121 | `[-13.063, +4.208]` | 
| `Region_SSA` (`β₁₀`) | +0.8860 | 3.5732 | 0.8046 | `[-6.189, +7.961]` | 

### Core Findings

* **Regulatory Quality is the most consistent correlate:** A 10-point increase in Regulatory Quality percentile rank is associated with roughly `3.29` percentage points lower informality (`p = 0.0022`). It remains negative and statistically significant across the 7-variable selected subset (`b = -0.3821`, `p = 0.0001`), the No-Georgia refit (`-0.3803`, `p = 0.0002`), the No-Cook's-D refit (`-0.4272`, `p < 0.0001`), the `sqrt(MIMIC)` check (`p = 0.0021`), and Multinomial Logit (Medium vs. Low `p = 0.021`; High vs. Low `p = 0.012`).

* **Regional effects are jointly significant:** Testing `H₀: β₆ = β₇ = β₈ = β₉ = β₁₀ = 0` yields `F(5, 120) = 4.439` (`p = 0.0010`). Relative to the mixed `EAP/NA` baseline, Latin America & the Caribbean averages `+10.42 pp` higher informality (`p = 0.0023`), narrowing to `+7.35 pp` (`p = 0.0105`) when the 10 Cook's-D countries are excluded.

* **Income shows borderline evidence:** `GDP_PP` narrowly misses 5% significance (`b = -3.2227`, `p = 0.0514`, 95% CI `[-6.466, +0.020]`). Because `Regulatory` and `GDP_PP` correlate strongly (`r = 0.831`), their separate partial associations cannot be cleanly isolated.

* **Credit, Trade, and Unemployment are insignificant:** Jointly testing `H₀: β₁ = β₂ = β₅ = 0` gives `F(3, 120) = 0.404` (`p = 0.750`).

<img width="1595" height="874" alt="fig8_mallows_cp" src="https://github.com/user-attachments/assets/9ef2566c-5468-40e8-b037-1c0b0f3ba6c2" />
*Figure 8: Exhaustive block best-subset selection — Mallows' Cp plot.*

### Diagnostic Verification Across Specifications

| Specification | `n` | `R²` | RESET `p` | Koenker `p` | White `p` | SW `p` | JB (`p`) | Max VIF | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| 1\. Initial 11-Var Baseline | 131 | 0.5769 | 0.677 | 0.339 | 0.364 | 0.0003 | 34.72 (`<0.0001`) | 10.97 | 
| 2\. Final 10-Var (No `Internet`) | 131 | 0.5769 | 0.686 | 0.266 | 0.364 | 0.0003 | 34.70 (`<0.0001`) | 6.27 | 
| 3\. Selected Block Model (`k = 7`) | 131 | 0.5726 | 0.649 | 0.141 | 0.426 | 0.0004 | 33.10 (`<0.0001`) | 5.70 | 
| 4\. No-Georgia Refit | 130 | 0.6149 | 0.731 | **0.001** | 0.216 | 0.0389 | 8.34 (`0.0155`) | 6.27 | 
| 5\. No-Cook's-D Refit | 121 | 0.7129 | 0.734 | 0.063 | 0.204 | 0.4648 | 1.78 (`0.4108`) | 6.68 | 

* **Normality:** Rejected on the full sample due to a heavy positive right tail led by Georgia (actual `61.79%` vs. fitted `29.33%`, external studentized residual `+4.179`), Panama (`+2.972`), and Thailand (`+2.936`). Removing Georgia drops Jarque–Bera from `34.70` to `8.34`, while Koenker falls to `p = 0.001`—showing that homoscedasticity depends on sample composition.

* **Box–Cox Check:** Optimal `λ* = 0.481` (95% CI `[0.186, 0.787]`) rejects `λ = 1` (`p = 0.0011`) and `λ = 0` (`p = 0.0013`). `MIMIC` is kept in raw percentage points for interpretability, supported by a `sqrt(MIMIC)` robustness refit (`R² = 0.6114`, `Regulatory p = 0.0021`, `Region_LAC p = 0.0036`).

<img width="2620" height="1633" alt="fig5_cr_10var" src="https://github.com/user-attachments/assets/14dfae9b-1162-4deb-82a8-f5c0006ca366" />
*Figure 5: Component + Residual (partial residual) plots for the final 10-variable OLS model.*

<img width="1677" height="1017" alt="fig6_residuals_fitted" src="https://github.com/user-attachments/assets/5a74578d-8f58-40fc-bb70-502f3d116cd4" />
*Figure 6: Single-panel Studentized Residuals vs. Fitted Values plot.*

<img width="2579" height="1060" alt="fig7_normality_10var" src="https://github.com/user-attachments/assets/9c4fd079-f73d-4cee-b07c-7fa0f22c4ff1" />
*Figure 7: Normal Q-Q plot and residual density curve for the final 10-variable OLS model.*

<img width="2616" height="1712" alt="fig9_influence_10var" src="https://github.com/user-attachments/assets/e66afef1-0658-4706-8f38-902d6b1b6e68" />
*Figure 9: Four-panel influence diagnostics (leverage, studentized residuals, Cook's D, and DFFITS).*

### Limitations & Conclusion

* **Limitations:** Cross-sectional design (associations only, not causality), potential reverse causality, omitted fiscal/institutional variables, possible mechanical overlap if regulatory indicators enter the underlying MIMIC construction, small regional cells (`SA n = 6`, `MENA n = 11`), spatial spillovers, and inability to identify `Internet`'s separate effect alongside `GDP_PP`.

* **Conclusion:** Regulatory Quality emerges as the most consistently significant correlate of lower informality across the estimated specifications, alongside significant regional variation led by Latin America & the Caribbean. Because Regulatory Quality and log GDP per capita move closely together (`r = 0.831`), their separate associations cannot be cleanly isolated; the evidence is best read as linking lower informality to stronger regulatory governance in tandem with overall income levels rather than identifying a single independent policy lever.

### R Packages Used

```
install.packages(c(
  "tidyverse", "moments", "car", "lmtest", "nortest",
  "tseries", "olsrr", "corrplot", "ggrepel", "patchwork",
  "knitr", "nnet", "MASS"
))
```

## 4. Data Sources

* **Informal Economy Estimates (`MIMIC`):** [World Bank Informal Economy Database](https://www.worldbank.org/en/brief/2024/01/09/informal-economy-database) (Elgin, Kose, Ohnsorge, & Yu, 2021).
* **Macroeconomic, Financial & Digital Indicators (`Internet`, `Credit`, `Trade`, `GDP_PP`, `Unemp`):** [World Bank World Development Indicators (WDI)](https://databank.worldbank.org/source/world-development-indicators) — unemployment series uses ILO modeled estimates reported through WDI.
* **Institutional Quality (`Regulatory`):** [World Bank Worldwide Governance Indicators (WGI)](https://www.worldbank.org/en/publication/worldwide-governance-indicators).
* **Regional Groupings (`Region_*`):** [World Bank Country and Lending Groups](https://datahelpdesk.worldbank.org/knowledgebase/articles/906519-world-bank-country-and-lending-groups).

## 5. References

* Elgin, C., Kose, M. A., Ohnsorge, F., & Yu, S. (2021). *Understanding Informality*. CEPR Discussion Paper 16497, Centre for Economic Policy Research, London. https://cepr.org/publications/DP16497
* Kaufmann, D., & Kraay, A. C. (2024). *The Worldwide Governance Indicators: Methodology and 2024 Update*. Policy Research Working Paper No. 10952, World Bank Group. https://doi.org/10.1596/1813-9450-10952
* Medina, L., & Schneider, F. (2018). *Shadow Economies Around the World: What Did We Learn Over the Last 20 Years?* IMF Working Paper No. 2018/017, International Monetary Fund. https://doi.org/10.5089/9781484338636.001
* Schneider, F., & Enste, D. H. (2000). Shadow economies: Size, causes, and consequences. *Journal of Economic Literature*, 38(1), 77–114. https://doi.org/10.1257/jel.38.1.77

## Author

**Dushyant Kumar Choudhary**

M.A. Economics, Indian Institute of Foreign Trade (IIFT), Kolkata

Guided by **Prof. Nachiketa Chattopadhyay** (Basic Econometrics)
