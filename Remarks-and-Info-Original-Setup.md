# Remarks on Original Setup and Code Navigation Guide

This document provides insights into the challenges encountered with the original codebase and guidance on locating key implementations within the project structure.

---

## Remarks on the Initial Setup

### Code Organization and Clarity

The original codebase presented significant challenges in terms of organization and readability:

- **Confusing Structure**: The code organization was not intuitive, with related functionality scattered across multiple files and directories
- **Lack of Documentation**: Minimal documentation was present throughout the codebase:
  - Very few docstrings explaining function purposes or parameters
  - Sparse inline comments clarifying complex logic
  - No high-level architectural overview or project structure guide
  - Missing explanation of the experimental pipeline workflow

### File Management Issues

Critical issues with result storage and file management were identified:

- **Result Overwriting**: Results were saved in a way that caused subsequent experiments to overwrite previous results
- **Inaccessible Files**: Certain files could not be accessed due to hardcoded paths or incorrect relative path references
- **No Versioning**: No systematic approach to version control for experimental results or model checkpoints

### Code Quality Concerns

Several code quality issues impacted maintainability:

- **Unused Code**: Many experimental avenues remain in the codebase but are no longer functional or used:
  - Old prediction model implementations (e.g., unused LSTM, MLP, SVM implementations)
  - Deprecated preprocessing methods and feature extraction approaches
  - Evaluation metrics that were computed but never analyzed
- **Inconsistent Naming**: Variable and function naming conventions were inconsistent across files
- **Dead Code Paths**: Multiple code branches that are unreachable or commented out

### Data Leakage Problem

A **critical methodological issue** was discovered in the data preprocessing pipeline:

- **Information Leakage**: The encoder was fitted on the **entire dataset** before splitting into train/validation/test sets
  - This means the test set's statistical properties (min/max values for normalization, category distributions for encoding) influenced the encoder
  - This form of data leakage leads to overly optimistic performance estimates


### Test Set Preprocessing Issue

Another significant problem affecting model evaluation:

- **Missing Test Preprocessing**: Training and validation sets received proper preprocessing, but the **test set was not preprocessed** in the same way
  - This inconsistency led to poor predictive performance on test data
  - XGBoost models, in particular for BPIC2017, showed surprisingly low accuracy due to categorical feature mismatches
  - The fix was implemented in `run_ltlf_cf_pipeline.py` by ensuring categorical columns in the test set matched the training set's category structure

---

## Where to Find Key Implementations

### Model Training

Model training implementation is centralized but has issues:

**Location**: `src/predictive_model/predictive_model.py`
- Class: `PredictiveModel`
- Key methods:
  - `__init__()`: Initializes model and preprocesses data
  - `train_and_evaluate_configuration()`: Trains model with specific hyperparameters
  - `_instantiate_model()`: Creates model instance based on configuration
  - `_fit_model()`: Fits model to training data

**Issues Identified**:
- Multiple unused model types remain in the code (Perceptron, SVM, KNeighbors, etc.)
- Some model-specific preprocessing is done during initialization, others during training (inconsistent)
- XGBoost categorical feature handling was missing for test set, causing prediction issues

**Test Set Fix Location**: `run_ltlf_cf_pipeline.py`
- Added explicit categorical conversion for test set prefix columns
- Ensures test set categories match training set categories
- Critical for XGBoost to function correctly

### Counterfactual Selection

**Location**: `src/explanation/wrappers/dice_ltlf.py`
- Function: `dice_ltlf_explain()`
- In run_ltlf_cf_pipeline.py filters query instances to correctly predicted negative cases
  ```python
  test_df_correct = test_df[(test_df['label'] == predicted) & (test_df['label'] == 0)]
  ```
- After this, always selects only the first 2 instances in `dice_ltlf_explain()`
```python
   query_instances_for_cf = query_instances.iloc[:2, :-1]
```

### Fitness Function

**Location**: `local_packages/DiCE/dice_ml/explainer_interfaces/dice_ltlf_genetic.py`
- Function: `compute_loss()`
  - **Components of fitness**:
  - **Proximity**: Distance from original instance (L1 or L2 norm)
  - **Sparsity**: Number of features changed
  - **Diversity**: Diversity among generated counterfactuals (DPP-style)
  - **Plausibility**: How realistic the counterfactual is based on training data distribution
  - **Conformance**: LTL model satisfaction (unique to this implementation)

- **Weights**: Currently hardcoded in the genetic algorithm implementation (not configurable)
- **Issue**: Fitness weights are not exposed through configuration system, requiring code modification to tune

### Crossover and Mutation Operations

**Location**: `local_packages/DiCE/dice_ml/explainer_interfaces/dice_ltlf_genetic.py`

**Crossover Functions**:
- `mate()`: Basic genetic crossover
- `mate_1()`: Heuristic 1 - Activity-based crossover (APRIORI strategy)
- `mate_2()`: Heuristic 2 - DFA state-based crossover (ONLINE strategy)
- `mate_mar()`: Mutate-and-retry crossover

**Implementation Issues**:
- **Differs from Paper**: The implementation has evolved from what was originally described in the referenced paper
- Mutation probability and crossover probability are hardcoded (not configurable)
- The crossover operation combines mutation and crossover directly instead of performing crossover and then mutation sequentially

---

## Finding Specific Implementations

### To Locate Preprocessing Steps:

1. Start at: `src/encoding/common.py` → `get_encoded_df()`
2. Follow to: `src/encoding/feature_encoder/simple_features.py` → `simple_features()`
3. Then: `src/encoding/time_encoding.py` → `time_encoding()`
4. Finally: `src/encoding/data_encoder.py` → `Encoder.encode()`

### To Locate Model Training:

1. Start at: `run_ltlf_cf_pipeline.py` or `train_model.py`
2. Follow to: `src/predictive_model/predictive_model.py` → `PredictiveModel`
3. Check: `src/hyperparameter_optimisation/common.py` → `retrieve_best_model()`
4. **Important**: Look for test set preprocessing in `run_ltlf_cf_pipeline.py`

### To Locate CF Generation:

1. Start at: `src/explanation/common.py` → `explain()` function
2. Follow to: `src/explanation/wrappers/dice_ltlf.py` → `dice_ltlf_explain()`
3. Then: `local_packages/DiCE/dice_ml/Dice.py` → `Dice` class
4. Finally: `local_packages/DiCE/dice_ml/explainer_interfaces/dice_ltlf_genetic.py`

### To Locate Genetic Algorithm Details:

1. Main file: `local_packages/DiCE/dice_ml/explainer_interfaces/dice_ltlf_genetic.py`
2. Key functions:
   - `find_counterfactuals()`: Main evolution loop
   - `compute_loss()`: Fitness evaluation
   - `mate()`, `mate_1()`, `mate_2()`, `mate_mar()`: Crossover variants
   - `compute_conformance_new()`: LTL conformance checking

---

## Conclusion

The original setup had significant organizational and methodological issues that impacted both usability and experimental validity. The most critical problems were:

1. **Data leakage** through encoding before splitting
2. **Missing test set preprocessing** causing poor model performance
3. **Lack of documentation** making the code difficult to navigate
4. **Hardcoded parameters** in genetic algorithm implementation
