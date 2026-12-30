# Multi-Task-QSPR-Prediction-Platform
evelopment of a multi-task QSPR prediction platform integrating Machine Learning and Deep Learning approaches for molecular property prediction. This project focuses on predicting aqueous solubility (LogS), lipophilicity (LogD/LogP), and hydration free energy using RF, and PyTorch, with extensions toward  GNN and Transformer architectures.
# Multi-Task QSPR Prediction Platform

### Machine Learning and Deep Learning Approaches for Molecular Property Prediction

## 1. Project Overview

This project aims to develop a multi-task Quantitative Structure–Property Relationship (QSPR) prediction platform using Machine Learning and Deep Learning techniques.

The platform uses molecular structures and chemical descriptors to predict important physicochemical properties, including aqueous solubility, lipophilicity and hydration free energy.

The main objective is to develop a reproducible computational workflow for molecular property prediction and establish a foundation for future AI-driven drug discovery applications.

## 2. Project Objectives

- Collect and integrate molecular datasets from different sources.
- Perform molecular data cleaning and SMILES standardization.
- Generate molecular descriptors and Morgan fingerprints using RDKit.
- Develop and compare Machine Learning and Deep Learning models.
- Perform hyperparameter optimization.
- Evaluate model performance using statistical metrics.
- Develop a multi-task learning framework for simultaneous molecular property prediction.
- Explore GNN and Transformer-based molecular representations.
- Establish a foundation for future ADMET prediction and molecular optimization.

## 3. Predicted Molecular Properties

| Property | Description |
|---|---|
| LogS | Aqueous solubility |
| LogD | Lipophilicity |
| Hydration Free Energy | Molecular hydration energetics |

Note: LogP and LogD are distinct physicochemical endpoints and should not be treated as interchangeable.

## 4. Datasets

The project uses publicly available molecular benchmark datasets:

- ESOL (Delaney) – Aqueous solubility.
- FreeSolv – Hydration free energy.
- Lipophilicity (MoleculeNet) – Experimental lipophilicity.
- AqSolDB – Optional additional aqueous solubility dataset.

Dataset sources and original publications should be acknowledged.

## 5. Computational Tools and Technologies

- Python
- Google Colab / Jupyter Notebook
- RDKit
- DeepChem
- NumPy
- Pandas
- Scikit-learn
- PyTorch
- Matplotlib
- Seaborn

## 6. Machine Learning and Deep Learning Models

The platform includes the following modelling approaches:

**Machine Learning**
- Random Forest
- Additional baseline models as implemented in the notebook.

**Deep Learning**
- Multi-Task Neural Network (MLP)
- Graph Convolutional Network (GCN)
- Transformer-based molecular representation model.

The models are designed to learn relationships between molecular structures and physicochemical properties.

## 7. Project Workflow

1. Dataset collection and integration.
2. Molecular preprocessing and SMILES validation.
3. Canonical SMILES generation.
4. Duplicate identification and endpoint auditing.
5. Molecular descriptor calculation.
6. Morgan fingerprint generation.
7. Multi-task dataset preparation.
8. Model training and hyperparameter optimization.
9. Model evaluation and comparison.
10. Molecular property prediction.
11. Result visualization and export.

## 8. Model Evaluation

Model performance is assessed using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

These metrics are used to compare model performance across different molecular properties.

## 9. Repository Structure

```text
Multi-Task-QSPR-Prediction-Platform/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── Multi_Task_QSPR_Prediction.ipynb
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│
├── results/
│   ├── model_metrics/
│   ├── predictions/
│   └── figures/
│
└── docs/
    └── workflow.png
```

## 10. Future Development

- Implementation of advanced Graph Neural Networks.
- Integration of pretrained molecular Transformer models.
- Scaffold-based validation and applicability domain analysis.
- Uncertainty estimation.
- Expansion towards multi-task ADMET prediction.
- Integration with molecular generation and de novo drug design.
- Molecular optimization using AI-driven approaches.

## 11. Applications

This platform can support:

- Computational drug discovery.
- Molecular property prediction.
- Cheminformatics research.
- Early-stage compound screening.
- AI-driven molecular optimization.
- Future ADMET modelling.

## 12. Disclaimer

This repository is intended for academic and computational research. Model predictions are computational estimates and require appropriate experimental validation before practical pharmaceutical applications.

## 13. Author

Developed as a computational cheminformatics and AI/ML-based molecular property prediction research project.

## 14. License

This project is distributed under the MIT License.
