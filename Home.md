# Welcome to the AAAI2025 Temporal-Constrained Counterfactuals Wiki

This wiki provides comprehensive documentation for the temporal-constrained counterfactuals project, covering both our attempted improved pipeline implementation and insights from the original codebase.

---

## 📚 Documentation Overview

### [Pipeline Architecture and Implementation](PIPELINE_STRUCTURE.md)

Learn about the new modular pipeline structure that has been implemented in the `improve-prediction-model` branch. This page covers:
- Overview of the five core pipeline components (Configuration, Data, Model, LTL, and CF pipelines)
- Architecture diagram and component interactions
- Entry-point scripts (`train_model.py`, `generate_counterfactuals.py`, `run_full_pipeline.py`)
- Key design decisions and benefits of the new architecture

**Start here if you want to**: Understand the proposed new pipeline structure, run experiments, or extend the codebase with new features.

---

### [Limitations and Future Work](LIMITATIONS_AND_FUTURE_WORK.md)

Explore the current limitations of the pipeline and proposed improvements for future development:
- Enhanced logging infrastructure with per-experiment log files
- Comprehensive checkpointing for long-running experiments
- Extended configuration system for genetic algorithm parameters
- Parallel and distributed processing capabilities
- Model versioning and tracking with MLflow integration

**Start here if you want to**: Contribute improvements, understand current pain points, or plan future development priorities.

---

### [Remarks on Original Setup and Code Navigation Guide](ORIGINAL_SETUP_GUIDE.md)

Critical insights into the challenges with the original codebase and guidance for navigating the implementation:
- Issues identified in the original setup (data leakage, missing preprocessing, poor documentation)
- Where to find key implementations (preprocessing, model training, CF generation, genetic operators)
- Step-by-step navigation guides for locating specific functionality
- Explanation of how the implementation differs from published descriptions

**Start here if you want to**: Debug issues, understand the codebase history, or locate specific implementations in the original code.

---



