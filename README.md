# Yixuan (Joanne) Zeng

**Statistics PhD student at the University of Georgia** · Biostatistics, data science & machine learning

I study how to draw conclusions from imperfect health data. My research uses Bayesian simulation to study infectious disease transmission and survival analysis to compare outcomes over time. I also build models for physiological signals and images.

**Seeking Summer 2027 internships** in biostatistics, data science and machine learning.

<img src="./assets/titi_banner.png" width="100%" alt="Titi, my cat" />

## Selected projects

### [Heart and respiratory rates from a single pulse signal](https://github.com/yammysuesue/Heart-Rate-and-Respiratory-Rate-Prediction)

Can one 10-second recording capture both rates? I combined a 1D convolutional network with time and frequency features, then trained separate prediction heads. On **19,200 held-out signal windows**, mean absolute error was **0.63 beats/min** for heart rate and **0.15 breaths/min** for respiratory rate.

[PyTorch model](https://github.com/yammysuesue/Heart-Rate-and-Respiratory-Rate-Prediction/blob/main/ppg_hr_rr_model.py) · [Agreement plots](https://github.com/yammysuesue/Heart-Rate-and-Respiratory-Rate-Prediction/tree/main/results/20251201_191821/evaluation/Fig)

### [Plant identification with DINOv2](https://github.com/yammysuesue/vit)

I trained a classifier on frozen Vision Transformer features to distinguish **10 weed species**. It classified **162 of 164 test images** correctly. Both errors in the linked predictions pointed to the same species, Palmer amaranth.

[Training code](https://github.com/yammysuesue/vit/blob/main/train_dinov2_stage1.py) · [Confusion matrix](https://github.com/yammysuesue/vit/blob/main/confusion_matrix.csv) · [Two misclassified images](https://github.com/yammysuesue/vit/blob/main/error_analysis/misclassified_grid.png)

### [InternRadar](https://github.com/yammysuesue/intern-radar)

I built a search and tracking tool for PhD students looking for US internships. A Python pipeline checks eligibility against employer listings. The React and TypeScript dashboard lets applicants compare pay, open the original posting and track applications.

[Live dashboard](https://intern-radar-yz.blueblanket16.chatgpt.site) · [Eligibility tests](https://github.com/yammysuesue/intern-radar/blob/main/pipeline/test_scan.py)

## Statistical research

- **Infectious disease modeling** · I use sequential Monte Carlo approximate Bayesian computation to calibrate an agent-based model of schistosomiasis transmission in the Lake Victoria region.
- **Survival analysis** · I study how differences in restricted mean survival time change across follow-up horizons in SEER breast cancer data.
- **[Environmental exposure assessment](https://github.com/yammysuesue/risk-assessment-campy)** · I work with R and Stan to quantify uncertainty in estimates of Campylobacter exposure across multiple pathways.

## Tools I use

**Statistical computing** · R, SAS, Stan, SQL  
**Machine learning** · Python, PyTorch, scikit-learn, XGBoost, SHAP  
**Research workflows** · Linux, Slurm, GitHub Actions, Quarto, LaTeX

---

<p align="center">
  <img src="./assets/titi_happy!.jpg" width="160" alt="Titi, also known as Timothy" /><br/>
  <em>Meet Titi (Timothy), my Chinese Li Hua and research companion. 🐾</em>
</p>
