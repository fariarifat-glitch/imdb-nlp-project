# Methodology

## Research question
How accurately can Naive Bayes and logistic regression classify IMDB movie reviews as positive or negative, and do bigrams improve on single words?

## Dataset
Large Movie Review Dataset v1.0 (Maas et al., 2011): https://ai.stanford.edu/~amaas/data/sentiment/
- **Feature:** the review text
- **Target:** sentiment (1 = positive, 0 = negative)
- **Size:** 25,000 training and 25,000 test reviews, balanced between classes
- **Limitations:** only movie reviews in English; only clearly positive or negative reviews (no neutral ones); word counts miss sarcasm and context

## Data cleaning plan
Remove HTML tags, lowercase, remove punctuation and numbers, and drop duplicate reviews from the training set.

## Feature engineering plan
TF-IDF features, built two ways: single words only, and single words plus bigrams. The vectorizer is fitted on training data only.

## Models and why
- **Multinomial Naive Bayes:** fast, standard baseline for text
- **Logistic Regression:** works well with many sparse features

## Evaluation metrics and why
- **Accuracy:** suitable because the classes are balanced
- **F1:** checks the balance between precision and recall
