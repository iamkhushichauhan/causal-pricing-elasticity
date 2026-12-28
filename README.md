# Causal Pricing Elasticity & Policy Evaluation

Reproducible causal inference study estimating the effect of an 8% pricing/fee shock on merchant transaction volume using Difference-in-Differences (DiD), Propensity Score Matching (PSM), placebo timing tests, stabilized IPW WLS, and a 500-resample merchant-clustered bootstrap.

## Results Summary
- **Naive post-treatment gap:** `+0.1045` (biased upward by merchant selection)
- **Baseline TWFE DiD ATT:** `-0.1355` (`SE = 0.0057`, `95% CI: [-0.1468, -0.1243]`, implied elasticity `-1.694`)
- **PSM covariate balance (`size_score`):** SMD reduced from `0.5393` to `0.0152` (`439` matched merchants)
- **Placebo cutoff test (week 4):** `+0.0028` (`p = 0.7343`)
- **Matched-sample DiD ATT:** `-0.1389` (`SE = 0.0068`, 500-draw cluster bootstrap `95% CI: [-0.1526, -0.1252]`, implied elasticity `-1.738`)
- **Stabilized IPW WLS DiD ATT:** `-0.1336` (`SE = 0.0061`)

## Artifacts
- `causal_pricing_elasticity.ipynb` — End-to-end Colab workflow
- `did_event_study.png` — Event-study pre-trends and post-shock ATT estimates
- `bootstrap_att_hist.png` — 500-resample merchant-clustered bootstrap distribution
- `causal_elasticity_report.json` — Machine-readable summary of all estimators and diagnostics

## Note on Data
Uses a controlled synthetic merchant-week panel with selection bias and a known ground-truth shock (`ATT = -0.14` on log volume) so estimator recovery and pre-trend diagnostics can be verified directly.
