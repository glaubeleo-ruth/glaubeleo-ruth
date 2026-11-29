### Jungwoo (Leo) Suh — Optimization & Machine Learning

**I build decision systems under hard constraints, and I count a result only once it beats a fixed baseline and passes verification.**

Industrial Engineering × AI Convergence @ Soongsil University (graduating Feb 2028) · Undergraduate Researcher @ Seoul National University · Seoul

[Portfolio](https://glaubeleo-ruth-github-io.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/jungwoo-suh-/)

#### Selected work

**[OGC_2026](https://github.com/glaubeleo-ruth/OGC_2026)** · shipyard block scheduling · team of 2, solver lead  
LBBD matheuristic + ALNS portfolio. Hidden-set objective cut by 49–99.6% from our first accepted entry to the final one, with 100% of solutions feasible.  
`Python` `Gurobi` `OR-Tools CP-SAT`

**[ml-milp-ev-fleet-optimization](https://github.com/glaubeleo-ruth/ml-milp-ev-fleet-optimization)** · EV shuttle dispatch · IIT SURE 2026  
Rolling-horizon MILP vs. nearest-available dispatch over 135 scenarios: service rate 35.3% → 64.6%, deadhead −74%. The learned energy model changed no decisions, so the gain belongs to the optimizer.  
`Python` `PuLP` `scikit-learn`

**[Multimodal_project](https://github.com/tangerlyn/Multimodal_project)** · Qwen3-VL-4B on MMMU · team of 4, lead  
LoRA trained on the model's own correct solutions. Fixing the evaluation setup alone was worth +5.7 pp; truncated answers 88 → 45.  
`PyTorch` `LoRA` `vLLM`

**[food-delivery-delay-prediction](https://github.com/glaubeleo-ruth/food-delivery-delay-prediction)** · imbalanced classification  
A 90%-accuracy KNN had AUC 0.54 and caught almost no delays; XGBoost reached AUC 0.997.  
`Python` `XGBoost`

**[distribution-center-agv-simulation](https://github.com/glaubeleo-ruth/distribution-center-agv-simulation)** · discrete-event model  
Modeled AGV fleet size against workload and located the bottleneck in the packing process (average queue 16.4).  
`Arena`

**Currently:** imaging-sequence optimization for agile Earth-observation satellites.

#### Publication

D. Kweon, K. Kim, **J. Suh**, et al., "Anatomical Support in Sparse-View X-ray-to-CT
Reconstruction: A Controlled Gaussian Splatting Study," accepted at IEEE ICCE 2027.

#### Toolbox

**Optimization** — Gurobi · OR-Tools CP-SAT · PuLP · Arena  
**ML** — PyTorch · Transformers · vLLM · scikit-learn · XGBoost  
**Languages** — Python · C++ · R
