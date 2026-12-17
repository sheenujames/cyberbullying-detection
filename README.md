# Multilingual Cyberbullying Detection System

A machine learning-based web application designed to detect cyberbullying and harmful online communication in multilingual text.

The system uses Natural Language Processing (NLP) and machine learning algorithms to identify offensive content, classify its severity, understand the intent behind messages, and provide polite alternative suggestions.

## Features

- Multilingual cyberbullying detection
- Offensive content classification
- Intent and content category prediction
- Severity level identification
- Target type classification
- Prediction probability score
- Prediction explanations and polite suggestions
- Interactive dashboard and analysis page

## Technologies Used

- Python
- Flask
- Scikit-learn
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- HTML, CSS and JavaScript

## Machine Learning

- Logistic Regression
- Linear Support Vector Machine (SVM)
- Multi-label Classification
- Word-level TF-IDF
- Character-level TF-IDF
- No-space Character TF-IDF

The prediction pipeline combines 27,665 text features for classification.

## Project Workflow

1. Dataset validation and preprocessing
2. Exploratory Data Analysis (EDA)
3. Dataset splitting
4. TF-IDF feature extraction
5. Model training and evaluation
6. Prediction and explanation generation
7. Flask web application integration

## Project Structure

```text
cyberbullying-detection/
├── app/               # Flask web application
├── data/              # Raw and processed datasets
├── models/            # Trained machine learning models
├── reports/           # Evaluation results and visualizations
├── src/               # Data processing and training scripts
├── requirements.txt   # Project dependencies
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/sheenujames/cyberbullying-detection.git
cd cyberbullying-detection
```

Create a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Application

```bash
python app/app.py
```

Open the application at:

http://127.0.0.1:5000

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | / | Dashboard |
| GET | /analysis | Analysis page |
| GET | /about | Project information |
| GET | /health | API health check |
| POST | /predict | Text prediction |

## Project Objective

The objective of this project is to promote safer digital communication by identifying harmful messages and supporting responsible online interactions.

## Future Enhancements

- Deep learning-based text classification
- Support for additional languages
- Context-aware cyberbullying detection
- Integration with social media platforms

## Limitations

Predictions may be inaccurate for sarcasm, ambiguous language, and context-dependent messages. The system is intended to assist human moderation rather than replace it.
