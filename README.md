# NFL Big Data Bowl – DDAM Project (Group 5)

Group project for the course Distributed Data Analysis and Mining (MSc in Data Science and Business Informatics, A.Y. 2026/2027).

## Introduction

This project analyses the NFL Big Data Bowl dataset with PySpark. The data describe the 2023, 2024 and 2025 NFL seasons from three points of view: the position of the players on the field, recorded ten times per second during each play; the context and outcome of every play; and the athletic tests that players took at the Scouting Combine before being drafted.

We focused on the passing game. We studied how the defense influences the receivers and the quarterback, whether the athletic results of the Combine are reflected in the games, and what the movement of receivers can tell us about a pass. To do this we answered three analytical questions and two machine learning questions.

## Research questions

Analytical questions:

- A1 – Separation and coverage. Against which defensive coverages do receivers get more separation from the nearest defender at the moment of the throw? Is more separation linked to more completed passes and more yards after the catch?
- A2 – Pressure and sacks. When a defender blitzes or gets off the line quickly after the snap, how often does the play end in a sack, and how do the expected points of the offense change, in the same down and distance situation?
- A3 – From the Combine to the game. Do players who are faster at the Combine (40-yard dash and 10-yard split) also perform better in games? We look at separation for receivers, and at get-off time and pressure on the quarterback for defensive linemen.

Machine learning questions:

- M1 – Receiver movement (unsupervised). Do receivers repeat the same short movement patterns after the snap, and can these patterns be used to group their trajectories into recognisable movement types?
- M2 – Pass completion (supervised). Can we predict whether a pass will be completed using only the information available when the quarterback throws the ball?

## Data

The dataset comes from the NFL Big Data Bowl on Kaggle. It follows 510 players drafted between 2023 and 2025 and is made of nine tables (about 2.3 GB):

| Table | Content | Rows |
|---|---|---|
| game_tracking 2023–2025 | position, speed and direction of each player, 10 times per second | 22.65 M |
| player_play | one row per player in each play: context, outcome, separation, pressure | 314,197 |
| games | one row per game | 1,002 |
| players | player information | 510 |
| combine_results | Combine test results | 510 |
| combine_tracking | tracking of the Combine drills | 463,189 |
| player_career_successes | career totals | 510 |

## What we did

Data understanding. Each table was explored in its own notebook: what one row represents, missing values, distributions and links with the other tables.

Data preparation. The tracking data were converted to Parquet partitioned by season. We removed the trajectories that could not be linked to a play or that contained impossible values, flagged the frames outside the field, and built one time-ordered sequence for each player in each play, with all plays oriented in the same direction and time measured from the snap.

Analytical questions. We used aggregations by coverage (A1), comparisons between plays with the same down and distance (A2) and rank correlations between Combine times and in-game measures (A3).

Clustering (M1). We searched for one-second movement patterns (motifs) in the receiver trajectories with the matrix profile. Each trajectory was then described by how similar it is to each pattern, and the trajectories were grouped with K-Means and Bisecting K-Means.

Classification (M2). We compared Gradient-Boosted Trees and logistic regression on two versions of the data, with and without features computed from the tracking, using a temporal train/test split.

## Main results

- A1: receivers get about twice as much separation against zone coverages as against man coverages (median 3.1 vs 1.5 yards) and complete more passes, but yards after the catch and expected points change little.
- A2: a blitz is associated with 2.1 percentage points more sacks and a fast get-off with 1.1 points more, with no clear change in expected points.
- A3: Combine speed is reflected in games mainly for interior linemen; for receivers and edge rushers the relation is weak.
- M1: the patterns appear in 85.5% of the 46,073 trajectories and lead to five movement types: short routes, outward movements, deep vertical routes, inside cuts and deep inward routes.
- M2: the best model reaches a ROC-AUC of 0.75 on the test set, against 0.50 for the baseline. Separation and route are the most important features, and the tracking features add little.

## Repository structure

```
data/
├── raw/          original CSV files (Git LFS)
└── processed/    cleaned tracking data in Parquet, created by the 02 notebooks
notebooks/
├── 01_data_understanding/    one notebook per table
├── 02_data_preparation/      tracking cleaning and sequences
├── 03_analytic_questions/    A1, A2, A3
├── 04_unsupervised_question.ipynb    M1
└── 05_supervised_question.ipynb      M2
archive/          old drafts, not part of the pipeline
```

## How to run

Requirements: Python 3.13, Java 17, PySpark 4.2, pandas, numpy, pyarrow, matplotlib, seaborn, scipy, stumpy, Jupyter.

```bash
git lfs install
git clone https://github.com/alessialaconca/nfl_project_ddam.git
cd nfl_project_ddam
git lfs pull
conda create -n ddam -c conda-forge python=3.13 openjdk=17 pyspark=4.2 pandas numpy pyarrow matplotlib seaborn scipy stumpy jupyter
conda activate ddam
```

The processed files are already included in `data/processed/`, so the analysis notebooks (03, 04, 05) can be run directly. To rebuild them from the raw data, run `02a`, `02b` and `02c` in this order (02b overwrites the output of 02a).

## Authors

Elena Fuschi, Sara Biavasco, Alessia La Conca
