# Limitations and Future Work

When starting this project we found many issues with the provided code and tried hard to fix it such that we could perform the same experiments proposed in the paper. For this we had to debug and improve many parts of the code and decided redesigning the pipeline would help achieve this more easily. However, when nearing the deadline and not having managed to get close to a working solution we decided to pivot and perform a very simple experiment instead. 

We did not want our efforts to completely go to waste, so we decided to include our previous efforts along with some better documentation.

Therefore, this document outlines the current limitations of the pipeline implementation and proposes directions for future development to improve usability, performance, and experimental management.

---

## Current Limitations

### 1. Logging Infrastructure

**Current State**: The logging setup is basic, with a single log file (`pipeline.log`) for all experiments and limited console output during execution. Logging was mainly used for debugging the old implementation, and was not set up in a future-proof fashion for the new implementation yet. 

**Limitations**:
- All experiments write to the same log file, making it difficult to trace issues in specific runs
- Console output is inconsistent across different pipeline components
- No structured logging format for automated analysis
- Limited visibility into experiment progress and intermediate results

---

### 2. Checkpointing Mechanism

**Current State**: The pipeline performs checkpointing between experiments (saving trained models), but not within individual experiments.

**Limitations**:
- Long-running CF generation experiments cannot be resumed if interrupted
- No intermediate result saving during CF generation iterations
- Failed experiments require full re-execution from the beginning
- Difficult to recover from system failures or timeouts during large experimental campaigns

---

### 3. Configuration Flexibility

**Current State**: Many algorithmic parameters are hardcoded within the genetic algorithm implementation and are not exposed through the configuration system.

**Limitations**:
- Fitness function coefficients (proximity, sparsity, diversity, plausibility, conformance weights) are not configurable
- Crossover and mutation probabilities are fixed in the code
- Number of generations and population size have limited configurability
- Population selection percentages are hardcoded
- Requires code modification to experiment with different algorithm parameters

---

### 4. Parallel Processing

**Current State**: All experiments run sequentially, processing one dataset, prefix length, and LTL percentage at a time.

**Limitations**:
- Long execution times for full experimental campaigns
- Inefficient resource utilization on multi-core systems
- Difficult to scale to larger datasets with many prefix lengths
- Sequential processing prevents running multiple independent experiments simultaneously

---

### 5. Model Management

**Current State**: Models are saved as pickle files with basic naming conventions (`{dataset}_prefix{length}_model.pkl`), with no version control or performance tracking.

**Limitations**:
- No systematic model versioning or tracking across experiments
- Difficult to compare model performance across different runs
- No automated detection of performance degradation
- Limited model metadata storage (training date, hyperparameters, dataset statistics)
- XGBoost model performance has been surprisingly low for some configurations, but debugging is challenging without proper tracking

---

## Future Work

### 1. Enhanced Logging System

**Proposed Implementation**:
- **Per-Experiment Log Files**: Create separate log files for each experiment (e.g., `logs/{dataset}_prefix{length}_{timestamp}.log`)
- **Structured Logging**: Implement JSON-formatted logs for easy parsing and analysis
- **Console Progress Bars**: Add `tqdm` progress bars for long-running operations (CF generation, HPO)
- **Log Levels**: Implement consistent logging levels (DEBUG, INFO, WARNING, ERROR) across all components
- **Real-Time Monitoring**: Add console output showing current experiment status, metrics, and estimated completion time

**Benefits**: 
- Easier debugging of specific experiments
- Automated log analysis and visualization
- Better user experience with visible progress
- Simplified troubleshooting

---

### 2. Comprehensive Checkpointing

**Proposed Implementation**:
- **Iteration-Level Checkpointing**: Save CF population state periodically during genetic algorithm execution
- **Resume Functionality**: Add command-line flag to resume interrupted experiments from last checkpoint
- **State Serialization**: Store complete pipeline state (random seeds, iteration counts, best solutions) for exact resumption

**Benefits**:
- Resilience to system failures and timeouts
- Ability to pause and resume long-running experiments
- Reduced computational waste from failed runs
- Enables incremental result collection

---

### 3. Extended Configuration System

**Proposed Implementation**:
- **Genetic Algorithm Parameters**: Add configuration options for:
  ```python
  genetic_config = {
      'population_size': 50,
      'n_generations': 100,
      'crossover_probability': 0.8,
      'mutation_probability': 0.2,
      'elitism_percentage': 0.5,
      'fitness_weights': {
          'proximity': 0.5,
          'sparsity': 0.5,
          'diversity': 0.5,
          'plausibility': 0.5,
          'conformance': 3.0
      }
  }
  ```
- **Config Validation**: Add functionality for type checking and validation
- **Config Presets**: Provide named presets for common experimental setups
- **CLI Override**: Allow command-line arguments to override config file settings

**Benefits**:
- Rapid experimentation with different algorithmic parameters
- No code modification required for parameter tuning
- Easier reproduction of published results
- Better documentation of experimental settings

---

### 4. Parallel and Distributed Processing

**Proposed Implementation**:
- **Multi-Processing**: Use Python's `multiprocessing` or `joblib` to parallelize independent experiments
- **Experiment Queue**: Implement a task queue system for managing multiple experiments
- **Resource Management**: Add CPU/memory limits per experiment to prevent resource exhaustion
- **Batch Processing**: Support for processing multiple prefix lengths in parallel


**Benefits**:
- Significantly reduced experiment runtime
- Better hardware utilization
- Scalability to larger datasets
- Faster iteration during research

---

### 5. Model Versioning and Tracking

**Proposed Implementation**:
- **MLflow Integration**: 
  - Track all experiments with metrics, parameters, and artifacts
  - Store model versions with metadata (training time, hyperparameters, dataset info)
  - Log model performance across different test sets
  - Enable model comparison and selection
  
- **Automated Model Evaluation**:
  - Log training/validation curves
  - Track feature importance
  - Store confusion matrices and classification reports
  - Alert on performance degradation
  
- **Model Registry**:
  - Tag best-performing models for each dataset/prefix combination
  - Enable rollback to previous model versions

**Benefits**:
- Systematic tracking of model performance
- Easy identification of performance issues (e.g., low XGBoost accuracy)
- Reproducibility through complete experiment tracking
- Simplified model selection and deployment
- Better collaboration through shared model registry

## Conclusion

Addressing these limitations will significantly improve the pipeline's robustness, usability, and performance. The proposed enhancements focus on making the system more production-ready while maintaining the flexibility required for research. Priority should be given to improvements that address current pain points (logging, model performance tracking) while setting the foundation for future scalability (parallel processing, checkpointing).
