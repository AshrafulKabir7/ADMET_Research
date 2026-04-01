# Multi-Task Graph Transformer for Joint ADMET Prediction with Uncertainty Quantification

This repository contains the codebase for predicting 23 distinct ADMET (Absorption, Distribution, Metabolism, Excretion, and Toxicity) properties simultaneously using a **Multi-Task Graph Transformer**.

The models incorporate a **Learnable Task Uncertainty Weighting** (Kendall et al., CVPR 2018) mechanism to systematically alleviate task imbalance during joint training, as well as **Monte Carlo Dropout** to measure predictive uncertainty for downstream trust and safety.

## 📌 Project Overview

Developing a versatile multi-task learning (MTL) system has the potential to streamline virtual drug screening by concurrently estimating a spectrum of physico-chemical and pharmacokinetic traits. However, optimizing tens of chemically dissimilar variables—ranging from heavily imbalanced classification tasks (e.g., ClinTox, AMES Toxicity) to highly variant regression tasks (e.g., Clearance, Half-Life)—often destabilizes the learning trajectory. 

**Key Highlights:**
- **23 ADMET properties**: Sourced directly from the Therapeutics Data Commons (TDC).
- **Graph Attention Backbone**: Leverages molecular graphs built via RDKit and structured as PyTorch Geometric (PyG) graphs, modeled with GATv2.
- **Learnable Loss Balancing**: Implements homoscedastic uncertainty parameterization to weigh respective task losses dynamically.
- **Robust Baselines**: Compares against classical ML (RF, XGBoost, SVM), single/multi-task MLPs, baseline GNNs, and specialized tools like ChemProp and ADMET_AI.

## 📁 Repository Structure

```text
ADMET_Research/
├── ablation/                  # Ablation study outputs
├── baselines/                 # Baseline model results (CSV formatting)
├── data/                      # Dataset metadata, task definitions, and documentation
├── figures/                   # Generated output visuals and reliability diagrams
├── models/                    # Serialized PyTorch models (ignored in git)
├── notebooks/                 # Core reproducible workflow
│   ├── 01_main_model.ipynb
│   ├── 02_classical_baselines.ipynb
│   ├── ...
│   └── 08_uncertainty_viz.ipynb
├── paper/                     # LaTeX drafts and paper figures
├── results/                   # Raw prediction metrics and training history
├── requirements.txt           # Dependency file for reproducible environments
└── .gitignore
```

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AshrafulKabir7/ADMET_Research.git
   cd ADMET_Research
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *Note: Depending on your hardware, you may need to install specific PyTorch and PyTorch Geometric binary wheels supporting your CUDA version.*

## 🧪 Quick Start & Reproducibility

The workflow is compartmentalized into Jupyter Notebooks. To reproduce the study:
1. **Core Model Training:** Start with `notebooks/01_main_model.ipynb` to process the SMILES strings into PyG object graphs and train the primary multi-task model.
2. **Baselines:** Execute `notebooks/02` to `notebooks/06` sequentially to construct classical ML, MLP, GNN, ChemProp, and ADMET_AI comparisons.
3. **Analysis:** Review `notebooks/07_ablation.ipynb` for single-vs-multi task trade-offs and `notebooks/08_uncertainty_viz.ipynb` to render the predictive uncertainty plots.

*Note: Heavy model checkpoint files (`.pt`) are omitted from version control to comply with size caps. Rerunning `01_main_model.ipynb` will recreate them.*

## 📊 Results Summary
Our uncertainty-aware graph transformer shows varying synergy across the 23 endpoints:
- **Strong Wins:** Excellent AUC enhancements in Bioavailability (~0.735) and low regression RMSE for Lipophilicity (0.607).
- **Complex Dynamics:** Tox properties like hERG and AMES show strong classical ML performance (Random Forest/XGBoost remain highly competitive on simple descriptors).
- **Uncertainty Calibration:** Robust alignment achieved between model confidence and errors, visible in the included reliability diagrams setup.

## 🤝 Contributing
Contributions and discussions are welcome. Please open an issue if you encounter bugs or want to propose an enhancement.

---
*Developed out of ongoing research combining molecular GNNs with structured uncertainty estimation domains.*
