# tarkon-training-platform

The **Training Platform** manages the end-to-end ML training lifecycle for all Tarkon custom models — from dataset preparation and experiment tracking to model evaluation and promotion.

---

## Responsibilities

- Dataset versioning and splitting (from `tarkon-data-platform`)
- Feature pipeline integration (`tarkon-feature-store`)
- Experiment tracking with MLflow
- Distributed training (Ray Train for large models)
- Hyperparameter optimisation (Optuna)
- Model evaluation and validation against quality gates
- Model promotion to `tarkon-model-serving`
- Retraining triggers based on drift signals from `tarkon-ai-governance`

---

## Tech Stack

| Layer           | Technology                     |
|-----------------|--------------------------------|
| Language        | Python 3.12                    |
| Experiment      | MLflow                         |
| Distributed     | Ray Train                      |
| HPO             | Optuna                         |
| ML Libraries    | scikit-learn, PyTorch, XGBoost |
| Pipelines       | Metaflow                       |
| Storage         | MinIO (artefacts)              |
| Testing         | pytest                         |

---

## Project Structure

```
src/
  __init__.py
  config.py
  trainers/
    __init__.py
    weakness_trainer.py
    recommender_trainer.py
    engagement_trainer.py
  pipelines/
    __init__.py
    data_prep.py
    feature_pipeline.py
    train_pipeline.py
    eval_pipeline.py
  evaluation/
    __init__.py
    metrics.py
    quality_gates.py
    report.py
  promotion/
    __init__.py
    model_promoter.py
    serving_client.py
  utils/
    __init__.py
notebooks/
  exploration/
  feature_analysis/
tests/
  test_evaluation.py
  test_quality_gates.py
docs/
Dockerfile
```

---

## Quick Start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mlflow ui --port 5000 &
python src/pipelines/train_pipeline.py
```

---

## License

MIT
