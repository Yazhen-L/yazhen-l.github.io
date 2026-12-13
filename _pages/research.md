---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
---


<style>
/* Research page overview */
.research-overview {
  margin-top: 1.5rem;
  margin-bottom: 2.5rem;
  line-height: 1.6;
}

/* Expandable research details */
details {
  margin-top: 2rem;
  margin-bottom: 3rem;
}

details > summary {
  display: list-item !important;
  list-style: disclosure-closed !important;
  margin-bottom: 2.5rem;
  cursor: pointer;
  color: var(--global-text-color, currentColor) !important;
  font-family: "Times New Roman", Times, serif !important;
  text-decoration: underline;
  text-decoration-color: currentColor !important;
  text-underline-offset: 3px;
}

details[open] > summary {
  list-style: disclosure-open !important;
}

details > summary::marker {
  color: var(--global-text-color, currentColor) !important;
}

details > summary:hover {
  color: var(--global-text-color, currentColor) !important;
}

/* Links inside the Research page */
body .post a,
body .post a:link,
body .post a:visited,
body .post a:hover,
body .post a:active,
body .post a:focus {
  color: var(--global-text-color, currentColor) !important;
  text-decoration-line: underline !important;
  text-decoration-color: currentColor !important;
  text-underline-offset: 3px;
  text-decoration-thickness: 1px;
}

/* Explicit dark-mode colors */
html[data-theme="dark"] body .post a,
html[data-theme="dark"] body .post a:link,
html[data-theme="dark"] body .post a:visited,
html[data-theme="dark"] body .post a:hover,
html[data-theme="dark"] body .post a:active,
html[data-theme="dark"] body .post a:focus,
html[data-theme="dark"] details > summary {
  color: #f5f5f5 !important;
  text-decoration-color: #f5f5f5 !important;
}

html[data-theme="dark"] details > summary::marker {
  color: #f5f5f5 !important;
}

/* Font for the top navigation bar */
body .navbar,
body .navbar a,
body .navbar button,
body .navbar-brand,
body .navbar-nav,
body .nav-link,
body .navbar span:not(.fas):not(.far):not(.fab),
body .navbar *:not(i):not(svg):not(path):not(.fas):not(.far):not(.fab) {
  font-family: "Times New Roman", Times, serif !important;
}

/* Font for the search window */
body #search-modal,
body #search-modal *,
body .search-modal,
body .search-modal *,
body .search-overlay,
body .search-overlay * {
  font-family: "Times New Roman", Times, serif !important;
}

/* Times New Roman for the Research page */
body .post,
body .post *,
body .post-header,
body .post-header *,
body .post-title {
  font-family: "Times New Roman", Times, serif !important;
}

/* Larger Research page text */
body .post {
  font-size: 18px !important;
}

body .post p,
body .post li {
  font-size: 18px !important;
}
</style>



## Activation Steering for Clarification in LLMs

**Role**: Researcher<br>
**Period**: June 2026 – Present<br>
**Advisor**: [Professor Ian G. Harris](https://ics.uci.edu/~iharris/)<br>
**Status**: In progress - I am currently analyzing experimental results and preparing to organize the work toward a research paper.
  
### Background

Large language models (LLMs) often receive ambiguous questions. Directly answering such questions can force the model to commit to an interpretation that the user may not intend. This project studies whether activation steering can instead encourage an LLM to recognize missing information and ask a targeted clarification question before answering.

<details markdown="1">
<summary>View more details</summary>

### My Work

My work has focused on four components:

1. **Clarification-Need Filtering and Data Preparation**

   I developed a staged pipeline to identify questions that genuinely require clarification, exclude cases that can be answered without resolving an ambiguity, retain examples centered on a single missing semantic dimension, and structure the remaining questions for subsequent analyses.

2. **LLM Internal Representations and Activation Patterns**

   I recorded different hidden representations of the model and evaluated whether the resulting representations were sufficiently stable and distinguishable.

3. **Controlled Activation-Steering Experiments**

   I designed and implemented multiple intervention designs to study how activation steering changes clarification behavior.

4. **Response Evaluation and Result Review**

   I developed an evaluation framework to systematically assess the quality and reliability of clarification behavior across steering experiments.

<small><sup>1</sup> The dataset and source code will be made available upon request.</small>

### Current Progress

I am currently conducting a systematic review of the experimental outputs and developing this work into a research paper under the guidance of Professor Harris.

### Future Work

Future work will:

- Evaluate whether incorporating users' clarification responses improves the accuracy of subsequent model answers.

- Compare the proposed approach with alternative methods for handling ambiguous questions while assessing its effects on overall model performance.

- Extend the activation-steering approach to questions that require clarification of multiple pieces of information.

</details>

<hr class="research-divider">

## Temperature Measurement, Index Construction, and Electricity-Market Risk in ERCOT

<p class="research-overview">
Weather variation can affect electricity demand and create financial exposure that cannot be fully hedged through electricity prices alone. This project studies how temperature measurements and regional Heating Degree Day (HDD) and Cooling Degree Day (CDD) index construction affect electricity-market risk in Texas ERCOT.</p>

**Role:** Researcher<br>
**Period:** October 2025 – Present<br>
**Affiliation:** [RiskEcon<sup>®</sup> Lab at NYU](https://wp.nyu.edu/riskeconlab/)<br>
**Advisors:** [Dr. David K. A. Mordecai](https://wp.nyu.edu/riskeconlab/leadership/david-k-a-mordecai/), [Dr. Gabriel Provencher Langlois](https://gabrielpl.com/), and [Dr. Christoph Graf](https://policyintegrity.org/about/bio/christoph-graf)<br>
**Status:** In progress - I am currently working under the guidance of my advisors toward co-authoring research papers.

<details markdown="1">
<summary>View more details</summary>
  
### Background

Non-catastrophic weather variation can create uncertainty in cash flows and other economic payoffs by changing the quantity of underlying production or consumption. Because such quantity exposure cannot be fully hedged using price-based instruments alone, weather derivatives condition payoffs on observable weather measurements and pre-specified indices such as Heating Degree Days (HDD) and Cooling Degree Days (CDD). Choices such as the underlying temperature observations, spatial aggregation method, and index construction can have temperature-index basis risk and electricity market implications.

The empirical scope of our research is the Texas Electric Reliability Council of Texas (ERCOT) market. The current work focuses on temperature measurement and regional temperature-index construction. Planned extensions examine relationships among regional temperature measures, ERCOT load, and nodal locational marginal prices, as well as extreme load and price observations and basis-risk and hedging analysis using realized electricity-market spread volatility.

### Research Questions

The following questions summarize the main aspects of this research that I have investigated to date:

- How sensitive are county-level temperature estimates to spatial sampling and interpolation methods?
- How do alternative population and manufacturing-employment weights change regional HDD and CDD baskets?
- After removing annual seasonality, how much short-run autocorrelation and volatility clustering remains in degree-day and temperature-anomaly series?
- After calendar-date seasonal adjustment, how closely do temperature-anomaly distributions and tails follow Gaussian benchmarks?

### My Work

My work has focused on four themes:
1. **Prototyping Errors and Sensitivity Analysis for Temperature Measurement Data Fusion**
2. **Regional Temperature Baskets and Their Potential to Explain Differences in Economic Exposure (e.g., Basis Risk)**
3. **Seasonality and Temporal Dependence**
4. **Gaussian Approximation and Tail Behavior of Regional Temperature Anomalies**

I independently implemented all code used in these analyses and prepared the accompanying research report documenting the data construction, methodology, empirical analyses, results, and current progress.<sup>2</sup>

<small><sup>2</sup> Source code and selected visualizations will be available upon request.</small>

### Current Progress

Building on above analyses, I am currently working under the guidance of my advisors toward co-authoring research papers. 

### Future Work

Future work will:

- Extend the preceding research, co-advised by Dr. Mordecai and Dr. Provencher Langlois, to an analysis of nodal locational marginal price (LMP) responses. This extension will be primarily co-advised by Dr. Graf.

- Apply the nodal LMP response analysis within a joint peaks-over-threshold (POT) framework to estimate corresponding load and price extremes, while also examining occurrences of negative-price sign changes. This work will be primarily co-advised by Dr. Provencher Langlois.

- Conduct an empirical analysis, primarily co-advised by Dr. Mordecai, to estimate realized spread volatility and evaluate basis risk and hedging performance. This analysis will consider node-specific DAM–RT and TBx positions, as well as spreads across nodal baskets and seasonal strips, conditional on market-implied heat rates.

</details>


<script>
document.title = "Yazhen Li | Research";
</script>
