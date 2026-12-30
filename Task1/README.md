# Task 1: Netflix Content Recommendation System

A content-based recommendation system that suggests Netflix titles similar to a given title.
Built as part of the Machine Learning internship at Auspify Technologies.

## Dataset

`Dataset - Dataset.csv`: 8790 titles, 10 columns.
The dataset has no description column, so recommendations are based on title attributes.

## Workflow

1. **Data cleaning:** `isnull()` showed no missing values, but `director` (2588) and `country` (287) used the text `Not Given`. These were replaced with empty strings, so that unknown values do not create false similarity.
2. **Feature engineering:** combined `listed_in`, `director`, `country`, `type` and `rating` into one `tags` column. Spaces inside names and genres were removed, so that each stays a single token.
3. **Vectorization:** Bag of Words using `CountVectorizer` (5128 unique tokens).
4. **Similarity:** cosine similarity between all titles.
5. **Recommendation:** `recommend(title)` prints the top 5 similar titles. It ignores letter case and extra spaces, and handles titles that are not found.
6. **Evaluation:** Precision@5 based on genre overlap.

## Example

`recommend("Ganglands")`

| Title | Similarity |
|---|---|
| Lupin | 0.93 |
| Crime Time | 0.93 |
| Dealer | 0.80 |
| Bangkok Breaking | 0.77 |
| Fatal Destiny | 0.77 |

## Results

Average Precision@5 over 100 random titles (`random_state=42`): **0.996**

A recommendation counts as relevant if it shares at least one genre with the selected title.

## Limitations

- Genre is used both as a feature and for evaluation, so the score is expected to be high. It is a sanity check, not a measure of user satisfaction.
- No plot descriptions are available in the dataset.

## How to Run

1. Open `netflix_recommendation.ipynb` in Google Colab.
2. Upload `Dataset - Dataset.csv`.
3. Select **Runtime → Run all**.

## Tools

Python, pandas, scikit-learn, Google Colab
