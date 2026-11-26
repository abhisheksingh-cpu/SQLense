# SQLense

<p align="center">
  <strong>Machine Learning–Driven SQL Query Performance Prediction</strong>
</p>

<p align="center">
  Predict SQL execution latency using query structure, PostgreSQL execution-plan signals, and machine learning.
</p>

<p align="center">
  <a href="https://github.com/abhisheksingh-cpu/SQLense">GitHub Repository</a>
</p>


---

## Overview

SQLense is a machine-learning-powered SQL performance prediction system designed to estimate query execution latency before developers execute expensive queries against a database.

Traditional database performance analysis often requires executing queries, inspecting execution plans, and manually interpreting database-level performance indicators. SQLense explores an ML-driven approach to this problem by combining structural SQL features with PostgreSQL query-planning information to estimate execution time.

The system extracts meaningful features from SQL queries and PostgreSQL execution plans, processes them through a trained machine-learning model, and provides predicted query latency through an interactive web application.

SQLense brings together database engineering, SQL parsing, machine learning, model interpretability, and full-stack development into a single end-to-end system.

---

## Problem Statement

SQL queries with similar syntax can have significantly different execution times depending on their structure, joins, filtering conditions, data volume, and execution plans.

Predicting query performance is challenging because:

- SQL complexity alone does not determine execution time.
- Join operations and filtering conditions can significantly affect performance.
- Query execution plans provide important information about how a database intends to execute a query.
- Performance estimation traditionally relies on database-specific cost estimates or actual query execution.
- Developers need more accessible ways to understand potential query performance without repeatedly benchmarking every query.

SQLense investigates whether machine learning can use SQL structure and database planning signals to estimate query execution latency.

---

## Key Features

- **SQL Latency Prediction** — Predict query execution time using a trained machine-learning model.
- **SQL Structural Feature Extraction** — Extract query characteristics using SQL parsing and AST-based analysis.
- **PostgreSQL Query-Plan Features** — Incorporate estimated execution cost, estimated rows, and planning information.
- **Machine Learning Pipeline** — Train and evaluate models using query-level feature datasets.
- **Model Interpretability** — Use SHAP to investigate feature contributions to model predictions.
- **REST API** — Serve predictions through a FastAPI backend.
- **Interactive Web Interface** — Submit SQL queries and visualize predicted latency.
- **Dockerized Backend** — Containerize the backend for deployment.
- **Cloud Deployment** — Deploy the frontend and backend independently.

---

## System Architecture

```mermaid
flowchart TD
    A[PostgreSQL Database] --> B[SQL Query Generation]
    B --> C[Query Execution & EXPLAIN Analysis]
    C --> D[Feature Extraction]
    D --> E[Training Dataset]
    E --> F[ML Model Training]
    F --> G[Trained Model]

    H[User SQL Query] --> I[React Frontend]
    I --> J[FastAPI Backend]
    J --> K[SQL Structural Analysis]
    K --> L[Feature Processing]
    L --> G
    G --> M[Latency Prediction]
    M --> N[Frontend Results]
```

### Pipeline Overview

SQLense follows an end-to-end pipeline:

1. **Database preparation** — Create and populate the PostgreSQL database.
2. **Query generation** — Generate SQL queries with varying structural complexity.
3. **Query analysis** — Collect PostgreSQL planning information and execution measurements.
4. **Feature extraction** — Convert SQL structure and database planning information into numerical features.
5. **Dataset construction** — Build a structured dataset for model training.
6. **Model training** — Train machine-learning models to predict execution latency.
7. **Prediction serving** — Expose the trained model through FastAPI.
8. **Frontend integration** — Allow users to submit SQL queries and view predicted performance.

---

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Database | PostgreSQL |
| SQL Parsing | SQLGlot |
| Machine Learning | Scikit-learn, XGBoost |
| Model Interpretability | SHAP |
| Data Processing | Pandas |
| Database Connectivity | Psycopg2 |
| Backend | FastAPI |
| Frontend | React |
| Frontend Tooling | Vite |
| Containerization | Docker |
| Backend Deployment | Render |
| Frontend Deployment | Vercel |

---

## Database Design

SQLense uses a PostgreSQL database populated with synthetic relational data to generate and evaluate queries across different data volumes and query structures.

### Dataset

| Table | Records |
|---|---:|
| `patients` | 100,000 |
| `doctors` | 1,000 |
| `appointments` | 500,000 |

The dataset provides a relational environment for generating SQL queries involving filtering, aggregation, joins, and varying query complexity.

The database is used as the foundation for query generation, performance measurement, and machine-learning dataset construction.

---

## Machine Learning Pipeline

### 1. SQL Query Generation

SQL queries are generated across different levels of structural complexity to create a diverse training dataset.

Query categories include operations such as:

- Filtering with `WHERE`
- Sorting with `ORDER BY`
- Aggregation using `GROUP BY`
- Aggregate filtering using `HAVING`
- Relational joins
- Multi-condition queries
- Queries involving multiple SQL operations

The objective is to create query samples with varying structural characteristics and performance behavior.

### 2. Query Analysis

Generated queries are analyzed using PostgreSQL.

Query-plan information is obtained through PostgreSQL's `EXPLAIN` and `EXPLAIN ANALYZE` mechanisms.

- `EXPLAIN` provides estimated execution-plan information.
- `EXPLAIN ANALYZE` executes the query and provides actual execution measurements.

The collected information helps construct training samples containing query-level characteristics and database planning signals.

### 3. Feature Engineering

SQLense combines SQL structural features with PostgreSQL planning information.

**SQL structural features**

SQL queries are parsed using SQLGlot to extract structural characteristics from their Abstract Syntax Trees (ASTs).

Features include structural indicators and counts derived from SQL operations and query complexity.

**Database planning features**

PostgreSQL contributes estimated planning and execution-related information, including:

- Estimated execution cost
- Estimated row count
- Planning time

The feature extraction pipeline transforms raw SQL and database planning information into structured numerical inputs for the machine-learning models.

### 4. Target Variable

The primary prediction target is:

`execution_time_ms`

This represents query execution latency measured during data collection.

The trained model learns relationships between query features and observed execution time.

### 5. Model Training

SQLense uses machine-learning models to learn the relationship between SQL query characteristics, PostgreSQL planning signals, and execution latency.

The project incorporates Scikit-learn and XGBoost within its model-training pipeline.

The extracted features are used to train regression models that estimate query execution time.

### 6. Model Interpretability

SQLense incorporates SHAP (SHapley Additive exPlanations) to investigate the influence of features on model predictions.

SHAP helps analyze how individual feature values contribute to a model's output and provides a framework for interpreting the behavior of trained models.

---

## Application Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant F as React Frontend
    participant A as FastAPI
    participant P as SQL Feature Processor
    participant M as ML Model

    U->>F: Submit SQL query
    F->>A: POST /predict
    A->>P: Analyze SQL
    P->>P: Extract query features
    P->>M: Process feature vector
    M->>M: Predict latency
    M-->>A: Predicted execution time
    A-->>F: Prediction response
    F-->>U: Display latency prediction
```

---

## Web Application

SQLense provides an interactive frontend connected to the machine-learning backend.

Users can:

1. Enter an SQL query.
2. Submit the query to the backend.
3. Receive a latency prediction.
4. View the predicted execution time through the application interface.

The frontend communicates with the backend using the prediction API.

---

## API

SQLense exposes its prediction functionality through FastAPI.

### Prediction Endpoint

| Property | Value |
|---|---|
| Endpoint | `/predict` |
| Method | `POST` |
| Backend | FastAPI |
| Purpose | Predict SQL query execution latency |

### API Documentation

Interactive API documentation is available at:

[SQLense API Documentation](https://sqlense.onrender.com/docs)

The Swagger interface allows users to inspect and interact with available backend endpoints.

---


## Getting Started

### Prerequisites

- Python
- Node.js and npm
- PostgreSQL
- Docker (optional, for containerized backend execution)

### 1. Clone the Repository

```bash
git clone https://github.com/abhisheksingh-cpu/SQLense.git
cd SQLense
```

### 2. Backend Setup

Navigate to the backend directory or project root where the backend dependencies are configured.

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Configure the PostgreSQL connection and any required environment variables according to the backend configuration.

### 3. Run the Backend

Run the FastAPI application using the project's configured entry point.

```bash
uvicorn app:app --reload
```

<sub>Adjust the entry point if the backend application module differs from `app.py`.</sub>

The backend should be available locally at:

```text
http://localhost:8000
```

### 4. Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend development server will display the local URL at which the application is running.

---

## Project Structure

```text
SQLense/
├── api/              # Backend API components
├── data/             # Dataset and data-related resources
├── frontend/         # React frontend application
├── models/           # Machine-learning model resources
├── screenshots/      # Application screenshots
├── src/              # Source code and processing logic
├── Dockerfile        # Backend container configuration
├── requirements.txt  # Python dependencies
└── README.md
```

---

## Research & Engineering Focus

SQLense explores the intersection of:

- Database performance analysis
- SQL parsing and AST-based feature engineering
- PostgreSQL query planning
- Machine-learning-based latency regression
- Explainable machine learning
- Full-stack ML deployment

The central engineering challenge is representing SQL queries and database planning signals in a form that machine-learning models can use to estimate execution latency.

---

## Future Scope

Potential extensions to SQLense include:

- Support for additional SQL dialects.
- More advanced query structural feature extraction.
- Broader query-complexity coverage.
- Model comparison across different regression approaches.
- Improved model interpretability and feature analysis.
- Performance evaluation across different database configurations.
- More detailed prediction visualization and analytical dashboards.

---

## Screenshots

Application screenshots can be found in the [`screenshots`](screenshots/) directory.

---

## Contributing

Contributions, ideas, and feedback are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Commit your changes.
5. Open a pull request.

---

## Author

**Abhishek Singh**

- GitHub: [abhisheksingh-cpu](https://github.com/abhisheksingh-cpu)

---

## License

If this project has a license file, refer to that license for usage, distribution, and modification terms.

---

<p align="center">
  Built to explore machine learning for SQL performance prediction.
</p>
