# Netflix EDA Analysis

##  Problem Statement

This project performs Exploratory Data Analysis (EDA) on Netflix content to understand content distribution, country-wise contribution, maturity levels, and production trends over time. The objective is to uncover patterns in how movies and TV shows vary across regions, identify dominant contributors, and analyze how content characteristics such as maturity and growth have evolved.

---

##  Dataset

The dataset used in this project is sourced from Kaggle:  
https://www.kaggle.com/datasets/shivamb/netflix-shows

### Dataset Description:
- Contains information about movies and TV shows available on Netflix  
- Includes attributes such as:
  - `type` (Movie / TV Show)
  - `title`
  - `director`
  - `cast`
  - `country`
  - `date_added`
  - `release_year`
  - `rating`
  - `duration`
  - `listed_in` (genre)
  - `description`

### Key Characteristics:
- Mix of categorical and textual data  
- Contains missing values in columns like `director`, `country`, and `cast`  
- Some columns contain multiple values (e.g., country, genre, cast)  
- Suitable for EDA, data cleaning, and transformation tasks  

---

##  Key Insights

1. Movies dominate the dataset, accounting for approximately 69% of total content, indicating a strong preference for film content over TV shows.

2. The number of movie titles per director is higher than for TV shows, suggesting greater production volume in films compared to series.

3. The United States is the leading contributor, accounting for ~35% of movies and ~30% of TV shows, highlighting its dominant role in content production.

4. India is the second-largest contributor in movies (~12%) but has relatively low representation in TV shows.

5. Mature content constitutes a significant portion of both movies (~46%) and TV shows (~42%), indicating a strong presence of adult-oriented content across formats.

6. Countries such as Spain and Colombia exhibit a high proportion of mature content (~70%), whereas countries like China show significantly lower levels (~10%).

7. Between 2010 and 2020, the United States produced the highest number of movies (~350), followed by India, reflecting strong production growth during this period.

---

##  Visualizations

![netflix-eda-analysis](images/movie_release_over_time.png)
![netflix-eda-analysis](images/top_countries_mature_content.png)
![netflix-eda-analysis](images/total_content_release_by_year.png)

---

##  Conclusion

The analysis reveals that movies dominate the Netflix dataset, comprising nearly 69% of all content, indicating a strong platform preference toward films over TV shows. The United States emerges as the leading content producer, contributing the highest share in both movies and TV shows, followed by India, which shows strong presence in movies but limited representation in TV content.

Mature content forms a significant portion of the dataset, with both movies and TV shows containing over 40% adult-oriented content. However, notable variation exists across countries, with nations like Spain and Colombia producing a high proportion of mature content, while countries such as China contribute significantly less.

Additionally, content production has seen substantial growth over time, particularly between 2010 and 2020, where the United States led in movie production, followed by India. Overall, the findings highlight clear patterns in content dominance, regional specialization, and evolving production trends across the global entertainment landscape.

---

##  Tools Used

- Python  
- Pandas  
- Matplotlib / Seaborn  
- Jupyter Notebook  

