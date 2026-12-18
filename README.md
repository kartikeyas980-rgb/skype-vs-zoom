# Zoom vs. Skype Sentiment & Topic Analysis

An end-to-end NLP and machine learning analysis comparing public sentiment, key themes, and temporal trends between **Zoom** and **Skype** using tweet data.

## Project Structure

```text
Zoom_Skype_Analysis/
├── data/
│   ├── raw/                 # Raw tweet datasets
│   ├── processed/           # Cleaned & VADER-scored datasets
│   ├── models/              # Train/test splits (X_train, X_test, y_train, y_test)
│   └── results/             # Model comparison & summary CSVs
├── notebooks/
│   ├── datacollection_and_preprocessing.ipynb
│   ├── eda.ipynb
│   ├── sentiment_vader_analysis.ipynb
│   ├── models.ipynb
│   ├── themes_and_insights.ipynb
│   └── summaries_conclusion_visualisation.ipynb
├── reports/
│   ├── findings_report.txt
│   ├── project_conclusion.txt
│   └── figures/             # Generated charts & executive dashboard
├── .env.example             # Example environment variables
└── README.md
```

## Workflow

1. **Data Collection & Preprocessing** (`datacollection_and_preprocessing.ipynb`): Loads raw tweets, cleans text, removes noise, and prepares processed datasets.
2. **Exploratory Data Analysis** (`eda.ipynb`): Examines platform distribution, temporal trends, and word clouds.
3. **VADER Sentiment Analysis** (`sentiment_vader_analysis.ipynb`): Computes polarity scores and compares VADER sentiment distributions across Zoom and Skype.
4. **Predictive Modeling** (`models.ipynb`): Trains and evaluates classification models on the processed features.
5. **Themes & Insights** (`themes_and_insights.ipynb`): Extracts key discussion topics and platform-specific pain points.
6. **Summaries & Visualization** (`summaries_conclusion_visualisation.ipynb`): Generates final reports and executive dashboard figures.

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/kartikeyas980-rgb/skype-vs-zoom.git
   cd skype-vs-zoom
   ```

2. Create and activate a Python virtual environment:
   ```bash
   python -m venv env
   # Windows
   env\Scripts\activate
   # macOS/Linux
   source env/bin/activate
   ```

3. Install dependencies (e.g., `pandas`, `numpy`, `scikit-learn`, `nltk`, `vaderSentiment`, `matplotlib`, `seaborn`, `wordcloud`, `jupyter`).

4. Copy `.env.example` to `.env` and fill in any API credentials if re-running data collection:
   ```bash
   cp .env.example .env
   ```

5. Launch Jupyter and run the notebooks in order:
   ```bash
   jupyter notebook
   ```
