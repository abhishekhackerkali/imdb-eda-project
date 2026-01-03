# IMDB Dataset - Analysis Report

**Generated automatically**: Basic preprocessing, EDA, and visualizations.

## 1. Dataset overview

- Source file: `movie_metadata.csv`

- Rows (original file): 5043  After duplicate removal: 4998


### Columns (first 30)

- color

- director_name

- num_critic_for_reviews

- duration

- director_facebook_likes

- actor_3_facebook_likes

- actor_2_name

- actor_1_facebook_likes

- gross

- genres

- actor_1_name

- movie_title

- num_voted_users

- cast_total_facebook_likes

- actor_3_name

- facenumber_in_poster

- plot_keywords

- movie_imdb_link

- num_user_for_reviews

- language

- country

- content_rating

- budget

- title_year

- actor_2_facebook_likes

- imdb_score

- aspect_ratio

- movie_facebook_likes

- imdb_score_filled


## 2. Preprocessing steps

- Dropped duplicates.


### Missing values (top 10)

- gross: 874

- budget: 487

- aspect_ratio: 327

- content_rating: 301

- plot_keywords: 152

- title_year: 107

- director_name: 103

- director_facebook_likes: 103

- num_critic_for_reviews: 49

- actor_3_name: 23


## 3. Exploratory Data Analysis (key findings)

- Rating column found: `imdb_score`. Mean: 6.441 (filled for analysis), Missing: 0.

  - Histogram of ratings saved as `imdb_report_outputs/hist_ratings.png`

- Movies per year plotted (saved as `imdb_report_outputs/movies_per_year.png`).

  - Year with most movies in dataset: 2009 (258 movies).

- Top genres saved as `imdb_report_outputs/top_genres.png`. Most common: Drama (2571).

- Top directors chart saved as `imdb_report_outputs/top_directors.png`.

- Correlation matrix saved as `imdb_report_outputs/corr_matrix.png`.


## 4. Summary statistics (numeric columns)

Here are summary statistics for numeric columns:


|                           |   count |            mean |              std |     min |          median |              max |
|:--------------------------|--------:|----------------:|-----------------:|--------:|----------------:|-----------------:|
| num_critic_for_reviews    |    4949 |   139.89        |    121.478       |    1    |   110           |    813           |
| duration                  |    4983 |   107.213       |     25.2488      |    7    |   103           |    511           |
| director_facebook_likes   |    4895 |   688.679       |   2821.65        |    0    |    49           |  23000           |
| actor_3_facebook_likes    |    4975 |   639.901       |   1643.3         |    0    |   369           |  23000           |
| actor_1_facebook_likes    |    4991 |  6556.94        |  15061.6         |    0    |   984           | 640000           |
| gross                     |    4124 |     4.83256e+07 |      6.79648e+07 |  162    |     2.54457e+07 |      7.60506e+08 |
| num_voted_users           |    4998 | 83470.2         | 138087           |    5    | 34260.5         |      1.68976e+06 |
| cast_total_facebook_likes |    4998 |  9676.94        |  18165.4         |    0    |  3085.5         | 656730           |
| facenumber_in_poster      |    4985 |     1.36891     |      2.01462     |    0    |     1           |     43           |
| num_user_for_reviews      |    4977 |   272.015       |    377.776       |    1    |   156           |   5060           |
| budget                    |    4511 |     3.97479e+07 |      2.06969e+08 |  218    |     2e+07       |      1.22155e+10 |
| title_year                |    4891 |  2002.47        |     12.4752      | 1916    |  2005           |   2016           |
| actor_2_facebook_likes    |    4985 |  1643           |   4030.93        |    0    |   595           | 137000           |
| imdb_score                |    4998 |     6.44106     |      1.12411     |    1.6  |     6.6         |      9.5         |
| aspect_ratio              |    4671 |     2.22142     |      1.39118     |    1.18 |     2.35        |     16           |
| movie_facebook_likes      |    4998 |  7487.43        |  19290.7         |    0    |   162.5         | 349000           |
| imdb_score_filled         |    4998 |     6.44106     |      1.12411     |    1.6  |     6.6         |      9.5         |


## 5. Key insights & next steps

- Basic cleaning performed: duplicates removed and ratings filled for analysis if present.

- Explore rating vs budget/gross and rating distribution by genre.

- Genre breakdown is available; consider per-genre rating statistics.

- Next steps: deeper EDA, feature engineering, and (optionally) predictive modeling.
