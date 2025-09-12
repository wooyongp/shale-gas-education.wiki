# Introduction

This project started as a final team project for the undergraduate Causal Inference course(STA4118) at Yonsei University in May 2025.
All results thus far have been produced by [Wooyong Park](wooyongp.github.io) together with the previous team members, Dohyun Choi and Kyungho Kim.


# Abstract

This study investigates the impact of the shale gas boom on regional income and education. As opposed to the common fear of the Dutch Disease that resource booms extract resources from other sectors and deter education investments and related research literature that supports this view, we find that the shale gas boom had a positive impact on overall well-being in the subject regions, particularly on lower-income households. Based on a staggered difference-in-differences framework, we find that the shale gas boom has led to an approximately 4.8%p increase in personal income and 4.8%p increase in the college enrollment rate in the households of the first quantile income in shale gas boom regions after three years of exposure to the shale gas boom. We also employ machine learning methods(XBART, causal forests, and matrix completion) to identify the heterogeneous effects of the shale gas boom on education and income in a data-driven manner and to cope with potential misspecification in the difference-in-differences framework. Our results show that the shale gas boom had a positive impact on education and income for lower-income households, but not for higher-income households. These results buttress our argument that the shale gas boom did not lead to the Dutch Disease in terms of education; rather, it alleviated social
economic inequality and further replenished the college education opportunities for lower-income households.

# Project Pipeline

## Model
TBD, but we can get some idea from the [previous literature](https://github.com/wooyongp/shale-gas-education/wiki/1-Literature-Review), but at the same time, could we use spatial models?

## Empirical ML methods

1. Staggered DiDs

   Callaway and Sant’Anna (2021) and Sun and Abraham (2021) serve as natural baselines. Their main advantages lie in how they handle covariates and how easily they can be applied to repeated cross-sectional data such as the ACS. However, DiD-based models can be prone to misspecification (Athey and Imbens, 2006). To address this, we also aggregate the ACS to the county or PUMA level to construct a panel dataset and implement matrix completion.

2. Treatment Effect Heterogeneity

   The treatment effect of the shale gas boom may vary across different classes and household types. One approach is to pre-specify a set of hypotheses and test for heterogeneity across these predefined groups. Yet this strategy has a well-known drawback: researchers may search over many possible partitions until a detectable heterogeneous treatment effect emerges. To mitigate this, we consider an ML-based meta-learner approach in the spirit of Athey and Wager (JASA, 2018), but tailored to panel data. In particular, we begin by relying on the longbet approach proposed by [Wang et al. (arXiv, 2024)](https://arxiv.org/abs/2406.02530). – Also, we need to make Romano-Wolf correction when using this.

# Next Steps

- Education Data
- Model Specification: consumer utility, spatial analysis
- ML methods including XBART(an R-learner version of `longbet`)