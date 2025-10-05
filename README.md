_# FinetuneFlow

Fine-tuning pipeline using Hugging Face, MLflow, and DVC with model registry support.

![FinetuneFlow Cover](images/cover.png)

## 🚀 Features

- **Fine-Tuning Pipeline**: A complete pipeline for fine-tuning Hugging Face models on your own data.
- **Experiment Tracking**: Use MLflow to track experiments, log metrics, and compare runs.
- **Data Versioning**: DVC is used to version control your datasets and models.
- **Model Registry**: Store and manage your fine-tuned models in the MLflow Model Registry.

## 🛠️ Tech Stack

- **Python**: Core programming language.
- **Hugging Face Transformers**: For fine-tuning pre-trained language models.
- **MLflow**: For experiment tracking and model management.
- **DVC**: For data and model versioning.
- **PyTorch**: The deep learning framework used for fine-tuning.

## 📦 Installation

```bash
pip install -r requirements.txt
dvc init
mlflow ui
```

## Usage

1.  **Prepare Your Data**: Add your training data to the `data` directory.
2.  **Configure the Pipeline**: Edit the `src/config.py` file to set your fine-tuning parameters.
3.  **Run the Pipeline**: Execute the `src/main.py` script to start the fine-tuning process.
4.  **Track Experiments**: Open the MLflow UI to view your experiment results.
_
