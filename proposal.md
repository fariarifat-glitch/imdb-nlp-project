# Project Proposal

## Research question
How accurately can simple NLP methods classify IMDB movie reviews as positive or negative, and do bigrams improve on single words?

## Dataset
Large Movie Review Dataset v1.0 (Maas et al., 2011)
Link: https://ai.stanford.edu/~amaas/data/sentiment/
25,000 training and 25,000 test reviews.

## Existing work
1. Maas et al. (2011), Learning Word Vectors for Sentiment Analysis, ACL. https://aclanthology.org/P11-1015/
Introduced this dataset and a word vector model that captures sentiment.

2. Wang and Manning (2012), Baselines and Bigrams, ACL. https://aclanthology.org/P12-2018/
Found that simple models are strong baselines and bigrams help. NBSVM with bigrams reached 91.22% on IMDB.

## Method
Clean the text, build TF-IDF features, train Naive Bayes and logistic regression, compare accuracy and F1.
