# 🏏 IPL Cricket Data Analytics

## 📌 Project Overview

IPL Cricket Data Analytics is a Python-based data analysis project that explores player and team performance across the 2024 and 2025 IPL seasons.

The project uses Python libraries such as Pandas, NumPy, and Matplotlib to perform data analysis, calculate player statistics, identify performance trends, and create meaningful visualizations.

## 🎯 Project Objectives

- Analyze IPL player performance.
- Identify the highest run scorers.
- Calculate player strike rates.
- Compare team performance.
- Analyze match result records.
- Compare seasonal run statistics.
- Visualize insights through charts and graphs.

## 🛠️ Technologies Used

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computing library (imported in this project).
- **Matplotlib** – Data visualization.

## 📊 Dataset Information

The project uses a manually created sample dataset containing 10 player-performance records across two seasons.

| Column | Description |
|---|---|
| Player | Player name |
| Team | IPL team |
| Runs | Runs scored |
| Balls | Balls faced |
| Wickets | Wickets taken |
| Season | IPL season |
| Result | Match result label |

**Note:** This project uses sample data for learning and demonstration purposes, not an official IPL dataset.

## 🔍 Key Analysis Performed

### 1. Strike Rate Calculation
Calculated player strike rates using:

Strike Rate = (Runs / Balls) × 100

### 2. Highest Run Scorers
Identified players with the highest total runs using Pandas GroupBy and Sum.

### 3. Best Strike Rate
Compared the average recorded strike rate of each player.

### 4. Team Performance
Analyzed total runs scored by each team.

### 5. Match Result Analysis
Counted Win records by team using Pandas filtering and value_counts().

### 6. Player Ranking
Ranked players based on their total runs.

### 7. Season Comparison
Compared total runs across the 2024 and 2025 seasons.

## 📈 Data Visualizations

The project generates the following charts:

- Player Total Runs – Bar Chart
- Team Wins – Bar Chart
- Player Strike Rate – Line Chart
- Season Runs Comparison – Pie Chart

## 📁 Project Structure

```text
IPL-Cricket-Data-Analytics/
│
├── ipl_analysis.py
├── player_runs_chart.png
├── team_wins_chart.png
├── strike_rate_chart.png
├── season_comparison_chart.png
├── ipl_analysis_report.csv
└── README.md

```

## 📚 Key Python Concepts Practiced

- Pandas DataFrame
- GroupBy and Aggregation
- Filtering Data
- Sorting Data
- Calculated Columns
- Data Visualization
- CSV File Export

## 🚀 Learning Outcomes

Through this project, I gained practical experience in:

- Working with structured datasets.
- Performing data analysis using Pandas.
- Calculating player performance metrics.
- Creating charts using Matplotlib.
- Exporting analysis results into CSV format.



