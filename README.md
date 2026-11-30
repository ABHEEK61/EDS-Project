# What Factors Influence Movie Ratings and Popularity?

## Demo video

[![Watch our project demo video on YouTube](https://img.youtube.com/vi/pNjsFcHnIUE/maxresdefault.jpg)](https://www.youtube.com/watch?v=pNjsFcHnIUE)

**[Watch the demo video on YouTube](https://www.youtube.com/watch?v=pNjsFcHnIUE)**: the problem statement, dataset, methodology, a walkthrough of the notebook, results and key findings.

---

**Essentials of Data Science (CS5113), Final Project, Mahindra University, 2026**
Instructor: Dr. Nidhi Goyal

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1-si9Nv9oTe7c-cBkDaNe3zAk9RV5XtAQ)

| Name | Roll no. |
|---|---|
| Hasini Rajannagari | SE24UMCS068 |
| Abheek Mahankali | SE24UMCS069 |
| Vidip Reddy Kundur | SE24UMCS081 |
| Ashish Reddy Vanteru | SE24UARI197 |

Each member's contribution is described in Section 9 of the notebook.

---

## 1. Project overview

**Research statement:** how a movie's genre, release year, runtime and popularity relate to the rating audiences give it, and whether the same factors explain how popular a movie becomes.

IMDb ratings are one of the main things people check before watching a film, and there are a lot of opinions about them: old films are "better", horror is rated harshly, long films are prestigious. We tested these claims on **143,062 IMDb feature films** (1920-2025, each with at least 100 votes). Our research questions:

- **RQ1.** How do ratings and popularity differ across genres, release years and runtimes?
- **RQ2.** Which of these relationships remain once the other factors are held fixed?
- **RQ3.** How much of a film's rating can these factors predict, and which factor matters most?
- **RQ4.** Do the same factors explain how popular (how many votes) a film becomes?

**Main findings, in short:**
1. **Genre matters most.** Mean ratings range from 4.72 (Horror) to 7.00 (Documentary). Removing genre from the model drops R² from 0.44 to 0.16.
2. **Newer films are rated lower** (−0.11 points per decade, everything else fixed). This is most likely survival bias, not a decline in quality: only the good old films are still being rated.
3. **Longer and more-voted films are rated higher** (+0.11 per 10 minutes, +0.43 per tenfold increase in votes). The effects are curved, not straight lines.
4. **Together the four factors explain about 43% of rating variation** on unseen films (gradient boosting, test R² 0.434, against 0.357 for linear regression).
5. **Sampling choices can flip the conclusions.** Without a minimum-vote filter, the popularity-rating link turns negative. A sample of the 1,000 most-voted films overstates the average rating by 1.5 points.

## 2. Repository structure

```
README.md                                   this file
Movie_Ratings_Popularity_Analysis.ipynb     the complete analysis: cleaning, sampling, EDA,
                                            statistics, models, evaluation, team contributions
imdb_movies_snapshot.csv                    our IMDb data snapshot (352,495 rated feature films)
DATASET.md                                  dataset documentation: source, collection process, columns, cleaning
requirements.txt                            Python libraries needed to run the notebook locally
results/figures/                            every figure produced by the notebook (PNG)
paper/
  Movie_Ratings_EDS_PROJECT_Hasini-Abheek-Vidip-Ashish.pdf   final research paper
  latex/                                    LaTeX source of the paper (main.tex, references.bib, figures)
```

## 3. How to run the code

### On Google Colab (recommended, no setup)
1. Open the notebook in Colab: [Colab link](https://colab.research.google.com/drive/1-si9Nv9oTe7c-cBkDaNe3zAk9RV5XtAQ). You can also open the copy in this repo with **File > Open notebook > GitHub** in Colab.
2. Click **Runtime > Run all**.
3. The notebook reads `imdb_movies_snapshot.csv` directly from this repo:
   `https://raw.githubusercontent.com/ABHEEK61/EDS-Project/main/imdb_movies_snapshot.csv`
   There's nothing to upload or mount. A full run takes about **10-15 minutes** on a free Colab runtime; most of that is the model tuning in Section 6. Figures are saved to `/content/figures/` (see the Files panel).

### Locally
```bash
git clone https://github.com/ABHEEK61/EDS-Project.git
cd EDS-Project
pip install -r requirements.txt
jupyter notebook Movie_Ratings_Popularity_Analysis.ipynb
```
When run from the repo folder, the notebook uses the local CSV and doesn't need internet. It takes about 5 minutes on a laptop.

### Libraries and dependencies
| Library | Used for | Tested version |
|---|---|---|
| Python | | 3.14 (Colab's default also works) |
| pandas, NumPy | loading, cleaning, feature building | 3.1.1, 2.5.5 |
| SciPy | Spearman correlations, Kruskal-Wallis test | 1.18.1 |
| statsmodels | OLS regression with HC3 robust standard errors | 0.15.0 |
| scikit-learn | baselines, linear/ridge/spline models, random forest, gradient boosting, cross-validation, tuning, partial dependence | 1.9.1 |
| matplotlib, seaborn | all figures | 3.11.2, 0.13.2 |

## 4. Dataset

- **Source:** [IMDb Non-Commercial Datasets](https://data.imdb.com/non-commercial-datasets/), files `title.basics.tsv.gz` and `title.ratings.tsv.gz`, downloaded **29 Nov 2026**. For personal and non-commercial use.
- **Collection process:** we read the 13-million-row `title.basics` file in chunks, kept only feature films (`titleType == "movie"`), and joined it with `title.ratings` on the IMDb id. That gives 352,495 rated films, which we froze as `imdb_movies_snapshot.csv` so results stay reproducible; IMDb updates its files daily. The code is `build_snapshot()` in Section 1 of the notebook.
- **Cleaning:** we removed adult titles and rows with missing values, and kept years 1920-2025, runtimes of 40-300 minutes and films with **at least 100 votes**, leaving **143,062 films**.
- **Popularity measure:** number of votes, used as `log10(votes)` because it is extremely skewed: the median is 475 and the maximum 3.27 million.
- **Genres:** IMDb stores up to 3 genres in alphabetical order, so there is no "main" genre. We use one 0/1 column per genre.

Full documentation, including column descriptions and the reasoning behind each filter, is in [DATASET.md](DATASET.md).

## 5. Methodology

| Step | What we did |
|---|---|
| Sampling experiment | Compared simple random, decade-stratified and "top 1,000 by votes" samples against the known population mean |
| Exploratory analysis | Distributions, genre comparison with bootstrap 95% CIs, yearly trends, runtime and votes against rating, genre-by-decade heatmap |
| Statistical tests | Spearman correlations; Kruskal-Wallis on single-genre films (effect size ε²); OLS regression with HC3 robust standard errors |
| Predictive models | Mean baseline, linear regression, ridge + splines, random forest, gradient boosting; 80/20 train-test split, 5-fold CV, randomised hyperparameter search |
| Sanity checks | A deep tree memorises 200 films (train R² = 1.0); the model on shuffled ratings scores R² ≈ 0, so there is no leakage |
| Factor importance | Feature-group ablation (drop one group / use one group alone) and grouped permutation importance |
| Effect shapes | Partial dependence plots |
| Error analysis | Errors by rating band and genre; the biggest misses among well-known films |
| Second task | Predicting popularity (log votes) from genre, year and runtime, with and without rating |
| Robustness | Re-ran correlations and models at vote thresholds of 10, 100, 1,000 and 10,000 |

## 6. Results and analysis

### Ratings by genre (RQ1)
![Ratings and popularity by genre](results/figures/fig_genres.png)

Factual and dramatic genres are rated highest (Documentary 7.00, Biography 6.76, History 6.63). Genre entertainment is rated lowest (Horror 4.72, Sci-Fi 4.98, Thriller 5.35). Popularity follows a different order. Documentaries are the best rated but the least voted (median 282 votes), while Film-Noir is both highly rated and the most voted (median 1,220).

### Release year, runtime and popularity (RQ1)
![Trends by release year](results/figures/fig_years.png)

The mean rating falls from 6.51 in the 1920s to 5.76 in the 2020s, while the number of rated films per year grows from under 100 to about 5,000.

![Runtime and votes against rating](results/figures/fig_runtime_votes.png)

The rating is lowest around 85 minutes and rises for longer films, to about 7 for films over 3 hours. After a small dip at 100-200 votes, the rating rises steadily with the number of votes.

![Genre by decade heatmap](results/figures/fig_genre_decade.png)

Almost every genre declines over time, and Horror falls hardest: 6.69 in the 1920s, 4.44 in the 2010s.

### Statistical tests (RQ2)
| Test | Result |
|---|---|
| Spearman ρ (rating, runtime) | 0.214 |
| Spearman ρ (rating, log votes) | 0.180 |
| Spearman ρ (rating, release year) | −0.113 |
| Kruskal-Wallis across genres (single-genre films, n = 46,195) | H = 14,461, p < 10⁻³⁰⁰, **ε² = 0.31** (large effect) |
| OLS (all factors together), R² = 0.363 | −0.110 per decade, +0.108 per 10 min, +0.433 per 10× votes |

![OLS genre effects](results/figures/fig_ols_genres.png)

With year, runtime and votes held fixed, a Documentary tag adds +1.47 points, Animation +0.77 and Drama +0.37, while Horror costs −0.92 and Sci-Fi −0.53.

### Predicting ratings, compared with baselines (RQ3)
| Model | CV RMSE | CV R² | Train R² | Test RMSE | Test R² |
|---|---|---|---|---|---|
| Mean baseline | 1.263 | 0.000 | 0.000 | 1.263 | 0.000 |
| Linear regression | 1.007 | 0.364 | 0.365 | 1.012 | 0.357 |
| Ridge + splines | 0.992 | 0.384 | 0.384 | | |
| Random forest | 0.952 | 0.433 | 0.538 | | |
| Gradient boosting (default) | 0.950 | 0.434 | 0.454 | | |
| **Gradient boosting (tuned)** | 0.947* | | | **0.950** | **0.434** |

\*3-fold CV during the hyperparameter search. The tuned model's test MAE is 0.707. The test set was used only once, for the final rows.

**Observations:**
- Every model beats the mean baseline.
- Splines help a little, which means the effects are curved.
- The tree models are clearly best, which points to interactions between factors, e.g. genre × decade.
- The random forest overfits more than gradient boosting (train R² 0.54 against 0.45) at the same validation score.
- Test results match the cross-validation results almost exactly.

### Which factor matters most?
| Feature group | CV R² without it | CV R² with only it | Permutation drop in test R² |
|---|---|---|---|
| All features | 0.438 | | |
| **Genre** | **0.155** | **0.265** | **0.541** |
| Popularity (votes) | 0.371 | 0.054 | 0.178 |
| Release year | 0.377 | 0.020 | 0.164 |
| Runtime | 0.395 | 0.065 | 0.121 |

Genre dominates on every measure. The other three each add 0.04-0.07 of R² and matter mostly in combination.

### Shape of the effects
![Partial dependence for rating](results/figures/fig_pdp_rating.png)

The predicted rating falls from 6.57 (1940 release) to 5.60 (2020). Runtime has a U-shape, with its minimum around 80 minutes. Each tenfold increase in votes adds about half a point.

### Error analysis
![Predicted vs actual](results/figures/fig_pred_vs_actual.png)

The model pulls predictions toward the middle. Films rated 5-7 are predicted well (MAE about 0.5). Films rated 4 or below are over-predicted by 1.56 points, and films above 8 are under-predicted by 1.66. Many of the biggest misses among well-known films are Indian releases, in both directions. We think this reflects polarised voting that our features can't see, so country or language would be the most useful feature to add next.

### Predicting popularity (RQ4)
| Model | CV R² | Test RMSE | Test R² |
|---|---|---|---|
| Mean baseline | 0.000 | 0.744 | 0.000 |
| Linear regression | 0.154 | 0.683 | 0.158 |
| Gradient boosting (genre, year, runtime) | 0.234 | 0.648 | 0.241 |
| Gradient boosting + rating | 0.338 | 0.599 | 0.351 |

![Partial dependence for popularity](results/figures/fig_pdp_popularity.png)

Popularity is harder to predict than rating. Rating matters for popularity mostly above about 6: predicted votes almost triple between ratings of 6.5 and 8.

### Robustness: does the 100-vote cut-off matter?
| Min. votes | Films | Mean rating | ρ(rating, year) | ρ(rating, runtime) | ρ(rating, votes) | CV R² |
|---|---|---|---|---|---|---|
| 10 | 290,164 | 6.11 | 0.047 | 0.049 | **−0.115** | 0.337 |
| 100 | 143,062 | 5.90 | −0.113 | 0.214 | 0.180 | 0.433 |
| 1,000 | 48,505 | 6.23 | −0.166 | 0.283 | 0.213 | 0.443 |
| 10,000 | 12,530 | 6.58 | −0.242 | 0.322 | 0.196 | 0.448 |

Results are stable from 100 votes upward. With 10 votes, the popularity-rating relationship flips sign.

![Sampling experiment](results/figures/fig_sampling.png)

Random and decade-stratified samples of 1,000 films both estimate the true mean (5.90) well; their standard errors are 0.040 and 0.039. The 1,000 most-voted films average **7.37**, which is 1.47 points too high.

## 7. Research paper

The final report: [paper/Movie_Ratings_EDS_PROJECT_Hasini-Abheek-Vidip-Ashish.pdf](paper/Movie_Ratings_EDS_PROJECT_Hasini-Abheek-Vidip-Ashish.pdf), 10 pages in a two-column conference format. It has the sections from the course template: Abstract, Introduction, Prior Related Work, Dataset, Methodology, Experiments, Results, Analysis and Conclusion, and Demo and System. The LaTeX source is in [paper/latex/](paper/latex/).

## 8. Limitations

- **Votes as popularity:** the number of votes builds up over time, and it measures engagement on one website, not ticket sales or streams.
- **Who votes:** IMDb voters choose to rate, so the results describe IMDb ratings, not all audiences.
- **No causal claims:** the analysis is correlational, especially between popularity and rating.
- **Missing features:** genres are coarse, and country, language, budget, cast and director are not included.
- **One date:** this is a single snapshot, and opinions about films keep changing for decades.

## 9. References

- IMDb Non-Commercial Datasets. https://data.imdb.com/non-commercial-datasets/
- Ramos, Calvão & Anteneodo (2015). Statistical patterns in movie rating behavior. *PLoS ONE* 10(8).
- Wasserman et al. (2015). Correlations between user voting data, budget, and box office for films in the Internet Movie Database. *JASIST* 66(4).
- Koh, Hu & Clemons (2010). Do online reviews reflect a product's true perceived quality? *Electronic Commerce Research and Applications* 9(5).
- Amendola, Marra & Quartin (2015). The evolving perception of controversial movies. *Palgrave Communications* 1.
- Hsu, Shen & Xie (2014). Predicting movies user ratings with IMDb attributes. *RSKT 2014*, LNCS 8818.
- Kruskal & Wallis (1952). Use of ranks in one-criterion variance analysis. *JASA* 47(260).
- Breiman (2001). Random forests. *Machine Learning* 45(1).
- Friedman (2001). Greedy function approximation: a gradient boosting machine. *Annals of Statistics* 29(5).
- Pedregosa et al. (2011). Scikit-learn: Machine learning in Python. *JMLR* 12.

The paper's reference list has all 25 references.

## Acknowledgments

We thank Dr. Nidhi Goyal for guidance throughout the Essentials of Data Science (CS5113) course at Mahindra University.
