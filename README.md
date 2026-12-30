# ⚡ Machine Learning-Based Energy Consumption Prediction and Optimization for Sustainable Computing

An end-to-end machine learning project that predicts server power consumption from resource-monitoring data and investigates energy-aware workload allocation strategies. The project compares five regression models, explains the selected model with SHAP, and evaluates simulated workload scheduling under CPU and RAM capacity constraints.

---

## 📑 Table of Contents

- [🎯 Objectives](#-objectives)
- [📂 Dataset](#-dataset)
- [🧩 Features](#-features)
- [🔬 Methodology Overview](#-methodology-overview)
- [🤖 Models Compared](#-models-compared)
- [📊 Prediction Results](#-prediction-results)
- [🔍 Explainable AI with SHAP](#-explainable-ai-with-shap)
- [🌱 Energy-Aware Workload Optimization](#-energy-aware-workload-optimization)
- [🛠️ Technologies Used](#-technologies-used)
- [⚙️ Setup and Requirements](#️-setup-and-requirements)
- [▶️ How to Run](#️-how-to-run)
- [💡 Key Findings](#-key-findings)
- [⚠️ Limitations and Future Improvements](#️-limitations-and-future-improvements)

---

## 🎯 Objectives

The main objectives of this project are to:

1. Explore and preprocess server resource-monitoring data.
2. Identify relationships between server resources and power consumption.
3. Develop time-based and resource-utilization features for power prediction.
4. Compare five machine learning regression models using a chronological train/validation/test split.
5. Select the best-performing model and evaluate it on unseen test data.
6. Use SHAP to understand which features influence the model's predictions.
7. Develop and compare workload scheduling strategies under CPU and RAM capacity limits.
8. Estimate energy consumption under different simulated workload conditions.

---

## 📂 Dataset

The notebook expects a CSV file named **`dataset2_combined.csv`**. It searches for this file inside the Kaggle input directory and loads the `Time` column as a datetime value.

The dataset contains server-level monitoring records, including resource utilization, temperatures, network traffic, running virtual machines, and power consumption.

### Main Dataset Columns

| Column | Description |
|---|---|
| `Series` | Server identifier |
| `Time` | Monitoring timestamp |
| `CPU_Load` | CPU load |
| `CPU1_Temperature` | Temperature of CPU 1 |
| `CPU2_Temperature` | Temperature of CPU 2 |
| `Ram` | Total RAM capacity |
| `Ram_Used` | Used RAM |
| `CPU_cores` | Total CPU core capacity |
| `CPU_cores_used` | Used CPU cores |
| `Power` | Server power consumption in Watts; prediction target |
| `Network_RX` | Received network traffic |
| `Network_TX` | Transmitted network traffic |
| `No_Of_Running_vms` | Number of running virtual machines |

**Target variable:** `Power`

**Input file required:** `dataset2_combined.csv`

> The CSV file is not embedded in this notebook. Make sure it is available in the Kaggle input directory before running the notebook. For local execution, update the dataset-loading path to the location of the CSV file.

---

## 🧩 Features

The notebook prepares **16 predictor features**. The original server identifier and timestamp are kept as metadata and are not passed directly to the models.

### Time-Based Features

The timestamp is converted into cyclical features so that repeating time periods can be represented more naturally:

- `Time_of_Day_Sin`
- `Time_of_Day_Cos`
- `Day_of_Week_Sin`
- `Day_of_Week_Cos`

### Resource-Utilization Features

Two additional features are calculated:

- `RAM_Utilization_Percent` = used RAM / total RAM × 100
- `CPU_Core_Utilization_Percent` = used CPU cores / total CPU cores × 100

The remaining predictors are the original server resource, temperature, network, and VM-count measurements.

---

## 🔬 Methodology Overview

```text
Server Monitoring Dataset
          │
          ▼
Dataset Exploration and Analysis
          │
          ▼
Data Cleaning and Preprocessing
  ├── Group repeated server-time records
  ├── Remove rows with missing Power values
  └── Examine missing values and outliers
          │
          ▼
Correlation and Feature Engineering
  ├── Cyclical time features
  └── CPU and RAM utilization features
          │
          ▼
Chronological Data Split
  ├── Training: 70%
  ├── Validation: 15%
  └── Testing: 15%
          │
          ▼
Train and Compare Five Regression Models
          │
          ▼
Select XGBoost and Evaluate on Test Data
          │
          ▼
SHAP Model Explainability
          │
          ▼
Simulated Workload Scheduling
          │
          ▼
Energy and Resource-Utilization Evaluation
```

### 1. Data Exploration and Preprocessing

- Explore dataset dimensions, data types, statistical summaries, missing values, and duplicate records.
- Detect numerical outliers separately for each server using the IQR method.
- Group repeated records using `Series` and `Time`, taking the mean of numerical columns.
- Remove records with missing target values (`Power`).
- Sort the cleaned records by server and timestamp.

### 2. Correlation and Feature Engineering

- Calculate Pearson correlations between numerical variables.
- Visualize feature relationships using correlation heatmaps and scatter plots.
- Generate cyclical time features from the time of day and day of the week.
- Calculate CPU-core and RAM utilization percentages.

### 3. Data Splitting and Missing-Value Handling

The data is split chronologically using unique timestamps:

| Split | Percentage |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

Missing predictor values are filled using server-specific medians calculated from the training data. A global training median is used when a server-specific median is unavailable. The derived utilization features are recalculated after imputation.

`StandardScaler` is fitted on the training data only and then applied to validation and test data. Scaling is used for models that require scaled inputs; tree-based models use the imputed features.

### 4. Model Training and Evaluation

Five regression models are trained and compared using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

The validation set is used for model selection. The test set remains held out until the selected model is evaluated.

### 5. Model Explainability

SHAP is applied to the selected XGBoost model. Summary and individual-prediction visualizations are used to examine how server features contribute to predicted power consumption.

### 6. Workload Scheduling and Energy Evaluation

A server snapshot with the highest server coverage in the test period is used for the workload simulation. Average CPU and RAM requirements are estimated from the observed VM workloads. The scheduling strategies must respect maximum CPU and RAM utilization limits of 80% per server.

The resulting predicted server power values are summed and converted into estimated energy using the dataset's 10-minute sampling interval.

---

## 🤖 Models Compared

The following five regression models are evaluated under the project workflow:

1. **Linear Regression**
2. **Decision Tree Regressor**
3. **Random Forest Regressor**
4. **XGBoost Regressor**
5. **MLP Regressor**

XGBoost was selected because it achieved the strongest validation performance, with the lowest validation MAE and RMSE and the highest validation R² score.

---

## 📊 Prediction Results

### Validation Performance

| Model | MAE (W) | RMSE (W) | R² Score |
|---|---:|---:|---:|
| Linear Regression | 25.3918 | 32.8998 | 0.9323 |
| Decision Tree Regressor | 19.8759 | 27.3307 | 0.9533 |
| Random Forest Regressor | 18.5198 | 25.6206 | 0.9589 |
| **XGBoost Regressor** | **17.1937** | **24.0886** | **0.9637** |
| MLP Regressor | 21.9755 | 31.0691 | 0.9396 |

### Final XGBoost Performance

After selecting XGBoost using validation performance, the model was evaluated on the previously untouched test set.

| Evaluation Metric | Validation | Testing |
|---|---:|---:|
| MAE (W) | 17.1937 | **14.0525** |
| RMSE (W) | 24.0886 | **18.6391** |
| R² Score | 0.9637 | **0.9780** |

The test R² score of **0.9780** indicates that the model explains approximately **97.80%** of the variation in the test-set power-consumption values.

---

## 🔍 Explainable AI with SHAP

SHAP (SHapley Additive exPlanations) is used to interpret the selected XGBoost model and identify which features have the strongest influence on its predictions.

The three most influential features by mean absolute SHAP value are:

| Rank | Feature | Mean Absolute SHAP Value |
|---:|---|---:|
| 1 | `CPU2_Temperature` | 55.17 |
| 2 | `CPU_Load` | 43.67 |
| 3 | `CPU1_Temperature` | 25.28 |

The notebook also includes:

- SHAP summary (beeswarm) visualization.
- SHAP waterfall plot for an individual prediction.

These explanations show how CPU temperature and CPU load contribute to the model's power predictions.

---

## 🌱 Energy-Aware Workload Optimization

The project compares four workload allocation strategies across **659 simulated VM-equivalent workloads** and **56 available servers**.

### Scheduling Strategies

| Strategy | Description |
|---|---|
| Existing Allocation | Keeps each workload on its original server. |
| Round Robin | Distributes workloads across eligible servers in rotation. |
| First Fit Decreasing | Sorts workloads by relative resource size and places each workload on the first server with sufficient capacity. |
| XGBoost Energy-Aware | Uses XGBoost-predicted marginal power changes to select an eligible server, while respecting CPU and RAM limits. |

The XGBoost energy-aware scheduler evaluates possible placements and prefers the lowest predicted increase in power. Remaining capacity is used as a tie-breaker. Each allocation must stay within the 80% CPU and 80% RAM limits.

### High-Workload Scheduling Comparison

| Scheduling Strategy | Active Servers | Inactive Servers | Predicted Power (W) |
|---|---:|---:|---:|
| Existing Allocation | 46 | 10 | 31,575.578 |
| Round Robin | 56 | 0 | 31,655.471 |
| First Fit Decreasing | 25 | 31 | 31,173.938 |
| **XGBoost Energy-Aware** | **53** | **3** | **30,985.104** |

### Estimated Energy Consumption

Energy is estimated over one 10-minute interval using:

`Energy (Wh) = Predicted Power (W) × (10 / 60 hours)`

| Scheduling Strategy | Estimated Energy (Wh) | Estimated Reduction |
|---|---:|---:|
| Existing Allocation | 5,262.596 | 0.000% |
| Round Robin | 5,275.912 | -0.253% |
| First Fit Decreasing | 5,195.656 | 1.272% |
| **XGBoost Energy-Aware** | **5,164.184** | **1.870%** |

The XGBoost Energy-Aware strategy achieved an estimated reduction of **98.412 Wh (1.870%)** compared with the model-predicted Existing Allocation baseline under the high-workload condition.

### Different Workload Conditions

The same 659 simulated workloads are evaluated at three resource-demand levels:

| Workload Condition | Resource-Demand Level | XGBoost Energy-Aware Estimated Reduction |
|---|---:|---:|
| Low | 50% | 1.028% |
| Medium | 75% | 1.620% |
| High | 100% | 1.870% |

### Resource-Utilization Constraints

All scheduling strategies allocated all 659 workloads without exceeding the defined CPU and RAM limits.

| Scheduling Strategy | Maximum CPU Utilization | Maximum RAM Utilization |
|---|---:|---:|
| Existing Allocation | 77.500% | 75.910% |
| Round Robin | 62.687% | 60.620% |
| First Fit Decreasing | 80.000% | 79.976% |
| XGBoost Energy-Aware | 79.956% | 79.963% |

No CPU or RAM capacity violations were detected in the evaluated scheduling strategies.

> **Important:** These energy reductions are model-based estimates from simulated workload allocations. They are not verified real-world energy savings or measurements from physical server migrations.

---

## 🛠️ Technologies Used

- **Python** – Main programming language
- **Pandas** – Data loading and manipulation
- **NumPy** – Numerical operations and feature engineering
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Preprocessing, regression models, and evaluation metrics
- **XGBoost** – Power-consumption prediction and energy-aware scheduling
- **SHAP** – Model explainability
- **Jupyter Notebook / Kaggle Notebook** – Experiment environment

---

## ⚙️ Setup and Requirements

### Requirements

The notebook uses the following Python packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap jupyter
```

### Dataset Setup

1. Obtain the dataset file named `dataset2_combined.csv`.
2. In Kaggle, attach the dataset to the notebook so the CSV is available under `/kaggle/input/`.
3. For local execution, place the CSV in the project directory and update the dataset-loading cell to point to its location.

---

## ▶️ How to Run

1. Open the notebook: **`Machine Learning-Based Energy Consumption Prediction and Optimization for Sustainable Computing.ipynb`**.
2. Make sure `dataset2_combined.csv` is available in the expected input directory.
3. Install the required packages if they are not already available in the environment.
4. Run the notebook cells sequentially, from dataset exploration through final analysis.
5. Review the model comparison, test evaluation, SHAP plots, scheduling comparison, and estimated energy results.

The notebook is written to search for the CSV file within Kaggle's `/kaggle/input` directory. When running outside Kaggle, update that loading code to use the local dataset path.

---

## 💡 Key Findings

1. **XGBoost performed best** among the five regression models on the validation set.
2. The selected model achieved a test **R² score of 0.9780**, with an MAE of **14.0525 W** and RMSE of **18.6391 W**.
3. SHAP identified `CPU2_Temperature`, `CPU_Load`, and `CPU1_Temperature` as the three most influential features.
4. XGBoost Energy-Aware Scheduling achieved the lowest estimated energy consumption among the four scheduling strategies in the evaluated simulations.
5. Under the high-workload condition, the XGBoost strategy achieved an estimated **1.870% energy reduction** compared with the model-predicted Existing Allocation baseline.
6. All four strategies allocated the 659 simulated workloads without exceeding the 80% CPU and RAM utilization limits.

---

## ⚠️ Limitations and Future Improvements

### Limitations

- The dataset contains server-level monitoring records rather than direct measurements of individual VM resource requirements.
- VM-equivalent workloads are simulated using estimated average CPU and RAM demands.
- Low, medium, and high workload levels are created by scaling simulated resource demands to 50%, 75%, and 100%; they are not measured historical workload categories.
- During workload simulation, CPU load, temperatures, and network features are held at their observed values because their post-allocation changes are not predicted by a validated model.
- Energy is estimated from predicted power over a 10-minute interval. Actual idle, sleep, shutdown, and migration energy costs are not measured.
- Application response time, throughput, processing delay, and SLA performance are not evaluated.
- The 80% CPU and RAM limits are simulation assumptions.

### Future Improvements

1. Use datasets containing individual VM resource requirements and workload arrival times.
2. Include more server observations and longer simulation periods.
3. Develop models that estimate changes in CPU load, temperature, and network activity after workload allocation.
4. Incorporate measured server idle, sleep, and shutdown power consumption.
5. Include VM migration overhead, response time, throughput, and SLA constraints.
6. Compare different CPU and RAM utilization limits, such as 70%, 80%, and 90%.
7. Validate scheduling strategies using real workloads and physical server energy measurements.

---

*This project investigates how machine learning-based power prediction can support the study of energy-aware workload allocation for more sustainable computing environments.*
