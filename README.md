
# HiddenGem: Movie and TV Recommendation System

## Project Overview

HiddenGem is a personalised movie and TV recommendation system developed using Python and collaborative filtering techniques. The project aims to help users discover movies and TV shows that match their interests by analysing rating patterns and similarities between users' viewing preferences.

The system explores different recommendation approaches, including popularity-based recommendations, item-based collaborative filtering, and Singular Value Decomposition (SVD). These approaches are compared to understand their strengths and weaknesses and to identify suitable methods for generating personalised recommendations.

## Objectives

- Explore and prepare the Amazon Movies and TV ratings dataset.
- Analyse user ratings and movie interaction patterns.
- Develop a popularity-based recommendation baseline.
- Implement personalised recommendations using item-based collaborative filtering.
- Apply matrix factorisation using SVD.
- Evaluate recommendation models using rating prediction and ranking metrics.
- Develop an interactive prototype for generating recommendations.

## Dataset

The project uses the **Amazon Movies and TV 5-core dataset**.

The dataset contains user reviews and ratings for movies and television products. The working dataset was sampled and prepared for recommendation modelling.

After data cleaning and preprocessing, the main dataset contained:

| Description | Value |
|---|---:|
| User-item interactions | 24,584 |
| Unique users | 9,265 |
| Unique items | 5,913 |
| Average interactions per user | Approximately 2.65 |
| Rating scale | 1–5 |

The dataset is sparse, meaning that most users have rated only a small proportion of the available movies and TV shows. This makes collaborative filtering a useful approach to investigate.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Scikit-Surprise
- SciPy
- IPython Widgets

## Project Workflow

### 1. Data Collection and Preparation

The Amazon Movies and TV dataset was sampled and loaded into a Pandas DataFrame.

Data preparation included:

- Removing records with missing user IDs, item IDs, or ratings.
- Converting ratings into numeric values.
- Removing duplicate user-item interactions by aggregating their ratings using the mean.
- Applying iterative filtering to retain users and items with at least two interactions.
- Checking missing values, duplicates, rating distributions, and dataset sparsity.

### 2. Exploratory Data Analysis

Exploratory data analysis was conducted to understand the structure and characteristics of the dataset.

The analysis examined:

- The number of unique users and items.
- The distribution of ratings.
- User activity and item popularity.
- Missing values and duplicate interactions.
- The sparsity of the user-item interaction matrix.

The analysis showed that user-item interactions are highly sparse and that item popularity is unevenly distributed.

### 3. Popularity-Based Recommendation

A popularity-based recommendation approach was developed as a baseline.

The approach uses item interaction information and rating averages to identify popular movies and TV shows.

A Bayesian weighted rating was also explored to reduce the influence of items with very few ratings.

The weighted rating formula is:

`WR = (v / (v + m)) × R + (m / (v + m)) × C`

Where:

- `v` is the number of ratings for an item.
- `m` is the minimum rating threshold.
- `R` is the item's average rating.
- `C` is the overall average rating.

This approach provides a non-personalised benchmark against which personalised recommendation methods can be compared.

### 4. Item-Based Collaborative Filtering

Item-based collaborative filtering recommends movies and TV shows based on similarities between items.

The system creates a user-item rating matrix and calculates item-item similarity using cosine similarity.

The recommendation process:

1. Identifies items a user has rated highly.
2. Finds other items with similar rating patterns.
3. Calculates recommendation scores using similarity and user ratings.
4. Excludes items the user has already rated.
5. Returns the highest-ranked recommendations.

This method provides personalised recommendations based on a user's previous ratings.

### 5. Matrix Factorisation Using SVD

Singular Value Decomposition (SVD) was explored to identify latent relationships between users and items.

The Week 4 evaluation used the Scikit-Surprise SVD implementation with 50 latent factors, 30 epochs, a learning rate of 0.005, and regularisation of 0.02.

A refined Week 5 approach was also implemented using Scikit-learn's TruncatedSVD.

For this refinement, user ratings were mean-centred before matrix factorisation. Missing values were filled with zero after centring, so that unrated items represented a neutral deviation from the user's average rating.

The reconstructed predictions had user means added back and were clipped to the valid 1–5 rating scale.

## Model Evaluation

The Week 4 model comparison used a shared 80/20 train-test split with a fixed random state of 42.

The models were evaluated using:

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- Precision@5
- Recall@5
- NDCG@5
- Catalogue coverage
- Average recommended item popularity

### Evaluation Results

| Model | RMSE | MAE | Precision@5 | Recall@5 | NDCG@5 | Coverage |
|---|---:|---:|---:|---:|---:|---:|
| Popularity / Item-Mean | 1.2651 | 0.9045 | 0.0043 | 0.0214 | 0.0116 | 0.10% |
| Item-Based CF | 1.1481 | 0.9053 | 0.0000 | 0.0000 | 0.0000 | 6.28% |
| Surprise SVD | 1.0860 | 0.8393 | 0.0000 | 0.0000 | 0.0000 | 1.27% |

### Interpretation

The Surprise SVD model achieved the lowest RMSE and MAE, indicating the strongest rating prediction performance among the three models in this evaluation.

Item-based collaborative filtering achieved the highest catalogue coverage, meaning that it recommended a wider range of items.

However, the ranking metrics show that none of the personalised models retrieved relevant held-out items in the evaluated Top-5 recommendations. This highlights the need for further investigation and improvement of ranking performance.

**Evaluation note:** The results above relate to the Week 4 evaluation. The refined Week 5 mean-centred TruncatedSVD model was fitted on the full cleaned dataset and was not independently evaluated on a held-out test set in the notebook. Its performance should therefore not be assumed to be better than the Week 4 SVD results.

## Interactive Recommendation Prototype

The final notebook includes an interactive prototype built using IPython Widgets.

The prototype allows a user to:

- Select a user from the available dataset.
- Choose the number of recommendations to display.
- Generate personalised movie and TV recommendations.
- View the user's rating history.
- See similarity-based information to help explain recommendations.

## Limitations

The project has several limitations:

- The dataset is highly sparse, with relatively few interactions per user.
- New users and items may have insufficient rating history for reliable recommendations.
- The dataset contains limited descriptive information about movies and TV shows.
- Popularity-based methods may favour frequently rated items.
- The ranking evaluation produced zero Top-5 scores for the personalised models.
- The refined Week 5 SVD model still requires independent evaluation using held-out data.

## Future Improvements

Possible improvements include:

- Evaluating the refined SVD model using a separate train-test split.
- Improving Top-N ranking performance.
- Incorporating movie genres, descriptions, and other metadata.
- Exploring hybrid recommendation methods.
- Applying diversity-aware ranking to reduce popularity bias.
- Testing chronological train-test splits to better represent real recommendation scenarios.
- Collecting user feedback to improve recommendation quality.

## Conclusion

HiddenGem demonstrates how collaborative filtering and matrix factorisation can be applied to movie and TV recommendation.

The project compares popularity-based recommendations, item-based collaborative filtering, and SVD. The evaluation shows that SVD performed best for rating prediction, while item-based collaborative filtering provided greater catalogue coverage.

The final prototype demonstrates how these methods can be used to generate personalised recommendations. Further evaluation and improvements to ranking performance are necessary before the system can be considered a fully validated recommendation solution.

## Project Files

- `Dsa4060_Individual_Project_final (1).ipynb` — Jupyter Notebook containing the data preparation, exploratory analysis, recommendation models, evaluation, and interactive prototype.
- `Movies_TV_Recommender_Dataset.csv` — Prepared dataset used by the notebook.

## Running the Project

The notebook was developed for a Google Colab environment.

1. Open the notebook in Google Colab.
2. Upload the prepared `Movies_TV_Recommender_Dataset.csv` file when prompted.
3. Install any required packages that are not already available.
4. Run the notebook cells in order, from data loading through to the final interactive prototype.

**Note:** The notebook expects the prepared CSV file to be available in the Colab session. The original dataset and metadata download steps are also included in the notebook as commented code.

---

**Project:** HiddenGem – Movie and TV Recommendation System  
**Course:** DSA4060 Individual Project  
**Language:** Python
