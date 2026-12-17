# \# US Billboard Hot 100 Music Chart Analysis (2000–2023)

## 

## \## Overview of the project

The overarching research question studied: How do artists’ chart recurrence and performance vary over time in the music charts between 2000 and 2023?



This project investigates 3 specific areas of artist trajectory:

(1) How frequently artists appear and return

(2) Whether frequency relates to ranking

(3) Whether artists form distinct chart-performance profiles.

## 

## \## Dataset

This project uses a dataset containing the US Billboard hot 100 chart data from 2000–2023 sourced from Kaggle, provided by the course. The code uses a copy of the original file named `music\_data\_cleaningcopy.csv`. The original source link to the raw data is provided here: **https://www.kaggle.com/datasets/suparnabiswas/billboard-hot-1002000-2023-data-with-features**



The original data, with 3,519 records and 69 columns contained invalid rows, duplicates, sparsely populated audio features and incomplete chart positions. This notebook documents the cleaning and investigation steps. Once clean, the new dataset contains 3,397 records and nine columns. Each record represents an artist chart entry with collaborative credits producing multiple records for a single song. As the charts use an inverse scale, lower ranking number indicates a better chart position.



## \## Methods used

* Exploratory analysis of artist frequency, annual chart activity, rankings and longevity was implemented.
* Song entry classification using song URLs and artist credits.
* K-means clustering was applied to standardised artist-level features: total appearances, active years, average ranking and top-10 rate. Top-10 appearance counts are also calculated for descriptive analysis purposes.
* Kruskal–Wallis and Bonferroni-adjusted Dunn tests are used to describe differences between constructed clusters.
* Random forest regression was used to predict artists' annual average chart rankings based on their previous chart history. Chronological cross validation, historical feature engineering and Sequential Feature Selection (SFS) were used, with performance  comparison of the baseline, all-feature and selected feature models.
* Finally, consecutive-year artist recurrence analysis is done.



## \## Key findings

* Artist appearances are unevenly distributed, with Drake in first place with 70 appearances and runner-up Rihanna having 46 appearances.
* Frequent appearances show only a very weak relationship with better average chart ranking (Spearman rho approximately −0.078).
* Three clusters were selected; the original-feature solution, rather than the log transformed version, achieved a silhouette score of approximately 0.583.
* The three clusters revealed distinct artist profiles, including artists with frequent appearances but moderate rankings, and artists with fewer appearances but stronger chart performance.
* Historical-feature random forest models did not outperform the predictive baseline.
* Across consecutive years, approximately 38.66% of artists returned to the charts, with a fitted increase in recurrence of approximately 0.425 percentage points per year.



The dataset cleaning, clustering, regression and recurrence calculations were checked against the supplied original CSV.



## \## Instructions for how to run

1. Download the GitHub repository.
2. Open uk\_music\_chart\_analysis.ipynb in Google Colab notebook.
3. Set the working directory to the repository's main folder, ensuring the data folder is accessible in the notebook.
4. Install the required packages by running !pip install -r requirements.txt in a notebook cell.

5\. Run all notebook cells in order to reproduce the cleaning, analysis and results.



## \## Limitations

The dataset covers only the US Top 100, not taking into account lower rankings, other countries or variables such as wider engagements and commercial factors. This dataset therefore is not a direct measure of overall listening popularity. The number of artist appearances in the data isn't necessarily the same as the number of individual songs due to how songs are credited. Consecutive-year recurrence excludes returns after longer gaps and only measures year-to-year reappearance. Cluster significance tests describe the features used to construct clusters, not independent validation, so therefore the tests are descriptive. Feature-selection pre-processing may allow some leakage across inner validation folds due to imputation occurring before the sequential feature selector, although outer test data remains separate and viable.



## \## Technology used

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, scikit-posthocs and scikit-learn.

Google Colab is the development environment.



## \## Video walkthrough

**Add the required video walkthrough link here before submission.**

