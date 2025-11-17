# Interpretable Machine Learning for Quantifying Environmental and Operational Impacts on Long-Span Bridge Responses

**Repository for the paper:**
 **Interpretable machine learning for quantifying environmental and operational impacts on structural responses in long-span bridges**
 DOI: *10.1177/14759217251396087*

This repository provides code examples, data-processing scripts, and model interpretation tools used for building an interpretable machine learning framework that quantifies the effects of environmental and operational variations (EOVs) on long-span bridge responses.
 The framework combines multiple machine learning models with interpretability techniques to analyze the influence of temperature fields and vehicle loads on structural strains in cable-stayed bridges.

![Fig 1](figures\Fig 1.png)

------

## 🔍 Overview

The paper proposes a complete workflow for interpretable machine learning in structural health monitoring (SHM):

1. **On-site data acquisition**
    Continuous monitoring of structural responses, temperatures (42 channels), and vehicle loads over 21 months.
2. **Data preprocessing and dataset construction**
    Handling missing values, smoothing, filtering, and merging multi-source data into machine learning datasets.
3. **Machine learning model comparison**
    Six models (linear & nonlinear) with hyperparameter tuning and cross-validation:
   - Linear Regression
   - Ridge
   - Random Forest
   - Gradient Boosting
   - XGBoost
   - LightGBM
4. **Model interpretability**
    Three complementary interpretability tools:
   - Regression coefficients
   - Permutation feature importance
   - SHAP (SHapley Additive exPlanations)
5. **Sensor importance analysis**
    Identifying which temperature sensors and load-related variables most strongly influence top/bottom slab strains.

------

## 📁 Repository Structure

```
├── data/                 # Sample formatted datasets (anonymized)
├── preprocessing/        # Scripts for cleaning & constructing datasets
├── models/               # ML models, hyperparameter tuning, CV
├── interpretation/       # SHAP, PFI, regression coefficient analysis
├── figures/              # Example plots (feature importance, dependencies)
└── README.md             # Project description
```

------

## 🚀 Getting Started

Install the recommended environment:

```
pip install -r requirements.txt
```

Run a full workflow example:

```
python example_pipeline.py
```

This script performs:

- data preprocessing
- model training and evaluation
- SHAP and PFI feature importance visualization

------

## 🧠 Key Features

- End-to-end interpretable ML workflow for SHM
- Multi-model comparison with cross-validation
- Quantification of temperature & vehicle load impacts
- Sensor importance evaluation for maintenance decision-making
- Reusable and extensible codebase for other bridges or EOV settings

------

## 📘 Citation

If you use this repository, please cite the original publication:

```
[Provide citation once publisher releases final format]
```

------

## 📬 Contact

For academic inquiries:

**Author:**

Tugang Xiao

Department Road and Bridge Engineering, Guangdong Provincial Academy of Building Research Group Co., Ltd.

Email: xiaotg@my.swjtu.edu.cn