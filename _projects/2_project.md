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

This project audits an algorithmic decision-support system (ADS) that produces continuous patient-level risk scores for post-transplant event-free survival.

For this audit, the ADS is interpreted as a prioritization tool used under limited clinical capacity. Patients with higher risk scores could be prioritized for enhanced monitoring, earlier follow-up, or additional supportive care. The score is therefore evaluated as a relative risk ranking.

## My Contributions

**Role:** Audit Analyst and Co-author

My contributions included:

- setting the overall direction of the fairness audit, organizing regular team meetings, monitoring project progress, and following up on deliverables;
- implementing the audit notebook for data profiling, subgroup analysis, model evaluation, bootstrap analysis, and hard-case analysis;
- writing the Background, Implementation and Validation, and Outcomes sections of the final report;
- preparing the corresponding presentation slides.

## Audit Focus

The audit examines three related dimensions:

- ranking performance across recipient racial groups;
- threshold-based differences in true-positive, false-positive, and false-negative rates;
- the capture of patients who experience adverse events during the early follow-up period.

Because missed high-risk patients may experience delayed recognition or support, the audit places particular emphasis on false-negative rates and hard-case capture<sup>1</sup>.

<small><sup>1</sup> In this audit, “hard cases” refers specifically to patients with an observed event and an <code>efs_time</code> of no more than 3.389 months. “Hard-case capture” is the proportion of these cases assigned to the top-20% high-risk group. This is an audit-specific operational definition rather than a general clinical classification.</small>

## Data and Methodology

The analysis uses the Kaggle Equity Post-HCT Survival Predictions dataset, which contains 59 recipient- and donor-related variables covering demographic, clinical, transplant, treatment, and HLA-matching information. The outcomes are represented by `efs`, an event indicator, and `efs_time`, the time to event-free survival or censoring in months.

The dataset is synthetically generated using SurvivalGAN based on a large real-world cohort. Its equal representation across racial categories supports controlled subgroup analysis, but may not reflect real-world racial prevalence, measurement noise, or missingness mechanisms.

The audited pipeline combines missing-value handling, HLA-matching feature engineering, out-of-fold survival-target construction, CatBoost and LightGBM models, and a rank-based weighted ensemble. Ranking performance is evaluated using a stratified Concordance Index, while operational fairness is assessed under a top-20% high-risk threshold using TPR, FPR, and FNR.

Stratified bootstrap resampling is used to estimate 95% confidence intervals. In this audit, hard cases are defined as patients with an observed event and an `efs_time` of no more than 3.389 months. Hard-case capture refers to the proportion of these cases assigned to the top-20% high-risk group.

## Key Findings

### Ranking Performance

The final ADS achieved an overall stratified C-index of `0.6711`.

Although this score exceeds the `0.5` random-ranking benchmark, the improvement is limited. The score is only `0.1711` above the random-ranking reference point, indicating modest discrimination beyond random ordering. This level of performance does not support independent high-stakes medical decision-making.

Subgroup C-index estimates ranged from `0.6684` for White patients to `0.6952` for Asian patients. Because the bootstrap confidence intervals overlap, these differences should not be interpreted as conclusive evidence that one group has definitively lower ranking performance. However, the absence of a conclusive subgroup difference in C-index does not establish that the ADS is fair. Ranking performance and downstream decision behavior must be evaluated separately.

### Threshold-Based Fairness

Under the same top-20% decision budget, the continuous risk score is converted into a binary high-risk decision. This makes it possible to examine how the ADS would allocate limited monitoring or supportive-care capacity across racial groups.

For the group identified as `More than one race`, the audit reported:

- TPR: `0.2233`
- FNR: `0.7767`

Thus, approximately 77.67% of observed adverse-event cases in this group were not flagged under the audited operating point.

If being flagged were to trigger enhanced monitoring, earlier follow-up, or additional supportive care, patients in this group would be less likely to receive those potential benefits despite experiencing an observed adverse event.

Some groups exhibited higher false-positive rates, which may indicate greater false-alarm burden and additional resource use. Nevertheless, the audit treats unequal false-negative rates as the more urgent fairness concern because missed high-risk patients may experience delayed recognition or support.

### Hard-Case Capture

Using the audit-specific definition above, the `More than one race` group also had the lowest capture rate for early-event hard cases:

- More than one race: `0.3672`
- White: `0.5907`
- Asian: `0.6304`

Under the same top-20% capacity constraint, the ADS captured only 36.72% of early-event cases in the `More than one race` group. In other words, approximately 63.28% of these clinically urgent cases were not included in the high-risk group.

This disparity has direct fairness implications. The group with the lowest capture rate for early adverse events is also the group with the lowest TPR and highest FNR in the broader threshold-based analysis. Therefore, the results suggest that the ADS may be least effective at prioritizing early high-risk cases for this group.

The hard-case findings reinforce the threshold-based fairness concern: even if subgroup C-index differences are not conclusive under bootstrap uncertainty, the ADS can still produce substantial inequities when its risk scores are used to allocate a fixed amount of clinical attention.

## Conclusion

Based on this audit, we do not recommend deploying the ADS in its current form for autonomous or high-stakes clinical decision-making. 

Before any clinical deployment, the system would require validation on representative real-world data, improved missing-data handling, and fairness-aware threshold or post-processing strategies.

## Limitations 

The dataset is synthetic and equally represents racial categories, so the findings may not generalize to real-world patient populations. Group-specific missingness and the current imputation strategy may also contribute to unequal model behavior. This audit is not a clinical validation study and does not support deployment of the ADS in its current form.

Potential next steps include validating the system on representative real-world data, improving missing-data handling, and evaluating fairness-aware thresholding or post-processing methods.

## Output Links

- [Final audit report]({{ '/assets/pdf/Final-Audit-Report.pdf' | relative_url }})
- [Project repository](https://github.com/Yazhen-L/Fairness-Audit-of-HCR-Survival-Prediction)

<script>
document.title = "Yazhen Li | Fairness Audit of HCT Survival Prediction";
</script>
