# E-Commerce A/B Testing: End-to-End Analysis

A complete A/B testing analysis on ~294,000 real e-commerce users — from data quality checks through Bayesian inference, power analysis, and CUPED variance reduction.

---

## Motivation

Most A/B testing portfolio projects run a single t-test and call it done. This project covers the full professional workflow used at companies like Netflix, Booking.com, and Airbnb — from data quality checks that most analysts skip (SRM detection, mismatch removal) through to CUPED variance reduction and a Bayesian risk framework.

The dataset is a real e-commerce landing page experiment with ~294,000 users and an interesting result: the new page actually performed worse than the old one. Learning to clearly communicate a null or negative result is just as important as finding a winning variant.

---

## Quick Results

| Metric | Value |
|---|---|
| Control conversion rate | 12.19% |
| Treatment conversion rate | 11.93% |
| Relative lift | -2.2% |
| p-value | 0.026 |
| P(new page better) | ~0% |
| **Recommendation** | **Do not ship new page** |

---

## What Makes This Different

Most A/B testing projects only run a t-test. This project covers the full professional workflow:

1. **Data Quality & SRM** — Sample Ratio Mismatch detection, mismatch removal, deduplication
2. **Frequentist Testing** — Z-test, chi-square, AND permutation test (10K iterations)
3. **Bayesian Analysis** — Beta-Binomial posteriors, P(B>A), expected loss / risk framework
4. **Power Analysis** — Sample size calculator, MDE curves, power curves
5. **CUPED** — Variance reduction technique used at Netflix, Booking.com, Airbnb
6. **Business Report** — Executive-ready findings with visualisations and next steps

---

## Dataset

**E-Commerce Landing Page A/B Test** — ~294,000 users, 22-day experiment (Jan 2017)

| Column | Description |
|---|---|
| `user_id` | Unique user identifier |
| `timestamp` | Time of the visit |
| `group` | `control` (old page) or `treatment` (new page) |
| `landing_page` | `old_page` or `new_page` |
| `converted` | 1 if purchased, 0 otherwise |

The dataset mirrors the structure of the Udacity A/B Testing Dataset. Download from [Kaggle](https://www.kaggle.com/datasets/zhangluyuan/ab-testing) and place as `ab_data.csv` in the root directory.

---

## Notebooks

| Notebook | Topics Covered |
|---|---|
| `01_eda_and_data_quality.ipynb` | Data exploration, SRM check, mismatch removal, daily conversion trends |
| `02_frequentist_ab_test.ipynb` | Z-test, chi-square, permutation test, confidence intervals, Cohen's h |
| `03_bayesian_ab_test.ipynb` | Beta-Binomial model, posterior distributions, P(B>A), expected loss |
| `04_power_analysis_and_cuped.ipynb` | Sample size calculator, power curves, CUPED variance reduction |
| `05_business_report.ipynb` | Full executive report — findings, visualisations, recommendation, next steps |

---

## Setup

```bash
git clone https://github.com/harshp9945/ab-testing-ecommerce.git
cd ab-testing-ecommerce
pip install -r requirements.txt

# Download dataset from Kaggle → save as ab_data.csv in root directory
# Run notebooks in order: 01 → 02 → 03 → 04 → 05
jupyter notebook
```

---

## Key Concepts Covered

**Frequentist**
- Two-proportion Z-test with confidence intervals
- Chi-square test of independence
- Permutation test (distribution-free, 10K iterations)
- Cohen's h effect size

**Bayesian**
- Beta-Binomial conjugate model
- Posterior distributions and credible intervals
- P(B > A) via Monte Carlo sampling
- Expected loss / risk framework

**Experimental Design**
- Sample Ratio Mismatch (SRM) detection
- Power analysis and MDE calculation
- CUPED variance reduction (Deng et al., 2013)

---

## References

- Deng, A., Xu, Y., Kohavi, R., & Walker, T. (2013). *Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre-Experiment Data.* WSDM.
- Kohavi, R., Tang, D., & Xu, Y. (2020). *Trustworthy Online Controlled Experiments.* Cambridge University Press.

---

## Tech Stack

Python · pandas · NumPy · SciPy · statsmodels · matplotlib · seaborn · Jupyter

---

## License

MIT