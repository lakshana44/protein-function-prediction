# Protein Function Prediction Using Deep Learning

Comparative evaluation of sequence-only and multimodal deep learning approaches for protein function prediction using pretrained protein language model embeddings and Gene Ontology graph information.

## Objective

To investigate whether integrating Gene Ontology graph information with protein sequence embeddings improves predictive performance and biological consistency in multilabel protein function prediction.

## Dataset

| Parameter | Description |
|---|---|
| Data source | UniProtKB |
| Organism | Homo sapiens |
| Protein sequences | 14,104 |
| GO functional labels | 286 |
| GO category | Molecular Function |
| Protein language model | ESM-2 (650M parameters) |
| Embedding dimension | 1,280 |

## Computational Workflow

1. Protein sequence retrieval through UniProt REST API
2. Sequence filtering and GO annotation preprocessing
3. Sequence clustering using MMseqs2
4. Cluster-disjoint training, validation and test splitting
5. Protein embedding extraction using pretrained ESM-2
6. Sequence-only and multimodal model development
7. Model training and validation-based threshold selection
8. Predictive performance and GO hierarchy evaluation
9. Protein-level and cluster-level bootstrap analysis

## Model Architectures

### Sequence-Only Model

A multilayer perceptron (MLP) using pretrained ESM-2 protein sequence embeddings for multilabel functional classification.

### Multimodal Model

A deep learning approach integrating protein sequence embeddings with Gene Ontology graph information to incorporate functional relationships between GO terms.

## Key Results

| Evaluation Metric | Sequence-Only | Multimodal |
|---|---:|---:|
| Micro-F1 | 0.6600 | 0.6389 |
| Macro-F1 | 0.2792 | 0.1904 |
| GO hierarchy violations | 34 | 1 |

The sequence-only model achieved higher predictive F1 scores, while the multimodal model reduced GO hierarchy violations by approximately 97.1%.

These findings highlight the trade-off between predictive performance and biological consistency in protein function prediction.

## Results Visualization

### Predictive Performance Comparison

![Model Performance](results/final_predictive_performance_comparison.png)

### Validation Loss Comparison

![Validation Loss](results/validation_loss_comparison.png)

### GO Label Frequency and Predictive Performance

![GO Frequency](results/GO_frequency_vs_test_F1.png)

### Per-Label F1 Score Comparison

![Per-Label Performance](results/per_label_F1_model_comparison.png)

### Protein Sequence Length Distribution

![Sequence Length Distribution](results/protein_sequence_length_distribution.png)

## Statistical Evaluation

- Micro-F1 and Macro-F1 scores
- Per-label predictive performance
- Gene Ontology hierarchy consistency
- Paired bootstrap confidence intervals
- Cluster-level bootstrap confidence intervals

Detailed evaluation results:

- [Model performance comparison](results/final_test_model_comparison.csv)
- [GO hierarchy comparison](results/GO_hierarchy_comparison.csv)
- [Dataset quality summary](results/dataset_quality_summary.csv)
- [Model architecture summary](results/model_architecture_summary.csv)
- [Per-label performance](results/per_GO_label_test_performance.csv)
- [Paired bootstrap analysis](results/paired_test_micro_f1_bootstrap_CI.csv)
- [Cluster-level bootstrap analysis](results/cluster_level_bootstrap_micro_f1_CI.csv)

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- ESM-2 Protein Language Model
- MMseqs2
- Scikit-learn
- NumPy and Pandas
- SciPy
- Matplotlib and Seaborn
- UniProt REST API
- Google Colab

## Repository Structure

- `.ipynb` — Original computational workflow and model implementation
- `results/` — Model evaluation results, training histories, statistical analysis and visualizations
- `README.md` — Project documentation

## Running the Project

Open the Jupyter notebook in Google Colab and execute the workflow sequentially.

A GPU-enabled runtime is recommended for protein embedding extraction and model training. Dataset locations, dependencies and output paths may require configuration according to the execution environment.

## Limitations

- The analysis is restricted to human proteins and selected Molecular Function GO labels.
- Functional label imbalance may influence predictive performance.
- Improved ontology consistency does not necessarily translate into higher classification accuracy.
- Generalization to other organisms requires further evaluation.

## Author

Lakshana J V  
B.Tech Bioinformatics  
SASTRA Deemed to be University

Academic Project | November 2026
