# Movie Recommender System (work in progress)

A notebook for building a content-based movie recommender on the TMDB 5000 Movies and Credits datasets.

## Current progress

[`Movies_Recommender.ipynb`](Movies_Recommender.ipynb) covers data loading, merging movies with credits, selecting features (genres, overview, cast, crew), and cleaning null and duplicate rows.

**Next steps:** build tag vectors, compute similarity, and add a `recommend()` function.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vj6448403-arch/MY-first-project/blob/main/Movies_Recommender.ipynb)

## Tech stack

Python, NumPy, Pandas

## Run

1. Download the [TMDB 5000 Movie dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) (`tmdb_5000_movies.csv` and `tmdb_5000_credits.csv`).
2. Place them next to the notebook. The notebook expects the `.csv.zip` versions of these files, so adjust the file names in the loading cell if needed.
3. Open the notebook in Colab or Jupyter and run the cells.
