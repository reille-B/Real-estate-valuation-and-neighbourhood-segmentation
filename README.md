# Real Estate Price Prediction and Market Segmentation

## 1. Problem Statement and Business Objective

<!-- A short description of the real-world problem, who it is for, and why you needed live web data to solve it. -->

[To complete]

## 2. System Architecture and Pipeline Workflow

```text
Data Collection (Selenium + BeautifulSoup) -> Preprocessing -> EDA ->
Feature Selection -> Supervised and Unsupervised Modelling ->
Joblib Serialisation -> FastAPI / Streamlit App
```

## 3. Dataset Description (Scraped Data)

<!-- Source and scope: how many records you scraped, which regions or categories they cover, and when you scraped them. -->
<!-- Key raw features: the scraped columns and their types, and how the target variable is defined. -->

- **Source and scope:** [To complete]
- **Key raw features:** [To complete]

## 4. Feature Engineering and Feature Selection Summary

<!-- Engineered features: domain ratios, text or keyword flags, encodings. -->
<!-- Selection methods applied: e.g. VIF, Mutual Information, RFECV. -->
<!-- Retained features: the final list of features you kept, and why you dropped the others. -->

- **Engineered features:** [To complete]
- **Selection methods applied:** [To complete]
- **Retained features:** [To complete]

## 5. Model Evaluation Results

| Model / Algorithm | Validation Metric 1 | Validation Metric 2 | Notes |
|-------------------|---------------------|---------------------|-------|
| Baseline Model | ... | ... | ... |
| Final Tuned Model | ... | ... | ... |
| Unsupervised Clustering | Silhouette: ... | Optimal K: ... | Personas |

## 6. Installation and Execution Instructions

```bash
git clone https://github.com/reille-B/Real-estate-valuation-and-neighbourhood-segmentation.git
cd Real-estate-valuation-and-neighbourhood-segmentation
pip install -r requirements.txt

# Step 1: Run the web scraper
python src/scraper.py --pages 50 --output data/raw/scraped_data.csv

# Step 2: Preprocess the data and train the models
python src/preprocessing.py
python src/train_supervised.py
python src/train_unsupervised.py

# Step 3: Launch the web application
streamlit run app/streamlit_app.py
```