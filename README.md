# Singapore HDB Resale Price Prediction & Network Link Analysis

This repository contains the completed code and deliverables for a technical assessment. It features a complete pipeline for predictive modeling on observational housing data and a graph-based network analysis suite.

## Repository Structure
- `model_prediction_task(1-2).ipynb` - Notebook addressing HDB resale price predictive modeling, exploratory data analysis, and model interpretation.
- `link_tasks(1-3).ipynb` - Notebook covering graph construction, network metrics, and link prediction analysis.
- `requirements.txt` - Dependency file listing required libraries.
- `README.md` - Technical project overview (this file).

---

## Section 1: Singapore HDB Resale Price Modeling (Tasks 1 & 2)

### Objective
Identify and quantify the key drivers associated with Singapore HDB resale prices (`resale_price`) and develop a reproducible CPU-optimized prediction workflow.

### Key Pipeline Decisions
1. **Data Normalization & Fusion**: Consolidated five distinct historical CSV files spanning 30 years (1990 - present) with diverse schemas. Engineered a consistent, continuous `remaining_lease_years` metric across all records.
2. **Validation Strategy**: Adopted an **80/20 chronological train/test split** (using transaction dates before April 2012 for training and subsequent ones for testing) to prevent temporal data leakage and replicate real-world deployment challenges.
3. **Model Candidates**: Evaluated CPU-parallelized Tree Ensembles including `Random Forest Regressor` and `Extra Trees Regressor` alongside standard scaling and encoding preprocessing pipelines.

### Model Results
- **Selected Model**: `Extra Trees Regressor`
- **Performance metrics on chronologically unseen holdout set**:
  - **Mean Absolute Error (MAE)**: ~S$ 60,826
  - **Root Mean Squared Error (RMSE)**: ~S$ 85,566
  - **R² Score (Variance Explained)**: 63.5%

### Principal Feature Associations
- Both model-based **Permutation Importance** and model-agnostic **Mutual Information** calculations identified `flat_type`, `town`, and `floor_area_sqm` as the top driving metrics influencing resale valuations.

---

## Section 2: Graph Construction and Link Analysis (Tasks 1, 2, & 3)

### Objective
Analyze connectivity, identify critical structural hubs, and predict missing link formations using network theories and graph algorithms.

### Highlights
- **Task 1: Network Construction & Metrics**: Building representational graph layers from source structures to estimate node degrees, global/local density, clustering coefficients, and connected components.
- **Task 2: Centrality & Influence**: Computing Degree, Betweenness, and PageRank centralities to locate key infrastructural bridges and prominent nodes.
- **Task 3: Link Prediction**: Implementing similarity algorithms (e.g., Jaccard Coefficient, Adamic-Adar Index, Preferential Attachment) to predict potential link additions.

---

## Setup and Execution

Ensure you have Python 3.8+ installed. Install the required dependencies using pip:

```bash
pip install -r requirements.txt
```

### Running the Notebooks
1. **Model Prediction**: Keep the raw CSV dataset in an `HDB/` directory beside the notebook, then run the blocks in `model_prediction_task(1-2).ipynb` sequentially.
2. **Link Analysis**: Execute cells in `link_tasks(1-3).ipynb` sequentially to load data, construct the graph networks, and evaluate link predictions.
