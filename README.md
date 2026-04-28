# IPL-Case-Study

This project demonstrates structured data analysis using NumPy with the Indian Premier League (IPL) cricket dataset. It focuses on loading, preprocessing and analyzing cricket match delivery data to extract meaningful insights using NumPy arrays and operations.

## Dataset

**Source:** [Kaggle IPL Complete Dataset 2008-2020]( https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)

The dataset contains comprehensive IPL match data from 2008 to 2020, including:
- **matches.csv** - Information about individual matches (teams, dates, venues, results)
- **deliveries.csv** - Ball-by-ball delivery records for all matches

## Project Structure

```
IPL-Case-Study/
├── IplCaseStudy.ipynb         
├── README.md                   
└── data/
    ├── deliveries.csv        
    └── matches.csv           
```

### Task 0: Data Loading and Preprocessing
- Load the deliveries CSV file using NumPy's `genfromtxt()` function
- Handle header rows, missing values and mixed data types (strings and numbers)
- Extract relevant columns into separate NumPy arrays

### Task 1: Total Runs per match
- Compute the total runs scored in each match
- Use match_id and batsman_runs NumPy arrays
- Identify unique matches using np.unique
- Aggregate runs for each match using NumPy boolean masking and np.sum
- Return results in the format (match_id, total_runs)

### Task 2: Top 5 Batters
- Identify all unique batters using np.unique
- Calculate total runs scored by each batter using NumPy masking
- Rank batters based on their total runs using np.argsort
- Select the top 5 batters with the highest runs
- Return results in the format (player_name, total_runs)

### Task 3: Strike Rate Calculation
- Compute the strike rate for each batter using NumPy
- Strike Rate Formula: (Total Runs / Balls Faced) × 100
- Use batter, ball, and batsman_runs NumPy arrays as input
- Identify unique batters using np.unique
- Count the number of balls faced by each batter using NumPy (np.bincount)
- Calculate total runs scored by each batter using NumPy aggregation
- Compute strike rate using vectorized NumPy operations

### Task 4: Economy Rate of Bowlers
- Calculate the economy rate for each bowler
- Economy Rate Formula: Runs Conceded / Overs Bowled
- Use bowler, total_runs and ball NumPy arrays as input
- Identify unique bowlers using np.unique
- Aggregate total runs conceded by each bowler using NumPy operations
- Count the number of balls bowled by each bowler using NumPy
- Convert balls bowled into overs correctly using balls ÷ 6
- Compute economy rate using vectorized NumPy operations
- Return results in the format (bowler_name, economy_rate)

### Task 5: Runs per Over (1 to 20)
- Calculate average runs scored in each over from 1 to 20
- Use over and batsman_runs NumPy arrays
- Aggregate runs and count balls per over using NumPy
- Compute average runs using vectorized operations
- Return output as [avg_over_1, avg_over_2, ..., avg_over_20]

### Task 6: Boundary Analysis
- Count the total number of fours and sixes
- Use batsman_runs NumPy array as input
- Identify fours where batsman_runs == 4
- Identify sixes where batsman_runs == 6
- Return boundary counts using NumPy operations

### Task 7: Death Overs Analysis (Overs 16–20)
- Analyze scoring patterns in death overs (overs 16 to 20)
- Use combined boolean condition: (over >= 16) & (over <= 20)
- Calculate total runs scored in overs 16–20
- Aggregate death‑over runs by batting team using NumPy
- Identify the team with the highest runs in death overs

### Task 8: Highest Scoring Match
- Identify the match with the highest total runs
- Use total_runs_per_match, stored as a list of tuples with match ID and total runs as strings
- Extract numeric match IDs and run values from strings using NumPy
- Convert extracted values into NumPy arrays for computation
- Use np.argmax to find the index of the highest total runs
- Retrieve and display the corresponding match ID and total runs

### Task 9: Runs per Team per match
- Calculate total runs scored by each team in each match
- Use match_id and batting_team to uniquely identify a team’s innings
- Combine (match_id, batting_team) as grouping keys
- Aggregate batsman_runs using NumPy operations
- Store results as (match_id, team, total_runs)
- Use NumPy grouping and aggregation without dictionaries

### Task 10: Match Winner Approximation
- Determine the match winner based on total runs scored by each team
- Use match_id, batting_team, and batsman_runs as input
- Compute total runs scored by each team per match using NumPy masking
- Compare total runs of both teams within each match
- Declare the team with higher runs as the winner
- Mark the match as Tie if both teams score equal runs

### Task 11: Match Scorecard Generation
- Use match_id and batting_team to identify teams per match
- Aggregate total runs scored by each team using NumPy
- Group data by (match_id, batting_team)
- Display match-wise scorecards showing both teams and their total runs