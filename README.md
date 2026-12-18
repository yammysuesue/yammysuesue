![Yixuan (Joanne) Zeng, Statistics PhD student at the University of Georgia](assets/joanne.svg)

I study how uncertainty shapes decisions in health research. My work ranges from calibrating infectious disease models to estimating survival differences over time. I also build machine learning tools for signals and images.

[Google Scholar](https://scholar.google.com/citations?user=CRzTCHsAAAAJ&hl=en) &nbsp; · &nbsp; [Selected projects](#selected-projects) &nbsp; · &nbsp; [Research](#research) &nbsp; · &nbsp; [Publications](#publications)

<img src="./assets/titi_banner.png" width="100%" alt="Titi, my cat" />

<a name="selected-projects"></a>

## ![Selected projects](assets/headings/projects.svg)

<p align="center">
<a href="https://github.com/yammysuesue/R-pipeline-for-dynamic-RMST-confidence-bands-on-SEER-breast-cancer-data"><img src="assets/cards/survival.svg" width="350" alt="Breast cancer survival over time"/></a>
<a href="https://github.com/yammysuesue/Heart-Rate-and-Respiratory-Rate-Prediction"><img src="assets/cards/pulse.svg" width="350" alt="Two vital signs from one pulse signal"/></a>
<br/>
<a href="https://github.com/yammysuesue/vit"><img src="assets/cards/vision.svg" width="350" alt="Weed identification with DINOv2"/></a>
<a href="https://github.com/yammysuesue/intern-radar"><img src="assets/cards/radar.svg" width="350" alt="InternRadar"/></a>
</p>

<details>
<summary>Project notes, figures and live demo</summary>

**[Breast cancer survival over time](https://github.com/yammysuesue/R-pipeline-for-dynamic-RMST-confidence-bands-on-SEER-breast-cancer-data)**

How does the choice of follow-up horizon change a survival comparison? I examined dynamic RMST differences and simultaneous confidence bands in **5,453 women** in the SEER registry.

[Study figures](https://github.com/yammysuesue/R-pipeline-for-dynamic-RMST-confidence-bands-on-SEER-breast-cancer-data#how-to-read-the-curves) · R · Survival analysis

**[Two vital signs from one pulse signal](https://github.com/yammysuesue/Heart-Rate-and-Respiratory-Rate-Prediction)**

I combined a 1D CNN with signal features to estimate heart and respiratory rates. Mean absolute errors on simulated windows were **0.63 beats/min** and **0.15 breaths/min**.

[Agreement plots](https://github.com/yammysuesue/Heart-Rate-and-Respiratory-Rate-Prediction/tree/main/results/20251201_191821/evaluation/Fig) · PyTorch · SciPy

**[Weed identification with DINOv2](https://github.com/yammysuesue/vit)**

I trained an attention pooling head on frozen vision features for **10 species**. After excluding two exact matches that also appeared in the training and validation pool, **160 of 162** test predictions were correct.

[Error analysis](https://github.com/yammysuesue/vit/tree/main/error_analysis) · Python · Vision Transformers

**[InternRadar](https://github.com/yammysuesue/intern-radar)**

I built a dashboard that screens US internships for doctoral students, links to employer listings and tracks applications. The public job feed stays separate from personal records.

[Live dashboard](https://intern-radar-yz.blueblanket16.chatgpt.site) · TypeScript · Python

</details>

<a name="research"></a>

## ![Research](assets/headings/research.svg)

<p align="center">
<img src="assets/cards/bayesian.svg" width="231" alt="Bayesian computation with SMC-ABC and 45,000 simulations" />
<img src="assets/cards/kidney.svg" width="231" alt="Kidney function and urinary biomarkers in 125 participants" />
<a href="https://github.com/yammysuesue/risk-assessment-campy"><img src="assets/cards/environment.svg" width="231" alt="Environmental exposure modeling with R and Stan — open repository" /></a>
</p>

<details>
<summary>Research methods and study details</summary>

**Bayesian computation**

I built a bank of **45,000 simulations** on a computing cluster to calibrate an agent-based model of schistosomiasis transmission. I estimate **15 free parameters** using SMC-ABC and compare methods by measuring how much uncertainty narrows after calibration.

**Kidney function**

I studied the reliability of repeated measurements and evaluated whether **10 urinary biomarkers** improve prediction of changes in kidney function in a cohort of 125 participants.

**Environmental exposure**

I use R and Stan to study uncertainty in estimates of Campylobacter exposure across multiple pathways.

</details>

<a name="publications"></a>

## ![Publications](assets/headings/publications.svg)

- **First author** · [Determination of prognostic factors of breast cancer patients: Application of a dynamic restricted mean survival time curve](https://github.com/yammysuesue/R-pipeline-for-dynamic-RMST-confidence-bands-on-SEER-breast-cancer-data) · *Chinese Journal of Health Statistics*, 2022
- **Co-second author** · [Systematic Review and Meta-Analysis of Clinical Severity and Population-Specific Outcomes of Human Metapneumovirus Infection](https://doi.org/10.1093/ofid/ofag634) · *Open Forum Infectious Diseases*, 2026

<a name="technical-toolkit"></a>

## ![Technical toolkit](assets/headings/toolkit.svg)

![Statistical computing](assets/headings/statistics.svg) &nbsp; ![R](https://img.shields.io/badge/R-DCD6F6?style=flat) ![SAS](https://img.shields.io/badge/SAS-DCD6F6?style=flat) ![Stan](https://img.shields.io/badge/Stan-DCD6F6?style=flat) ![SQL](https://img.shields.io/badge/SQL-DCD6F6?style=flat)

![Machine learning](assets/headings/learning.svg) &nbsp; ![Python](https://img.shields.io/badge/Python-CBE8F1?style=flat) ![PyTorch](https://img.shields.io/badge/PyTorch-CBE8F1?style=flat) ![scikit-learn](https://img.shields.io/badge/scikit--learn-CBE8F1?style=flat) ![XGBoost](https://img.shields.io/badge/XGBoost-CBE8F1?style=flat) ![SHAP](https://img.shields.io/badge/SHAP-CBE8F1?style=flat)

![Research workflows](assets/headings/workflows.svg) &nbsp; ![Linux](https://img.shields.io/badge/Linux-F4D6E6?style=flat) ![Slurm](https://img.shields.io/badge/Slurm-F4D6E6?style=flat) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-F4D6E6?style=flat) ![Quarto](https://img.shields.io/badge/Quarto-F4D6E6?style=flat) ![LaTeX](https://img.shields.io/badge/LaTeX-F4D6E6?style=flat)

---

<p align="center">
  <img src="./assets/titi_happy!.jpg" width="160" alt="Titi, also known as Timothy" /><br/>
  <em>Meet Titi (Timothy), my Chinese Li Hua and research companion. 🐾</em>
</p>
