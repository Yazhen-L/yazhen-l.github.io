---
layout: page
title: Graduate Admission Prediction Platform 🎓
description: An interactive Streamlit platform for exploring graduate-admission data, comparing regression models, and interpreting model-based admission estimates.
img: /assets/img/graduate-admission-demo.gif
output_url: "https://graduate-university-admission-fullversion.streamlit.app/"
code_url: "https://github.com/Yazhen-L/Graduate-University-Admission.FullVersion"
importance: 1
---

<style>
  /* Improve spacing between major sections */
body .post article h2 {
  margin-top: 3.5rem !important;
  margin-bottom: 1.2rem !important;
  padding-top: 1.8rem;
  border-top: 1px solid var(--global-divider-color, rgba(128, 128, 128, 0.35));
  line-height: 1.3;
}

/* Do not add a separator above the first section */
body .post article h2:first-of-type {
  margin-top: 2rem !important;
  padding-top: 0;
  border-top: none;
}

body .post article p {
  margin-bottom: 1.4rem !important;
  line-height: 1.7 !important;
}

body .post article ul {
  margin-top: 0.8rem !important;
  margin-bottom: 1.8rem !important;
}

body .post article li {
  margin-bottom: 0.6rem !important;
  line-height: 1.6 !important;
}

body .post article .caption {
  margin-top: 0.8rem;
  margin-bottom: 2rem;
  font-size: 0.9em;
  text-align: center;
}
  
/* Project overview card description */
body .post .projects .card-body .card-text,
body .projects .card-body .card-text,
body .projects .card-body .card-text * {
  font-family: "Times New Roman", Times, serif !important;
  font-size: 20px !important;
  font-weight: 400 !important;
  line-height: 1.6 !important;
}

/* Project overview page subtitle */
body .post .post-description {
  font-family: "Times New Roman", Times, serif !important;
  font-size: 20px !important;
  font-weight: 400 !important;
  line-height: 1.6 !important;
}
body .post,
body .post *,
body .post-header,
body .post-header *,
body .post-title,
body .navbar-brand,
body .nav-link,
body footer,
body footer * {
  font-family: "Times New Roman", Times, serif !important;
}

body .post {
  font-size: 18px !important;
}

body .post a,
body .post a:link,
body .post a:visited,
body .post a:hover,
body .post a:active,
body .post a:focus {
  color: var(--global-text-color, currentColor) !important;
  text-decoration: underline !important;
  text-decoration-color: currentColor !important;
  text-underline-offset: 3px;
}
</style>

## Overview

Graduate admission outcomes are associated with multiple applicant attributes, including undergraduate performance, statements of purpose, recommendation letters, and so on.

The platform is designed as an educational and exploratory tool. It allows users to examine the dataset, compare regression models, generate customized predictions, and investigate how different features influence model outputs.

## Analytical Scope

The platform combines dataset inspection, interactive visualization, customized regression-based prediction, model evaluation, and model explainability. It supports Linear Regression, Decision Tree, Random Forest, XGBoost, and Deep Learning models, with additional model comparison through PyCaret. The platform also uses SHAP to examine feature contributions and MLflow with DagsHub to record selected model-training experiments.

## Demonstration Preview

<video
  controls
  preload="metadata"
  playsinline
  style="width: 100%; max-width: 1000px; display: block; margin: 1.5rem 0 0.8rem;"
>
  <source
    src="/assets/img/graduate-admission-demo-detail.mp4"
    type="video/mp4"
  >
  Your browser does not support the video tag.
</video>

<p class="video-caption">
  Demonstration of the Graduate Admission Prediction Platform.
</p>

## My Contributions

**Role:** Project Leader

As project leader, I directed the team's planning and execution by assigning responsibilities, setting internal deadlines, monitoring progress, and ensuring that each module was completed and integrated on schedule.

From a technical standpoint, my work extended beyond model development to include data selection, workflow design, interface development, integration of the team's separate sections into a unified application, and deployment.

- I helped identify a more comprehensive admissions dataset and established a collaborative workflow combining Streamlit development with a shared Google Colab workspace.
- I designed and implemented the Introduction section and expanded the Prediction section with additional regression models, Deep Learning, PyCaret-based comparison, evaluation metrics, and user-input summaries.
- I integrated the team members' modules into the final application, refined the interface, contributed to deployment troubleshooting, and led the final demonstration.

## Technical Implementation

The application was implemented in Python with Streamlit. pandas and NumPy were used for data processing; Matplotlib, Seaborn, Plotly, and AgGrid for visualization; scikit-learn, XGBoost, PyTorch, and PyCaret for modeling; SHAP for model explainability; and MLflow with DagsHub for experiment tracking.

## Results and Insights

Exploratory analysis reports positive correlations between the target variable, `Chance of Admit`, and CGPA (0.88), GRE Score (0.81), and TOEFL Score (0.79).

SHAP analysis identifies CGPA, GRE Score, and Letter of Recommendation strength among the strongest model-attributed contributors. The prepared PyCaret comparison identifies CatBoost Regressor as the best-performing model.

These results describe empirical associations in the dataset and attribution patterns produced by the trained models. They do not establish causal effects or represent actual admissions decisions.

## Output Links

- [View Live Platform](https://graduate-university-admission-fullversion.streamlit.app/)
- [View Source Code](https://github.com/Yazhen-L/Graduate-University-Admission.FullVersion)

<script>
document.title = "Yazhen Li | Graduate Admission Prediction Platform";
</script>
