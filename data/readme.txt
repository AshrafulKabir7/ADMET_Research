MyDrive/
└── ADMET_Research/
    │
    ├── 📁 notebooks/
    │   ├── 01_main_model.ipynb
    │   ├── 02_classical_baselines.ipynb
    │   ├── 03_mlp_baselines.ipynb
    │   ├── 04_gnn_baselines.ipynb
    │   ├── 05_chemprop.ipynb
    │   ├── 06_admet_ai.ipynb
    │   ├── 07_ablation.ipynb
    │   └── 08_uncertainty_viz.ipynb
    │
    ├── 📁 models/
    │   ├── best_model_v1.pt
    │   ├── best_model_v2_final.pt
    │   ├── full_checkpoint_v1.pt
    │   └── full_checkpoint_v2.pt
    │
    ├── 📁 baselines/
    │   ├── rf_results.csv
    │   ├── xgb_results.csv
    │   ├── svm_results.csv
    │   ├── mlp_results.csv
    │   ├── chemprop_results.csv
    │   ├── admet_ai_results.csv
    │   └── classical_comparison.csv
    │
    ├── 📁 ablation/
    │   ├── ablation_singletask_gcn.pt
    │   ├── ablation_multitask_gcn.pt
    │   ├── ablation_no_uncertainty.pt
    │   ├── ablation_no_classweight.pt
    │   └── ablation_results.csv
    │
    ├── 📁 results/
    │   ├── test_results_v1.csv
    │   ├── test_results_v2.csv
    │   ├── v1_vs_v2_comparison.csv
    │   ├── master_comparison.csv
    │   ├── regression_detailed.csv
    │   └── training_history.json
    │
    ├── 📁 figures/
    │   ├── training_curves.png
    │   ├── per_task_auc.png
    │   ├── classical_comparison.png
    │   ├── ablation_comparison.png
    │   ├── uncertainty_calibration.png
    │   ├── tsne_embeddings.png
    │   ├── attention_visualization.png
    │   └── model_architecture.png
    │
    ├── 📁 data/
    │   └── label_stats.json
    │
    └── 📁 paper/
        ├── draft_v1.tex
        ├── draft_v2.tex
        ├── references.bib
        └── figures/
            ├── fig1_architecture.png
            ├── fig2_per_task_auc.png
            ├── fig3_ablation.png
            ├── fig4_calibration.png
            └── fig5_tsne.png