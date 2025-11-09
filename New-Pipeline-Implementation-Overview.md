# Pipeline Architecture and Implementation

This page provides a detailed overview of the new modular pipeline structure implemented in the `improve-prediction-model` branch. The refactored architecture separates concerns into distinct pipeline components, enabling better maintainability, reusability, and clarity.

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

---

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

---

## Core Components

### 1. Configuration Management (`src/pipeline/config.py`)

**Purpose**: Centralized configuration for datasets, experiments, and counterfactual methods.

**Key Classes**:
- **`DatasetDefinition`**: Defines dataset-specific parameters
  - `name`: Dataset identifier
  - `prefix_lengths`: List of prefix lengths to experiment with
  - `ltl_models`: Dictionary mapping complexity percentages (10%, 25%, 50%) to LTL formulas

- **`ExperimentConfig`**: Complete experiment configuration
  - Dataset and model settings
  - Encoding strategies (padding, feature selection, time encoding)
  - Hyperparameter optimization parameters
  - Train/val/test split ratios
  - Random seed for reproducibility

- **`CFMethodConfig`**: Counterfactual generation method configuration
  - `method`: Generation method (e.g., 'genetic_ltlf')
  - `heuristic`: Search heuristic ('heuristic_1', 'heuristic_2', 'mar')
  - `adapted`: Whether to use adapted genetic operators

**Key Functions**:
- `get_cf_configurations()`: Returns all CF method variants to evaluate
- `DATASETS`: Global dictionary containing all dataset definitions

**Design Rationale**: 
- Eliminates hardcoded configuration scattered across multiple files
- Provides type-safe configuration with dataclasses
- Ensures experiment reproducibility through centralized settings
- Simplifies adding new datasets or methods

---

### 2. Data Pipeline (`src/pipeline/data_pipeline.py`)

**Purpose**: Handles all data loading, preprocessing, and encoding operations.

**Class**: `DataPipeline`

**Key Methods**:
- **`load_and_encode()`**: 
  - Loads XES event logs
  - Normalizes event names (removes special characters, converts to lowercase)
  - Encodes traces to tabular format using prefix-based encoding
  - Returns encoder object and encoded dataframe

- **`split_data()`**:
  - Performs temporal split (sequential, not random) into train/val/test
  - Respects temporal ordering critical for process mining
  - Default split: 70% train, 10% validation, 20% test

- **`create_event_log()`**:
  - Converts encoded dataframe back to D4Py event log format
  - Required for conformance checking with LTL models
  - Handles decoding and timestamp generation

**Dependencies**:
- `src.encoding.common.get_encoded_df`: Core encoding logic
- `src.log.common.get_log`: XES file loading
- `Declare4Py.D4PyEventLog`: Event log representation
- `pm4py`: Process mining library

**Design Notes**:
- Maintains encoder state for consistent encoding/decoding
- Handles dataset-specific normalization (e.g., BPIC2012, synthetic data)
- Sequential splitting preserves temporal dependencies in process data

---

### 3. Model Pipeline (`src/pipeline/model_pipeline.py`)

**Purpose**: Manages predictive model training, evaluation, and persistence.

**Class**: `ModelPipeline`

**Key Methods**:
- **`train(train_df, val_df)`**:
  - Creates `PredictiveModel` object
  - Performs hyperparameter optimization using Hyperopt
  - Supports XGBoost, Random Forest, LSTM models
  - Uses validation set for early stopping and model selection

- **`evaluate(test_df)`**:
  - Generates predictions and prediction scores
  - Computes accuracy, AUC, precision, recall, F1
  - Returns predictions, scores, and metrics dictionary

- **`save(output_dir)`**:
  - Serializes trained model to pickle file
  - Saves model, config, metrics, and experiment ID
  - Default location: `models/{dataset}_prefix{length}_model.pkl`

- **`load(model_file)`**:
  - Loads pre-trained model from disk
  - Reconstructs `PredictiveModel` object with saved state

**Dependencies**:
- `src.predictive_model.predictive_model.PredictiveModel`: Model wrapper
- `src.hyperparameter_optimisation.common.retrieve_best_model`: HPO logic
- `src.evaluation.common.evaluate_classifier`: Metrics computation

**Design Rationale**:
- Separates model training from CF generation (modularity)
- Enables model reuse across multiple CF experiments
- Provides consistent model serialization/deserialization
- Encapsulates hyperparameter optimization complexity

---

### 4. LTL Pipeline (`src/pipeline/ltl_pipeline.py`)

**Purpose**: Handles Linear Temporal Logic (LTLf) model operations.

**Class**: `LTLPipeline`

**Key Methods**:
- **`parse_model(model_string)`**:
  - Parses LTL formula string into AST
  - Converts formula to Deterministic Finite Automaton (DFA)
  - Extracts activity names from formula using regex
  - Uses `ltlf2dfa` backend for automaton construction

- **`check_conformance(event_log, jobs=12)`**:
  - Runs conformance checking on event log against LTL model
  - Checks which traces satisfy/violate the temporal constraints
  - Returns dataframe with conformance results per trace
  - Supports parallel execution with multiple jobs

- **`_extract_activity_names(formula)`**:
  - Static method to extract activity names from normalized formula
  - Removes temporal operators (F, G, U) and logical operators

**Dependencies**:
- `Declare4Py.ProcessModels.LTLModel`: LTL parsing
- `Declare4Py.ProcessMiningTasks.ConformanceChecking.LTLAnalyzer`: Conformance checking
- `logaut.ltl2dfa`: DFA construction from LTL

**Design Notes**:
- DFA representation is crucial for efficient conformance checking during CF generation
- Automaton state tracking enables heuristic guidance in genetic algorithm
- Activity extraction supports filtering of relevant features

---

### 5. Counterfactual Pipeline (`src/pipeline/cf_pipeline.py`)

**Purpose**: Orchestrates counterfactual generation and evaluation.

**Class**: `CFPipeline`

**Key Methods**:
- **`prepare_query_instances(test_df, actual, predicted)`**:
  - Filters test set for valid query instances
  - Selects correctly predicted **negative** cases (label=0)
  - These are traces predicted to violate the desired outcome
  - Goal: Find minimal changes to flip prediction to positive

- **`generate_counterfactuals(...)`**:
  - Generates CFs for given method configuration
  - Calls modified DiCE-LTLf genetic algorithm
  - Incorporates LTL conformance into fitness function
  - Evaluates multiple CF configurations (different heuristics)
  - Saves results to CSV files in `results/` directory

**Dependencies**:
- `src.explanation.common.explain`: CF generation dispatcher
- `local_packages.DiCE.dice_ml.explainer_interfaces.dice_ltlf_genetic`: Custom genetic algorithm
- Requires: predictive model, encoder, LTL model, DFA

**Design Rationale**:
- Separates CF generation from model training workflow
- Enables experimentation with multiple CF methods without retraining
- Encapsulates complex CF generation parameters
- Provides consistent evaluation framework

---

## Entry-Point Scripts

### `train_model.py`

**Purpose**: Standalone script to train and save predictive models.

**Usage**:
```bash
python train_model.py --dataset synthetic_data --prefix 11 --seed 42
```

**Command-Line Arguments**:
- `--dataset`: Dataset name (choices: synthetic_data, bpic2012_O_ACCEPTED-COMPLETE, BPIC17_O_ACCEPTED, sampled_logs)
- `--prefix`: Prefix length for encoding
- `--seed`: Random seed (default: 42)
- `--no-save`: Flag to skip saving model to disk

**Workflow**:
1. Load configuration from `DATASETS`
2. Initialize `DataPipeline` and load/encode data
3. Split into train/val/test sets
4. Initialize `ModelPipeline` and train with HPO
5. Evaluate on test set and print metrics
6. Save model to `models/` directory

**Output**:
- Trained model file: `models/{dataset}_prefix{length}_model.pkl`
- Console output with accuracy and evaluation metrics

---

### `generate_counterfactuals.py`

**Purpose**: Generate counterfactuals using a pre-trained model or train new model if needed.

**Usage**:
```bash
python generate_counterfactuals.py --dataset synthetic_data --prefix 11 --ltl-percentage 50% --model-file models/synthetic_data_prefix11_model.pkl
```

**Command-Line Arguments**:
- `--dataset`: Dataset name
- `--prefix`: Prefix length
- `--ltl-percentage`: LTL model complexity (choices: 10%, 25%, 50%)
- `--model-file`: Path to pre-trained model (optional, defaults to expected location)
- `--seed`: Random seed (default: 42)

**Workflow**:
1. Load or train predictive model
2. Parse LTL model for specified complexity percentage
3. Optionally run conformance checking on event log
4. Prepare query instances (correctly predicted negatives)
5. Generate CFs for all method configurations (baseline + adapted heuristics)
6. Save results to `results/{dataset}/{ltl_percentage}/`

**Output**:
- CF evaluation CSV files per method/heuristic combination
- Detailed logs of CF generation process

---

### `run_full_pipeline.py`

**Purpose**: Run complete end-to-end experiments across datasets, prefix lengths, and LTL complexities.

**Usage**:
```bash
# Run all experiments
python run_full_pipeline.py

# Run specific dataset with specific LTL percentages
python run_full_pipeline.py --datasets synthetic_data sampled_logs --ltl-percentages 50%

# Run with custom seed
python run_full_pipeline.py --seed 123
```

**Command-Line Arguments**:
- `--datasets`: List of datasets to run (default: all)
- `--ltl-percentages`: List of LTL percentages (default: 50%)
- `--seed`: Random seed (default: 42)

**Workflow**:
1. Iterate over specified datasets
2. For each prefix length in dataset definition:
   - Train predictive model once
   - Evaluate model on test set
   - For each LTL percentage:
     - Generate counterfactuals using all CF configurations
3. Log all results and handle errors gracefully
4. Continue with remaining experiments if one fails

**Output**:
- Trained models in `models/`
- CF results in `results/{dataset}/{ltl_percentage}/`
- Comprehensive log file: `pipeline.log`

**Design Rationale**:
- Enables running large experimental campaigns with single command
- Reuses trained models across LTL percentages (efficiency)
- Provides fault tolerance for long-running experiments
- Centralizes logging for debugging and monitoring

---

## Key Design Decisions

### 1. **Separation of Training and CF Generation**

**Rationale**: Training is computationally expensive and should be done once per prefix length. CF generation can then be repeated with different:
- LTL model complexities
- CF methods and heuristics
- CF generation hyperparameters

**Benefit**: Enables rapid iteration on CF methods without retraining models.

---

### 2. **Temporal Data Splitting**

**Why Sequential Split?**: Process mining data has temporal dependencies. Random splitting would:
- Leak future information into training set
- Violate temporal ordering assumptions
- Produce overly optimistic performance estimates

**Implementation**: `np.split()` with fixed indices preserves temporal order.

---

### 3. **Configuration Centralization**

**Problem**: Original implementation scattered configuration across:
- Command-line arguments
- Dictionary literals in code
- Hardcoded strings
- Config files

**Solution**: `config.py` provides single source of truth:
- Type-safe dataclasses
- Documented configuration options
- Easy to extend with new datasets
- Supports both programmatic and CLI usage

---

### 4. **Pipeline State Management**

Each pipeline component maintains its state:
- `DataPipeline`: encoder, full_df
- `ModelPipeline`: trained model, metrics
- `LTLPipeline`: parsed model, DFA, activity names
- `CFPipeline`: query instances, CF results

**Benefit**: Enables checkpointing, debugging, and incremental processing.

---

## Heuristic Methods

The CF generation uses modified genetic algorithm with LTL-aware heuristics:

### **Baseline (Heuristic 0 - Non-Adapted)**
- Standard genetic crossover and mutation
- No LTL guidance during generation
- Conformance evaluated post-hoc in fitness function

### **Heuristic 1 (Activity-Based)**
- Prioritizes mutating activities mentioned in LTL formula
- Extracts activities from formula and focuses changes on those events
- Maintains diversity while respecting temporal constraints

### **Heuristic 2 (DFA State-Based)**
- Uses DFA singleton representation during mutation
- Checks automaton state after each mutation
- Guides evolution toward accepting states
- More computationally expensive but higher conformance rates

### **MAR (Mutate and Retry)**
- Performs mutation and checks DFA state
- If non-accepting state reached, retries mutation on same position
- Continues until reaching accepting state or max retries
- Highest conformance but slowest convergence

**Configuration**: `get_cf_configurations()` in `config.py` defines which heuristics to evaluate.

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

- **`train_model.py`** imports:
  - `ExperimentConfig`, `DATASETS` from `config.py`
  - `DataPipeline` from `data_pipeline.py`
  - `ModelPipeline` from `model_pipeline.py`

- **`generate_counterfactuals.py`** imports:
  - All of above plus:
  - `LTLPipeline` from `ltl_pipeline.py`
  - `CFPipeline` from `cf_pipeline.py`
  - `get_cf_configurations()` from `config.py`

- **`run_full_pipeline.py`** imports:
  - `DATASETS` from `config.py`
  - `train_model` function from `train_model.py`
  - `generate_cfs` function from `generate_counterfactuals.py`

---

## Critical Evaluation

### Strengths

1. **Modularity**: Clear separation of concerns enables independent testing and development
2. **Reusability**: Trained models can be reused, pipeline components are standalone
3. **Maintainability**: Easier to locate bugs, add features, or modify components
4. **Extensibility**: Adding new datasets, models, or CF methods requires minimal changes
5. **Reproducibility**: Centralized configuration and seed management

### Areas for Improvement

1. **Error Handling**: 
   - Limited validation of configuration parameters
   - No rollback mechanism for failed experiments
   - **Recommendation**: Add config validation and checkpointing

2. **Logging**:
   - Inconsistent logging levels across components
   - Single log file for all experiments
   - **Recommendation**: Per-experiment log files, structured logging (JSON)

3. **Memory Management**:
   - Full dataframe held in memory throughout pipeline
   - Could be problematic for very large datasets
   - **Recommendation**: Implement data generators or chunked processing

4. **Testing**:
   - No unit tests visible in current structure
   - **Recommendation**: Add pytest suite covering each pipeline component

5. **Documentation**:
   - Limited inline documentation in some methods
   - No API documentation generation
   - **Recommendation**: Add Sphinx documentation with examples

6. **Performance**:
   - Sequential processing of experiments (no parallelization)
   - **Recommendation**: Add multiprocessing for independent experiments

7. **Result Management**:
   - Results scattered in filesystem
   - No database or structured storage
   - **Recommendation**: Consider DVC, MLflow, or database backend

---

## Future Development Directions

### Short-Term (Immediate Improvements)

1. **Add comprehensive logging**:
   - Per-experiment log files
   - Progress tracking with `tqdm`
   - Structured logging for analysis

2. **Implement checkpointing**:
   - Save intermediate results
   - Resume interrupted experiments
   - Skip already-completed configurations

3. **Add configuration validation**:
   - Pydantic models for type checking
   - Validate file paths exist
   - Check parameter ranges

### Medium-Term (Research Extensions)

1. **Support additional CF methods**:
   - Add CRUD, DiCE-GDR, or other baselines
   - Implement ensemble CF generation
   - Multi-objective optimization

2. **Enhanced evaluation**:
   - Automated statistical testing (already partially implemented)
   - Visualization generation in pipeline
   - A/B testing framework for methods

3. **Distributed execution**:
   - Support for cluster computing
   - Ray or Dask integration
   - Experiment queue management

### Long-Term (Infrastructure)

1. **MLOps Integration**:
   - Weights & Biases or MLflow tracking
   - Model versioning and registry
   - Automated hyperparameter tuning

2. **Web Interface**:
   - Interactive experiment configuration
   - Real-time monitoring dashboard
   - Result exploration and comparison

3. **Production Deployment**:
   - REST API for CF generation
   - Streaming data support
   - Online learning capabilities

---

## Conclusion

The new pipeline architecture represents a significant improvement in code organization and experimental workflow. By separating concerns into modular components and providing flexible entry points, the system supports both exploratory research and large-scale experimental campaigns.

The design prioritizes:
- **Clarity**: Each component has a single, well-defined responsibility
- **Flexibility**: Components can be used independently or orchestrated together
- **Reproducibility**: Centralized configuration and deterministic splitting
- **Extensibility**: New methods, datasets, or models integrate cleanly

While there are areas for improvement (particularly in error handling, logging, and testing), the current architecture provides a solid foundation for ongoing research and development.

---

## Additional Resources

- **Original Paper**: [Link to AAAI 2025 paper when published]
- **DiCE Framework**: https://github.com/interpretml/DiCE
- **Declare4Py**: https://github.com/Josefineschoening/Declare4Py
- **PM4Py Process Mining**: https://pm4py.fit.fraunhofer.de/

For detailed implementation notes on specific heuristics, conformance checking, and genetic algorithm modifications, see the extended documentation in the codebase comments.
