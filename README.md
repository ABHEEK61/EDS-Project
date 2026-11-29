# What Factors Influence Movie Ratings and Popularity?

Essentials of Data Science (CS5113) final project, Mahindra University, 2026.

| Name | Roll no. |
|---|---|
| Hasini Rajannagari | SE24UMCS068 |
| Abheek Mahankali | SE24UMCS069 |
| Vidip Reddy Kundur | SE24UMCS081 |
| Ashish Reddy Vanteru | SE24UARI197 |

We look at how a movie's genre, release year, runtime and popularity relate to the rating audiences give it on IMDb. The data is 143,062 feature films (1920-2025, at least 100 votes each).

## Files

| File | What it is |
|---|---|
| `Movie_Ratings_Popularity_Analysis.ipynb` | The full analysis: cleaning, sampling, EDA, statistical tests, models, ablations, error analysis and team contributions |
| `imdb_movies_snapshot.csv` | Our frozen IMDb snapshot (352,495 rated feature films, downloaded 29 Nov 2026). The notebook reads this file straight from this repo. |

## Running it on Colab

1. Open the notebook in Colab, either with **File > Open notebook > GitHub** in Colab, or at `https://colab.research.google.com/github/<username>/<repo>/blob/main/Movie_Ratings_Popularity_Analysis.ipynb`.
2. In Section 0, make sure `GITHUB_REPO` is set to this repo (`"username/repo-name"`).
3. Choose **Runtime > Run all**. It takes about 10-15 minutes on a free runtime.

## Data source and licence

IMDb Non-Commercial Datasets (https://data.imdb.com/non-commercial-datasets/): `title.basics.tsv.gz` joined with `title.ratings.tsv.gz`, keeping only feature films. The data is for personal and non-commercial use only.

| Column | Meaning |
|---|---|
| `tconst` | IMDb title id |
| `title` | Primary title |
| `is_adult` | 1 if it's an adult title |
| `year` | Release year |
| `runtime_min` | Runtime in minutes |
| `genres` | Up to 3 genres, comma-separated (IMDb lists them alphabetically) |
| `avg_rating` | IMDb weighted average user rating, 1-10 |
| `num_votes` | Number of user votes |
