# Data Documentation

## Data Sources

### 1. Runs N' Poses

- Source: https://github.com/plinder-org/runs-n-poses
- Publication: https://doi.org/10.1101/2025.02.03.636309
- Published dataset size: Approximately 2,600 protein–ligand systems
- Data type: Experimental protein–ligand structures, AI-predicted structures, confidence scores, and structural accuracy measurements
- Purpose: Development and evaluation of structural error detection models
- Dataset version: To be recorded upon download
- Download date: To be recorded upon download

### 2. BioEdaDatabase

- Source: https://github.com/THGLab/BioEdaDatabase
- Publication: https://doi.org/10.1021/acs.jcim.6c01291
- Published dataset size: 14,905 protein–ligand fragment dimers
- Data type: Molecular interactions, fragment geometries, and quantum-mechanical interaction energy components
- Purpose: Development of physics-informed molecular interaction features
- Dataset version: To be recorded upon download
- Download date: To be recorded upon download

## Data Organization

- `raw/`: Original datasets, maintained without modification.
- `processed/`: Cleaned datasets, extracted features, outcome labels, and analysis-ready data.

## Data Processing

The proposed data processing workflow includes:

1. Download and inspect the original datasets.
2. Match predicted structures with experimental references.
3. Establish structural correctness labels.
4. Extract confidence, geometric, and molecular interaction features.
5. Identify missing values, duplicate entries, and inconsistent records.
6. Establish protein- and ligand-aware data splits.
7. Generate documented analysis-ready datasets.

## Data Management

Original datasets will not be modified directly. Processed datasets will be generated through documented scripts or notebooks.

Large molecular structure files will be stored separately rather than committed directly to GitHub.

Dataset versions, download dates, preprocessing decisions, exclusions, and variable definitions will be documented throughout the research process.

The preliminary data dictionary is available in `docs/data_dictionary.csv`.

