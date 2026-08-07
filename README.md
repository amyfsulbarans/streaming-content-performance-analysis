# Streaming Content Performance & Audience Insights Analysis

## Project Overview

This project analyzes recent movie data from TMDB to understand how content characteristics are associated with audience reception, popularity, genre performance, and international content trends.

The analysis focuses on movies released between 2021 and 2025 and combines Python-based exploratory data analysis with an interactive Tableau dashboard.

The goal is to translate movie and audience data into actionable insights relevant to content strategy, media analytics, and streaming platforms.

## Project Links

- 📊 [Interactive Tableau Dashboard](https://public.tableau.com/views/streamingcontentanalysis/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
- 📓 [View Python Analysis](Streaming_Content_Performance_Analysis_Amy_Sulbaran.ipynb)

## 📊 Interactive Tableau Dashboard

The dashboard explores:

- Audience reception and popularity
- Vote-weighted genre performance
- Genre trends from 2021–2025
- International content performance
- Hidden Gem discovery

## Dashboard Preview

![Streaming Content Performance & Audience Insights Dashboard](streaming_content_dashboard.png)

### [View the Interactive Tableau Dashboard](https://public.tableau.com/views/streamingcontentanalysis/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
 
 ---

## Business Problem

Streaming and media companies need to understand which content characteristics are associated with stronger audience reception and visibility.

This project explores questions such as:

- Which genres receive the strongest audience ratings?
- How does content popularity relate to audience satisfaction?
- Which original languages show strong audience reception?
- How has genre representation changed between 2021 and 2025?
- Which lower-visibility movies demonstrate strong audience satisfaction?

---

## Dataset

**Source:** TMDB Movies Dataset (2021–2025)

The original dataset contains more than **232,000 movie records**, including:

- Movie title
- Release date
- Genre
- Audience rating
- Vote count
- TMDB popularity
- Original language

During exploratory analysis, I found that a large proportion of titles had little or no audience voting activity.

To reduce rating noise while retaining enough titles for meaningful comparisons, the analysis focuses on movies with at least **50 audience votes**.

### Final Analysis Dataset

**4,605 movies**

The 50-vote threshold is a methodological choice for this case study rather than a universal statistical standard.

---

## 🛠 Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Tableau Public
- Jupyter Notebook

---

## Analysis Workflow

### 1. Data Cleaning

- Reviewed missing values
- Checked duplicate records
- Converted release dates to datetime format
- Created release-year variables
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

---

# Key Insights

## 1. Popularity and Audience Satisfaction Are Different

The correlation between TMDB popularity and audience rating was approximately:

**r = 0.14**

This indicates only a weak positive relationship.

Higher visibility therefore does not necessarily correspond to stronger audience satisfaction.

---

## 2. Animation Shows Strong Audience Reception

Animation achieved the highest vote-weighted genre rating at approximately:

**7.46**

It was followed by:

- Music
- Family
- History
- Documentary

Using vote-weighted ratings helps account for differences in audience voting activity across titles.

---

## 3. International Content Shows Competitive Audience Reception

English-language movies represented approximately:

**56% of the analysis dataset**

while non-English-language titles represented approximately:

**44%**

Among original languages represented by at least 25 analyzed movies, Japanese-language content achieved the highest vote-weighted audience rating:

**Japanese — 7.47**

Other strong-performing languages included:

- Korean — 7.06
- Chinese — 7.05
- Spanish — 6.98
- Portuguese — 6.95
- English — 6.91

These results suggest that several international content segments achieve competitive audience reception despite lower representation.

---

## 4. Action and Thriller Increased Their Representation

Among movies meeting the minimum audience-voting threshold:

**Thriller**

2021: **24.1%**  
2025: **34.0%**

**Action**

2021: **17.5%**  
2025: **26.9%**

Drama remained highly represented throughout the period but decreased slightly as a share of analyzed titles.

These trends describe the composition of movies meeting the analysis threshold and should not be interpreted as changes in total film production or direct audience demand.

---

## 💎 5. Hidden Gems

An exploratory **Hidden Gem Score** was developed to identify movies combining:

- Strong audience ratings
- Sufficient audience voting activity
- Relatively low TMDB popularity

The score combines three normalized components:

- **50% Audience Rating**
- **30% Vote Count**
- **20% Lower Popularity**

Examples surfaced by the analysis include:

- The Way to the Heart
- Morat: Balas Perdidas
- Franco Escamilla: Eavesdropping
- BTS: Permission to Dance on Stage - LA
- Rite Here Rite Now
- The Hand of God

The Hidden Gem Score is an exploratory content-discovery metric rather than a statistically optimized predictive model.

---

# Business Recommendations

### 1. Monitor Action and Thriller content trends

Action and Thriller showed the strongest increases in representation among movies reaching the audience-voting threshold.

Content teams could validate whether similar patterns appear in internal viewing, completion, and retention metrics.

### 2. Explore Animation as a strong audience-reception segment

Animation achieved the strongest vote-weighted genre rating, making it an interesting segment for deeper content-performance analysis.

### 3. Investigate international content opportunities

Several non-English-language markets demonstrated strong audience reception despite lower representation.

Japanese, Korean, Chinese, and Spanish-language content are particularly interesting areas for deeper analysis.

### 4. Evaluate popularity and satisfaction separately

Because popularity and audience ratings showed only a weak relationship, content-performance frameworks should evaluate visibility and audience satisfaction as separate dimensions.

### 5. Surface lower-visibility content

Discovery metrics such as the Hidden Gem Score could help identify well-received but lower-visibility titles for:

- Recommendations
- Promotion
- Catalog resurfacing
- Content discovery

---

# Limitations

This analysis has several important limitations:

- TMDB popularity and voting activity do not represent streaming views, watch time, completion rates, subscriber acquisition, or revenue.
- More recent movies have had less time to accumulate audience votes, creating potential recency bias.
- The 50-vote threshold is a methodological choice rather than a universal statistical standard.
- Movies may belong to multiple genres.
- Audience voting behavior may vary across languages, countries, genres, and fan communities.
- The Hidden Gem Score uses manually selected weights and is not a statistically optimized predictive model.

Therefore, the findings should be interpreted as exploratory content and audience insights rather than causal conclusions.

---

## 📈 Dashboard

Explore the complete interactive visualization on Tableau Public:

### 👉 [View Interactive Tableau Dashboard](https://public.tableau.com/views/streamingcontentanalysis/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

## Author

**Amy Sulbaran**

Data Analytics | Media & Content Analytics | Marketing Analytics
