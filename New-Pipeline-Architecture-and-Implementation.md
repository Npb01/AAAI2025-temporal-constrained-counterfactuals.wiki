# Pipeline Architecture and Implementation

This document provides an overview of the attempted new modular pipeline structure. The refactored architecture separates concerns into distinct pipeline components, enabling better maintainability, reusability, and clarity.

## Overview

The new pipeline structure decomposes the LTLf counterfactual generation workflow into five modular components:

1. **Configuration Management** (`config.py`) - Centralized experiment configuration
2. **Data Pipeline** (`data_pipeline.py`) - Data loading, encoding, and preprocessing
3. **Model Pipeline** (`model_pipeline.py`) - Predictive model training and evaluation
4. **LTL Pipeline** (`ltl_pipeline.py`) - LTL formula parsing and conformance checking
5. **Counterfactual Pipeline** (`cf_pipeline.py`) - Counterfactual generation and evaluation

These components are orchestrated by three main entry-point scripts:
- **`train_model.py`** - Train and save predictive models
- **`generate_counterfactuals.py`** - Generate counterfactuals using trained models
- **`run_full_pipeline.py`** - Run complete experiments end-to-end

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    run_full_pipeline.py                     │
│                 (Orchestrates full experiments)              │
└────────────────────┬────────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼                         ▼
┌───────────────┐         ┌──────────────────────┐
│ train_model.py│         │generate_counterfactuals.py│
└───────┬───────┘         └──────────┬───────────┘
        │                            │
        │  ┌─────────────────────────┤
        │  │                         │
        ▼  ▼                         ▼
    ┌────────────┐            ┌──────────────┐
    │config.py   │            │ltl_pipeline.py│
    │(Datasets & │            │(LTL parsing) │
    │ Settings)  │            └──────────────┘
    └─────┬──────┘                   │
          │                          │
          ▼                          ▼
    ┌──────────────┐          ┌─────────────┐
    │data_pipeline.py│         │cf_pipeline.py│
    │(Load/encode) │          │(CF generation)│
    └──────┬───────┘          └─────────────┘
           │
           ▼
    ┌──────────────┐
    │model_pipeline.py│
    │(Train/eval)  │
    └──────────────┘
```

## Core Components

### 1. Configuration Management (`src/pipeline/config.py`)

**Purpose**: Centralized configuration for datasets, experiments, and counterfactual methods.

**Key Elements**:
- **`DatasetDefinition`**: Defines dataset-specific parameters including name, prefix lengths, and LTL models for different complexity percentages (10%, 25%, 50%)
- **`ExperimentConfig`**: Complete experiment configuration including dataset settings, encoding strategies, model parameters, and hyperparameter optimization settings
- **`CFMethodConfig`**: Counterfactual generation method configuration specifying the method, heuristic, and optimization strategy
- **`DATASETS`**: Global dictionary containing all dataset definitions (synthetic_data, bpic2012, BPIC17, sampled_logs)

**Design Rationale**: Eliminates hardcoded configuration scattered across multiple files and provides a single source of truth for all experimental settings.

---

### 2. Data Pipeline (`src/pipeline/data_pipeline.py`)

**Purpose**: Handles all data loading, preprocessing, and encoding operations.

**Key Functionality**:
- **Loading**: Loads XES event logs and normalizes event names
- **Encoding**: Converts event logs to tabular format using prefix-based encoding
- **Splitting**: Performs temporal (sequential) split into train/validation/test sets (70%/10%/20% by default)
- **Event Log Creation**: Converts encoded dataframes back to event log format for conformance checking

**Design Note**: Sequential splitting preserves temporal ordering, which is critical for process mining data where traces have temporal dependencies.

---

### 3. Model Pipeline (`src/pipeline/model_pipeline.py`)

**Purpose**: Manages predictive model training, evaluation, and persistence.

**Key Functionality**:
- **Training**: Creates and trains predictive models (XGBoost, Random Forest, LSTM) with hyperparameter optimization
- **Evaluation**: Generates predictions and computes evaluation metrics (accuracy, AUC, precision, recall, F1)
- **Persistence**: Saves and loads trained models to/from disk for reuse across experiments

**Design Rationale**: Separates model training from counterfactual generation, enabling model reuse across multiple CF experiments without retraining.

---

### 4. LTL Pipeline (`src/pipeline/ltl_pipeline.py`)

**Purpose**: Handles Linear Temporal Logic (LTLf) model operations.

**Key Functionality**:
- **Parsing**: Parses LTL formula strings and converts them to Deterministic Finite Automaton (DFA) representations
- **Activity Extraction**: Extracts activity names from LTL formulas for feature filtering
- **Conformance Checking**: Runs conformance checking on event logs to determine which traces satisfy temporal constraints

**Design Note**: The DFA representation is crucial for efficient conformance checking during counterfactual generation and enables automaton state tracking.

---

### 5. Counterfactual Pipeline (`src/pipeline/cf_pipeline.py`)

**Purpose**: Orchestrates counterfactual generation and evaluation.

**Key Functionality**:
- **Query Instance Preparation**: Filters test set for valid query instances (correctly predicted negative cases)
- **CF Generation**: Generates counterfactuals using modified DiCE-LTLf genetic algorithm that incorporates LTL conformance
- **Multi-Configuration Evaluation**: Evaluates multiple CF method configurations with different heuristics
- **Result Storage**: Saves CF evaluation results to CSV files

**Design Rationale**: Enables experimentation with multiple CF methods without retraining models, providing a consistent evaluation framework.

---

## Entry-Point Scripts

### `train_model.py`

**Purpose**: Standalone script to train and save predictive models.

**Usage**:
```bash
python train_model.py --dataset synthetic_data --prefix 11 --seed 42
```

**Command-Line Arguments**:
- `--dataset`: Dataset name (synthetic_data, bpic2012_O_ACCEPTED-COMPLETE, BPIC17_O_ACCEPTED, sampled_logs)
- `--prefix`: Prefix length for encoding
- `--seed`: Random seed (default: 42)
- `--no-save`: Flag to skip saving model

**Workflow**: Loads data → Encodes → Splits → Trains with HPO → Evaluates → Saves model

---

### `generate_counterfactuals.py`

**Purpose**: Generate counterfactuals using a pre-trained model.

**Usage**:
```bash
python generate_counterfactuals.py --dataset synthetic_data --prefix 11 --ltl-percentage 50% --model-file models/synthetic_data_prefix11_model.pkl
```

**Command-Line Arguments**:
- `--dataset`: Dataset name
- `--prefix`: Prefix length
- `--ltl-percentage`: LTL model complexity (10%, 25%, 50%)
- `--model-file`: Path to pre-trained model (optional)
- `--seed`: Random seed (default: 42)

**Workflow**: Loads model → Parses LTL model → Prepares query instances → Generates CFs for all configurations → Saves results

---

### `run_full_pipeline.py`

**Purpose**: Run complete end-to-end experiments across datasets, prefix lengths, and LTL complexities.

**Usage**:
```bash
# Run all experiments
python run_full_pipeline.py

# Run specific configuration
python run_full_pipeline.py --datasets synthetic_data sampled_logs --ltl-percentages 50%
```

**Command-Line Arguments**:
- `--datasets`: List of datasets to run (default: all)
- `--ltl-percentages`: List of LTL percentages (default: 50%)
- `--seed`: Random seed (default: 42)

**Workflow**: For each dataset and prefix length, trains model once, then generates counterfactuals for each LTL percentage with all CF configurations.

---

## Key Design Decisions

### Separation of Training and CF Generation

Training is computationally expensive and performed once per prefix length. CF generation can then be repeated with different LTL complexities, methods, and hyperparameters without retraining.

### Temporal Data Splitting

Process mining data has temporal dependencies. Sequential splitting (rather than random) preserves temporal order and prevents data leakage, ensuring realistic performance estimates.

### Configuration Centralization

All configuration is centralized in `config.py`, providing type-safe dataclasses, documented options, and easy extension with new datasets or methods.

### Pipeline State Management

Each pipeline component maintains its own state (encoder, trained model, parsed LTL, etc.), enabling checkpointing, debugging, and incremental processing.

---

## File Dependencies

### Dependency Graph

```
config.py (no dependencies)
    ↓
data_pipeline.py (depends on config)
    ↓
model_pipeline.py (depends on config, data_pipeline output)
    ↓
ltl_pipeline.py (independent, depends on config)
    ↓
cf_pipeline.py (depends on all above)
    ↓
train_model.py, generate_counterfactuals.py, run_full_pipeline.py
```

### Import Structure

- **`train_model.py`** imports configuration, data pipeline, and model pipeline
- **`generate_counterfactuals.py`** imports all of the above plus LTL pipeline and CF pipeline
- **`run_full_pipeline.py`** imports configuration and orchestrates the train_model and generate_cfs functions

---

## Benefits of the New Architecture

1. **Modularity**: Clear separation of concerns enables independent testing and development of each component
2. **Reusability**: Trained models can be reused across experiments; pipeline components are standalone and reusable
3. **Maintainability**: Easier to locate bugs, add features, or modify individual components without affecting others
4. **Extensibility**: Adding new datasets, models, or CF methods requires minimal changes to the codebase
5. **Reproducibility**: Centralized configuration and seed management ensure reproducible experiments

---

## Conclusion

The new pipeline architecture represents a significant improvement in code organization and experimental workflow. By separating concerns into modular components and providing flexible entry points, the system supports both exploratory research and large-scale experimental campaigns while maintaining clarity, flexibility, and reproducibility.
