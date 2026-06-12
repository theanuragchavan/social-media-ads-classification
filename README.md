# Social Media Ads Click-Through Classification

Binary classifier predicting whether a user will click on a social media advertisement, using demographic and behavioural features (age, estimated salary, gender) with a Decision Tree model.

## Setup

```bash
pip install -r requirements.txt
jupyter notebook social_media_ads_classification.ipynb
```

## Pipeline

Load dataset → EDA (distributions, correlation) → train/test split → `DecisionTreeClassifier` → accuracy + classification report
