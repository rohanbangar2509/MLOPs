# MLOps — Machine Learning Operations

A collection of hands-on projects exploring the end-to-end Machine Learning Operations (MLOps) lifecycle using Python and industry-relevant tools. This repository covers data versioning, experiment tracking, feature engineering, workflow orchestration, model deployment, containerization, CI/CD, monitoring, and model explainability.

The goal is to understand how machine learning workflows can be developed, automated, deployed, monitored, and maintained through practical implementations.

---

## Projects

| # | Project | Description | Tools & Technologies |
|---|---|---|---|
| 01 | [DVC – Dataset Versioning](./mlops-dvc-dataset-versioning/) | Track dataset versions and manage reproducible data workflows using DVC. | Python, DVC, Git |
| 02 | [MLflow – Experiment Tracking](./mlops-mlflow-experiment-tracking/) | Track machine learning experiments, parameters, metrics, and model artifacts. | Python, MLflow, Scikit-learn, SQLite |
| 03 | [Orders – Feature Engineering Pipeline](./mlops-orders-feature-engineering-pipeline/) | Clean raw e-commerce order data, engineer features, and build a reusable preprocessing pipeline. | Python, Pandas, Scikit-learn |
| 04 | [Airflow – Workflow Automation](./mlops-airflow-workflow-automation/) | Orchestrate an e-commerce ETL workflow using a task-based Airflow DAG. | Python, Apache Airflow, Pandas |
| 05 | [FastAPI – REST API](./mlops-fastapi-rest-api/) | Build a REST API for serving machine learning functionality. | Python, FastAPI |
| 06 | [Docker – Iris Classifier](./mlops-docker-iris/) | Containerize a simple machine learning classification workflow. | Python, Docker |
| 07 | [GitHub Actions – CI/CD](./mlops-github-actions-cicd/) | Automate code quality checks, tests, model training, and artifact generation. | Python, GitHub Actions, Ruff, Pytest |
| 08 | [Prometheus & Grafana – Model Monitoring](./mlops-prometheus-grafana-spam/) | Monitor a FastAPI-based spam classification service using application metrics and dashboards. | Python, FastAPI, Docker, Prometheus, Grafana |
| 09 | [SHAP & LIME – Model Explainability](./mlops-shap-lime-explainability/) | Interpret machine learning predictions through global and local explainability techniques. | Python, Scikit-learn, SHAP, LIME |

---

## MLOps Lifecycle Covered

The projects collectively demonstrate important stages of an MLOps workflow:

```text
        DATA MANAGEMENT
               |
               v
       DATA VERSIONING
             (DVC)
               |
               v
      DATA PREPROCESSING
       & FEATURE ENGINEERING
               |
               v
       MODEL DEVELOPMENT
               |
               v
     EXPERIMENT TRACKING
            (MLflow)
               |
               v
       WORKFLOW AUTOMATION
           (Airflow)
               |
               v
        MODEL SERVING
        (FastAPI / Docker)
               |
               v
        CI/CD AUTOMATION
        (GitHub Actions)
               |
               v
       MODEL MONITORING
     (Prometheus / Grafana)
               |
               v
      MODEL EXPLAINABILITY
          (SHAP / LIME)
```

*Note: This diagram represents the concepts covered across the repository. The projects are separate implementations rather than one integrated production pipeline.*

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Data Versioning | DVC, Git |
| Experiment Tracking | MLflow |
| Workflow Orchestration | Apache Airflow |
| API Development | FastAPI |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Code Quality & Testing | Ruff, Pytest |
| Monitoring & Visualization | Prometheus, Grafana |
| Model Explainability | SHAP, LIME |
| Development Environment | VS Code, WSL2, Linux |

---

## Repository Structure

```text
MLOPs/
│
├── .github/
│   └── workflows/
│       └── mlops-github-actions-cicd.yml
│
├── .dvc/
│
├── mlops-dvc-dataset-versioning/
│
├── mlops-mlflow-experiment-tracking/
│
├── mlops-orders-feature-engineering-pipeline/
│
├── mlops-airflow-workflow-automation/
│
├── mlops-fastapi-rest-api/
│
├── mlops-docker-iris/
│
├── mlops-github-actions-cicd/
│
├── mlops-prometheus-grafana-spam/
│
├── mlops-shap-lime-explainability/
│
├── .dvcignore
├── .gitignore
└── README.md
```

Each project directory contains its own implementation, supporting files, and project-specific README with setup and execution instructions.

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/rohanbangar2509/MLOPs.git
```

### 2. Navigate to the repository

```bash
cd MLOPs
```

### 3. Navigate to an individual project

For example:

```bash
cd mlops-mlflow-experiment-tracking
```

### 4. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows (PowerShell):**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux / WSL:**
```bash
source .venv/bin/activate
```

### 5. Install dependencies

If the project contains a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

### 6. Follow the project README

Refer to the README inside the selected project directory for its specific execution instructions, dependencies, and configuration.

**Note:** Each project has its own environment and setup requirements. Apache Airflow and Docker-based projects may require additional configuration.

---

## Key Learning Areas

- **Data Versioning:** Managing datasets and maintaining reproducibility with DVC.
- **Experiment Tracking:** Recording model parameters, metrics, and artifacts with MLflow.
- **Feature Engineering:** Building structured and reusable data preprocessing pipelines.
- **Workflow Orchestration:** Automating multi-step ETL workflows using Apache Airflow.
- **Model Serving:** Exposing machine learning functionality through REST APIs.
- **Containerization:** Packaging applications and their dependencies using Docker.
- **CI/CD Automation:** Automating testing, code quality checks, and model workflows through GitHub Actions.
- **Monitoring:** Collecting application metrics and visualizing service performance.
- **Explainable AI:** Understanding model predictions using SHAP and LIME.

---

## Future Improvements

- Integrate individual projects into a unified end-to-end MLOps pipeline.
- Add cloud-based model and dataset storage.
- Implement automated model deployment workflows.
- Introduce model performance and data drift monitoring.
- Improve testing, validation, and reproducibility across projects.
- Explore scalable data processing and deployment architectures.

---

## About

**Rohan Bangar**  
B.Tech – Computer Science and Engineering (Artificial Intelligence)  
Vishwakarma Institute of Technology, Pune

- GitHub: [@rohanbangar2509](https://github.com/rohanbangar2509)
- LinkedIn: [Rohan Bangar](https://www.linkedin.com/in/rohan-bangar/)

---

## Disclaimer

This repository is intended for learning and experimentation. Some projects use small or synthetic datasets to demonstrate specific MLOps concepts. The implementations are educational projects and should not be considered production-ready systems.

---

⭐ If you find this repository useful, feel free to explore the individual projects and their implementations.
