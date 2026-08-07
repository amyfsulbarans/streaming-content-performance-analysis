# Streaming Content Performance & Audience Insights Analysis

## Project Overview

This project analyzes recent movie data from TMDB to understand how content characteristics are associated with audience reception, popularity, genre performance, and international content trends.

The analysis focuses on movies released between 2021 and 2025 and combines Python-based exploratory data analysis with an interactive Tableau dashboard.

The goal is to translate movie and audience data into actionable insights relevant to content strategy, media analytics, and streaming platforms.

## Business Problem

Streaming and media companies need to understand which content characteristics are associated with stronger audience reception and visibility.

This project explores questions such as:

- Which genres receive the strongest audience ratings?
- How does content popularity relate to audience satisfaction?
- Which original languages show strong audience reception?
- How has genre representation changed between 2021 and 2025?
- Which lower-visibility movies demonstrate strong audience satisfaction?

## Dataset

Source: TMDB Movies Dataset (2021–2025)

The original dataset contains more than 232,000 movie records with information including:

- Movie title
- Release date
- Genre
- Audience rating
- Vote count
- TMDB popularity
- Original language

Because a large portion of the dataset had little or no audience voting activity, the analysis focuses on movies with at least 50 audience votes.

Final analysis subset: **4,605 movies**

This threshold was used to reduce rating noise while retaining enough titles for meaningful comparisons across genres, languages, and release years.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Tableau Public
- Jupyter Notebook

## Analysis Workflow

### 1. Data Cleaning

- Reviewed missing values and duplicates
- Converted release dates to datetime format
- Created release year variables
- Handled missing genre information
- Evaluated audience voting activity
- Applied a minimum threshold of 50 audience votes

### 2. Exploratory Data Analysis

The analysis explored:

- Movie releases by year
- Genre representation
- Average and vote-weighted genre ratings
- TMDB popularity distribution
- Popularity vs. audience rating
- Original-language performance
- English vs. non-English content
- Genre trends from 2021–2025
- Hidden Gem identification

## Key Insights

### Popularity and Audience Satisfaction Are Different

The correlation between TMDB popularity and audience rating was approximately **0.14**, indicating only a weak positive relationship.

High visibility does not necessarily correspond to strong audience satisfaction.

### Animation Shows Strong Audience Reception

Animation achieved the highest vote-weighted genre rating at approximately **7.46**, followed by Music, Family, History, and Documentary.

### International Content Is Competitive

English-language movies represented approximately **56%** of the analysis dataset, while non-English titles represented approximately **44%**.

Among languages represented by at least 25 movies, Japanese-language content achieved the highest vote-weighted audience rating at approximately **7.47**.

Korean, Chinese, Spanish, and Portuguese-language content also demonstrated competitive audience reception.

### Action and Thriller Increased Their Representation

Among movies meeting the audience-voting threshold:

- Thriller increased from approximately **24.1% in 2021 to 34.0% in 2025**
- Action increased from approximately **17.5% to 26.9%**

Drama remained highly represented but declined slightly as a share of analyzed titles.

### Hidden Gems

An exploratory Hidden Gem Score was developed to identify movies combining:

- Strong audience ratings
- Sufficient audience voting activity
- Relatively low TMDB popularity

The ranking uses:

- 50% Audience Rating
- 30% Vote Count
- 20% Lower Popularity

This metric is exploratory and is intended as a content-discovery framework rather than a predictive model.

## Interactive Dashboard

Explore the full interactive Tableau dashboard:

[View the Streaming Content Performance & Audience Insights Dashboard (https://public.tableau.com/views/streamingcontentanalysis/Dashboard1?%3Alanguage=en-US&publish=yes&%3Asid=&%3Aredirect=auth&%3Adisplay_count=n&%3Aorigin=viz_share_link&utm_source=chatgpt.com)

The dashboard includes:

- 4,605 analyzed movies
- Average audience rating
- Total audience votes
- Original-language coverage
- Popularity vs. rating analysis
- Vote-weighted genre performance
- Genre trends
- International content performance
- Hidden Gem discovery

## Business Recommendations

1. Monitor the growing representation of Action and Thriller content and validate these patterns against platform-specific viewing and retention metrics.

2. Explore Animation as a strong audience-reception segment for deeper content-performance analysis.

3. Investigate international content opportunities, particularly in markets showing strong audience reception despite lower representation.

4. Evaluate popularity and audience satisfaction as separate dimensions of content performance.

5. Use discovery frameworks to surface highly rated, lower-visibility titles for potential promotion, recommendation, or catalog resurfacing.

## Limitations

- TMDB popularity and voting activity do not represent streaming views, watch time, completion rates, subscriber acquisition, or revenue.
- More recent movies have had less time to accumulate audience votes.
- The 50-vote threshold is a methodological choice rather than a universal statistical standard.
- Movies may belong to multiple genres.
- Audience voting behavior may vary across languages, countries, genres, and fan communities.
- The Hidden Gem Score uses manually selected weights and is not a statistically optimized predictive model.

## Author

**Amy Sulbaran**

Data Analytics | Media & Content Analytics | Marketing Analytics
