# movietweetings-recommender

Comparing recommender models on MovieTweetings: popularity, content-based, kNN, ALS, BPR, WARP and factorization machines, with bootstrap tests.

Every model runs on the same data, the same time-based split and the same 4,002 test users, so the numbers are directly comparable. The notebooks and the report are in Turkish.

> **Credit:** This is my term project for the *Recommender Systems Algorithms* course (Öneri Sistemleri Algoritmaları, Fall 2026) at Istanbul Ticaret University, taught by **Dr. Kübra Karacan Uyar**. The week 2–7 notebooks are based on her course notebooks, adapted to MovieTweetings and shared here with her permission.

## Results

Top-10 recommendations. Coverage is the share of the 7,736 films that gets recommended to at least one user.

| Model | Precision@10 | Recall@10 | Coverage | Notebook |
|---|---:|---:|---:|---|
| Random | 0.0021 | 0.0015 | 99.50% | hafta2 |
| Content-based (TF-IDF genres) | 0.0032 | 0.0016 | 48.47% | hafta3 |
| Factorization machine, rating loss | 0.0064 | 0.0039 | 8.05% | hafta7 |
| Popularity | 0.0094 | 0.0046 | 1.00% | hafta2 |
| Explicit ALS, with biases | 0.0130 | 0.0089 | 2.87% | hafta5 |
| Item-item kNN | 0.0136 | 0.0077 | 12.59% | hafta4 |
| Factorization machine, BPR loss | 0.0161 | 0.0094 | 12.11% | hafta7 |
| User-user kNN | 0.0164 | 0.0113 | 15.29% | hafta4 |
| BPR | 0.0171 | 0.0103 | 18.92% | hafta6, hafta7 |
| **WARP (my pick)** | **0.0190** | **0.0118** | **32.76%** | hafta6 |
| Shrunk mean rating | 0.0196 | 0.0150 | 0.40% | hafta2 |
| Implicit ALS | 0.0200 | 0.0128 | 12.82% | hafta6 |
| *Bonus: popularity over the last 30 days* | *0.0526* | *0.0335* | *0.41%* | bonus |

The full table, with training times and skipped models, is in the [report](report/donem-projesi-raporu.pdf).

## What I found

- **The top three are tied.** In a paired bootstrap over users, the 95% intervals between implicit ALS, shrunk mean and WARP all include zero. I picked WARP because it covers 2.6 times more of the catalog than implicit ALS.
- **Predicting ratings is not ranking.** The same factorization machine scores 0.0064 when trained on ratings. With ids only and a ranking loss (BPR), it scores 0.0161.
- **One film carries the shrunk mean.** 38% of its hits come from *Avengers: Infinity War*. Without that film, its precision falls to 0.0134.
- **Time matters more than the model.** 48.1% of test interactions are on films that never appear in training. Counting popularity over the last 30 days, a window chosen on validation data, beats every personalized model here.

## Setup

- **Data:** [MovieTweetings](https://github.com/sidooms/MovieTweetings) (latest). The notebooks download it themselves; it is not stored in this repo.
- **Filter:** 10-core, which leaves 719,016 ratings, 14,835 users and 7,736 films.
- **Split:** by time, the last 20% is the test set.
- **Seed:** 42.

## Run it

Open a notebook in Google Colab and choose *Runtime → Run all*. Each one is independent.

| Notebook | Topic |
|---|---|
| [hafta2](notebooks/hafta2.ipynb) | Exploration, split, non-personalized models |
| [hafta3](notebooks/hafta3.ipynb) | Content-based filtering |
| [hafta4](notebooks/hafta4.ipynb) | User-user and item-item kNN |
| [hafta5](notebooks/hafta5.ipynb) | Matrix factorization with ALS |
| [hafta6](notebooks/hafta6.ipynb) | Implicit ALS, BPR, WARP |
| [hafta7](notebooks/hafta7.ipynb) | Factorization machines (about an hour in Colab) |
| [bonus](notebooks/bonus.ipynb) | Bootstrap tests and the effect of time |

The models are written with numpy, scipy and pandas, without a recommender library. The "latest" dataset can change, so new runs may give slightly different numbers.

## AI use

I used Anthropic's Claude to adapt the week 3, 6 and 7 notebooks to this dataset, write the bonus analysis code, and draft the report and this README. I ran every notebook myself in Colab. The report has the full statement.
