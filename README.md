

# Movie Recommendation System

## Overview

This project implements a **Movie Recommendation System** using the **MovieLens 100K dataset**.
Three collaborative filtering approaches are explored:

1. **User-Based Collaborative Filtering (User-CF)** — recommends movies based on ratings from similar users.
2. **Item-Based Collaborative Filtering (Item-CF)** — recommends movies similar to those a user has already liked.
3. **Matrix Factorization (SVD)** — predicts ratings by factorizing the user–item interaction matrix.

The system is evaluated using **Precision\@10**, **Recall\@10**, and **F1\@10** to measure recommendation quality.

---

## Dataset

The project uses the **MovieLens 100K dataset** (`ml-100k`), which contains:

* **100,000 ratings** from **943 users** on **1,682 movies**
* Ratings are integers from **1 (lowest)** to **5 (highest)**.
* Two main files are used:

  * `u.data` — contains `user_id`, `movie_id`, `rating`, and `timestamp`.
  * `u.item` — contains `movie_id`, `title`, and additional metadata.

Dataset source: [MovieLens 100K](https://grouplens.org/datasets/movielens/100k/)


## Methods Implemented

### 1. User-Based Collaborative Filtering

* **Idea:** Find users who have similar rating patterns and recommend items they liked but the target user hasn’t seen.
* **Similarity metric:** Cosine similarity on **mean-centered ratings** to remove user bias.
* **Steps:**

  1. Pivot ratings into a user–item matrix.
  2. Mean-center ratings per user.
  3. Compute cosine similarity between users.
  4. Aggregate top-K neighbor ratings to predict missing values.

### 2. Item-Based Collaborative Filtering

* **Idea:** Recommend items similar to those the user liked in the past.
* **Similarity metric:** Cosine similarity on the item–item matrix.
* **Steps:**

  1. Fill missing ratings with zeros.
  2. Compute cosine similarity between items.
  3. For each user, combine ratings from similar items they’ve already rated.

### 3. Matrix Factorization (SVD)

* **Idea:** Decompose the user–item matrix into latent factors representing user preferences and item attributes.
* **Steps:**

  1. Mean-center the user–item matrix.
  2. Apply **Truncated SVD** to get `U` and `VT`.
  3. Reconstruct the predicted ratings matrix.
  4. Recommend top-N items with the highest predicted ratings for each user.

---

## Evaluation Metrics

We use **Precision\@10**, **Recall\@10**, and **F1\@10**:

* **Precision\@10** = fraction of recommended items in the top 10 that are relevant.
* **Recall\@10** = fraction of relevant items retrieved in the top 10 recommendations.
* **F1\@10** = harmonic mean of Precision\@10 and Recall\@10.

Evaluation is done by:

1. Splitting ratings into **80% train** and **20% test**.
2. Hiding test set items from training.
3. Comparing recommendations against hidden items.

---



## Outputs

* **Plots**:

  * Distribution of ratings (`outputs/Distribution of Movie Ratings.png`)
  * Number of ratings per user (`outputs/Ratings per User.png`)
* **Console logs**: Precision, Recall, and F1 scores for different K values.

---

## Possible Improvements

* Use **Pearson correlation** instead of cosine similarity for User-CF to better capture rating patterns.
* Implement **shrinkage** in similarity computation to avoid overestimating similarity from small overlaps.
* Tune hyperparameters:

  * Number of neighbors (K)
  * Number of latent factors in SVD
* Try more advanced models like **SVD++** or **Neural Collaborative Filtering**.
* Incorporate implicit feedback and time-based weighting.

---


