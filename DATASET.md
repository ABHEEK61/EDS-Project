# Dataset documentation

## Source

**IMDb Non-Commercial Datasets**: https://data.imdb.com/non-commercial-datasets/
Raw files downloaded from https://datasets.imdbws.com/ on **29 November 2026**:

| Raw file | Rows | What it contains |
|---|---|---|
| `title.basics.tsv.gz` (~220 MB) | ~13.0 million | Every title on IMDb (movies, TV episodes, shorts, games...) with type, title, adult flag, start year, runtime and up to 3 genres |
| `title.ratings.tsv.gz` (~8 MB) | ~1.74 million | Every rated title's average rating (IMDb's weighted mean of user votes, 1-10) and number of votes |

**Licence:** IMDb allows this data for personal and non-commercial use only.

## Collection process

1. We downloaded both raw files on 29 Nov 2026.
2. We read `title.basics` in chunks of 1 million rows, because the whole file is too big to load comfortably. We kept only rows with `titleType == "movie"` (762,256 titles). Some titles contain stray quote characters, so we read the file with quoting turned off.
3. We inner-joined the movies with `title.ratings` on the IMDb id `tconst`, which gives **352,495 rated feature films**.
4. We renamed the columns and saved the result as `imdb_movies_snapshot.csv` (~20 MB). That file is in this repo.

IMDb updates its files every day, so we froze this snapshot to keep every number in the notebook and the paper reproducible. The code is `build_snapshot()` in Section 1 of the notebook. The raw `title.basics` file (~220 MB) is over GitHub's 100 MB file limit, so it isn't in this repo. If the snapshot can't be found, the notebook downloads the raw files from IMDb again.

## Columns of `imdb_movies_snapshot.csv`

| Column | Type | Meaning |
|---|---|---|
| `tconst` | text | IMDb title id, e.g. `tt0111161` |
| `title` | text | Primary title |
| `is_adult` | 0/1 | 1 if it's an adult title |
| `year` | integer | Release year (IMDb `startYear`) |
| `runtime_min` | integer | Runtime in minutes |
| `genres` | text | Up to 3 genres, comma-separated. IMDb always lists them alphabetically, so the first one is **not** the main genre. |
| `avg_rating` | float | IMDb weighted average user rating, 1-10 |
| `num_votes` | integer | Number of user votes |

Missing values in the snapshot: `year` 32, `runtime_min` 29,623, `genres` 11,490, `title` 2.

## Cleaning applied in the analysis

| Step | Films left |
|---|---|
| Rated feature films in snapshot | 352,495 |
| Remove adult titles | 347,758 |
| Remove rows missing year, runtime or genre | 311,726 |
| Keep release years 1920-2025 | 304,020 |
| Keep runtimes of 40-300 minutes | 303,731 |
| Keep films with at least 100 votes | **143,062** |

Why these filters:
- **2026 releases:** they were still collecting votes on the snapshot date.
- **Runtime:** 40 minutes is IMDb's lower bound for a feature film. The raw data also has art installations listed as films, running up to 51,420 minutes.
- **100-vote minimum:** below 100 votes, ratings get *higher* as the number of votes gets *smaller*: 6.69 on average for films with 5-9 votes, against 5.72 for films with 100-499. These small films seem to be rated mostly by people connected to them. The notebook and paper show that dropping this filter reverses the popularity-rating relationship.
