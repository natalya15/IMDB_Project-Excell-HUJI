# IMDB Data Analysis Project

A concise, project created during the Data Analyst course. This repository contains an exploratory data analysis (EDA) and basic modeling on an IMDB dataset, demonstrating data wrangling, visualization, and actionable insights to showcase analytics skills for prospective employers.
<img src="ChatGPT Image Jun 4, 2026, 12_15_24 PM.png" alt="Project preview" width="600" />

## Table of Contents
- Project Overview
- Key Objectives
- Methods
- Data Filtering
- Results
- Key Findings
- Files in this repository


---

## Project Overview
This project analyzes IMDB movie data to reveal trends in ratings, revenue, genres, and other factors influencing movie success. The goal is to demonstrate end-to-end data analysis skills, from cleaning and EDA to simple modeling and interpretation.

## Key Objectives
- Clean and preprocess the IMDB dataset.
- Perform exploratory data analysis to identify patterns and relationships.
- Build simple models (e.g., linear regression, classification) to explore predictive factors.
- Present clear visualizations and concise business-focused findings.


## Methods / Tools
- Tools used: Microsoft Excel 
- Analysis techniques: data cleaning with Excel formulas, pivot tables, and built-in charting


## Data Filtering
To keep the analysis focused and statistically meaningful, the dataset was filtered to a smaller but higher-quality subset. The filtering criteria were:

- **Country: USA** - Most films in the original dataset were produced in the United States, making it the most coherent market for analysis.

<img src="image-2.png" alt="Country distribution chart" width="600" />

- **Language: English** - English-language films were prioritized to reduce variability caused by language differences.
- **Release Years: 2005-2015** - This period provided a larger and more reliable sample of movies for robust analysis. It also aligns with the years when IMDb was already well established, and later years overlap with the rise of Facebook engagement metrics.
<img src="image-5.png" alt="Release years chart" width="600" />

- **Genre Sample Size >= 100** - Only genres with at least 100 films were included to ensure representative and statistically meaningful comparisons.

<img src="image-4.png" alt="Genre sample size chart" width="600" />

Selected data: 1338 movies

<img src="image-6.png" alt="Selected data chart" width="600" />

This filtering process improved data consistency and made category-level comparisons more reliable.



## Results

### Genre Selection: ROI, Budget Efficiency, and Risk Considerations
- Comedy is the most reliable option for a risk-averse investor: it combines a solid median ROI of 22%, a moderate $20M budget, and the largest sample size (399).
- Horror has the highest median ROI at 162%, but the result may be inflated by outliers and a smaller sample.
- Adventure, Biography, and Drama offer mid-range returns, while Action is the weakest option because of negative ROI and high budgets.

<img src="image-7.png" alt="ROI vs budget chart" width="600" />

### Risk Assessment: Mean and Variability of ROI by Genre
- Comedy combines strong average ROI with lower variability than most genres.
- Drama and Biography can produce high returns, but their results are more volatile.
- Median ROI is the best comparison metric because it reflects typical performance and reduces the effect of outliers.

<img src="image-8.png" alt="ROI risk chart" width="600" />

### MPAA Rating Analysis and Target Audience
- G-rated Comedy films deliver the strongest ROI.
- PG and PG-13 comedies need higher budgets, while R-rated comedies perform the weakest.
- Rating clearly affects financial outcomes within Comedy.

<img src="image-9.png" alt="MPAA rating chart" width="600" />

### Audience Engagement and Popularity Metrics
- IMDb score has only a weak positive relationship with gross revenue ($R^2 = 0.0536$ for movies with more than 200 reviews).

<img src="image-10.png" alt="IMDb score revenue chart" width="600" />

- Joseph Gordon-Levitt appears in stronger-performing Comedy titles, but the sample is limited.
- Facebook likes are too sparse to serve as a standalone performance indicator and should be treated as a supportive signal.





## Summary
- This project uses Excel-based analysis to support investment decisions for a risk-averse investor with a limited budget, focused on mid-range productions with strong ROI.
- The strongest and most reliable opportunities are in U.S.-produced, English-language films, where the sample size is sufficient for more consistent analysis.
- Comedy is the best overall genre choice because it combines moderate budgets with relatively strong and stable profitability.
- Medium- and long-duration films perform better than shorter films, and family-oriented ratings such as G, PG, and PG-13 align better with stronger returns.
- IMDb scores and Facebook likes are supportive indicators, but they should not drive decisions on their own; star power, such as Joseph Gordon-Levitt in Comedy titles, can help refine selection when interpreted cautiously.


## Files in this repository
- `Excell project .xlsx` — main Excel workbook containing raw data, cleaning steps, and charts
- `Presentation.pptx` — presentation 
- `Report_team 1.docx` — written report and supporting documentation





---



