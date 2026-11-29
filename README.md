<div align="center">

## Jungwoo (Leo) Suh

**Optimization × Machine Learning** · Industrial Engineering × AI Convergence @ Soongsil University · Undergraduate Researcher @ Seoul National University

*I build decision systems under hard constraints, and I count a result only once it beats a fixed baseline and passes verification.*

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://glaubeleo-ruth-github-io.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jungwoo-suh-/)

</div>

---

### 🏗️ [OGC_2026](https://github.com/glaubeleo-ruth/OGC_2026) — Shipyard block scheduling
*Optimization Grand Challenge 2026 · team of 2, solver lead*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ogc_schedule_dark.gif">
  <img src="assets/ogc_schedule.gif" alt="Certified-optimal schedule of irregular ship blocks across two bays, played back day by day" width="100%">
</picture>

**−49% to −99.6%** hidden-set objective, first accepted entry → final · **100%** feasible solutions · proven-optimal on structured instances  
LBBD matheuristic + ALNS portfolio, with watchdogs so the entry point never crashes, times out, or returns unverified work.  
`Python` `Gurobi` `OR-Tools CP-SAT`

### 🚐 [ml-milp-ev-fleet-optimization](https://github.com/glaubeleo-ruth/ml-milp-ev-fleet-optimization) — EV shuttle dispatch
*IIT SURE research program, 2026*

<img src="assets/ev_fleet.gif" alt="Side-by-side playback: MILP dispatch serves 35 trips vs. 27 for the greedy baseline" width="100%">

**Service rate 35.3% → 64.6%** · **deadhead −74%** · mean of 135 scenarios vs. nearest-available dispatch  
Rolling-horizon MILP with an ML energy model. The energy model changed no decisions in any scenario, so the gain belongs to the optimizer, and the README says so.  
`Python` `PuLP` `scikit-learn`

<table>
<tr>
<td width="50%" valign="top">

### 🧠 [Multimodal_project](https://github.com/tangerlyn/Multimodal_project)
*Qwen3-VL-4B on MMMU · team of 4, lead*

<img src="assets/mmmu_truncation.png" alt="Truncated answers drop from 88 to 47 on MMMU val after H-SFT" width="100%">

**+5.7 pp** from fixing the evaluation setup alone · truncated answers **88 → 47**  
LoRA trained on the model's own correct solutions.  
`PyTorch` `LoRA` `vLLM`

</td>
<td width="50%" valign="top">

### 🛵 [food-delivery-delay-prediction](https://github.com/glaubeleo-ruth/food-delivery-delay-prediction)
*Imbalanced classification*

<img src="assets/delivery_roc.png" alt="ROC curves: KNN AUC 0.539 vs XGBoost AUC 0.997" width="100%">

A **90%-accuracy KNN had AUC 0.54** and caught almost no delays; XGBoost reached **AUC 0.997**.  
`Python` `XGBoost`

</td>
</tr>
</table>

**Also:** [distribution-center-agv-simulation](https://github.com/glaubeleo-ruth/distribution-center-agv-simulation) — Arena model of AGV fleet size vs. workload that located the bottleneck in packing (avg. queue 16.4)  
**Currently:** imaging-sequence optimization for agile Earth-observation satellites

---

### 📄 Publication

D. Kweon, K. Kim, **J. Suh**, et al., "Anatomical Support in Sparse-View X-ray-to-CT Reconstruction: A Controlled Gaussian Splatting Study," *accepted at IEEE ICCE 2027*.

### 🧰 Toolbox

**Optimization** &nbsp; ![Gurobi](https://img.shields.io/badge/Gurobi-DD2113?style=flat-square) ![OR-Tools](https://img.shields.io/badge/OR--Tools_CP--SAT-4285F4?style=flat-square&logo=google&logoColor=white) ![PuLP](https://img.shields.io/badge/PuLP-6f42c1?style=flat-square) ![Arena](https://img.shields.io/badge/Arena_Simulation-1f6feb?style=flat-square)  
**ML** &nbsp; ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)  
**Languages** &nbsp; ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
