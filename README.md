# Hardik Tankaria, PhD

**ML Research Engineer** (Optimization · AI for Science · Bayesian Methods · End-to-End ML Systems)

Building production-grade ML systems backed by a PhD in optimization for ML. I design machine learning and optimization algorithms and enhance them from theory to deployed systems, spanning applications in healthcare imaging, scientific discovery, federated learning, and neural-guided search.

📍 Japan &nbsp;|&nbsp; 📧 hardiktankaria1406@gmail.com &nbsp;|&nbsp; 🌐 [hardy-opt.github.io](https://hardy-opt.github.io) 

---

## About Me
I'm an ML Research Engineer at a Material Informatics company in Tokyo, with a PhD in Optimization for ML from **Kyoto University** (JICA-sponsored). My work lies at the intersection of **scalable optimization for ML and DL**, **Bayesian methods**, and **AI for Science**.

Currently, I'm working on:
- **Image-augmented Multi-Stage Bayesian Optimization (MSBO)** for self-driving laboratories
- **Agentic LLM frameworks** with knowledge ontologies for cost-aware experimental decisions
- **Multi-fidelity Bayesian Optimization** for materials science and lab automation

Previously I developed neural-guided search algorithms (Bidirectional A*, MCTS) for retrosynthetic pathway planning in chemistry, benchmarking against MIT Coley group's state-of-the-art methods.

During my PhD (Kyoto University, JICA-sponsored), I worked on large-scale and non-convex optimization — second-order methods, variance reduction, Nyström-approximated curvature — and my applied work spans medical AI, materials discovery, retrosynthetic planning, and federated learning.

---

## Research Interests

```
Scalable Optimization          →  Second-order methods, variance reduction, Nystrom approximation
Medical Imaging                →  MRI tumor/lung cancer classification, curvature-aware optimization
Bayesian Optimization          →  Multi-stage, multi-fidelity, image-augmented surrogates
AI for Science                 →  Self-driving labs, retrosynthesis, materials informatics
Neural-Guided Search           →  A*, MCTS, AND-OR trees for chemical space exploration
Federated & Distributed ML     →  Privacy-preserving algorithms, communication efficiency
```

---
 
### Where My Work Applies
 
| Domain | What I bring |
|---|---|
| **Healthcare / Medical AI** | End-to-end MRI tumor-detection pipeline (~88% accuracy); curvature-aware optimizers for data-scarce medical settings |
| **Industrial R&D / AI for Science** | Bayesian optimization for autonomous experimentation; neural-guided search over chemical databases; Toshiba-funded industrial research |
| **LLM Agents / End-to-End ML** | Agentic LLM frameworks with knowledge ontologies for cost-aware decision-making; full pipelines from data to deployed search systems |
| **Optimization & Energy Systems** | Large-scale, multi-fidelity, and second-order optimization — directly transferable to scheduling, resource allocation, and energy-systems problems |
| **Federated & Distributed ML** | Communication- and memory-efficient curvature methods for privacy-preserving training |
 
---
 
### Selected Projects
 
**Convergent Bidirectional Synthesis Planning**
Neural-guided bidirectional A\* / AND–OR tree search for retrosynthesis, with proof-tree-complete meeting detection for convergent routes. Benchmarked neural-guided search against established baselines (Retro\*) over USPTO / ChEMBL / COCONUT databases; multi-objective scoring across path length, cost, and yield. *End-to-end search system, from data ingestion to route generation.*
 
**Brain Tumor Detection from MRI**
End-to-end deep-learning pipeline reaching ~88% accuracy via transfer learning and a custom Nyström-based second-order optimizer. Cut training time 50–70% vs. SGD at comparable accuracy; robust cross-validation / ROC-AUC evaluation built for the data-scarce medical setting. *Directly relevant to clinical and healthcare-AI deployments.*
 
**MSBO — Multi-Stage Bayesian Optimization**
Image-augmented, multi-fidelity Bayesian optimization for autonomous experimentation in materials science — cost-aware experimental decisions for self-driving labs.
 
**Nys-Fed / NysReg-Gradient**
Communication- and memory-efficient Nyström-approximated curvature for federated learning and large-scale optimization. Two IEEE IJCNN 2026 papers.
 
**SVRG2BB — Scalable Stochastic Optimization**
Variance-reduced gradient with Barzilai–Borwein step sizes as second-order information; per-iteration cost reduced from O(nd²) to O(ndm); ~60% faster convergence on MNIST / IJCNN / Covtype / Gisette. Published in JIMO (2024).
 
**Toshiba Industrial Research Project** *(¥1M funded, 2019–2020)*
Scalable SVRG-RL-BFGS algorithm combining quasi-Newton and variance-reduction methods; reduced computational complexity by a factor of *d* while maintaining performance on high-dimensional data.
 
---

## Tech Stack

**Core:**
![Python](https://img.shields.io/badge/Python-Expert-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=google-cloud&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**ML & Optimization:**
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![BoTorch](https://img.shields.io/badge/BoTorch-Bayesian_Opt-8E44AD?style=flat)
![GPyTorch](https://img.shields.io/badge/GPyTorch-GP_Models-2ECC71?style=flat)
![Optuna](https://img.shields.io/badge/Optuna-Hyperparameter_Opt-00B4D8?style=flat)
![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?style=flat)

**AI for Science and Imaging:**
![RDKit](https://img.shields.io/badge/RDKit-Cheminformatics-blue?style=flat)
![MONAI](https://img.shields.io/badge/MONAI-Medical_Imaging-red?style=flat)
![NiBabel](https://img.shields.io/badge/NiBabel-neuroimaging-blue?style=for-the-badge&logo=python)

---

## Highlights

-  **4 peer-reviewed publications** — including 2 at IEEE IJCNN 2026
-  **¥1,000,000 research funding** secured from Toshiba Corporation (2019–2020)
-  **JICA PhD Scholarship** — full funding, Kyoto University (2017–2021)
- **Co-PI**, Federated Learning project, IIT Mandi (2025) — mentored M.Tech researchers; led to an IEEE IJCNN 2026 publication
- Presented at **ICIAM 2023** (Tokyo), **ICCOPT 2019** (Berlin), **OIST AI & Brain Science Symposium 2022** (Okinawa)
- 
---

## Selected Publications

| Year | Paper | Venue |
|------|-------|-------|
| 2026 | **NysReg-Gradient**: Regularized Nystrom-Gradient for Large-Scale Unconstrained Optimization | IEEE IJCNN (WCCI) |
| 2026 | **Nys-Fed**: Communication & Memory-Efficient Nystrom-Approximated Curvature for Federated Learning | IEEE IJCNN (WCCI) |
| 2024 | **SVRG-BB**: Stochastic Variance Reduced Gradient using Barzilai-Borwein Techniques | JIMO, 20(2): 525–547 |
| 2022 | **Regularized L-BFGS**: Limited-Memory BFGS for Large-Scale Unconstrained Optimization | Comp. Opt. & App., 82: 61–88 |

Preprint: *Regularized Nystrom Method for Large-Scale Non-Convex Optimization* (under review)

> Reviewer at: **ICML · IJCNN · ICASSP**

---

## Let's Connect

I'm open to **industry R&D and ML research engineer roles** — healthcare / medical AI, AI for Science, energy and optimization, LLM agents, and end-to-end ML systems.

[![Email](https://img.shields.io/badge/Email-hardiktankaria1406@gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:hardiktankaria1406@gmail.com)
[![Website](https://img.shields.io/badge/Website-hardy--opt.github.io-222222?style=flat&logo=github)](https://hardy-opt.github.io)
