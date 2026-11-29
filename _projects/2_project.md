---
layout: page
title: Fairness Audit of Hematopoietic Cell Transplantation Survival Prediction
description: An audit of how a post-transplant event-free survival risk score performs across racial groups under ranking and top-k decision criteria.
img: /assets/img/hct-survival-audit-preview.png
report_url: "/assets/pdf/Final-Audit-Report.pdf"
code_url: "https://github.com/Yazhen-L/Fairness-Audit-of-HCR-Survival-Prediction"
importance: 2
---

<style>
body #navbar,
body #navbar .navbar-brand,
body #navbar .navbar-nav,
body #navbar .nav-link,
body #navbar .navbar-toggler,
body #navbar button,
body #navbar span {
  font-family: "Times New Roman", Times, serif !important;
}

body .post,
body .post *,
body .post-header,
body .post-header *,
body .post-title,
body .post-description,
body footer,
body footer * {
  font-family: "Times New Roman", Times, serif !important;
}

body .post {
  font-size: 18px !important;
}

body .post-header .post-description,
body .post-description {
  font-size: 20px !important;
  font-weight: 400 !important;
  line-height: 1.6 !important;
}

body .post article p,
body .post article li {
  font-size: 18px !important;
  line-height: 1.7 !important;
}

body .post article h2 {
  margin-top: 3.5rem !important;
  margin-bottom: 1.2rem !important;
  padding-top: 1.8rem;
  border-top: 1px solid var(--global-divider-color, rgba(128, 128, 128, 0.35));
  line-height: 1.3;
}

body .post article h2:first-of-type {
  margin-top: 2rem !important;
  padding-top: 0;
  border-top: none;
}

body .post article a,
body .post article a:link,
body .post article a:visited,
body .post article a:hover,
body .post article a:active {
  color: var(--global-text-color, currentColor) !important;
  text-decoration: underline !important;
  text-decoration-color: currentColor !important;
  text-underline-offset: 3px;
}
</style>

## Overview

This project audits an algorithmic decision-support system that produces continuous risk scores for post-transplant event-free survival.

The audit treats the score as a prioritization tool under limited clinical capacity. Patients with higher scores could receive enhanced monitoring or earlier follow-up. Therefore, we examine not only how well the system ranks risk, but also whether its use could result in unequal outcomes across racial groups.

## My Contributions

**Role:** Team Leader, Audit Analyst, and Co-author

I set the overall direction of the fairness audit, organized regular meetings, and monitored progress across the project deliverables.

I also developed the audit notebook and contributed to the final report and presentation by:

- conducting data profiling, subgroup analysis, model evaluation, bootstrap analysis, and hard-case analysis;
- writing the Background, Implementation and Validation, and Outcomes sections of the final report;
- preparing the corresponding presentation slides.

## Data and Methodology

The project uses the Kaggle Equity Post-HCT Survival Predictions dataset, which includes 59 demographic, clinical, transplant, treatment, and HLA-related variables. The dataset is synthetically generated with SurvivalGAN, and the outcomes are recorded through `efs` (event indicator) and `efs_time` (time to event-free survival or censoring, measured in months).

For the audit, I prepared the data, engineered HLA-matching features, trained CatBoost and LightGBM models, and combined their outputs into a rank-based ensemble. I evaluated ranking performance with a stratified C-index and assessed subgroup error rates under a top-20% high-risk threshold, using bootstrap resampling to estimate uncertainty.

## Key Findings

### Ranking Performance

The final ADS achieved a stratified C-index of `0.6711`, only modestly above the `0.5` random-ranking benchmark.

### Threshold-Based Fairness

Under the top-20% high-risk policy, the `More than one race` group had a TPR of `0.2233` and an FNR of `0.7767`.

In other words, approximately 77.67% of observed adverse-event cases in this group were not flagged. This unequal rate of missed cases raises a serious fairness concern when the score is used to allocate limited monitoring or follow-up resources.

### Hard-Case Capture

The early-event capture rates were:

- More than one race: `0.3672`
- White: `0.5907`
- Asian: `0.6304`

The `More than one race` group had the lowest capture rate, with only 36.72% of audit-defined hard cases flagged. Together with its lowest TPR and highest FNR, this suggests that the ADS may also be less effective at prioritizing early high-risk cases for this group.

## Conclusion

Based on this audit, we do not recommend deploying the ADS in its current form for autonomous or high-stakes clinical decision-making. 

Before any clinical deployment, the system would require validation on representative real-world data, improved missing-data handling, and fairness-aware threshold or post-processing strategies.

## Output Links

- [Final Audit Report]({{ '/assets/pdf/Final-Audit-Report.pdf' | relative_url }})
- [Project Repository](https://github.com/Yazhen-L/Fairness-Audit-of-HCR-Survival-Prediction)

<script>
document.title = "Yazhen Li | Fairness Audit of HCT Survival Prediction";
</script>
