# 🏏 IPL 2022 Ball-by-Ball Data Analysis using Python

This project is a beginner-friendly **sports data analysis project** based on the IPL 2022 ball-by-ball dataset.  
The main objective of this project is to analyze IPL 2022 match data using Python and generate useful insights related to batting, bowling, team performance, over phases, boundaries, wickets, and player performance.

---

## 📌 Project Overview

Cricket generates a large amount of ball-by-ball data. In this project, I analyzed IPL 2022 ball-by-ball data to understand:

- Batting performance
- Bowling performance
- Team-wise performance
- Over phase performance
- Boundary and dot ball patterns
- Wicket trends
- Final cricket insights

This project helped me practice **data cleaning, data transformation, exploratory data analysis, data visualization, and sports analytics**.

---

## 📂 Dataset

**Dataset:** IPL 2022 Ball-by-Ball Dataset  
**Source:** Kaggle  

The dataset contains ball-by-ball information such as:

- Match ID
- Innings
- Over number
- Ball number
- Batter
- Bowler
- Non-striker
- Batting team
- Batter runs
- Extra runs
- Total runs
- Extra type
- Wicket information
- Player out
- Dismissal type
- Fielders involved

> Note: This project is created for learning and portfolio purposes.

---

## 🛠️ Tools and Libraries Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

---

## 🔄 Project Workflow

The project follows a complete data analysis workflow:

1. Data Understanding
2. Data Inspection
3. Data Cleaning
4. Data Transformation
5. Team Analysis
6. Batting Analysis
7. Bowling Analysis
8. Over Phase Analysis
9. Data Visualization
10. Final Insights

---

## 🧹 Data Cleaning

In the data cleaning stage, I performed the following steps:

- Cleaned column names by converting them into lowercase.
- Removed extra spaces from text columns.
- Handled missing values using meaningful labels:
  - `No Extra`
  - `No Wicket`
  - `No Dismissal`
  - `No Fielder`
- Removed duplicate rows.
- Checked numeric column data types.
- Converted numeric columns where required.

---

## 🔧 Data Transformation

Several new columns were created to make the analysis easier and more meaningful.

| New Column | Description |
|---|---|
| `wicket` | Identifies whether a wicket fell on a ball |
| `bowler_wicket` | Identifies wickets credited to the bowler |
| `over_phase` | Divides overs into Powerplay, Middle Overs, and Death Overs |
| `is_four` | Identifies balls where the batter scored 4 runs |
| `is_six` | Identifies balls where the batter scored 6 runs |
| `is_boundary` | Identifies balls where the batter scored 4 or 6 runs |
| `is_dot_ball` | Identifies dot balls |
| `each_over_total_run` | Calculates total runs scored in each over |

---

## 🏏 Over Phase Logic

The innings was divided into three phases:

| Phase | Overs |
|---|---|
| Powerplay | 0 to 5 |
| Middle Overs | 6 to 14 |
| Death Overs | 15 to 19 |

This helped analyze which phase was better for batters and bowlers.

---

## 📊 Analysis Performed

### Team Analysis

- Team-wise total runs
- Team-wise balls faced
- Team-wise fours
- Team-wise sixes
- Team-wise boundaries
- Team-wise wickets lost
- Team-wise runs per ball
- Team-wise Powerplay runs
- Team-wise Middle Overs runs
- Team-wise Death Overs runs

### Batting Analysis

- Top run scorers
- Balls faced by batters
- Most fours
- Most sixes
- Most boundaries
- Best strike rate
- Best runs per ball
- Best boundary percentage
- Powerplay run scorers
- Middle overs run scorers
- Death overs run scorers
- Dot balls faced by batters

### Bowling Analysis

- Most runs conceded
- Most legal balls bowled
- Top wicket takers
- Best economy rate
- Most dot balls bowled
- Most fours conceded
- Most sixes conceded
- Best bowling strike rate
- Best bowling average
- Powerplay wicket takers
- Middle overs wicket takers
- Death overs wicket takers

### Over Phase Analysis

- Runs by over phase
- Wickets by over phase
- Fours by over phase
- Sixes by over phase
- Boundaries by over phase
- Dot balls by over phase
- Runs per ball by phase
- Best phase for batters
- Best phase for bowlers

---

## 📈 Visualizations

The project includes visualizations such as:

- Top 10 run scorers
- Top 10 wicket takers
- Top 10 six hitters
- Top 10 four hitters
- Team-wise total runs
- Team-wise sixes
- Team-wise wickets lost
- Runs by over phase
- Wickets by over phase
- Boundaries by over phase
- Runs vs balls faced scatter plot
- Wickets vs economy rate scatter plot
- Batter runs distribution
- Bowler economy rate distribution
- Correlation heatmap

---

## ✅ Final Insights

The project generates final insights such as:

- Highest run scorer
- Batter with most sixes
- Batter with most fours
- Batter with best strike rate
- Best Powerplay batter
- Best Death Overs batter
- Highest wicket taker
- Bowler with best economy rate
- Bowler with best bowling strike rate
- Best Death Overs bowler
- Highest run scoring team
- Team with most boundaries
- Best Death Overs team
- Highest scoring phase
- Phase with most wickets
- Best phase for batters
- Best phase for bowlers

---

## 📁 Project Structure

```text
ipl-2022-data-analysis/
│
├── IPL_2022_data_analysis.py
├── README.md
└── dataset/
    └── IPL_Ball_by_Ball_2022.csv.zip
