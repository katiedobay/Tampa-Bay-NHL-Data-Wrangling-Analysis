# Tampa Bay Lightning Performance Analysis

## Overview

This project applies real-world data wrangling techniques to analyze Tampa Bay Lightning player performance across NHL seasons. Data was gathered from two different sources using two different collection methods, cleaned using data quality and tidiness principles, stored as multiple dataset versions, and analyzed through visualizations.

The project focuses on understanding long-term trends in player performance statistics and how offensive production has changed across Tampa Bay Lightning seasons.

---

## Research Questions

1. How do player goals, assists, and shots compare across seasons?
2. How have player points changed across Tampa Bay Lightning seasons from 2005-06 through 2024-25?

---

## Data Sources

### Dataset 1: NHL API

**Collection Method:** API Access

Player statistics were collected from the NHL API for Tampa Bay Lightning skaters across 20 NHL seasons (2005-06 through 2024-25).

**Key Variables**
- Season
- Goals
- Assists
- Points
- Shots
- Games Played

**Dataset Size**
- 607 records
- 21 variables

---

### Dataset 2: NHL Game Data (Kaggle)

**Collection Method:** Manual Download

Historical NHL game data was obtained from the Kaggle NHL Game Data dataset.

**Key Variables**
- Season
- Home Goals
- Away Goals
- Outcome
- Home Team ID
- Away Team ID

**Dataset Size**
- 26,305 records
- 15 variables

---

## Data Wrangling Process

### 1. Gather Data

- Retrieved Tampa Bay Lightning player statistics from the NHL API using Python and the `requests` library.
- Imported NHL game data from the Kaggle NHL Game Data CSV dataset.
- Combined player statistics from 20 Tampa Bay Lightning seasons (2005-06 through 2024-25) into a single dataset for analysis.
- Gathered data using two separate methods:
  - API access
  - Manual file download

---

### 2. Assess Data

#### Quality Issues Identified

##### Issue 1: Missing Values

The `home_rink_side_start` column contained missing values.

```python
game_df.isnull().sum()
```

Missing values reduce data completeness and may affect analysis results.

##### Issue 2: Duplicate Records

The NHL game dataset contained duplicate observations.

```python
game_df.duplicated().sum()
```

Duplicate records can create inaccurate counts and bias analytical results.

---

#### Tidiness Issues Identified

##### Issue 1: Player Names Stored as Nested Dictionaries

Player names were stored as dictionary structures rather than plain text values.

Example:

```python
{'default': 'Vincent'}
```

instead of:

```python
Vincent
```

This makes the data more difficult to use and analyze.

##### Issue 2: Multiple Variables Stored in a Single Column

The `outcome` column contained multiple pieces of information within one field.

Examples:

```text
home win REG
away win OT
```

These values contain:
- Winner location
- Result
- Game type

This violates tidy data principles because each variable should be stored in its own column.

---

### 3. Clean Data

#### Quality Improvements

##### Missing Values

Missing values in the `home_rink_side_start` column were replaced with `"Unknown"` to preserve all records.

```python
game_df_clean['home_rink_side_start'] = (
    game_df_clean['home_rink_side_start']
    .fillna('Unknown')
)
```

##### Duplicate Records

Duplicate rows were removed from the game dataset.

```python
game_df_clean = game_df_clean.drop_duplicates()
```

Both fixes were validated using:

```python
.isnull().sum()
.duplicated().sum()
```

---

#### Tidiness Improvements

##### Player Name Cleanup

Nested dictionary structures were converted into plain text values.

Example:

```python
{'default': 'Vincent'}
```

became:

```python
Vincent
```

Validation was performed using:

```python
api_data_clean[['firstName', 'lastName']].head()
```

##### Outcome Column Separation

The outcome column was split into three separate variables.

```python
winner_location
result
game_type
```

Example:

```text
home win REG
```

became:

| winner_location | result | game_type |
|----------------|---------|-----------|
| home | win | REG |

Validation was performed using:

```python
game_df_clean[
    ['outcome',
     'winner_location',
     'result',
     'game_type']
].head()
```

---

#### Dataset Integration

- Removed unnecessary variables from both datasets.
- Standardized season data types.
- Merged cleaned datasets using:

```python
pd.merge(
    api_final,
    game_final,
    on='season',
    how='inner'
)
```

- Verified the merged dataset using:
  - `.head()`
  - `.info()`
  - `.shape()`

---

### 4. Store Data

Separate versions of the datasets were preserved throughout the project:

#### Raw Datasets

```text
raw_api_data.csv
raw_game_data.csv
```

#### Cleaned Datasets

```text
cleaned_api_data.csv
cleaned_game_data.csv
```

#### Analysis Datasets

```text
api_final.csv
game_final.csv
combined_final.csv
```

Maintaining multiple dataset versions preserves the original data while providing cleaned and analysis-ready datasets.

---

## Visualizations

### Visualization 1: Total Player Points by Season

<img width="865" height="595" alt="image" src="https://github.com/user-attachments/assets/6201ff95-81f7-4824-894f-28e745a3ff4f" />

A bar chart was used to compare total player points across Tampa Bay Lightning seasons.

This visualization highlights changes in offensive production over time and identifies seasons with stronger or weaker point totals.

---

### Visualization 2: Goals, Assists, and Shots by Season

<img width="935" height="602" alt="image" src="https://github.com/user-attachments/assets/922660ae-f3bf-49c7-8225-ce93873a6d79" />

A multi-line chart was used to compare:

- Goals
- Assists
- Shots

across all seasons in the analysis.

This visualization makes it easier to identify patterns and trends in offensive performance over time.

---

## Key Findings

- Player goals, assists, points, and shots varied significantly across Tampa Bay Lightning seasons.
- Offensive production was stronger during some periods and declined during others.
- Assists consistently exceeded goals across the dataset.
- Shots remained the highest-volume offensive statistic throughout most seasons.
- Trends in goals, assists, and shots generally moved together across seasons.

---

## Technologies Used

- Python
- Pandas
- Requests
- Matplotlib
- Jupyter Notebook

---

## Repository Structure

```text
.
├── Data_Wrangling_Project_Starter.py
├── raw_api_data.csv
├── raw_game_data.csv
├── cleaned_api_data.csv
├── cleaned_game_data.csv
├── api_final.csv
├── game_final.csv
├── combined_final.csv
└── README.md
```

---

## Author

**Kaitlin Dobay**

Data Analytics & Data Science Student | Hockey Fan | Aspiring Data Professional 🏒📊
