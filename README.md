# Physics-Informed Reliability Assessment of AI-Predicted Protein–Ligand Structures

UC Berkeley Data Science Honors Thesis (2026–2027)

## Project Overview

This research investigates whether incorporating physics-informed molecular interaction features alongside AI-reported confidence scores and geometric features improves the detection of incorrect AI-predicted protein–ligand structures.

The project focuses on identifying confident-but-incorrect predictions, evaluating generalization to unfamiliar proteins and ligands, and understanding which molecular interactions are most informative for structural error detection.

## Research Team

- Student Researcher: Viraj Gupta
- Faculty Advisor: Professor Teresa Head-Gordon
- Graduate Student Mentor: Justin Clement Purnomo
- Institution: University of California, Berkeley
- Program: Data Science Honors Program
- Domain Emphasis: Computational Methods in Molecular and Genomic Biology

## Research Question

Can physics-informed features improve detection of incorrect AI-predicted drug–protein structures?

## Research Hypotheses

- H1: Combining confidence, geometry, and physics-informed features improves structural error detection.
- H2: Physics-informed features provide greater improvement for confident-but-incorrect predictions and unfamiliar proteins.
- H3 (Exploratory): Electrostatic interactions, salt bridges, and hydrogen bonds may be particularly informative for detecting incorrect predictions.

## Datasets

### Runs N' Poses

A benchmark of approximately 2,600 protein–ligand systems used to evaluate AI-based structural predictions against experimentally determined reference structures.

- Repository: https://github.com/plinder-org/runs-n-poses
- Publication: https://doi.org/10.1101/2025.02.03.636309

### BioEdaDatabase

A dataset containing quantum-mechanical interaction energy decomposition data for 14,905 protein–ligand fragment dimers.

- Repository: https://github.com/THGLab/BioEdaDatabase
- Publication: https://doi.org/10.1021/acs.jcim.6c01291

## Proposed Methodology

Three feature sets will be compared:

| Model | Features |
|-------|----------|
| Model A | AI-reported confidence scores |
| Model B | Confidence scores and geometric features |
| Model C | Confidence, geometry, and physics-informed interaction features |

The proposed classifiers include logistic regression, random forest, and gradient boosting.

Model performance will be evaluated using AUROC, average precision, precision–recall analysis, calibration, and protein- and ligand-aware data splitting.

## Repository Structure

- `data/`: Data sources, raw data, and processed data.
- `docs/`: Data dictionary, research timeline, and research documentation.
- `notebooks/`: Exploratory data analysis and computational experiments.
- `src/`: Data preprocessing, feature extraction, model training, and evaluation code.
- `results/`: Evaluation metrics, figures, and research outputs.
- `thesis/`: Thesis manuscript and related materials.

## Reproducibility

The research workflow will be documented through version-controlled code, dataset documentation, software dependencies, data splitting procedures, and recorded experimental configurations.

Large datasets will be stored separately from the GitHub repository, with their sources and retrieval procedures documented.

## Project Status

Fall 2026: Research proposal development, literature review, dataset identification, methodology development, and repository setup.

Spring 2027: Data preparation, feature engineering, model development, evaluation, interpretation, and thesis writing.

The primary research implementation is planned for Spring 2027.
