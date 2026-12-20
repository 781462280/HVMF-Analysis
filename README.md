# HVMF-Analysis
HVMF Analysis
# Hyperbolic Space Modeling for Battery Consistency Evaluation

Official implementation of the paper:

> **Hyperbolic Space Modeling: A Novel Framework for Battery Consistency Evaluation in Energy Storage Systems**
> Tianhong Pan, Hu Yang, Jiaqiang Tian*, Mince Li
> School of Electrical Engineering and Automation, Anhui University
> *Corresponding author: 23706@ahu.edu.cn

---

## Overview

Battery inconsistency compromises the safety, efficiency, and service life of large-scale battery energy storage systems (BESS). This repository provides a **hyperbolic-space framework** for battery consistency evaluation that:

1. Extracts features from **incremental capacity (IC) curves** rather than raw voltage curves, strengthening correlation with internal electrochemical states.
2. Uses **stepwise regression** to retain a non-redundant feature subset.
3. Projects features into the **Poincaré ball** and models their distribution with a **Hyperbolic von Mises-Fisher (HvMF)** distribution.
4. Transforms the HvMF **concentration parameter κ** into a quantitative **consistency index (CI)**.

The exponential volume growth of hyperbolic space amplifies subtle cell-to-cell differences while suppressing noise among normal cells near the origin, overcoming the limited sensitivity of Euclidean- and spherical-based (vMF) benchmarks.

---

## Pipeline
Raw BMS data (voltage, current, temperature)
│
▼
IC curve construction (IC ≈ ΔQ / ΔV, ΔV = 0.01 V, constant-current charging only)
│
▼
Feature extraction per cell: X_i = [V_A, V_B, IC_A, IC_B, S_A, S_B]ᵀ (m = 6)
│
▼
Stepwise regression vs. DCIR response (enter p < 0.05, remove p > 0.10)
│
▼
Poincaré ball projection via exponential map at origin (c = -1)
│
▼
HvMF distribution fitting (μ, κ) → consistency index
│
▼
Consistency trend analysis + hyperbolic-distance-based abnormal cell detection
---

## Repository Structure
├── data/ 
├── src/
│ ├── ic_features.py # IC curve construction & 6-feature extraction
│ ├── feature_selection.py# Stepwise regression (p<0.05 in, p>0.10 out)
│ ├── poincare.py # Exponential/log maps on the Poincaré ball
│ ├── hvmf.py # HvMF density, distance, parameter estimation
│ └── consistency.py # Consistency index & abnormal cell detection
├── notebooks/ 
├── results/
├── requirements.txt
└── README.md
