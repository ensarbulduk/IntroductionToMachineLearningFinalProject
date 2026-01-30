# Phishing URL Detection

Machine learning pipeline to classify URLs as **legitimate** or **phishing** using the PhiUSIIL dataset.

## Dataset

- **Source:** [UCI ML Repository](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)
- **Size:** 235,795 URLs
- **Features:** 54
- **Classes:** Legitimate (1) / Phishing (0)

## Quick Start

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/phishing-url-detection.git
cd phishing-url-detection

# Install
pip install -r requirements.txt

# Download dataset from UCI and place in data/

# Run
jupyter notebook Project_Notebook.ipynb
```

## Project Structure

```
├── Project_Notebook.ipynb   # ML pipeline
├── requirements.txt         # Dependencies
├── data/                    # Dataset (download separately)
└── figures/                 # Generated plots
```

## Models

| Model | Description |
|-------|-------------|
| DummyClassifier | Baseline |
| Logistic Regression | Linear classifier |
| Random Forest | Ensemble with hyperparameter tuning |

## Evaluation Metrics

- Accuracy, Precision, Recall, F1-Score, ROC-AUC
- Confusion Matrix, ROC Curve, Precision-Recall Curve

## License

MIT
