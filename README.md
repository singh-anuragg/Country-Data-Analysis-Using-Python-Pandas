# Country Data Analysis Using Python & Pandas

##  Project Overview

This project focuses on exploring and analysing country-level data using Python and the Pandas library.

The dataset contains information about 194 countries, covering population, geographical regions, democracy scores, political leadership, and other country-related attributes.

The objective is to extract meaningful insights by applying data manipulation, filtering, sorting, aggregation, and analytical techniques using Pandas.

##  Project Objectives

- Analyse population statistics across countries.
- Identify countries with the highest and lowest populations.
- Explore democracy scores and rankings.
- Analyse geographical regions and country distribution.
- Examine political leadership information.
- Extract insights from official country names.

##  Dataset Description

**Dataset:** `Countries.csv`

The dataset contains 194 country records and 64 columns.

Important columns used in this analysis:

| Column | Description |
|---|---|
| country | Country name |
| country_long | Full official country name |
| capital_city | Capital city |
| population | Total population |
| region | Geographical region |
| democracy_score | Democracy score |
| political_leader | Political leader |
| title | Official title of the political leader |

##  Tools & Technologies

- Python
- Pandas
- Jupyter Notebook

##  Questions Solved

### Population Analysis
1. Which country has the highest population?
2. What is the capital of the country with the highest population?
3. Which country has the lowest population?
4. What is the capital of the country with the lowest population?

### Democracy & Regional Analysis
5. Which are the top 5 countries with the highest democracy scores?
6. How many total geographical regions are there?
7. How many countries belong to the Eastern Europe region?

### Political Leadership Analysis
8. Who is the political leader of the second most populated country?
9. How many countries have unknown political leaders (missing values)?

### Country Name Analysis
10. How many countries have the word "Republic" in their full official name?
11. Which country in the African region has the highest population?

## Key Findings

| Question | Result |
|---|---|
| Highest population country | India |
| Capital of highest population country | New Delhi |
| Lowest population country | Tuvalu |
| Capital of lowest population country | Funafuti |
| Total geographical regions | 22 |
| Countries in Eastern Europe | 10 |
| Second most populated country | China |
| Political leader of China | Xi Jinping |
| Missing political leader records | 7 |
| Countries with "Republic" in full name | 125 |
| Most populated African country | Nigeria |
| Capital of most populated African country | Abuja |

### Top 5 Countries by Democracy Score

| Rank | Country | Democracy Score |
|---|---|---|
| 1 | Norway | 9.87 |
| 2 | Iceland | 9.58 |
| 3 | Sweden | 9.39 |
| 4 | New Zealand | 9.26 |
| 5 | Denmark | 9.22 |

##  Concepts Practised

- Pandas DataFrame
- Data filtering and sorting
- `max()` and `min()`
- `idxmax()` and `idxmin()`
- `nlargest()` and `nsmallest()`
- `loc[]` for row selection
- `groupby()` and aggregation
- `nunique()` for unique value counting
- String filtering using `str.contains()`
- Handling missing values using `isna()`
- Conditional filtering

##  Learning Outcomes

Through this project, I practised using Pandas to analyse different types of country-level data and answer analytical questions.

I also strengthened my understanding of:
- Extracting insights from large datasets.
- Working with numerical and categorical columns.
- Identifying missing values.
- Applying filtering and ranking techniques.
- Using multiple columns together to answer analytical questions.
