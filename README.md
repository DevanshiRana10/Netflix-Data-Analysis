# Netflix Data Analysis Using Python

## Project Overview

This project focuses on analysing the Netflix titles dataset using Python. It explores the distribution of Movies and TV Shows, country-wise content representation, release-year trends, content ratings and genres.

The project uses data cleaning, exploratory data analysis and visualization techniques to extract meaningful business insights from the dataset.

## Project Objectives

- Clean and prepare the Netflix dataset.
- Analyse the distribution of Movies and TV Shows.
- Identify countries with the highest number of Netflix titles.
- Examine content release-year trends.
- Analyse content ratings and genres.
- Generate business insights and recommendations.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Information

The project uses the Netflix titles dataset.

| Attribute | Details |
|---|---|
| Original dataset records | 8,790 |
| Cleaned dataset records | 8,789 |
| Number of columns | 10 |
| Countries represented | 85 |
| Genres identified | 42 |
| Release-year range | 1925–2021 |

## Project Structure

```text
NETFLIX_DATA_ANALYSIS/
├── dataset/
│   ├── raw/
│   │   └── netflix_titles.csv
│   └── processed/
│       └── cleaned_netflix.csv
├── notebooks/
│   ├── 01_Netflix_Data_Cleaning.ipynb
│   ├── 02_Content_Type_Analysis.ipynb
│   ├── 03_Country_Wise_Analysis.ipynb
│   ├── 04_Release_Year_Analysis.ipynb
│   ├── 05_Rating_Genre_Analysis.ipynb
│   └── 06_Netflix_Business_Insights.ipynb
├── reports/
├── visualizations/
├── README.md
├── requirements.txt
└── .gitignore
```

## Analysis Tasks

### Task 1: Netflix Data Cleaning & Preparation
- Inspected dataset structure and data types.
- Handled missing and placeholder values.
- Removed the record with a missing title.
- Standardized data and saved the cleaned dataset.

### Task 2: Content Type Analysis
- Analysed Movie and TV Show distribution.
- Calculated category percentages.
- Created bar and pie charts.

### Task 3: Country-Wise Netflix Content Analysis
- Extracted individual countries from multi-country entries.
- Identified the top 10 countries.
- Compared Movie and TV Show representation across countries.

### Task 4: Trend Analysis by Release Year
- Analysed content distribution by original release year.
- Identified years with the highest number of titles.
- Compared Movies and TV Shows across years.

### Task 5: Content Rating & Genre Analysis
- Analysed content rating distribution.
- Extracted individual genres.
- Identified the most common genres.
- Compared ratings and genres across content types.

### Task 6: Netflix Business Insights Report
- Combined findings from the previous tasks.
- Identified key catalogue patterns.
- Developed business insights and recommendations.
- Documented analytical limitations.

## Key Findings

- Total cleaned titles: 8,789.
- Movies: 6,125 (69.69%).
- TV Shows: 2,664 (30.31%).
- Highest represented country: United States (3,240 titles).
- Peak release year: 2018 (1,146 titles).
- Most common genre: International Movies (2,752 titles).
- Most common content rating: TV-MA (3,205 titles).

## How to Run the Project

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Create and activate a Python virtual environment.
4. Install the required libraries:

```bash
pip install -r requirements.txt
```

5. Open the `notebooks` folder.
6. Run the notebooks in numerical order, from Task 1 to Task 6.

## Important Notes

- The analysis uses original release years, not Netflix content acquisition dates.
- Titles associated with multiple countries or genres may be counted in more than one category.
- The dataset does not contain viewership, revenue or customer engagement information.
- Catalogue counts alone cannot establish audience popularity or business performance.

## Conclusion

This project demonstrates the application of Python for data cleaning, exploratory data analysis, data visualization and business insight generation. The analysis identifies patterns in Netflix's content catalogue and shows how data can be transformed into meaningful information for business evaluation.